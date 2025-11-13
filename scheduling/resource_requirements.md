# Resource Requirements and Limits

[← Back to CKA Notes](../README.md)

## Overview

Kubernetes allows you to specify resource requirements (requests) and limits for containers. Requests define the minimum resources guaranteed to a container, while limits define the maximum resources a container can consume. This ensures efficient resource utilization, prevents resource starvation, and maintains cluster stability.

## Why Resource Requirements?

- **Resource guarantees**: Ensure containers get minimum required resources
- **Prevent resource starvation**: Stop greedy containers from consuming all resources
- **Efficient scheduling**: Scheduler places Pods on nodes with sufficient capacity
- **Quality of Service (QoS)**: Kubernetes assigns QoS classes based on requests/limits
- **Cost optimization**: Right-size workloads to avoid waste
- **Cluster stability**: Prevent node resource exhaustion

---

## Resource Types

### CPU

- **Unit**: Millicores (m) or cores
- **Examples**: 
  - `100m` = 0.1 CPU core (100 millicores)
  - `1` = 1 CPU core
  - `2.5` = 2.5 CPU cores
- **Nature**: Compressible resource (throttled when limit exceeded)

### Memory

- **Units**: Bytes, Ki, Mi, Gi, Ti (binary) or K, M, G, T (decimal)
- **Examples**:
  - `128Mi` = 128 mebibytes
  - `1Gi` = 1 gibibyte
  - `500M` = 500 megabytes
- **Nature**: Incompressible resource (container killed if limit exceeded)

### Unit Conversion

```bash
# CPU
1000m = 1 CPU core
500m = 0.5 CPU core
100m = 0.1 CPU core

# Memory (binary - recommended)
1Ki = 1024 bytes
1Mi = 1024 Ki = 1,048,576 bytes
1Gi = 1024 Mi = 1,073,741,824 bytes

# Memory (decimal)
1K = 1000 bytes
1M = 1000 K = 1,000,000 bytes
1G = 1000 M = 1,000,000,000 bytes
```

---

## Resource Requests

**Requests** define the minimum amount of resources guaranteed to a container.

### How Requests Work

1. Scheduler finds nodes with sufficient **available** resources
2. Resources are **reserved** for the Pod
3. Container gets **at least** the requested resources
4. Other containers cannot use these reserved resources

### Basic Request Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: frontend
spec:
  containers:
  - name: app
    image: nginx:latest
    resources:
      requests:
        memory: "256Mi"
        cpu: "500m"
```

**This Pod requests 256 MiB memory and 0.5 CPU cores.**

### Multiple Containers

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container
spec:
  containers:
  - name: web
    image: nginx:latest
    resources:
      requests:
        memory: "128Mi"
        cpu: "250m"
  - name: sidecar
    image: busybox
    resources:
      requests:
        memory: "64Mi"
        cpu: "100m"
```

**Total Pod requests: 192 MiB memory + 350m CPU**

---

## Resource Limits

**Limits** define the maximum amount of resources a container can consume.

### How Limits Work

- **CPU**: Container is throttled if it tries to use more than limit
- **Memory**: Container is killed (OOMKilled) if it exceeds limit
- **No limit set**: Container can use all available node resources

### Basic Limit Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: limited-pod
spec:
  containers:
  - name: app
    image: nginx:latest
    resources:
      limits:
        memory: "512Mi"
        cpu: "1"
```

**This container can use up to 512 MiB memory and 1 CPU core.**

### Requests and Limits Together

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: constrained-pod
spec:
  containers:
  - name: app
    image: myapp:latest
    resources:
      requests:
        memory: "256Mi"  # Guaranteed minimum
        cpu: "500m"
      limits:
        memory: "512Mi"  # Maximum allowed
        cpu: "1"
```

**Behavior:**
- Pod guaranteed 256 MiB and 0.5 CPU
- Can burst up to 512 MiB and 1 CPU
- Throttled if CPU exceeds 1 core
- Killed if memory exceeds 512 MiB

---

## Out of Memory (OOM) Killer

When a container exceeds its memory limit, the Linux kernel's OOM killer terminates the container.

