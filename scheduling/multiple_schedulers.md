# Multiple Schedulers

[← Back to CKA Notes](../README.md)

## Overview

Kubernetes allows you to run multiple schedulers simultaneously in a cluster. By default, Kubernetes ships with a default scheduler (`kube-scheduler`), but you can deploy additional custom schedulers alongside it. Each Pod can specify which scheduler should place it by using the `schedulerName` field in the Pod specification.

## Why Multiple Schedulers?

- **Custom scheduling logic**: Implement organization-specific scheduling requirements
- **Specialized workloads**: Different scheduling algorithms for different workload types
- **Third-party schedulers**: Use advanced schedulers like Volcano, Kube-batch, or custom solutions
- **Isolation**: Separate scheduling logic for different teams or projects
- **Experimentation**: Test new scheduling algorithms without affecting production
- **Performance**: Dedicated schedulers for latency-sensitive or batch workloads

## Key Concepts

- **Default scheduler**: Built-in `kube-scheduler` (name: `default-scheduler`)
- **Custom scheduler**: Additional scheduler with custom logic or configuration
- **schedulerName**: Pod field specifying which scheduler to use
- **Leader election**: Multiple scheduler instances coordinate via leader election
- **Scheduling framework**: Plugin-based architecture for extending scheduler
- **Independent operation**: Schedulers operate independently and watch for their Pods

---

## How Multiple Schedulers Work

### Architecture

```
┌─────────────────────────────────────────────────┐
│              Kubernetes API Server              │
└───────────┬─────────────────────┬───────────────┘
            │                     │
            │ Watch Pods          │ Watch Pods
            │ (schedulerName:     │ (schedulerName:
            │  default-scheduler) │  custom-scheduler)
            │                     │
            ▼                     ▼
┌─────────────────────┐  ┌──────────────────────┐
│  Default Scheduler  │  │  Custom Scheduler    │
│  (kube-scheduler)   │  │  (my-scheduler)      │
└─────────────────────┘  └──────────────────────┘
            │                     │
            │ Bind to Node        │ Bind to Node
            ▼                     ▼
┌──────────────────────────────────────────────────┐
│                   Worker Nodes                    │
└──────────────────────────────────────────────────┘
```

### Scheduling Flow

1. **Pod created**: User creates Pod with `schedulerName` field
2. **Scheduler watch**: Scheduler with matching name watches the Pod
3. **Scheduling cycle**: Scheduler runs filtering and scoring
4. **Binding**: Scheduler binds Pod to selected node via API server
5. **Kubelet execution**: Kubelet on target node starts the Pod

---

## Default Scheduler

### View Default Scheduler

```bash
# Check default scheduler Pod
kubectl get pods -n kube-system | grep scheduler

# Output:
# kube-scheduler-master-node   1/1   Running   0   10d

# Describe default scheduler
kubectl describe pod kube-scheduler-master-node -n kube-system

# Check scheduler configuration
kubectl get configmap -n kube-system | grep scheduler
```

### Default Scheduler Name

```bash
# Default scheduler name
default-scheduler
```

Pods without `schedulerName` use `default-scheduler` automatically.

---

## Deploying a Custom Scheduler

### Method 1: Deploy as a Pod (Static Pod)

```yaml
# /etc/kubernetes/manifests/my-scheduler.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-scheduler
  namespace: kube-system
  labels:
    component: my-scheduler
spec:
  containers:
  - name: kube-scheduler
    image: registry.k8s.io/kube-scheduler:v1.28.0
    command:
    - kube-scheduler
    - --authentication-kubeconfig=/etc/kubernetes/scheduler.conf
    - --authorization-kubeconfig=/etc/kubernetes/scheduler.conf
    - --bind-address=127.0.0.1
    - --kubeconfig=/etc/kubernetes/scheduler.conf
    - --leader-elect=false  # Disable if single instance
    - --scheduler-name=my-scheduler  # Custom scheduler name
    - --port=10260
    livenessProbe:
      httpGet:
        path: /healthz
        port: 10260
      initialDelaySeconds: 15
    volumeMounts:
    - name: kubeconfig
      mountPath: /etc/kubernetes/scheduler.conf
      readOnly: true
  volumes:
  - name: kubeconfig
    hostPath:
      path: /etc/kubernetes/scheduler.conf
      type: FileOrCreate
```

