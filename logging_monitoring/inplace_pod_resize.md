# In-Place Pod Resize

[← Back to CKA Notes](../README.md)

## Overview

In-place Pod resize (also known as Pod Vertical Scaling) is a Kubernetes feature that allows you to resize CPU and memory resources for running containers **without restarting the Pod**. This feature became beta in Kubernetes 1.27 and provides a non-disruptive way to adjust resource allocations.

## Why In-Place Resize?

- **No Pod restarts**: Update resources without downtime
- **Faster scaling**: Immediate resource adjustments
- **Preserve Pod state**: No need to recreate Pods
- **Better for stateful workloads**: Databases, caches don't lose state
- **Reduced disruption**: No IP address changes, no volume remounts
- **Fine-tune resources**: Adjust allocations based on actual usage
- **Alternative to VPA**: More control over resize timing and behavior

---

## Feature Status

| Kubernetes Version | Status | Feature Gate |
|-------------------|--------|--------------|
| 1.27+ | **Beta** (enabled by default) | `InPlacePodVerticalScaling` |
| 1.25-1.26 | Alpha | `InPlacePodVerticalScaling=true` |
| < 1.25 | Not available | - |

**Enabling the feature** (if disabled):
```bash
# For kube-apiserver, kubelet, kube-scheduler
--feature-gates=InPlacePodVerticalScaling=true
```

---

## How It Works

```
┌─────────────────────────────────────────────────────┐
│          In-Place Resize Process                    │
│                                                     │
│  1. User updates Pod spec (requests/limits)        │
│  2. API server validates the change                │
│  3. Scheduler checks node capacity                 │
│  4. Kubelet resizes container:                     │
│     a. For CPU: Update cgroup limits immediately   │
│     b. For Memory: May require container restart   │
│  5. Container runtime applies new limits           │
│  6. Pod status updated with new allocations        │
│                                                     │
└─────────────────────────────────────────────────────┘

Resource Resize Behavior:
┌──────────────────────────────────────────────────┐
│ Resource │ Restart Required? │ Notes            │
│──────────│───────────────────│──────────────────│
│ CPU      │ No                │ Instant update   │
│ Memory   │ Maybe*            │ Depends on size  │
└──────────────────────────────────────────────────┘

* Memory resize without restart only if:
  - Increase is within allocatable limits
  - Container runtime supports it
  - No memory overcommit issues
```

---

## Resize Policies

Kubernetes supports two resize policies for containers:

### 1. **NotRequired** (Default)
Container doesn't need to restart when resources change.

```yaml
spec:
  containers:
  - name: app
    resizePolicy:
    - resourceName: cpu
      restartPolicy: NotRequired  # No restart needed
    - resourceName: memory
      restartPolicy: NotRequired  # No restart needed
```

**Use case**: 
- Applications that can handle resource changes
- CPU adjustments (always safe)
- Memory increases (usually safe)

### 2. **RestartContainer**
Container must restart when resources change.

```yaml
spec:
  containers:
  - name: app
    resizePolicy:
    - resourceName: cpu
      restartPolicy: RestartContainer  # Force restart
    - resourceName: memory
      restartPolicy: RestartContainer  # Force restart
```

**Use case**:
- Applications that need reinitialization with new resources
- Memory decreases (often safer with restart)
- Applications with internal resource caching

---

## Basic Example

### Step 1: Create Pod with Resize Policy

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
spec:
  containers:
  - name: nginx
    image: nginx:latest
    resources:
      requests:
        cpu: "100m"
        memory: "128Mi"
      limits:
        cpu: "200m"
        memory: "256Mi"
    # Resize policy (optional, defaults to NotRequired)
    resizePolicy:
    - resourceName: cpu
      restartPolicy: NotRequired
    - resourceName: memory
      restartPolicy: NotRequired
```

### Step 2: Resize the Pod

```bash
# Apply the Pod
kubectl apply -f webapp.yaml

# Check current resources
kubectl get pod webapp -o jsonpath='{.spec.containers[0].resources}'

