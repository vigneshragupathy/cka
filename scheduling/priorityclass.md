# PriorityClass

[← Back to CKA Notes](../README.md)

## Overview

PriorityClass is a non-namespaced Kubernetes object that defines a mapping between a priority class name and the integer value of the priority. The higher the value, the higher the priority. PriorityClasses are used to control Pod scheduling and preemption, ensuring that critical workloads get scheduled before less important ones.

## Why PriorityClass?

- **Workload prioritization**: Ensure critical Pods are scheduled first
- **Resource competition**: Control which Pods get resources when cluster is full
- **Preemption**: Evict lower-priority Pods to make room for higher-priority ones
- **Guaranteed scheduling**: Critical services get scheduled even under resource pressure
- **Multi-tenancy**: Differentiate between production, staging, and development workloads
- **SLA compliance**: Meet service level agreements for critical applications

## Key Concepts

- **Priority value**: Integer from -2147483648 to 1000000000 (higher = more important)
- **System priorities**: Values above 1 billion reserved for system-critical Pods
- **Default priority**: Pods without priorityClassName get priority 0
- **Preemption**: Scheduler can evict lower-priority Pods to schedule higher-priority ones
- **Non-namespaced**: PriorityClass is cluster-wide resource

---

## How Priority Works

### Priority Resolution

1. **Pod creation**: Pod references a PriorityClass by name
2. **Priority assigned**: Scheduler extracts priority value from PriorityClass
3. **Queue ordering**: Pods sorted in scheduling queue by priority (high to low)
4. **Scheduling attempt**: Higher-priority Pods scheduled first
5. **Preemption trigger**: If no resources available, scheduler attempts preemption
6. **Lower-priority eviction**: Lower-priority Pods evicted to make room

### Preemption Process

```
┌─────────────────────────────────────────────────┐
│ 1. High-priority Pod pending (no resources)    │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│ 2. Scheduler identifies nodes with enough      │
│    resources if lower-priority Pods removed    │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│ 3. Scheduler selects victims (lower priority)  │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│ 4. Victims get graceful termination period     │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│ 5. High-priority Pod scheduled to node         │
└─────────────────────────────────────────────────┘
```

---

## Built-in PriorityClasses

Kubernetes comes with two built-in system PriorityClasses:

### 1. system-node-critical

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: system-node-critical
value: 2000001000
globalDefault: false
description: "Used for system critical pods that must run on the node."
```

**Use case**: Node-level critical components (kube-proxy, CNI plugins, kubelet add-ons)

### 2. system-cluster-critical

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: system-cluster-critical
value: 2000000000
globalDefault: false
description: "Used for cluster critical pods that must not be evicted."
```

**Use case**: Cluster-level critical components (DNS, metrics-server, control plane)

### View Built-in PriorityClasses

```bash
# List all PriorityClasses
kubectl get priorityclasses
kubectl get pc  # Short form

# Output:
# NAME                      VALUE        GLOBAL-DEFAULT   AGE
# system-cluster-critical   2000000000   false            10d
# system-node-critical      2000001000   false            10d

# Describe PriorityClass
kubectl describe priorityclass system-node-critical
```

---

## Creating PriorityClasses

### Basic PriorityClass

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000  # Priority value
globalDefault: false
description: "This priority class is for high-priority application pods."
```

```bash
# Create PriorityClass
kubectl apply -f priorityclass.yaml

# Verify creation
kubectl get priorityclass high-priority
```

### PriorityClass with Preemption Disabled

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority-no-preemption
value: 1000000
globalDefault: false
preemptionPolicy: Never  # Disable preemption
description: "High priority but will not preempt other pods."
```

**Preemption policies:**
- `PreemptLowerPriority` (default): Can preempt lower-priority Pods
- `Never`: Cannot preempt other Pods

