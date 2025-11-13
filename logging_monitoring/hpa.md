# Horizontal Pod Autoscaler (HPA)

[← Back to CKA Notes](../README.md)

## Overview

Horizontal Pod Autoscaler (HPA) automatically scales the number of Pods in a Deployment, ReplicaSet, or StatefulSet based on observed metrics such as CPU utilization, memory usage, or custom metrics. It increases or decreases the replica count to match the current demand.

## Why HPA?

- **Automatic scaling**: Respond to load changes without manual intervention
- **Cost optimization**: Scale down during low demand, scale up during peak
- **High availability**: Ensure enough replicas to handle traffic
- **Resource efficiency**: Use cluster resources optimally
- **Performance**: Maintain response times under varying load
- **Workload adaptation**: Automatically adjust to traffic patterns

---

## How HPA Works

```
┌─────────────────────────────────────────────────────┐
│                HPA Control Loop                     │
│                                                     │
│  1. Metrics Server collects resource metrics       │
│  2. HPA queries metrics every 15s (default)        │
│  3. HPA calculates desired replicas:               │
│     desiredReplicas = ceil[currentReplicas *       │
│                       (currentMetric / targetMetric)]│
│  4. HPA updates Deployment/ReplicaSet/StatefulSet  │
│  5. New Pods are created or terminated             │
│  6. Wait for stabilization (3 minutes default)     │
│  7. Repeat                                         │
└─────────────────────────────────────────────────────┘

Example:
- Current replicas: 3
- Current CPU usage: 80%
- Target CPU usage: 50%
- Desired replicas = ceil[3 * (80/50)] = ceil[4.8] = 5
```

---

## Prerequisites

### 1. Metrics Server

HPA requires Metrics Server to be installed in the cluster:

```bash
# Check if Metrics Server is installed
kubectl get deployment metrics-server -n kube-system

# If not installed, install Metrics Server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Verify Metrics Server is running
kubectl get pods -n kube-system | grep metrics-server

# Wait for metrics to be available (may take 1-2 minutes)
kubectl top nodes
kubectl top pods
```

### 2. Resource Requests

Pods must have resource requests defined for CPU-based autoscaling:

```yaml
resources:
  requests:
    cpu: "100m"      # Required for CPU-based HPA
    memory: "128Mi"  # Required for memory-based HPA
```

---

## Basic HPA Example

### Create Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  replicas: 1
  selector:
    matchLabels:
      app: php-apache
  template:
    metadata:
      labels:
        app: php-apache
    spec:
      containers:
      - name: php-apache
        image: k8s.gcr.io/hpa-example
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 200m      # Required for HPA
          limits:
            cpu: 500m
---
apiVersion: v1
kind: Service
metadata:
  name: php-apache
spec:
  selector:
    app: php-apache
  ports:
  - port: 80
  type: ClusterIP
```

### Create HPA Using kubectl

```bash
# Method 1: kubectl autoscale command
kubectl autoscale deployment php-apache \
  --cpu-percent=50 \
  --min=1 \
  --max=10

# Method 2: YAML manifest
kubectl apply -f hpa.yaml

# View HPA
kubectl get hpa
kubectl get hpa php-apache --watch

# Output:
# NAME         REFERENCE               TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
# php-apache   Deployment/php-apache   0%/50%    1         10        1          10s
```

### HPA YAML Manifest (v2)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50  # Target 50% CPU
  behavior:  # Optional scaling behavior
    scaleDown:
      stabilizationWindowSeconds: 300  # Wait 5 min before scale down
    scaleUp:
      stabilizationWindowSeconds: 0    # Scale up immediately
```

---

## HPA Metrics Types

### 1. Resource Metrics (CPU/Memory)

**CPU Utilization**:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: cpu-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70  # Scale when avg CPU > 70%
```

**Memory Utilization**:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: memory-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80  # Scale when avg memory > 80%
```

**CPU and Memory Together**:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: multi-metric-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  # HPA will scale based on whichever metric requires more replicas
```

### 2. Container Resource Metrics

Scale based on specific container metrics:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: container-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: multi-container-app
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: ContainerResource
    containerResource:
      name: cpu
      container: app  # Specific container name
      target:
        type: Utilization
        averageUtilization: 60
```