# Method 1: Patch the Pod
kubectl patch pod webapp --patch '
spec:
  containers:
  - name: nginx
    resources:
      requests:
        cpu: "200m"
        memory: "256Mi"
      limits:
        cpu: "400m"
        memory: "512Mi"
'

# Method 2: Edit directly
kubectl edit pod webapp
# Update resources in the editor

# Method 3: Apply updated YAML
# Update webapp.yaml with new resources
kubectl apply -f webapp.yaml
```

### Step 3: Monitor Resize Status

```bash
# Check Pod status
kubectl get pod webapp -o yaml | grep -A 20 status

# Watch resize status
kubectl get pod webapp --watch

# Check resize conditions
kubectl describe pod webapp
```

---

## Pod Resize Status

After requesting a resize, the Pod goes through different states:

### Resize Status Fields

```yaml
status:
  resize: InProgress | Proposed | Infeasible | Deferred
  
  # Current allocated resources
  allocatedResources:
    cpu: "200m"
    memory: "256Mi"
  
  # Container statuses
  containerStatuses:
  - name: nginx
    resources:
      requests:
        cpu: "200m"
        memory: "256Mi"
      limits:
        cpu: "400m"
        memory: "512Mi"
```

### Resize States

| State | Meaning | Next Step |
|-------|---------|-----------|
| **Proposed** | Resize requested, waiting for scheduler | Wait for node capacity check |
| **InProgress** | Kubelet is resizing container | Wait for completion |
| **Deferred** | Not enough node resources currently | Will retry when resources available |
| **Infeasible** | Cannot resize (exceeds node capacity) | Reduce resource request or add nodes |
| *(no resize field)* | Resize complete | Resources updated successfully |

---

## Resize Conditions

Check Pod conditions for resize details:

```bash
kubectl describe pod webapp
```

**Conditions**:
```yaml
Conditions:
  Type                      Status
  ----                      ------
  PodScheduled              True
  Initialized               True
  ContainersReady           True
  Ready                     True
  # Resize-specific conditions
  ResourceResizeInProgress  True/False
```

---

## Practical Examples

### Example 1: Deployment with In-Place Resize

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: app
        image: nginx:latest
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "200m"
            memory: "256Mi"
        resizePolicy:
        - resourceName: cpu
          restartPolicy: NotRequired  # CPU resize without restart
        - resourceName: memory
          restartPolicy: NotRequired  # Memory resize without restart
```

```bash
# Deploy
kubectl apply -f webapp.yaml

# Wait for Pods to run
kubectl wait --for=condition=ready pod -l app=webapp

# Resize all Pods in Deployment
kubectl patch deployment webapp --patch '
spec:
  template:
    spec:
      containers:
      - name: app
        resources:
          requests:
            cpu: "200m"
            memory: "256Mi"
          limits:
            cpu: "400m"
            memory: "512Mi"
'

# Watch Pods being resized (no recreation!)
kubectl get pods -l app=webapp -w

# Verify new resources
kubectl get pods -l app=webapp -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.containerStatuses[0].resources}{"\n"}{end}'
```

### Example 2: StatefulSet with In-Place Resize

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
      containers:
      - name: postgres
        image: postgres:14
        resources:
          requests:
            cpu: "500m"
            memory: "1Gi"
          limits:
            cpu: "1000m"
            memory: "2Gi"
        resizePolicy:
        - resourceName: cpu
          restartPolicy: NotRequired
        - resourceName: memory
          restartPolicy: NotRequired  # Try without restart
        env:
        - name: POSTGRES_PASSWORD
          value: "password"
```

```bash
# Deploy StatefulSet
kubectl apply -f database.yaml

# Resize without recreating Pods (no data loss!)
kubectl patch statefulset database --patch '
spec:
  template:
    spec:
      containers:
      - name: postgres
        resources:
          requests:
            cpu: "1000m"
            memory: "2Gi"
          limits:
            cpu: "2000m"
            memory: "4Gi"
'