### OOM Behavior

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: memory-demo
spec:
  containers:
  - name: memory-hog
    image: polinux/stress
    resources:
      requests:
        memory: "100Mi"
      limits:
        memory: "200Mi"
    command: ["stress"]
    args: ["--vm", "1", "--vm-bytes", "250M", "--vm-hang", "1"]
```

**What happens:**
1. Container tries to allocate 250 MiB
2. Exceeds limit of 200 MiB
3. OOM killer terminates the container
4. Status shows `OOMKilled`
5. Container restarts (if `restartPolicy` allows)

### Check OOM Events

```bash
# Check Pod status
kubectl get pod memory-demo

# Look for OOMKilled
kubectl describe pod memory-demo

# Check events
kubectl get events --sort-by='.lastTimestamp' | grep OOM

# View container status
kubectl get pod memory-demo -o jsonpath='{.status.containerStatuses[0].lastState}'
```

### OOM Score and Priority

Kubernetes sets OOM scores for containers based on QoS class:
- **Guaranteed**: Lowest OOM score (last to be killed)
- **Burstable**: Medium OOM score
- **BestEffort**: Highest OOM score (first to be killed)

---

## Quality of Service (QoS) Classes

Kubernetes assigns QoS classes based on resource requests and limits:

### 1. Guaranteed

**Requirements:**
- Every container has memory request = memory limit
- Every container has CPU request = CPU limit

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-guaranteed
spec:
  containers:
  - name: app
    image: nginx:latest
    resources:
      requests:
        memory: "256Mi"
        cpu: "500m"
      limits:
        memory: "256Mi"  # Same as request
        cpu: "500m"      # Same as request
```

**Characteristics:**
- Highest priority
- Last to be evicted under resource pressure
- Lowest OOM score

### 2. Burstable

**Requirements:**
- At least one container has memory or CPU request/limit
- Doesn't meet Guaranteed criteria

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-burstable
spec:
  containers:
  - name: app
    image: nginx:latest
    resources:
      requests:
        memory: "128Mi"
        cpu: "250m"
      limits:
        memory: "256Mi"  # Different from request
        cpu: "500m"
```

**Characteristics:**
- Medium priority
- Evicted after BestEffort Pods
- Medium OOM score

### 3. BestEffort

**Requirements:**
- No container has memory or CPU request/limit

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-besteffort
spec:
  containers:
  - name: app
    image: nginx:latest
    # No resources specified
```

**Characteristics:**
- Lowest priority
- First to be evicted under resource pressure
- Highest OOM score

### Check QoS Class

```bash
# View Pod's QoS class
kubectl get pod <pod-name> -o jsonpath='{.status.qosClass}'

# Describe Pod
kubectl describe pod <pod-name> | grep "QoS Class"
```

---

## LimitRange

**LimitRange** is a policy object that constrains resource allocations (requests/limits) per container or Pod in a namespace.

### Why LimitRange?

- **Default values**: Set default requests/limits for containers
- **Enforce minimums**: Require minimum resource requests
- **Enforce maximums**: Prevent excessive resource requests
- **Ratios**: Enforce request-to-limit ratios

### LimitRange for Containers

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: container-limit-range
  namespace: default
spec:
  limits:
  - type: Container
    max:
      cpu: "2"
      memory: "1Gi"
    min:
      cpu: "100m"
      memory: "64Mi"
    default:
      cpu: "500m"
      memory: "256Mi"
    defaultRequest:
      cpu: "250m"
      memory: "128Mi"
    maxLimitRequestRatio:
      cpu: 4
      memory: 2
```

**Explanation:**
- `max`: Maximum limit a container can specify
- `min`: Minimum request a container must specify
- `default`: Default limit if not specified
- `defaultRequest`: Default request if not specified
- `maxLimitRequestRatio`: Max ratio between limit and request

### LimitRange for Pods

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: pod-limit-range
  namespace: dev
spec:
  limits:
  - type: Pod
    max:
      cpu: "4"
      memory: "4Gi"
    min:
      cpu: "100m"
      memory: "128Mi"
```

**This limits the total resources for all containers in a Pod.**

### LimitRange for PVCs

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: storage-limit-range
  namespace: default
spec:
  limits:
  - type: PersistentVolumeClaim
    max:
      storage: "100Gi"
    min:
      storage: "1Gi"
