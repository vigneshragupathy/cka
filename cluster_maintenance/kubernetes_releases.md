# Kubernetes Releases and Upgrades

[← Back to CKA Notes](../README.md)

## Overview

Kubernetes follows a predictable release cycle with regular minor releases approximately every 4 months and patch releases as needed. Understanding the versioning scheme, release cycle, and upgrade strategies is crucial for maintaining a healthy Kubernetes cluster.

## Why Understanding Releases Matters?

- **Plan upgrades**: Stay within supported versions
- **Security patches**: Apply critical updates promptly
- **Feature access**: Leverage new capabilities
- **Support window**: Avoid running unsupported versions
- **Compatibility**: Ensure component version compatibility
- **Risk management**: Understand deprecations and breaking changes

---

## Kubernetes Versioning

Kubernetes uses **Semantic Versioning**: `vMAJOR.MINOR.PATCH`

```
Example: v1.28.3
         │  │   │
         │  │   └─ PATCH: Bug fixes, security patches
         │  └───── MINOR: New features, enhancements
         └──────── MAJOR: Breaking changes (rare)
```

### Version Components

| Component | Meaning | Example | When it Changes |
|-----------|---------|---------|-----------------|
| **MAJOR** | Breaking API changes | v1, v2 | Very rare (still v1 since 2015) |
| **MINOR** | New features, enhancements | v1.28, v1.29 | Every ~4 months |
| **PATCH** | Bug fixes, security updates | v1.28.0, v1.28.1 | As needed |

### Current Versioning (as of 2025)

```
v1.34.x  ← Latest (November 2025)
v1.33.x  ← Recent
v1.32.x  ← Supported
v1.31.x  ← Supported
v1.30.x  ← End of support soon
v1.29.x  ← Unsupported
```

---

## Release Cycle

### Timeline

```
┌────────────────────────────────────────────────────┐
│         Kubernetes Release Cycle                   │
│                                                    │
│  Minor Release: Every ~4 months                   │
│                                                    │
│  Jan    Apr    Aug    Dec    Apr    Aug    Dec    │
│   │      │      │      │      │      │      │     │
│  v1.29  v1.30  v1.31  v1.32  v1.33  v1.34  v1.35  │
│   │      │      │      │      │      │      │     │
│   └──────┴──────┴──────┴──────┴──────┴──────┘     │
│          ~4 months between releases                │
│                                                    │
│  Support Window: 14 months (~3 minor versions)    │
│                                                    │
└────────────────────────────────────────────────────┘
```

### Release Phases

| Phase | Duration | Description |
|-------|----------|-------------|
| **Alpha** | Variable | Early development, disabled by default |
| **Beta** | 1-3 releases | Testing, may have bugs, enabled by default |
| **Stable (GA)** | Ongoing | Production-ready, fully supported |
| **Deprecated** | 1-2 releases | Scheduled for removal, warnings shown |
| **Removed** | - | No longer available |

### Support Window

```
Release: v1.31 (August 2024)
│
├─ Supported: 14 months
│  └─ Until: October 2025
│
└─ Must upgrade to: v1.32, v1.33, or v1.34
```

**Support policy**:
- **3 most recent minor versions** are supported
- **14 months** of support per release
- **Security patches** only for supported versions
- **No support** after end-of-life

---

## Component Version Skew

Different Kubernetes components can run different versions, but with limits:

### Version Skew Policy

```
Control Plane Components:
kube-apiserver:        v1.34.x (reference version)
kube-controller-manager: v1.34.x or v1.33.x (1 minor behind)
kube-scheduler:        v1.34.x or v1.33.x (1 minor behind)
cloud-controller-manager: v1.34.x or v1.33.x (1 minor behind)

Worker Components:
kubelet:              v1.34.x, v1.33.x, or v1.32.x (2 minors behind)
kube-proxy:           v1.34.x, v1.33.x, or v1.32.x (same as kubelet)

kubectl:              v1.35.x, v1.34.x, or v1.33.x (±1 minor of apiserver)
```

### Valid Version Combinations

```
✅ Supported:
API Server: v1.34
kubelet:    v1.34, v1.33, v1.32
kubectl:    v1.35, v1.34, v1.33

❌ Not Supported:
API Server: v1.34
kubelet:    v1.31 (too old, more than 2 minors behind)
kubectl:    v1.36 (too new, more than 1 minor ahead)

❌ Never Do This:
API Server: v1.33
kubelet:    v1.34 (kubelet cannot be newer than apiserver)
```

