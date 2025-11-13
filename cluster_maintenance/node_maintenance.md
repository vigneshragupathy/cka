# Cluster Maintenance

[← Back to CKA Notes](../README.md)

## Overview

Cluster maintenance involves managing nodes for upgrades, repairs, or decommissioning while minimizing disruption to running workloads. Key operations include cordoning nodes to prevent new Pod scheduling, draining nodes to safely evict Pods, and managing eviction timeouts for failed nodes.

## Why Cluster Maintenance?

- **Safe node updates**: Upgrade kubelet, kernel, or OS without disrupting workloads
- **Hardware maintenance**: Perform repairs or replacements safely
- **Cluster upgrades**: Update Kubernetes version node by node
- **Node decommissioning**: Remove nodes from the cluster gracefully
- **Minimize downtime**: Migrate workloads before maintenance
- **Prevent scheduling issues**: Stop new Pods from being placed on nodes under maintenance
- **Handle node failures**: Automatically evict Pods from failed nodes

---

## Node Lifecycle States

```
┌────────────────────────────────────────────────────┐
│              Node Lifecycle States                 │
│                                                    │
│  Ready         → Node is healthy and accepting Pods│
│  ┌──────┐                                          │
│  │Ready │  ← Normal state, Pods can be scheduled  │
│  └──────┘                                          │
│     ↓                                              │
│  ┌──────────┐                                      │
│  │Cordoned  │  ← No new Pods, existing continue   │
│  └──────────┘                                      │
│     ↓                                              │
│  ┌──────────┐                                      │
│  │Draining  │  ← Evicting Pods gracefully         │
│  └──────────┘                                      │
│     ↓                                              │
│  ┌──────────┐                                      │
│  │Drained   │  ← No Pods running                  │
│  └──────────┘                                      │
│     ↓                                              │
│  ┌──────────┐                                      │
│  │Uncordon  │  ← Ready to accept Pods again       │
│  └──────────┘                                      │
│                                                    │
└────────────────────────────────────────────────────┘
```

---

## Cordon

**Cordoning** marks a node as unschedulable, preventing new Pods from being scheduled on it while existing Pods continue to run.

### When to Use Cordon

- Preparing a node for maintenance
- Testing without evicting existing Pods
- Temporarily removing node capacity
- Investigating node issues

### Cordon Command

```bash
# Cordon a node
kubectl cordon <node-name>

# Example
kubectl cordon worker-node-1

# Verify node is cordoned (SchedulingDisabled)
kubectl get nodes

# Output:
# NAME            STATUS                     ROLES    AGE   VERSION
# worker-node-1   Ready,SchedulingDisabled   <none>   10d   v1.28.0
# worker-node-2   Ready                      <none>   10d   v1.28.0
```

### What Happens When You Cordon

```yaml
# Node spec is updated
spec:
  unschedulable: true  # This field is set

# Node status shows
status:
  conditions:
  - type: Ready
    status: "True"
  - type: SchedulingDisabled  # Added condition
    status: "True"
```

**Effects**:
- ✅ Existing Pods continue running
- ❌ New Pods cannot be scheduled on this node
- ✅ DaemonSet Pods can still run (unless tolerations prevent it)
- ✅ Node remains in "Ready" state

### Example: Cordon Before Maintenance

```bash
# List all nodes
kubectl get nodes

# Cordon the node you want to maintain
kubectl cordon worker-node-1

# Verify no new Pods are scheduled
kubectl get pods -o wide --watch

# Perform maintenance (upgrade, reboot, etc.)
# ...

# Uncordon when done
kubectl uncordon worker-node-1
```

---

## Uncordon

**Uncordoning** marks a node as schedulable again, allowing new Pods to be scheduled on it.

### Uncordon Command

```bash
# Uncordon a node
kubectl uncordon <node-name>

# Example
kubectl uncordon worker-node-1

# Verify node is schedulable
kubectl get nodes

# Output:
# NAME            STATUS   ROLES    AGE   VERSION
# worker-node-1   Ready    <none>   10d   v1.28.0
# worker-node-2   Ready    <none>   10d   v1.28.0
```

