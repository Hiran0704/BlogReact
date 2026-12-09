# Marginal — Blog App

A full-stack blog application with a React/Vite frontend, Node.js/Express API, and MySQL database. The repository contains the application source, MySQL schema, and Dockerfiles.

## Repository contents

- `frontend/`: React single-page application built with Vite.
- `backend/`: Express API with JWT authentication, MySQL access, liveness/readiness endpoints, and Prometheus metrics.
- `database/init.sql`: MySQL tables and sample posts.

**Deployment status:** Kubernetes/EKS manifests and a Jenkinsfile are not present in this repository. The source includes Docker health checks and HTTP health/readiness endpoints, but those do not demonstrate a live EKS deployment or worker-node health. Do not treat the architecture below or project source as evidence of a deployed cluster.

## Run the backend locally

1. Start MySQL and load `database/init.sql`.
2. Copy `backend/.env.example` to `backend/.env`; set a private database password and a random JWT secret of at least 32 characters.
3. Install and start the API:

```sh
cd backend
npm ci
npm start
```

The API listens on port 5000 by default. `GET /healthz` checks that the process responds; `GET /readyz` checks database connectivity. `CORS_ORIGIN` accepts a comma-separated list of exact origins.

For local development, start the frontend in a second terminal:

```sh
cd frontend
npm ci
npm run dev
```

Vite serves the frontend at its displayed local URL. Set `VITE_API_URL` to the API base URL (for example, `http://localhost:5000/api`) when the frontend and API use separate origins.

## Build container images

Build from each service's own directory:

```sh
docker build -t blogapp-backend:local ./backend
docker build -t blogapp-frontend:local ./frontend
```

The backend image runs as a non-root user and has a Docker health check for `/healthz`. Kubernetes deployments should configure their own `livenessProbe` and `readinessProbe` against `/healthz` and `/readyz`.

## Configuration and secrets

The backend requires `DB_USER`, `DB_PASSWORD`, `DB_NAME`, and a `JWT_SECRET` of at least 32 characters. Production also requires an explicit `CORS_ORIGIN`. Provide secret values through a deployment secret manager; do not commit real `.env` files or credentials. `backend/.env.example` contains names and illustrative local values only.

## Before an EKS submission

Add and verify the actual Kubernetes manifests, image registry/tag configuration, secret injection, and CI/CD pipeline if those are required by the project rubric. Capture cluster evidence separately, such as node status, workload rollout status, and successful health/readiness checks. This repository alone does not verify those live resources.
```bash
aws eks update-kubeconfig --name blogapp-eks-cluster --region ap-south-1

# Load the real schema into the init ConfigMap
kubectl create configmap mysql-init-script \
  --from-file=init.sql=database/init.sql -n blogapp \
  --dry-run=client -o yaml | kubectl apply -f -

# Build & push images
docker build -t <ECR_REGISTRY>/blogapp-backend:v1 ./backend
docker build -t <ECR_REGISTRY>/blogapp-frontend:v1 ./frontend
trivy image --severity CRITICAL,HIGH <ECR_REGISTRY>/blogapp-backend:v1
docker push <ECR_REGISTRY>/blogapp-backend:v1
docker push <ECR_REGISTRY>/blogapp-frontend:v1

# Point the manifests at the images you just pushed, then apply
sed -i "s#<ECR_REGISTRY>/blogapp-backend:IMAGE_TAG#<ECR_REGISTRY>/blogapp-backend:v1#" k8s/backend/deployment.yaml
sed -i "s#<ECR_REGISTRY>/blogapp-frontend:IMAGE_TAG#<ECR_REGISTRY>/blogapp-frontend:v1#" k8s/frontend/deployment.yaml
kubectl apply -k k8s/
kubectl rollout status deployment/backend -n blogapp
kubectl rollout status deployment/frontend -n blogapp
kubectl get ingress blogapp-ingress -n blogapp
```

## Secrets — replace before real use

`k8s/mysql/secret.yaml` and `k8s/backend/config.yaml` contain placeholder passwords
(`REPLACE_WITH_...`). For production, don't commit real secrets — pull them from
AWS Secrets Manager via the External Secrets Operator, or inject them at deploy time
from a Jenkins credential store.

## What each tool is doing in the pipeline

| Stage | Tool | Purpose |
|---|---|---|
| Static analysis | **SonarQube** | Code smells, bugs, coverage, quality gate blocks bad merges |
| Artifact storage | **Nexus** | Versioned backend package storage, single source of truth for releases |
| Image scanning | **Trivy** | Fails the build on CRITICAL/HIGH CVEs in either image, plus a filesystem/dependency scan |
| Registry | **ECR** | Stores the scanned, tagged images the cluster pulls from |
| Deploy | **kubectl + kustomize** | Applies the full manifest set to EKS, waits for rollout health |
| Monitoring | **Prometheus + Grafana** | Scrapes `/metrics`, alerts on error rate / crash loops / DB availability |

## Frontend design notes

The UI ("Marginal") is a custom-built design system, not a component-library
default: a paper-grain background, Fraunces/Inter/IBM Plex Mono type pairing,
moss-and-rust accent ink, and a signature **reading-spine** scroll-progress
ruler on article pages. All tokens live in `frontend/src/index.css`.

## CI/CD Webhook Test
This update verifies automatic Jenkins builds on GitHub pushes.
