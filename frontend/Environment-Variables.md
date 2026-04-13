Environment variables consumed by the frontend at **build time** (Vite `define` / `import.meta.env`) and at **dev time** (Vite proxy / plugins).

## Build-time variables

These are read inside `frontend/app/vite.config.ts` and injected into the bundle:

| Name                   | Description                                                                                 | Default                                                                 |
| ---------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `APP_VERSION`          | Version string embedded in the app (`__APP_VERSION__`)                                      | `npm_package_version`                                                   |
| `VITE_APP_CITY`        | City label used in the UI (`__APP_CITY__`)                                                  | `Stadt Flensburg`                                                       |
| `VITE_BACKEND_BASEURL` | Base URL the browser uses to reach the backend; also selects the dev-server proxy target   | `/api-local` (during `pnpm dev`), `/api` (in the production Docker build) |

## Dev-server variables

Used only while running `pnpm dev`:

| Name                  | Description                                                                             |
| --------------------- | --------------------------------------------------------------------------------------- |
| `APP_HOST`            | Host the Vite proxy forwards `/api-local` to (defaults to `localhost`)                  |
| `USE_TRAEFIK`         | When set (e.g. by `make run/dev`), Vite proxies `/api` through Traefik on port `3030`   |

## Proxy targets

The Vite dev server rewrites `/api-*` paths to different backends:

| Request path   | Proxied to                                           | When to use                                        |
| -------------- | ---------------------------------------------------- | -------------------------------------------------- |
| `/api-local`   | `http://${APP_HOST}:3000/api`                        | Default — backend running locally                  |
| `/api-stage`   | `https://app.stage.green-ecolution.de/api`           | `pnpm dev:remote` or manual override               |
| `/api`         | `http://localhost:3030` (Traefik)                    | Used when `USE_TRAEFIK=1` — set by `make run/dev`  |

Select the target with `VITE_BACKEND_BASEURL`, e.g.:

```bash
VITE_BACKEND_BASEURL=/api-stage pnpm dev
```

## Production build

The `frontend/Dockerfile` sets `VITE_BACKEND_BASEURL=/api` so the served bundle calls the backend on the same origin (ingress/Traefik routes `/api` to the backend pod).