### What Happens When You Uncordon

```yaml
# Node spec is updated
spec:
  unschedulable: false  # This field is removed/set to false

# Node is ready for scheduling
status:
  conditions:
  - type: Ready
    status: "True"
```

**Effects**:
- ✅ Node can accept new Pods
- ✅ Scheduler will consider this node for pending Pods
- ⚠️ Existing Pods on other nodes are NOT moved back automatically

---

## Drain

**Draining** safely evicts all Pods from a node (except DaemonSet Pods) and cordons the node.

### When to Use Drain

- Node upgrades (kubelet, kernel, OS)
- Hardware replacement
- Node decommissioning
- Cluster version upgrades
- Rebalancing workloads

### Basic Drain Command

```bash
# Drain a node
kubectl drain <node-name>

# Common options
kubectl drain <node-name> \
  --ignore-daemonsets \        # Ignore DaemonSet Pods
  --delete-emptydir-data \     # Delete Pods with emptyDir volumes
  --force                      # Force delete Pods not managed by controllers

# Example
kubectl drain worker-node-1 --ignore-daemonsets --delete-emptydir-data
```

### What Happens When You Drain

```
1. Node is cordoned (unschedulable: true)
2. Pods are evicted gracefully:
   - Respects terminationGracePeriodSeconds
   - Respects Pod Disruption Budgets (PDBs)
   - Sends SIGTERM to containers
   - Waits for graceful shutdown
   - Sends SIGKILL if timeout exceeded
3. Controllers recreate Pods on other nodes:
   - Deployments, ReplicaSets, StatefulSets
   - Jobs (if not completed)
4. DaemonSet Pods remain (with --ignore-daemonsets)
```

### Drain Options

| Option | Description | Example |
|--------|-------------|---------|
| `--ignore-daemonsets` | Ignore DaemonSet Pods | Required for most drains |
| `--delete-emptydir-data` | Delete Pods with emptyDir volumes | Data will be lost |
| `--force` | Force deletion of Pods not managed by controllers | Deletes standalone Pods |
| `--grace-period=<seconds>` | Override graceful termination period | `--grace-period=60` |
| `--timeout=<duration>` | Timeout for drain operation | `--timeout=5m` |
| `--pod-selector=<selector>` | Only drain Pods matching selector | `--pod-selector=app=web` |
| `--dry-run=client` | Simulate drain without evicting | Test before actual drain |
| `--disable-eviction` | Bypass eviction API, use deletion | Use if eviction is stuck |

---

## Practical Examples

### Example 1: Basic Node Drain

```bash
# Check current Pods on the node
kubectl get pods -o wide --field-selector spec.nodeName=worker-node-1

# Output:
# NAME                    READY   STATUS    NODE
# nginx-7d8b9c6f4-abc12   1/1     Running   worker-node-1
# redis-6c8f7d9e5-def34   1/1     Running   worker-node-1
# fluentd-xyz12           1/1     Running   worker-node-1  (DaemonSet)

# Drain the node
kubectl drain worker-node-1 --ignore-daemonsets

# Watch Pods being evicted and recreated
kubectl get pods -o wide --watch

# Verify node is drained and cordoned
kubectl get nodes
kubectl get pods -o wide --field-selector spec.nodeName=worker-node-1

# Only DaemonSet Pods should remain
# NAME              READY   STATUS    NODE
# fluentd-xyz12     1/1     Running   worker-node-1

# Perform maintenance
# ... upgrade, reboot, etc ...

# Uncordon when ready
kubectl uncordon worker-node-1
```

### Example 2: Drain with emptyDir Volumes

```bash
# Some Pods use emptyDir volumes for temporary storage
kubectl get pods -o yaml | grep emptyDir

# Drain will fail without --delete-emptydir-data
kubectl drain worker-node-1 --ignore-daemonsets

# Error:
# error when evicting pod: "pod-with-emptydir"
# (will drain after deletion): cannot delete Pods with local storage

# Add --delete-emptydir-data flag
kubectl drain worker-node-1 \
  --ignore-daemonsets \
  --delete-emptydir-data

# Warning: Data in emptyDir will be lost!
```

