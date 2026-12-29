# Result Publishing – GitOps repository

Kubernetes manifests for the Result Publishing App, deployed by **Argo CD**.
Application code and the CI pipeline live in
[Result-Publishing-Website](https://github.com/Byttie/Result-Publishing-Website).

## How a release reaches the cluster

```
push to app repo (main)
  → CI: tests → SonarQube Quality Gate → build + push rag1b/rpw-*:<short sha>
  → CI commits the new tag to k8s/kustomization.yaml in THIS repo
  → Argo CD sees the change → syncs the cluster (migrations hook → rollout)
```

CI never runs `kubectl`. Git is the single source of truth.

## Layout

| Path | Purpose |
|---|---|
| `k8s/` | Kustomize manifests that Argo CD syncs |
| `k8s/kustomization.yaml` | image names and tags (CI updates `newTag`) |
| `argocd/application.yaml` | Argo CD Application: auto-sync, self-heal, prune |
| `bootstrap/nginx-ingress-values.yaml` | Helm values for the NGINX Ingress Controller (installed once, not managed by Argo CD) |

## Architecture

| Component | Kind | Namespace | Exposed |
|---|---|---|---|
| PostgreSQL | StatefulSet + headless Service + ClusterIP Service, PVC | `db-production` | internal only |
| Redis (AOF persistence) | StatefulSet + headless Service + ClusterIP Service, PVC | `app` | internal only |
| Django backend | Deployment + ClusterIP Service, migrate Job (Argo CD hook) | `app` | via Ingress: `/api/`, `/admin/`, `/static/` |
| React + Nginx frontend | Deployment + ClusterIP Service | `app` | via Ingress: `/` |

Sync order (sync waves): Postgres, Redis, ConfigMap, Services (wave 0) → migrate Job (wave 1) → backend and frontend (wave 2).

## First-time setup (k3s)

1. **Ingress controller**
   ```bash
   helm upgrade --install nginx-ingress oci://ghcr.io/nginx/charts/nginx-ingress --version 2.8.0 \
     -n nginx-ingress --create-namespace -f bootstrap/nginx-ingress-values.yaml --skip-schema-validation
   ```
2. **Namespaces and Secrets** (values come from local env files that are never committed)
   ```bash
   kubectl create namespace app
   kubectl create namespace db-production
   kubectl create secret generic backend-secret  -n app           --from-env-file=backend.env
   kubectl create secret generic postgres-secret -n db-production --from-env-file=postgres.env
   ```
   `backend.env` keys: `DJANGO_SECRET_KEY`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`,
   `DJANGO_SUPERUSER_USERNAME`, `DJANGO_SUPERUSER_PASSWORD`, `DJANGO_SUPERUSER_EMAIL`.
   `postgres.env` keys: `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`.
3. **Argo CD**
   ```bash
   kubectl create namespace argocd
   kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   kubectl apply -f argocd/application.yaml
   ```

## Access

- App: `http://<EC2_PUBLIC_IP>.nip.io` (host is set in `k8s/Ingress.yaml`)
- Argo CD UI: `kubectl port-forward svc/argocd-server -n argocd 8080:443`, then https://localhost:8080
  (user `admin`, password: `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d`)

## Rollback

Revert the tag commit and push. Argo CD syncs the previous image:
```bash
git revert <commit-of-the-bad-tag>
git push
```
