# Vertical Pod Autoscaler (VPA)

[← Back to CKA Notes](../README.md)

## Overview

Vertical Pod Autoscaler (VPA) automatically adjusts the CPU and memory requests/limits for containers in Pods based on historical resource usage and current demand. Unlike HPA which scales the number of Pods, VPA scales the resources allocated to each Pod.

## Why VPA?

- **Right-sizing resources**: Automatically set appropriate CPU/memory requests
- **Prevent over-provisioning**: Avoid wasting cluster resources
- **Prevent under-provisioning**: Ensure apps have enough resources
- **Reduce OOMKilled errors**: Adjust memory limits based on actual usage
- **Simplify capacity planning**: Let VPA determine optimal resource values
- **Cost optimization**: Use only what you need
- **Continuous optimization**: Adapts to changing resource patterns over time

---

## How VPA Works

```
┌─────────────────────────────────────────────────────┐
│                VPA Architecture                     │
│                                                     │
│  ┌──────────────┐     ┌──────────────┐            │
│  │ VPA Recommender│────▶│ VPA Updater  │            │
│  └──────────────┘     └──────────────┘            │
│         │                    │                     │
│         │                    ▼                     │
│         │            ┌──────────────┐              │
│         │            │ VPA Admission│              │
│         │            │  Controller  │              │
│         │            └──────────────┘              │
│         ▼                    │                     │
│  ┌──────────────┐           │                     │
│  │ Metrics Server│◀──────────┘                     │
│  └──────────────┘                                  │
│                                                     │
└─────────────────────────────────────────────────────┘

Components:
1. VPA Recommender:
   - Monitors resource usage from Metrics Server
   - Analyzes historical data
   - Calculates recommended requests/limits
   
2. VPA Updater:
   - Evicts Pods that need resource updates
   - Only in "Auto" mode
   
3. VPA Admission Controller:
   - Intercepts Pod creation
   - Sets resource requests based on recommendations
   - Works with all update modes
```

---

## VPA Components

### 1. VPA Recommender
- Monitors current and past resource consumption
- Provides recommended values for CPU and memory requests
- Stores recommendations in VPA object status

### 2. VPA Updater
- Checks which Pods have incorrect resources
- Evicts Pods that need updates (in "Auto" mode)
- Respects Pod Disruption Budgets (PDBs)

### 3. VPA Admission Controller
- Mutating webhook that intercepts Pod creation
- Sets resource requests on new/restarted Pods
- Applies VPA recommendations automatically

---

## Installing VPA

VPA is **not** installed by default. You must install it manually.

### Installation Steps

```bash
# Clone VPA repository
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler

# Install VPA components
./hack/vpa-up.sh

# Verify installation
kubectl get pods -n kube-system | grep vpa

# Output:
# vpa-admission-controller-xxx   1/1     Running   0          1m
# vpa-recommender-xxx            1/1     Running   0          1m
# vpa-updater-xxx                1/1     Running   0          1m

# Verify VPA CRDs
kubectl get crd | grep verticalpodautoscaler

# Output:
# verticalpodautoscalercheckpoints.autoscaling.k8s.io
# verticalpodautoscalers.autoscaling.k8s.io
```

### Alternative: Helm Installation

```bash
# Add Helm repository
helm repo add fairwinds-stable https://charts.fairwinds.com/stable
helm repo update

# Install VPA
helm install vpa fairwinds-stable/vpa --namespace kube-system

# Verify
kubectl get pods -n kube-system -l app.kubernetes.io/name=vpa
```

---

## VPA Update Modes

VPA has four update modes that control how it applies recommendations:

### 1. **Off** (Recommendations Only)

VPA provides recommendations but doesn't apply them.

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
    updateMode: "Off"  # Only provide recommendations
```

**Use case**: 
- Testing VPA recommendations before applying
- Manual review of recommendations
- Learning what VPA suggests

**Behavior**:
- VPA calculates recommendations
- Stored in VPA status
- No Pods are evicted or updated
- You manually apply recommendations

```bash
# View recommendations
kubectl describe vpa myapp-vpa

