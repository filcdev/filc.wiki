| Layer | Technology | Notes |
| --- | --- | --- |
| API | [Hono](https://hono.dev) + factories (`createFactory<Context>()`) | Each feature exports `_factory.ts`, one or more handlers, and a `_router.ts` that is mounted inside `src/index.ts`.
| Frontend | React 19 + [@tanstack/react-router](https://tanstack.com/router/latest) + Vite SSR | Route files live in `src/frontend/routes`. `@tanstack/router-plugin` keeps `route-tree.gen.ts` up to date when you run `bun dev`.
| Data fetching | [@tanstack/react-query](https://tanstack.com/query/latest) | `QueryClientProvider` is wired in `routes/__root.tsx`. Prefer hooks that wrap `apiClient` calls.
| Auth | `better-auth` (server) + `authClient.useSession()` (client) | Authentication middleware attaches the session to `Context`. Client-side hooks live in `src/frontend/utils/authentication.ts`.
| i18n | `i18next` + JSON namespaces in `public/locales/<lng>/translation.json` | Server preloads the requested locale in `src/frontend/server.tsx` and injects an `i18n` instance via the router context.
