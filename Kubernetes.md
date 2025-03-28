Green Ecolution uses **Kubernetes** as its orchestration system to manage and scale its application deployments. Kubernetes is an open-source container orchestration platform that automates the deployment, scaling, and management of containerized applications.

<img src="https://github.com/user-attachments/assets/f92216e7-33dc-4c0d-8875-f8f443ca23a9" width="80%">

## Architecture
The Green Ecolution project follows a structured deployment pipeline that spans multiple environments:
- **Develop**
- **Stage**
- **Production**

Each environment has its own namespace within the Kubernetes cluster, ensuring isolated deployments and controlled updates.

## Application Structure
The Green Ecolution application consists of two main components:
- **Frontend**: The user-facing application
- **Backend**: The core logic and API services

These components are deployed as separate **Pods** within the cluster and are exposed through **Services (SVC)** for communication.

## Deployment Workflow
1. **Source Code Management**: The frontend and backend are maintained in separate repositories (**frontend-repo** and **backend-repo**) on GitHub.
2. **Continuous Integration & Deployment (CI/CD)**:
   - **GitHub Actions** automates the process of building Docker images from the repositories.
   - The built images are pushed to the container registry.
3. **Kubernetes Deployment via ArgoCD**:
   - The deployment configurations are managed using **Kustomize**.
   - **ArgoCD** automatically syncs changes from the repository to the Kubernetes cluster.
4. **Infrastructure Components**:
   - **Keycloak** is used for authentication and authorization.
   - **PostgreSQL** serves as the database backend.

## Deployment Automation
With ArgoCD in place, every change in the repositories triggers an automated deployment process, ensuring a seamless and controlled release pipeline.

This setup allows Green Ecolution to efficiently manage deployments, scale applications dynamically, and ensure high availability within the Kubernetes cluster.