# Output shows recommendations in status:
# Recommendation:
#   Container Recommendations:
#     Container Name:  myapp
#     Lower Bound:
#       Cpu:     25m
#       Memory:  262144k
#     Target:
#       Cpu:     587m
#       Memory:  262144k
#     Upper Bound:
#       Cpu:     1
#       Memory:  524288k
```

### 2. **Initial** (Only New Pods)

VPA sets resources only when Pods are created, not on running Pods.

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
    updateMode: "Initial"  # Apply on Pod creation only
```

**Use case**:
- New deployments
- When you don't want to disrupt running Pods
- Gradual adoption of VPA

**Behavior**:
- VPA Admission Controller sets requests on new Pods
- Existing Pods are NOT evicted
- Recommendations apply when Pods naturally restart
- Safe for stateful workloads

### 3. **Recreate** (Update Running Pods - **DEPRECATED**)

This mode is deprecated. Use "Auto" instead.

### 4. **Auto** (Automatic Updates)

VPA automatically updates Pods by evicting and recreating them.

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
    updateMode: "Auto"  # Automatic updates
```

**Use case**:
- Stateless applications
- When automatic Pod restarts are acceptable
- Production workloads with proper PDBs

**Behavior**:
- VPA Updater evicts Pods with outdated resources
- Deployment controller creates new Pods
- VPA Admission Controller sets new resource requests
- Respects Pod Disruption Budgets

**⚠️ Important**: 
- Causes Pod restarts (downtime if no replicas available)
- Should use with multiple replicas
- Configure Pod Disruption Budgets (PDB)

---

## Basic VPA Example

### Step 1: Create Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        resources:
          requests:
            cpu: 100m      # Initial guess
            memory: 50Mi   # Will be adjusted by VPA
          limits:
            cpu: 200m
            memory: 100Mi
```

### Step 2: Create VPA

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: nginx-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
  updatePolicy:
    updateMode: "Auto"  # Automatically update Pods
```

### Step 3: Apply and Monitor

```bash
# Apply configuration
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-vpa.yaml

# Check VPA status
kubectl get vpa
kubectl describe vpa nginx-vpa

# View current Pod resources
kubectl get pods -l app=nginx -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].resources}{"\n"}{end}'

# Wait for VPA to collect data (a few minutes)
# VPA will evict Pods and recreate them with new resource requests

# Check updated resources
kubectl describe vpa nginx-vpa
kubectl get pods -l app=nginx -o yaml | grep -A 5 resources
```

---

## VPA Resource Policy

Control which containers VPA should manage and set boundaries for recommendations.

### Complete Resource Policy Example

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
    updateMode: "Auto"
  
  resourcePolicy:
    containerPolicies:
    # Policy for main application container
    - containerName: app
      mode: "Auto"  # VPA manages this container
      minAllowed:
        cpu: 100m
        memory: 128Mi
      maxAllowed:
        cpu: 2
        memory: 2Gi
      controlledResources:
        - cpu
        - memory
      controlledValues: RequestsAndLimits  # Update both requests and limits
    
    # Policy for sidecar container
    - containerName: sidecar
      mode: "Off"  # VPA doesn't manage this container
      
    # Policy for init container
    - containerName: init
      mode: "Auto"
      minAllowed:
        cpu: 50m
        memory: 64Mi
      maxAllowed:
        cpu: 500m
        memory: 512Mi
```

### Resource Policy Fields

**`mode`**:
- `Auto`: VPA controls this container
- `Off`: VPA ignores this container

**`minAllowed`**: Minimum resources VPA can recommend
**`maxAllowed`**: Maximum resources VPA can recommend

**`controlledResources`**:
- `cpu`: VPA manages CPU
- `memory`: VPA manages memory
- Both by default

**`controlledValues`**:
- `RequestsAndLimits`: Update both (default)
- `RequestsOnly`: Only update requests

---

## VPA Recommendations

VPA provides three types of recommendations:

### 1. Lower Bound
Minimum resources recommended for the container to function properly.

### 2. Target
Recommended resource requests (what VPA will set).

### 3. Upper Bound
Maximum resources VPA thinks the container might need.

### Example Recommendations

```bash
kubectl describe vpa myapp-vpa
```

**Output**:
```yaml
Recommendation:
  Container Recommendations:
    Container Name:  myapp
    Lower Bound:
      Cpu:     25m         # Minimum to function
      Memory:  262144k     # ~256Mi
    Target:
      Cpu:     587m        # Recommended setting
      Memory:  262144k     # ~256Mi
    Uncapped Target:
      Cpu:     587m
      Memory:  262144k
    Upper Bound:
      Cpu:     1           # Maximum expected
      Memory:  524288k     # ~512Mi
```

**Interpretation**:
- **Lower Bound**: Container needs at least 25m CPU and 256Mi memory
- **Target**: VPA will set requests to 587m CPU and 256Mi memory
- **Upper Bound**: Container might use up to 1 CPU and 512Mi memory

---

## Practical Examples

### Example 1: VPA with "Off" Mode (Recommendations Only)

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
      - name: webapp
        image: nginx:latest
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
---
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: webapp-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp
  updatePolicy:
    updateMode: "Off"  # Only recommend, don't apply
```

```bash
# Apply
kubectl apply -f webapp-vpa.yaml

# Wait 2-3 minutes for recommendations
# View recommendations
kubectl describe vpa webapp-vpa

# Manually apply recommendations to deployment
kubectl patch deployment webapp --patch '
spec:
  template:
    spec:
      containers:
      - name: webapp
        resources:
          requests:
            cpu: "587m"
            memory: "262144k"
'
```

### Example 2: VPA with "Auto" Mode and Boundaries

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-server
spec:
  replicas: 5
  selector:
    matchLabels:
      app: api-server
  template:
    metadata:
      labels:
        app: api-server
    spec:
      containers:
      - name: api
        image: api-server:v1.0
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 1000m
            memory: 1Gi
---
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: api-server-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-server
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
    - containerName: api
      minAllowed:
        cpu: 100m
        memory: 128Mi
      maxAllowed:
        cpu: 2000m
        memory: 2Gi
      controlledResources:
        - cpu
        - memory
---
# Pod Disruption Budget to prevent all Pods from being evicted at once
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-server-pdb
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: api-server
```

```bash
# Apply all resources
kubectl apply -f api-server-vpa.yaml

# Monitor VPA recommendations
kubectl get vpa api-server-vpa --watch

# Watch Pods being updated
kubectl get pods -l app=api-server -w

# Check updated resources
kubectl describe vpa api-server-vpa
kubectl get pods -l app=api-server -o yaml | grep -A 10 resources
```

### Example 3: Multi-Container Pod with VPA

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-with-sidecar
spec:
  replicas: 2
  selector:
    matchLabels:
      app: multi-container
  template:
    metadata:
      labels:
        app: multi-container
    spec:
      containers:
      # Main application
      - name: app
        image: myapp:latest
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
      
      # Logging sidecar
      - name: log-collector
        image: fluent-bit:latest
        resources:
          requests:
            cpu: 50m
            memory: 64Mi
---
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: multi-container-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: app-with-sidecar
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
    # VPA manages main app
    - containerName: app
      mode: "Auto"
      minAllowed:
        cpu: 100m
        memory: 128Mi
      maxAllowed:
        cpu: 4000m
        memory: 4Gi
    
    # VPA does NOT manage sidecar (fixed resources)
    - containerName: log-collector
      mode: "Off"
```

### Example 4: VPA for StatefulSet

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
            cpu: 500m
            memory: 1Gi
          limits:
            cpu: 2000m
            memory: 4Gi
---
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: database-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: StatefulSet
    name: database
  updatePolicy:
    updateMode: "Initial"  # Only apply to new Pods, don't evict running ones
  resourcePolicy:
    containerPolicies:
    - containerName: postgres
      minAllowed:
        cpu: 250m
        memory: 512Mi
      maxAllowed:
        cpu: 4000m
        memory: 8Gi
```