```

### Apply and Verify LimitRange

```bash
# Create LimitRange
kubectl apply -f limitrange.yaml

# View LimitRanges in namespace
kubectl get limitrange -n default
kubectl describe limitrange container-limit-range -n default

# Create Pod (defaults will be applied)
kubectl run test-pod --image=nginx -n default

# Verify defaults were applied
kubectl get pod test-pod -n default -o yaml | grep -A10 resources
```

### LimitRange Example with Defaults

```bash
# Create LimitRange
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: LimitRange
metadata:
  name: mem-cpu-defaults
  namespace: default
spec:
  limits:
  - default:
      memory: "512Mi"
      cpu: "1"
    defaultRequest:
      memory: "256Mi"
      cpu: "500m"
    type: Container
EOF

# Create Pod without resource specs
kubectl run nginx --image=nginx

# Check applied defaults
kubectl get pod nginx -o yaml | grep -A10 resources
```

---

## ResourceQuota

**ResourceQuota** limits the aggregate resource consumption per namespace.

### Why ResourceQuota?

- **Multi-tenancy**: Prevent one team from using all cluster resources
- **Cost control**: Limit resource usage per department/project
- **Capacity planning**: Control cluster resource allocation
- **Fair sharing**: Ensure equitable resource distribution

### Basic ResourceQuota

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: dev
spec:
  hard:
    requests.cpu: "10"
    requests.memory: "20Gi"
    limits.cpu: "20"
    limits.memory: "40Gi"
```

**This namespace can request up to 10 CPU cores and 20 GiB memory total.**

### Comprehensive ResourceQuota

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: comprehensive-quota
  namespace: production
spec:
  hard:
    # Compute resources
    requests.cpu: "50"
    requests.memory: "100Gi"
    limits.cpu: "100"
    limits.memory: "200Gi"
    
    # Object counts
    pods: "100"
    services: "20"
    configmaps: "50"
    secrets: "50"
    persistentvolumeclaims: "20"
    
    # Storage
    requests.storage: "500Gi"
    
    # Specific storage classes
    ssd.storageclass.storage.k8s.io/requests.storage: "100Gi"
    hdd.storageclass.storage.k8s.io/requests.storage: "400Gi"
```

### Quota Scopes

Limit quotas to specific Pod types:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: priority-quota
  namespace: default
spec:
  hard:
    pods: "10"
    requests.cpu: "5"
    requests.memory: "10Gi"
  scopes:
  - BestEffort  # Only applies to BestEffort Pods
```

**Available scopes:**
- `Terminating`: Pods with `activeDeadlineSeconds`
- `NotTerminating`: Pods without `activeDeadlineSeconds`
- `BestEffort`: Pods with QoS class BestEffort
- `NotBestEffort`: Pods with QoS class Burstable or Guaranteed
- `PriorityClass`: Pods with specific priority class

### Multiple Quotas with Scopes

```yaml
# Quota for long-running Pods
apiVersion: v1
kind: ResourceQuota
metadata:
  name: long-running-quota
  namespace: default
spec:
  hard:
    requests.cpu: "20"
    requests.memory: "40Gi"
  scopes:
  - NotTerminating

---
# Quota for batch jobs
apiVersion: v1
kind: ResourceQuota
metadata:
  name: batch-quota
  namespace: default
spec:
  hard:
    requests.cpu: "10"
    requests.memory: "20Gi"
  scopes:
  - Terminating
```

### Apply and Verify ResourceQuota

```bash
# Create ResourceQuota
kubectl apply -f resourcequota.yaml

# View quotas in namespace
kubectl get resourcequota -n dev
kubectl describe resourcequota compute-quota -n dev

# Check quota usage
kubectl get resourcequota -n dev -o yaml

# Try to exceed quota (will fail)
kubectl run test --image=nginx --requests=cpu=15 -n dev
```

### ResourceQuota with LimitRange

**Best practice:** Use both together in a namespace.

```bash
# Create namespace
kubectl create namespace team-a

# Apply LimitRange (sets defaults)
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: LimitRange
metadata:
  name: team-a-limits
  namespace: team-a
spec:
  limits:
  - default:
      memory: "512Mi"
      cpu: "1"
    defaultRequest:
      memory: "256Mi"
      cpu: "500m"
    type: Container
EOF

# Apply ResourceQuota (enforces total limits)
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-a-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: "10"
    requests.memory: "20Gi"
    limits.cpu: "20"
    limits.memory: "40Gi"
    pods: "50"
EOF

# Verify
kubectl describe namespace team-a
```

