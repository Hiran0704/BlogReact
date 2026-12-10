# Marginal — Project 4 (BlogReact)

A full-stack blog application deployed to Amazon EKS and delivered through a Jenkins CI/CD pipeline. The application has a React/Vite frontend, a Node.js/Express API, and a MySQL database. Project verification also covered image security scanning, code quality, persistent storage, monitoring, and centralized logging.

## Project overview

The frontend serves the blog interface and calls the backend API. The API provides authentication and post endpoints, connects to MySQL, and exposes health and Prometheus metrics endpoints. Kubernetes services route frontend traffic through an AWS LoadBalancer, route API traffic internally, and keep MySQL internal to the cluster.

### Architecture

```text
GitHub push
    │ webhook
    ▼
Jenkins pipeline
    ├── checkout and source checks
    ├── build frontend and backend images
    ├── Trivy image scans
    ├── SonarQube analysis and Quality Gate
    ├── push versioned images to Amazon ECR
    └── update frontend/backend deployments on Amazon EKS
             │
             ├── Frontend Service (AWS LoadBalancer) → React / Nginx
             ├── Backend Service (ClusterIP)         → Express API
             └── MySQL Service (ClusterIP)           → MySQL + PVC

Prometheus / Grafana: metrics and dashboards
Loki / Alloy: centralized log collection
```

The checked-in repository contains the application, Dockerfiles, database initialization SQL, and `Jenkinsfile`. It does not contain Kubernetes manifests or monitoring/logging configuration. The deployment and observability results below describe the verified project environment; they are not represented as reproducible infrastructure definitions in this repository.

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | React 18, Vite, React Router, Nginx |
| API | Node.js 22, Express, JWT, MySQL2, Prometheus client |
| Database | MySQL; initialization schema in `database/init.sql` |
| Containers and registry | Docker, Amazon ECR |
| Runtime | Amazon EKS, Kubernetes, AWS LoadBalancer, EBS CSI/PVC |
| CI/CD | Jenkins, GitHub webhook |
| Code and image checks | SonarQube Quality Gate, Trivy |
| Monitoring and logs | Prometheus, Grafana, Loki, Alloy |

## Repository layout

- `frontend/` — React application, Vite build, and Nginx container configuration.
- `backend/` — Express API, database connectivity, health endpoints, and metrics.
- `database/init.sql` — MySQL schema and initial data.
- `Jenkinsfile` — CI/CD pipeline definition.

## Jenkins CI/CD pipeline

The checked-in [Jenkinsfile](Jenkinsfile) defines these stages:

1. **Checkout SCM / Checkout** — retrieve the GitHub source on `main`.
2. **Verify Source** — check for frontend/backend package files and Dockerfiles plus the database SQL.
3. **Check Docker Environment** — check Docker, AWS CLI, and kubectl availability.
4. **Build Docker Images** — build and inspect frontend and backend images using the Jenkins build number as the tag.
5. **Trivy Security Scan** — scan both images for HIGH and CRITICAL vulnerabilities; the stage is configured to fail on findings at those severities.
6. **SonarQube Analysis** — scan the backend and frontend source.
7. **SonarQube Quality Gate** — wait for the gate and abort the pipeline if it does not pass.
8. **Push Images to Amazon ECR** — authenticate and push versioned frontend and backend images.
9. **Deploy to Amazon EKS** — configure cluster access, update the application deployments, wait for rollouts, check backend endpoints and the frontend LoadBalancer, and make an HTTP health request.

The project session recorded **Jenkins Build #12 as successful** and a **GitHub push webhook delivery as verified**. These are project verification results, not a claim that this repository includes Jenkins or GitHub service configuration.

## Verified Project 4 results

The following results were recorded during the final project verification on 10 December 2026. Live cloud resources and endpoints can change or be retired after that session.

| Check | Recorded result |
|---|---|
| EKS worker nodes | Two worker nodes; core networking, CoreDNS, EBS CSI, kube-proxy, and metrics-server pods were reported healthy |
| Application replicas | Frontend 2/2, backend 2/2, MySQL 1/1 available |
| Public frontend check | LoadBalancer returned `HTTP/1.1 200 OK` |
| Jenkins | Build #12 passed |
| GitHub webhook | Push-triggered Jenkins build / delivery verified |
| SonarQube | Quality Gate passed |
| Trivy | Image scanning configured in the pipeline for HIGH and CRITICAL findings |
| MySQL persistence | PVC-backed database persistence was tested across a MySQL pod restart and recorded as successful |
| Monitoring | Prometheus and Grafana were verified |
| Centralized logging | Loki and Alloy were verified |

The pipeline performs a frontend HTTP health request and validates backend service endpoints. The final verification recorded HTTP 200 from the frontend. The replica counts above are a snapshot from that verification, not a guarantee of current availability.

## Security status — Task 14 partially complete

Task 14 is **partially complete**. The project includes non-root container configuration, Trivy scanning, and Kubernetes Secret/ConfigMap usage. Network isolation and Jenkins access still need hardening:

- NetworkPolicy enforcement was **disabled/not configured**, and the cluster had no NetworkPolicy resources during verification.
- Jenkins Kubernetes RBAC permissions were broader than least privilege.

Do not interpret this project as production security compliant. Enable and validate a suitable network policy enforcement implementation, define and test narrowly scoped policies, and reduce Jenkins Kubernetes permissions before treating these controls as complete.

## Evidence and reproducibility

Screenshots and terminal evidence were supplied in the project conversation during verification. They are not committed in this repository, and exact screenshot filenames are not listed here because they could not be verified from the repository contents. The verification table above is a summary of that evidence and the final checks.

Useful source and configuration entry points:

- [Jenkins pipeline](Jenkinsfile)
- [Backend source](backend/)
- [Frontend source](frontend/)
- [Database initialization SQL](database/init.sql)

For local development, use the sample environment files as a guide and provide private values locally. Never commit real credentials. Start the API with `cd backend && npm ci && npm start`; start the frontend in a second terminal with `cd frontend && npm ci && npm run dev`. See each package file and `backend/.env.example` / `frontend/.env.example` for the checked-in scripts and variable names.

For an EKS deployment, use the Jenkins pipeline and the actual environment-specific Jenkins, AWS, EKS, ECR, SonarQube, and Kubernetes configuration. This repository does not include cluster manifests, service credentials, or observability setup, so deployment commands, secret values, and dashboard URLs are intentionally not fabricated here.

## Conclusion

Project 4 achieved a successful application deployment and verification on EKS, with the CI/CD, code-quality, image-scan, storage-persistence, monitoring, and logging checks recorded above. Task 14 remains partially complete until NetworkPolicy enforcement is enabled and Jenkins RBAC is narrowed to least privilege.
