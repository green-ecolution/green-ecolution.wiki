The backend is packaged as a Docker image. The prebuilt image lives in the GitHub Container Registry:

```bash
docker pull ghcr.io/green-ecolution/green-ecolution/backend:latest
```

To start the container standalone:

```bash
docker run -d -p 3000:3000 --name ge-backend \
  -v $PWD/config:/config \
  -e ENV=prod \
  ghcr.io/green-ecolution/green-ecolution/backend:latest
```

For the full stack, use `make run/docker` at the repo root — it starts `compose.yaml` (infrastructure) and `compose.app.yaml` (backend + frontend) together, wired through Traefik.

## Dockerfile overview

`backend/Dockerfile` is a multi-stage build:

1. **`preparer_go`** — `golang:1.26-alpine`. Installs `make`, `git`, `geos-dev`, `build-base`, `proj-dev` (CGO prerequisites), downloads Go modules.
2. **`builder`** — same base. Runs `go build -ldflags …` with build-time metadata (`APP_VERSION`, `APP_GIT_COMMIT`, `APP_GIT_BRANCH`, `APP_GIT_REPOSITORY`, `APP_BUILD_TIME`).
3. **`runner`** — `alpine:3.23`. Non-root user `gorunner`, runtime libraries `geos proj curl`, entrypoint `/app/backend`. Exposes port 3000.

## Frontend embedding

Outside the Dockerfile: the root `Makefile` copies the built frontend from `frontend/app/dist/` into `backend/frontend/dist/` before compiling. The Go binary embeds that directory with `go:embed` and serves it on the root path. The Dockerfile expects the embedded assets to already be present in the build context — the image build in `build-and-push.yaml` uses the `backend/` context which contains them after the frontend build step.

## Configuration

The container expects a config directory (`config/config.<env>.yaml`) mounted or baked in, plus `GE_*` environment variables for secrets. See [[Configuration]].
