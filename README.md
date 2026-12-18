# lab-nginx-ingress

A Helm wrapper chart repository tailored for deploying a hardened, rootless NGINX Ingress Controller (`ingress-nginx`) to Kubernetes clusters enforcing Pod Security Standards (`restricted` profile).

> **Note**: This repository is an umbrella/wrapper Helm chart wrapping the official upstream [`ingress-nginx`](oci://dhi.io/nginx-ingress-chart) chart. It provides pre-configured, production-hardened defaults for clusters that enforce rootless execution across all namespaces.

---

## Features

- **Helm Wrapper Chart (`deploy/helm/`)**:
  - Overrides and configures the official upstream `ingress-nginx` chart (version `4.15.1`, controller `v1.15.1`).
  - **Rootless & Hardened by Default**: Strictly compliant with the Kubernetes **Pod Security Admission (PSA) `restricted` profile**.
  - **No Host Networking**: Sets `hostNetwork: false` and `dnsPolicy: ClusterFirst`, avoiding host namespace violations and ensuring full container isolation.
  - **Unprivileged User Execution**: Runs as non-root `UID 101` (`www-data`), `GID 82`, with `fsGroup: 82`.
  - **Least Privilege Capabilities**: Drops `ALL` capabilities and selectively adds only `NET_BIND_SERVICE` (permitted by PSS `restricted`) to bind ports 80 and 443 without root privileges or `dumb-init` execution errors.
  - **Service-Based Traffic Ingress**: Configured with a `LoadBalancer` service to route incoming traffic without requiring host port mapping.
  - **DaemonSet Architecture**: Deploys as a `DaemonSet` with control-plane tolerations for compact lab environments.
  - **Pre-Configured Ingress Settings**: Controller ConfigMap pre-tuned with `use-forwarded-headers: "true"`, `client-max-body-size: "50m"`, and `ssl-redirect: "false"`.
  - **Simplified Webhook Architecture**: Validation webhooks disabled by default to eliminate admission certgen bootstrap overhead in lab clusters.
- **Structured Documentation (`docs/`)**:
  - Dedicated documentation directory for deployment guides, GitOps, security standards, and testing workflows outside of the root README.
- **Environment & Tooling (`mise` & `hk`)**:
  - `mise.toml`: Tool version management (`helm`, `betterleaks`, `addlicense`, `trivy`, `actionlint`, `shellcheck`, `zizmor`, `hk`, `pkl`, `tombi`, `yamllint`) and task aliases.
  - `hk.pkl`: Git hooks and checks enforcing Conventional Commits, branch protection, secret scanning (`betterleaks`), Helm linting, IaC misconfiguration scanning (`trivy config`), workflow linting (`actionlint`), security audits (`zizmor`), YAML/TOML linting, shell checking (`shellcheck`), and license checks (`addlicense`).
- **GitHub Actions CI (`.github/workflows/`)**:
  - Reusable workflows powered by [`joeckr/ci-templates`](https://github.com/joeckr/ci-templates) (`v1.27.0`):
    - `lint.yml`: Lints GitHub Actions workflows (`actionlint`), Conventional Commits (`commitlint`), and shell scripts (`shellcheck`).
    - `security.yml`: Scans commits and PRs for secret leaks (`betterleaks`), IaC misconfigurations (`trivy-config` across `deploy/`), and workflow security audits (`zizmor`).
    - `release.yml`: Automated Semantic Versioning, git tagging, release notes, `deploy/helm/Chart.yaml` version syncing, and publishing the Helm chart to GHCR as an OCI artifact.
    - `test_release.yml`: PR dry-run preview for Semantic Versioning and Helm chart packaging.

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [Deployment Guide](docs/deployment.md) — Chart defaults & overrides, Helm CLI installation, and teardown.
- [GitOps (Flux CD)](docs/gitops.md) — Reconciling the published GHCR OCI chart with Flux CD.
- [Security & Hardened Architecture](docs/security.md) — Kubernetes PSS `restricted` compliance matrix and capability model.
- [Testing & Validation](docs/testing.md) — Local chart linting, template rendering, Trivy scanning, and cluster verification.

---

## Directory Structure

```text
.
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── lint.yml                 # Lints workflows, commits, and shell scripts
│       ├── security.yml             # Scans for secrets, IaC misconfigs, and workflow security
│       ├── release.yml              # Semantic release and Helm chart publishing to GHCR
│       └── test_release.yml         # PR dry-run test for releases and chart packaging
├── deploy/
│   └── helm/
│       ├── Chart.yaml               # Wrapper chart definition with ingress-nginx dependency
│       ├── Chart.lock               # Pinned dependency lockfile
│       ├── values.yaml              # Hardened rootless configuration overrides
│       ├── .helmignore              # Ignore rules for chart packaging
│       └── templates/
│           └── .gitkeep             # Wrapper chart templates placeholder
├── docs/
│   ├── README.md                    # Documentation index
│   ├── deployment.md                # Chart overrides and Helm deployment guide
│   ├── gitops.md                    # Flux CD deployment guide
│   ├── security.md                  # Hardened PSS restricted architecture & matrix
│   └── testing.md                   # Validation and cluster testing guide
├── compose.yml                      # Local lab service definition
├── hk.pkl                           # hk git hooks and checks configuration
├── mise.toml                        # Mise tools and tasks
└── README.md
```

---

## Quick Start & Tasks

### Setup

```sh
# Install tools and git hooks
mise run install
```

### Available Tasks

Run tasks with `mise run <task>`:

| Task | Description | Command |
|---|---|---|
| `install` | Install tools, set up git hooks, and apply GitHub repo settings | `hk install --mise` (depends on `repo-settings`) |
| `repo-settings` | Enable delete-branch-on-merge, security alerts, and branch ruleset via `gh` | `gh repo edit ...` |
| `hk` (or `check`) | Run all linters and hook checks | `hk check --all` |
| `helm-d` | Build Helm chart dependencies | `helm dependency build deploy/helm/` |
| `helm-l` | Lint Helm chart | `helm lint deploy/helm/` |
| `helm-t` | Render Helm chart templates to `rendered.yaml` | `helm template test deploy/helm/ > rendered.yaml` |
| `helm-i` | Install Helm chart to current Kubernetes cluster | `helm install test deploy/helm/` |
| `helm-u` | Uninstall Helm chart release from cluster | `helm uninstall test` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 --skip-dirs deploy/helm/charts deploy` |
| `trivy-fs` | Scan repository filesystem for security vulnerabilities | `trivy fs .` |

---

## Conventional Commits & Releases

Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat: add new feature` -> Triggers a **minor** release (e.g., `v1.0.0` -> `v1.1.0`).
- `fix: resolve issue` -> Triggers a **patch** release (e.g., `v1.0.0` -> `v1.0.1`).
- `feat!: breaking change` -> Triggers a **major** release.
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> Maintenance changes (no release bump).

Upon merging to `main`, the `release.yml` workflow automatically computes the next version, updates `version` and `appVersion` in `deploy/helm/Chart.yaml`, creates a Git tag, publishes a GitHub Release, and packages and pushes the Helm chart to GHCR.

For DHI chart dependency authentication, configure both GitHub Actions secrets `DHI_USERNAME` (Docker username) and `DHI_TOKEN` (Docker personal access token). Both Helm workflows pass them to the reusable workflow; if neither is set, it attempts dependency retrieval without logging in. GitHub does not provide repository secrets to workflows triggered by pull requests from forks, so those dry runs require unauthenticated access to the dependency.

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

Please refer to the `LICENSE` file for details.
