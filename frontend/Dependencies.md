Overview of the most important runtime libraries used in `frontend/app/`. This is not an exhaustive `package.json` dump — it's the "why this library" reference for contributors.

## Data layer

### TanStack Query

[TanStack Query](https://tanstack.com/query/latest) handles server state: request caching, background refetching, deduplication, and optimistic updates. All API calls from `src/api/` go through Query hooks. The devtools package is loaded in development.

### TanStack Router

[TanStack Router](https://tanstack.com/router/latest) owns navigation. Routes are **file-based** under `frontend/app/src/routes/` and transformed into the route tree by the `@tanstack/router-plugin/vite` Vite plugin. Nested layouts, loaders and search-param validation are defined per route file.

### Zustand

[Zustand](https://zustand.pmnd.rs/) is used for small pieces of client-only global state (UI preferences, draft form state, selected map features). Server state stays in TanStack Query.

### Zod

[Zod](https://zod.dev/) is the single source of truth for request/form schemas. Types are **inferred** from schemas, so a schema change propagates through the app automatically.

### React Hook Form

[React Hook Form](https://react-hook-form.com/) manages form state with minimal re-renders. It integrates with Zod via `@hookform/resolvers`.

## Map & charts

### Leaflet / React Leaflet

Trees, tree clusters and routes are rendered on an interactive Leaflet map via [React Leaflet](https://react-leaflet.js.org/). Leaflet handles tile layers, markers, polylines and GeoJSON overlays.

### Recharts

[Recharts](https://recharts.org/) powers the dashboard charts (sensor trends, watering-plan analytics).

## UI & styling

The reusable UI primitives live in the sibling workspace `@green-ecolution/ui` (Radix UI + Tailwind v4). See [[UI-Package]]. Icon set is [`lucide-react`](https://lucide.dev/).

## Offline / PWA

- [`vite-plugin-pwa`](https://vite-pwa-org.netlify.app/) — generates the Workbox service worker at build time
- [`workbox-window`](https://developer.chrome.com/docs/workbox/modules/workbox-window) — runtime glue between the app and the service worker (update prompts)

See [[PWA]].

## Testing

- [Vitest](https://vitest.dev/) — test runner (unit + integration)
- [Testing Library](https://testing-library.com/) — React component assertions
- [MSW](https://mswjs.io/) — mock HTTP layer for tests that exercise the data hooks

## Miscellaneous utilities

- [`date-fns`](https://date-fns.org/) — date parsing/formatting (locale-aware)
- [`immer`](https://immerjs.github.io/immer/) — immutable updates inside Zustand stores
- [`lottie-react`](https://lottiereact.com/) — animated illustrations
- [`@splidejs/react-splide`](https://splidejs.com/integration/react-splide/) — image/content slider
- [`utility-types`](https://github.com/piotrwitek/utility-types) — extra TypeScript helpers
