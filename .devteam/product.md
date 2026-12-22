# Product

**Team Chest** is the backend for a cooperative mobile-game event.
The full design, with its reasoning and decision log, is in `docs/DESIGN.md`. This file is the short version.

## What it does

During an event, players are grouped into teams of 30. Each player reports stars they earn, and these add
up to a team total. When a team reaches 300 stars, its chest unlocks and every member can claim the reward
once.

The API has four endpoints. Each acts on the currently active event and on the authenticated user:

- `POST /join`: put the user in a team. Teams fill one at a time, so at most one team per event has fewer
  than 30 members. Calling it again returns the same team.
- `POST /progress` `{ "stars": n }`: add stars. Capped exactly at 300; the response reports how many stars
  were applied.
- `POST /claim`: claim the chest, only after the team is completed, and only once.
- `GET /get`: the user's team and its members, ranked by stars. Ties go to whoever reached that count
  first.

## Who uses it

Game clients on mobile networks. They retry requests, and one account may play on several devices at once.
`/get` is polled and is the most frequent call.

## What matters most

1. **Correct under concurrency.** These must hold for parallel requests too: one team per user per event,
   no team over 30, only one filling team per event, star total never over 300, at most one claim per
   member.
2. **Safe retries.** `progress` and `claim` require an `Idempotency-Key`. A retry returns the original
   response and never applies twice.
3. **Security.** The user id comes only from the JWT `sub`, never from the request. Stars per request are
   bounded and requests are rate limited per user.
4. **Performance.** 1000 req/s per instance with p95 under 50 ms. Instances are stateless and Redis caches
   reads. Load tests with k6 back up these numbers.
5. **Tested.** Integration tests run against real MySQL and Redis (Testcontainers). They cover the
   reference scenarios and the concurrency guarantees above.

## Stack

Java 21, Spring Boot 4.1.2, MySQL 8 (source of truth), Redis (cache only), Docker / docker-compose.

## Out of scope / open

- Delivering the reward to the player's inventory. Reward contents come from configuration.
- Sharding is designed, not built.
- Open: a team that reaches 300 before it has 30 members still accepts new members, who can then claim. This
  follows the requirements literally; closing completed teams is the alternative.