---

## Checking Current Versions

### Check Cluster Version

```bash
# Get server and client version
kubectl version

# Output:
# Client Version: v1.34.0
# Kustomize Version: v5.0.1
# Server Version: v1.34.3

# Short version only
kubectl version --short

# Get API server version
kubectl version --output=json | jq -r '.serverVersion.gitVersion'
```

### Check Component Versions

```bash
# Check kubelet version on all nodes
kubectl get nodes -o wide

# Output:
# NAME            STATUS   ROLES           VERSION
# master-node     Ready    control-plane   v1.34.3
# worker-node-1   Ready    <none>          v1.34.3
# worker-node-2   Ready    <none>          v1.33.5

# Check specific node
kubectl get node worker-node-1 -o jsonpath='{.status.nodeInfo.kubeletVersion}'

# Check all nodes with formatting
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.nodeInfo.kubeletVersion}{"\n"}{end}'
```

### Check Control Plane Components

```bash
# Check API server version
kubectl -n kube-system get pods -l component=kube-apiserver -o jsonpath='{.items[0].spec.containers[0].image}'

# Check controller manager
kubectl -n kube-system get pods -l component=kube-controller-manager -o jsonpath='{.items[0].spec.containers[0].image}'

# Check scheduler
kubectl -n kube-system get pods -l component=kube-scheduler -o jsonpath='{.items[0].spec.containers[0].image}'

# Check etcd
kubectl -n kube-system get pods -l component=etcd -o jsonpath='{.items[0].spec.containers[0].image}'

# Check all control plane Pods
kubectl -n kube-system get pods -o custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[0].image | grep -E 'kube-|etcd'
```

---

## Upgrade Strategy

### High-Level Upgrade Process

```
┌────────────────────────────────────────────────────┐
│         Kubernetes Upgrade Order                   │
│                                                    │
│  1. Upgrade control plane (master nodes)          │
│     a. One master at a time (HA setup)            │
│     b. kube-apiserver first                       │
│     c. controller-manager, scheduler              │
│     d. etcd (if separate)                         │
│                                                    │
│  2. Upgrade worker nodes                          │
│     a. Drain node                                 │
│     b. Upgrade kubelet, kube-proxy                │
│     c. Restart services                           │
│     d. Uncordon node                              │
│     e. Repeat for each worker                     │
│                                                    │
│  3. Upgrade kubectl (client)                      │
│                                                    │
└────────────────────────────────────────────────────┘
```

### Upgrade Approaches

#### 1. **Rolling Upgrade** (Recommended for Production)

Upgrade nodes one at a time with zero downtime.

```bash
# Upgrade process for each node:
# 1. Drain
# 2. Upgrade
# 3. Uncordon
# 4. Verify
# 5. Move to next node
```

**Pros**:
- Zero downtime
- Gradual rollout
- Easy rollback per node

**Cons**:
- Time-consuming
- Requires sufficient cluster capacity

#### 2. **In-Place Upgrade** (Blue-Green)

Upgrade all nodes simultaneously in a blue-green fashion.

**Pros**:
- Faster
- Easy rollback to old cluster

**Cons**:
- Requires double capacity
- More complex

#### 3. **Recreate** (Not Recommended for Production)

Destroy and recreate cluster.

**Pros**:
- Clean state
- Simplest approach

**Cons**:
- Downtime
- Data loss risk
- Not suitable for production

---

## Upgrade Workflow (kubeadm)

### Pre-Upgrade Checklist

```bash
# 1. Backup etcd
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# 2. Check current versions
kubectl get nodes -o wide
kubectl version

# 3. Review release notes
# Check for breaking changes, deprecations

# 4. Check cluster health
kubectl get nodes
kubectl get pods --all-namespaces
kubectl get componentstatuses (deprecated but useful)

# 5. Verify etcd health
kubectl -n kube-system exec -it etcd-master -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health
```

### Upgrade Control Plane (First Master)

