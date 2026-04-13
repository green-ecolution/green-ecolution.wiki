## Declarative Kubernetes configuration management

Kustomize is a standalone tool (also integrated into `kubectl`) that manages Kubernetes manifests through overlays and strategic merge patches instead of templating. Green Ecolution uses it to keep one shared base and small environment-specific overlays.

### Key features

- ✅ **No templating required** — plain YAML with a `kustomization.yaml` per directory.
- ✅ **Environment overlays** — manage variants with minimal duplication.
- ✅ **Merge patches** — modify resources (replica count, labels, secrets) without editing the base.
- ✅ **Native `kubectl` integration** — `kubectl apply -k ./deploy/kustomize/<env>`.
- ✅ **GitOps-friendly** — consumed by ArgoCD; image tags are bumped from CI via `kustomize edit set image`.

### Project structure

```
deploy/kustomize/
├── base/
│   ├── backend/      # shared Deployment / Service / ConfigMap
│   └── frontend/     # shared Deployment / Service
├── dev/              # dev overlay
├── stage/            # stage overlay
├── prod/             # prod overlay
└── demo/             # demo overlay (auth disabled)
```

Each overlay directory holds a `kustomization.yaml`, environment-specific patches (`ingress.yaml`, `backend-deployment.yaml`, `config.yaml`), and a `secret-generator.yaml` with SOPS-encrypted secrets. `.sops.yaml` at the root of `deploy/kustomize/` configures the age/SOPS recipients.

## Environments

### Development (`dev`)

Active development target. Debug/dev tooling is enabled. Deployed automatically from `develop`-style branches.

### Staging (`stage`)

Pre-production testing in a production-like setup. Image tags are pushed by `build-and-push.yaml` whenever a release PR is open and get applied via `kustomize edit set image` on the PR branch.

### Production (`prod`)

Live environment. Image tags are bumped on the tag push after the release PR merges.

### Demo (`demo`)

Public demo ([demo.green-ecolution.de](https://demo.green-ecolution.de)) with authentication disabled and a database reset every day. Updated together with prod on every release.

## CI integration

`build-and-push.yaml` writes the new image references with:

```bash
cd deploy/kustomize/<env>
kustomize edit set image backend-image=ghcr.io/.../backend:<tag>
kustomize edit set image frontend-image=ghcr.io/.../frontend:<tag>
kustomize edit set image init-migrations-image=ghcr.io/.../migrations-postgres:<tag>
```

See [[How-to-release]] and [[CI-CD]] for the full flow.