**Note**: For StatefulSets, prefer `updateMode: "Initial"` to avoid data loss from Pod evictions.

---

## VPA with HPA

**⚠️ Important**: VPA and HPA on the same metrics can conflict!

### The Problem

```yaml
# ❌ DON'T DO THIS - Conflict!
---
# HPA scaling on CPU
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  metrics:
  - type: Resource
    resource:
      name: cpu  # HPA scales based on CPU
      target:
        type: Utilization
        averageUtilization: 70
---
# VPA also managing CPU
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: myapp-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  # VPA changes CPU requests, affecting HPA calculations!
```

**Problem**: VPA changes CPU requests, which changes HPA's target calculations, causing instability.

### Solution 1: Use Different Metrics

```yaml
# ✅ HPA on CPU, VPA on memory
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  metrics:
  - type: Resource
    resource:
      name: cpu  # HPA manages CPU scaling
      target:
        type: Utilization
        averageUtilization: 70
---
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: myapp-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  resourcePolicy:
    containerPolicies:
    - containerName: app
      controlledResources:
        - memory  # VPA only manages memory
      mode: "Auto"
```

### Solution 2: HPA on Custom Metrics, VPA on Resources

```yaml
# ✅ HPA on custom metrics, VPA on CPU/memory
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  metrics:
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second  # Custom metric
      target:
        type: AverageValue
        averageValue: "1000"
---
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
    updateMode: "Auto"
  # VPA manages CPU and memory
```

### Solution 3: Use VPA in "Off" or "Initial" Mode

```yaml
# ✅ Use VPA for recommendations only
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
    updateMode: "Off"  # Only recommend, let HPA handle scaling
```

---

## Managing VPA

### View VPA

```bash
# List all VPAs
kubectl get vpa
kubectl get vpa -A  # All namespaces

# Get specific VPA
kubectl get vpa myapp-vpa

# Detailed information
kubectl describe vpa myapp-vpa

# Get VPA as YAML
kubectl get vpa myapp-vpa -o yaml

# Watch VPA changes
kubectl get vpa myapp-vpa --watch
```

### Update VPA

```bash
# Method 1: Edit directly
kubectl edit vpa myapp-vpa

# Method 2: Patch
kubectl patch vpa myapp-vpa -p '{"spec":{"updatePolicy":{"updateMode":"Auto"}}}'

# Method 3: Apply updated YAML
kubectl apply -f myapp-vpa.yaml
```

### Delete VPA

```bash
# Delete VPA (doesn't affect existing Pods)
kubectl delete vpa myapp-vpa

# Delete all VPAs
kubectl delete vpa --all

# Uninstall VPA components
cd autoscaler/vertical-pod-autoscaler
./hack/vpa-down.sh
```

---

## Troubleshooting VPA

### Problem 1: No Recommendations

```bash
# Check VPA status
kubectl describe vpa myapp-vpa

# Check VPA components are running
kubectl get pods -n kube-system | grep vpa

# Check VPA recommender logs
kubectl logs -n kube-system -l app=vpa-recommender

# Verify Metrics Server is working
kubectl top pods
kubectl top nodes

# Wait longer - VPA needs time to collect data (2-3 minutes minimum)
```

### Problem 2: Pods Not Being Updated (Auto Mode)

```bash
# Check VPA updater is running
kubectl get pods -n kube-system -l app=vpa-updater

# Check updater logs
kubectl logs -n kube-system -l app=vpa-updater

# Check if Pod Disruption Budget is blocking updates
kubectl get pdb
kubectl describe pdb myapp-pdb

# Verify updateMode is "Auto"
kubectl get vpa myapp-vpa -o jsonpath='{.spec.updatePolicy.updateMode}'
```

### Problem 3: VPA Sets Wrong Resources

