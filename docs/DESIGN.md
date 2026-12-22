# Team Chest — Design Notes

Living document. It describes how the Team Chest event backend works and why.
When a decision changes, the change is recorded in [Decision log](#decision-log).

## 1. Goals and constraints

| Requirement | Target |
|---|---|
| Throughput | 1000 req/s per instance |
| Latency | p95 < 50 ms |
| Source of truth | MySQL 8 |
| Team size | max 30, at most one team below 30 at any time (per event) |
| Team goal | 300 stars, capped exactly |
| Reward | claimable once per user, only after the team reaches 300 |
| Clients | retries on bad networks, same account on multiple devices |
| Security | users can only act as themselves, input cannot be abused for unfair progress |

**Stack:** Java 21, Spring Boot 4.1.2, MySQL 8, Redis (cache), Docker / docker-compose,
Testcontainers for integration tests.

## 2. Domain model

```mermaid
erDiagram
    USERS ||--o{ MEMBERSHIPS : "member of"
    TEAMS ||--|{ MEMBERSHIPS : "has"
    EVENTS ||--o{ TEAMS : "participates in"
    EVENTS |o--o| TEAMS : "filling team"
    USERS ||--o{ IDEMPOTENCY_RECORDS : "sends"

    USERS {
        bigint id PK "same id as JWT sub"
        datetime created_at
    }
    EVENTS {
        bigint id PK
        int team_size "30"
        int goal_stars "300"
        bigint filling_team_id FK "nullable"
        datetime starts_at
        datetime ends_at
    }
    TEAMS {
        bigint id PK
        bigint event_id FK
        int max_size "copied from event"
        int member_count "CHECK <= max_size"
        int total_stars
        bigint seq
        datetime completed_at "nullable"
        datetime created_at
    }
    MEMBERSHIPS {
        bigint event_id PK, FK
        bigint user_id PK, FK
        bigint team_id FK
        int stars
        bigint reached_seq
        datetime claimed_at "nullable"
        datetime joined_at
    }
    IDEMPOTENCY_RECORDS {
        bigint user_id PK, FK
        varchar idem_key PK
        varchar endpoint
        char request_hash
        int response_code
        json response_body
        datetime created_at
    }
```

- **User** — a player. Identity is owned by the game's account service; this service keeps only the id
  (from the JWT) so memberships can reference it.
- **Event** — one Team Chest event. Defines the team size (30) and the star goal (300). At any moment it
  has at most one *filling team*: the only team with fewer members than the team size.
- **Team** — created for, and belongs to, exactly one event. Has up to 30 members and a star total of up to
  300. When the total reaches the goal the team is *completed*: further progress is rejected and its chest
  unlocks.
- **Membership** — the *member of* relation between a user and a team. It carries the data that belongs to
  neither side alone: the stars the user contributed, the order in which they reached their current star
  count (for ranking ties), and whether they claimed the chest.
- **Chest** — the team's reward. Not stored separately: it is unlocked when the team is completed, its
  contents come from configuration, and a claim is recorded on the membership.
- **Idempotency record** — infrastructure, not domain: remembers responses to retried requests (section 6).

A team's state has two independent parts: *filling → full* (members) and *in progress → completed*
(stars). A team can complete before it is full (see [open questions](#11-assumptions-and-open-questions)).

**Invariants** — must hold at all times, including under concurrent requests:

1. A user is a member of at most one team per event.
2. A team never has more members than the team size.
3. Per event, at most one team has fewer members than the team size.
4. A team's star total never exceeds the goal, and equals the sum of its members' stars.
5. A member can claim only after their team is completed, and at most once.

## 3. API

All endpoints act on the **currently active event** and on the **authenticated user**. The user id is never
read from the request body or query string — only from the token (see [Security](#7-security)).

Errors use RFC 9457 Problem Details (`application/problem+json`) with a stable `code` field.

### `POST /join`

Joins the user to a team. Calling it again (retry, second device) returns the same team.

- Body: none
- `201 Created` on first join, `200 OK` if the user had already joined. Body: [`TeamView`](#teamview).

### `POST /progress`

Reports stars earned by the user.

- Header: `Idempotency-Key: <uuid>` (required)
- Body: `{ "stars": 6 }` — integer, `1 ≤ stars ≤ max-stars-per-request` (configurable)
- `200 OK`:

```json
{
  "requestedStars": 6,
  "appliedStars": 4,
  "myStars": 41,
  "teamStars": 300,
  "completed": true
}
```

`appliedStars` can be lower than `requestedStars` when the request crosses the 300 cap.

### `POST /claim`

Claims the chest reward.

- Header: `Idempotency-Key: <uuid>` (required)
- Body: none
- `200 OK`:

```json
{
  "claimed": true,
  "claimedAt": "2026-10-28T12:00:00.123Z",
  "reward": { "type": "COINS", "amount": 500 }
}
```

### `GET /get`

Returns the user's team and all its members, sorted by stars descending; ties are broken by who reached
that star count first.

- `200 OK`: [`TeamView`](#teamview)

### TeamView

```json
{
  "eventId": 1,
  "teamId": 42,
  "goal": 300,
  "teamStars": 296,
  "completed": false,
  "me": { "userId": 1001, "stars": 12, "claimed": false, "canClaim": false },
  "members": [
    { "rank": 1, "userId": 1007, "stars": 40 },
    { "rank": 2, "userId": 1001, "stars": 12 }
  ]
}
```

### Error codes

| HTTP | `code` | When |
|---|---|---|
| 400 | `VALIDATION_FAILED` | bad body / missing `Idempotency-Key` |
| 401 | `UNAUTHENTICATED` | missing / invalid / expired token |
| 404 | `NOT_JOINED` | `progress`, `claim`, `get` before `join` |
| 404 | `NO_ACTIVE_EVENT` | no event running |
| 409 | `TEAM_COMPLETED` | `progress` after the team reached 300 |
| 409 | `CHEST_LOCKED` | `claim` before the team reached 300 |
| 409 | `ALREADY_CLAIMED` | second `claim` with a new idempotency key |
| 422 | `IDEMPOTENCY_KEY_REUSED` | same key sent with a different body |
| 429 | `RATE_LIMITED` | too many requests from one user |

## 4. Storage schema

How the domain model is stored in MySQL.

```sql
users (
  id          BIGINT PRIMARY KEY,       -- JWT `sub`, not generated here
  created_at  DATETIME(6) NOT NULL
)

events (
  id               BIGINT PK,
  team_size        INT NOT NULL,        -- 30
  goal_stars       INT NOT NULL,        -- 300
  filling_team_id  BIGINT NULL,         -- FK teams: the only team below team_size, if any
  starts_at        DATETIME(6), ends_at DATETIME(6)
)

teams (
  id            BIGINT PK AUTO_INCREMENT,
  event_id      BIGINT NOT NULL,        -- FK events
  max_size      INT NOT NULL,           -- copied from events.team_size at creation
  member_count  INT NOT NULL,
  total_stars   INT NOT NULL,
  seq           BIGINT NOT NULL,        -- per-team counter, see 5.4
  completed_at  DATETIME(6) NULL,
  created_at    DATETIME(6) NOT NULL,
  CHECK (member_count <= max_size)
)

memberships (
  event_id     BIGINT NOT NULL,         -- copied from the team, enables the primary key below
  user_id      BIGINT NOT NULL,         -- FK users
  team_id      BIGINT NOT NULL,         -- FK teams
  stars        INT NOT NULL,
  reached_seq  BIGINT NOT NULL,         -- team seq when the current star count was reached
  claimed_at   DATETIME(6) NULL,
  joined_at    DATETIME(6) NOT NULL,
  PRIMARY KEY (event_id, user_id),
  INDEX ix_team (team_id)
)

idempotency_records (
  user_id        BIGINT NOT NULL,
  idem_key       VARCHAR(64) NOT NULL,
  endpoint       VARCHAR(32) NOT NULL,
  request_hash   CHAR(64) NOT NULL,
  response_code  INT NULL,
  response_body  JSON NULL,
  created_at     DATETIME(6) NOT NULL,
  PRIMARY KEY (user_id, idem_key)
)
```

- `(event_id, user_id)` as primary key makes "a user is in exactly one team per event" a database guarantee.
  This is why `event_id` is repeated on `memberships`.
- `CHECK (member_count <= max_size)` is a safety net (MySQL 8 enforces CHECK constraints): even a bug
  cannot overfill a team. The join transaction (5.1) is what keeps it from being hit.
- A team belongs to exactly one event, so *participates in* is a foreign key, not a join table.
- A team has at most 30 rows, so `ix_team` is enough for `/get`; sorting 30 rows in memory is cheap.
- Team size and goal live on the event row so future events can use different values.
- `users` is created on the user's first join (`INSERT IGNORE`, same transaction), so retries and a second
  device don't conflict.

## 5. Concurrency

Every write is one short MySQL transaction. Locks are held only for a few row updates.

### 5.1 Join

1. Look up `(event_id, user_id)`. If it exists, return that team (idempotent, multi-device safe).
2. Otherwise, in a transaction:
   1. `SELECT ... FROM events WHERE id = ? FOR UPDATE` — serializes team assignment per event.
   2. `INSERT IGNORE` the user row.
   3. If `filling_team_id` is null, insert a new team and point `filling_team_id` at it.
   4. Insert the membership row, increment `member_count` and `seq`.
   5. If `member_count` reaches `team_size`, set `filling_team_id = NULL`.
3. A duplicate-key error on the membership insert means a parallel request already joined this user → return
   that team.

The event row lock guarantees no team exceeds 30 and only one team is ever below 30. It is a single
serialization point, but a user joins once per event and the transaction is ~1–2 ms, so it is far from the
bottleneck. If it ever becomes one, the alternative is an atomic slot counter in Redis (see Decision log).

### 5.2 Progress

In one transaction:

1. `SELECT total_stars, seq FROM teams WHERE id = ? FOR UPDATE`
2. `applied = min(requested, goal - total_stars)`; if `applied == 0` → `TEAM_COMPLETED`.
3. Update the team: `total_stars += applied`, `seq += 1`, set `completed_at` if it hits the goal.
4. Update the membership: `stars += applied`, `reached_seq = new seq`.

The team row lock serializes progress only within one team (≤ 30 users), so contention is low and the cap
is exact under parallel requests.

### 5.3 Claim

A single conditional update — no explicit lock:

```sql
UPDATE memberships m JOIN teams t ON t.id = m.team_id
SET m.claimed_at = NOW(6)
WHERE m.event_id = ? AND m.user_id = ?
  AND t.completed_at IS NOT NULL
  AND m.claimed_at IS NULL
```

1 affected row → success. 0 → read the row to return the right error (`NOT_JOINED`, `CHEST_LOCKED`,
`ALREADY_CLAIMED`). Two parallel claims cannot both succeed.

### 5.4 Ordering ties

"Same stars → whoever reached it first ranks higher." Timestamps can collide, so each team keeps a `seq`
counter that is incremented under the team lock on every join and progress. A member's `reached_seq` is
the counter value when their current star count was set. Sorting is
`ORDER BY stars DESC, reached_seq ASC` — deterministic, no clock involved. Members with 0 stars are ordered
by join order, for the same reason.

## 6. Retries and multiple devices

- **join** is naturally idempotent (step 1 of 5.1).
- **progress** and **claim** require an `Idempotency-Key`. The record is inserted **in the same
  transaction** as the business change:
  1. Insert `(user_id, key, request_hash)`. A parallel duplicate blocks on the primary key until the first
     transaction commits, then gets a duplicate-key error.
  2. On duplicate: if the hash differs → `IDEMPOTENCY_KEY_REUSED`; otherwise return the stored response.
  3. Business errors (`TEAM_COMPLETED`, …) are stored too, so a retry gets the same answer.
- Keys are scoped per user, so one user cannot replay another user's key. Records older than 24 h are
  purged by a scheduled job.
- This is what makes retried claims safe: a retried claim (same key) returns the original
  success; a new claim (new key) after success returns `ALREADY_CLAIMED`.
- Two devices of the same account are simply two clients of the same user; all state is server-side and
  the locks above serialize them.

## 7. Security

- **Authentication:** every request carries `Authorization: Bearer <JWT>`. The service validates the
  signature and expiry (Spring Security OAuth2 Resource Server) and takes the user id from `sub`. In
  production the token would come from the game's auth service; for local testing a script / dev-profile
  endpoint issues tokens (documented in the README).
- **No impersonation:** no endpoint accepts a user id as input.
- **Input limits:** `stars` must be within `1..max-stars-per-request`; unknown fields are rejected.
- **Rate limiting:** per-user limit on `/progress` and `/claim` to blunt scripted abuse.
- **Trust boundary (stated assumption):** the server cannot verify that the user really earned the stars
  they report. In the real game, stars would come from server-validated level results; here the per-request
  cap and rate limit bound the damage.
- TLS is terminated at the load balancer.

## 8. Caching

MySQL stays the source of truth; Redis only speeds up reads.

| Key | Value | Invalidation |
|---|---|---|
| `member:{eventId}:{userId}` | team id | never changes after join (long TTL) |
| `team:{teamId}` | team + members snapshot | deleted after commit of join / progress / claim in that team; short TTL as safety net |

`/get` is the most frequent call (clients poll it), so it is served from cache on a hit. Cache deletes
happen after the transaction commits, so a reader never re-caches uncommitted data. If Redis is down, the
service falls back to MySQL.

## 9. Performance and scaling

- Instances are stateless → scale horizontally behind a load balancer.
- Virtual threads (`spring.threads.virtual.enabled=true`) for blocking JDBC calls; HikariCP pool sized from
  load tests.
- Short transactions, primary-key / indexed access only.
- **Sharding (design, not implemented):** all hot data is keyed by `team_id`, so teams can be split across
  MySQL shards by `team_id`, with a `user → team` directory (cached in Redis). Join stays on one
  coordinator per event, because "only one team below 30" is a global rule.
- **Proof:** a k6 load test with a realistic mix (mostly `get`, then `progress`, few `join`/`claim`);
  results recorded in `docs/` along with p95 latency.

## 10. Testing

- **Unit:** cap arithmetic, ordering, error mapping.
- **Integration (Testcontainers, real MySQL + Redis):** each endpoint end to end, including reference
  scenarios (146 users → 4×30 + 26; a team progressing to the 300 cap, then claiming and retrying claims).
- **Concurrency:** parallel joins never overfill a team; parallel progress stops exactly at 300; parallel
  claims succeed once; duplicate idempotency keys apply once.

## 11. Assumptions and open questions

- One event is active at a time; endpoints target it implicitly.
- `max-stars-per-request` is configurable (default to be decided).
- Reward contents come from configuration; delivering the reward to the player's inventory is out of scope.
- **Open:** a team can reach 300 before it has 30 members. Following the requirements literally, it keeps
  accepting members, and late joiners can claim without contributing. The current plan follows them;
  alternative: close completed teams to new members.

## Decision log

| Date | Decision | Reason |
|---|---|---|
| 2026-10-27 | Spring Boot 4.1.2, Java 21 | current supported line, LTS JDK, virtual threads |
| 2026-10-27 | Pessimistic row locks (event row for join, team row for progress) | exact limits under concurrency, low contention per row |
| 2026-10-27 | Sequence counter instead of timestamps for tie-breaking | deterministic, no clock collisions |
| 2026-10-27 | Idempotency records in MySQL, same transaction as the change | exactly-once without distributed coordination |
| 2026-10-27 | Sharding designed but not implemented | not needed at current scale; join needs a single coordinator per event |
| 2026-10-28 | Thin `users` table (id only) | foreign-key integrity and a home for user-level data; account data stays in the account service |
| 2026-10-28 | User–Team as a `memberships` relation table, not `Member extends User` | stars and claim state belong to the relation; one user can be in teams of many events |
| 2026-10-28 | One event per team (`teams.event_id` FK) | teams are formed per event; persistent cross-event teams not needed |
| 2026-10-28 | `CHECK (member_count <= max_size)` on teams | database-level safety net for the team size limit |
