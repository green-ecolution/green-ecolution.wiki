# CI/CD & GitHub Actions

Green Ecolution is a single monorepo at [`green-ecolution/green-ecolution`](https://github.com/green-ecolution/green-ecolution) — backend, frontend, migrations, and Kustomize overlays are built and released together. This page describes the workflows that touch the backend.

All workflow files live in `.github/workflows/`.

## Build & release pipeline

### `release-please.yaml`

- **Trigger:** push to `main`, `workflow_dispatch`.
- **What it does:** Runs [`googleapis/release-please-action@v4`](https://github.com/googleapis/release-please-action) with `release-please-config.json` + `.release-please-manifest.json`. On new conventional commits it opens (or updates) a release PR titled `chore: release v<version>`, writing the new `CHANGELOG.md` and bumping `frontend/package.json`, `frontend/app/package.json`, `CITATION.cff`, and `flake.nix`.

### `build-and-push.yaml`

- **Trigger:**
  - Pull requests against `main` that carry the `autorelease: pending` label (release-please PRs) → **stage** build.
  - `v*` tag push → **prod** build.
  - Manual `workflow_dispatch` with `environment = stage | prod`.
- **Jobs:** `build-migrations`, `build-backend`, `build-frontend` (in parallel), then `update-kustomize`.
- **Images pushed:**
  - `ghcr.io/green-ecolution/green-ecolution/backend:<tag>` (built from `backend/Dockerfile`, build args: `APP_VERSION`, `APP_GIT_COMMIT`, `APP_GIT_BRANCH`, `APP_GIT_REPOSITORY`, `APP_BUILD_TIME`).
  - `ghcr.io/green-ecolution/green-ecolution/frontend:<tag>`.
  - `ghcr.io/green-ecolution/green-ecolution/migrations-postgres:<tag>` (from `.docker/migrations/Dockerfile.postgres`).
- **Kustomize update:** `update-kustomize` uses `kustomize edit set image` to bump the image tags in `deploy/kustomize/{stage|prod}/kustomization.yaml` — for releases it also updates `deploy/kustomize/demo/`. ArgoCD picks the change up and rolls the environment.

## Pull-request gates

### `backend-pr.yaml`

- **Trigger:** PRs that touch `backend/**` (via `dorny/paths-filter`).
- **Tasks:**
  - Checks out the repo, sets up Go (`backend/go.mod` pin).
  - Runs `go test ./...` in the `backend/` directory.
  - Runs `golangci-lint` via `go tool golangci-lint run`.
  - Verifies code generation is up to date (`make generate`, no diff).

### `frontend-pr.yaml`

Same shape as the backend version, scoped to `frontend/**`. Runs `pnpm install`, `pnpm lint`, `pnpm test`, `pnpm build`.

### `coverage.yaml`

Updates the coverage badge (`.badges/main/coverage.svg` on the `badges` branch) after PRs or scheduled runs.

## Nightly & housekeeping

- `nightly.yaml` — nightly rebuild for fresh dev images.
- `dependabot-auto-merge.yml` — auto-merges green Dependabot PRs.
- `draft-new-release.yaml`, `release-issue.yaml`, `project-sync.yaml`, `sprint-end.yaml`, `pr-issue-link.yaml`, `checklist-check.yaml`, `add-to-project.yaml` — team automation for Discord/Jira/GitHub Projects.

> [!NOTE]
> The previous split-repo workflows (`build-and-push-develop`, `build-and-push-stage`, `build-and-push-production`, `generate-client-pkg`, `linter-on-pr`, `test-migrations-on-pr`) no longer exist. Their responsibilities were merged into `build-and-push.yaml` and the per-scope PR workflows when the codebases were consolidated into the monorepo.
