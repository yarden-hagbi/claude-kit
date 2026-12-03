# Observability

Logging and redaction ship with the first commit. Everything else is added when its trigger comes.

## Preferences

- **Logging:** pino, through `nestjs-pino` as Nest's logger. Structured JSON, and every line knows which request it belongs to.
- **Where logs live:** Railway. They are already there, with nothing to set up.
  *Move them to Better Stack* when you need logs older than Railway keeps.
- **Error tracking:** Better Stack, through the Sentry SDK, on the API and the web. Errors and uptime alerts in one place, and since the SDK is Sentry's, moving to Sentry stays easy.
  *Add it* when the first user who isn't you starts using the app.
- **Uptime:** Better Stack, checking the app from outside through its public domain. Railway's health check only gates a deploy; it doesn't tell you the app went down.
  *Add it* when the first user who isn't you starts using the app.
- **Tracing:** OpenTelemetry, into Railway. Built in, with no other provider.
  *Add it* when a slow request can't be explained from the logs. *Move to Better Stack* when traces must be kept longer than Railway keeps them.
- **Metrics and alerts:** Railway. No separate metrics tool.
- **Database backups:** Railway's scheduled backups.
  *Add them* when the first user who isn't you starts using the app.
- **Product analytics:** PostHog. Events, funnels and session replay in one tool.
  *Add it* with the first real users.

## Practices

- Every log line carries a request id, and the user and account once auth has run, so all the lines of one request can be found together.
- Logs are in the format Railway parses, so they can be searched by field. Pretty-printing is for local dev only.
- Redact secrets and personal data (auth headers, cookies, passwords, tokens) from the first commit.
- Error reports from the web point at the source code, not at the minified bundle.
- Once there is real data, alert on Postgres disk usage and API memory. A full disk stops Postgres with no warning.
- Analytics events are named for what you want to measure, and never carry user content. Session replay masks what users type.
