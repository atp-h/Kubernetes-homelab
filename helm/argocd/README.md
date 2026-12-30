# Argo CD

GitOps controller for the homelab k3s cluster. Argo CD watches Git repositories and keeps the cluster in line with the manifests in them: a commit to Git is a deploy.

| | |
|---|---|
| Chart | `argo/argo-cd` **10.20.14** |
| Argo CD | **v3.6.7** (`quay.io/argoproj/argocd:v3.6.7`) |
| Namespace | `argocd` |
| Helm release | `argocd` |
| Installed | 2026-12-27 |
| Values | [`values.yaml`](values.yaml) (this folder) |
| Access | port-forward only (no Ingress) |

## What runs

| Component | Kind | Purpose |
|-----------|------|---------|
| `argocd-application-controller` | StatefulSet | Compares Git with the cluster and syncs |
| `argocd-repo-server` | Deployment | Clones repos, renders Kustomize/Helm |
| `argocd-server` | Deployment | Web UI and API (`svc/argocd-server`, 80/443) |
| `argocd-applicationset-controller` | Deployment | Generates Applications from templates (unused for now, kept for later) |
| `argocd-redis` | Deployment | Cache |

### Changes from the chart defaults (`values.yaml`)

- **Dex off:** no SSO, local `admin` login only.
- **Notifications off.**
- **Git polled every 120 s** (+ up to 60 s jitter). The cluster is not reachable from GitHub, so webhooks cannot work; a push is picked up within ~3 minutes.
- **Resource requests/limits** on every component.

## Install / upgrade

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update argo
helm upgrade --install argocd argo/argo-cd --version 10.20.14 \
  -n argocd --create-namespace -f values.yaml --wait
```

Check:
```bash
helm -n argocd list
kubectl -n argocd get pods          # all Running, argocd-redis-secret-init Completed
```

To upgrade, look up the new version with `helm search repo argo/argo-cd --versions` and read the chart's upgrade notes. Then change `--version` above (and in this README) and run the command again. Applications keep running during an upgrade.

## Log in

```bash
# initial admin password (random, generated at install)
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo

# UI at https://localhost:8080 (self-signed certificate), user: admin
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

After the first login, change the password (*User Info → Update Password*) and delete the initial secret:
```bash
kubectl -n argocd delete secret argocd-initial-admin-secret
```

Optional CLI: `argocd login localhost:8080 --username admin --insecure`.

## Applications

Applications are defined in the repo they deploy, not here:

| Application | Repo / path | Bootstrap file |
|-------------|-------------|----------------|
| `spin-app` | `github.com/atp-h/spin-app` → `k8s/app` (branch `main`) | `spin-app/k8s/bootstrap/argocd-application.yaml` |

Add one with `kubectl apply -f <application.yaml>`. Public repos need no credentials; for a private repo, add it under *Settings → Repositories* first.

Useful commands:
```bash
kubectl -n argocd get applications                       # SYNC / HEALTH status
kubectl -n argocd describe application spin-app          # events and sync errors
kubectl -n argocd annotate application spin-app argocd.argoproj.io/refresh=hard --overwrite   # re-check Git now
```

`spin-app` uses automated sync with **prune** (resources removed from Git are deleted) and **self-heal** (manual `kubectl` edits are reverted). Make changes in Git, not with `kubectl edit`.

## Troubleshooting

| Symptom | Check |
|---------|-------|
| App stuck *OutOfSync* | `kubectl -n argocd describe application <name>`; `kubectl -n argocd logs statefulset/argocd-application-controller` |
| *ComparisonError* / repo errors | `kubectl -n argocd logs deploy/argocd-repo-server` (Git reachable? path correct?) |
| Pods *ImagePullBackOff* in the app namespace | the image does not exist or is private (GHCR packages start private) |
| Change not picked up | wait ~3 min, or use the hard refresh above |

## Uninstall

```bash
kubectl -n argocd get applications          # delete Applications first if their resources should go too
helm -n argocd uninstall argocd
kubectl delete namespace argocd
kubectl get crd -o name | grep argoproj.io | xargs kubectl delete   # CRDs are kept by Helm
```

Removing Argo CD does **not** remove the apps it deployed. Deleting an *Application* that has the resources finalizer does remove them, except for resources marked `Delete=false`; for spin-app those are the namespace and the database volume.
