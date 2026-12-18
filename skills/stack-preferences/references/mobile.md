# Mobile

Native apps only. A web app used on a phone is in `frontend.md`, and whatever isn't listed here is the same as there.

## Preferences

- **When to go native:** when the phone is the main surface, or the app needs what the web does poorly there: reliable push, biometrics, widgets, a store presence. Otherwise a mobile-first web app, since a native app is a second UI to build and maintain.
- **Framework:** Expo. React and TypeScript like the web, so the contracts and the knowledge carry over.
- **Navigation:** Expo Router. File-based routes, like the web.
- **Styling and components:** the platform's own controls first (sheets, pickers, switches, menus), so the app feels native; they look like the system, not the brand. What we build ourselves uses Tailwind classes, as on the web.
- **Data and auth:** the web's setup: the shared contracts package, oRPC with TanStack Query, and better-auth with its Expo plugin.
- **i18n and icons:** i18next and lucide, as on the web.

## Practices

- The app lives in the monorepo, in `apps/mobile`. It shares contracts with the web, not UI components.
- `ios/` and `android/` are generated and not committed. Native settings go in the app config.
- A native app has no origin, so unlike the web it needs an API URL env var.
- In an RTL app, force RTL in the native build from the first commit, so the layout doesn't depend on the phone's language.
- Old versions stay on phones for months, so API changes stay compatible with them.
