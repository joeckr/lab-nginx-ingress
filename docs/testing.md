# Testing & Validation

---

## 1. Build Chart Dependencies

Before linting or rendering, download the upstream `ingress-nginx` dependency tarball:

```sh
mise run helm-d
# or: helm dependency build deploy/helm/
```

---

## 2. Linting, Manifest Rendering & Security Checks

Validate chart syntax, render Kubernetes manifests, and scan `deploy/` for misconfigurations:

```sh
# Lint the chart
mise run helm-l
# or: helm lint deploy/helm/

# Render templates to rendered.yaml
mise run helm-t
# or: helm template test deploy/helm/ > rendered.yaml

# Scan deploy/ with Trivy
mise run trivy-config

# Run all repository hook checks
mise run check
```

---

## 3. Deploying to the Kubernetes Cluster

Deploy the controller to your active cluster:

```sh
mise run helm-i
# or: helm install test deploy/helm/
```

---

## 4. Verifying Health & Controller Status

Verify that all controller pods run cleanly without restarts or Pod Security Admission rejections:

```sh
# Check pod status
kubectl get pods -l app.kubernetes.io/name=ingress-nginx

# Inspect pod events for any security policy rejections
kubectl describe pod -l app.kubernetes.io/name=ingress-nginx

# Stream controller logs
kubectl logs -l app.kubernetes.io/name=ingress-nginx -f

# Verify the LoadBalancer service
kubectl get svc -l app.kubernetes.io/name=ingress-nginx
```

---

## 5. Uninstalling from the Cluster

Clean up the deployed release:

```sh
mise run helm-u
# or: helm uninstall test
```
