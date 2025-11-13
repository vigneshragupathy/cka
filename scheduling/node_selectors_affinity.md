# Node Selectors and Node Affinity

[← Back to CKA Notes](../README.md)

## Overview

Node selectors and node affinity are mechanisms to constrain which nodes a Pod can be scheduled on. They allow you to influence Pod placement based on node labels, ensuring Pods run on appropriate nodes (e.g., GPU nodes, SSD storage, specific availability zones).

**Key difference**: Node selectors provide simple key-value matching, while node affinity offers more expressive selection with support for operators, multiple values, and soft/hard constraints.

## Why Node Selectors and Node Affinity?

- **Hardware requirements**: Schedule Pods on nodes with specific hardware (GPU, SSD, high-memory)
- **Geographic placement**: Place Pods in specific regions or availability zones
- **Performance optimization**: Run workloads on nodes with optimal characteristics
- **Cost optimization**: Use appropriate instance types for different workloads
- **Compliance**: Ensure data remains in specific locations
- **Multi-tenancy**: Separate workloads across different node pools

---

## Node Selectors

Node selectors are the simplest way to constrain Pod placement using label matching.

### How Node Selectors Work

1. Label nodes with descriptive key-value pairs
2. Specify `nodeSelector` in Pod spec with matching labels
3. Scheduler only places Pod on nodes with ALL matching labels

### Basic Node Selector Example

**Step 1: Label the node**

```bash
# Add label to node
kubectl label node node01 disktype=ssd

# Verify label
kubectl get node node01 --show-labels
```

**Step 2: Create Pod with nodeSelector**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-ssd
spec:
  nodeSelector:
    disktype: ssd  # Matches node label
  containers:
  - name: nginx
    image: nginx:latest
```

```bash
# Apply and verify
kubectl apply -f nginx-ssd.yaml
kubectl get pod nginx-ssd -o wide
```

### Multiple Label Matching

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: high-performance-app
spec:
  nodeSelector:
    disktype: ssd
    instance-type: high-cpu
    environment: production
  containers:
  - name: app
    image: myapp:latest
```

**Pod will only schedule on nodes with ALL three labels.**

### Common Node Selector Patterns

```yaml
# GPU workloads
spec:
  nodeSelector:
    accelerator: nvidia-tesla-v100

# SSD storage
spec:
  nodeSelector:
    disktype: ssd

# Specific instance type
spec:
  nodeSelector:
    node.kubernetes.io/instance-type: m5.xlarge

# Availability zone
spec:
  nodeSelector:
    topology.kubernetes.io/zone: us-east-1a

# Operating system
spec:
  nodeSelector:
    kubernetes.io/os: linux

# Architecture
spec:
  nodeSelector:
    kubernetes.io/arch: amd64

# Custom labels
spec:
  nodeSelector:
    environment: production
    team: platform
```

### Node Selector Limitations

- **Only equality**: Cannot use operators like "not equal" or "in"
- **No OR logic**: All labels must match (AND only)
- **No soft preferences**: Either matches or Pod stays Pending
- **Limited expressions**: Cannot express complex requirements

**For advanced scheduling, use node affinity.**

---

## Node Affinity

Node affinity is a more flexible and expressive version of node selectors, offering operators, multiple values, and soft/hard constraints.

### Node Affinity Types

| Type | Required/Preferred | When Applied | Behavior |
|------|-------------------|--------------|----------|
| `requiredDuringSchedulingIgnoredDuringExecution` | Required (hard) | During scheduling | Pod won't schedule if rules not satisfied |
| `preferredDuringSchedulingIgnoredDuringExecution` | Preferred (soft) | During scheduling | Scheduler tries to satisfy but allows violations |

**Note**: "IgnoredDuringExecution" means if node labels change after Pod is running, Pod is not evicted.

**Future**: `requiredDuringSchedulingRequiredDuringExecution` will evict Pods if node labels change.

### Basic Node Affinity Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: affinity-pod
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd
            - nvme
  containers:
  - name: nginx
    image: nginx:latest
