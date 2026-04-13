The backend is configured through a YAML file **or** environment variables. Environment variables take precedence and follow the prefix `GE_` with `_` as the key separator, e.g. `server.database.username` ⇔ `GE_SERVER_DATABASE_USERNAME`.

The canonical reference lives in the monorepo at [`config/config.default.yaml`](https://github.com/green-ecolution/green-ecolution/blob/main/config/config.default.yaml).

## Where the config is loaded from

The application reads `config/config.<env>.yaml` on startup. `<env>` is selected by the `ENV` environment variable (defaults to `dev`). A typical repo layout:

```
config/
├── config.default.yaml   # tracked defaults
├── config.dev.yaml       # local development
├── config.stage.yaml     # stage deployment
└── config.prod.yaml      # production deployment
```

## Dashboard

| Key               | Description                      | Example                     |
| ----------------- | -------------------------------- | --------------------------- |
| `dashboard.title` | Title displayed on the dashboard | `Green Ecolution Dashboard` |

## Server

| Key                        | Description                              | Example                     |
| -------------------------- | ---------------------------------------- | --------------------------- |
| `server.port`              | Port the backend listens on              | `3000`                      |
| `server.development`       | Enables dev-only behavior                | `false`                     |
| `server.app_url`           | Public base URL of the app               | `http://localhost:3030`     |
| `server.logs.level`        | `debug` / `info` / `warn` / `error`      | `info`                      |
| `server.logs.format`       | `console` / `text` / `json`              | `text`                      |

### Database

| Key                         | Description                          | Example                  |
| --------------------------- | ------------------------------------ | ------------------------ |
| `server.database.host`      | Database host                        | `localhost`              |
| `server.database.port`      | Database port                        | `5432`                   |
| `server.database.username`  | Username                             | `postgres`               |
| `server.database.password`  | Password                             | `super_secret_password`  |
| `server.database.name`      | Database name                        | `green_ecolution_db`     |

## Authentication (OIDC / Keycloak)

| Key                                           | Description                          | Example                                                                              |
| --------------------------------------------- | ------------------------------------ | ------------------------------------------------------------------------------------ |
| `auth.oidc_provider.enable`                   | Enable OIDC auth                     | `true`                                                                               |
| `auth.oidc_provider.base_url`                 | OIDC base URL                        | `https://auth.green-ecolution.de`                                                    |
| `auth.oidc_provider.domain_name`              | Realm name                           | `green-ecolution-dev`                                                                |
| `auth.oidc_provider.auth_url`                 | Authorization endpoint               | `.../realms/green-ecolution-dev/protocol/openid-connect/auth`                        |
| `auth.oidc_provider.token_url`                | Token endpoint                       | `.../realms/green-ecolution-dev/protocol/openid-connect/token`                       |
| `auth.oidc_provider.public_key.static`        | Static JWT signing key               | *(secret)*                                                                           |
| `auth.oidc_provider.frontend.client_id`       | Frontend client ID                   | `green-ecolution-frontend`                                                           |
| `auth.oidc_provider.frontend.client_secret`   | Frontend client secret               | *(secret)*                                                                           |
| `auth.oidc_provider.backend.client_id`        | Backend client ID                    | `green-ecolution-backend`                                                            |
| `auth.oidc_provider.backend.client_secret`    | Backend client secret                | *(secret)*                                                                           |

See [[OIDC Provider]] for the full OIDC integration (realm setup, roles, custom attributes).

## Routing

| Key                                        | Description                                | Example                                    |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `routing.enable`                           | Enable route planning                      | `true`                                     |
| `routing.start_point`                      | `[lon, lat]` — vehicle depot start         | `[9.434764259345679, 54.768731253913806]`  |
| `routing.end_point`                        | `[lon, lat]` — vehicle depot end           | `[9.434764259345679, 54.768731253913806]`  |
| `routing.watering_point`                   | `[lon, lat]` — refill location             | `[9.434764259345679, 54.768731253913806]`  |
| `routing.valhalla.host`                    | Valhalla base URL                          | `http://localhost:8002`                    |
| `routing.valhalla.optimization.vroom.host` | Vroom endpoint paired with Valhalla        | `http://localhost:2525`                    |
| `routing.ors.host`                         | OpenRouteService base URL                  | `http://localhost:8080/ors`                |
| `routing.ors.optimization.vroom.host`      | Vroom endpoint paired with ORS             | `http://localhost:2525`                    |

## S3 / MinIO

| Key                               | Description                       | Example                      |
| --------------------------------- | --------------------------------- | ---------------------------- |
| `s3.enable`                       | Enable S3 integration             | `true`                       |
| `s3.endpoint`                     | Endpoint                          | `s3.green-ecolution.de`      |
| `s3.region`                       | Region                            | `us-east-1`                  |
| `s3.use_ssl`                      | Use HTTPS                         | `true`                       |
| `s3.route-gpx.bucket`             | Bucket for generated GPX files    | `routes-gpx`                 |
| `s3.route-gpx.accessKey`          | Access key                        | `routes-gpx`                 |
| `s3.route-gpx.secretAccessKey`    | Secret                            | *(secret)*                   |

## Map

| Key          | Description                  | Example                                   |
| ------------ | ---------------------------- | ----------------------------------------- |
| `map.center` | `[lat, lon]` map center      | `[54.792277136221905, 9.43580607453268]`  |
| `map.bbox`   | `[south, west, north, east]` | `[54.714822, 9.285796, 54.860127, 9.583800]` |

## MQTT (TTN)

| Key              | Description                      | Example                               |
| ---------------- | -------------------------------- | ------------------------------------- |
| `mqtt.enable`    | Enable MQTT ingestion            | `true`                                |
| `mqtt.broker`    | MQTT broker URL                  | `eu1.cloud.thethings.industries:1883` |
| `mqtt.client_id` | Client ID                        | `tree-sensor`                         |
| `mqtt.username`  | Broker username                  | `sgr-students@zde`                    |
| `mqtt.password`  | Broker password                  | *(secret)*                            |
| `mqtt.topic`     | Subscribed topic                 | `v3/sgr-students@zde/devices/+/up`    |