```bash
# Create static Pod (kubelet will start it)
sudo cp my-scheduler.yaml /etc/kubernetes/manifests/

# Verify scheduler is running
kubectl get pods -n kube-system | grep my-scheduler
```

### Method 2: Deploy as a Deployment

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-scheduler
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: my-scheduler-as-kube-scheduler
subjects:
- kind: ServiceAccount
  name: my-scheduler
  namespace: kube-system
roleRef:
  kind: ClusterRole
  name: system:kube-scheduler
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: my-scheduler-as-volume-scheduler
subjects:
- kind: ServiceAccount
  name: my-scheduler
  namespace: kube-system
roleRef:
  kind: ClusterRole
  name: system:volume-scheduler
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-scheduler
  namespace: kube-system
  labels:
    component: my-scheduler
spec:
  replicas: 1
  selector:
    matchLabels:
      component: my-scheduler
  template:
    metadata:
      labels:
        component: my-scheduler
    spec:
      serviceAccountName: my-scheduler
      containers:
      - name: kube-scheduler
        image: registry.k8s.io/kube-scheduler:v1.28.0
        command:
        - kube-scheduler
        - --authentication-kubeconfig=/etc/kubernetes/scheduler.conf
        - --authorization-kubeconfig=/etc/kubernetes/scheduler.conf
        - --config=/etc/kubernetes/my-scheduler-config.yaml
        - --scheduler-name=my-scheduler
        - --leader-elect=true
        - --leader-elect-resource-name=my-scheduler
        - --leader-elect-resource-namespace=kube-system
        volumeMounts:
        - name: config
          mountPath: /etc/kubernetes
          readOnly: true
      volumes:
      - name: config
        configMap:
          name: my-scheduler-config
```

### Method 3: Custom Scheduler with Configuration

```yaml
# ConfigMap for scheduler configuration
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-scheduler-config
  namespace: kube-system
data:
  my-scheduler-config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    leaderElection:
      leaderElect: true
      resourceName: my-scheduler
      resourceNamespace: kube-system
    profiles:
    - schedulerName: my-scheduler
      plugins:
        score:
          disabled:
          - name: NodeResourcesBalancedAllocation
          enabled:
          - name: NodeResourcesLeastAllocated
            weight: 1
```

```bash
# Apply configuration
kubectl apply -f scheduler-configmap.yaml
kubectl apply -f my-scheduler-deployment.yaml

# Verify deployment
kubectl get deployments -n kube-system | grep my-scheduler
kubectl get pods -n kube-system | grep my-scheduler
```

---

## Using Custom Scheduler in Pods

### Pod with Custom Scheduler

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-custom-scheduler
spec:
  schedulerName: my-scheduler  # Specify custom scheduler
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

```bash
# Create Pod
kubectl apply -f pod-custom-scheduler.yaml

# Check which scheduler was used
kubectl get pod nginx-custom-scheduler -o jsonpath='{.spec.schedulerName}'
# Output: my-scheduler

# Check events to see scheduler activity
kubectl describe pod nginx-custom-scheduler | grep -A 5 Events
```

### Deployment with Custom Scheduler

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app-custom-scheduler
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
      schedulerName: my-scheduler  # All replicas use custom scheduler
      containers:
      - name: nginx
        image: nginx:latest
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
```

### StatefulSet with Custom Scheduler

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: database-custom-scheduler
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
      schedulerName: my-scheduler
      containers:
      - name: postgres
        image: postgres:14
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
```

### DaemonSet with Custom Scheduler

**Note**: DaemonSets ignore `schedulerName` and use the default DaemonSet controller for scheduling.

```yaml
# DaemonSets do NOT use custom schedulers
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: monitoring-agent
spec:
  selector:
    matchLabels:
      app: monitoring
  template:
    metadata:
      labels:
        app: monitoring
    spec:
      # schedulerName is ignored for DaemonSets
      containers:
      - name: agent
        image: monitoring-agent:latest
```

---

## Practical Examples

### Example 1: GPU Workload Scheduler

```yaml
# Custom scheduler for GPU workloads
apiVersion: v1
kind: ConfigMap
metadata:
  name: gpu-scheduler-config
  namespace: kube-system
