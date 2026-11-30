# Monorepo and tooling

## Preferences

- **Repo layout:** a monorepo when an API and a web app share contracts. One repo, one PR for a change that crosses both.
  *Deviate when* it's a single app with no shared package: a plain single repo.
- **Package manager:** pnpm. Its strict `node_modules` stops a package from importing what it didn't declare, the bug that bites in monorepos.
- **Task runner:** Turborepo. It orders builds across packages and runs the dev loop from one command.
- **TypeScript config:** a root `tsconfig.base.json` with the shared settings; every app and package extends it.
- **Lint and format:** Biome, for both. One tool, one config. Some frameworks need local settings that differ, set per app with Biome's `overrides`.
- **Local services:** one `docker-compose.yml` for what runs locally (Postgres, Redis, ...), grouped under the project's `name:`. The apps run on the host, so HMR works.

## Practices

```
apps/
  api/                 # NestJS
  web/                 # Vite
packages/
  contracts/           # zod schemas, enums, oRPC contracts
tsconfig.base.json
biome.json
turbo.json
pnpm-workspace.yaml
docker-compose.yml
.node-version
```

- Internal dependencies use `workspace:*`.
- No `packages/config`: a root file does the job. No `packages/db`: only the API touches the database, so the schema lives in `apps/api`.
- Declare each task's `env` in `turbo.json`. Otherwise the cache returns a build made with different env vars.
- Lint runs once from the root, not as a turbo task per package.
- Pin the runtime in the project: `.node-version`, plus `engines.node` and `packageManager` in the root `package.json`, so every machine and CI run the same versions.

### `packages/contracts`

The shared package that "define once" in `backend.md` refers to.

```
packages/contracts/src/
  enums.ts             # closed enums, the one source of truth
  errors.ts            # error codes and the error shape
  common.ts            # pagination, ids, timestamps
  <resource>.ts        # schemas and route contracts, one file per resource
```

- Write a closed enum as an `as const` tuple first and derive the rest from it. `pgEnum()` needs a tuple, and zod's `.options` is a plain array, so the other direction doesn't compile.

```ts
export const taskPriorities = ['low', 'medium', 'high'] as const;
export const taskPrioritySchema = z.enum(taskPriorities);
export type TaskPriority = z.infer<typeof taskPrioritySchema>;
// in the API: pgEnum('task_priority', taskPriorities)
```

- Contracts hold API shapes, not database rows. The frontend never sees a column name.
- Compile it with `tsc` to `dist` (ESM, with `.d.ts`), and don't ship raw `.ts`. Vite handles source packages; Nest and its deploy break on them, and only at deploy time. `tsc --watch` in dev; turbo's `dependsOn: ["^build"]` builds it first.

### Local dev

- One `pnpm dev` runs everything through turbo: contracts in watch mode, the API, and the web app with its proxy.
- Each app has its own `.env` and a committed `.env.example`. Each app is deployed as its own service with its own variables, and its env schema checks only those.
- A `db:seed` script is part of the setup path: it creates the first user and a little realistic data. Without it, a fresh clone with an empty database has no way to log in, and every screen is judged against an empty state.
