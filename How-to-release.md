# How to release

Green Ecolution uses [**release-please**](https://github.com/googleapis/release-please) to drive releases. Version numbers, changelogs, tags, and image builds all fall out of [Conventional Commits](https://www.conventionalcommits.org/) on `main` — you rarely need to edit versions by hand.

## Overview

1. Merge conventional-commit PRs into `main` (`feat:`, `fix:`, `perf:`, `refactor:`, `docs:`, …).
2. The `release-please.yaml` workflow opens (or updates) a release PR titled `chore: release vX.Y.Z`.
3. While the release PR is open, `build-and-push.yaml` builds the **stage** images and bumps `deploy/kustomize/stage/` automatically on every push.
4. Review and merge the release PR.
5. release-please creates the `vX.Y.Z` Git tag and the GitHub Release.
6. The tag push triggers `build-and-push.yaml` again — this time for **production**: it builds the prod-tagged images and updates `deploy/kustomize/prod/` (and `deploy/kustomize/demo/`).
7. ArgoCD observes the Kustomize overlay change and rolls out the new version.

## Configuration

Two files drive the behavior:

- `release-please-config.json` — `release-type: simple`, conventional-commit section rules, and `extra-files` that propagate the version into `frontend/package.json`, `frontend/app/package.json`, `CITATION.cff`, and `flake.nix`. PR title template: `chore: release v${version}`.
- `.release-please-manifest.json` — tracks the current version per package (the single root package, `green-ecolution`).

## Commit messages matter

release-please decides the bump (`major` / `minor` / `patch`) from the commit types since the last release:

| Commit type                 | Effect on version                                       |
| --------------------------- | ------------------------------------------------------- |
| `feat:`                     | Minor bump (before 1.0.0: patch; controlled by the config's `bump-minor-pre-major`) |
| `fix:`, `perf:`, `revert:`  | Patch bump                                              |
| `feat!:` or `BREAKING CHANGE:` in body | Major bump                                   |
| `docs:`, `style:`, `chore:`, `test:`, `refactor:`, `build:`, `ci:` | No version bump; hidden from the changelog |

Without a user-visible change (`feat`/`fix`/`perf`/`revert`) release-please will not open a release PR.

## Step by step

1. Open [release-please.yaml](https://github.com/green-ecolution/green-ecolution/actions/workflows/release-please.yaml) in GitHub Actions and confirm the latest run opened/updated the release PR. If not, use the workflow's `Run workflow` button to trigger it manually.

2. Review the **release PR** (`chore: release vX.Y.Z`):
   - Verify the generated `CHANGELOG.md` groups changes correctly.
   - Verify the version bumps in `frontend/package.json`, `frontend/app/package.json`, `CITATION.cff`, `flake.nix`.
   - Optionally smoke-test the stage images that `build-and-push.yaml` has already pushed — the PR comment lists the exact image tags and links to <https://app.stage.green-ecolution.de>.

3. Merge the release PR. release-please creates:
   - the `vX.Y.Z` Git tag,
   - the GitHub Release (with the changelog as release notes).

4. The `v*` tag push triggers `build-and-push.yaml` one more time in **prod** mode:
   - builds the three images with the tag `vX.Y.Z`,
   - updates `deploy/kustomize/prod/kustomization.yaml` **and** `deploy/kustomize/demo/kustomization.yaml` with the new image references,
   - commits the change to `main`.

5. ArgoCD syncs `prod` and `demo` to the new images.

## Manual overrides

- **Rebuild stage images for the current release PR:** push an empty commit (`git commit --allow-empty -m 'ci: rebuild'`) or add/remove the `autorelease: pending` label to retrigger the workflow.
- **Emergency hotfix:** land a `fix:` commit on `main`. release-please will open a patch release PR automatically.
- **Manual dispatch:** `build-and-push.yaml` exposes `workflow_dispatch` with a `stage|prod` dropdown and an optional `version` input for prod.

## Related

- [[CI-CD]] — pipeline overview.
- [[backend/CI-CD-Pipeline|backend/CI-CD-Pipeline]] — backend workflows in detail.
- [[frontend/CI-CD|frontend/CI-CD]] — frontend workflows.
- [[Kustomize]] — overlays that are bumped at release time.
- [release-please documentation](https://github.com/googleapis/release-please)
