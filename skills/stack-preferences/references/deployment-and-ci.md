# Deployment and CI/CD

## Preferences

- **Host:** Railway, for every service and database. One platform, learned once; follow its current docs and defaults rather than configuring around them.
- **Topology:** a `web` service running Caddy is the only thing exposed to the internet. It serves the SPA build and proxies `/api` to the `api` service over Railway's private network. The API, Postgres and Redis get no public domain.
- **Domains:** the custom domain goes on `web` only. One origin, so no CORS and no API URL in the frontend.
  *External API consumers* → give `api` its own subdomain (`api.example.com`). The web app keeps calling `/api` through Caddy.
- **Infrastructure as code:** one `.railway/railway.ts` describes the whole project: services, databases, variables, domains, health checks.
- **Environments:** `production` only.
  *Turn on PR environments* when a PR needs a live copy to check. *Add `staging`* when someone outside needs a stable place to look that isn't production.
- **CI/CD:** GitHub Actions for CI. Railway deploys `main` itself, with *Wait for CI* on, so a commit is deployed only after its checks pass.

## Practices

```
.railway/railway.ts                 # the whole Railway project
.github/workflows/ci.yml            # checks, on PRs and on push to main
.github/workflows/railway-config.yml  # applies railway.ts: plan on PR, apply on merge
```

- CI runs on every PR and on push to `main` (Wait for CI needs the push trigger): install with the pnpm cache, Biome once from the root, then typecheck and build through turbo, only for packages the PR changed (`--affected`) on PRs. What tests run is decided in `testing.md`.
- Infrastructure changes go through a PR like code, with the official `railwayapp/config` action. Omitting a resource from `railway.ts` deletes it, so read the destroy lines in the plan.
- Secrets never go in git. In `railway.ts` an existing secret stays `preserve()`; credentials are reference variables (`${{Postgres.DATABASE_URL}}`), so a rotation doesn't break a service. The only GitHub secret is `RAILWAY_TOKEN`, for the IaC workflow.
- Migrations run as the API's pre-deploy command. A failed migration fails the deploy, and the old version keeps serving.
- Every service has a health check (`/health` on the API). Railway switches traffic only after the new deployment passes it.
- API changes are backward compatible (expand, then contract). `web` and `api` don't deploy at the same instant, and open browsers keep running the old bundle.