### 3. Custom Metrics

Scale based on custom application metrics (requires custom metrics adapter):

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: custom-metric-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "1000"  # 1000 requests/sec per pod
```

### 4. External Metrics

Scale based on external metrics (e.g., queue length, cloud metrics):

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: external-metric-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: worker
  minReplicas: 1
  maxReplicas: 50
  metrics:
  - type: External
    external:
      metric:
        name: sqs_queue_length
        selector:
          matchLabels:
            queue: "my-queue"
      target:
        type: AverageValue
        averageValue: "30"  # 30 messages per pod
```

---

## HPA Calculation

### Formula

```
desiredReplicas = ceil[currentReplicas * (currentMetricValue / targetMetricValue)]
```

### Example Calculations

**Example 1: CPU-based scaling**
```
Current replicas: 3
Current CPU usage: 90%
Target CPU usage: 50%

desiredReplicas = ceil[3 * (90/50)]
                = ceil[3 * 1.8]
                = ceil[5.4]
                = 6

Result: Scale up from 3 to 6 replicas
```

**Example 2: Memory-based scaling**
```
Current replicas: 5
Current memory usage: 400Mi average
Target memory usage: 500Mi average

desiredReplicas = ceil[5 * (400/500)]
                = ceil[5 * 0.8]
                = ceil[4]
                = 4

Result: Scale down from 5 to 4 replicas
```

**Example 3: Custom metric (requests/sec)**
```
Current replicas: 2
Current requests: 3000/sec total (1500/pod average)
Target requests: 1000/sec per pod

desiredReplicas = ceil[2 * (1500/1000)]
                = ceil[2 * 1.5]
                = ceil[3]
                = 3

Result: Scale up from 2 to 3 replicas
```

---

## HPA Behavior Configuration

Control how HPA scales up and down:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: controlled-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 2
  maxReplicas: 100
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # Wait 5 minutes before scaling down
      policies:
      - type: Percent
        value: 50        # Remove max 50% of pods
        periodSeconds: 60  # Per minute
      - type: Pods
        value: 5         # Remove max 5 pods
        periodSeconds: 60  # Per minute
      selectPolicy: Min  # Use the policy that removes fewer pods
    
    scaleUp:
      stabilizationWindowSeconds: 0  # Scale up immediately
      policies:
      - type: Percent
        value: 100       # Double the pods
        periodSeconds: 15  # Every 15 seconds
      - type: Pods
        value: 10        # Add max 10 pods
        periodSeconds: 15  # Every 15 seconds
      selectPolicy: Max  # Use the policy that adds more pods
```

**Policies**:
- `selectPolicy: Max` - Use policy that results in most pods (scale up aggressive)
- `selectPolicy: Min` - Use policy that results in fewest pods (scale down conservative)
- `selectPolicy: Disabled` - Disable scaling in that direction

---

## Practical Examples

### Example 1: Web Application HPA

```yaml
# Deployment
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
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
---
# HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: webapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
    scaleUp:
      stabilizationWindowSeconds: 0
```

```bash
# Deploy
kubectl apply -f webapp.yaml

# Watch HPA
kubectl get hpa webapp-hpa --watch

# Generate load
kubectl run -i --tty load-generator --rm --image=busybox --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://webapp; done"

# Observe scaling
kubectl get hpa webapp-hpa
kubectl get pods -l app=webapp -w
```

### Example 2: Background Worker HPA

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: worker
spec:
  replicas: 2
  selector:
    matchLabels:
      app: worker
  template:
    metadata:
      labels:
        app: worker
    spec:
      containers:
      - name: worker
        image: worker:latest
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 1000m
            memory: 1Gi
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: worker-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: worker
  minReplicas: 2
  maxReplicas: 50
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleUp:
      policies:
      - type: Pods
        value: 4         # Add 4 pods at a time
        periodSeconds: 60
      - type: Percent
        value: 50        # Or increase by 50%
        periodSeconds: 60
      selectPolicy: Max  # More aggressive scale up
    scaleDown:
      stabilizationWindowSeconds: 600  # Wait 10 min before scale down
      policies:
      - type: Pods
        value: 1         # Remove 1 pod at a time
        periodSeconds: 120
      selectPolicy: Min  # Conservative scale down
```