### Example 3: Drain with Standalone Pods

```bash
# Create a standalone Pod (not managed by a controller)
kubectl run standalone-nginx --image=nginx

# Try to drain
kubectl drain worker-node-1 --ignore-daemonsets

# Error:
# error when evicting pod "standalone-nginx": cannot delete Pods not managed by controllers

# Use --force to delete standalone Pods
kubectl drain worker-node-1 \
  --ignore-daemonsets \
  --force

# Warning: Standalone Pods will be deleted and NOT recreated!
```

### Example 4: Drain with Pod Disruption Budget

```yaml
# Pod Disruption Budget limits evictions
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: webapp-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: webapp
```

```bash
# If draining would violate PDB, drain will wait
kubectl drain worker-node-1 --ignore-daemonsets

# Output:
# evicting pod default/webapp-abc12
# error when evicting pod "webapp-abc12": cannot evict pod as it would violate the pod's disruption budget

# Drain will retry until PDB is satisfied
# Or you can:
# 1. Wait for other Pods to become ready
# 2. Temporarily delete/update PDB
# 3. Use --disable-eviction (not recommended)
```

### Example 5: Dry Run Before Drain

```bash
# Test what would happen without actually draining
kubectl drain worker-node-1 \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --dry-run=client

# Output shows:
# - Which Pods would be evicted
# - Which Pods would cause errors
# - What warnings would appear

# Review output, then run actual drain
kubectl drain worker-node-1 \
  --ignore-daemonsets \
  --delete-emptydir-data
```

### Example 6: Drain Multiple Nodes Sequentially

```bash
# Drain multiple nodes one at a time
for node in worker-node-1 worker-node-2 worker-node-3; do
  echo "Draining $node..."
  kubectl drain $node --ignore-daemonsets --delete-emptydir-data
  
  echo "Performing maintenance on $node..."
  # Perform maintenance (upgrade, reboot, etc.)
  # ssh $node "sudo systemctl restart kubelet"
  
  echo "Waiting for $node to be ready..."
  kubectl wait --for=condition=ready node/$node --timeout=5m
  
  echo "Uncordoning $node..."
  kubectl uncordon $node
  
  echo "Waiting for Pods to stabilize..."
  sleep 30
done
```

### Example 7: Drain with Timeout

```bash
# Set a timeout for the drain operation
kubectl drain worker-node-1 \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --timeout=5m

# If drain doesn't complete in 5 minutes, it will fail
# Useful to prevent drain from hanging indefinitely
```

---

## Pod Eviction Timeout

Pod eviction timeout controls how long the controller manager waits before evicting Pods from a node that has become unreachable or NotReady.

### Default Eviction Behavior

```yaml
# kube-controller-manager flags
--pod-eviction-timeout=5m0s  # Default: 5 minutes (DEPRECATED in 1.13+)

# New way (1.13+): Node Lifecycle Controller
--node-monitor-grace-period=40s    # Time before marking node NotReady
--node-monitor-period=5s           # How often to check node status
```

### Node Conditions and Eviction

```
┌────────────────────────────────────────────────────┐
│         Node Failure and Pod Eviction              │
│                                                    │
│  1. Node stops sending heartbeats                 │
│  2. After 40s: Node marked as Unknown/NotReady    │
│  3. After 5m: Pods evicted (default)              │
│  4. Pods recreated on healthy nodes               │
│                                                    │
└────────────────────────────────────────────────────┘
```

### Taint-Based Eviction (Default in 1.13+)

Modern Kubernetes uses **taint-based eviction** instead of the deprecated `--pod-eviction-timeout`:

```yaml
# When node becomes NotReady, it gets tainted
apiVersion: v1
kind: Node
metadata:
  name: worker-node-1
spec:
  taints:
  - effect: NoExecute
    key: node.kubernetes.io/not-ready
    timeAdded: "2024-11-13T10:00:00Z"
  - effect: NoExecute
    key: node.kubernetes.io/unreachable
    timeAdded: "2024-11-13T10:00:00Z"
```