# Monitor resize status
kubectl get pods -l app=database -o custom-columns=\
NAME:.metadata.name,\
RESIZE:.status.resize,\
CPU-REQ:.status.containerStatuses[0].resources.requests.cpu,\
MEM-REQ:.status.containerStatuses[0].resources.requests.memory

# Check if any Pod restarted
kubectl get pods -l app=database -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.containerStatuses[0].restartCount}{"\n"}{end}'
```

### Example 3: Different Policies for CPU and Memory

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mixed-policy
spec:
  containers:
  - name: app
    image: myapp:latest
    resources:
      requests:
        cpu: "100m"
        memory: "256Mi"
      limits:
        cpu: "500m"
        memory: "512Mi"
    resizePolicy:
    - resourceName: cpu
      restartPolicy: NotRequired  # CPU resize without restart
    - resourceName: memory
      restartPolicy: RestartContainer  # Memory resize WITH restart
```

```bash
# Apply Pod
kubectl apply -f mixed-policy.yaml

# Increase CPU (no restart)
kubectl patch pod mixed-policy --patch '
spec:
  containers:
  - name: app
    resources:
      requests:
        cpu: "200m"
'

# Check - Pod NOT restarted
kubectl get pod mixed-policy -o jsonpath='{.status.containerStatuses[0].restartCount}'
# Output: 0

# Increase Memory (restart required per policy)
kubectl patch pod mixed-policy --patch '
spec:
  containers:
  - name: app
    resources:
      requests:
        memory: "512Mi"
'

# Check - Pod restarted
kubectl get pod mixed-policy -o jsonpath='{.status.containerStatuses[0].restartCount}'
# Output: 1
```

### Example 4: Handling Infeasible Resize

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-limits
spec:
  containers:
  - name: app
    image: nginx:latest
    resources:
      requests:
        cpu: "100m"
        memory: "128Mi"
      limits:
        cpu: "200m"
        memory: "256Mi"
    resizePolicy:
    - resourceName: cpu
      restartPolicy: NotRequired
    - resourceName: memory
      restartPolicy: NotRequired
```

```bash
# Apply Pod
kubectl apply -f test-limits.yaml

# Try to resize beyond node capacity
kubectl patch pod test-limits --patch '
spec:
  containers:
  - name: app
    resources:
      requests:
        cpu: "100"      # Request 100 CPUs (likely exceeds node)
        memory: "1Ti"   # Request 1 TiB (likely exceeds node)
'

# Check resize status
kubectl get pod test-limits -o jsonpath='{.status.resize}'
# Output: Infeasible

# View details
kubectl describe pod test-limits

# Events will show:
# Warning  FailedResize  Pod resize is infeasible: insufficient cpu, memory
```

---

## Resize vs Traditional Update

### Traditional Update (Pod Recreation)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  template:
    spec:
      containers:
      - name: app
        resources:
          requests:
            cpu: "100m"
```

**Update process**:
1. Update Deployment
2. Controller creates new ReplicaSet
3. New Pods created with new resources
4. Old Pods terminated
5. **Result**: Pod recreation, downtime, IP changes, volume remounts

### In-Place Resize

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  template:
    spec:
      containers:
      - name: app
        resources:
          requests:
            cpu: "100m"
        resizePolicy:
        - resourceName: cpu
          restartPolicy: NotRequired
```

**Update process**:
1. Update Deployment
2. Controller patches existing Pods
3. Kubelet resizes containers in-place
4. **Result**: No Pod recreation, no downtime, same IP, same volumes

---

## Monitoring Resize

### Check Resize Status

```bash
# View resize status
kubectl get pod webapp -o jsonpath='{.status.resize}'

# View allocated resources
kubectl get pod webapp -o jsonpath='{.status.allocatedResources}'

# View container resources
kubectl get pod webapp -o jsonpath='{.status.containerStatuses[0].resources}'

# Full status
kubectl get pod webapp -o yaml | grep -A 30 status
```

### Watch Resize Progress

```bash
# Watch Pod status
kubectl get pod webapp --watch

# Watch with custom columns
kubectl get pods -w -o custom-columns=\
NAME:.metadata.name,\
RESIZE:.status.resize,\
CPU:.status.containerStatuses[0].resources.requests.cpu,\
MEMORY:.status.containerStatuses[0].resources.requests.memory