```

**This Pod requires nodes with `disktype=ssd` OR `disktype=nvme`.**

### Node Affinity Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `In` | Label value in list | `disktype In [ssd, nvme]` |
| `NotIn` | Label value not in list | `disktype NotIn [hdd]` |
| `Exists` | Label key exists (any value) | `gpu Exists` |
| `DoesNotExist` | Label key doesn't exist | `spot-instance DoesNotExist` |
| `Gt` | Numeric value greater than | `cpu-cores Gt 8` |
| `Lt` | Numeric value less than | `cpu-cores Lt 16` |

---

## Required vs Preferred Node Affinity

### Required (Hard Constraint)

Must be satisfied for Pod to schedule. If no matching nodes, Pod stays Pending.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: required-affinity
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd
  containers:
  - name: app
    image: myapp:latest
```

### Preferred (Soft Constraint)

Scheduler tries to satisfy but allows violations if no matching nodes available.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: preferred-affinity
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100  # 1-100, higher = stronger preference
        preference:
          matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd
  containers:
  - name: app
    image: myapp:latest
```

**Weight**: Higher weight = stronger preference (1-100).

### Combining Required and Preferred

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: combined-affinity
spec:
  affinity:
    nodeAffinity:
      # MUST have SSD or NVMe
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd
            - nvme
      # PREFER high-CPU instances
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 80
        preference:
          matchExpressions:
          - key: instance-type
            operator: In
            values:
            - high-cpu
      # PREFER us-east-1a zone
      - weight: 20
        preference:
          matchExpressions:
          - key: topology.kubernetes.io/zone
            operator: In
            values:
            - us-east-1a
  containers:
  - name: app
    image: myapp:latest
```

---

## Practical Examples

### Example 1: GPU Workload (Required)

```bash
# Label GPU nodes
kubectl label node gpu-node01 gpu=nvidia
kubectl label node gpu-node02 gpu=nvidia
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ml-training
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: gpu
            operator: Exists
  containers:
  - name: tensorflow
    image: tensorflow/tensorflow:latest-gpu
    resources:
      limits:
        nvidia.com/gpu: 1
```

### Example 2: Multi-Zone Deployment with Preference

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 6
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      affinity:
        nodeAffinity:
          # MUST be in us-east-1 region
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: topology.kubernetes.io/region
                operator: In
                values:
                - us-east-1
          # PREFER us-east-1a zone (for lower latency)
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            preference:
              matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values:
                - us-east-1a
      containers:
      - name: nginx
        image: nginx:latest
```

### Example 3: Exclude Spot Instances

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: stateful-app
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: instance-lifecycle
            operator: NotIn
            values:
            - spot
            - preemptible
  containers:
  - name: database
    image: postgres:14
```

### Example 4: Multiple OR Conditions (nodeSelectorTerms)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: flexible-storage
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        # Option 1: SSD nodes in us-east-1
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd
          - key: topology.kubernetes.io/region
            operator: In
            values:
            - us-east-1
        # Option 2: NVMe nodes in us-west-2
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - nvme
          - key: topology.kubernetes.io/region
            operator: In
            values:
            - us-west-2
  containers:
  - name: app
    image: myapp:latest
```

**Logic**: Pod schedules if (SSD AND us-east-1) OR (NVMe AND us-west-2).

### Example 5: Numeric Comparison

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: high-cpu-app
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: cpu-cores
            operator: Gt
            values:
            - "8"  # More than 8 CPU cores
          - key: memory-gb
            operator: Gt
            values:
            - "32"  # More than 32 GB memory
  containers:
  - name: compute
    image: compute-app:latest
```

**Note**: Node labels must be set with numeric values as strings.

```bash
kubectl label node node01 cpu-cores=16 memory-gb=64
```

---

## Node Selector vs Node Affinity

| Feature | Node Selector | Node Affinity |
|---------|---------------|---------------|
| **Syntax** | Simple key-value | Complex with operators |
| **Operators** | Equality only | In, NotIn, Exists, DoesNotExist, Gt, Lt |
| **OR logic** | Not supported | Supported (multiple nodeSelectorTerms) |
| **Soft constraints** | No | Yes (preferred) |
| **Hard constraints** | Yes (implicit) | Yes (required) |
| **Multiple values** | No | Yes (In/NotIn) |
| **Ease of use** | Very simple | More complex |
| **Use case** | Simple matching | Advanced scheduling |

### When to Use Which?

**Use Node Selector when:**
- Simple label matching is sufficient
- You want readable, concise specs
- All required labels are known and static

**Use Node Affinity when:**
- You need OR logic or multiple values
- You want soft preferences
- You need NOT or existence checks
- Complex scheduling requirements exist

