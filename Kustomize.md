### Declarative Kubernetes Configuration Management
Kustomize is a standalone tool (now integrated into kubectl) that simplifies Kubernetes configuration management using overlays and patches instead of templating. It follows the declarative approach, allowing you to customize YAML manifests for different environments (dev, staging, prod).

## Key features
- ✅ No Templating Required – Uses plain YAML with kustomization.yaml to define patches.
- ✅ Environment Overlays – Manage variants (e.g., dev vs. prod) with minimal duplication.
- ✅ Merge Patches – Modify resources (e.g., change replica count, add labels) without altering base files.
- ✅ Native kubectl Integration – Works seamlessly with kubectl apply -k.
- ✅ GitOps-Friendly – Works well with ArgoCD, Flux, and other GitOps tools.

# Project structure
```
├─ deploy/kustomize
├── base
├─── backend
├──── config.yaml
├──── deployment.yaml
├──── kustomization.yaml
├──── service.yaml
├─── frontend
├──── deployment.yaml
├──── kustomization.yaml
├──── service.yaml
├── demo
├── dev
├── prod
├── stage
```