```bash
# Check recommendations
kubectl describe vpa myapp-vpa

# Set resource boundaries
kubectl patch vpa myapp-vpa --type merge -p '
spec:
  resourcePolicy:
    containerPolicies:
    - containerName: app
      minAllowed:
        cpu: 100m
        memory: 128Mi
      maxAllowed:
        cpu: 2000m
        memory: 2Gi
'

# Or use "Off" mode to review before applying
kubectl patch vpa myapp-vpa -p '{"spec":{"updatePolicy":{"updateMode":"Off"}}}'
```

### Problem 4: VPA and HPA Conflict

```bash
# Check if both exist for same deployment
kubectl get hpa,vpa

# Solution: Separate metrics
# VPA manages memory only
kubectl patch vpa myapp-vpa --type merge -p '
spec:
  resourcePolicy:
    containerPolicies:
    - containerName: app
      controlledResources:
        - memory
'

# Or use VPA in "Off" mode
kubectl patch vpa myapp-vpa -p '{"spec":{"updatePolicy":{"updateMode":"Off"}}}'
```

### Problem 5: Too Many Pod Evictions

```bash
# Create Pod Disruption Budget
kubectl apply -f - <<EOF
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: myapp-pdb
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: myapp
EOF

# Or use "Initial" mode
kubectl patch vpa myapp-vpa -p '{"spec":{"updatePolicy":{"updateMode":"Initial"}}}'
```

---

## VPA vs HPA vs Cluster Autoscaler

| Feature | VPA | HPA | Cluster Autoscaler |
|---------|-----|-----|-------------------|
| **What it scales** | Pod resources (CPU/memory) | Number of Pods | Number of Nodes |
| **Direction** | Vertical (resources) | Horizontal (replicas) | Horizontal (nodes) |
| **Restarts Pods** | Yes (in Auto mode) | No | No |
| **Use case** | Wrong resource requests | Load fluctuations | Insufficient capacity |
| **Metrics** | Historical usage | Current metrics | Node utilization |
| **When to use** | Resource sizing | Traffic scaling | Node pressure |
| **Can combine with** | HPA (carefully) | VPA (carefully) | Both VPA & HPA |
| **Stability** | Beta | Stable | Stable |

**Combining Autoscalers**:
```
VPA (memory) + HPA (CPU) + Cluster Autoscaler
       ↓            ↓              ↓
   Right-size   Scale Pods    Add Nodes
   memory       for traffic   when needed
```

---

## Best Practices

1. **Start with "Off" mode**: Review recommendations before applying
2. **Set min/max boundaries**: Prevent extreme resource allocations
3. **Use Pod Disruption Budgets**: Prevent too many simultaneous evictions
4. **Don't use with HPA on same metrics**: Avoid conflicts
5. **Prefer "Initial" for StatefulSets**: Avoid data loss from evictions
6. **Wait for data collection**: VPA needs time to make accurate recommendations
7. **Monitor VPA recommendations**: Regularly check if they make sense
8. **Test in non-production first**: Validate VPA behavior before production
9. **Use separate VPA per workload**: Don't share VPA across deployments
10. **Document update mode choice**: Explain why you chose Auto vs Initial vs Off

---

## Exam Tips

1. **VPA is NOT installed by default**: You must install it manually
2. **Three update modes**: Off (recommend), Initial (new Pods), Auto (evict and update)
3. **VPA evicts Pods in Auto mode**: Causes restarts
4. **Use PDB with VPA**: Prevent too many evictions
5. **VPA + HPA conflicts**: Don't use both on same metrics
6. **resourcePolicy**: Control which containers and resources VPA manages
7. **Three recommendations**: Lower Bound, Target, Upper Bound
8. **Requires Metrics Server**: Like HPA
9. **minAllowed/maxAllowed**: Set boundaries for recommendations
10. **Not in core exam**: VPA is less commonly tested than HPA

---

## Quick Commands Reference

