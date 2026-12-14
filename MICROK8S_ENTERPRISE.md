<!-- SPDX-License-Identifier: EPL-2.0 -->

# Eclipse Che — Ubuntu MicroK8s Enterprise Stack (`elazzi`, `v2.0.2`)

This fork coordinates a **100% clean-room EPL-2.0** deployment of Eclipse Che tailored for **Ubuntu MicroK8s** with full **Enterprise CDE** capabilities, engineered for **1 to 300 concurrent developers working on 50-million-LOC monorepos** (`0` OSV CVEs):

- **Enterprise Developer & Admin Console (`che-console` `v2.0.2`)** — Fixed-sidebar portal with single-call `/v1/bootstrap`, `EventSource` SSE push, strict Admin/Developer allowlist RBAC, `bcrypt` + CSRF/CSP/HSTS hardening, `--auto-tls` TLS 1.3 + `SIGTERM` drain, canonical `<username>-<uid>-<customtext>` workspace naming, `+Disk` online PVC resize (`PATCH /v1/ws/<name>/storage`), template drift `Upgrade`, thin-clone `Clone`, `AES-256-GCM` `/secrets`, `/health` + `OOMKilled` alerts, and unconditional HTTP + WS owner-gated `/ide/<ws>/` Browser IDE proxy.
- **300-User × 50M-LOC Scale, PostgreSQL 16 HA & Sparse `ext4` / PowerStore CSI** — Dual-backend PostgreSQL 16 HA datastore (`pkg/store`: `che_kv_state` JSONB CAS with compare-and-swap retries + `che_leader_leases` across all control-plane domains), collision-proof `<user>-<hash8>-che` Namespaces (`PodSecurity=restricted`, `RoleBinding` + CEL `ValidatingAdmissionPolicy`), **Dell PowerStore CSI** (`powerstore-ext4`, `MaxClones: 32` snapshots) or zero-dependency **`che-nfs-ext4-csi`** (loop-mounted sparse `ext4` disk images with split-brain lock + heartbeat, `e2fsck -p`, online `losetup -c`/`resize2fs`, and `VolumeContentSource` cloning), unique kernel UIDs (`[100000, 599999]`) + `4.19M inotify` watches, 32-worker batched heartbeats (400 workspaces -> 1 DB write), and Prometheus `/metrics` + Grafana pack (`deploy/monitoring/`).
- **Microsoft Entra ID OIDC (`PKCE S256` + `nonce`) + XSW-Safe SAML 2.0 SP + SCIM 2.0 + Groups** — AES-256-GCM encrypted `oidc.enc` / `saml.enc`, `pkg/netguard` DNS-pinning SSRF/IMDS protection, single-pass DOM XMLDSig SAML verifier, fail-closed `/scim/v2/*` with instant active-session & SSH CA revocation, and IdP group-to-team auto-sync.
- **Multi-Window VS Code, IntelliJ Gateway, OpenSSH CA & Self-Service CLI** — Short-lived (8h) Ed25519 user certs (`che-ssh-ca`), `curl -fsSL <console>/cli/install.sh | sh` onboarding + `che-ssh-auth doctor`, `che-ssh-auth stdio --auto-direct` (`300ms` Calico BGP `PodIP:2222` fast-path + TLS 1.3 HTTP `101 Upgrade` relay), stateless 3-replica `che-ssh-relay` (`:8092`/`:18092` + `--auto-tls` + PDB), multi-window Native VS Code (`?windowId=_blank`), JetBrains Gateway IntelliJ (`jetbrains-gateway://`), modular workspace Dockerfiles (`java21`, `python`, `golang`, `node`, `intellij`), and async `dotfiles_repo` + `post_start_script`.
- **4-Layer GitHub Copilot Enterprise-Only AI RBAC & Reproducible Terraform Lab** — Default-deny `che-policy-webhook` (`DevWorkspace` + `v1/Pod` + `ephemeralContainers`), BYO AI key blocking, order-10 Calico Cloud IMDS deny `GlobalNetworkPolicy`, DNS-pinned `che-copilot-egress-proxy`, PostgreSQL backup/restore (`scripts/backup-restore-postgres.sh`), and turnkey Terraform/OpenTofu AWS Private Client VPN lab (`terraform/aws-private-vpn-lab/`).

## Repository Map (`github.com/elazzi`)

| Repository | Role |
| :--- | :--- |
| https://github.com/elazzi/che-microk8s-extensions | Clean-room EPL-2.0 Go suite (`11` `cmd/*` binaries incl. `che-nfs-ext4-csi`, `28` `pkg/*` packages, `>= 85%` coverage gate, `0` OSV CVEs), Helm chart (`2.0.2`), Kustomize bundle, modular workspace Dockerfiles, Grafana/Prometheus monitoring pack, and Terraform AWS Private VPN lab (`v2.0.2`) |
| https://github.com/elazzi/che-dashboard | Entra ID group template catalog API, `CHE_AI_COPILOT_ENTERPRISE_ONLY` guard, multi-window VS Code (`?windowId=_blank`), JetBrains Gateway IntelliJ actions, `v2.0.2` Quotas/Insights/Port-Share/Health+Logs/Ops components, and `node:24.24.0-alpine3.25` CVE-patched dependencies |
| https://github.com/elazzi/che-operator | MicroK8s Enterprise `CheCluster` sample profiles (`powerstore-ext4` & `che-nfs-ext4` with `persistUserHome: false` and `2Gi` workspace floor) on `go 1.26.12` (`0` active `go.mod`/`stdlib` CVEs) |
| https://github.com/elazzi/devworkspace-operator | DevWorkspace engine with cherry-picked upstream multi-tenant DWOC operator-namespace restriction (`devfile/devworkspace-operator#1753`) and `imagePullPolicy` reconcile fix (`#1728`) |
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

Windows/Linux developers run `curl -fsSL <console-url>/cli/install.sh | sh` (and `che-ssh-auth doctor`) or download `che-ssh-auth-v2.0.2-windows-amd64.exe` from [che-microk8s-extensions releases](https://github.com/elazzi/che-microk8s-extensions/releases) and run `deploy/windows/setup-windows-ssh.ps1` to connect directly with Native VS Code (multi-window + GitHub Copilot Enterprise) or JetBrains Gateway (IntelliJ IDEA).