### Global Default PriorityClass

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: default-priority
value: 100
globalDefault: true  # Applied to Pods without priorityClassName
description: "Default priority for all pods without a priority class."
```

**Note**: Only one PriorityClass can have `globalDefault: true`

---

## Using PriorityClass in Pods

### Pod with PriorityClass

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: critical-app
spec:
  priorityClassName: high-priority  # Reference PriorityClass
  containers:
  - name: app
    image: myapp:latest
    resources:
      requests:
        memory: "256Mi"
        cpu: "500m"
```

### Deployment with PriorityClass

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: production-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: production
  template:
    metadata:
      labels:
        app: production
    spec:
      priorityClassName: high-priority
      containers:
      - name: app
        image: production-app:latest
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
```

### StatefulSet with PriorityClass

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: database
spec:
  serviceName: database
  replicas: 3
  selector:
    matchLabels:
      app: database
  template:
    metadata:
      labels:
        app: database
    spec:
      priorityClassName: system-cluster-critical
      containers:
      - name: postgres
        image: postgres:14
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
```

---

## Priority Class Hierarchy

### Recommended Priority Scheme

```yaml
# System critical (2000000000+)
# Reserved for Kubernetes system components

---
# Production critical (1000000)
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: production-critical
value: 1000000
globalDefault: false
description: "Critical production workloads"

---
# Production high (100000)
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: production-high
value: 100000
globalDefault: false
description: "High priority production workloads"

---
# Production medium (10000)
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: production-medium
value: 10000
globalDefault: false
description: "Medium priority production workloads"

---
# Production low (1000)
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: production-low
value: 1000
globalDefault: false
description: "Low priority production workloads"

---
# Staging (500)
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: staging
value: 500
globalDefault: false
description: "Staging environment workloads"

---
# Development (100)
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: development
value: 100
globalDefault: true  # Default for all Pods
description: "Development environment workloads"

---
# Batch jobs (-100)
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: batch-jobs
value: -100
globalDefault: false
description: "Low priority batch processing jobs"
```

---

## Practical Examples

### Example 1: E-commerce Application

```yaml
# PriorityClass definitions
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: payment-critical
value: 1000000
description: "Payment processing - highest priority"

---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: checkout-high
value: 100000
description: "Checkout service - high priority"

---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: catalog-medium
value: 10000
description: "Product catalog - medium priority"

---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: analytics-low
value: 1000
description: "Analytics - low priority"

---
# Payment service (critical)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
spec:
  replicas: 5
  selector:
    matchLabels:
      app: payment
  template:
    metadata:
      labels:
        app: payment
    spec:
      priorityClassName: payment-critical
      containers:
      - name: payment
        image: payment:latest
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"

---
# Checkout service (high)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: checkout
  template:
    metadata:
      labels:
        app: checkout
    spec:
      priorityClassName: checkout-high
      containers:
      - name: checkout
        image: checkout:latest

---
# Catalog service (medium)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalog-service
spec:
  replicas: 2
  selector:
    matchLabels:
      app: catalog
  template:
    metadata:
      labels:
        app: catalog
    spec:
      priorityClassName: catalog-medium
      containers:
      - name: catalog
        image: catalog:latest

---
# Analytics (low - can be preempted)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: analytics-service
spec:
  replicas: 1
  selector:
    matchLabels:
      app: analytics
  template:
    metadata:
      labels:
        app: analytics
    spec:
      priorityClassName: analytics-low
      containers:
      - name: analytics
        image: analytics:latest
```

### Example 2: Multi-Tenant Cluster

```yaml
# Tenant A - Paid premium tier
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: tenant-a-premium
value: 500000
description: "Tenant A - Premium tier with guaranteed resources"

---
# Tenant B - Paid standard tier
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: tenant-b-standard
value: 250000
description: "Tenant B - Standard tier"

---
# Tenant C - Free tier
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: tenant-c-free
value: 10000
description: "Tenant C - Free tier, may be preempted"
```

### Example 3: Batch Processing