---

## Converting Node Selector to Node Affinity

```yaml
# Node Selector version
spec:
  nodeSelector:
    disktype: ssd
    environment: production

# Equivalent Node Affinity version
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd
          - key: environment
            operator: In
            values:
            - production
```

---

## Advanced Patterns

### Pattern 1: High-Availability Across Zones

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ha-app
spec:
  replicas: 9
  selector:
    matchLabels:
      app: ha-app
  template:
    metadata:
      labels:
        app: ha-app
    spec:
      affinity:
        # Spread across zones (use with pod topology spread)
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 50
            preference:
              matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values:
                - us-east-1a
          - weight: 30
            preference:
              matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values:
                - us-east-1b
          - weight: 20
            preference:
              matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values:
                - us-east-1c
      containers:
      - name: app
        image: ha-app:latest
```

### Pattern 2: Dedicated Node Pool

```bash
# Label dedicated nodes
kubectl label node dedicated01 workload=dedicated
kubectl label node dedicated02 workload=dedicated

# Also taint them to prevent other Pods
kubectl taint node dedicated01 workload=dedicated:NoSchedule
kubectl taint node dedicated02 workload=dedicated:NoSchedule
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dedicated-pod
spec:
  # Node affinity: attract to dedicated nodes
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: workload
            operator: In
            values:
            - dedicated
  # Toleration: allow scheduling on tainted nodes
  tolerations:
  - key: "workload"
    operator: "Equal"
    value: "dedicated"
    effect: "NoSchedule"
  containers:
  - name: app
    image: dedicated-app:latest
```

### Pattern 3: Cost Optimization (Prefer Spot, Fallback to On-Demand)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: batch-processor
spec:
  replicas: 10
  selector:
    matchLabels:
      app: batch
  template:
    metadata:
      labels:
        app: batch
    spec:
      affinity:
        nodeAffinity:
          # PREFER spot instances (cheaper)
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            preference:
              matchExpressions:
              - key: instance-lifecycle
                operator: In
                values:
                - spot
      containers:
      - name: worker
        image: batch-worker:latest
```

### Pattern 4: Development vs Production Nodes

```bash
# Label nodes by environment
kubectl label node prod-node01 environment=production
kubectl label node prod-node02 environment=production
kubectl label node dev-node01 environment=development
```

```yaml
# Production workload
apiVersion: v1
kind: Pod
metadata:
  name: prod-app
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: environment
            operator: In
            values:
            - production
  containers:
  - name: app
    image: myapp:latest

---
# Development workload
apiVersion: v1
kind: Pod
metadata:
  name: dev-app
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: environment
            operator: In
            values:
            - development
  containers:
  - name: app
    image: myapp:dev
```

---

## Common Node Labels (Built-in)

Kubernetes automatically applies these labels to nodes:

```yaml
# Hostname
kubernetes.io/hostname: node01

# OS
kubernetes.io/os: linux  # or windows

# Architecture
kubernetes.io/arch: amd64  # or arm64

# Instance type (cloud providers)
node.kubernetes.io/instance-type: m5.xlarge

# Region (cloud providers)
topology.kubernetes.io/region: us-east-1

# Zone (cloud providers)
topology.kubernetes.io/zone: us-east-1a

# Beta labels (deprecated but still used)
beta.kubernetes.io/os: linux
beta.kubernetes.io/arch: amd64
beta.kubernetes.io/instance-type: m5.xlarge
failure-domain.beta.kubernetes.io/region: us-east-1
failure-domain.beta.kubernetes.io/zone: us-east-1a
```

---

## Troubleshooting

### Pod Stuck in Pending

```bash
# Check Pod events
kubectl describe pod <pod-name>

# Look for: "0/N nodes are available: N node(s) didn't match Pod's node affinity/selector"

# Check node labels
kubectl get nodes --show-labels

# Verify nodeSelector/affinity in Pod
kubectl get pod <pod-name> -o yaml | grep -A20 nodeSelector
kubectl get pod <pod-name> -o yaml | grep -A30 affinity
```

### No Nodes Match Affinity Rules

```bash
# List nodes with specific label
kubectl get nodes -l disktype=ssd

# Check if label exists on any node
kubectl get nodes --show-labels | grep disktype

# Add label to node if missing
kubectl label node node01 disktype=ssd
```