### Example 3: Scheduled Scaling with HPA

While HPA is reactive, you can combine it with minimum/maximum replicas during different times:

```yaml
# Morning (high traffic) - 8 AM to 8 PM
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: webapp-hpa-peak
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp
  minReplicas: 10  # Higher minimum during peak
  maxReplicas: 50
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
---
# Night (low traffic) - 8 PM to 8 AM
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: webapp-hpa-off-peak
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp
  minReplicas: 3   # Lower minimum during off-peak
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

Note: Apply different HPA at different times using CronJob or external scheduler.

---

## Testing HPA

### 1. Deploy Test Application

```bash
# Deploy PHP Apache app
kubectl apply -f https://k8s.io/examples/application/php-apache.yaml

# Create HPA
kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10

# Check HPA status
kubectl get hpa
```

### 2. Generate Load

```bash
# Run load generator
kubectl run -i --tty load-generator --rm --image=busybox --restart=Never -- /bin/sh

# Inside the load generator pod
while sleep 0.01; do wget -q -O- http://php-apache; done
```

### 3. Monitor Scaling

```bash
# Watch HPA (in another terminal)
kubectl get hpa php-apache --watch

# Output:
# NAME         REFERENCE               TARGETS    MINPODS   MAXPODS   REPLICAS   AGE
# php-apache   Deployment/php-apache   0%/50%     1         10        1          1m
# php-apache   Deployment/php-apache   250%/50%   1         10        1          1m30s
# php-apache   Deployment/php-apache   250%/50%   1         10        5          2m
# php-apache   Deployment/php-apache   75%/50%    1         10        5          3m
# php-apache   Deployment/php-apache   75%/50%    1         10        7          3m30s

# Watch pods
kubectl get pods -l run=php-apache -w

# View detailed HPA status
kubectl describe hpa php-apache

# Check current metrics
kubectl top pods -l run=php-apache
```

### 4. Stop Load and Observe Scale Down

```bash
# Stop the load generator (Ctrl+C)

# Watch scale down (after stabilization period)
kubectl get hpa php-apache --watch

# Output:
# NAME         REFERENCE               TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
# php-apache   Deployment/php-apache   75%/50%   1         10        7          5m
# php-apache   Deployment/php-apache   15%/50%   1         10        7          6m
# php-apache   Deployment/php-apache   0%/50%    1         10        7          7m
# php-apache   Deployment/php-apache   0%/50%    1         10        1          12m
```

---

## Managing HPA

### View HPA

```bash
# List all HPAs
kubectl get hpa
kubectl get hpa -A  # All namespaces

# Get specific HPA
kubectl get hpa php-apache

# Watch HPA changes
kubectl get hpa php-apache --watch

# Detailed information
kubectl describe hpa php-apache

# Get HPA as YAML
kubectl get hpa php-apache -o yaml
```

### Update HPA

```bash
# Method 1: Edit directly
kubectl edit hpa php-apache

# Method 2: Patch
kubectl patch hpa php-apache -p '{"spec":{"maxReplicas":20}}'

# Method 3: Apply updated YAML
kubectl apply -f hpa.yaml

# Method 4: Scale command
kubectl autoscale deployment php-apache --cpu-percent=70 --min=2 --max=15
```

### Delete HPA

```bash
# Delete HPA
kubectl delete hpa php-apache

# Delete HPA (doesn't delete the deployment)
kubectl delete hpa --all
```

---

## HPA Status and Events

### Check HPA Status

```bash
# Get current status
kubectl get hpa php-apache

# Detailed status
kubectl describe hpa php-apache
```

**Status fields**:
```
Name:                     php-apache
Namespace:                default
Labels:                   <none>
Annotations:              <none>
CreationTimestamp:        Thu, 14 Nov 2024 10:00:00 +0000
Reference:                Deployment/php-apache
Metrics:                  ( current / target )
  resource cpu on pods:   250% (500m) / 50%
Min replicas:             1
Max replicas:             10
Deployment pods:          5 current / 5 desired
Conditions:
  Type            Status  Reason              Message
  ----            ------  ------              -------
  AbleToScale     True    ReadyForNewScale    recommended size matches current size
  ScalingActive   True    ValidMetricFound    the HPA was able to successfully calculate a replica count
  ScalingLimited  False   DesiredWithinRange  the desired count is within the acceptable range
