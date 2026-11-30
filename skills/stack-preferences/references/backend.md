# Backend

## Choices

- **TypeScript, always.** One language across API, web and shared contracts.
  *Deviate when* the work lives in another ecosystem (e.g. ML in Python).
- **NestJS for every server.** Modules, DI and guards give every project the same structure.
  *Deviate when* it isn't a server: a one-off script needs no framework.
- **PostgreSQL.** One relational database covers almost everything, `jsonb` included.
  *Add ClickHouse alongside it* for analytics over large volumes or over files in S3.
- **Drizzle + drizzle-kit, never Prisma.** SQL-shaped, typed, schema in TS, no codegen step.
- **Redis for cache.**
- **BullMQ for jobs and cron**, on the same Redis.
  *Deviate to Kafka* for event streaming between services, or when events must be replayed.
- **zod for validation, never class-validator.** One schema, no DTO classes written twice.
- **Config: a zod env schema parsed at boot that throws.** A missing or wrong env var fails the deploy, not a request later.
- **better-auth.**
- **oRPC**, with the contract in a shared package. The frontend never writes a URL.
  *External consumer* → export OpenAPI from the same contract.

## Practices

- Controller → service → Drizzle directly. One module per domain area. No repository layer.
- Define once: enums and schemas live once in the shared contracts package, and everything derives from them.
- Migrations are generated SQL files, committed, reviewed in the PR and run pre-deploy. Never `drizzle-kit push`.
- `timestamptz` only. `snake_case` in the database, `camelCase` in TS.
- PATCH: an absent field means don't touch, `null` means clear. Responses always include every field; empty is `null`.
- Every error has a stable `code` that the frontend translates to text. `message` is English, for developers.
- `/health` sits outside the `/api` prefix.