data:
  gpu-scheduler-config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
    - schedulerName: gpu-scheduler
      plugins:
        filter:
          enabled:
          - name: NodeResourcesFit
        score:
          enabled:
          - name: NodeResourcesBalancedAllocation
            weight: 1

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gpu-scheduler
  namespace: kube-system
spec:
  replicas: 1
  selector:
    matchLabels:
      component: gpu-scheduler
  template:
    metadata:
      labels:
        component: gpu-scheduler
    spec:
      serviceAccountName: my-scheduler
      containers:
      - name: kube-scheduler
        image: registry.k8s.io/kube-scheduler:v1.28.0
        command:
        - kube-scheduler
        - --config=/etc/kubernetes/gpu-scheduler-config.yaml
        - --scheduler-name=gpu-scheduler
        volumeMounts:
        - name: config
          mountPath: /etc/kubernetes
      volumes:
      - name: config
        configMap:
          name: gpu-scheduler-config

---
# GPU workload using custom scheduler
apiVersion: v1
kind: Pod
metadata:
  name: ml-training
spec:
  schedulerName: gpu-scheduler
  containers:
  - name: training
    image: tensorflow/tensorflow:latest-gpu
    resources:
      limits:
        nvidia.com/gpu: 2
```

### Example 2: Batch Job Scheduler

```yaml
# Scheduler optimized for batch workloads
apiVersion: v1
kind: ConfigMap
metadata:
  name: batch-scheduler-config
  namespace: kube-system
data:
  batch-scheduler-config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
    - schedulerName: batch-scheduler
      plugins:
        score:
          enabled:
          - name: NodeResourcesLeastAllocated
            weight: 10  # Prefer nodes with most available resources

---
# Batch job using custom scheduler
apiVersion: batch/v1
kind: Job
metadata:
  name: data-processing
spec:
  parallelism: 10
  completions: 100
  template:
    spec:
      schedulerName: batch-scheduler
      restartPolicy: OnFailure
      containers:
      - name: processor
        image: data-processor:latest
        resources:
          requests:
            memory: "4Gi"
            cpu: "2000m"
```

### Example 3: Multi-Tenant Scheduler

```yaml
# Scheduler for Tenant A (guaranteed resources)
apiVersion: v1
kind: ConfigMap
metadata:
  name: tenant-a-scheduler-config
  namespace: kube-system
data:
  config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
    - schedulerName: tenant-a-scheduler
      plugins:
        preFilter:
          enabled:
          - name: NodeResourcesFit

---
# Tenant A deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tenant-a-app
  namespace: tenant-a
spec:
  replicas: 5
  selector:
    matchLabels:
      tenant: tenant-a
  template:
    metadata:
      labels:
        tenant: tenant-a
    spec:
      schedulerName: tenant-a-scheduler
      containers:
      - name: app
        image: tenant-a-app:latest
```

### Example 4: Development vs Production Schedulers

```yaml
# Production scheduler (strict requirements)
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: prod-scheduler-config
  namespace: kube-system
data:
  config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
    - schedulerName: prod-scheduler

---
# Development scheduler (flexible)
apiVersion: v1
kind: ConfigMap
metadata:
  name: dev-scheduler-config
  namespace: kube-system
data:
  config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
    - schedulerName: dev-scheduler

---
# Production deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prod-api
  namespace: production
spec:
  replicas: 10
  selector:
    matchLabels:
      env: prod
  template:
    metadata:
      labels:
        env: prod
    spec:
      schedulerName: prod-scheduler
      containers:
      - name: api
        image: api:prod

---
# Development deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dev-api
  namespace: development
spec:
  replicas: 2
  selector:
    matchLabels:
      env: dev
  template:
    metadata:
      labels:
        env: dev
    spec:
      schedulerName: dev-scheduler
      containers:
      - name: api
        image: api:dev
```

### Example 5: Scheduler with Custom Plugins

```yaml
# Scheduler with custom scoring logic
apiVersion: v1
kind: ConfigMap
metadata:
  name: custom-score-scheduler-config
  namespace: kube-system
data:
  config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
    - schedulerName: custom-score-scheduler
      plugins:
        score:
          disabled:
          - name: NodeResourcesBalancedAllocation
          - name: ImageLocality
          enabled:
          - name: NodeResourcesLeastAllocated
            weight: 5
          - name: NodeAffinity
            weight: 3
          - name: InterPodAffinity
            weight: 2
