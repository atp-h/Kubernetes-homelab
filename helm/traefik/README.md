# Traefik

Ingress controller for the homelab k3s cluster. It receives HTTP(S) traffic and routes it to the applications.

| | |
|---|---|
| Chart | `traefik/traefik` **39.0.7** |
| Traefik | **v3.6.12** |
| Namespace | `traefik` |
| Helm release | `traefik` |
| Installed | 2026-04-11 |
| Values | [`values.yaml`](values.yaml) (this folder) |
| Address | `192.168.1.240`, ports 80 and 443 (assigned by MetalLB) |

The only change from the chart defaults is that the dashboard route is enabled.

## Before installing

- k3s must run with `--disable traefik --disable servicelb`, otherwise its bundled versions conflict with this one.
- MetalLB must be installed, otherwise the service gets no external IP.

## Install / upgrade

Run from this folder:

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update traefik
helm upgrade --install traefik traefik/traefik --version 39.0.7 \
  -n traefik --create-namespace -f values.yaml --wait
```

Check:

```bash
helm -n traefik list
kubectl -n traefik get pods,svc     # EXTERNAL-IP 192.168.1.240
```

To upgrade, read the chart's release notes and change `--version` above (and in this README, the main README and `values.yaml`). Helm does not update existing CRDs, so apply the new ones before running the install command again:

```bash
helm show crds traefik/traefik --version <new-version> | kubectl apply --server-side --force-conflicts -f -
```

## Dashboard

The dashboard has no login, so it is not exposed on the LAN. Open it with a port-forward:

```bash
kubectl -n traefik port-forward deploy/traefik 8080:8080
# http://localhost:8080/dashboard/  (the trailing slash is required)
```

## Expose an application

Create an Ingress with the `traefik` class. For HTTPS, see the [cert-manager README](../cert-manager/README.md#request-a-certificate).

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app
  namespace: my-app
spec:
  ingressClassName: traefik
  rules:
    - host: app.tuanpham.nl
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-app
                port:
                  number: 80
```

## Troubleshooting

```bash
kubectl get ingress,ingressroutes.traefik.io -A
kubectl -n traefik logs deploy/traefik
```

A `404 page not found` from Traefik means that no route matches the host and path.
