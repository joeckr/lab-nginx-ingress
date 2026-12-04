# Documentation

Detailed documentation for `lab-nginx-ingress` lives in this directory, keeping the root [`README.md`](../README.md) focused on a high-level overview and quick start.

## Contents

- [Deployment Guide](deployment.md) — Chart defaults & overrides (`deploy/helm/values.yaml`), Helm CLI installation, and uninstallation.
- [GitOps (Flux CD)](gitops.md) — Reconciling the published GHCR OCI chart (`oci://ghcr.io/joeckr/charts/ingress-nginx`) via Flux CD.
- [Security & Hardened Architecture](security.md) — Kubernetes Pod Security Standards (`restricted`) architecture, `NET_BIND_SERVICE` rationale, and compliance matrix.
- [Testing & Validation](testing.md) — Dependency building, chart linting, template rendering, Trivy config scanning, and live cluster verification.