**Default tolerations** on Pods:

```yaml
# Automatically added to all Pods
tolerations:
- effect: NoExecute
  key: node.kubernetes.io/not-ready
  operator: Exists
  tolerationSeconds: 300  # 5 minutes

- effect: NoExecute
  key: node.kubernetes.io/unreachable
  operator: Exists
  tolerationSeconds: 300  # 5 minutes
```

### Customizing Eviction Timeout Per Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: critical-app
spec:
  containers:
  - name: app
    image: myapp:latest
  
  # Custom eviction timeout
  tolerations:
  - effect: NoExecute
    key: node.kubernetes.io/not-ready
    operator: Exists
    tolerationSeconds: 30  # Evict after 30 seconds (faster)
  
  - effect: NoExecute
    key: node.kubernetes.io/unreachable
    operator: Exists
    tolerationSeconds: 30
```

**Use cases**:
- **Faster eviction** (30s): Stateless apps, quick failover needed
- **Slower eviction** (600s/10m): Stateful apps, temporary network issues
- **No eviction** (omit `tolerationSeconds`): Never evict automatically

### Example: Fast Failover for Stateless Apps

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:latest
      
      # Fast eviction for quick failover
      tolerations:
      - effect: NoExecute
        key: node.kubernetes.io/not-ready
        operator: Exists
        tolerationSeconds: 10  # Only wait 10 seconds
      
      - effect: NoExecute
        key: node.kubernetes.io/unreachable
        operator: Exists
        tolerationSeconds: 10
```

### Example: Slow Eviction for Stateful Apps

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: database
spec:
  replicas: 3
  serviceName: database
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
      - name: postgres
        image: postgres:14
      
      # Slow eviction to handle temporary issues
      tolerations:
      - effect: NoExecute
        key: node.kubernetes.io/not-ready
        operator: Exists
        tolerationSeconds: 600  # Wait 10 minutes
      
      - effect: NoExecute
        key: node.kubernetes.io/unreachable
        operator: Exists
        tolerationSeconds: 600
```

---

## Node Status and Conditions

### Check Node Status

```bash
# View node status
kubectl get nodes

# Detailed node information
kubectl describe node worker-node-1

# Check node conditions
kubectl get node worker-node-1 -o jsonpath='{.status.conditions}' | jq
```

### Node Conditions

```yaml
status:
  conditions:
  - type: Ready
    status: "True"              # Node is healthy
    reason: KubeletReady
    message: kubelet is posting ready status
  
  - type: MemoryPressure
    status: "False"             # Node has enough memory
    reason: KubeletHasSufficientMemory
  
  - type: DiskPressure
    status: "False"             # Node has enough disk
    reason: KubeletHasNoDiskPressure
  
  - type: PIDPressure
    status: "False"             # Node has enough PIDs
    reason: KubeletHasSufficientPID
  
  - type: NetworkUnavailable
    status: "False"             # Network is available
    reason: RouteCreated
```

**Node becomes NotReady when**:
- Kubelet stops sending heartbeats
- Node runs out of resources
- Network connectivity lost
- Container runtime issues

---

## Troubleshooting Cluster Maintenance

### Problem 1: Drain Hangs or Takes Too Long

```bash
# Check what's blocking the drain
kubectl get pods -o wide --field-selector spec.nodeName=worker-node-1

# Common causes:
# 1. Pod Disruption Budget preventing eviction
kubectl get pdb

# 2. Pods with long terminationGracePeriodSeconds
kubectl get pods -o yaml | grep terminationGracePeriodSeconds

# Solutions:
# 1. Wait for PDB to be satisfied
# 2. Temporarily reduce grace period
kubectl drain worker-node-1 --grace-period=30 --ignore-daemonsets

# 3. Force drain (use with caution)
kubectl drain worker-node-1 --force --ignore-daemonsets --delete-emptydir-data
```

### Problem 2: Cannot Evict DaemonSet Pods

```bash
# Error: cannot delete DaemonSet-managed Pods
kubectl drain worker-node-1

