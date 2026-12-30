# k8s-homelab

My first Kubernetes cluster: three k3s VMs on a single Proxmox node at home. This README describes the infrastructure and how each application on it was installed. It was checked against the running cluster on 2026-12-30.

Steps marked *(reconstructed)* were not written down at install time. They are derived from what the cluster reports (versions, Helm values, field managers), so the original commands may have been slightly different.

## Infrastructure

The cluster has one master and two workers. All three are virtual machines, currently on the same Proxmox host, so the whole cluster goes down if that host does.

```mermaid
flowchart TB
    pve[Proxmox host]
    pve --> master["k3s-master<br/>192.168.1.20"]
    pve --> w1["k3s-worker-1<br/>192.168.1.21"]
    pve --> w2["k3s-worker-2<br/>192.168.1.22"]
```

| VM | Role | IP | vCPU | Memory |
|---|---|---|---|---|
| `k3s-master` | control plane | `192.168.1.20` | 2 | 4 GB |
| `k3s-worker-1` | worker | `192.168.1.21` | 2 | 4 GB |
| `k3s-worker-2` | worker | `192.168.1.22` | 2 | 4 GB |

## Applications

| Application | Version | Namespace | Installed with | Date | Config in this repo |
|---|---|---|---|---|---|
| k3s | v1.34.6+k3s1 | - | k3s install script | 2026-04-11 | - |
| Traefik | v3.6.12 (chart 39.0.7) | `traefik` | Helm | 2026-04-11 | [`helm/traefik`](helm/traefik/) |
| cert-manager | v1.20.1 | `cert-manager` | Helm (release is in `default`) | 2026-04-11 | [`helm/cert-manager`](helm/cert-manager/) |
| MetalLB | v0.15.3 | `metallb-system` | `kubectl apply` | 2026-04-11 | - |
| Rook | v1.17.7 | `rook-ceph` | `kubectl create` | 2026-10-27 | [`cluster-custom.yaml`](helm/rook/cluster-custom.yaml) (outdated) |
| Ceph | v19.2.3 | `rook-ceph` | Rook `CephCluster` | 2026-10-27 | same file |
| Argo CD | v3.6.7 (chart 10.20.14) | `argocd` | Helm | 2026-12-27 | [`helm/argocd`](helm/argocd/) |

CoreDNS, metrics-server and local-path-provisioner come with k3s.

How they fit together: MetalLB gives Traefik the LAN address `192.168.1.240`. Traefik routes HTTP(S) traffic to the apps, cert-manager supplies their TLS certificates, and Rook-Ceph provides replicated storage. Argo CD deploys applications from Git.

## Installation

Run the commands from the root of this repo, in this order. Add the Helm repositories first:

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo add jetstack https://charts.jetstack.io
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
```

### 1. k3s *(reconstructed)*

Create the three VMs from the [infrastructure table](#infrastructure) in Proxmox first, with Ubuntu 24.04. The Traefik and load balancer bundled with k3s are disabled because Traefik and MetalLB are installed separately.

```bash
# on k3s-master
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.34.6+k3s1 sh -s - server --disable traefik --disable servicelb
sudo cat /var/lib/rancher/k3s/server/node-token

# on each worker
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.34.6+k3s1 K3S_URL=https://192.168.1.20:6443 K3S_TOKEN=<node-token> sh -
```

### 2. MetalLB *(reconstructed)*

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.15.3/config/manifests/metallb-native.yaml
kubectl -n metallb-system rollout status deploy/controller

kubectl apply -f - <<'YAML'
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: default-pool
  namespace: metallb-system
spec:
  addresses:
    - 192.168.1.240-192.168.1.250
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: default-advertisement
  namespace: metallb-system
spec:
  ipAddressPools:
    - default-pool
YAML
```

Keep the address range outside the router's DHCP range.

### 3. Traefik *(reconstructed)*

The only value changed from the chart defaults is the dashboard route:

```bash
helm upgrade --install traefik traefik/traefik --version 39.0.7 \
  -n traefik --create-namespace -f helm/traefik/values.yaml --wait
kubectl -n traefik get svc traefik     # EXTERNAL-IP 192.168.1.240
```

See [`helm/traefik/README.md`](helm/traefik/README.md) for the dashboard, upgrades and exposing an application.

