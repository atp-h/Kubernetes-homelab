# cert-manager

Creates and renews the TLS certificates for the homelab k3s cluster, using Let's Encrypt.

| | |
|---|---|
| Chart | `jetstack/cert-manager` **v1.20.1** |
| Helm release | `cert-manager`, in namespace **`default`** |
| Workloads | namespace `cert-manager` |
| Installed | 2026-04-11 |
| Values | [`values.yaml`](values.yaml) (this folder) |

The release and the workloads are in different namespaces because the chart's `namespace` value is set. Always use `-n default` with Helm: installing with `-n cert-manager` would try to create a second release.

## Install / upgrade

Run from this folder:

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update jetstack
kubectl create namespace cert-manager     # first install only
helm upgrade --install cert-manager jetstack/cert-manager --version v1.20.1 \
  -n default -f values.yaml --wait
```

Check:

```bash
helm -n default list
kubectl -n cert-manager get pods     # controller, cainjector and webhook Running
```

To upgrade, read the cert-manager release notes, change `--version` above (and in this README and `values.yaml`), and run the command again.

## Let's Encrypt issuer

The `letsencrypt-cloudflare` ClusterIssuer proves ownership of `tuanpham.nl` with a DNS record created through the Cloudflare API (DNS-01). It is not part of the Helm chart. Its manifest is in the [`spin-app`](https://github.com/atp-h/spin-app) repo.

The Cloudflare API token needs *Zone → DNS → Edit* on `tuanpham.nl`. Do not commit it to Git.

```bash
kubectl -n cert-manager create secret generic cloudflare-api-token --from-literal=api-token='<TOKEN>'
# from a checkout of spin-app
ACME_EMAIL='<your email>' envsubst < k8s/bootstrap/cluster-issuer.yaml | kubectl apply -f -
kubectl get clusterissuer letsencrypt-cloudflare     # READY True
```

## Request a certificate

Add the annotation and a `tls` section to an Ingress. cert-manager creates the secret and renews the certificate:

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-cloudflare
spec:
  tls:
    - hosts:
        - app.tuanpham.nl
      secretName: app-tuanpham-nl-tls
```

## Troubleshooting

```bash
kubectl get certificates,certificaterequests,orders,challenges -A
kubectl -n <namespace> describe certificate <name>
kubectl -n cert-manager logs deploy/cert-manager
```