# Solution: Use --ignore-daemonsets
kubectl drain worker-node-1 --ignore-daemonsets
```

### Problem 3: Standalone Pods Block Drain

```bash
# Error: cannot delete Pods not managed by ReplicationController, etc.
kubectl drain worker-node-1 --ignore-daemonsets

# List standalone Pods
kubectl get pods --field-selector spec.nodeName=worker-node-1 -o json | \
  jq '.items[] | select(.metadata.ownerReferences == null) | .metadata.name'

# Solution: Use --force (Pods will be deleted, not recreated)
kubectl drain worker-node-1 --ignore-daemonsets --force
```

### Problem 4: emptyDir Data Loss Warning

```bash
# Error: cannot delete Pods with local storage
kubectl drain worker-node-1 --ignore-daemonsets

# Solution: Acknowledge data loss with --delete-emptydir-data
kubectl drain worker-node-1 --ignore-daemonsets --delete-emptydir-data

# Warning: All data in emptyDir volumes will be permanently lost!
```

### Problem 5: Node Won't Uncordon

```bash
# Try to uncordon
kubectl uncordon worker-node-1

# If node still shows SchedulingDisabled:
# 1. Check node status
kubectl get node worker-node-1 -o yaml | grep unschedulable

# 2. Manually edit node
kubectl edit node worker-node-1
# Set: spec.unschedulable: false

# 3. Or patch the node
kubectl patch node worker-node-1 -p '{"spec":{"unschedulable":false}}'
```

### Problem 6: Pods Not Evicting Due to PDB

```bash
# Check PDB status
kubectl get pdb
kubectl describe pdb webapp-pdb

# Output shows:
# Allowed disruptions:  0  (blocks eviction)

# Solutions:
# 1. Wait for more Pods to become ready on other nodes
# 2. Temporarily modify PDB
kubectl patch pdb webapp-pdb -p '{"spec":{"minAvailable":1}}'

# 3. Delete PDB temporarily (not recommended in production)
kubectl delete pdb webapp-pdb

# 4. Drain other nodes first to spread Pods
```

---

## Best Practices

1. **Always cordon before drain**: Ensures no new Pods are scheduled during maintenance
2. **Use --dry-run first**: Preview what will happen before actual drain
3. **Respect Pod Disruption Budgets**: Ensure application availability during drain
4. **Handle DaemonSets**: Always use `--ignore-daemonsets` in most cases
5. **Be cautious with --force**: Standalone Pods won't be recreated
6. **Understand data loss**: `--delete-emptydir-data` permanently deletes data
7. **Drain one node at a time**: Prevent multiple simultaneous disruptions
8. **Monitor drain progress**: Watch for stuck Pods or errors
9. **Uncordon after maintenance**: Don't forget to make node schedulable again
10. **Set appropriate eviction timeouts**: Balance between failover speed and stability

---

## Node Maintenance Workflow

Complete workflow for maintaining a node:

```bash
# 1. Check cluster health
kubectl get nodes
kubectl get pods -o wide

# 2. Cordon the node (optional, drain does this automatically)
kubectl cordon worker-node-1

# 3. Dry run the drain
kubectl drain worker-node-1 \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --dry-run=client

# 4. Actually drain the node
kubectl drain worker-node-1 \
  --ignore-daemonsets \
  --delete-emptydir-data

# 5. Verify node is drained
kubectl get pods -o wide --field-selector spec.nodeName=worker-node-1

# 6. Perform maintenance
# Examples:
# - Upgrade kubelet: apt-get install -y kubelet=1.28.0-00
# - Upgrade OS: apt-get upgrade -y
# - Reboot: sudo reboot
# - Replace hardware, etc.

# 7. Wait for node to be ready (if rebooted)
kubectl wait --for=condition=ready node/worker-node-1 --timeout=10m

# 8. Uncordon the node
kubectl uncordon worker-node-1

# 9. Verify node is accepting Pods
kubectl get nodes
kubectl get pods -o wide

