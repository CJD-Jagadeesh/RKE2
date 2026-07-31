# RKE2 Master Node Setup Guide

## Environment

| Component | Value |
|------------|--------|
| OS | Ubuntu 20.04.6 LTS |
| Kubernetes Distribution | RKE2 |
| RKE2 Version | v1.35.6+rke2r1 |
| Node Role | Master (Control Plane) |
| Hostname | masterserver |
| Node IP | 192.168.48.128 |

---

# What is RKE2?

RKE2 (Rancher Kubernetes Engine 2) is an enterprise-grade Kubernetes distribution developed by Rancher (SUSE). It is CNCF-certified and includes Kubernetes along with essential components like:

- Kubernetes API Server
- kubelet
- kube-proxy
- containerd
- CoreDNS
- Embedded etcd
- Metrics Server

The Master (Control Plane) node manages the entire Kubernetes cluster.

Responsibilities include:

- Cluster management
- Scheduling Pods
- Maintaining cluster state
- Managing worker nodes
- Running Kubernetes API Server
- Running embedded etcd

---

# Prerequisites

Before installing RKE2, ensure the following:

- Ubuntu 20.04 LTS
- Root or sudo access
- Minimum 2 CPU
- Minimum 4 GB RAM
- Internet connectivity
- Swap disabled
- cgroup v2 enabled

---

# Common Prerequisites (Run on ALL Nodes)

The following commands must be executed on **all nodes** (Master and Worker) before installing RKE2.

---

## 1. Update System

Updates the operating system packages.

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 2. Install Required Packages

Install utilities required for downloading and configuring RKE2.

```bash
sudo apt install -y curl wget gnupg2 software-properties-common
```

Package description:

| Package | Purpose |
|----------|----------|
| curl | Download installation files |
| wget | Download files |
| gnupg2 | GPG key management |
| software-properties-common | Repository management |

---

## 3. Enable NTP

Synchronizes system time.

```bash
sudo timedatectl set-ntp true
```

Verify:

```bash
timedatectl status
```

Expected:

```
System clock synchronized: yes
NTP service: active
```

---

## 4. Disable Swap

Kubernetes requires swap to be disabled.

Disable immediately:

```bash
sudo swapoff -a
```

Disable permanently:

```bash
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

Verify:

```bash
swapon --show
```

Expected:

```
(No Output)
```

---

## 5. Load Required Kernel Modules

### Load Bridge Netfilter

```bash
sudo modprobe br_netfilter
```

Purpose:

- Enables bridge network traffic to pass through iptables.
- Required for Kubernetes networking.

---

### Load Overlay Filesystem

```bash
sudo modprobe overlay
```

Purpose:

- Enables OverlayFS.
- Used by containerd to manage container images.

Verify:

```bash
lsmod | grep br_netfilter
lsmod | grep overlay
```

---

## 6. Configure Kernel Parameters

Create Kubernetes networking configuration.

```bash
cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
```

Apply:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl net.ipv4.ip_forward
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.bridge.bridge-nf-call-ip6tables
```

Expected:

```
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
```

Parameter explanation:

| Parameter | Purpose |
|------------|----------|
| net.ipv4.ip_forward | Allows packet forwarding between interfaces |
| net.bridge.bridge-nf-call-iptables | Allows bridged traffic through iptables |
| net.bridge.bridge-nf-call-ip6tables | IPv6 bridge filtering |

---

# Enable cgroup v2

## Why?

Kubernetes 1.35 (RKE2 v1.35.6) **does not support cgroup v1**.

If cgroup v1 is enabled, kubelet fails with:

```
failed to validate kubelet configuration

kubelet is configured to not run on a host using cgroup v1
```

Edit:

```bash
sudo nano /etc/default/grub
```

Append:

```
systemd.unified_cgroup_hierarchy=1
```

Example:

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash systemd.unified_cgroup_hierarchy=1"
```

Update grub:

```bash
sudo update-grub
```

Reboot:

```bash
sudo reboot
```

Verify:

```bash
stat -fc %T /sys/fs/cgroup
```

Expected:

```
cgroup2fs
```

---

# Install RKE2

Download and install RKE2.

```bash
curl -sfL https://get.rke2.io | sh -
```

Verify installation:

```bash
rke2 --version
```

Example:

```
rke2 version v1.35.6+rke2r1
```

---

# Configure Master Node

Create configuration directory.

```bash
sudo mkdir -p /etc/rancher/rke2
```

Create configuration file.

```bash
sudo nano /etc/rancher/rke2/config.yaml
```

Example:

```yaml
tls-san:
  - 192.168.48.128
  - masterserver

node-ip: 192.168.48.128

