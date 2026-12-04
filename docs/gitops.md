# GitOps (Flux CD)

Upon release, GitHub Actions packages [`deploy/helm/`](../deploy/helm/) (bundling the locked `ingress-nginx` subchart dependency) and publishes it as an OCI artifact to GHCR (`oci://ghcr.io/joeckr/charts/ingress-nginx`).

---

## Reconciling with Flux CD (`OCIRepository` + `HelmRelease`)

Point a Flux `OCIRepository` and `HelmRelease` at the published GHCR OCI chart:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ingress-nginx
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
---
apiVersion: source.toolkit.fluxcd.io/v1beta2
kind: OCIRepository
metadata:
  name: ingress-nginx
  namespace: flux-system
spec:
  interval: 1h
  url: oci://ghcr.io/joeckr/charts/ingress-nginx
  ref:
    semver: ">=0.1.0"
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: ingress-nginx
  namespace: ingress-nginx
spec:
  interval: 30m
  targetNamespace: ingress-nginx
  chartRef:
    kind: OCIRepository
    name: ingress-nginx
    namespace: flux-system
```

Any cluster-specific overrides (such as LoadBalancer annotations or additional ConfigMap keys) can be supplied under `spec.values.ingress-nginx.controller`.
