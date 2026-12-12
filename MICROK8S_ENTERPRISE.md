<!-- SPDX-License-Identifier: EPL-2.0 -->

# Eclipse Che — Ubuntu MicroK8s Enterprise Stack (`elazzi`, `v1.6.0`)

This fork coordinates a **100% clean-room EPL-2.0** deployment of Eclipse Che tailored for **Ubuntu MicroK8s** with full **Coder Enterprise** operational parity:
- **Enterprise Developer & Admin Console (`che-console`)** — Fixed-sidebar enterprise portal with strict Admin/Developer RBAC, TLS 1.3 support, template/preset wizard, and owner-gated `/ide/<workspace>/` Browser VS Code HTTP + WebSocket proxy.
- **Dedicated Per-Workspace `ReadWriteOnce` PVCs & Per-User Storage Quotas** — Automatic per-user `<user>-che` Namespace (`PodSecurity=restricted`), Kubernetes `ResourceQuota` (`user-storage-quota`), dedicated per-workspace RWO PVCs (**Dell PowerStore CSI** `powerstore-ext4` or `microk8s-hostpath`), retained storage quota while `Stopped`, and per-group + per-user quota overrides.
- **Microsoft Entra ID OIDC (`PKCE S256`) + SAML 2.0 SP + SCIM 2.0 + Enterprise Groups** — Encrypted `oidc.enc` / `saml.enc` state, bearer-authenticated `/scim/v2/*` with instant active-session revocation, and IdP group-to-team auto-sync.
- **Native OpenSSH CA + High-Throughput Wildcard SSH Relay** — Short-lived (8h) Ed25519 user certificates (`che-ssh-ca`), persistent workspace host keys (`che-agent --host-key-file`), direct routable IPv4 SSH (Calico BGP / Multus), and token-authenticated wildcard SSH relay (`che.<workspace>` via `che-ssh-auth stdio` at `~76 MiB/s`).
- **Dual VS Code** — Primary Native Windows/Linux VS Code (`Remote - SSH` `vscode://` deep-link) with official GitHub Copilot Enterprise + secondary owner-isolated Browser VS Code (`/ide/<workspace>/`).
- **4-Layer GitHub Copilot Enterprise-Only AI RBAC** — Default-deny `che-policy-webhook` (`--require-catalog-template=true`), BYO AI API key blocking, immutable `ai.che.eclipse.org/copilot-access` pod label + HMAC stamp, zero-trust `NetworkPolicy`, and `che-copilot-egress-proxy` (`enterprise_domain_only`).

## Repository Map (`github.com/elazzi`)

| Repository | Role |
| :--- | :--- |
| https://github.com/elazzi/che-microk8s-extensions | Clean-room EPL-2.0 Go suite (9 `cmd/*` binaries, 25 `pkg/*` packages), Helm chart, Kustomize bundle, Grafana dashboard, agent skills/rules, and [`v1.6.0` binary releases](https://github.com/elazzi/che-microk8s-extensions/releases/tag/v1.6.0) |
| https://github.com/elazzi/che-dashboard | Entra ID group-filtered template catalog API, `CHE_AI_COPILOT_ENTERPRISE_ONLY` guard, Quotas/Insights/Port-Share/Build-Log views, and **Open in Windows VS Code (Remote-SSH)** |
| https://github.com/elazzi/che-operator | MicroK8s Enterprise `CheCluster` sample profile (`config/samples/microk8s-enterprise/`) |
| https://github.com/elazzi/devworkspace-operator | Clean upstream DevWorkspace engine (zero forks/patches required) |
| https://github.com/elazzi/che | Umbrella documentation & stack entrypoint (this repository) |

## Quickstart on Ubuntu MicroK8s

```bash
git clone https://github.com/elazzi/che-microk8s-extensions.git
cd che-microk8s-extensions

# 1. Configure your Entra ID / SAML settings, BGP CIDRs, GHE domain & PowerStore StorageClass
cp deploy/config.env.example cluster.env
$EDITOR cluster.env
./scripts/render-cluster-config.sh cluster.env ./rendered

# 2. Verify cluster prerequisites & deploy
./scripts/microk8s-preflight.sh
./scripts/install-microk8s.sh
```

Windows developers download `che-ssh-auth-v1.6.0-windows-amd64.exe` from the [v1.6.0 Release](https://github.com/elazzi/che-microk8s-extensions/releases/tag/v1.6.0) and run `deploy/windows/setup-windows-ssh.ps1` to connect directly with Native Microsoft VS Code + GitHub Copilot Enterprise.