```

---

## Checking Scheduler Assignment

### View Scheduler for Pod

```bash
# Check which scheduler is assigned
kubectl get pod <pod-name> -o jsonpath='{.spec.schedulerName}'

# Check which node Pod was scheduled to
kubectl get pod <pod-name> -o jsonpath='{.spec.nodeName}'

# Full Pod details
kubectl get pod <pod-name> -o yaml | grep schedulerName
```

### View Scheduler Events

```bash
# Check scheduling events
kubectl describe pod <pod-name> | grep -A 10 Events

# Look for:
# Successfully assigned default/pod-name to node-1 by my-scheduler

# View all scheduling events
kubectl get events --all-namespaces | grep Scheduled

# Filter by scheduler
kubectl get events --all-namespaces | grep "my-scheduler"
```

### List Pods by Scheduler

```bash
# List all Pods with their schedulers
kubectl get pods -A -o custom-columns=\
NAME:.metadata.name,\
NAMESPACE:.metadata.namespace,\
SCHEDULER:.spec.schedulerName,\
NODE:.spec.nodeName

# Count Pods per scheduler
kubectl get pods -A -o json | \
  jq -r '.items[].spec.schedulerName' | \
  sort | uniq -c
```

---

## Monitoring Schedulers

### Check Scheduler Logs

```bash
# Default scheduler logs
kubectl logs -n kube-system kube-scheduler-master-node

# Custom scheduler logs
kubectl logs -n kube-system -l component=my-scheduler

# Follow logs
kubectl logs -n kube-system -l component=my-scheduler -f

# Filter for specific Pod
kubectl logs -n kube-system my-scheduler | grep "pod-name"
```

### Scheduler Metrics

```bash
# Check scheduler metrics (if metrics-server installed)
kubectl top pod -n kube-system | grep scheduler

# Port-forward to scheduler metrics endpoint
kubectl port-forward -n kube-system my-scheduler-pod 10259:10259

# Query metrics
curl http://localhost:10259/metrics
```

### Scheduler Health

```bash
# Check scheduler Pod status
kubectl get pods -n kube-system | grep scheduler

# Health check
kubectl get --raw /healthz

# Scheduler componentstatus (deprecated but may work)
kubectl get componentstatus
```

---

## Leader Election

When running multiple replicas of a scheduler, enable leader election:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-scheduler
  namespace: kube-system
spec:
  replicas: 3  # Multiple replicas for HA
  selector:
    matchLabels:
      component: my-scheduler
  template:
    metadata:
      labels:
        component: my-scheduler
    spec:
      serviceAccountName: my-scheduler
      containers:
      - name: kube-scheduler
        image: registry.k8s.io/kube-scheduler:v1.28.0
        command:
        - kube-scheduler
        - --scheduler-name=my-scheduler
        - --leader-elect=true  # Enable leader election
        - --leader-elect-resource-name=my-scheduler  # Unique name
        - --leader-elect-resource-namespace=kube-system
        - --leader-elect-lease-duration=15s
        - --leader-elect-renew-deadline=10s
        - --leader-elect-retry-period=2s
```

```bash
# Check leader election lease
kubectl get lease -n kube-system my-scheduler

# Describe lease to see current leader
kubectl describe lease -n kube-system my-scheduler
```

---

## RBAC for Custom Scheduler

### Required Permissions

```yaml
# ServiceAccount
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-scheduler
  namespace: kube-system

---
# ClusterRoleBinding for scheduler permissions
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: my-scheduler-as-kube-scheduler
subjects:
- kind: ServiceAccount
  name: my-scheduler
  namespace: kube-system
roleRef:
  kind: ClusterRole
  name: system:kube-scheduler  # Built-in role
  apiGroup: rbac.authorization.k8s.io

---
# ClusterRoleBinding for volume scheduling
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: my-scheduler-as-volume-scheduler
subjects:
- kind: ServiceAccount
  name: my-scheduler
  namespace: kube-system
roleRef:
  kind: ClusterRole
  name: system:volume-scheduler  # Built-in role
  apiGroup: rbac.authorization.k8s.io

---
# RoleBinding for leader election in kube-system
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-scheduler-leader-election
  namespace: kube-system
subjects:
- kind: ServiceAccount
  name: my-scheduler
  namespace: kube-system
roleRef:
  kind: Role
  name: extension-apiserver-authentication-reader
  apiGroup: rbac.authorization.k8s.io
```

