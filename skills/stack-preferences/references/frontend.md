# Frontend

## Preferences

- **Framework and build:** React + Vite, a client-side SPA. Most apps sit behind auth, where SSR buys nothing and costs a Node server.
  *Deviate when* public pages need SEO: a content or marketing site → Astro; an app that needs SSR → TanStack Start. Not Next.js.
- **Routing:** TanStack Router, file-based. Routes, params and search params are typed, and search params are validated with zod.
- **Server state:** TanStack Query, through oRPC's TanStack Query integration. Query keys and options come from the contract, never written by hand.
- **Client state:** none by default. Server state lives in Query, URL state in the router, UI state in `useState`.
  *Shared client state across distant parts of the tree* → Zustand.
- **URL state:** filters, search, sort and pagination live in the URL, through the router's typed search params. A filtered view is a link someone can paste.
- **Forms:** react-hook-form + `zodResolver`.
- **Tables:** TanStack Table with the shadcn data-table pattern. Headless, MIT, and built from the components already in the project.
  *Deviate to AG Grid when* the table is the product: spreadsheet-like editing, very large data, grouping, pivoting or Excel export. Grouping, pivoting and export are Enterprise, paid per developer; know that before depending on them.
- **Styling and components:** Tailwind (CSS-first `@theme` config) + shadcn/ui.
- **Icons:** lucide, the set shadcn uses.
- **Toasts:** sonner, through shadcn.
- **Charts:** shadcn charts (Recharts underneath).
- **Dates:** date-fns.
- **Auth client:** better-auth's React client, matching better-auth on the backend.
- **i18n:** i18next with typed keys, always, even with one language.

## Practices

- **Use a maintained library before writing your own.** Before writing a component, hook or util for a solved problem (dates, forms, tables, URL state, toasts, drag and drop), look for a library and use it. Hand-rolled code for a solved problem is code you have to own.
- Choose the design library before the first screen and stay inside it. Add components with the shadcn CLI; don't mix in a second component library.
- Forms validate with the same zod schema the API uses, imported from the shared contracts package.
- One global error handler on the Query client turns every error's `code` into text with ``t(`errors.${code}`)`` and shows it in a toast. Never show `message` to users.
- Web and API share one origin. The client calls a relative path and Vite's dev proxy forwards it locally, so there is no API URL env var and no CORS.
- Self-host fonts with `@fontsource-variable/*`, set as the default in `@theme`.
- Folders by feature. A feature is named like its backend module; code moves to a shared folder only once a second feature needs it.

```
src/
  routes/                  # TanStack Router files; thin, they compose features
  features/<feature>/
    components/
    hooks/                 # queries, mutations, feature logic
    schemas.ts             # only what isn't in the shared contracts
  components/
    ui/                    # shadcn, added by the CLI
    <shared>.tsx           # app-wide components used by 2+ features
  hooks/                   # app-wide hooks
  lib/                     # oRPC client, query client, i18n setup, utils
  locales/<lang>/          # common.json, errors.json, <feature>.json
```

- If the app will be used on a phone, build that surface mobile-first from the start.
- Offline/PWA is decided before the data layer is built, not added later: it changes the data layer (persisted Query cache, a queue of writes).

### i18n

- No hardcoded UI strings. Locale files are split by namespace: `common`, `errors`, one per feature.
- Typed keys make a typo or a missing key a compile error. Every error `code` needs an `errors` entry, so a new code without text fails the build.
- With one language: one bundled locale, no language detector, no fallback, no switcher.

### RTL (when the app is in Hebrew or another RTL language)

Set all of it in the first commit, before there is any UI. Retrofitting RTL is expensive.

- `<html lang="he" dir="rtl">` and Radix's `<DirectionProvider dir="rtl">`.
- Logical Tailwind classes only (`ms-`/`me-`, `ps-`/`pe-`, `start-`/`end-`, `text-start`/`text-end`), enforced by a lint rule from day one. Without it, physical classes creep back in.
- `<Ltr>` / `<Rtl>` components (`<bdi dir="ltr">` / `<bdi dir="rtl">`) around mixed-direction content: phone numbers, emails, ids, URLs, English names inside Hebrew.
- Font: Heebo, self-hosted. Its Latin glyphs are based on Roboto, so English inside Hebrew doesn't look out of place.