# Monitor events
kubectl get events --field-selector involvedObject.name=webapp -w
```

### Verify Resize Completion

```bash
# Check if resize field is absent (meaning complete)
kubectl get pod webapp -o jsonpath='{.status.resize}'
# Empty output = resize complete

# Compare spec vs status resources
echo "Spec requests:"
kubectl get pod webapp -o jsonpath='{.spec.containers[0].resources.requests}'
echo -e "\nStatus allocated:"
kubectl get pod webapp -o jsonpath='{.status.allocatedResources}'

# They should match when resize is complete
```

---

## Limitations and Constraints

### 1. **Container Runtime Support**

Not all runtimes support in-place resize:

| Runtime | CPU Resize | Memory Resize |
|---------|------------|---------------|
| containerd 1.6.9+ | ✅ Yes | ✅ Yes |
| CRI-O 1.25+ | ✅ Yes | ✅ Yes |
| Docker | ❌ No | ❌ No |

```bash
# Check container runtime
kubectl get nodes -o wide

# Check runtime version
kubectl get node <node-name> -o jsonpath='{.status.nodeInfo.containerRuntimeVersion}'
```

### 2. **Node Capacity**

Resize cannot exceed node allocatable resources:

```bash
# Check node capacity
kubectl describe node <node-name> | grep -A 10 Allocatable

# Example output:
# Allocatable:
#   cpu:                8
#   memory:             32Gi
#   pods:               110
```

### 3. **ResourceQuota and LimitRange**

Resize must respect namespace quotas:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: default
spec:
  hard:
    requests.cpu: "10"
    requests.memory: "20Gi"
    limits.cpu: "20"
    limits.memory: "40Gi"
```

If resize would exceed quota, it will be rejected.

### 4. **QoS Class Changes**

Resize may change Pod QoS class:

```
Guaranteed → Burstable → BestEffort
(or reverse)
```

This can affect scheduling and eviction behavior.

### 5. **Not Supported for Init Containers**

Currently, in-place resize only works for regular containers, not init containers.

---

## Troubleshooting

### Problem 1: Resize Stuck in "Proposed"

```bash
# Check resize status
kubectl get pod webapp -o jsonpath='{.status.resize}'
# Output: Proposed

# Check node resources
kubectl describe node <node-name> | grep -A 5 Allocated

# Possible causes:
# 1. Insufficient node resources
# 2. ResourceQuota exceeded
# 3. Node not ready

# Solution: Add node capacity or reduce resource request
```

### Problem 2: Resize Shows "Infeasible"

```bash
# Check what's infeasible
kubectl describe pod webapp

# Events show:
# Warning  FailedResize  insufficient cpu

# Check node capacity
kubectl describe node <node-name> | grep Allocatable

# Solutions:
# 1. Reduce resource request
# 2. Add more nodes
# 3. Free up resources on existing nodes
```

### Problem 3: Memory Resize Requires Restart

```bash
# Check restart count before resize
kubectl get pod webapp -o jsonpath='{.status.containerStatuses[0].restartCount}'

# Perform resize
kubectl patch pod webapp --patch '...'

# Check restart count after
kubectl get pod webapp -o jsonpath='{.status.containerStatuses[0].restartCount}'

# If restart count increased, container was restarted

# Causes:
# 1. Memory decrease
# 2. Container runtime limitation
# 3. resizePolicy set to RestartContainer

# To avoid restart:
# - Only increase memory
# - Use resizePolicy: NotRequired
# - Ensure runtime supports no-restart memory resize
```

### Problem 4: Feature Not Working

```bash
# Check if feature gate is enabled
kubectl get --raw /metrics | grep InPlacePodVerticalScaling

# Check API server version
kubectl version

# Verify kubelet version
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.nodeInfo.kubeletVersion}{"\n"}{end}'

# Check if CRD exists (should not - in-place resize uses core API)
# If feature not available:
# 1. Upgrade to K8s 1.27+
# 2. Enable feature gate if < 1.27
# 3. Update container runtime
```

