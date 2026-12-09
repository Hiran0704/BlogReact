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
