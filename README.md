# Inception-of-Things

Hands-on Kubernetes with **K3s** and **K3d**: a multi-node cluster, an Ingress-routed
multi-app setup, and a full GitOps pipeline with **Argo CD**.

## Repository structure

```
p1/   Vagrantfile + scripts/   → 2-node K3s cluster (server + worker)
p2/   Vagrantfile + scripts/ + confs/   → 3 apps behind a Traefik Ingress
p3/   scripts/ + confs/   → K3d cluster + Argo CD (GitOps)
```

## Prerequisites

- **p1 / p2:** VirtualBox + Vagrant (run `vagrant up` from a Windows shell in each folder).
- **p3:** Docker Desktop (running) + kubectl + k3d. On Windows, install k3d with
  `winget install k3d.k3d`.

---

## Part 1 — 2-node K3s cluster (`p1/`)

Two VMs on the host-only network `192.168.56.0/24`:

| Machine       | Role         | IP               |
| ------------- | ------------ | ---------------- |
| `amidoyanS`   | K3s server   | `192.168.56.110` |
| `amidoyanSW`  | K3s agent    | `192.168.56.111` |

**Bring up:**

```powershell
cd p1
vagrant up
```

**Verify (2 nodes Ready):**

```powershell
vagrant ssh amidoyanS -c "sudo kubectl get nodes -o wide"
```

The server installs K3s pinned to its host-only IP (`--node-ip`, `--flannel-iface=enp0s8`) and
writes the join token to the shared `/vagrant/` folder; the worker reads that token and joins via
`K3S_URL=https://192.168.56.110:6443`.

---

## Part 2 — 3 apps + Ingress (`p2/`)

A single VM (`192.168.56.110`) running three web apps behind the built-in Traefik Ingress.
Routing is by HTTP `Host` header:

| Request Host   | App    | Replicas |
| -------------- | ------ | -------- |
| `app1.com`     | app1   | 1        |
| `app2.com`     | app2   | 3        |
| anything else  | app3   | 1        |

**Bring up:**

```powershell
cd p2
vagrant up
```

`install.sh` installs K3s, waits until the node is Ready, then `kubectl apply -f /vagrant/confs/`
(3 Deployments, 3 Services, 1 Ingress, 1 Traefik `IngressRoute` for the default/catch-all).

**Verify:**

```powershell
vagrant ssh amidoyanS -c "sudo kubectl get pods"          # app2 = 3/3
vagrant ssh amidoyanS -c "curl -s -H 'Host: app1.com'   http://192.168.56.110"
vagrant ssh amidoyanS -c "curl -s -H 'Host: app2.com'   http://192.168.56.110"
vagrant ssh amidoyanS -c "curl -s -H 'Host: unknown.com' http://192.168.56.110"   # -> app3
```

> The default backend uses a Traefik `IngressRoute` (`p2/confs/ingress-default.yaml`) because
> Traefik v2 ignores the standard Ingress `defaultBackend` field.

---

## Part 3 — K3d + Argo CD (GitOps) (`p3/`)

Runs on **Docker Desktop + k3d** (no VM). Argo CD continuously syncs a **separate public GitHub
repo** into the `dev` namespace. App: `wil42/playground`, port `8888`.

App manifests repo: <https://github.com/aaavvvooo/amidoyan-iot>

**Bring up:**

```powershell
# tools (once): Docker Desktop running, kubectl present
winget install k3d.k3d

# cluster
k3d cluster create iot --api-port 127.0.0.1:6445 -p "8888:8888@loadbalancer" --wait
kubectl config use-context k3d-iot

# namespaces + Argo CD
kubectl create namespace argocd
kubectl create namespace dev
kubectl apply --server-side -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=Available deployment --all -n argocd --timeout=300s

# point Argo CD at the app repo
kubectl apply -n argocd -f p3/confs/argocd-application.yaml
```

> Install Argo CD with `--server-side`: the `applicationsets` CRD is too large for a client-side
> `kubectl apply` (annotation size limit).

**Verify:**

```powershell
kubectl get applications -n argocd     # Synced / Healthy
kubectl get pods -n dev                # playground Running
kubectl port-forward -n dev svc/playground 8080:8888
# in another shell:
(curl http://localhost:8080/).Content  # {"status":"ok", "message": "v1"}
```

**GitOps demo (v1 → v2):** in the app repo edit `deployment.yaml`
(`image: wil42/playground:v1` → `:v2` — change **only** the image tag, not `apiVersion`),
commit + push. Argo CD auto-syncs (≤3 min) and the pod rolls to v2; `curl` then returns `v2`.

**Argo CD UI:**

```powershell
kubectl port-forward -n argocd svc/argocd-server 8090:443
# browse https://localhost:8090  (accept the self-signed cert)
# user: admin
# password: kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"  (base64-decode)
```

---

## Rebuild from clean

- **p1 / p2:** `vagrant destroy -f` then `vagrant up`.
- **p3:** `k3d cluster delete iot` then re-run the Part 3 bring-up commands.
