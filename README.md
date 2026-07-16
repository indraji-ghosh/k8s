# Production-Grade Kubernetes CI/CD Deployment

A GitOps-driven deployment pipeline for a full-stack application, using Docker, Kubernetes, GitHub Actions, and Argo CD, on AWS (EKS).

## Architecture

```
Developer Push --> GitHub Actions (CI) --> Docker Hub (image registry)
                                                |
                                                v
                                   k8s/ manifests updated (image tag bump)
                                                |
                                                v
                                     Argo CD (watches Git repo)
                                                |
                                                v
                                   Kubernetes Cluster (AWS EKS)
                                     - Deployments / Services
                                     - ConfigMaps / Secrets
                                     - HPA / Ingress (ALB)
```

## Repository Structure

```
k8s-cicd-project/
├── app/
│   ├── backend/            # Node.js API - Dockerfile
│   └── frontend/           # React app served via Nginx - Dockerfile, nginx.conf
├── k8s/
│   ├── base/                # Base Kubernetes manifests
│   │   ├── namespace.yaml
│   │   ├── configmap.yaml
│   │   ├── secret.yaml
│   │   ├── backend-deployment.yaml
│   │   ├── backend-service.yaml
│   │   ├── frontend-deployment.yaml
│   │   ├── frontend-service.yaml
│   │   ├── hpa.yaml
│   │   ├── ingress.yaml
│   │   └── kustomization.yaml
│   └── overlays/
│       ├── dev/              # Dev environment overrides (1 replica, dev tag)
│       └── prod/             # Prod environment overrides (3 replicas, latest tag)
├── argocd/
│   ├── application.yaml       # Argo CD Application (auto-sync, self-heal)
│   └── project.yaml           # Argo CD AppProject (RBAC scoping)
├── .github/
│   └── workflows/
│       └── ci-cd.yaml         # CI pipeline: build, push, update manifests
└── README.md
```

## CI/CD Flow

1. **CI (GitHub Actions)** — On push to `main`, builds Docker images for both backend and frontend, tags them with the Git SHA, and pushes to Docker Hub.
2. **GitOps manifest update** — The workflow uses `kustomize edit set image` to bump image tags in `k8s/overlays/prod`, then commits the change back to the repo.
3. **CD (Argo CD)** — Argo CD continuously watches the Git repo. When it detects the manifest change, it automatically syncs the cluster to match (`automated: prune + selfHeal`), achieving true GitOps: Git is the single source of truth.

## Kubernetes Components

| Resource | Purpose |
|---|---|
| Deployment (backend/frontend) | Rolling updates, resource requests/limits, readiness & liveness probes |
| Service | ClusterIP internal routing between frontend/backend |
| Ingress | AWS ALB ingress controller, path-based routing (`/api` → backend, `/` → frontend) |
| ConfigMap | Non-sensitive app configuration (env vars, DB host) |
| Secret | Sensitive values (DB credentials, JWT secret) — templated, meant to be backed by a real secrets manager in production |
| HPA | Auto-scales backend pods (3–10 replicas) based on CPU/memory utilization |
| Kustomize overlays | Environment-specific config (dev vs prod) without duplicating base manifests |

## How to Use This Repo

```bash
# Build and run locally with Docker
docker build -t fullstack-backend ./app/backend
docker build -t fullstack-frontend ./app/frontend

# Deploy to a cluster with kubectl + kustomize
kubectl apply -k k8s/overlays/prod

# Register the app with Argo CD
kubectl apply -f argocd/project.yaml
kubectl apply -f argocd/application.yaml
```