---

## Practical Examples

### Example 1: Web Application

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
      - name: nginx
        image: nginx:1.21
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        ports:
        - containerPort: 80
```

### Example 2: Database (Guaranteed QoS)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: postgres
spec:
  containers:
  - name: postgres
    image: postgres:14
    resources:
      requests:
        memory: "2Gi"
        cpu: "1"
      limits:
        memory: "2Gi"  # Same as request = Guaranteed QoS
        cpu: "1"
    env:
    - name: POSTGRES_PASSWORD
      value: secret
```

### Example 3: Batch Job with High CPU

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: data-processor
spec:
  template:
    spec:
      containers:
      - name: processor
        image: data-processor:latest
        resources:
          requests:
            memory: "4Gi"
            cpu: "2"
          limits:
            memory: "8Gi"
            cpu: "4"
      restartPolicy: OnFailure
```

### Example 4: Sidecar Pattern

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-sidecar
spec:
  containers:
  - name: app
    image: myapp:latest
    resources:
      requests:
        memory: "256Mi"
        cpu: "500m"
      limits:
        memory: "512Mi"
        cpu: "1"
  - name: log-collector
    image: fluentd:latest
    resources:
      requests:
        memory: "64Mi"
        cpu: "100m"
      limits:
        memory: "128Mi"
        cpu: "200m"
```

---

## Resource Monitoring

### Check Node Resources

```bash
# View node capacity and allocatable resources
kubectl describe node <node-name>

# Get node resource usage
kubectl top node

# Get node resource allocations
kubectl describe node <node-name> | grep -A5 "Allocated resources"
```

### Check Pod Resources

```bash
# View Pod resource requests/limits
kubectl describe pod <pod-name>

# Get actual resource usage
kubectl top pod <pod-name>

# Get all Pods' resource usage
kubectl top pod --all-namespaces

# Get Pod resource specs
kubectl get pod <pod-name> -o jsonpath='{.spec.containers[*].resources}'
```

### Check Namespace Quotas

```bash
# View ResourceQuota
kubectl get resourcequota -n <namespace>
kubectl describe resourcequota -n <namespace>

# View LimitRange
kubectl get limitrange -n <namespace>
kubectl describe limitrange -n <namespace>

# View namespace resource usage summary
kubectl describe namespace <namespace>
```

---

## Troubleshooting

### Pod Stuck in Pending (Insufficient Resources)

```bash
# Check Pod events
kubectl describe pod <pod-name>

# Look for: "Insufficient cpu" or "Insufficient memory"

# Check node resources
kubectl describe nodes | grep -A5 "Allocated resources"

# Check resource requests
kubectl get pod <pod-name> -o jsonpath='{.spec.containers[*].resources.requests}'

# Solutions:
# 1. Reduce resource requests
# 2. Add more nodes
# 3. Delete unused Pods
```

### OOMKilled Containers

```bash
# Check container status
kubectl get pod <pod-name>

# Look for OOMKilled in status
kubectl describe pod <pod-name>

# Check memory limit
kubectl get pod <pod-name> -o jsonpath='{.spec.containers[*].resources.limits.memory}'

# Solutions:
# 1. Increase memory limit
# 2. Optimize application memory usage
# 3. Add memory request to ensure sufficient allocation
```

### ResourceQuota Exceeded

```bash
# Check quota
kubectl describe resourcequota -n <namespace>

# See current usage vs hard limits
kubectl get resourcequota -n <namespace> -o yaml

# Solutions:
# 1. Delete unused resources
# 2. Request quota increase
# 3. Optimize resource requests
```

### LimitRange Violations

```bash
# Check LimitRange
kubectl describe limitrange -n <namespace>

# Error message example:
# "Error: Pod exceeds maximum CPU limit of 2"

# Solutions:
# 1. Reduce resource requests/limits in Pod spec
# 2. Update LimitRange policy
# 3. Use different namespace
```

---

## Best Practices

