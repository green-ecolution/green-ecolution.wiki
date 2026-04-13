> [!NOTE]
> The backend is part of the [monorepo](https://github.com/green-ecolution/green-ecolution) at `backend/`. Most commands are invoked from the **repo root** via the shared `Makefile`.

## Prerequisites

- [Go](https://go.dev/) `>= 1.25` — CGO must be enabled (uses `go-geos` for PostGIS).
- [GNU Make](https://www.gnu.org/software/make/)
- [Docker](https://www.docker.com/) + Docker Compose — runs Postgres, Keycloak, MinIO, Valhalla, VROOM, pgAdmin, and Traefik.
- [pnpm 10](https://pnpm.io/) — the backend binary embeds the built frontend.

### Install build tools

```bash
make setup
```

Downloads Go modules and runs `pnpm install` for the frontend. Go tools (`air`, `sqlc`, `goose`, `swag`, `mockery`, `goverter`, `golangci-lint`) are pinned in `backend/go.mod` and invoked via `go tool <name>` — no separate install needed.

### System libraries (Linux)

PostGIS bindings need the native libraries:

<details>
<summary><b>geos</b></summary>

| Distribution | Command                       |
| ------------ | ----------------------------- |
| Arch         | `sudo pacman -S geos`         |
| Ubuntu       | `sudo apt install libgeos-dev` |
| Alpine       | `apk add geos-dev`            |
</details>

<details>
<summary><b>proj</b></summary>

| Distribution | Command                       |
| ------------ | ----------------------------- |
| Arch         | `sudo pacman -S proj`         |
| Ubuntu       | `sudo apt install libproj-dev` |
| Alpine       | `apk add proj-dev`            |
</details>

### Nix

A flake-based shell is available from the repo root:

```bash
nix develop
```

### macOS

Install dependencies via Homebrew (`brew install geos proj`). CGO is enabled by default on macOS.

### Windows

Native Windows is not supported. Use WSL2 and follow the Linux steps.

## Configuration

The default configuration is committed at `config/config.default.yaml`. Per-environment overrides live next to it (`config.dev.yaml`, `config.stage.yaml`, `config.prod.yaml`, `config.demo.yaml`).

Configuration is loaded with Viper — YAML **and** environment variables (prefix `GE_`, nested keys separated by `_`). Example: `server.database.host` ⇔ `GE_SERVER_DATABASE_HOST`. See [[Configuration]] for the full key reference.

## Infrastructure

Everything the backend depends on is defined in the root `compose.yaml`:

```bash
make infra/up     # start infrastructure (keeps volumes between restarts)
make infra/stop   # stop containers, keep volumes
make infra/down   # stop and delete volumes
```

Services started:

| Service        | Image                                            | Purpose                                                  |
| -------------- | ------------------------------------------------ | -------------------------------------------------------- |
| `db`           | `postgis/postgis:17-3.5-alpine`                  | PostgreSQL + PostGIS for the backend and Keycloak        |
| `pgadmin`      | `dpage/pgadmin4:9.14.0`                          | Web UI at `pgadmin.localhost`                            |
| `keycloak`     | `quay.io/keycloak/keycloak:26.5`                 | OIDC provider at `auth.localhost`                        |
| `storage`      | `minio/minio:RELEASE.2025-09-07T16-13-09Z`       | S3-compatible object store at `minio.localhost`          |
| `valhalla`     | `ghcr.io/gis-ops/docker-valhalla/valhalla:3.5.1` | Routing engine                                           |
| `vroom`        | `ghcr.io/vroom-project/vroom-docker:v1.15.0`     | Vehicle routing optimization                             |
| `reverse-proxy` | `traefik:v3.6.13`                               | Single entrypoint on `:3000` (HTTP) / `:3443` (HTTPS)    |

> [!TIP]
> For HTTPS with valid certificates (required to test PWA behavior on mobile devices), `make run/dev` reads Porkbun API keys from `.env` and obtains Let's Encrypt certificates via DNS-01. See the repo `README.md` and `make dns/setup` / `make dns/cleanup`.

### Database

```bash
make migrate/up        # apply migrations
make migrate/new name=add_something  # scaffold a new migration
make seed/up           # seed demo data (runs migrate/up first)
```

See [[Migrations]] and [[Seeding data]].

## Running the backend

### Full dev stack (recommended)

```bash
make run/dev
```

Starts infrastructure via Traefik, runs the backend with `air` (hot reload) on `:3030`, and runs the Vite dev server on `:5173` — both exposed through Traefik at `APP_PROTO://APP_HOST:APP_PORT`.

### Live-reload only

```bash
make run/live    # go tool air in ./backend
```

Expects a running database; start infrastructure first with `make infra/up`.

### Build and run

```bash
make build        # builds frontend + backend binary into ./bin/green-ecolution
make run
```

### Docker Compose (infrastructure + app)

```bash
make run/docker
```

Rebuilds the backend and frontend images and starts the full stack via `compose.yaml` + `compose.app.yaml`.

## Code generation

```bash
make generate         # sqlc + go generate (goverter mappers, mockery mocks, swag docs)
make generate/client  # regenerate the published Go client under backend/pkg/client
```

Run after:

- Adding/changing SQL in `backend/internal/storage/postgres/queries/`
- Adding/changing migrations
- Adding/changing entities or mappers
- Adding/changing HTTP handlers (refreshes `backend/docs/swagger.json`)
