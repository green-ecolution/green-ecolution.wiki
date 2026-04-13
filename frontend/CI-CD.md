# CI/CD & GitHub Actions

Green Ecolution is a single monorepo at [`green-ecolution/green-ecolution`](https://github.com/green-ecolution/green-ecolution) — the frontend, backend, migrations, and Kustomize overlays are built and released together. This page describes the workflows that touch the frontend.

For the shared overview of how releases flow through the pipeline see the [CI-CD overview](../CI-CD) at the root.

## Frontend-relevant workflows

All workflow files live in `.github/workflows/`.

### `frontend-pr.yaml`

- **Trigger:** pull requests that touch `frontend/**` (selected via `dorny/paths-filter`).
- **Tasks:**
  - Sets up Node via `.node-version` and pnpm via `pnpm/action-setup`.
  - `pnpm install --frozen-lockfile`
  - `pnpm lint` (Prettier check + ESLint)
  - `pnpm test` (Vitest)
  - Builds the production bundle to catch type errors early.

### `build-and-push.yaml`

Shared between backend and frontend.

- **Trigger:**
  - On release PRs (PRs labeled `autorelease: pending` by release-please) → stage build.
  - On `v*` tag push → production build.
  - `workflow_dispatch` → choose stage or prod manually.
- **Frontend job (`build-frontend`):**
  - Uses `docker/build-push-action@v7` with `context: ./frontend`, `file: ./frontend/Dockerfile`.
  - Build args: `ENV`, `BASEURL=/api`, `APP_VERSION`.
  - Pushes `ghcr.io/green-ecolution/green-ecolution/frontend:<tag>`.
- Downstream, `update-kustomize` bumps the image tag in `deploy/kustomize/{stage,prod,demo}/kustomization.yaml` via `kustomize edit set image`.

### `release-please.yaml`

- **Trigger:** push to `main`, `workflow_dispatch`.
- **Task:** Opens or updates the release PR based on Conventional Commits. Bumps `frontend/package.json` and `frontend/app/package.json` via `extra-files` in `release-please-config.json`. See [How to release](../How-to-release).

### `nightly.yaml`

- **Trigger:** cron schedule + `workflow_dispatch`.
- **Task:** Nightly rebuild/regeneration used to keep dev images fresh.

### `coverage.yaml`

- Publishes the coverage badge at `.badges/main/coverage.svg` on the `badges` branch after test runs.

### `dependabot-auto-merge.yml`

- Auto-merges low-risk Dependabot PRs that pass CI.

## Notifications & project automation

`draft-new-release.yaml`, `release-issue.yaml`, `project-sync.yaml`, `sprint-end.yaml`, `pr-issue-link.yaml`, `checklist-check.yaml`, `add-to-project.yaml` power the team's Discord/Jira/GitHub Project workflows. They are not frontend-specific but fire on the shared repo events.

> [!NOTE]
> The old split-repo workflows (`build-and-push-develop`, `build-and-push-stage`, `build-and-push-prod`, `create-pr-on-backend-api-change`, …) no longer exist. They were consolidated into `build-and-push.yaml` when the codebases were merged into the monorepo.
