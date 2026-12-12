<!-- SPDX-License-Identifier: EPL-2.0 -->

# Eclipse Che — Ubuntu MicroK8s Enterprise Stack (`elazzi`, `v2.0.1`)

This fork coordinates a **100% clean-room EPL-2.0** deployment of Eclipse Che tailored for **Ubuntu MicroK8s** with full **Coder Enterprise** operational parity, engineered for **1 to 300 concurrent developers working on 50-million-LOC monorepos** (`0` OSV CVEs):

- **Enterprise Developer & Admin Console (`che-console` `v2.0.1`)** — Fixed-sidebar enterprise portal with single-call `/v1/bootstrap`, `EventSource` SSE live delta push, strict Admin/Developer allowlist RBAC, `bcrypt` + CSRF/CSP/HSTS hardening, TLS 1.3 support, and unconditional HTTP + WebSocket owner-gated `/ide/<workspace>/` Browser VS Code proxy.
- **300-User × 50M-LOC Scale, PostgreSQL 16 HA & Dedicated RWO Storage** — Dual-backend HA datastore (`--database-mode postgres` `che_kv_state` JSONB CAS + `che_leader_leases` distributed leader election), collision-proof `<user>-<hash8>-che` Namespaces (`PodSecurity=restricted`, per-namespace `RoleBinding` + CEL `ValidatingAdmissionPolicy`), dedicated per-workspace RWO PVCs (**Dell PowerStore CSI** `powerstore-ext4` with `MaxClones: 32` `VolumeSnapshot` thin-clones, or `microk8s-hostpath`), unique kernel UIDs (`[100000, 599999]`) + `4.19M inotify` watches preventing monorepo watcher exhaustion, retained stopped storage (`SuspendCompute`), and per-user quota overrides.
- **Microsoft Entra ID OIDC (`PKCE S256` + `nonce`) + XSW-Safe SAML 2.0 SP + SCIM 2.0 + Groups** — AES-256-GCM encrypted `oidc.enc` / `saml.enc`, `pkg/netguard` DNS-pinning SSRF/IMDS protection, single-pass DOM XMLDSig SAML verifier, fail-closed `/scim/v2/*` with instant active-session & SSH CA revocation, and IdP group-to-team auto-sync.
- **OpenSSH CA + `--auto-direct` BGP Fast-Path & Stateless 3-Replica SSH Relay** — Short-lived (8h) Ed25519 user certificates (`che-ssh-ca`), `che-ssh-auth stdio --auto-direct` (`300ms` Calico BGP `PodIP:2222` fast-path with TLS 1.3 HTTP `101 Upgrade` relay fallback), and stateless `che-ssh-relay` (`:8092` / `:18092`).
- **4-Layer GitHub Copilot Enterprise-Only AI RBAC & Reproducible Terraform Lab** — Default-deny `che-policy-webhook` (`DevWorkspace` + `v1/Pod` + `ephemeralContainers`), BYO AI key blocking, order-10 Calico Cloud IMDS deny `GlobalNetworkPolicy`, DNS-pinned `che-copilot-egress-proxy`, and turnkey Terraform/OpenTofu AWS Private Client VPN lab (`terraform/aws-private-vpn-lab/`).

## Repository Map (`github.com/elazzi`)

| Repository | Role |
| :--- | :--- |
| https://github.com/elazzi/che-microk8s-extensions | Clean-room EPL-2.0 Go suite (`10` `cmd/*` binaries, `28` `pkg/*` packages, `0` OSV CVEs), Helm chart (`2.0.1`), Kustomize bundle, Terraform AWS Private VPN lab, deployment infographics/guides, agent skills/rules, and [`v2.0.1` binary releases](https://github.com/elazzi/che-microk8s-extensions/releases/tag/v2.0.1) |
| https://github.com/elazzi/che-dashboard | Entra ID group-filtered template catalog API, `CHE_AI_COPILOT_ENTERPRISE_ONLY` guard, Quotas/Insights/Port-Share/Build-Log views, **Open in Windows VS Code (Remote-SSH)**, and `node:24.24.0-alpine3.25` CVE-patched dependencies (`4b8a0c4`) |
| https://github.com/elazzi/che-operator | MicroK8s Enterprise `CheCluster` sample profile (`config/samples/microk8s-enterprise/`) on `go 1.26.12` (`0` active `go.mod`/`stdlib` CVEs, `f94e196`) |
| https://github.com/elazzi/devworkspace-operator | Clean upstream DevWorkspace engine (zero forks/patches required) |
| https://github.com/elazzi/che | Umbrella documentation & stack entrypoint (this repository) |

## Quickstart Options (`elazzi/che-microk8s-extensions`)

```bash
git clone https://github.com/elazzi/che-microk8s-extensions.git
cd che-microk8s-extensions

# Option A — 30-Second Zero-K8s Local Sandbox:
./scripts/deploy-local.sh start

# Option B — Reproducible AWS Private VPC + Mutual-TLS Client VPN + MicroK8s Lab:
cd terraform/aws-private-vpn-lab && terraform init && terraform apply
sudo openvpn --config "$(terraform output -raw ovpn_config_path)" --daemon
./scripts/onboard-workstation.sh && ./scripts/verify-lab.sh

# Option C — Production / 300-User × 50M-LOC Ubuntu MicroK8s Cluster:
cp deploy/config.env.example cluster.env && $EDITOR cluster.env
./scripts/render-cluster-config.sh cluster.env ./rendered
./scripts/microk8s-preflight.sh --scale-300
./scripts/install-microk8s.sh
```

Windows developers download `che-ssh-auth-v2.0.1-windows-amd64.exe` from the [v2.0.1 Release](https://github.com/elazzi/che-microk8s-extensions/releases/tag/v2.0.1) and run `deploy/windows/setup-windows-ssh.ps1` to connect directly with Native Microsoft VS Code + GitHub Copilot Enterprise.
