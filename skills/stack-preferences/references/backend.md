# Backend

## Preferences

- **Language:** TypeScript, always. One language across API, web and shared contracts.
  *Deviate when* the work lives in another ecosystem (e.g. ML in Python).
- **Server framework:** NestJS. Modules, DI and guards give every project the same structure.
  *Deviate when* it isn't a server: a one-off script needs no framework.
- **Database:** PostgreSQL. One relational database covers almost everything, `jsonb` included.
  *Add ClickHouse alongside it* for analytics over large volumes or over files in S3.
- **ORM:** Drizzle + drizzle-kit. SQL-shaped, typed, schema in TS, no codegen step.
- **Cache and locks:** Redis.
- **Jobs and queues:** BullMQ, on the same Redis.
  *Deviate to Kafka* for event streaming between services, or when events must be replayed.
- **Validation:** zod. One schema, no DTO classes written twice.
- **Config:** a zod env schema parsed at boot that throws. A missing or wrong env var fails the deploy, not a request later.
- **Auth:** better-auth.
- **API layer:** oRPC, with the contract in a shared package. The frontend never writes a URL.
  *External consumer* → export OpenAPI from the same contract.
- **LLM calls and agents:** the Anthropic SDK with its tool runner, not Vercel's AI SDK. The tool runner already handles the loop, the tools are our own code with zod schemas, and with no layer in between, new Claude features are there as they ship.

## Practices

- Controller → service → Drizzle directly. One module per domain area. No repository layer.
- Define once: enums and schemas live once in the shared contracts package, and everything derives from them.
- Migrations are generated SQL files, committed, reviewed in the PR and run pre-deploy. Never `drizzle-kit push`.
- `timestamptz` only. `snake_case` in the database, `camelCase` in TS.
- PATCH: an absent field means don't touch, `null` means clear. Responses always include every field; empty is `null`.
- Every error has a stable `code` that the frontend translates to text. `message` is English, for developers.