### Preferred Affinity Not Working as Expected

```bash
# Preferred affinity is soft - Pod may schedule elsewhere
# Check actual placement
kubectl get pod <pod-name> -o wide

# Check node labels of scheduled node
NODE=$(kubectl get pod <pod-name> -o jsonpath='{.spec.nodeName}')
kubectl get node $NODE --show-labels

# If you need guaranteed placement, use required affinity
```

---

## Best Practices

1. **Use descriptive labels**: Choose meaningful, consistent naming conventions
2. **Combine with taints**: Use affinity + taints for dedicated nodes
3. **Prefer soft constraints**: Use preferred when possible for flexibility
4. **Document node labels**: Maintain cluster documentation on label schema
5. **Test in dev**: Verify affinity rules before production deployment
6. **Use standard labels**: Leverage built-in Kubernetes labels when possible
7. **Avoid over-constraining**: Too many requirements can leave Pods unschedulable
8. **Consider pod affinity**: Combine with pod affinity/anti-affinity for co-location

---

## Exam Tips

1. **Know both methods**: Understand node selector and node affinity
2. **Conversion**: Can convert node selector to node affinity
3. **Required vs Preferred**: Understand hard vs soft constraints
4. **Operators**: Know In, NotIn, Exists, DoesNotExist
5. **nodeSelectorTerms**: Multiple terms = OR logic
6. **matchExpressions**: Multiple expressions in same term = AND logic
7. **Weights**: 1-100, higher = stronger preference
8. **Quick syntax**: Node selector is faster to write for simple cases
9. **Label nodes first**: `kubectl label node <node> <key>=<value>`
10. **Check with describe**: `kubectl describe node | grep -i labels`

---

## Quick Commands Reference

```bash
# Label nodes
kubectl label node node01 disktype=ssd
kubectl label node node01 environment=production gpu=nvidia

# View node labels
kubectl get nodes --show-labels
kubectl get node node01 --show-labels
kubectl describe node node01 | grep -i labels

# List nodes with specific label
kubectl get nodes -l disktype=ssd
kubectl get nodes -l environment=production

# Remove label
kubectl label node node01 disktype-

# Update label
kubectl label node node01 disktype=nvme --overwrite

# Show label columns
kubectl get nodes -L disktype,environment,gpu

# Create Pod with nodeSelector (imperative)
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
# Edit pod.yaml to add nodeSelector
kubectl apply -f pod.yaml

# Check Pod's node affinity
kubectl get pod <pod-name> -o yaml | grep -A30 affinity
kubectl describe pod <pod-name> | grep -A20 "Node-Selectors\|Node Affinity"

# Verify Pod placement
kubectl get pod <pod-name> -o wide
```

---

## Complete Example: Production Database

```bash
# Setup: Label database nodes
kubectl label node db-node01 workload=database disktype=ssd zone=us-east-1a
kubectl label node db-node02 workload=database disktype=ssd zone=us-east-1b

# Taint to prevent other workloads
kubectl taint node db-node01 workload=database:NoSchedule
kubectl taint node db-node02 workload=database:NoSchedule
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: postgres-primary
  labels:
    app: postgres
    role: primary
spec:
  affinity:
    nodeAffinity:
      # MUST have database workload and SSD
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: workload
            operator: In
            values:
            - database
          - key: disktype
            operator: In
            values:
            - ssd
      # PREFER zone us-east-1a
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
          - key: zone
            operator: In
            values:
            - us-east-1a
  # Tolerate database node taint
  tolerations:
  - key: "workload"
    operator: "Equal"
    value: "database"
    effect: "NoSchedule"
  containers:
  - name: postgres
    image: postgres:14
    env:
    - name: POSTGRES_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
    volumeMounts:
    - name: data
      mountPath: /var/lib/postgresql/data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: postgres-pvc
```

---

## Related Topics

- [kube_scheduler.md](kube_scheduler.md) – How scheduler evaluates node affinity
- [labels_selectors.md](labels_selectors.md) – Labels and selectors fundamentals
- [taints_tolerations.md](taints_tolerations.md) – Repelling Pods from nodes
- Pod Affinity/Anti-Affinity – Co-location and separation of Pods
- Topology Spread Constraints – Even distribution across topology domains

[← Back to CKA Notes](../README.md)