Events:
  Type    Reason             Age   From                       Message
  ----    ------             ----  ----                       -------
  Normal  SuccessfulRescale  3m    horizontal-pod-autoscaler  New size: 5; reason: cpu resource utilization (percentage of request) above target
```

### Common HPA Conditions

| Condition | Status | Meaning |
|-----------|--------|---------|
| `AbleToScale` | True | HPA can scale |
| `AbleToScale` | False | Scaling is blocked |
| `ScalingActive` | True | Metrics available |
| `ScalingActive` | False | Cannot get metrics |
| `ScalingLimited` | True | Hit min/max limit |
| `ScalingLimited` | False | Within range |

---

## Troubleshooting HPA

### Problem 1: HPA Not Scaling

```bash
# Check HPA status
kubectl describe hpa myapp

# Common issues:
# 1. Metrics Server not installed
kubectl get deployment metrics-server -n kube-system

# 2. No resource requests defined
kubectl get deployment myapp -o yaml | grep -A 5 resources

# 3. Unable to get metrics
kubectl top pods -l app=myapp

# 4. Check HPA events
kubectl get events --field-selector involvedObject.name=myapp-hpa
```

### Problem 2: Metrics Unavailable

```bash
# Check Metrics Server
kubectl get pods -n kube-system | grep metrics-server
kubectl logs -n kube-system deployment/metrics-server

# Check if metrics are available
kubectl top nodes
kubectl top pods

# If metrics still unavailable, restart Metrics Server
kubectl rollout restart deployment metrics-server -n kube-system
```

### Problem 3: HPA Shows "Unknown" Metrics

```yaml
# Check deployment has resource requests
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      containers:
      - name: app
        resources:
          requests:
            cpu: 100m  # REQUIRED for CPU-based HPA
            memory: 128Mi  # REQUIRED for memory-based HPA
```

### Problem 4: Flapping (Rapid Scale Up/Down)

```yaml
# Add stabilization windows
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # Wait 5 min
    scaleUp:
      stabilizationWindowSeconds: 60   # Wait 1 min
```

### Problem 5: Too Slow to Scale

```yaml
# Adjust scaling policies
behavior:
  scaleUp:
    policies:
    - type: Percent
      value: 100  # Double the pods
      periodSeconds: 15
    - type: Pods
      value: 10   # Or add 10 pods
      periodSeconds: 15
    selectPolicy: Max  # Use more aggressive policy
```

---

## HPA vs VPA vs Cluster Autoscaler

| Feature | HPA | VPA | Cluster Autoscaler |
|---------|-----|-----|-------------------|
| **What it scales** | Number of Pods | Pod resources (CPU/memory) | Number of Nodes |
| **Direction** | Horizontal | Vertical | Horizontal |
| **Use case** | Varying load | Wrong resource requests | Not enough nodes |
| **Metrics** | CPU, memory, custom | Historical usage | Node capacity |
| **When to use** | Load fluctuates | Resource requests incorrect | Node pressure |
| **Works with** | Deployments, StatefulSets | Deployments, StatefulSets | Cluster |

---

## Best Practices

1. **Set resource requests**: Always define CPU/memory requests for HPA
2. **Use appropriate targets**: 70-80% CPU is typical, adjust based on app
3. **Set realistic min/max**: Prevent over-scaling or under-provisioning
4. **Stabilization windows**: Avoid flapping with appropriate wait times
5. **Monitor HPA metrics**: Track scaling events and performance
6. **Test thoroughly**: Validate HPA behavior under load
7. **Use multiple metrics**: Combine CPU and memory when appropriate
8. **Consider application warmup**: Account for slow-starting apps
9. **Set up alerts**: Monitor when hitting min/max limits
10. **Document scaling behavior**: Record expected behavior and thresholds

---

## Exam Tips

1. **HPA scales Pods horizontally**: Increases/decreases replica count
2. **Requires Metrics Server**: Must be installed and working
3. **Resource requests required**: Pods need CPU/memory requests defined
4. **kubectl autoscale**: Quick command to create HPA
5. **Default check interval**: 15 seconds
6. **Scale up/down ratio**: Default ~30% change in metric triggers scaling
7. **Stabilization period**: Default 5 minutes before scale down
8. **Multiple metrics**: HPA uses the metric requiring most replicas
9. **MinReplicas/MaxReplicas**: Set boundaries for scaling
10. **Target utilization**: Percentage of requested resources (e.g., 70%)

---

## Quick Commands Reference

```bash
# Create HPA
kubectl autoscale deployment myapp --cpu-percent=70 --min=2 --max=10
kubectl apply -f hpa.yaml

