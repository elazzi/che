# Eclipse Che — Ubuntu MicroK8s Enterprise Stack (`elazzi`)

This fork coordinates a **100% clean-room EPL-2.0** deployment of Eclipse Che tailored for **Ubuntu MicroK8s** with:
- **Real routable IPv4 addresses on workspace pods** (Calico BGP non-NAT `IPPool` or Multus Macvlan)
- **Native OpenSSH access** via Entra ID short-lived user certificates (`che-ssh-ca` + `che-agent`) — zero `kubeconfig`, zero `PermitEmptyPasswords`
- **Dell PowerStore CSI** per-workspace persistent storage (`per-workspace` RWO + `persistUserHome` + `VolumeSnapshot`)
- **Azure Entra ID OIDC** + **group-based template RBAC**
- **Dual VS Code** — Browser (`che-code`) **and** Native Windows VS Code (`Remote - SSH`) sharing the same pod and PowerStore PVC
- **Application RBAC for AI — GitHub Copilot Enterprise ONLY** (immutable webhook pod label + L7 egress proxy + Windows VS Code enterprise extension policy)

## Repository Map (`github.com/elazzi`)

| Repository | Role |
| :--- | :--- |
| https://github.com/elazzi/che-microk8s-extensions | Clean-room EPL-2.0 Go suite (`che-agent`, `che-ssh-ca`, `che-ssh-auth.exe`, `che-policy-webhook`, `che-copilot-egress-proxy`, `che-lifecycle-controller`, `che-pod-sync`), Kustomize bundle, Helm chart, Grafana dashboard, and [`v0.2.0` binary releases](https://github.com/elazzi/che-microk8s-extensions/releases/tag/v0.2.0) |
| https://github.com/elazzi/che-dashboard | Entra ID group-filtered template catalog API, `CHE_AI_COPILOT_ENTERPRISE_ONLY` guard on `aiConfig`, and one-click **Open in Windows VS Code (Remote-SSH)** workspace action |
| https://github.com/elazzi/che-operator | MicroK8s Enterprise `CheCluster` sample profile (`config/samples/microk8s-enterprise/`) |
| https://github.com/elazzi/devworkspace-operator | Clean upstream DevWorkspace engine (zero forks/patches required) |
| https://github.com/elazzi/che | Umbrella documentation & stack entrypoint (this repository) |

## Quickstart on Ubuntu MicroK8s

```bash
git clone https://github.com/elazzi/che-microk8s-extensions.git
cd che-microk8s-extensions

# 1. Configure your Entra ID Tenant/Client/Group OIDs, BGP CIDRs, GHE domain & PowerStore StorageClass
cp deploy/config.env.example cluster.env
$EDITOR cluster.env
./scripts/render-cluster-config.sh cluster.env ./rendered

# 2. Verify cluster prerequisites & deploy
./scripts/microk8s-preflight.sh
./scripts/install-microk8s.sh
```

Windows developers download `che-ssh-auth-v0.2.0-windows-amd64.exe` from the [v0.2.0 Release](https://github.com/elazzi/che-microk8s-extensions/releases/tag/v0.2.0) and run `deploy/windows/setup-windows-ssh.ps1` to connect directly with Native Microsoft VS Code + GitHub Copilot Enterprise.