cluster-cidr: 10.31.0.0/16

service-cidr: 10.32.0.0/16
```

---

## Configuration Explanation

### tls-san

```
tls-san:
  - 192.168.48.128
  - masterserver
```

Additional addresses included in the Kubernetes API Server certificate.

Allows API access using:

- IP Address
- Hostname

---

### node-ip

```
node-ip: 192.168.48.128
```

Specifies which IP address Kubernetes should advertise.

---

### cluster-cidr

```
cluster-cidr: 10.31.0.0/16
```

IP range used by Pods.

Example:

```
Pod A
10.31.0.15

Pod B
10.31.1.10
```

---

### service-cidr

```
service-cidr: 10.32.0.0/16
```

Virtual IP range assigned to Kubernetes Services.

Example:

```
Kubernetes Service

ClusterIP:
10.32.0.1
```

---

# Start RKE2

Enable service.

```bash
sudo systemctl enable rke2-server
```

Start service.

```bash
sudo systemctl start rke2-server
```

Check status.

```bash
sudo systemctl status rke2-server
```

Expected:

```
active (running)
```

---

# Configure kubectl

RKE2 provides its own kubectl binary.

Temporary:

```bash
export PATH=$PATH:/var/lib/rancher/rke2/bin
export KUBECONFIG=/etc/rancher/rke2/rke2.yaml
```

Permanent:

```bash
echo 'export PATH=$PATH:/var/lib/rancher/rke2/bin' >> ~/.bashrc
echo 'export KUBECONFIG=/etc/rancher/rke2/rke2.yaml' >> ~/.bashrc

source ~/.bashrc
```

Verify:

```bash
kubectl version
```

---

# Verify Cluster

Cluster information:

```bash
kubectl cluster-info
```

List nodes:

```bash
kubectl get nodes
```

Expected:

```
NAME           STATUS   ROLES                  AGE
masterserver   Ready    control-plane,master   2m
```

List system pods:

```bash
kubectl get pods -A
```

---

# Retrieve Worker Join Token

Worker nodes use this token to join the cluster.

```bash
sudo cat /var/lib/rancher/rke2/server/node-token
```

---

# Important Directories

| Directory | Purpose |
|------------|----------|
| /etc/rancher/rke2 | Configuration files |
| /var/lib/rancher/rke2 | RKE2 data |
| /var/lib/rancher/rke2/server | Server data |
| /var/lib/rancher/rke2/agent | Agent data |
| /var/lib/rancher/rke2/bin | kubectl binary |
| /run/k3s/containerd | Container Runtime socket |

---

# Useful Commands

### Check RKE2 Status

```bash
systemctl status rke2-server
```

### Restart RKE2

```bash
systemctl restart rke2-server
```

### View Logs

```bash
journalctl -u rke2-server -f
```

### List Nodes

```bash
kubectl get nodes
```

### List All Pods

```bash
kubectl get pods -A
```

### Describe Node

```bash
kubectl describe node masterserver
```

### Cluster Information

```bash
kubectl cluster-info
```

---

# Troubleshooting

## Check RKE2 Logs

```bash
journalctl -u rke2-server -n 100
```

---

## Check cgroup Version

```bash
stat -fc %T /sys/fs/cgroup
```

Expected:

```
cgroup2fs
```

---

## Check Container Runtime

```bash
/var/lib/rancher/rke2/bin/crictl \
--runtime-endpoint unix:///run/k3s/containerd/containerd.sock ps -a
```

---

## Check Static Pod Manifests

```bash
ls -l /var/lib/rancher/rke2/agent/pod-manifests/
```

Expected:

```
etcd.yaml
kube-apiserver.yaml
kube-controller-manager.yaml
kube-scheduler.yaml
kube-proxy.yaml
```

---

## Common Issues

| Issue | Cause | Resolution |
|--------|-------|------------|
| Kubelet exits immediately | cgroup v1 | Enable cgroup v2 |
| etcd connection refused | etcd pod not running | Check kubelet logs |
| kubectl command not found | PATH not configured | Add `/var/lib/rancher/rke2/bin` to PATH |
| Swap enabled | Kubernetes requirement | Disable swap |
| Node NotReady | Control Plane not healthy | Review RKE2 logs |

---

# Service Management

Start:

```bash
systemctl start rke2-server
```

Stop:

```bash
systemctl stop rke2-server
```

Restart:

```bash
systemctl restart rke2-server
```

Enable at Boot:

```bash
systemctl enable rke2-server
```

Disable at Boot:

```bash
systemctl disable rke2-server
```

---

# Summary

Before starting RKE2, ensure the following:

- ✅ Ubuntu 20.04 LTS installed
- ✅ System packages updated
- ✅ Required packages installed
- ✅ NTP enabled
- ✅ Swap disabled
- ✅ `overlay` kernel module loaded
- ✅ `br_netfilter` kernel module loaded
- ✅ `net.ipv4.ip_forward = 1`
- ✅ `net.bridge.bridge-nf-call-iptables = 1`
- ✅ `net.bridge.bridge-nf-call-ip6tables = 1`
- ✅ cgroup v2 enabled
- ✅ RKE2 installed
- ✅ `config.yaml` configured
- ✅ `rke2-server` service running
- ✅ `kubectl get nodes` shows the master node in `Ready` state


# Understanding cgroups

## What is cgroup?

**cgroup (Control Groups)** is a Linux kernel feature that manages, limits, and monitors the system resources used by processes or groups of processes.

It allows the operating system to control resources such as:

* CPU
* Memory (RAM)
* Disk I/O
* Network resources
* Process IDs (PIDs)

Container runtimes such as **containerd**, **Docker**, and orchestration platforms like **Kubernetes/RKE2** use cgroups to ensure containers receive only the resources allocated to them.

### Why is cgroup important?

Imagine a server with:

* **8 CPU cores**
* **16 GB RAM**

Three applications are running:

| Application     | CPU   | Memory |
| --------------- | ----- | ------ |
| Database        | 4 CPU | 8 GB   |
| Kubernetes Pods | 2 CPU | 4 GB   |
| Monitoring Tool | 2 CPU | 4 GB   |

Without cgroups:

* One application can consume all available CPU or memory.
* Other applications may become slow or unresponsive.

With cgroups:

* Each application receives only the resources assigned to it.
* The Linux kernel enforces these limits automatically.

---

## cgroup Versions

Linux currently supports two versions of cgroups.

| Feature              | cgroup v1                       | cgroup v2               |
| -------------------- | ------------------------------- | ----------------------- |
| Architecture         | Separate controller hierarchies | Unified hierarchy       |
| Resource Management  | Older implementation            | Improved and simplified |
| Security             | Basic                           | Enhanced                |
| Kubernetes Support   | Deprecated                      | Recommended             |
| RKE2 v1.35.6 Support | ❌ Not Supported                 | ✅ Supported             |

---

## Why does RKE2 require cgroup v2?

RKE2 **v1.35.6** is based on **Kubernetes 1.35**.

Starting with newer Kubernetes releases, **cgroup v1 is no longer supported**.

If the operating system is running with **cgroup v1**, kubelet fails to start with the following error:

```text
failed to validate kubelet configuration

