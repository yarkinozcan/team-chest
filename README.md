# Team Chest

Backend service for **Team Chest**, a cooperative event in a mobile game. During an event, players are
grouped into teams of 30. Every star a player earns counts toward the team's total, and when a team reaches
300 stars its chest unlocks. Each member can then claim the reward once.

The service must stay correct while thousands of players join, report progress and claim rewards at the same
time. Clients are on unreliable mobile networks and retry requests, and one account can play on several
devices at once.

> **Status:** design phase. The architecture is written down in [`docs/DESIGN.md`](docs/DESIGN.md). The
> implementation has not started yet.

## How it works

### The rules

- A player belongs to **at most one team per event**.
- Teams hold at most **30 members** and fill one at a time, so each event has at most one team that is not
  full.
- A team's total is capped at **exactly 300 stars**. A request that would cross the cap is partly applied,
  and the response says how many stars counted.
- A member can claim the chest **only after** their team reaches 300, and **only once**.
- Members are ranked by stars. When two members have the same count, the one who reached it first ranks
  higher.

### API

Every endpoint acts on the currently active event and on the user identified by the JWT
(`Authorization: Bearer <token>`). No endpoint accepts a user id as input.

| Endpoint | What it does |
|---|---|
| `POST /join` | Puts the user in a team. Calling it again returns the same team. |
| `POST /progress` | Body `{ "stars": n }`. Adds stars to the user and the team, up to the 300 cap. Requires an `Idempotency-Key` header. |
| `POST /claim` | Claims the chest reward once the team is complete. Requires an `Idempotency-Key` header. |
| `GET /get` | Returns the user's team and its ranked members. |

Errors use RFC 9457 Problem Details with a stable `code`, for example `TEAM_COMPLETED`, `CHEST_LOCKED`,
`ALREADY_CLAIMED` or `NOT_JOINED`.

### Correctness under concurrency

Each write is one short MySQL transaction:

- **Join** locks the event row, so team assignment is serialized per event. No team can go over 30, and
  only one team is ever filling. The primary key `(event_id, user_id)` on memberships makes double joins
  impossible.
- **Progress** locks only the team's row. Writes are serialized within one team of at most 30 players,
  which keeps contention low and makes the 300 cap exact.
- **Claim** is a single conditional `UPDATE`, so two parallel claims cannot both succeed.
- **Ranking ties** use a per-team sequence counter instead of timestamps, so the order is deterministic.

### Retries and multiple devices

`/progress` and `/claim` require an `Idempotency-Key`. The key and the response are stored in the same
transaction as the change. A retry with the same key gets the original response and the change is not
applied a second time. Reusing a key with a different body is rejected. `/join` is idempotent by itself.

### Performance

The target is 1000 req/s per instance with p95 latency under 50 ms. Instances are stateless and scale
horizontally. Redis caches team snapshots for the frequently polled `/get` and is invalidated after each
commit. MySQL stays the source of truth, and the service falls back to it if Redis is down. Load tests use
k6.

## Tech stack

- Java 21, Spring Boot 4.1.2 (virtual threads)
- MySQL 8, the source of truth
- Redis, a read cache
- Spring Security OAuth2 Resource Server (JWT)
- Docker / docker-compose
- JUnit and Testcontainers (real MySQL and Redis in integration tests), k6 for load tests

## Repository structure

```
.
├── docs/
│   └── DESIGN.md      Design notes: domain model, API, schema, concurrency, caching, testing, decision log
├── .devteam/          Configuration for the AI dev team that builds this project
│   ├── product.md     Short product description the team works from
│   ├── standards.md   Coding standards the reviewer enforces
│   ├── config.json    Roles, models, test/format commands, limits
│   └── modules/       Module ownership (filled in as the code grows)
├── .gitignore
└── README.md
```

The application code, docker-compose setup and run instructions will be added here as the implementation
lands.

## Design document

[`docs/DESIGN.md`](docs/DESIGN.md) is the main reference. It covers the domain model and its invariants, the
storage schema, the locking strategy for each endpoint, idempotency, security, caching, scaling (including a
sharding plan), the testing plan, open questions and a dated decision log.