```bash
# Install VPA
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler
./hack/vpa-up.sh

# Verify installation
kubectl get pods -n kube-system | grep vpa
kubectl get crd | grep verticalpodautoscaler

# Create VPA
kubectl apply -f vpa.yaml

# View VPA
kubectl get vpa
kubectl get vpa myapp-vpa
kubectl describe vpa myapp-vpa
kubectl get vpa myapp-vpa -o yaml

# View recommendations
kubectl describe vpa myapp-vpa | grep -A 15 "Container Recommendations"

# Update VPA mode
kubectl patch vpa myapp-vpa -p '{"spec":{"updatePolicy":{"updateMode":"Auto"}}}'

# Delete VPA
kubectl delete vpa myapp-vpa

# Uninstall VPA
cd autoscaler/vertical-pod-autoscaler
./hack/vpa-down.sh

# Troubleshooting
kubectl logs -n kube-system -l app=vpa-recommender
kubectl logs -n kube-system -l app=vpa-updater
kubectl logs -n kube-system -l app=vpa-admission-controller
```

---

## Complete Example: Production VPA Setup

```yaml
# Application Deployment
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
      # Main application
      - name: api
        image: production-api:v2.0.0
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: 200m       # Initial guess, VPA will adjust
            memory: 256Mi   # Initial guess, VPA will adjust
          limits:
            cpu: 2000m
            memory: 2Gi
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
      
      # Logging sidecar (VPA won't manage)
      - name: log-forwarder
        image: fluent-bit:latest
        resources:
          requests:
            cpu: 50m        # Fixed resources
            memory: 64Mi
          limits:
            cpu: 100m
            memory: 128Mi
---
# Service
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
# VPA
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: production-api-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: production-api
  
  # Update mode
  updatePolicy:
    updateMode: "Auto"  # Automatically update Pods
  
  # Resource policies
  resourcePolicy:
    containerPolicies:
    # Policy for main API container
    - containerName: api
      mode: "Auto"
      minAllowed:
        cpu: 100m
        memory: 128Mi
      maxAllowed:
        cpu: 4000m
        memory: 4Gi
      controlledResources:
        - cpu
        - memory
      controlledValues: RequestsAndLimits
    
    # Don't manage sidecar
    - containerName: log-forwarder
      mode: "Off"
---
# Pod Disruption Budget
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: production-api-pdb
spec:
  maxUnavailable: 1  # Only evict 1 Pod at a time
  selector:
    matchLabels:
      app: production-api
---
# HPA (on custom metric to avoid conflict with VPA)
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: production-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: production-api
  minReplicas: 5
  maxReplicas: 50
  metrics:
  # Use custom metric, not CPU (VPA manages CPU)
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "1000"
```

```bash
# Deploy everything
kubectl apply -f production-api.yaml

# Wait for VPA to collect data (2-3 minutes)
sleep 180

# Check VPA recommendations
kubectl describe vpa production-api-vpa

# Output:
# Recommendation:
#   Container Recommendations:
#     Container Name:  api
#     Lower Bound:
#       Cpu:     150m
#       Memory:  200Mi
#     Target:
#       Cpu:     350m
#       Memory:  400Mi
#     Upper Bound:
#       Cpu:     800m
#       Memory:  900Mi

# Watch VPA update Pods
kubectl get pods -l app=production-api -w

# VPA will evict Pods one at a time (respecting PDB)
# New Pods will have updated resource requests

# Verify updated resources
kubectl get pods -l app=production-api -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].resources}{"\n"}{end}'

# Monitor VPA status
kubectl get vpa production-api-vpa --watch

# Check events
kubectl get events --field-selector involvedObject.name=production-api-vpa
```

---

## Related Topics

- [hpa.md](hpa.md) – Horizontal Pod Autoscaler, scaling replicas
- [resource_requirements.md](resource_requirements.md) – Resource requests, limits, QoS classes
- [metrics_and_logs.md](metrics_and_logs.md) – Metrics Server installation
- Cluster Autoscaler – Node-level autoscaling
- Pod Disruption Budgets (PDB) – Limiting disruptions during updates

[← Back to CKA Notes](../README.md)