# 10. Monitor Pod distribution
watch kubectl get pods -o wide
```

---

## Exam Tips

1. **Cordon vs Drain**: Cordon only prevents scheduling, drain evicts Pods too
2. **Uncordon after maintenance**: Don't forget to make node schedulable again
3. **--ignore-daemonsets is required**: DaemonSet Pods can't be evicted normally
4. **Drain also cordons**: No need to run both separately
5. **PDB blocks drain**: Drain respects Pod Disruption Budgets
6. **Standalone Pods need --force**: They won't be recreated
7. **emptyDir needs --delete-emptydir-data**: Data will be lost
8. **Default eviction timeout**: 5 minutes (300 seconds)
9. **Taint-based eviction**: Modern method using node taints
10. **tolerationSeconds**: Controls per-Pod eviction timeout

---

## Quick Commands Reference

```bash
# Cordon (prevent new Pods)
kubectl cordon <node-name>

# Uncordon (allow new Pods)
kubectl uncordon <node-name>

# Drain (evict all Pods and cordon)
kubectl drain <node-name> --ignore-daemonsets

# Drain with all common options
kubectl drain <node-name> \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --force

# Dry run drain
kubectl drain <node-name> --ignore-daemonsets --dry-run=client

# Drain with timeout
kubectl drain <node-name> --ignore-daemonsets --timeout=5m

# Drain with custom grace period
kubectl drain <node-name> --ignore-daemonsets --grace-period=30

# Check node status
kubectl get nodes
kubectl describe node <node-name>

# List Pods on a specific node
kubectl get pods -o wide --field-selector spec.nodeName=<node-name>

# Check Pod Disruption Budgets
kubectl get pdb
kubectl describe pdb <pdb-name>

# Wait for node to be ready
kubectl wait --for=condition=ready node/<node-name> --timeout=5m
```

---

## Complete Example: Node Upgrade

```bash
#!/bin/bash
# Script to upgrade a Kubernetes node

NODE_NAME="worker-node-1"
KUBELET_VERSION="1.28.0-00"

echo "=== Starting maintenance on $NODE_NAME ==="

# 1. Cordon the node
echo "Cordoning node..."
kubectl cordon $NODE_NAME

# 2. Drain the node
echo "Draining node..."
kubectl drain $NODE_NAME \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --force

# 3. Verify drain
echo "Verifying drain..."
POD_COUNT=$(kubectl get pods --field-selector spec.nodeName=$NODE_NAME --no-headers 2>/dev/null | grep -v DaemonSet | wc -l)
echo "Non-DaemonSet Pods remaining: $POD_COUNT"

# 4. SSH to node and perform upgrade
echo "Upgrading kubelet on $NODE_NAME..."
ssh $NODE_NAME << 'EOF'
  # Mark packages for upgrade
  sudo apt-mark unhold kubelet kubectl
  
  # Update package list
  sudo apt-get update
  
  # Upgrade kubelet and kubectl
  sudo apt-get install -y kubelet=1.28.0-00 kubectl=1.28.0-00
  
  # Hold packages at current version
  sudo apt-mark hold kubelet kubectl
  
  # Restart kubelet
  sudo systemctl daemon-reload
  sudo systemctl restart kubelet
EOF

# 5. Wait for node to be ready
echo "Waiting for node to be ready..."
kubectl wait --for=condition=ready node/$NODE_NAME --timeout=5m

# 6. Uncordon the node
echo "Uncordoning node..."
kubectl uncordon $NODE_NAME

# 7. Verify node status
echo "Node status:"
kubectl get node $NODE_NAME

echo "=== Maintenance complete on $NODE_NAME ==="
```

---

## Related Topics

- [taints_tolerations.md](../scheduling/taints_tolerations.md) – Taints and tolerations for node management
- [daemonsets.md](../scheduling/daemonsets.md) – DaemonSets that run on all nodes
- [priorityclass.md](../scheduling/priorityclass.md) – Pod priority during eviction
- [rolling_updates_rollbacks.md](../application_lifecycle/rolling_updates_rollbacks.md) – Application updates
- Pod Disruption Budgets – Controlling voluntary disruptions

[← Back to CKA Notes](../README.md)
