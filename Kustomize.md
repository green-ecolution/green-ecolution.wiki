## Declarative Kubernetes Configuration Management
Kustomize is a standalone tool (now integrated into kubectl) that simplifies Kubernetes configuration management using overlays and patches instead of templating. It follows the declarative approach, allowing you to customize YAML manifests for different environments (dev, staging, prod).

### Key features
- ✅ No Templating Required – Uses plain YAML with kustomization.yaml to define patches.
- ✅ Environment Overlays – Manage variants (e.g., dev vs. prod) with minimal duplication.
- ✅ Merge Patches – Modify resources (e.g., change replica count, add labels) without altering base files.
- ✅ Native kubectl Integration – Works seamlessly with kubectl apply -k.
- ✅ GitOps-Friendly – Works well with ArgoCD, Flux, and other GitOps tools.

### Project structure
```
├── deploy/kustomize
│   ├── base  
│   │   ├── backend  
|   |   |   ├── [...] # k8s files
│   │   ├── frontend  
|   |   |   ├── [...] # k8s files
│   ├── dev  
│   │   ├── [...] # dev overrides
│   ├── stage  
│   │   ├── [...] # stage overrides
│   ├── prod  
│   │   ├── [...] # prod overrides
│   ├── demo  
│   │   ├── [...] # demo overrides
└── main.go
```

## Deployment and Stage Environments

Our system uses multiple deployment environments to ensure smooth development, testing and production readiness. Below is an overview of the project structure and the environments and their purpose.

### Development (dev)

The dev environment is used for active development. Deployments occur automatically when changes are pushed to the development branch. This environment includes debugging and development tools to facilitate the development workflow.

### Staging (stage)

The Stage environment is used for pre-production testing in a production-like environment. Debugging and development tools are disabled to more accurately simulate real-world conditions. Code is optimised to reflect production performance characteristics.

### Production (prod)

The Prod environment is the live production environment. It serves end users and contains the fully optimised and stable version of the application.

### Demo (demo)

The demo environment is used for demonstration purposes. The authentication service is disabled to allow unrestricted access for demonstrating features and this environment allows potential users and stakeholders to explore the system without requiring authentication.