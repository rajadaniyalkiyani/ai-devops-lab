# Kubernetes (kubeadm) Command Cheat Sheet

Commands to build a Kubernetes v1.35 cluster with kubeadm on Ubuntu (1 control plane, 2 workers), plus everyday `kubectl` commands.

## Contents

- [Requirements](#requirements)
- [1. Prepare the nodes](#1-prepare-the-nodes)
- [2. Install containerd](#2-install-containerd)
- [3. Install kubeadm, kubelet and kubectl](#3-install-kubeadm-kubelet-and-kubectl)
- [4. Initialize the control plane](#4-initialize-the-control-plane)
- [5. Join the workers](#5-join-the-workers)
- [6. Everyday kubectl commands](#6-everyday-kubectl-commands)
- [7. Reset a node](#7-reset-a-node)
- [8. Troubleshooting](#8-troubleshooting)

## Requirements

- Control plane: at least 2 CPUs and 2 GB RAM (more is better)
- Workers: about 2 GB RAM or more
- A unique hostname on every node
- Security group: all traffic between the nodes, plus ports 22 and 30000-32767 (NodePort) from your IP only

> Run the setup commands as root (`sudo -i`).

## 1. Prepare the nodes

**Run on all nodes.**

```bash
# Set a unique name (use worker-node-1, worker-node-2 on the workers)
hostnamectl set-hostname master-node

# Disable swap now and after reboot
swapoff -a
sed -i '/swap/d' /etc/fstab

# Load kernel modules now and at boot
printf "overlay\nbr_netfilter\n" > /etc/modules-load.d/k8s.conf
modprobe overlay
modprobe br_netfilter

# Network settings
cat <<EOF > /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sysctl --system
```

## 2. Install containerd

**Run on all nodes.**

```bash
# Required tools
apt-get update
apt-get install -y apt-transport-https ca-certificates curl gpg

# Docker repository (provides containerd.io)
mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" > /etc/apt/sources.list.d/docker.list

# Install and configure
apt-get update
apt-get install -y containerd.io
mkdir -p /etc/containerd
containerd config default > /etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# Start and check
systemctl restart containerd
systemctl enable containerd
systemctl is-active containerd
```

## 3. Install kubeadm, kubelet and kubectl

**Run on all nodes.**

```bash
# Kubernetes repository
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' > /etc/apt/sources.list.d/kubernetes.list

# Install and stop automatic upgrades
apt-get update
apt-get install -y kubelet=1.35.5-1.1 kubeadm=1.35.5-1.1 kubectl=1.35.5-1.1
apt-mark hold kubelet kubeadm kubectl
```

## 4. Initialize the control plane

**Run on the master node only.**

```bash
# Create the control plane
kubeadm init --pod-network-cidr=10.244.0.0/16

# Configure kubectl
mkdir -p $HOME/.kube
cp /etc/kubernetes/admin.conf $HOME/.kube/config

# Install the Flannel pod network
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml

# Print the join command for the workers
kubeadm token create --print-join-command
```

## 5. Join the workers

**Run on each worker**, using the command printed above.

```bash
kubeadm join <master-private-ip>:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

Then verify **on the master**:

```bash
kubectl get nodes
kubectl get pods -A
```

> Never commit a real join token or `admin.conf` to GitHub.

## 6. Everyday kubectl commands

### Pods and deployments

```bash
kubectl get pods                  # List pods in the default namespace
kubectl get pods -A               # List pods in all namespaces
kubectl get pods -w               # Watch pod changes live
kubectl run new-pod --image=nginx                        # Create a single pod
kubectl create deployment dani-app --image=nginx --port=80   # Create a deployment
kubectl get deployments           # List deployments
kubectl scale deployment dani-app --replicas=3           # Change the number of pods
kubectl apply -f <file>.yaml      # Create or update from a YAML file
kubectl delete pod <pod-name>     # Delete a pod
```

### Services and storage

```bash
kubectl get svc                   # List services
kubectl get svc -n <namespace>    # List services in a namespace
kubectl delete svc <name> -n <namespace>                 # Delete a service
kubectl get pvc                   # List storage claims
kubectl get pv                    # List storage volumes
```

## 7. Reset a node

> **Warning:** this removes the node's Kubernetes setup. On the master, it destroys the cluster data.

```bash
kubeadm reset -f
rm -rf /etc/cni/net.d $HOME/.kube
```

## 8. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `localhost:8080 was refused` | kubectl has no config | On the master, check that `init` succeeded, then copy `admin.conf` (step 4) |
| `system RAM is less than the minimum` | Instance too small | Use a larger instance type |
| `could not connect to the container runtime` | containerd is stopped or misconfigured | `journalctl -u containerd -n 30 --no-pager` |
| Join command hangs | Port 6443 is blocked | Check the security group |
| Token expired (after 24 hours) | Old join command | `kubeadm token create --print-join-command` |
