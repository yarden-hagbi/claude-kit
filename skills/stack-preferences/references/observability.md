# Observability

Logging and redaction ship with the first commit. Everything else is added when its trigger comes. Health checks are in `deployment-and-ci.md` and the env schema is in `backend.md`.

## Preferences

- **Logging:** pino, through `nestjs-pino` as Nest's logger. Structured JSON, and every line knows which request it belongs to.
- **Where logs live:** Railway's own logs. They are already there, searchable by field, and need no setup.
  *Move them to Better Stack* when you need logs older than Railway keeps (a few days, by plan).
- **Error tracking:** Better Stack, through the Sentry SDK (`@sentry/nestjs` on the API, `@sentry/react` on the web). It sits in the same place as uptime and its alerts, and its free tier is larger. The SDK is Sentry's, so moving to Sentry only means changing the DSN.
  *Add it* when the first user who isn't you starts using the app.
- **Uptime:** Better Stack, checking `/health` through the public domain, so Caddy and the API are both checked. Railway's health check only gates a deploy. It doesn't tell you the app went down.
  *Add it* when the first user who isn't you starts using the app.
- **Tracing:** an OpenTelemetry SDK exporting to Railway Tracing. When tracing is on for a service, Railway injects the `OTEL_*` variables, so the SDK needs no endpoint config.
  *Add it* when a slow request can't be explained from the logs. *Move to Better Stack* when traces must be kept longer than Railway keeps them.
- **Metrics and alerts:** Railway's metrics and observability dashboard, with no separate metrics tool.
- **Product analytics:** PostHog. Events, funnels and session replay in one tool, and its free tier covers a small app.
  *Add it* with the first real users.

## Practices

- Every log line carries a request id. Take it from Railway's `X-Railway-Request-Id` header, so a line matches Railway's network logs, and fall back to `randomUUID()` (`pinoHttp.genReqId`).
- Once auth has run, `logger.assign({ userId, accountId })`, with `assignResponse: true`, so every later line of the request says who made it, the `request completed` line included.
- Railway parses a single-line JSON log with a `message` field and a string `level`. Set pino's `messageKey: 'message'` and a `formatters.level` that returns the label. Use `pino-pretty` only locally.
- Redact from day one. `nestjs-pino` logs request headers by default, so without redaction users' tokens sit in the logs. Put pino's `redact` paths on `req.headers.authorization`, `req.headers.cookie`, `res.headers["set-cookie"]` and password and token fields.
- Upload the web build's source maps to the error tracker in the deploy, so a browser stack trace points at the source and not at the minified bundle.
- Once there is real data, set Railway monitors on the Postgres volume's disk usage and on the API's memory. A full disk stops Postgres with no warning.
- In PostHog, send named events (`project_created`) for what you want to measure, on top of autocapture. No user content goes in event properties, and session replay masks input fields.