### Verify RBAC

```bash
# Check ServiceAccount
kubectl get sa my-scheduler -n kube-system

# Check ClusterRoleBindings
kubectl get clusterrolebinding | grep my-scheduler

# Test permissions
kubectl auth can-i get pods --as=system:serviceaccount:kube-system:my-scheduler
kubectl auth can-i create bindings --as=system:serviceaccount:kube-system:my-scheduler
```

---

## Troubleshooting

### Pod Stuck in Pending (Custom Scheduler)

```bash
# Check Pod status
kubectl describe pod <pod-name>

# Look for:
# Warning  FailedScheduling  ... no nodes available to schedule pods

# Check if scheduler is running
kubectl get pods -n kube-system | grep my-scheduler

# Check scheduler logs
kubectl logs -n kube-system -l component=my-scheduler

# Verify schedulerName is correct
kubectl get pod <pod-name> -o jsonpath='{.spec.schedulerName}'
```

### Scheduler Not Running

```bash
# Check scheduler Pod status
kubectl get pods -n kube-system | grep my-scheduler

# Describe Pod for errors
kubectl describe pod -n kube-system my-scheduler-xxx

# Common issues:
# - Image pull errors
# - RBAC permission issues
# - Configuration errors
# - Missing volumes/ConfigMaps

# Check logs
kubectl logs -n kube-system my-scheduler-xxx
```

### Scheduler Name Mismatch

```bash
# Error: Pod stays pending forever

# Check Pod's scheduler name
kubectl get pod <pod-name> -o jsonpath='{.spec.schedulerName}'
# Output: wrong-scheduler-name

# List available schedulers
kubectl get pods -n kube-system | grep scheduler

# Fix: Update Pod to use correct scheduler
kubectl delete pod <pod-name>
kubectl apply -f pod.yaml  # With correct schedulerName
```

### Multiple Leaders

```bash
# Check if multiple scheduler instances think they're leader

# View lease
kubectl get lease -n kube-system my-scheduler -o yaml

# Should show one holder
# If multiple instances are active, check leader election config
```

### RBAC Permission Denied

```bash
# Scheduler logs show permission errors:
# "User 'system:serviceaccount:kube-system:my-scheduler' cannot create resource 'bindings'"

# Verify RBAC bindings exist
kubectl get clusterrolebinding my-scheduler-as-kube-scheduler

# Re-create if missing
kubectl apply -f scheduler-rbac.yaml

# Restart scheduler
kubectl delete pod -n kube-system -l component=my-scheduler
```

---

## Best Practices

1. **Use unique names**: Each scheduler must have a unique `scheduler-name`
2. **Enable leader election**: For HA deployments with multiple replicas
3. **Proper RBAC**: Grant necessary permissions via ServiceAccount
4. **Monitor logs**: Watch scheduler logs for scheduling decisions
5. **Version compatibility**: Use scheduler image matching cluster version
6. **Default fallback**: Always have default scheduler available
7. **Test thoroughly**: Validate custom scheduler in non-production first
8. **Document purpose**: Clearly document why custom scheduler is needed
9. **Resource limits**: Set resource requests/limits on scheduler Pods
10. **Namespace isolation**: Deploy schedulers in `kube-system` namespace

---

## Comparison: Default vs Custom Scheduler

| Feature | Default Scheduler | Custom Scheduler |
|---------|------------------|------------------|
| **Name** | `default-scheduler` | User-defined (e.g., `my-scheduler`) |
| **Installation** | Built-in | Manual deployment required |
| **Usage** | Automatic (no `schedulerName` needed) | Explicit (`schedulerName: my-scheduler`) |
| **Configuration** | Standard algorithm | Custom plugins/policies |
| **Use case** | General workloads | Specialized requirements |
| **Maintenance** | Managed by Kubernetes | User-managed |
| **RBAC** | Pre-configured | Manual setup required |

---

## Exam Tips

