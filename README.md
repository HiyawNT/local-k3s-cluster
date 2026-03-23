# 🐳 K3s Cluster on Docker Compose

A lightweight, self-contained [K3s](https://k3s.io/) Kubernetes cluster (1 server + 2 agents) that runs entirely inside Docker containers. Ideal for local development, CI pipelines, and learning Kubernetes without a cloud provider.

---

## 📋 Table of Contents

- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [OS Compatibility](#os-compatibility)
- [Configuration](#configuration)
- [Accessing the Cluster](#accessing-the-cluster)
- [Scaling Agents](#scaling-agents)
- [Troubleshooting](#troubleshooting)
- [Security Notes](#security-notes)

---

## Architecture

```
┌──────────────────────────────────────────────────┐
│          Docker Bridge (k3s-net)                 │
│              172.20.0.0/16                       │
│                                                  │
│  ┌──────────────────┐                            │
│  │  server           │ 172.20.0.2                │
│  │  (control plane)  │ :6443 :80 :443            │
│  └────────┬─────────┘                            │
│           │ K3S_URL                              │
│  ┌────────┴──────────────────────┐               │
│  │                               │               │
│  ▼                               ▼               │
│  ┌──────────┐            ┌──────────┐            │
│  │  agent1  │ 172.20.0.3 │  agent2  │ 172.20.0.4 │
│  └──────────┘            └──────────┘            │
└───────────────────────────────────────────────── ┘
```

| Container | Role           | IP           | Exposed Ports    |
|-----------|----------------|--------------|------------------|
| `server`  | Control Plane  | 172.20.0.2   | 6443, 80, 443    |
| `agent1`  | Worker Node    | 172.20.0.3   | —                |
| `agent2`  | Worker Node    | 172.20.0.4   | —                |

---

## Prerequisites

### All platforms
- [Docker Engine](https://docs.docker.com/engine/install/) 24+
- [Docker Compose](https://docs.docker.com/compose/install/) v2 (`docker compose` not `docker-compose`)
- The following kernel modules loaded: `overlay`, `br_netfilter`, `vxlan`, `ip_tables`

```bash
# Verify modules
lsmod | grep -E 'overlay|br_netfilter|vxlan'

# Load if missing (temporary — add to /etc/modules for persistence)
sudo modprobe overlay br_netfilter vxlan
```

### Arch Linux (primary target)
```bash
# Install Docker
sudo pacman -S docker docker-compose
sudo systemctl enable --now docker

# Configure Docker daemon for cgroupv2
sudo mkdir -p /etc/docker
echo '{ "exec-opts": ["native.cgroupdriver=cgroupfs"] }' | sudo tee /etc/docker/daemon.json
sudo systemctl restart docker

# Add yourself to the docker group
sudo usermod -aG docker $USER && newgrp docker
```

### Ubuntu 22.04+ / Debian 12+
No extra cgroup configuration needed — cgroupv2 is the default and the compose file works as-is.

### Ubuntu 20.04 (cgroupv1)
In `docker-compose.yml`, change all `/sys/fs/cgroup` mounts from `:rw` to `:ro` and you may remove the `--kubelet-arg=cgroup-driver=cgroupfs` flags.

### Fedora / RHEL
If SELinux is enforcing, either configure a policy or set permissive mode temporarily:
```bash
sudo setenforce 0
```

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/your-username/k3s-docker-compose.git
cd k3s-docker-compose

# 2. Create the kubeconfig output directory
mkdir -p kubeconfig

# 3. Start the cluster
docker compose up -d

# 4. Wait ~30 seconds for the server to initialise, then verify
docker compose logs server | grep "Node controller sync successful"

# 5. Use kubectl with the generated kubeconfig
export KUBECONFIG=$(pwd)/kubeconfig/kubeconfig.yaml
kubectl get nodes
```

Expected output:
```
NAME          STATUS   ROLES                  AGE   VERSION
<server-id>   Ready    control-plane,master   1m    v1.29.4+k3s1
<agent1-id>   Ready    <none>                 45s   v1.29.4+k3s1
<agent2-id>   Ready    <none>                 45s   v1.29.4+k3s1
```

---

## OS Compatibility

| OS                      | cgroupv? | Works out of the box? | Notes                                    |
|-------------------------|----------|-----------------------|------------------------------------------|
| Arch Linux              | v2       | ✅ Yes                 | Primary target; see Prerequisites above  |
| Ubuntu 22.04+           | v2       | ✅ Yes                 | No extra config needed                   |
| Ubuntu 20.04            | v1       | ⚠️ Minor change        | Change cgroup mounts to `:ro`            |
| Fedora 37+              | v2       | ✅ Yes                 | Disable SELinux if blocking              |
| Debian 12               | v2       | ✅ Yes                 | No extra config needed                   |
| macOS (Docker Desktop)  | VM       | ✅ Yes                 | Runs inside Linux VM; ports via VM layer |
| Windows (WSL2)          | v2       | ⚠️ Requires setup      | Enable systemd in WSL2; see below        |

### Windows / WSL2 setup
```ini
# /etc/wsl.conf
[boot]
systemd=true
```
Then restart WSL2: `wsl --shutdown` in PowerShell.

---

## Configuration

### Change the cluster token
The `K3S_TOKEN` value is the shared secret between server and agents. Replace it with a strong random value before deploying anywhere:

```bash
# Generate a secure token
openssl rand -hex 32
```

Update the token in **all three** service definitions in `docker-compose.yml`.

### Change the K3s version
Update the `image` tag in all three services:
```yaml
image: rancher/k3s:v1.30.0-k3s1   # example — check https://github.com/k3s-io/k3s/releases
```

### Change the network subnet
If `172.20.0.0/16` conflicts with your local network or VPN:
1. Update the `subnet` in the `networks` block
2. Update all four `ipv4_address` values and `K3S_URL` accordingly

---

## Accessing the Cluster

The kubeconfig is written to `./kubeconfig/kubeconfig.yaml` when the server starts.

```bash
# Option 1 — environment variable
export KUBECONFIG=$(pwd)/kubeconfig/kubeconfig.yaml
kubectl get nodes

# Option 2 — merge into your default kubeconfig
KUBECONFIG=~/.kube/config:$(pwd)/kubeconfig/kubeconfig.yaml kubectl config view --flatten > /tmp/merged.yaml
mv /tmp/merged.yaml ~/.kube/config
```

> **Note:** The kubeconfig uses `127.0.0.1:6443` as the server address. This works because port 6443 is published to the host.

---

## Scaling Agents

To add a third worker node, duplicate the `agent2` block in `docker-compose.yml`:

```yaml
  agent3:
    image: rancher/k3s:v1.29.4-k3s1
    command: >
      agent
      --kubelet-arg=cgroup-driver=cgroupfs
    privileged: true
    cgroup: host
    environment:
      - K3S_TOKEN=cqgOordPGv0Vn4ti9ea34Wl
      - K3S_URL=https://172.20.0.2:6443
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:rw
      - /lib/modules:/lib/modules:ro
    networks:
      k3s-net:
        ipv4_address: 172.20.0.5   # next available IP
    depends_on:
      - server
    tmpfs:
      - /run
      - /var/run
    sysctls:
      net.ipv4.ip_forward: "1"
```

Then apply the change:
```bash
docker compose up -d agent3
```

---

## Troubleshooting

### Nodes stuck in `NotReady`
```bash
# Check server logs
docker compose logs server

# Check agent logs
docker compose logs agent1
```
Common causes: cgroup mount not writable (add `:rw`), kernel modules not loaded, token mismatch.

### `FATA[0000] unable to load the server config` on the agent
The server isn't ready yet. Agents retry automatically; wait 30–60 seconds or watch:
```bash
docker compose logs -f server | grep "ready"
```

### Port 6443 already in use
Another K3s or Kubernetes process is running on the host. Stop it or change the host port mapping:
```yaml
ports:
  - "16443:6443"   # map to a different host port
```
Then update `kubeconfig.yaml` to use port `16443`.

### `cgroup: host` not recognised
Your Docker Compose version is older than v2.10. Update Docker Compose, or remove the `cgroup: host` line and instead add `--no-deploy-k3s-label` — though the cluster may be less stable on cgroupv2 hosts without it.

### Clean reset
```bash
# Stop containers and remove all volumes (wipes etcd data and certs)
docker compose down -v
```

---

## Security Notes

> This setup is intended for **local development and testing only**.

- The `K3S_TOKEN` in this repo is a placeholder — **replace it** before using anywhere outside localhost.
- `privileged: true` grants full host capabilities to the containers. Never expose these containers to untrusted networks.
- The kubeconfig is written with `644` permissions (world-readable). Tighten with `K3S_KUBECONFIG_MODE=600` for shared machines.

---

## License

MIT — see [LICENSE](LICENSE) for details.
