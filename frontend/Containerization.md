The Green Ecolution frontend is packaged as a Docker image. The prebuilt image lives in the GitHub Container Registry:

```bash
docker pull ghcr.io/green-ecolution/green-ecolution/frontend:latest
```

To start the container standalone:

```bash
docker run -d -p 80:80 --name ge-frontend \
  ghcr.io/green-ecolution/green-ecolution/frontend:latest
```

The frontend expects the backend to be reachable under `/api`. In the full compose stack, Traefik is responsible for routing `/api` to the backend container; see `compose.app.yaml` at the repo root.

## Dockerfile overview

The image is built via a two-stage Dockerfile at `frontend/Dockerfile`:

1. **`base` / `build`** — `node:25-alpine`. Installs pnpm, runs `pnpm install --frozen-lockfile`, then either `pnpm build` (prod) or `pnpm build:stage` (stage) depending on the `ENV` build arg.
2. **`runner`** — `nginx:1.29`. Serves `frontend/app/dist/` via Nginx with a SPA fallback to `index.html`.

### Build args

| Arg           | Default | Notes                                                                          |
| ------------- | ------- | ------------------------------------------------------------------------------ |
| `ENV`         | `prod`  | `dev` / `stage` switches to `pnpm build:stage`.                                |
| `BASEURL`     | `/api`  | Injected as `VITE_BACKEND_BASEURL` at build time.                              |
| `APP_VERSION` | `""`    | Version string embedded as `__APP_VERSION__` — set to the release tag in CI.   |

## Nginx configuration

The image ships a minimal `nginx.conf`:

- Listens on port 80.
- `location /status { stub_status on; }` for health checks.
- SPA fallback: `try_files $uri $uri/ /index.html;` so client-side routes like `/cluster/42` hit `index.html`.

See the [CI-CD overview](../CI-CD) for how the image is built and tagged in GitHub Actions.
