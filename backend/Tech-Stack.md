The backend is written in [Go](https://go.dev/) — a statically typed, compiled language with lightweight goroutines, a strong standard library, and small deployment artifacts. It exposes a REST API (Fiber), consumes LoRaWAN sensor data via MQTT, and serves the compiled frontend as a single binary.

## Go version requirement

Go **`>=1.25`** (the module declares `go 1.25.0`). Go's `tool` directive is used to pin build-time CLIs directly in `backend/go.mod`:

- [air](https://github.com/air-verse/air) — live reload
- [golangci-lint](https://github.com/golangci/golangci-lint) — linter aggregator
- [goverter](https://github.com/jmattheis/goverter) — type-safe struct mapper generation
- [goose](https://github.com/pressly/goose) — database migrations
- [sqlc](https://sqlc.dev/) — SQL-to-Go query code generation
- [swag](https://github.com/swaggo/swag) — OpenAPI from Go comments
- [mockery](https://github.com/vektra/mockery) — interface mocks for tests

These are invoked via `go tool <name>` — no separate installation required.

## Runtime dependencies

Key libraries pulled in by `backend/go.mod`:

| Concern          | Library                                               | Notes                                                        |
| ---------------- | ----------------------------------------------------- | ------------------------------------------------------------ |
| HTTP framework   | [Fiber v2](https://gofiber.io/)                       | Express-like router (`gofiber/fiber/v2`, `gofiber/contrib/*`) |
| OpenAPI          | [Swaggo](https://github.com/swaggo/swag) + `gofiber/swagger` | Spec + UI at `/api/v1/swagger/`                        |
| Postgres driver  | [pgx/v5](https://github.com/jackc/pgx)                | Also exposes the `*pgx.Conn` to sqlc-generated code          |
| PostGIS geometry | [`twpayne/go-geos`](https://github.com/twpayne/go-geos) + `twpayne/pgx-geos` | CGO-backed; requires `libgeos` at runtime   |
| Auth             | [gocloak/v13](https://github.com/Nerzal/gocloak)      | Keycloak admin API + OAuth2 code flow                        |
| JWT              | `golang-jwt/jwt/v5`, `MicahParks/keyfunc/v2`          | Access token validation                                      |
| MQTT             | [`eclipse/paho.mqtt.golang`](https://github.com/eclipse/paho.mqtt.golang) | TTN subscription                                     |
| S3               | [`minio/minio-go/v7`](https://github.com/minio/minio-go) | Works with MinIO and AWS S3                                |
| Config           | [`spf13/viper`](https://github.com/spf13/viper)       | YAML + env (`GE_*`) with [mapstructure](https://github.com/go-viper/mapstructure) |
| Validation       | [`go-playground/validator/v10`](https://github.com/go-playground/validator) | Handler-level request validation (post-refactor `c9305de2`) |
| Testing          | [testify](https://github.com/stretchr/testify), [testcontainers-go](https://golang.testcontainers.org/), [mockery](https://github.com/vektra/mockery) | Unit + integration      |

## Routing services

Watering routes are planned by combining two services:

- [Valhalla](https://valhalla.readthedocs.io/) — open-source routing engine (turn-by-turn, elevation, time windows).
- [VROOM](https://github.com/VROOM-Project/vroom) — vehicle routing problem solver that orders the stops.
- [OpenRouteService](https://openrouteservice.org/) is supported as an alternative to Valhalla.

See [[Routing Logic]].

## Build & deployment

- Single binary — the compiled frontend (`frontend/app/dist/`) is copied into `backend/frontend/dist/` and embedded at build time.
- Container image: `ghcr.io/green-ecolution/green-ecolution/backend` (multi-stage Dockerfile, Alpine runner, CGO enabled).
- `flake.nix` provides a reproducible `nix develop` shell for Linux/macOS.