```bash
# Current version: v1.33.x
# Target version: v1.34.x

# 1. Find available kubeadm versions
apt-cache madison kubeadm | grep 1.34

# 2. Upgrade kubeadm
apt-mark unhold kubeadm
apt-get update
apt-get install -y kubeadm=1.28.0-00
apt-mark hold kubeadm

# 3. Verify kubeadm version
kubeadm version

# 4. Check upgrade plan
kubeadm upgrade plan

# Output shows:
# - Current versions
# - Available upgrades
# - Component versions after upgrade
# - Manual upgrade steps needed

# 5. Apply upgrade
kubeadm upgrade apply v1.34.0

# This upgrades:
# - kube-apiserver
# - kube-controller-manager
# - kube-scheduler
# - kube-proxy
# - CoreDNS
# - etcd (if managed by kubeadm)

# 6. Drain the control plane node
kubectl drain master-node --ignore-daemonsets

# 7. Upgrade kubelet and kubectl
apt-mark unhold kubelet kubectl
apt-get update
apt-get install -y kubelet=1.34.0-00 kubectl=1.34.0-00
apt-mark hold kubelet kubectl

# 8. Restart kubelet
systemctl daemon-reload
systemctl restart kubelet

# 9. Uncordon the node
kubectl uncordon master-node

# 10. Verify upgrade
kubectl get nodes
kubectl version
```

### Upgrade Additional Control Plane Nodes (HA)

```bash
# For each additional master node:

# 1. Upgrade kubeadm
apt-mark unhold kubeadm
apt-get update
apt-get install -y kubeadm=1.34.0-00
apt-mark hold kubeadm

# 2. Upgrade node (NOT apply!)
kubeadm upgrade node

# 3. Drain node
kubectl drain master-node-2 --ignore-daemonsets

# 4. Upgrade kubelet and kubectl
apt-mark unhold kubelet kubectl
apt-get update
apt-get install -y kubelet=1.34.0-00 kubectl=1.34.0-00
apt-mark hold kubelet kubectl

# 5. Restart kubelet
systemctl daemon-reload
systemctl restart kubelet

# 6. Uncordon
kubectl uncordon master-node-2

# 7. Verify
kubectl get nodes
```

### Upgrade Worker Nodes

```bash
# For each worker node:

# 1. Drain the node (from master)
kubectl drain worker-node-1 --ignore-daemonsets --delete-emptydir-data

# 2. SSH to worker node and upgrade kubeadm
ssh worker-node-1
apt-mark unhold kubeadm
apt-get update
apt-get install -y kubeadm=1.34.0-00
apt-mark hold kubeadm

# 3. Upgrade node configuration
kubeadm upgrade node

# 4. Upgrade kubelet and kubectl
apt-mark unhold kubelet kubectl
apt-get update
apt-get install -y kubelet=1.34.0-00 kubectl=1.34.0-00
apt-mark hold kubelet kubectl

# 5. Restart kubelet
systemctl daemon-reload
systemctl restart kubelet

# 6. Exit from worker node
exit

# 7. Uncordon the node (from master)
kubectl uncordon worker-node-1

# 8. Verify node is ready
kubectl get nodes

# 9. Repeat for remaining worker nodes
```

---

## Multi-Version Upgrade

**Important**: You can only upgrade **one minor version at a time**.

```bash
# ❌ Cannot skip versions
# Current: v1.32.x
# Target:  v1.34.x (WRONG!)

# ✅ Must upgrade incrementally
# Current: v1.32.x
# Step 1:  v1.33.x
# Step 2:  v1.34.x

# Example: Upgrade from 1.32 to 1.34
# 1. Upgrade to 1.33
kubeadm upgrade apply v1.33.0
# ... upgrade all nodes to 1.33 ...

# 2. Then upgrade to 1.34
kubeadm upgrade apply v1.34.0
# ... upgrade all nodes to 1.34 ...
```

---

## Release Notes and Changelogs

### Where to Find Release Information

```bash
# Official Kubernetes releases
https://github.com/kubernetes/kubernetes/releases

# Release notes
https://kubernetes.io/docs/setup/release/notes/

# Changelog
https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/

# Specific version changelog
https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.28.md
```

### What to Check in Release Notes

1. **Breaking changes**: API removals, behavior changes
2. **Deprecations**: Features scheduled for removal
3. **Known issues**: Bugs and workarounds
4. **Urgent upgrade notes**: Critical information
5. **CVE fixes**: Security vulnerabilities
6. **Feature gates**: New alpha/beta features
7. **API changes**: New fields, modified behavior

### Example Release Note Structure

