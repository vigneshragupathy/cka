# Taints and Tolerations

[← Back to CKA Notes](../README.md)

## Overview

Taints and tolerations work together to ensure Pods are not scheduled onto inappropriate nodes. Taints are applied to nodes to repel Pods, while tolerations are applied to Pods to allow (but not require) them to schedule onto nodes with matching taints.

**Key concept**: Taints and tolerations do NOT guarantee Pod placement; they only restrict where Pods can be scheduled. Use node affinity to attract Pods to specific nodes.

## Why Taints and Tolerations?

- **Dedicated nodes**: Reserve nodes for specific workloads (GPU, high-memory, etc.)
- **Node isolation**: Prevent general workloads from running on special-purpose nodes
- **Node maintenance**: Mark nodes as unavailable during maintenance
- **Multi-tenancy**: Separate different teams or customers on shared clusters
- **Hardware-specific workloads**: Ensure only compatible Pods run on specialized hardware

---

## Taints

A taint is applied to a node and consists of three parts:

```
<key>=<value>:<effect>
```

### Taint Components

- **Key**: Taint identifier (e.g., `dedicated`, `gpu`, `maintenance`)
- **Value**: Optional value for the key (can be empty)
- **Effect**: What happens to Pods that don't tolerate the taint

### Taint Effects

| Effect | Description |
|--------|-------------|
| `NoSchedule` | New Pods without matching toleration will not be scheduled on the node |
| `PreferNoSchedule` | Kubernetes tries to avoid scheduling Pods without toleration (soft constraint) |
| `NoExecute` | New Pods won't be scheduled, and existing Pods without toleration will be evicted |

---

## Managing Taints

### Add Taints to Nodes

```bash
# Basic taint
kubectl taint node node01 key=value:NoSchedule

# Taint without value
kubectl taint node node01 dedicated:NoSchedule

# Taint with specific purpose
kubectl taint node node01 gpu=nvidia:NoSchedule

# PreferNoSchedule (soft constraint)
kubectl taint node node01 maintenance=true:PreferNoSchedule

# NoExecute (evicts existing Pods)
kubectl taint node node01 critical=true:NoExecute
```

### View Node Taints

```bash
# Describe node to see taints
kubectl describe node node01 | grep -i taint

# Get taints in YAML format
kubectl get node node01 -o jsonpath='{.spec.taints}'

# Show all nodes with taints
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
```

### Remove Taints

```bash
# Remove taint by key and effect (note the minus sign)
kubectl taint node node01 key=value:NoSchedule-

# Remove taint by key only (removes all effects)
kubectl taint node node01 dedicated-

# Remove specific taint
kubectl taint node node01 gpu=nvidia:NoSchedule-
```

---

## Tolerations

Tolerations are applied to Pods to allow them to schedule onto nodes with matching taints.

### Toleration Syntax

```yaml
tolerations:
- key: "<key>"
  operator: "Equal" | "Exists"
  value: "<value>"
  effect: "NoSchedule" | "PreferNoSchedule" | "NoExecute"
  tolerationSeconds: <seconds>  # Only for NoExecute
```

### Toleration Operators

- **Equal**: Key and value must match exactly
- **Exists**: Only key must match (value is ignored)

### Basic Toleration Examples

```yaml
# Exact match (Equal operator)
tolerations:
- key: "gpu"
  operator: "Equal"
  value: "nvidia"
  effect: "NoSchedule"

# Key exists (Exists operator)
tolerations:
- key: "dedicated"
  operator: "Exists"
  effect: "NoSchedule"

# Tolerate any taint with this key
tolerations:
- key: "node-role.kubernetes.io/master"
  operator: "Exists"

# Tolerate all taints (wildcard)
tolerations:
- operator: "Exists"
```

---

## Practical Examples

### Example 1: Dedicated GPU Node

**Step 1: Taint the GPU node**

```bash
kubectl taint node gpu-node01 gpu=nvidia:NoSchedule
```

