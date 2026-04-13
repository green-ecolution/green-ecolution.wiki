## Why a plugin system?

The way trees are managed differs between municipalities — data structures, business rules, import formats, and workflows vary. Rather than bake every variation into the core, Green Ecolution exposes a **runtime plugin system** so municipalities can ship their own extensions without forking the codebase.

![image](https://github.com/user-attachments/assets/95f8cd16-e2c9-4873-8fce-e82c4c3d4f6a)

## Runtime registration

The backend exposes an endpoint where plugins register themselves at startup. Registration authenticates the plugin using a dedicated Keycloak client (`client_id` + `client_secret`); on success the plugin receives:

- an **access token** for subsequent API calls (short-lived, refreshed automatically by the helper package),
- a **provider** key (unique slug) identifying which entities the plugin owns,
- an **additional information** object — free-form `map[string]any` the plugin can use to expose metadata.

### Heartbeat

Registered plugins must send a heartbeat periodically. If a plugin misses the heartbeat window it is marked inactive and removed from the registry. A plugin may deregister itself proactively by calling the unregister endpoint.

### Parameters

| Parameter            | Description                                                                               |
| -------------------- | ----------------------------------------------------------------------------------------- |
| **Slug**             | URL fragment the plugin is served under (e.g. `/api/v1/plugin/<slug>`).                   |
| **Name**             | Human-readable name.                                                                      |
| **Version**          | Plugin version (used for compatibility checks).                                           |
| **Description**      | Short description.                                                                        |
| **Plugin Host Path** | Public URL of the plugin (e.g. `https://plugin.xyz.com`).                                 |

## Reverse proxy

Requests to `https://app.green-ecolution.de/api/v1/plugin/<slug>/<path>` are transparently forwarded to the registered plugin's host path. Example:

```
GET https://app.green-ecolution.de/api/v1/plugin/csv_import/import
→ GET https://csv.example.com/import
```

This lets a plugin expose its own HTTP API under the main application's domain, re-using the session and auth context.

## Backend SDK

A Go helper package is available at `github.com/green-ecolution/green-ecolution/backend/pkg/plugin`. It handles:

- **Automatic registration** — announce the plugin on startup.
- **Heartbeat** — send regular keep-alive signals.
- **Authentication & token refresh** — transparent OAuth2 client-credentials flow.

Install:

```bash
go get github.com/green-ecolution/green-ecolution/backend/pkg/plugin
```

Plugins can also be written in other languages by implementing the `POST /api/v1/plugin` registration and heartbeat endpoints directly — the contract is documented in the Swagger UI at `/api/v1/swagger/`.

## Frontend integration

The frontend ships an npm package [`@green-ecolution/plugin-interface`](https://www.npmjs.com/package/@green-ecolution/plugin-interface) (source under `frontend/packages/plugin-interface/`). It provides:

- `PluginProvider` — a React context provider that hands the host app's auth token down to plugin components.
- `usePluginContext` — a hook plugins use to obtain the access token for API calls.

```tsx
import { usePluginContext } from "@green-ecolution/plugin-interface"

export function MyPluginComponent() {
  const { authToken } = usePluginContext()
  // use authToken to call /api/v1/...
}
```

> [!IMPORTANT]
> **Runtime loading of third-party React bundles is currently not enabled.**
> Module Federation support was removed from the host app in commit `dc6cb0a8 chore(frontend): revert vite 8 and remove module federation`. The backend plugin mechanism (registration, heartbeat, reverse proxy, `@green-ecolution/plugin-interface`) is still in place and works for any plugin that exposes its own UI under its own host. A future replacement mechanism for loading plugin UIs inside the host app is under consideration — until then, a plugin's UI lives at its own domain and is iframed or linked into the main app.

## Related pages

- [[OIDC Provider]] — how plugin clients are modeled in Keycloak.
- [[Endpoints and Swagger]] — finding the plugin registration endpoint.