### Problem 5: Resize Rejected

```bash
# Check API server logs
kubectl logs -n kube-system kube-apiserver-<node>

# Common rejection reasons:
# 1. Invalid resource values
# 2. ResourceQuota exceeded
# 3. LimitRange violations
# 4. Feature gate not enabled

# Check validation errors
kubectl patch pod webapp --patch '...' --dry-run=server
```

---

## Best Practices

1. **Use appropriate resize policies**: Choose `NotRequired` for CPU, consider `RestartContainer` for large memory decreases
2. **Start with small changes**: Test resize behavior before large adjustments
3. **Monitor resize status**: Watch for `Proposed`, `InProgress`, `Deferred`, or `Infeasible` states
4. **Set resource limits**: Prevent excessive resource allocation
5. **Use with StatefulSets**: Avoid Pod recreation for stateful workloads
6. **Check node capacity**: Ensure nodes can accommodate resize
7. **Respect Pod Disruption Budgets**: Even though Pods don't restart, budget policies may apply
8. **Test in non-production**: Validate resize behavior before production use
9. **Combine with monitoring**: Use metrics to determine appropriate resource sizes
10. **Document resize policies**: Make it clear why certain policies are chosen

---

## In-Place Resize vs VPA

| Feature | In-Place Resize | VPA |
|---------|----------------|-----|
| **Control** | Manual | Automatic |
| **Timing** | On-demand | Continuous |
| **Recommendations** | No | Yes (Target, Lower/Upper Bound) |
| **Pod recreation** | No (usually) | Yes (Auto mode) |
| **Complexity** | Simple | More complex |
| **Use case** | Immediate adjustment | Long-term optimization |
| **Requires VPA install** | No | Yes |
| **K8s version** | 1.27+ (beta) | All (external component) |

**Can they work together?**

Yes! VPA can use in-place resize:

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: myapp-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  updatePolicy:
    updateMode: "InPlace"  # Use in-place resize (VPA 1.0+)
  resourcePolicy:
    containerPolicies:
    - containerName: app
      mode: "Auto"
```

Note: VPA `InPlace` mode requires VPA 1.0+ and Kubernetes 1.27+.

---

## Exam Tips

1. **In-place resize is BETA in 1.27+**: Enabled by default
2. **No Pod restart for CPU**: CPU can always resize without restart
3. **Memory may require restart**: Depends on size and runtime
4. **Resize policies**: `NotRequired` vs `RestartContainer`
5. **Resize states**: `Proposed`, `InProgress`, `Deferred`, `Infeasible`
6. **Check with kubectl patch**: Use `kubectl patch pod` to resize
7. **Status field**: Check `.status.resize` and `.status.allocatedResources`
8. **Container runtime matters**: containerd/CRI-O support, Docker doesn't
9. **Node capacity limits**: Cannot exceed node allocatable resources
10. **Not for init containers**: Only regular containers support in-place resize

---

## Quick Commands Reference

```bash
# Check if feature is available (K8s 1.27+)
kubectl version

# Create Pod with resize policy
kubectl apply -f pod-with-resize.yaml

# Resize Pod CPU
kubectl patch pod webapp --patch '
spec:
  containers:
  - name: nginx
    resources:
      requests:
        cpu: "200m"
'

# Resize Pod memory
kubectl patch pod webapp --patch '
spec:
  containers:
  - name: nginx
    resources:
      requests:
        memory: "512Mi"
'

# Check resize status
kubectl get pod webapp -o jsonpath='{.status.resize}'

# View allocated resources
kubectl get pod webapp -o jsonpath='{.status.allocatedResources}'

# Check container resources
kubectl get pod webapp -o jsonpath='{.status.containerStatuses[0].resources}'

# Monitor resize progress
kubectl get pod webapp --watch

# Check restart count (to see if container restarted)
kubectl get pod webapp -o jsonpath='{.status.containerStatuses[0].restartCount}'

# Describe Pod for events
kubectl describe pod webapp