**Step 2: Create Pod with toleration**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ml-training
spec:
  containers:
  - name: tensorflow
    image: tensorflow/tensorflow:latest-gpu
    resources:
      limits:
        nvidia.com/gpu: 1
  tolerations:
  - key: "gpu"
    operator: "Equal"
    value: "nvidia"
    effect: "NoSchedule"
```

```bash
kubectl apply -f ml-pod.yaml

# Verify Pod is on GPU node
kubectl get pod ml-training -o wide
```

### Example 2: Dedicated Database Node

**Taint the database node:**

```bash
kubectl taint node db-node01 workload=database:NoSchedule
```

**Create database deployment with toleration:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:14
        env:
        - name: POSTGRES_PASSWORD
          value: mysecret
      tolerations:
      - key: "workload"
        operator: "Equal"
        value: "database"
        effect: "NoSchedule"
```

### Example 3: Node Under Maintenance

**Mark node for maintenance (NoExecute evicts Pods):**

```bash
kubectl taint node node02 maintenance=true:NoExecute
```

**Create Pod that tolerates maintenance for limited time:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: monitoring-agent
spec:
  containers:
  - name: agent
    image: monitoring-agent:latest
  tolerations:
  - key: "maintenance"
    operator: "Equal"
    value: "true"
    effect: "NoExecute"
    tolerationSeconds: 300  # Stay for 5 minutes, then evict
```

### Example 4: Master Node Toleration

Control plane nodes typically have taints to prevent workload Pods from running on them:

```bash
# Built-in master taint
kubectl describe node master | grep Taint
# Taints: node-role.kubernetes.io/control-plane:NoSchedule
```

**Pod that can run on master:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: system-monitor
spec:
  containers:
  - name: monitor
    image: prometheus:latest
  tolerations:
  - key: "node-role.kubernetes.io/control-plane"
    operator: "Exists"
    effect: "NoSchedule"
  - key: "node-role.kubernetes.io/master"  # Legacy taint
    operator: "Exists"
    effect: "NoSchedule"
```

### Example 5: Multiple Tolerations

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-toleration-pod
spec:
  containers:
  - name: app
    image: myapp:latest
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "special"
    effect: "NoSchedule"
  - key: "gpu"
    operator: "Exists"
    effect: "NoSchedule"
  - key: "maintenance"
    operator: "Exists"
    effect: "NoExecute"
    tolerationSeconds: 600
```

---

## Taint Effects in Detail

### NoSchedule

- **Behavior**: Prevents new Pods without matching toleration from being scheduled
- **Existing Pods**: Not affected (continue running)
- **Use case**: Most common; reserve nodes for specific workloads

```bash
kubectl taint node node01 dedicated=special:NoSchedule
```

### PreferNoSchedule

- **Behavior**: Soft constraint; scheduler tries to avoid placing Pods without toleration
- **Fallback**: If no other nodes available, Pod may still be scheduled
- **Use case**: Preferences rather than hard requirements

```bash
kubectl taint node node01 prefer-dedicated=true:PreferNoSchedule
```

### NoExecute

- **Behavior**: Prevents new Pods AND evicts existing Pods without toleration
- **Existing Pods**: Evicted immediately (or after `tolerationSeconds`)
- **Use case**: Node draining, maintenance, critical issues

```bash
kubectl taint node node01 critical-issue=disk-failure:NoExecute
```

**With tolerationSeconds:**

```yaml
tolerations:
- key: "critical-issue"
  operator: "Equal"
  value: "disk-failure"
  effect: "NoExecute"
  tolerationSeconds: 3600  # Stay for 1 hour, then evict
```

---

## Common Use Cases

### 1. Dedicated Nodes for Team

```bash
# Taint nodes for team-blue
kubectl taint node node01 team=blue:NoSchedule
kubectl taint node node02 team=blue:NoSchedule