# View HPA
kubectl get hpa
kubectl get hpa myapp --watch
kubectl describe hpa myapp

# Update HPA
kubectl edit hpa myapp
kubectl patch hpa myapp -p '{"spec":{"maxReplicas":20}}'

# Delete HPA
kubectl delete hpa myapp

# Check metrics
kubectl top nodes
kubectl top pods
kubectl top pods -l app=myapp

# Test scaling
kubectl run load-generator --image=busybox --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://myapp; done"

# Monitor
kubectl get hpa myapp --watch
kubectl get pods -l app=myapp -w
kubectl describe hpa myapp
```

---

## Complete Example: Production HPA Setup

```yaml
# Application Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: production-app
  labels:
    app: production-app
spec:
  replicas: 5  # Initial replicas (HPA will manage)
  selector:
    matchLabels:
      app: production-app
  template:
    metadata:
      labels:
        app: production-app
    spec:
      containers:
      - name: app
        image: production-app:v1.0.0
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: 500m       # Required for HPA
            memory: 512Mi   # Required for HPA
          limits:
            cpu: 1000m
            memory: 1Gi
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
# Service
apiVersion: v1
kind: Service
metadata:
  name: production-app
spec:
  selector:
    app: production-app
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
---
# HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: production-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: production-app
  
  # Scale between 5 and 50 replicas
  minReplicas: 5
  maxReplicas: 50
  
  # Metrics to scale on
  metrics:
  # CPU-based scaling
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70  # Target 70% CPU
  
  # Memory-based scaling
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80  # Target 80% memory
  
  # Scaling behavior
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # Wait 5 min before scale down
      policies:
      - type: Percent
        value: 50        # Remove max 50% of pods
        periodSeconds: 60
      - type: Pods
        value: 5         # Or max 5 pods
        periodSeconds: 60
      selectPolicy: Min  # Conservative scale down
    
    scaleUp:
      stabilizationWindowSeconds: 60  # Wait 1 min before scale up
      policies:
      - type: Percent
        value: 100       # Double the pods
        periodSeconds: 30
      - type: Pods
        value: 10        # Or add max 10 pods
        periodSeconds: 30
      selectPolicy: Max  # Aggressive scale up
```

```bash
# Deploy everything
kubectl apply -f production-app.yaml

# Watch HPA
kubectl get hpa production-app-hpa --watch

# Monitor pods
kubectl get pods -l app=production-app -w

# Check current metrics
kubectl top pods -l app=production-app

# Generate load for testing
kubectl run load-generator --image=busybox --restart=Never -- /bin/sh -c \
  "while sleep 0.01; do wget -q -O- http://production-app; done"

# Observe scaling up
# TARGETS: 0%/70% → 150%/70% → 200%/70%
# REPLICAS: 5 → 11 → 15

# Stop load generator
kubectl delete pod load-generator

# Observe scale down (after 5 min stabilization)
# TARGETS: 200%/70% → 50%/70% → 10%/70%
# REPLICAS: 15 → 8 → 5 (back to minimum)

# View HPA events
kubectl describe hpa production-app-hpa

# Check HPA status
kubectl get hpa production-app-hpa -o yaml
```

---

## Related Topics

- [metrics_and_logs.md](metrics_and_logs.md) – Metrics Server, kubectl top
- [resource_requirements.md](resource_requirements.md) – Resource requests and limits
- [rolling_updates_rollbacks.md](rolling_updates_rollbacks.md) – Deployments and scaling
- Vertical Pod Autoscaler (VPA) – Vertical scaling
- Cluster Autoscaler – Node-level autoscaling

[← Back to CKA Notes](../README.md)