```yaml
# Interactive workloads (high priority)
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: interactive
value: 100000
description: "Interactive user-facing workloads"

---
# Batch processing (low priority)
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: batch-processing
value: -1000
preemptionPolicy: Never  # Won't preempt others
description: "Batch jobs that can be interrupted"

---
# Batch job with low priority
apiVersion: batch/v1
kind: Job
metadata:
  name: data-processing
spec:
  template:
    spec:
      priorityClassName: batch-processing
      restartPolicy: OnFailure
      containers:
      - name: processor
        image: data-processor:latest
        resources:
          requests:
            memory: "4Gi"
            cpu: "2000m"
```

### Example 4: Database with High Priority

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: database-critical
value: 900000
preemptionPolicy: PreemptLowerPriority
description: "Database pods - critical, can preempt lower priority"

---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres-cluster
spec:
  serviceName: postgres
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      priorityClassName: database-critical
      containers:
      - name: postgres
        image: postgres:14
        env:
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 50Gi
```

### Example 5: CI/CD Pipeline

```yaml
# Production deployments (high)
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: cicd-production
value: 50000
description: "Production deployment jobs"

---
# Test runs (low)
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: cicd-test
value: 5000
description: "Test and build jobs"

---
# Production deployment job
apiVersion: batch/v1
kind: Job
metadata:
  name: deploy-production
spec:
  template:
    spec:
      priorityClassName: cicd-production
      restartPolicy: Never
      containers:
      - name: deployer
        image: kubectl:latest
        command: ["kubectl", "apply", "-f", "production.yaml"]

---
# Test job (can be preempted)
apiVersion: batch/v1
kind: Job
metadata:
  name: run-tests
spec:
  template:
    spec:
      priorityClassName: cicd-test
      restartPolicy: Never
      containers:
      - name: test-runner
        image: test-runner:latest
        command: ["pytest", "-v"]
```

---

## Preemption Behavior

### When Preemption Occurs

Preemption happens when:
1. Higher-priority Pod cannot be scheduled (no resources)
2. Scheduler finds node(s) where removing lower-priority Pods would make room
3. `preemptionPolicy` is `PreemptLowerPriority` (default)
4. Lower-priority Pod doesn't have `preemptionPolicy: Never`

### Preemption Example

```yaml
# High priority - will preempt
apiVersion: v1
kind: Pod
metadata:
  name: high-priority-pod
spec:
  priorityClassName: high-priority  # value: 1000000
  containers:
  - name: app
    image: myapp:latest
    resources:
      requests:
        memory: "512Mi"
        cpu: "500m"

---
# Low priority - can be preempted
apiVersion: v1
kind: Pod
metadata:
  name: low-priority-pod
spec:
  priorityClassName: low-priority  # value: 1000
  containers:
  - name: app
    image: myapp:latest
    resources:
      requests:
        memory: "512Mi"
        cpu: "500m"
```

**Scenario:**
1. Cluster full, `low-priority-pod` running
2. `high-priority-pod` created but cannot schedule
3. Scheduler preempts `low-priority-pod`
4. `low-priority-pod` gets graceful termination period
5. `high-priority-pod` scheduled to freed node

### Prevent Preemption

```yaml
# Cannot be preempted (protected)
apiVersion: v1
kind: Pod
metadata:
  name: protected-pod
spec:
  priorityClassName: medium-priority-no-preempt
  containers:
  - name: app
    image: important-app:latest
```

```yaml
# PriorityClass that won't preempt others
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: medium-priority-no-preempt
value: 50000
preemptionPolicy: Never  # Won't cause preemption
description: "Medium priority but won't preempt lower priority pods"
```

---

## Viewing Pod Priority

### Check Pod Priority

```bash
# View Pod's priority class
kubectl get pod <pod-name> -o jsonpath='{.spec.priorityClassName}'

# View Pod's priority value
kubectl get pod <pod-name> -o jsonpath='{.spec.priority}'

# Describe Pod (shows priority)
kubectl describe pod <pod-name> | grep Priority

