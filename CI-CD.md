# CI/CD Overview

Since the frontend and backend were consolidated into a single monorepo, the pipelines share a common structure. All workflow files are in `.github/workflows/` at the repo root.

![green-ecolution-management-cicd](https://github.com/user-attachments/assets/ec1598f5-2822-437b-b501-c8f571ce73b0)

## Release flow at a glance

1. **Feature work** — conventional commits land on `main` via PR.
2. **`release-please.yaml`** — opens/updates a `chore: release vX.Y.Z` PR. Bumps versions in `frontend/package.json`, `frontend/app/package.json`, `CITATION.cff`, and `flake.nix`. Regenerates `CHANGELOG.md`.
3. **`build-and-push.yaml` (stage build)** — triggered while the release PR is open. Builds `backend`, `frontend`, and `migrations-postgres` images tagged with the version + short SHA, then runs `kustomize edit set image` against `deploy/kustomize/stage/`.
4. **Merge the release PR** — release-please tags the commit as `vX.Y.Z` and publishes a GitHub Release.
5. **`build-and-push.yaml` (prod build)** — runs on the `v*` tag, builds the prod-tagged images, and updates `deploy/kustomize/prod/` (and `deploy/kustomize/demo/` on each release).
6. **ArgoCD** syncs the target environment from the updated Kustomize overlay.

## Page map

- Backend-focused workflows and details → [[CI/CD Pipeline|backend/CI-CD-Pipeline]]
- Frontend-focused workflows → [[CI/CD|frontend/CI-CD]]
- Manual release checklist → [[How-to-release]]
- Kubernetes deployment target → [[Kubernetes]]
- Environment overlays → [[Kustomize]]