# Team-blue Pods
kubectl run app-blue --image=myapp --overrides='
{
  "spec": {
    "tolerations": [{
      "key": "team",
      "operator": "Equal",
      "value": "blue",
      "effect": "NoSchedule"
    }]
  }
}'
```

### 2. High-Priority Workloads

```bash
# Taint premium nodes
kubectl taint node premium-node01 tier=premium:NoSchedule

# High-priority deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: critical-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: critical
  template:
    metadata:
      labels:
        app: critical
    spec:
      containers:
      - name: app
        image: critical-app:latest
      tolerations:
      - key: "tier"
        operator: "Equal"
        value: "premium"
        effect: "NoSchedule"
      priorityClassName: high-priority  # Combined with priority
```

### 3. Node Cordoning (Maintenance)

```bash
# Cordon node (prevents new Pods, doesn't evict existing)
kubectl cordon node01

# Drain node (evicts Pods and cordons)
kubectl drain node01 --ignore-daemonsets --delete-emptydir-data

# Manually taint with NoExecute (alternative to drain)
kubectl taint node node01 maintenance=true:NoExecute

# Remove taint and uncordon
kubectl taint node node01 maintenance-
kubectl uncordon node01
```

### 4. Spot/Preemptible Instances

```bash
# Taint spot instances
kubectl taint node spot-node01 instance-type=spot:PreferNoSchedule

# Fault-tolerant Pod
apiVersion: v1
kind: Pod
metadata:
  name: batch-job
spec:
  containers:
  - name: worker
    image: batch-worker:latest
  tolerations:
  - key: "instance-type"
    operator: "Equal"
    value: "spot"
    effect: "PreferNoSchedule"
  restartPolicy: OnFailure
```

---

## Taints + Node Affinity

Combining taints/tolerations with node affinity provides complete control:

- **Taints/Tolerations**: Repel Pods from nodes (negative selection)
- **Node Affinity**: Attract Pods to nodes (positive selection)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: database-pod
spec:
  containers:
  - name: postgres
    image: postgres:14
  # Toleration: Allow scheduling on tainted nodes
  tolerations:
  - key: "workload"
    operator: "Equal"
    value: "database"
    effect: "NoSchedule"
  # Node Affinity: Require specific nodes
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: "workload"
            operator: In
            values:
            - database
```

**Setup:**

```bash
# Taint database nodes
kubectl taint node db-node01 workload=database:NoSchedule

# Label database nodes
kubectl label node db-node01 workload=database

# Now Pod:
# 1. Can tolerate the taint (allowed on db-node01)
# 2. Requires the label (must be on db-node01)
```

---

## Built-In Taints

Kubernetes automatically applies taints in certain situations:

### Node Condition Taints

| Taint | Condition | Effect |
|-------|-----------|--------|
| `node.kubernetes.io/not-ready` | Node not ready | `NoExecute` |
| `node.kubernetes.io/unreachable` | Node unreachable | `NoExecute` |
| `node.kubernetes.io/memory-pressure` | Low memory | `NoSchedule` |
| `node.kubernetes.io/disk-pressure` | Low disk space | `NoSchedule` |
| `node.kubernetes.io/network-unavailable` | Network issue | `NoSchedule` |
| `node.kubernetes.io/unschedulable` | Node cordoned | `NoSchedule` |

**Example: Automatic toleration for node conditions**

```yaml
# DaemonSet Pods typically tolerate all node conditions
tolerations:
- operator: "Exists"
  effect: "NoExecute"
- operator: "Exists"
  effect: "NoSchedule"
```

---

## Troubleshooting

### Pod Stuck in Pending

```bash
# Check Pod events
kubectl describe pod <pod-name>

# Look for: "0/N nodes are available: N node(s) had taint..."

# Check node taints
kubectl describe nodes | grep -i taint

# Verify Pod tolerations
kubectl get pod <pod-name> -o yaml | grep -A10 tolerations
```

### Pod Evicted Unexpectedly