# Output:
# Priority:             1000000
# Priority Class Name:  high-priority
```

### List Pods by Priority

```bash
# Get all Pods with priority values
kubectl get pods -A -o custom-columns=\
NAME:.metadata.name,\
NAMESPACE:.metadata.namespace,\
PRIORITY:.spec.priority,\
PRIORITY_CLASS:.spec.priorityClassName

# Sort by priority (highest first)
kubectl get pods -A -o json | \
  jq -r '.items | sort_by(.spec.priority) | reverse | 
  .[] | [.metadata.name, .metadata.namespace, .spec.priority, .spec.priorityClassName] | 
  @tsv'
```

---

## Managing PriorityClasses

### List PriorityClasses

```bash
# List all PriorityClasses
kubectl get priorityclasses
kubectl get pc

# Show with values
kubectl get pc -o custom-columns=\
NAME:.metadata.name,\
VALUE:.value,\
GLOBAL-DEFAULT:.globalDefault,\
PREEMPTION:.preemptionPolicy

# Describe PriorityClass
kubectl describe pc <priorityclass-name>
```

### Update PriorityClass

```bash
# Edit PriorityClass
kubectl edit priorityclass <name>

# Note: Cannot change 'value' after creation
# Must delete and recreate to change value
```

### Delete PriorityClass

```bash
# Delete PriorityClass
kubectl delete priorityclass <name>

# Note: Cannot delete if Pods are using it
# Delete or update Pods first
```

---

## PriorityClass with PodDisruptionBudget

Combine priority with PDB for better control:

```yaml
# High priority PriorityClass
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: critical-service
value: 1000000
description: "Critical service with PDB protection"

---
# Deployment with priority
apiVersion: apps/v1
kind: Deployment
metadata:
  name: critical-app
spec:
  replicas: 5
  selector:
    matchLabels:
      app: critical
  template:
    metadata:
      labels:
        app: critical
    spec:
      priorityClassName: critical-service
      containers:
      - name: app
        image: critical-app:latest

---
# PodDisruptionBudget
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: critical-app-pdb
spec:
  minAvailable: 3
  selector:
    matchLabels:
      app: critical
```

---

## Troubleshooting

### Pod Stuck in Pending (Low Priority)

```bash
# Check Pod events
kubectl describe pod <pod-name>

# Look for:
# "Preemption: 0/3 nodes are available: 3 Insufficient cpu."

# Check priority
kubectl get pod <pod-name> -o jsonpath='{.spec.priority}'

# Solutions:
# 1. Increase Pod's priority
# 2. Add more nodes
# 3. Reduce resource requests
# 4. Scale down lower-priority workloads
```

### PriorityClass Not Found

```bash
# Error: "priorityclass.scheduling.k8s.io 'xyz' not found"

# List available PriorityClasses
kubectl get priorityclasses

# Create missing PriorityClass
kubectl apply -f priorityclass.yaml

# Update Pod to use existing PriorityClass
kubectl edit pod <pod-name>
```

### Unwanted Preemption

```bash
# Check preemption events
kubectl get events --sort-by='.lastTimestamp' | grep Preempt

# Check which Pods were preempted
kubectl get events --field-selector reason=Preempted

# Solutions:
# 1. Increase priority of preempted Pods
# 2. Set preemptionPolicy: Never
# 3. Add more cluster capacity
# 4. Use PodDisruptionBudgets
```

### Cannot Change PriorityClass Value

```bash
# Error: "Forbidden: may not be changed"

# PriorityClass value is immutable
# Solution: Delete and recreate

kubectl delete priorityclass <name>
kubectl apply -f new-priorityclass.yaml

