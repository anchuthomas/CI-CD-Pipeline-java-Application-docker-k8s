# AWS EKS CI/CD Pipeline — Jenkins + SonarQube + Nexus + Docker Hub + Kubernetes

CI/CD pipeline to build and deploy an application to AWS EKS:
GitHub → Jenkins → Build/Test → SonarQube Analysis → Nexus Artifact → Docker Build/Push → kubectl Deploy → Verify via LoadBalancer URL

## Tools

- Jenkins
- Maven / Java (or your project build tool)
- SonarQube
- Nexus Repository Manager
- Docker + Docker Hub
- Kubernetes (AWS EKS)
- kubectl, eksctl, AWS CLI

## Pipeline Flow

1. Checkout source code
2. Build & test
3. SonarQube scan + quality gate
4. Upload artifact to Nexus (optional but included)
5. Build Docker image and push to Docker Hub
6. Deploy to EKS using Kubernetes manifest (Deployment + LoadBalancer Service)
7. Verify application endpoint

## Repo Structure

- `Jenkinsfile` : end-to-end pipeline
- `docker/` : Dockerfile
- `k8s/` : Kubernetes manifests 
- `docs/` : step-by-step documentation
- `scripts/` : helper scripts (install + deploy + cleanup)
- `screenshots/` : proof screenshots
