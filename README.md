# Flask K8s CI/CD — Zero-Downtime Deployment Pipeline with Postgres

A Flask application deployed to Kubernetes with a complete CI/CD pipeline built on **Git, GitHub Actions, Docker, and Kubernetes**, backed by an in-cluster **Postgres** database with real connectivity health checks.

## What this project demonstrates

- Multi-stage Docker builds with a non-root runtime user
- Kubernetes Deployments with a zero-downtime rolling update strategy
- Readiness and liveness probes as the actual mechanism behind zero-downtime
- A stateful in-cluster database (Postgres) with persistent storage and Secrets-based credentials
- Kubernetes service discovery — the app finds the database purely by Service name, no hardcoded IPs
- A CI pipeline (test → build → push) automated via GitHub Actions
- Manual deploy to a local Kubernetes cluster, with a documented path to full deploy automation on AWS EKS

## Architecture

```
Push to main
     │
     ▼
GitHub Actions: run tests (pytest)
     │
     ▼
GitHub Actions: build Docker image, push to Docker Hub
     │
     ▼
GitHub Actions deploy job on the local self-hosted Windows runner
     │
     ▼
Kubernetes rolls out new Flask pods one at a time
     │
     ▼
Each pod's /readyz checks a live connection to Postgres
(via the postgres-service Kubernetes Service — resolved
by internal cluster DNS, no hardcoded IP)
```

## Tech stack

| Layer | Tool |
|---|---|
| App | Flask (Python 3.12) |
| WSGI server | Gunicorn |
| Database | PostgreSQL 16, running in-cluster |
| DB driver | psycopg2-binary |
| Containerization | Docker (multi-stage build) |
| Orchestration | Kubernetes (Docker Desktop, local) |
| CI | GitHub Actions |
| Image registry | Docker Hub |

## Project structure

```
flask-k8s-cicd/
├── app/
│   ├── app.py              # Flask app: /, /healthz, /readyz (real DB check)
│   ├── requirements.txt
│   └── test_app.py
├── k8s/
│   ├── deployment.yaml       # Flask Deployment: rolling update, probes, DB env vars
│   ├── service.yaml          # Flask Service (NodePort)
│   ├── db-deployment.yaml   # Postgres Deployment, backed by a PVC
│   ├── db-service.yaml      # Postgres Service (ClusterIP, internal only)
│   ├── pvc.yaml          # PersistentVolumeClaim for Postgres data
│   └── secret.yaml       # DB credentials (Opaque Secret)
├── .github/workflows/
│   └── cicd.yaml
├── Dockerfile
└── README.md
```

## How the database is wired up

- **Postgres runs as its own single-replica Deployment**, backed by a `PersistentVolumeClaim` so data survives pod deletion (not just restarts).
- **Credentials live in a Kubernetes Secret**, referenced by both the Postgres pod and the Flask pods via `envFrom: secretRef` — the password is never hardcoded in any YAML the app reads at runtime.
- **Flask finds Postgres by Service name alone** (`postgres-service`) — Kubernetes' internal DNS resolves this automatically to whichever pod is currently healthy, with zero manual IP configuration.
- **`/readyz` performs a real connection check**, not a static response — if Postgres is unreachable, it returns a `503` with the actual error, and Kubernetes' readiness probe correctly stops routing traffic to that pod.

## How zero-downtime is achieved

- **Rolling update strategy** (`maxUnavailable: 0`, `maxSurge: 1`)
- **Readiness probe** (`/readyz`) — now checks real DB connectivity, so a pod that can't reach the database is correctly excluded from traffic
- **Liveness probe** (`/healthz`) — restarts pods that stop responding

## CI/CD pipeline

On every push to `main`, three jobs run in order:
1. **test** — runs the Flask tests on a GitHub-hosted runner.
2. **build-and-push** — builds the Docker image and pushes both the commit SHA tag and `latest` to Docker Hub.
3. **deploy** — runs on the self-hosted Windows runner, updates `deployment/flask-app` in Docker Desktop Kubernetes to the exact commit SHA image, and waits for the rollout to complete.

The deploy job requires Docker Desktop Kubernetes to be running on the runner machine, with the `docker-desktop` kubectl context and the base Kubernetes resources already created. Keep the self-hosted runner online. The deploy job updates the Flask image; it does not recreate the database or Kubernetes Secret.

## Deployment status (current)

Deployments to the local Docker Desktop cluster are automated after tests pass and the image is pushed. The first-time cluster setup remains manual. GitHub-hosted runners cannot reach a Kubernetes cluster running only on your laptop, so this deploy job intentionally runs on your self-hosted Windows runner.
## Local testing

```bash
# Deploy everything
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/pvc.yaml
kubectl apply -f k8s/db-deployment.yaml
kubectl apply -f k8s/db-service.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

kubectl get pods
kubectl get endpoints postgres-service   # confirm Postgres has a real endpoint

# Access the app
kubectl port-forward svc/flask-app-cicd 8080:80
curl http://localhost:8080/readyz
# {"status": "ready", "database": "connected"}
```

## What I'd improve with more time

- Move the deployment target to AWS EKS when ready to use a remote cluster
- Mock the database in `test_readyz`'s test instead of accepting either status code, for a more precise test
- Add a staging namespace and promote images staging → prod
- Add Prometheus/Grafana for real rollout metrics
- Move from NodePort to an Ingress controller with a real domain

## Security hardening applied

This deployment's `k8s/deployment.yaml` now includes pod- and container-level `securityContext` settings (`runAsNonRoot`, an explicit numeric `runAsUser`, dropped Linux capabilities, `allowPrivilegeEscalation: false`, and a seccomp profile), enforced via the `restricted` Pod Security Standard on the namespace. This was developed and documented as part of a separate, dedicated project — [security-hardened-kubernetes-platform](https://github.com/Sruthisampath16/Security-Hardened-Kubernetes-Platform) — which also covers RBAC, NetworkPolicy, and container image vulnerability scanning against this same Flask image.