# Update Pods to trigger recreation
kubectl rollout restart deployment <deployment-name>
```

---

## Best Practices

1. **Define clear hierarchy**: Create logical priority tiers for your organization
2. **Use sparingly**: Don't create too many priority levels (5-10 is enough)
3. **Document well**: Add clear descriptions to PriorityClasses
4. **Reserve system priorities**: Don't use values > 1 billion for user workloads
5. **Set global default**: Define reasonable default priority for unprioritized Pods
6. **Consider preemption impact**: Use `preemptionPolicy: Never` for workloads that shouldn't disrupt others
7. **Combine with QoS**: Use with resource requests/limits for best results
8. **Monitor preemption**: Watch for excessive preemption events
9. **Test thoroughly**: Validate priority behavior in non-production first
10. **Use with PDB**: Combine with PodDisruptionBudgets for critical services

---

## Exam Tips

1. **Non-namespaced**: PriorityClass is cluster-wide resource
2. **Higher value = higher priority**: Remember the scale
3. **Default is 0**: Pods without priorityClassName get priority 0
4. **System reserved**: Values above 1 billion reserved for system components
5. **Immutable value**: Cannot change priority value after creation
6. **Reference by name**: Pods use `priorityClassName` field
7. **Preemption enabled by default**: `preemptionPolicy: PreemptLowerPriority`
8. **One global default**: Only one PriorityClass can have `globalDefault: true`
9. **Built-in classes**: `system-node-critical` and `system-cluster-critical`
10. **Check with describe**: `kubectl describe pod` shows priority information

---

## Quick Commands Reference

```bash
# List PriorityClasses
kubectl get priorityclasses
kubectl get pc

# Describe PriorityClass
kubectl describe priorityclass <name>

# Create PriorityClass
kubectl apply -f priorityclass.yaml

# Delete PriorityClass
kubectl delete priorityclass <name>

# Check Pod's priority
kubectl get pod <pod-name> -o jsonpath='{.spec.priority}'
kubectl get pod <pod-name> -o jsonpath='{.spec.priorityClassName}'

# View Pod priority in describe
kubectl describe pod <pod-name> | grep Priority

# List Pods with priorities
kubectl get pods -A -o custom-columns=NAME:.metadata.name,PRIORITY:.spec.priority,CLASS:.spec.priorityClassName

# Check preemption events
kubectl get events --field-selector reason=Preempted
kubectl get events | grep -i preempt

# Edit PriorityClass
kubectl edit priorityclass <name>
```

---

## Complete Example: Production Setup

```bash
# Create priority hierarchy
cat <<EOF | kubectl apply -f -
# Critical production
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: production-critical
value: 1000000
globalDefault: false
description: "Critical production workloads - databases, payment systems"
---
# High production
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: production-high
value: 100000
globalDefault: false
description: "High priority production workloads"
---
# Medium production
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: production-medium
value: 10000
globalDefault: false
description: "Medium priority production workloads"
---
# Low priority / batch
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: batch-low
value: 1000
globalDefault: true
description: "Low priority batch jobs and default workloads"
EOF

# Verify creation
kubectl get priorityclasses

# Deploy critical database
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      priorityClassName: production-critical
      containers:
      - name: postgres
        image: postgres:14
        resources:
          requests:
            memory: "2Gi"
            cpu: "1"
          limits:
            memory: "4Gi"
            cpu: "2"
EOF

# Deploy standard application
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 5
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      priorityClassName: production-high
      containers:
      - name: nginx
        image: nginx:latest
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
EOF

# Check priorities
kubectl get pods -o custom-columns=\
NAME:.metadata.name,\
PRIORITY:.spec.priority,\
CLASS:.spec.priorityClassName

# Monitor for preemption
kubectl get events --watch | grep -i preempt
```

---

## Related Topics

- [kube_scheduler.md](kube_scheduler.md) – How scheduler uses priority for Pod placement
- [resource_requirements.md](resource_requirements.md) – QoS classes and resource management
- Pod Disruption Budgets – Preventing disruption of critical workloads
- Resource Quotas – Limiting resource consumption per namespace
- Node Affinity – Controlling Pod placement on nodes

[← Back to CKA Notes](../README.md)
