# Deployment Guide

This repository maintains [`deploy/helm/`](../deploy/helm/) as the Helm wrapper chart overriding the official upstream [`ingress-nginx`](https://kubernetes.github.io/ingress-nginx) chart (version `4.15.1`, controller `v1.15.1`) with rootless, hardened defaults for Kubernetes clusters enforcing the `restricted` Pod Security Standard.

---

## Chart Defaults & Overrides

[`deploy/helm/values.yaml`](../deploy/helm/values.yaml) configures the following defaults on top of upstream `ingress-nginx`:

| Setting | Default in `deploy/helm/values.yaml` | Purpose |
|---|---|---|
| `ingress-nginx.controller.kind` | `DaemonSet` | Deploys controller pods across cluster nodes for compact lab environments. |
| `ingress-nginx.controller.hostNetwork` / `dnsPolicy` | `false` / `ClusterFirst` | Avoids host namespace violations and maintains full container network isolation. |
| `ingress-nginx.controller.podSecurityContext` | `runAsNonRoot: true`, `fsGroup: 82`, `seccompProfile: RuntimeDefault` | Enforces non-root execution and PSS `restricted` pod-level defaults. |
| `ingress-nginx.controller.containerSecurityContext` | `runAsUser: 101`, `runAsGroup: 82`, `allowPrivilegeEscalation: false`, drop `ALL`, add `NET_BIND_SERVICE` | Runs as `www-data` with minimal capabilities required to bind ports `80`/`443` under `dumb-init`. |
| `ingress-nginx.controller.service` | `enabled: true`, `type: LoadBalancer` | Routes incoming HTTP/HTTPS traffic via a standard `LoadBalancer` Service without hostPort mappings. |
| `ingress-nginx.controller.admissionWebhooks.enabled` | `false` | Disables admission validation webhooks to eliminate certgen bootstrap overhead in lab clusters. |
| `ingress-nginx.controller.resources` | Requests `100m`/`90Mi`, Limits `500m`/`256Mi` | Predictable resource bounds for lab nodes. |
| `ingress-nginx.controller.tolerations` | `node-role.kubernetes.io/control-plane:NoSchedule` (`Exists`) | Allows scheduling on control-plane nodes in compact clusters. |
| `ingress-nginx.controller.config` | `use-forwarded-headers: "true"`, `client-max-body-size: "50m"`, `ssl-redirect: "false"` | Pre-tuned proxy headers, upload size limit, and HTTP routing defaults. |

---

## Deploying via Helm CLI (`mise`)

### 1. Build Dependencies, Lint & Render

```sh
# Download upstream ingress-nginx dependency tarball
mise run helm-d

# Lint and render manifests
mise run helm-l
mise run helm-t
```

### 2. Install to Kubernetes

```sh
# Development / test release (`test` in current namespace)
mise run helm-i
# or: helm install test deploy/helm/

# Dedicated namespace installation (local chart or GHCR OCI)
helm upgrade --install ingress-nginx deploy/helm/ \
  --namespace ingress-nginx \
  --create-namespace

# Or install directly from GHCR OCI registry
helm upgrade --install ingress-nginx oci://ghcr.io/joeckr/charts/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace
```

### 3. Uninstall

```sh
# Development / test release teardown
mise run helm-u
# or: helm uninstall test

# Dedicated namespace teardown
helm uninstall ingress-nginx --namespace ingress-nginx
```

For GitOps deployments via Flux CD, see [GitOps (Flux CD)](gitops.md). For cluster health verification steps, see [Testing & Validation](testing.md).