# Resize Deployment (all Pods)
kubectl patch deployment webapp --patch '
spec:
  template:
    spec:
      containers:
      - name: app
        resources:
          requests:
            cpu: "300m"
            memory: "512Mi"
'

# Check node capacity
kubectl describe node <node-name> | grep -A 10 Allocatable
```

---

## Complete Example: Production Deployment with In-Place Resize

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: production-api
  labels:
    app: production-api
spec:
  replicas: 5
  selector:
    matchLabels:
      app: production-api
  template:
    metadata:
      labels:
        app: production-api
    spec:
      containers:
      - name: api
        image: production-api:v1.0.0
        ports:
        - containerPort: 8080
        
        # Initial resource allocation
        resources:
          requests:
            cpu: "500m"
            memory: "512Mi"
          limits:
            cpu: "1000m"
            memory: "1Gi"
        
        # Resize policies
        resizePolicy:
        - resourceName: cpu
          restartPolicy: NotRequired  # CPU resize without restart
        - resourceName: memory
          restartPolicy: NotRequired  # Try memory resize without restart
        
        # Health checks
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: production-api
spec:
  selector:
    app: production-api
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
---
# Optional: ResourceQuota to prevent excessive resize
apiVersion: v1
kind: ResourceQuota
metadata:
  name: api-quota
spec:
  hard:
    requests.cpu: "20"
    requests.memory: "40Gi"
    limits.cpu: "40"
    limits.memory: "80Gi"
---
# Optional: Pod Disruption Budget
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: production-api-pdb
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: production-api
```

**Usage scenario**:

```bash
# Deploy
kubectl apply -f production-api.yaml

# Wait for Pods to be ready
kubectl wait --for=condition=ready pod -l app=production-api

# Monitor current resource usage
kubectl top pods -l app=production-api

# Output shows Pods using more CPU than allocated:
# NAME                              CPU(cores)   MEMORY(bytes)
# production-api-7d9f8b6c4d-abc12   850m         400Mi
# production-api-7d9f8b6c4d-def34   820m         380Mi
# production-api-7d9f8b6c4d-ghi56   900m         420Mi

# Resize CPU in-place (no Pod recreation!)
kubectl patch deployment production-api --patch '
spec:
  template:
    spec:
      containers:
      - name: api
        resources:
          requests:
            cpu: "1000m"  # Increase from 500m to 1000m
          limits:
            cpu: "2000m"  # Increase from 1000m to 2000m
'

# Watch resize happen (Pods NOT recreated)
kubectl get pods -l app=production-api -w

# Verify Pods still have same IDs (not recreated)
kubectl get pods -l app=production-api

# Check resize completion
kubectl get pods -l app=production-api -o custom-columns=\
NAME:.metadata.name,\
RESIZE:.status.resize,\
CPU-REQ:.status.containerStatuses[0].resources.requests.cpu,\
MEM-REQ:.status.containerStatuses[0].resources.requests.memory

# Output when complete (resize field is empty):
# NAME                              RESIZE   CPU-REQ   MEM-REQ
# production-api-7d9f8b6c4d-abc12   <none>   1000m     512Mi
# production-api-7d9f8b6c4d-def34   <none>   1000m     512Mi
# production-api-7d9f8b6c4d-ghi56   <none>   1000m     512Mi

# Verify no restarts occurred
kubectl get pods -l app=production-api -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.containerStatuses[0].restartCount}{"\n"}{end}'

# Output:
# production-api-7d9f8b6c4d-abc12   0
# production-api-7d9f8b6c4d-def34   0
# production-api-7d9f8b6c4d-ghi56   0

# Success! Resources updated without any Pod restarts or downtime
```

---

## Related Topics

- [resource_requirements.md](resource_requirements.md) – Resource requests, limits, QoS classes
- [vpa.md](vpa.md) – Vertical Pod Autoscaler for automatic resource optimization
- [hpa.md](hpa.md) – Horizontal Pod Autoscaler for scaling replicas
- [metrics_and_logs.md](metrics_and_logs.md) – Monitoring resource usage

[← Back to CKA Notes](../README.md)