1. **Always set requests**: Ensures proper scheduling and resource guarantees
2. **Set limits carefully**: Prevents resource exhaustion but avoid being too restrictive
3. **Use Guaranteed QoS for critical workloads**: Set requests = limits for databases, stateful apps
4. **Monitor actual usage**: Use `kubectl top` and metrics to right-size requests/limits
5. **Use LimitRange for defaults**: Prevents users from forgetting resource specs
6. **Implement ResourceQuota**: Essential for multi-tenant clusters
7. **Leave headroom**: Don't allocate 100% of node capacity
8. **Memory limits = requests often**: Prevents OOM issues
9. **CPU: requests < limits**: Allow bursting for CPU-bound tasks
10. **Test under load**: Verify resources are sufficient under realistic conditions

---

## Exam Tips

1. **Know units**: CPU (m, cores) and Memory (Mi, Gi)
2. **Requests vs Limits**: Requests = guaranteed, Limits = maximum
3. **QoS classes**: Guaranteed (req=limit), Burstable (has req/limit), BestEffort (none)
4. **OOM behavior**: Memory limit exceeded = container killed
5. **CPU behavior**: CPU limit exceeded = throttled (not killed)
6. **LimitRange**: Per container/Pod limits and defaults
7. **ResourceQuota**: Namespace-wide aggregate limits
8. **Quick check**: `kubectl describe node` shows allocatable resources
9. **Top command**: `kubectl top node` and `kubectl top pod` for usage
10. **Namespace requirement**: ResourceQuota requires requests to be set (use LimitRange for defaults)

---

## Quick Commands Reference

```bash
# Set resources imperatively (limited support)
kubectl run nginx --image=nginx --requests=cpu=100m,memory=128Mi --limits=cpu=200m,memory=256Mi

# Check Pod resources
kubectl describe pod <pod-name> | grep -A10 "Limits\|Requests"
kubectl get pod <pod-name> -o jsonpath='{.spec.containers[*].resources}'

# Check node resources
kubectl describe node <node-name> | grep -A5 "Allocated resources"
kubectl top node
kubectl top node <node-name>

# Check Pod usage
kubectl top pod <pod-name>
kubectl top pod --all-namespaces --sort-by=memory

# LimitRange operations
kubectl get limitrange -n <namespace>
kubectl describe limitrange <name> -n <namespace>
kubectl delete limitrange <name> -n <namespace>

# ResourceQuota operations
kubectl get resourcequota -n <namespace>
kubectl describe resourcequota <name> -n <namespace>
kubectl delete resourcequota <name> -n <namespace>

# Check QoS class
kubectl get pod <pod-name> -o jsonpath='{.status.qosClass}'

# View namespace resource summary
kubectl describe namespace <namespace>
```

---

## Complete Example: Production Namespace Setup

```bash
# Create namespace
kubectl create namespace production

# Create LimitRange
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: LimitRange
metadata:
  name: production-limits
  namespace: production
spec:
  limits:
  - max:
      cpu: "4"
      memory: "8Gi"
    min:
      cpu: "50m"
      memory: "32Mi"
    default:
      cpu: "500m"
      memory: "512Mi"
    defaultRequest:
      cpu: "250m"
      memory: "256Mi"
    type: Container
EOF

# Create ResourceQuota
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ResourceQuota
metadata:
  name: production-quota
  namespace: production
spec:
  hard:
    requests.cpu: "50"
    requests.memory: "100Gi"
    limits.cpu: "100"
    limits.memory: "200Gi"
    pods: "100"
    services: "50"
    persistentvolumeclaims: "20"
    requests.storage: "1Ti"
EOF

# Verify setup
kubectl describe namespace production

# Deploy application
kubectl create deployment webapp --image=nginx --replicas=5 -n production

# Check quota usage
kubectl describe resourcequota production-quota -n production
```

---

## Related Topics

- [kube_scheduler.md](kube_scheduler.md) – How scheduler uses resource requests for placement
- Vertical Pod Autoscaler (VPA) – Automatic resource request/limit recommendations
- Horizontal Pod Autoscaler (HPA) – Auto-scaling based on resource usage
- Monitoring and Observability – Prometheus, Grafana for resource metrics
- Node Resource Management – Kubelet eviction policies

[← Back to CKA Notes](../README.md)