### 4. cert-manager *(reconstructed)*

The Helm release is stored in the `default` namespace, while the chart's `namespace` value puts the workloads in `cert-manager`. Use `-n default` for Helm commands on this release.

```bash
kubectl create namespace cert-manager
helm upgrade --install cert-manager jetstack/cert-manager --version v1.20.1 \
  -n default -f helm/cert-manager/values.yaml --wait
```

Then set up the `letsencrypt-cloudflare` ClusterIssuer, which is needed for certificates. See [`helm/cert-manager/README.md`](helm/cert-manager/README.md) for that and for troubleshooting.

### 5. Rook-Ceph *(reconstructed)*

Installed from Rook's example manifests, not with Helm:

```bash
git clone --depth 1 --branch v1.17.7 https://github.com/rook/rook.git /tmp/rook
kubectl create -f /tmp/rook/deploy/examples/crds.yaml \
               -f /tmp/rook/deploy/examples/common.yaml \
               -f /tmp/rook/deploy/examples/operator.yaml
kubectl create -f helm/rook/cluster-custom.yaml     # update this file first, see below
kubectl create -f /tmp/rook/deploy/examples/toolbox.yaml
```

> **`cluster-custom.yaml` does not match the running cluster.** Change these fields before using it:
>
> | Field | In the file | Running |
> |---|---|---|
> | `cephVersion.image` | `quay.io/ceph/ceph:v18.2.2` | `quay.io/ceph/ceph:v19.2.3` |
> | `storage.useAllDevices` | `true` | `false` |

The cluster has 3 monitors, 2 managers and 2 OSDs. The OSDs use the whole 60 GiB `sdb` disk on `k3s-worker-1` and `k3s-worker-2`.

The block pool and StorageClass are not saved in this repo. This is what runs now:

```bash
kubectl apply -f - <<'YAML'
apiVersion: ceph.rook.io/v1
kind: CephBlockPool
metadata:
  name: replicapool
  namespace: rook-ceph
spec:
  failureDomain: host
  replicated:
    size: 2
    requireSafeReplicaSize: true
---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: rook-ceph-block
provisioner: rook-ceph.rbd.csi.ceph.com
parameters:
  clusterID: rook-ceph
  pool: replicapool
  imageFormat: "2"
  imageFeatures: layering
  csi.storage.k8s.io/provisioner-secret-name: rook-csi-rbd-provisioner
  csi.storage.k8s.io/provisioner-secret-namespace: rook-ceph
  csi.storage.k8s.io/controller-expand-secret-name: rook-csi-rbd-provisioner
  csi.storage.k8s.io/controller-expand-secret-namespace: rook-ceph
  csi.storage.k8s.io/node-stage-secret-name: rook-csi-rbd-node
  csi.storage.k8s.io/node-stage-secret-namespace: rook-ceph
  csi.storage.k8s.io/fstype: ext4
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: Immediate
YAML
```

`local-path` is still the default StorageClass, so set `storageClassName: rook-ceph-block` on a PVC to use Ceph. `Retain` means the Ceph volume is kept when its PVC is deleted.

Check the health with:

```bash
kubectl -n rook-ceph get cephcluster
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph status
```

### 6. Argo CD

```bash
helm upgrade --install argocd argo/argo-cd --version 10.20.14 \
  -n argocd --create-namespace -f helm/argocd/values.yaml --wait
```

See [`helm/argocd/README.md`](helm/argocd/README.md) for login, upgrades and troubleshooting.

## Repository contents

| Path | What it is |
|---|---|
| `helm/argocd/` | Values and documentation for Argo CD |
| `helm/traefik/` | Values and documentation for Traefik |
| `helm/cert-manager/` | Values, Let's Encrypt issuer and documentation for cert-manager |
| `helm/rook/cluster-custom.yaml` | `CephCluster` manifest, see the warning in [step 5](#5-rook-ceph-reconstructed) |

Charts are not stored here. Helm downloads them from the repositories added above, at the version given in each command.

## Check what is installed

```bash
helm list -A                          # Traefik, cert-manager, Argo CD
helm get values <release> -n <namespace>
kubectl -n argocd get applications    # apps deployed by Argo CD
kubectl get pods -A
```
