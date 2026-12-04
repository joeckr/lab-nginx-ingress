# Security & Hardened Architecture

Modern hardened Kubernetes environments (such as Talos Linux or clusters with Pod Security Admission enabled) enforce least privilege and namespace isolation. This wrapper chart is specifically tailored to meet the Kubernetes **Pod Security Standards (PSS) `restricted` profile**.

---

## Hardened Container Standards (Kubernetes PSS `restricted`)

Under the Kubernetes **Pod Security Admission (PSA)** `restricted` profile:

- **Must Run As Non-Root**: The pod specification sets `podSecurityContext.runAsNonRoot: true` with non-root UID `101` (`www-data`) and GID `82`. Containers cannot execute as UID 0.
- **No Host Namespaces (`hostNetwork: false`)**: The controller runs inside its own network namespace, preventing unauthorized access to the host's network interfaces and loopback stack.
- **Linux Capabilities (`NET_BIND_SERVICE`)**: The container drops `ALL` capabilities and selectively adds back only `NET_BIND_SERVICE`. This complies with PSS `restricted` (which explicitly allows `NET_BIND_SERVICE`) and avoids kernel `EPERM` ("Operation not permitted") errors when `dumb-init` launches capability-bearing binaries under `allowPrivilegeEscalation: false`.
- **Disallow Privilege Escalation**: Pods enforce `securityContext.allowPrivilegeEscalation: false` to prevent child processes from acquiring additional privileges.
- **RuntimeDefault Seccomp**: Workloads enforce `seccompProfile: { type: RuntimeDefault }` to restrict syscalls to safe defaults.
- **Group Isolation**: Configured with `fsGroup: 82` matching the controller's runtime group.

---

## Compliance Matrix

| Security Dimension | Restricted Standard Requirement | Implementation in This Repo |
|---|---|---|
| **Workload Execution** | Non-root UID (`runAsNonRoot: true`) | UID `101` (`www-data`), GID `82`, `runAsNonRoot: true` |
| **Group Permissions** | Non-root GID / `fsGroup` | `fsGroup: 82` (`www-data`) |
| **Host Namespaces** | Forbidden (`hostNetwork: false`) | `hostNetwork: false`, `dnsPolicy: ClusterFirst` |
| **Capabilities** | Drop `ALL`, allow only `NET_BIND_SERVICE` | `capabilities.drop: ["ALL"]`, `capabilities.add: ["NET_BIND_SERVICE"]` |
| **Privilege Escalation** | Prohibited (`allowPrivilegeEscalation: false`) | `allowPrivilegeEscalation: false` |
| **Seccomp Profile** | `RuntimeDefault` or `Localhost` | `seccompProfile: { type: RuntimeDefault }` |
| **Service Account Token** | Enabled for controller API access | Managed via upstream chart RBAC & ServiceAccount |
| **Traffic Exposure** | Standard Kubernetes Service | `type: LoadBalancer` exposing ports `80` and `443` |