kubelet is configured to not run on a host using cgroup v1
```

When kubelet fails:

* Kubernetes API Server does not start.
* Embedded etcd does not start.
* Controller Manager does not start.
* Scheduler does not start.
* Worker nodes cannot join the cluster.

As a result, the RKE2 cluster cannot be created.

---

## Check Current cgroup Version

Run:

```bash
stat -fc %T /sys/fs/cgroup
```

### Expected Output

If the output is:

```text
cgroup2fs
```

The server is using **cgroup v2**, which is supported by **RKE2 v1.35.6**.

If the output is:

```text
tmpfs
```

or running the following command:

```bash
mount | grep cgroup
```

shows multiple controller mounts such as:

```text
cgroup on /sys/fs/cgroup/cpu
cgroup on /sys/fs/cgroup/memory
cgroup on /sys/fs/cgroup/pids
```

then the server is using **cgroup v1**, which is **not supported** by **RKE2 v1.35.6**.

---

## Why Enable cgroup v2?

Enabling **cgroup v2** provides:

* Better resource management
* Improved CPU scheduling
* Better memory accounting
* Enhanced security
* Simplified configuration
* Full compatibility with Kubernetes 1.35 and RKE2 v1.35.6

For all new RKE2 deployments, **cgroup v2 is the recommended and supported configuration**.

---

# Enable cgroup v2

## Why?

Kubernetes **1.35 (RKE2 v1.35.6)** requires **cgroup v2**.

Edit the GRUB configuration:

```bash
sudo nano /etc/default/grub
```

Append the following kernel parameter to the existing `GRUB_CMDLINE_LINUX_DEFAULT` value:

```text
systemd.unified_cgroup_hierarchy=1
```

Example:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash systemd.unified_cgroup_hierarchy=1"
```

Update GRUB:

```bash
sudo update-grub
```

Reboot the server:

```bash
sudo reboot
```

Verify that the system is using cgroup v2:

```bash
stat -fc %T /sys/fs/cgroup
```

Expected output:

```text
cgroup2fs
```