```
v1.34.0 Release Notes

## What's New
- New feature: Native sidecar containers (GA)
- In-place Pod resize (GA)
- Enhanced scheduling profiles
- Improved autoscaling capabilities

## Urgent Upgrade Notes
- Action required: Update X before upgrading
- Breaking change: Y API removed

## Changes by Kind
### API Changes
- Added field Z to Pod spec
- Deprecated field W in Service

### Bug Fixes
- Fixed issue #12345

### Known Issues
- Issue #67890 affects X

## Dependencies
- Go version: 1.23
- Etcd version: 3.5.16
```

---

## Feature Gates

Feature gates control alpha/beta features in Kubernetes.

### Feature Gate Lifecycle

```
Alpha (v1.32)           Beta (v1.33)          GA (v1.34)
  │                       │                     │
  ├─ Disabled by default  ├─ Enabled by default ├─ Always enabled
  ├─ May have bugs        ├─ Well tested        ├─ Cannot disable
  ├─ Can be dropped       ├─ Support provided   ├─ Feature gate removed
  └─ No guarantees        └─ Feedback needed    └─ Production ready
```

### Enabling Feature Gates

```yaml
# kube-apiserver
apiVersion: v1
kind: Pod
metadata:
  name: kube-apiserver
spec:
  containers:
  - command:
    - kube-apiserver
    - --feature-gates=InPlacePodVerticalScaling=true,SidecarContainers=true
```

```bash
# kubelet config
# /var/lib/kubelet/config.yaml
featureGates:
  InPlacePodVerticalScaling: true
  SidecarContainers: true
```

### Common Feature Gates (1.34)

| Feature | Status | Default | Description |
|---------|--------|---------|-------------|
| `InPlacePodVerticalScaling` | GA | true | Resize Pods without restart |
| `SidecarContainers` | GA | true | Native sidecar support |
| `PodDisruptionConditions` | GA | true | PDB status in Pod conditions |
| `JobPodReplacementPolicy` | GA | true | Control Pod replacement in Jobs |

---

## Deprecation Policy

Kubernetes follows strict deprecation rules:

### API Deprecation Rules

```
GA APIs:      Deprecated for minimum 12 months or 3 releases
Beta APIs:    Deprecated for minimum 9 months or 3 releases
Alpha APIs:   Can be removed without notice
```

### Deprecation Example

```
v1.25: batch/v1beta1 CronJob deprecated
       ↓
       Warning: Use batch/v1 instead
       ↓
v1.26: batch/v1beta1 still works but warns
       ↓
v1.27: batch/v1beta1 still works but warns
       ↓
v1.28: batch/v1beta1 REMOVED (3 releases later)
```

### Check for Deprecated APIs

```bash
# Check deprecated APIs in use
kubectl get --raw /metrics | grep apiserver_requested_deprecated_apis

# Use kubectl-convert for API migration
kubectl-convert -f old-manifest.yaml --output-version apps/v1

# Check with pluto (third-party tool)
pluto detect-files -d .

# Check with kubent (third-party tool)
kubent
```

---

## Upgrade Best Practices

1. **Always backup etcd** before upgrades
2. **Read release notes** for breaking changes
3. **Test in non-production** environment first
4. **Upgrade one minor version** at a time
5. **Upgrade control plane first**, then workers
6. **Drain nodes** before upgrading worker components
7. **Verify health** after each node upgrade
8. **Have rollback plan** ready
9. **Schedule maintenance window** for production
10. **Monitor cluster** during and after upgrade
11. **Update manifests** for deprecated APIs
12. **Keep components within** version skew policy

---

## Rollback Strategy

### Rollback Control Plane

```bash
# If upgrade fails, rollback is complex
# Better to restore from etcd backup

# 1. Stop all control plane components
systemctl stop kubelet

# 2. Restore etcd from backup
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
  --data-dir=/var/lib/etcd-from-backup

# 3. Update etcd data directory in manifest
vim /etc/kubernetes/manifests/etcd.yaml
# Change hostPath to /var/lib/etcd-from-backup

# 4. Restart kubelet
systemctl start kubelet

# 5. Verify cluster state
kubectl get nodes
kubectl get pods --all-namespaces
```

### Rollback Worker Node

```bash
# Easier to rollback individual worker nodes

# 1. Drain node
kubectl drain worker-node-1 --ignore-daemonsets

# 2. Downgrade kubeadm, kubelet, kubectl
apt-get install -y \
  kubeadm=1.27.0-00 \
  kubelet=1.27.0-00 \
  kubectl=1.27.0-00

# 3. Restart kubelet
systemctl daemon-reload
systemctl restart kubelet

# 4. Uncordon
kubectl uncordon worker-node-1

# 5. Verify
kubectl get nodes
```

