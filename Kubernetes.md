Green Ecolution runs on **Kubernetes**, the open-source container orchestration platform. Kubernetes automates deployment, scaling, and lifecycle management of the backend, frontend, and migration jobs.

<img src="https://github.com/user-attachments/assets/f92216e7-33dc-4c0d-8875-f8f443ca23a9">

## Environments

Each environment lives in its own namespace:

- **dev** — active development builds
- **stage** — pre-production, deployed from release PRs
- **prod** — production deployment, deployed from `vX.Y.Z` tags
- **demo** — public demo at [demo.green-ecolution.de](https://demo.green-ecolution.de), redeployed with every release

## Application components

- **Frontend** — Nginx image serving the compiled React app.
- **Backend** — Go binary (Fiber HTTP + MQTT subscriber). The backend image also embeds the compiled frontend, but the Helm/Kustomize setup deploys them as separate pods so they can scale independently.
- **Migrations** — dedicated `migrations-postgres` image; runs as an init container in the backend deployment to apply goose migrations before the backend starts.

All components expose Services; ingress/routing is handled per-environment via the ingress overlay (see [[Kustomize]]).

## Deployment workflow

1. **Source of truth** — monorepo [`green-ecolution/green-ecolution`](https://github.com/green-ecolution/green-ecolution). Backend, frontend, migrations, and Kustomize overlays live there together.
2. **CI builds images** — `build-and-push.yaml` pushes `backend`, `frontend`, and `migrations-postgres` images to `ghcr.io/green-ecolution/green-ecolution/...` on every release PR (stage tags) and every `v*` tag (prod tags).
3. **Kustomize overlays** — the same workflow runs `kustomize edit set image` against `deploy/kustomize/<env>/kustomization.yaml` and commits the change.
4. **ArgoCD** watches the Kustomize overlays and syncs each environment automatically. Stage tracks the release-PR branch; prod and demo track `main`.

## Supporting infrastructure

- **Keycloak** — identity & access management (OIDC provider). See [[backend/OIDC-Provider|backend/OIDC-Provider]].
- **PostgreSQL + PostGIS** — primary database.
- **MinIO / S3** — object storage for generated GPX route files.
- **Valhalla + VROOM** — routing and vehicle-routing optimization (can also be reached externally).

## Related pages

- [[Kustomize]] — overlay structure and per-environment patches.
- [[How-to-release]] — release flow end to end.
- [[CI-CD]] — pipeline overview.