```bash
# Check for NoExecute taints
kubectl describe node <node-name> | grep NoExecute

# Check Pod toleration seconds
kubectl describe pod <pod-name> | grep -A5 tolerationSeconds

# Review events
kubectl get events --sort-by='.lastTimestamp' | grep Evicted
```

### Taint Not Working

```bash
# Verify taint is applied
kubectl get node <node-name> -o jsonpath='{.spec.taints}'

# Check taint syntax (key=value:effect)
kubectl describe node <node-name>

# Ensure Pod lacks matching toleration
kubectl get pod <pod-name> -o yaml | grep -A10 tolerations
```

---

## Best Practices

1. **Use descriptive keys**: Choose meaningful taint keys (gpu, dedicated, maintenance)
2. **Combine with node affinity**: Use both for complete control over placement
3. **Document taints**: Maintain cluster documentation on taint purposes
4. **Use NoSchedule by default**: Start with NoSchedule; use NoExecute carefully
5. **tolerationSeconds for NoExecute**: Give Pods time to gracefully terminate
6. **Test before production**: Verify taint/toleration behavior in non-prod
7. **DaemonSets need tolerations**: Ensure DaemonSets tolerate relevant taints
8. **Avoid over-tainting**: Too many taints can make scheduling complex

---

## Exam Tips

1. **Know the three effects**: NoSchedule, PreferNoSchedule, NoExecute
2. **Taint syntax**: `key=value:effect` (value is optional)
3. **Remove taint**: Use minus sign: `kubectl taint node <node> <taint>-`
4. **Toleration operators**: `Equal` (exact match) vs `Exists` (key only)
5. **NoExecute evicts**: Only NoExecute evicts existing Pods
6. **tolerationSeconds**: Only valid for NoExecute effect
7. **Wildcard toleration**: `operator: "Exists"` with no key tolerates everything
8. **Master node taints**: Control plane nodes typically tainted to prevent workloads
9. **Quick check**: `kubectl describe node | grep -i taint`

---

## Quick Commands Reference

```bash
# Add taint
kubectl taint node node01 key=value:NoSchedule

# Remove taint
kubectl taint node node01 key=value:NoSchedule-
kubectl taint node node01 key-  # Remove all effects

# View taints
kubectl describe node node01 | grep -i taint
kubectl get node node01 -o jsonpath='{.spec.taints}'

# Taint examples
kubectl taint node node01 dedicated=special:NoSchedule
kubectl taint node node01 gpu=nvidia:NoExecute
kubectl taint node node01 maintenance:PreferNoSchedule

# Cordon/drain (applies taints internally)
kubectl cordon node01
kubectl drain node01 --ignore-daemonsets
kubectl uncordon node01

# Check Pod tolerations
kubectl get pod mypod -o yaml | grep -A10 tolerations
kubectl describe pod mypod | grep -A10 Tolerations
```

---

## Toleration Examples

```yaml
# Exact match
tolerations:
- key: "gpu"
  operator: "Equal"
  value: "nvidia"
  effect: "NoSchedule"

# Key exists (any value)
tolerations:
- key: "dedicated"
  operator: "Exists"
  effect: "NoSchedule"

# Tolerate all taints with effect
tolerations:
- operator: "Exists"
  effect: "NoExecute"

# Tolerate everything (wildcard)
tolerations:
- operator: "Exists"

# With tolerationSeconds
tolerations:
- key: "maintenance"
  operator: "Equal"
  value: "true"
  effect: "NoExecute"
  tolerationSeconds: 600
```

---

## Related Topics

- [kube_scheduler.md](kube_scheduler.md) – How scheduler respects taints during Pod placement
- [labels_selectors.md](labels_selectors.md) – Labels and selectors for Pod grouping
- Node Affinity – Attract Pods to specific nodes
- Pod Priority and Preemption – Control Pod eviction priority

[← Back to CKA Notes](../README.md)
