# Testing

Few tests, each worth having. Test what is expensive to get wrong, not every line.

## When to write a test

- **Logic that is expensive to get wrong:** calculations, money, dates, permissions, state transitions. Write the test together with the code.
- **A bug that reached users:** the fix comes with a test that fails without it.
- **A critical flow:** once the app has real users, an e2e test for the few flows it can't live without, such as login and the main action.

Everything else is left to types, zod and a look at the running app: simple CRUD, wiring, UI components, code that only calls a library. A new project with none of the above has no tests yet, and that's fine.

## Preferences

- **Unit and integration:** Vitest, on the API and the web. One tool, and it shares Vite's config.
- **e2e:** Playwright, for critical flows only. These tests are slow and costly to maintain.
- **Tests that touch the database:** the real Postgres from `docker-compose.yml`, in a separate test database. A mocked query only proves that the mock works.

## Practices

- Test behavior, not implementation: a refactor that changes no behavior shouldn't break a test.
- No coverage target. It rewards tests nobody needs.
- Tests run through turbo, and in CI on every PR once the first one exists. e2e joins CI when it exists.