---

## Managed Kubernetes Upgrades

### Cloud Provider Managed Services

Different from self-managed clusters:

```bash
# GKE (Google Kubernetes Engine)
gcloud container clusters upgrade my-cluster --master --cluster-version 1.34

# EKS (Amazon Elastic Kubernetes Service)
eksctl upgrade cluster --name my-cluster --version 1.34

# AKS (Azure Kubernetes Service)
az aks upgrade --resource-group myResourceGroup --name myAKSCluster --kubernetes-version 1.34.0
```

**Key differences**:
- Control plane managed by provider
- Automated upgrade process
- Node pools upgraded separately
- Minimal downtime
- Automatic rollback on failure

---

## Troubleshooting Upgrades

### Problem 1: kubeadm upgrade plan fails

```bash
# Error: unable to fetch the kubeadm-config ConfigMap

# Check if ConfigMap exists
kubectl -n kube-system get configmap kubeadm-config

# Recreate if missing
kubeadm config upload from-flags --kubeconfig /etc/kubernetes/admin.conf
```

### Problem 2: Node doesn't upgrade

```bash
# Check kubelet status
systemctl status kubelet

# Check kubelet logs
journalctl -u kubelet -f

# Common issues:
# - Package not available
# - Version mismatch
# - Certificate errors
```

### Problem 3: Pods not starting after upgrade

```bash
# Check Pod events
kubectl describe pod <pod-name>

# Common causes:
# - API version deprecated/removed
# - Feature gate disabled
# - Image compatibility issue

# Fix manifests for new API version
kubectl-convert -f old.yaml --output-version apps/v1 > new.yaml
```

### Problem 4: Version skew violation

```bash
# Check component versions
kubectl get nodes -o wide
kubectl version

# Ensure:
# - kubelet not newer than apiserver
# - kubelet not more than 2 minors behind
# - kubectl within ±1 minor of apiserver
```

---

## Exam Tips

1. **Upgrade order**: Control plane first, workers second
2. **One version at a time**: Cannot skip minor versions
3. **kubeadm upgrade apply**: Only on first master
4. **kubeadm upgrade node**: On additional masters and workers
5. **Drain before upgrade**: Evict Pods from node first
6. **Uncordon after upgrade**: Make node schedulable again
7. **apt-mark hold**: Prevent automatic upgrades
8. **Version skew**: kubelet can be 2 minors behind apiserver
9. **Backup etcd**: Always before control plane upgrade
10. **Check upgrade plan**: `kubeadm upgrade plan` shows available versions

---

## Quick Commands Reference

```bash
# Check versions
kubectl version --short
kubectl get nodes -o wide
kubeadm version

# Upgrade plan
kubeadm upgrade plan

# Upgrade control plane (first master)
apt-mark unhold kubeadm kubelet kubectl
apt-get update && apt-get install -y kubeadm=1.34.0-00
kubeadm upgrade apply v1.34.0
kubectl drain <master-node> --ignore-daemonsets
apt-get install -y kubelet=1.34.0-00 kubectl=1.34.0-00
systemctl daemon-reload && systemctl restart kubelet
kubectl uncordon <master-node>
apt-mark hold kubeadm kubelet kubectl

# Upgrade worker node
kubectl drain <worker-node> --ignore-daemonsets --delete-emptydir-data
ssh <worker-node>
apt-mark unhold kubeadm kubelet kubectl
apt-get update && apt-get install -y kubeadm=1.34.0-00
kubeadm upgrade node
apt-get install -y kubelet=1.34.0-00 kubectl=1.34.0-00
systemctl daemon-reload && systemctl restart kubelet
exit
kubectl uncordon <worker-node>
ssh <worker-node> "apt-mark hold kubeadm kubelet kubectl"

# Check available versions
apt-cache madison kubeadm | grep 1.34

# Backup etcd
ETCDCTL_API=3 etcdctl snapshot save backup.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

---

## Related Topics

- [node_maintenance.md](node_maintenance.md) – Node drain, cordon, uncordon procedures
- [etcd.md](../core_concepts/etcd.md) – etcd backup and restore
- [k8s_architecture.md](../core_concepts/k8s_architecture.md) – Control plane components
- Cluster backup and restore – etcd snapshots
- High availability – Multi-master upgrades

[← Back to CKA Notes](../README.md)
