## Prerequisites

- [Node.js 24](https://nodejs.org/en) (the `.node-version` file is picked up by [fnm](https://github.com/Schniz/fnm), [nvm](https://github.com/nvm-sh/nvm), and Volta)
- [pnpm 10](https://pnpm.io/) — easiest via `corepack enable`
- [Docker](https://www.docker.com/) — required to run the backend and generate the backend client

`fnm use` inside `frontend/` will select the Node version defined by `.node-version`.

> [!NOTE]
> The frontend is part of the [monorepo](https://github.com/green-ecolution/green-ecolution). All frontend commands are run from the `frontend/` directory. See [[Workspaces]] for the workspace layout.

## Install

```bash
cd frontend
pnpm install
```

A `preinstall` guard rejects `yarn install` / `npm install`.

## Generate the backend client

The `@green-ecolution/backend-client` package wraps the TypeScript client generated from the backend's OpenAPI spec. The raw `swagger.json` is committed to `frontend/packages/backend-client/`, so a basic `pnpm install && pnpm build` works without network access.

Regenerate it when the backend API changes:

```bash
# From frontend/
pnpm generate:local   # copy ../../backend/docs/swagger.json and regenerate
pnpm generate         # fetch from https://app.stage.green-ecolution.de
pnpm generate:stage   # alias of pnpm generate
```

See [[Backend-Client]] for the full pipeline.

## Run the dev server

```bash
cd frontend
pnpm dev
```

Vite listens on `http://localhost:5173` by default.

### Connecting to a backend

The dev server proxies API calls. `VITE_BACKEND_BASEURL` selects the target:

| Value          | Proxies `/api-*` to                              | When to use                            |
| -------------- | ------------------------------------------------ | -------------------------------------- |
| `/api-local`   | `http://localhost:3000/api` (default)            | Backend started via `make run/live`    |
| `/api-stage`   | `https://app.stage.green-ecolution.de/api`       | Work against the shared stage backend  |
| `/api`         | `http://localhost:3030` (through Traefik)        | Used automatically by `make run/dev`   |

Example:

```bash
VITE_BACKEND_BASEURL=/api-stage pnpm dev
# or equivalently:
pnpm dev:remote
```

### Full-stack dev via `make run/dev`

The recommended setup starts infrastructure (Keycloak, Postgres, MinIO, Valhalla, Vroom) via Traefik alongside the backend and the Vite dev server:

```bash
# From the repo root
make run/dev
```

With Porkbun DNS keys in `.env`, the app is reachable over HTTPS at `https://<your-ip>.green-ecolution.dev:3443`, which also allows PWA testing on mobile. Without the keys it falls back to `http://localhost:3000`. See the project `README.md` for details.

## Testing

```bash
pnpm test          # Vitest (watch)
pnpm test:run      # single run (CI)
pnpm test:ui       # Vitest UI
pnpm test:coverage # coverage report
```

Unit tests use [Vitest](https://vitest.dev/) + [Testing Library](https://testing-library.com/), and API calls are mocked with [MSW](https://mswjs.io/).

## Storybook

The `@green-ecolution/ui` package ships with Storybook:

```bash
pnpm storybook         # dev server on port 6006
pnpm build-storybook   # static build
```

See [[UI-Package]].

## PWA / Service Worker

The service worker is **disabled in `vite dev`** (`devOptions.enabled: false` in `vite.config.ts`) to avoid conflicts with HMR. Test PWA behavior against the production bundle:

```bash
pnpm --filter frontend build
pnpm --filter frontend preview
```

More details: [[PWA]].
