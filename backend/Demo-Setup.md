## Hosted demo instance

A public demo is running at <https://demo.green-ecolution.de>. It lets you create trees, clusters, and watering plans without setup. Caveats:

- **Auth and MQTT are disabled** — a stub user is used and no live sensor data is ingested.
- The database is reset **every day**.

## Run a demo locally

The easiest way to get the full stack on your machine is the `run/docker` target from the [monorepo](https://github.com/green-ecolution/green-ecolution). It builds the current backend and frontend images and brings up the infrastructure in one go:

```bash
git clone https://github.com/green-ecolution/green-ecolution.git
cd green-ecolution
make run/docker
```

What this runs:

- `compose.yaml` — infrastructure (Postgres/PostGIS, Keycloak, MinIO, Valhalla, VROOM, pgAdmin, Traefik).
- `compose.app.yaml` — the backend and frontend containers, wired together via Traefik.

The app is reachable at `http://localhost:3000`. With Porkbun DNS keys in `.env`, it runs on HTTPS via Let's Encrypt at `https://<your-ip>.green-ecolution.dev:3443`.

## Disabling optional features

Some integrations can be toggled off via config keys (see [[Configuration]]). Useful when you don't want to host every dependency:

| Flag                          | What it controls                          | Default (compose) |
| ----------------------------- | ----------------------------------------- | ----------------- |
| `auth.oidc_provider.enable`   | Keycloak login; disables protected routes | `true`            |
| `mqtt.enable`                 | TTN/MQTT sensor ingestion                 | `false`           |
| `routing.enable`              | Valhalla/VROOM route planning             | `true`            |
| `s3.enable`                   | GPX upload to MinIO                       | `true`            |

Set them via `GE_*` environment variables in `compose.app.yaml` or via a custom `config/config.demo.yaml`.

## Data seeding

After the stack is up:

```bash
make migrate/up
make seed/up
```

`seed/up` loads the demo dataset (regions, test trees and clusters, a handful of vehicles/users) so the UI has something to display. See [[Seeding data]].
