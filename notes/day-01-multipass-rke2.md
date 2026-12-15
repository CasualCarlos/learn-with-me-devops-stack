# Day 01 — A lab VM and a single-node RKE2 cluster

**What I set out to learn:** stand up a Linux VM with Multipass, install RKE2 on it, and wire `kubectl` to the cluster.

**Why these pieces:** Kubernetes is a pile of binaries (API server, etcd, kubelet, container runtime, CNI, ingress). You have to install and wire them somehow — RKE2 is a production distro that ships and wires all of it; it needs a real Linux machine to run on, hence the VM.

## 1. The lab VM (Multipass)

Prerequisites: macOS 14+ and Homebrew. Multipass ships as a `.pkg` that installs a root launch daemon, so the cask needs your password.

```sh
brew install --cask multipass
multipass version

multipass launch 24.04 --name lab --cpus 3 --memory 4G --disk 20G
multipass list
multipass info lab

multipass shell lab
```

- `24.04` auto-selects the Ubuntu 24.04 image matching your Mac's CPU (arm64 on Apple Silicon, amd64 on Intel).
- Multipass boots a full Ubuntu kernel via qemu, on an isolated NAT network (`192.168.252.0/24`, VM `.2`, host `.1`) — a real machine, not a container sharing the host kernel.

Inside the VM:

```sh
uname -a    # Linux lab 6.8.0-155-generic ... aarch64
nproc       # 3
free -m     # 3901 MiB total, 3121 free, Swap 0
df -h /     # /dev/sda1 19G, 2.0G used, 17G free
```

`df` = disk free (filesystem capacity, `-h` human-readable); `du` walks directories instead. Swap 0 is good — kubelet requires swap off by default.

## 2. Install RKE2

```sh
curl -sfL https://get.rke2.io -o get-rke2.sh
less get-rke2.sh                 # skim before running it as root; q to quit
sudo sh get-rke2.sh
sudo systemctl enable rke2-server
sudo systemctl start rke2-server
```

- `systemctl start` prints **nothing on success** (and blocks until the unit reports ready).
- First start takes 1–3 minutes in `activating (start)` while image tarballs are imported and etcd bootstraps.
- Verify: `sudo systemctl status rke2-server` → `Active: active (running)`.
- Logs: `sudo journalctl -u rke2-server -f` (`-u` = unit, not user; `-f` = follow).
- Why `sudo`: the installer writes root-owned paths (`/usr/local/bin`, `/etc/rancher/rke2`, `/var/lib/rancher/rke2`) and installs a systemd unit; running the server needs kernel privilege (cgroups, overlayfs, `br_netfilter`/`overlay` kernel modules, ports 6443/9345).
- The `helm.cattle.io` events in the log are RKE2's built-in Helm controller installing the bundled addons (Canal CNI, CoreDNS, Traefik) into `kube-system`.
- In `systemctl status`, `CGroup: /system.slice/rke2-server.service` is the unit's cgroup slice — systemd groups every process the unit spawns there (containerd, kubelet, containerd-shims) for accounting and limits.

## 3. Wire up `kubectl`

```sh
mkdir -p ~/.kube
sudo cp /etc/rancher/rke2/rke2.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
export PATH=$PATH:/var/lib/rancher/rke2/bin

kubectl get nodes
kubectl get pods -A
```

- **kubeconfig** (`~/.kube/config`): cluster endpoint (`https://127.0.0.1:6443`), client cert/key, context. RKE2 writes it to `/etc/rancher/rke2/rke2.yaml` (root-owned).
- RKE2 ships its own `kubectl`, `crictl`, `ctr` in `/var/lib/rancher/rke2/bin` — not on PATH by default. Persist the export in `~/.bashrc`.

```text
NAME   STATUS   ROLES                AGE   VERSION
lab    Ready    control-plane,etcd   14m   v1.37.3+rke2r1
```

## What RKE2 installs for you (`kubectl get pods -A`)

| Pod(s)                                                                | What it is                                                              |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `etcd` | control plane, run as static pods by the `rke2 server` process          |
| `cloud-controller-manager`, `kube-proxy`                              | cloud-integration loop (local here); Service→Pod routing                |
| `helm-install-*` (`Completed`)                                        | one-shot Jobs from RKE2's Helm controller — bundled charts applied once |
| `rke2-canal` (`2/2`)                                                  | CNI — flannel pod networking + calico policy                            |
| `rke2-coredns`                                                        | cluster DNS (`svc.ns.svc.cluster.local` → IP)                           |
| `rke2-metrics-server`                                                 | source for `kubectl top`                                                |
| `rke2-snapshot-controller`                                            | etcd / volume snapshots                                                 |
| `rke2-traefik` (+ CRD)                                                | ingress controller (default since v1.36; Ingress-NGINX EOL)             |
| `rke2-gateway-api-crd`                                                | Gateway API CRDs                                                        |
| `rke2-security-responder`                                             | newer RKE2 addon                                                        |

The node role `control-plane,etcd` means a single-node cluster with embedded etcd; no taint, so it also runs workloads.

## Checkpoint

- `kubectl get nodes` → `lab Ready control-plane,etcd v1.37.3+rke2r1`
- `kubectl get pods -A` → control plane + addons running

**Next:** RKE2 configuration (config.yaml, token, node anatomy) → Rancher → Flux → cert-manager → Keycloak.

Blog: <https://medium.com/@notsocasualcarlos/learn-with-me-understanding-the-devops-stack-16698c4a8f3c>