1. **schedulerName field**: Specify custom scheduler in Pod spec
2. **Default behavior**: Pods without `schedulerName` use `default-scheduler`
3. **Scheduler as Pod**: Custom scheduler runs as Pod in `kube-system`
4. **Leader election**: Use `--leader-elect=true` for HA
5. **RBAC required**: Custom scheduler needs ServiceAccount and ClusterRoleBinding
6. **Check events**: Use `kubectl describe pod` to see which scheduler was used
7. **Multiple schedulers**: Can run simultaneously without conflict
8. **DaemonSets exception**: DaemonSets don't use custom schedulers
9. **Static Pod option**: Can deploy scheduler as static Pod in `/etc/kubernetes/manifests/`
10. **Unique names**: Each scheduler must have unique `--scheduler-name`

---

## Quick Commands Reference

```bash
# List schedulers (Pods in kube-system)
kubectl get pods -n kube-system | grep scheduler

# View default scheduler
kubectl describe pod -n kube-system kube-scheduler-master

# Check Pod's scheduler
kubectl get pod <pod-name> -o jsonpath='{.spec.schedulerName}'

# View scheduling events
kubectl describe pod <pod-name> | grep -A 5 Events
kubectl get events | grep Scheduled

# Deploy custom scheduler
kubectl apply -f custom-scheduler.yaml

# Check custom scheduler logs
kubectl logs -n kube-system -l component=my-scheduler

# List Pods by scheduler
kubectl get pods -A -o custom-columns=NAME:.metadata.name,SCHEDULER:.spec.schedulerName

# Check leader election
kubectl get lease -n kube-system my-scheduler
kubectl describe lease -n kube-system my-scheduler

# Delete custom scheduler
kubectl delete deployment my-scheduler -n kube-system
kubectl delete sa my-scheduler -n kube-system
kubectl delete clusterrolebinding my-scheduler-as-kube-scheduler
```

---

## Complete Example: Deploy and Use Custom Scheduler

```bash
# Step 1: Create RBAC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-scheduler
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: my-scheduler-as-kube-scheduler
subjects:
- kind: ServiceAccount
  name: my-scheduler
  namespace: kube-system
roleRef:
  kind: ClusterRole
  name: system:kube-scheduler
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: my-scheduler-as-volume-scheduler
subjects:
- kind: ServiceAccount
  name: my-scheduler
  namespace: kube-system
roleRef:
  kind: ClusterRole
  name: system:volume-scheduler
  apiGroup: rbac.authorization.k8s.io
EOF

# Step 2: Deploy custom scheduler
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-scheduler
  namespace: kube-system
spec:
  replicas: 1
  selector:
    matchLabels:
      component: my-scheduler
  template:
    metadata:
      labels:
        component: my-scheduler
    spec:
      serviceAccountName: my-scheduler
      containers:
      - name: kube-scheduler
        image: registry.k8s.io/kube-scheduler:v1.28.0
        command:
        - kube-scheduler
        - --bind-address=127.0.0.1
        - --leader-elect=false
        - --scheduler-name=my-scheduler
        - --v=2
EOF

# Step 3: Verify scheduler is running
kubectl get pods -n kube-system | grep my-scheduler

# Step 4: Create Pod using custom scheduler
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: nginx-custom
spec:
  schedulerName: my-scheduler
  containers:
  - name: nginx
    image: nginx
EOF

# Step 5: Verify Pod was scheduled by custom scheduler
kubectl get pod nginx-custom -o jsonpath='{.spec.schedulerName}'
kubectl describe pod nginx-custom | grep "Successfully assigned"

# Step 6: Check scheduler logs
kubectl logs -n kube-system -l component=my-scheduler

# Cleanup
kubectl delete pod nginx-custom
kubectl delete deployment my-scheduler -n kube-system
kubectl delete sa my-scheduler -n kube-system
kubectl delete clusterrolebinding my-scheduler-as-kube-scheduler
kubectl delete clusterrolebinding my-scheduler-as-volume-scheduler
```

---

## Related Topics

- [kube_scheduler.md](kube_scheduler.md) – How default scheduler works
- [manual_scheduling.md](manual_scheduling.md) – Manual Pod scheduling without scheduler
- [node_selectors_affinity.md](node_selectors_affinity.md) – Node selection constraints
- [taints_tolerations.md](taints_tolerations.md) – Node taints and Pod tolerations
- [priorityclass.md](priorityclass.md) – Pod priority and preemption

[← Back to CKA Notes](../README.md)
