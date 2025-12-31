##IOTNexus
---
##📘 IoTNexus MVP Technical Document
**🏗️ Project Overview
**📌Welcome to the IoTNexus MVP Technical Document.
This manual provides engineers with a hands  on guide to set up, operate, and troubleshoot the MVP cluster.
---
**📑 Contents
📌 Executive Summary

🏗️ High  Level Architecture

⚙️ Installation Steps

👀 Observability

🛠️ Troubleshooting Quick Reference

🔄 Cluster Workflow

✅ Deployment Checklist

#🎯 Purpose
Enable rapid MVP deployment

Provide clear operational workflows

Serve as a reference for troubleshooting and observability

#1. Executive Summary

🏗️ High level architecture

⚙️ Kubernetes cluster design & installation steps

👀 Observability practices

🛠️ Troubleshooting guide

🚀 Roadmap for scaling and production readiness

#2. High Level Architecture
**IoTNexus Services**
💰 Billing → Usage tracking and billing logic

🔐 Auth → Authentication & authorization

⚙️ Core → Core IoTNexus orchestration logic

📢 Notifications → Alerts, messaging, and event delivery

**Cluster Layout**
🧭 Master Node → WSL2 Ubuntu (k8-master)

🐳 Worker2 Node → Ubuntu + Docker Engine

🐧 Worker3 Node → Rocky Linux + containerd

**Networking**
🌐 CNI Plugin → Flannel (10.244.0.0/16)

📡 API Server → 172.25.175.223:6443

🔄 Overlay → VXLAN for pod to pod communication

#3. Installation Steps
**🧭 Master Node (WSL2 Ubuntu)**
❌ Disable swap

🧩 Configure kernel modules

📦 Install containerd

⚙️ Install kubeadm, kubelet, kubectl

🚀 Initialize cluster

🧑‍💻 Configure kubectl

🌐 Apply Flannel CNI

**🐳 Worker2 (Ubuntu + Docker Engine)**
📦 Install Docker Engine

🔌 Install cri dockerd

⚙️ Install kubeadm, kubelet, kubectl

🔗 Join cluster with --cri-socket

**🐧 Worker3 (Rocky Linux + containerd)**
📦 Install containerd

🧩 Configure kernel modules

⚙️ Install kubeadm, kubelet, kubectl

🔗 Join cluster normally

#4. Observability
**🧭 Master Node**

kubectl get nodes -o wide

kubectl get pods -A

**🐳 Worker2 Node**

Docker Dashboard

systemctl status kubelet

journalctl -u cri-docker

**🐧 Worker3 Node**

systemctl status kubelet

journalctl -u containerd

#5. Troubleshooting
**⚠️ Join Errors**

Reset node: kubeadm reset -f

Remove configs: rm -rf /etc/kubernetes/*

Re join with fresh token

🕒 Pods Stuck Pending

Check CNI: kubectl -n kube-flannel get pods

Remove master taint:

bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-


#6. Deployment Checklist
This checklist guides you through setting up the IoT Platform MVP cluster from scratch.
Each step is grouped by node and purpose, with icons for clarity.

🧭 Master Node (WSL2 Ubuntu)
🔧 System Prep
❌ Disable swap: swapoff -a

🧩 Load kernel modules: br_netfilter, ip_forward

📦 Install containerd and configure systemd cgroup

⚙️ Kubernetes Setup
📥 Add Kubernetes repo and install: kubeadm, kubelet, kubectl

**🚀 Initialize cluster **

bash
kubeadm init --pod-network-cidr=10.244.0.0/16
🧑‍💻 Configure kubectl access

🌐 Apply Flannel CNI:

bash
kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml

🐳 Worker2 Node (Ubuntu + Docker Engine)
🔧 System Prep
❌ Disable swap

🧩 Load kernel modules

📦 Install Docker Engine

🔌 Install cri-dockerd

⚙️ Kubernetes Setup
📥 Add Kubernetes repo and install: kubeadm, kubelet, kubectl

🔗 Join cluster:

bash
kubeadm join <MASTER_IP>:6443 --token <TOKEN> \
  --discovery-token-ca-cert-hash <HASH> \
  --cri-socket unix:///var/run/cri-dockerd.sock
🐧 Worker3 Node (Rocky Linux + containerd)
🔧 System Prep
❌ Disable swap

🧩 Load kernel modules

📦 Install containerd

⚙️ Kubernetes Setup
📥 Add Kubernetes repo and install: kubeadm, kubelet, kubectl

**🔗 Join cluster:**

bash
kubeadm join <MASTER_IP>:6443 --token <TOKEN> \
  --discovery-token-ca-cert-hash <HASH>
🔍 Post-Deployment Verification
🧭 On master:

bash
kubectl get nodes -o wide
kubectl get pods -A
🐳 On worker2: Check Docker Dashboard

🐧 On worker3: Check systemctl status kubelet and containerd

🧹 Reset Procedure (if needed)
🧼 Reset node:

bash
kubeadm reset -f
rm -rf /etc/kubernetes/*
🔄 Restart services: kubelet, containerd or cri-dockerd

🔗 Re-run join command

#🛠️ 7. Troubleshooting Quick Reference
⚠️ Node Join Errors
🗝️ Token expired → Generate a new one:

bash
kubeadm token create --print-join-command
📂 Existing configs detected (/etc/kubernetes/kubelet.conf, port 10250 in use) → Reset node:

bash
kubeadm reset -f
rm -rf /etc/kubernetes/*
systemctl restart kubelet
🔌 Docker worker not joining → Ensure --cri-socket unix:///var/run/cri-dockerd.sock is included.

🕒 Pods Stuck in Pending
🌐 CNI not applied → Verify Flannel pods:

bash
kubectl -n kube-flannel get pods
🚫 Master taint blocking scheduling → Remove taint:

bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
📦 Image pull errors → Check registry access and credentials.

🔍 Networking Issues
🧩 Pod to pod communication fails → Confirm Flannel VXLAN (10.244.0.0/16) is consistent across nodes.

🔐 Firewall blocking traffic → Ensure ports 6443 (API server), 10250 (kubelet), and CNI overlay ports are open.

🧭 DNS resolution fails → Check CoreDNS pods:

bash
kubectl -n kube-system get pods -l k8s-app=kube-dns
🧹 Reset & Recovery
🧼 Full reset (when node is misconfigured):

bash
kubeadm reset -f
rm -rf /etc/cni/net.d
rm -rf /var/lib/cni/
rm -rf /var/lib/kubelet/*
systemctl restart kubelet
🔄 Re join node with fresh token and hash.

📊 Observability Checks
🧭 Master health → kubectl get nodes -o wide

🐳 Worker2 runtime → Docker Dashboard, journalctl -u cri-docker

🐧 Worker3 runtime → systemctl status containerd, journalctl -u kubelet

#🎯 Summary 
This quick reference ensures you can:

Rapidly fix join errors

Resolve pod scheduling issues

Diagnose networking failures

Reset and recover nodes cleanly