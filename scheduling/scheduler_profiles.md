# Scheduler Profiles

[← Back to CKA Notes](../README.md)

## Overview

Scheduler profiles are a way to configure the Kubernetes scheduler's behavior through a declarative configuration. Profiles allow you to customize the scheduling process by enabling, disabling, or configuring plugins at various extension points in the scheduling framework. Each profile can define a unique combination of plugins to implement custom scheduling logic.

## Why Scheduler Profiles?

- **Customizable scheduling**: Tailor scheduling logic without writing custom schedulers
- **Plugin-based architecture**: Enable/disable/configure plugins at extension points
- **Multiple profiles**: Run different scheduling policies in one scheduler instance
- **Performance tuning**: Optimize scheduling for specific workload types
- **Extension points**: Hook into different phases of the scheduling cycle
- **Maintainability**: Configure scheduling behavior through YAML instead of code

## Key Concepts

- **Profile**: Named configuration defining plugin behavior at extension points
- **Extension points**: Stages in scheduling where plugins can run
- **Plugins**: Modular components implementing scheduling logic
- **Scheduling cycle**: Filter → Score → Bind phases
- **Binding cycle**: Final phase that binds Pod to Node
- **Framework**: Plugin-based scheduling framework (v1beta1+)

---

## Scheduling Framework Architecture

### Scheduling Phases and Extension Points

```
┌─────────────────────────────────────────────────────────┐
│                    SCHEDULING CYCLE                      │
└─────────────────────────────────────────────────────────┘
                            │
                            ▼
    ┌───────────────────────────────────────┐
    │   1. QueueSort (Extension Point)      │ ← Sort Pods in queue
    │      Plugin: PrioritySort             │
    └───────────────┬───────────────────────┘
                    ▼
    ┌───────────────────────────────────────┐
    │   2. PreFilter (Extension Point)      │ ← Pre-process Pod info
    │      Plugins: NodeResourcesFit,       │
    │               NodePorts, etc.         │
    └───────────────┬───────────────────────┘
                    ▼
    ┌───────────────────────────────────────┐
    │   3. Filter (Extension Point)         │ ← Filter out unsuitable nodes
    │      Plugins: NodeUnschedulable,      │
    │               TaintToleration,        │
    │               NodeResourcesFit, etc.  │
    └───────────────┬───────────────────────┘
                    ▼
    ┌───────────────────────────────────────┐
    │   4. PostFilter (Extension Point)     │ ← Run if no nodes feasible
    │      Plugin: DefaultPreemption        │
    └───────────────┬───────────────────────┘
                    ▼
    ┌───────────────────────────────────────┐
    │   5. PreScore (Extension Point)       │ ← Pre-compute for scoring
    │      Plugins: InterPodAffinity, etc.  │
    └───────────────┬───────────────────────┘
                    ▼
    ┌───────────────────────────────────────┐
    │   6. Score (Extension Point)          │ ← Score each node (0-100)
    │      Plugins: NodeResourcesBalanced,  │
    │               ImageLocality, etc.     │
    └───────────────┬───────────────────────┘
                    ▼
    ┌───────────────────────────────────────┐
    │   7. NormalizeScore (Extension Point) │ ← Normalize scores
    │      (Built-in normalization)         │
    └───────────────┬───────────────────────┘
                    ▼
    ┌───────────────────────────────────────┐
    │   8. Reserve (Extension Point)        │ ← Reserve resources
    │      Plugin: VolumeBinding            │
    └───────────────┬───────────────────────┘
                    ▼
    ┌───────────────────────────────────────┐
    │   9. Permit (Extension Point)         │ ← Approve/deny/wait
    │      (Custom approval logic)          │
    └───────────────┬───────────────────────┘
                    ▼
┌─────────────────────────────────────────────────────────┐
│                     BINDING CYCLE                        │
└─────────────────────────────────────────────────────────┘
                    │
                    ▼
    ┌───────────────────────────────────────┐
    │   10. PreBind (Extension Point)       │ ← Prepare for binding
    │       Plugin: VolumeBinding           │
    └───────────────┬───────────────────────┘
                    ▼
    ┌───────────────────────────────────────┐
    │   11. Bind (Extension Point)          │ ← Bind Pod to Node
    │       Plugin: DefaultBinder           │
    └───────────────┬───────────────────────┘
                    ▼
    ┌───────────────────────────────────────┐
    │   12. PostBind (Extension Point)      │ ← Post-binding actions
    │       (Informational only)            │
    └───────────────────────────────────────┘
```

---

## Extension Points Explained

### 1. QueueSort

**Purpose**: Determines the order of Pods in the scheduling queue

**Default Plugin**: `PrioritySort`

**When**: Before scheduling begins

**Usage**: Sort Pods by priority, creation time, or custom criteria

```yaml
queueSort:
  enabled:
  - name: PrioritySort  # Default: higher priority first
```

---

### 2. PreFilter

**Purpose**: Pre-process Pod information or check cluster-wide prerequisites

**When**: Before filtering nodes

**Usage**: 
- Cache Pod requirements
- Pre-compute affinity/anti-affinity data
- Early rejection if impossible to schedule

**Example Plugins**:
- `NodeResourcesFit`: Pre-check resource requirements
- `NodePorts`: Pre-check port availability
- `InterPodAffinity`: Pre-compute affinity terms

```yaml
preFilter:
  enabled:
  - name: NodeResourcesFit
  - name: NodePorts
  - name: InterPodAffinity
```

---

### 3. Filter

**Purpose**: Eliminate nodes that cannot run the Pod (feasibility check)

**When**: After PreFilter, evaluates each node

**Return**: Pass or Fail for each node

**Usage**: Remove unsuitable nodes based on:
- Resource availability
- Taints/tolerations
- Node selectors
- Affinity/anti-affinity
- Volume constraints

**Example Plugins**:
- `NodeUnschedulable`: Filter unschedulable nodes
- `NodeName`: Match nodeName field
- `TaintToleration`: Check taints/tolerations
- `NodeResourcesFit`: Check CPU/memory
- `NodePorts`: Check port conflicts
- `NodeAffinity`: Check node affinity
- `VolumeBinding`: Check volume availability
- `PodTopologySpread`: Check topology spread constraints

```yaml
filter:
  enabled:
  - name: NodeUnschedulable
  - name: TaintToleration
  - name: NodeResourcesFit
  - name: NodePorts
  - name: NodeAffinity
  - name: VolumeBinding
  - name: PodTopologySpread
```

---

### 4. PostFilter

**Purpose**: Run when no feasible nodes found (typically for preemption)

**When**: After Filter, if all nodes filtered out

**Usage**:
- Trigger preemption
- Try to make room for Pod
- Nominate lower-priority Pods for eviction

**Default Plugin**: `DefaultPreemption`

```yaml
postFilter:
  enabled:
  - name: DefaultPreemption
```

---

### 5. PreScore

**Purpose**: Pre-computation work for scoring phase

**When**: Before scoring nodes

**Usage**:
- Share state between Score plugins
- Pre-calculate data needed by multiple Score plugins

**Example Plugins**:
- `InterPodAffinity`: Pre-compute affinity scores
- `PodTopologySpread`: Pre-calculate spread data

```yaml
preScore:
  enabled:
  - name: InterPodAffinity
  - name: PodTopologySpread
```

---

### 6. Score

**Purpose**: Rank remaining nodes (0-100) to find best fit

**When**: After filtering, for each feasible node

**Return**: Score between 0 (worst) and 100 (best)

**Usage**: Prioritize nodes based on:
- Resource balance
- Data locality
- Affinity preferences
- Spread constraints

**Example Plugins**:
- `NodeResourcesBalancedAllocation`: Balance CPU/memory usage
- `NodeResourcesLeastAllocated`: Prefer nodes with most free resources
- `ImageLocality`: Prefer nodes with image already pulled
- `InterPodAffinity`: Score based on affinity rules
- `NodeAffinity`: Score based on node affinity preferences
- `PodTopologySpread`: Spread Pods evenly
- `TaintToleration`: Prefer nodes without taints

**Weight**: Each plugin has a weight (default: 1)

```yaml
score:
  enabled:
  - name: NodeResourcesBalancedAllocation
    weight: 1
  - name: ImageLocality
    weight: 1
  - name: InterPodAffinity
    weight: 2
  - name: NodeAffinity
    weight: 2
```

**Final Score Calculation**:
```
Node Score = (Plugin1 Score × Weight1) + (Plugin2 Score × Weight2) + ...
```

---

### 7. NormalizeScore

**Purpose**: Normalize scores to 0-100 range

**When**: After Score plugins

**Usage**: Ensure all scores are comparable

**Note**: Usually handled automatically by framework

---

### 8. Reserve

**Purpose**: Reserve resources before binding (can be reverted)

**When**: After node selection, before binding

**Usage**:
- Reserve volumes
- Reserve resources
- Maintain state for rollback

**Example Plugins**:
- `VolumeBinding`: Reserve PVs for Pod

```yaml
reserve:
  enabled:
  - name: VolumeBinding
```

**Note**: If binding fails, `Unreserve` is called to rollback

---

### 9. Permit

**Purpose**: Approve, deny, or wait for binding

**When**: After Reserve, before Bind

**Return**: 
- **Approve**: Continue to binding
- **Deny**: Reject binding
- **Wait**: Wait for external approval (timeout configurable)

**Usage**:
- External approval workflows
- Quota enforcement
- Custom gating logic

```yaml
permit:
  enabled:
  - name: CustomApprovalPlugin
```

---

### 10. PreBind

**Purpose**: Perform work before binding Pod to Node

**When**: Before Bind

**Usage**:
- Mount volumes
- Prepare network
- Set up resources

**Example Plugins**:
- `VolumeBinding`: Provision and bind volumes

```yaml
preBind:
  enabled:
  - name: VolumeBinding
```

---

### 11. Bind

**Purpose**: Bind Pod to Node via API

**When**: Final step of scheduling

**Usage**: Write binding to API server

**Default Plugin**: `DefaultBinder`

**Note**: Only ONE Bind plugin runs (first successful)

```yaml
bind:
  enabled:
  - name: DefaultBinder
```

---

### 12. PostBind

**Purpose**: Informational actions after successful binding

**When**: After Bind succeeds

**Usage**:
- Send notifications
- Update metrics
- Cleanup

**Note**: Failures here don't affect binding

```yaml
postBind:
  enabled:
  - name: CustomNotificationPlugin
```

---

## Scheduler Configuration

### Basic Scheduler Profile

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: default-scheduler
  plugins:
    # QueueSort: determines Pod order in queue
    queueSort:
      enabled:
      - name: PrioritySort
    
    # PreFilter: pre-process Pod info
    preFilter:
      enabled:
      - name: NodeResourcesFit
      - name: NodePorts
      - name: InterPodAffinity
    
    # Filter: eliminate unsuitable nodes
    filter:
      enabled:
      - name: NodeUnschedulable
      - name: NodeName
      - name: TaintToleration
      - name: NodeAffinity
      - name: NodePorts
      - name: NodeResourcesFit
      - name: VolumeBinding
      - name: PodTopologySpread
    
    # PostFilter: handle no feasible nodes (preemption)
    postFilter:
      enabled:
      - name: DefaultPreemption
    
    # PreScore: pre-compute for scoring
    preScore:
      enabled:
      - name: InterPodAffinity
      - name: PodTopologySpread
    
    # Score: rank feasible nodes
    score:
      enabled:
      - name: NodeResourcesBalancedAllocation
        weight: 1
      - name: ImageLocality
        weight: 1
      - name: InterPodAffinity
        weight: 1
      - name: NodeAffinity
        weight: 1
      - name: PodTopologySpread
        weight: 2
      - name: TaintToleration
        weight: 1
    
    # Reserve: reserve resources
    reserve:
      enabled:
      - name: VolumeBinding
    
    # PreBind: prepare for binding
    preBind:
      enabled:
      - name: VolumeBinding
    
    # Bind: bind Pod to Node
    bind:
      enabled:
      - name: DefaultBinder
```

---

## Customizing Plugins

### Disable a Plugin

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: custom-scheduler
  plugins:
    score:
      disabled:
      - name: NodeResourcesBalancedAllocation  # Disable balancing
      enabled:
      - name: NodeResourcesLeastAllocated  # Prefer least allocated
        weight: 1
```

### Change Plugin Weight

```yaml
score:
  enabled:
  - name: NodeResourcesBalancedAllocation
    weight: 5  # Increase importance (default: 1)
  - name: ImageLocality
    weight: 10  # Heavily favor image locality
  - name: InterPodAffinity
    weight: 2
```

### Configure Plugin Arguments

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: custom-scheduler
  plugins:
    score:
      enabled:
      - name: NodeResourcesLeastAllocated
        weight: 1
  pluginConfig:
  - name: NodeResourcesLeastAllocated
    args:
      resources:
      - name: cpu
        weight: 1
      - name: memory
        weight: 1
      - name: nvidia.com/gpu
        weight: 5  # GPU weight higher
```

### Multiple Profiles in One Scheduler

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
# Profile 1: Default scheduler
- schedulerName: default-scheduler
  plugins:
    score:
      enabled:
      - name: NodeResourcesBalancedAllocation
        weight: 1

# Profile 2: GPU scheduler
- schedulerName: gpu-scheduler
  plugins:
    score:
      enabled:
      - name: NodeResourcesLeastAllocated
        weight: 10
      disabled:
      - name: NodeResourcesBalancedAllocation

# Profile 3: Batch scheduler
- schedulerName: batch-scheduler
  plugins:
    score:
      enabled:
      - name: NodeResourcesLeastAllocated
        weight: 1
      - name: ImageLocality
        weight: 5
```

---

## Common Plugins Reference

### Filter Plugins

| Plugin | Purpose | Configuration |
|--------|---------|---------------|
| `NodeUnschedulable` | Filter unschedulable nodes | None |
| `NodeName` | Match Pod's nodeName | None |
| `TaintToleration` | Check taints/tolerations | None |
| `NodeAffinity` | Check node affinity rules | None |
| `NodePorts` | Check port availability | None |
| `NodeResourcesFit` | Check CPU/memory fit | `ignoredResources`, `ignoredResourceGroups` |
| `VolumeBinding` | Check volume constraints | `bindTimeoutSeconds` |
| `VolumeRestrictions` | Check volume zone/topology | None |
| `VolumeZone` | Check volume zone match | None |
| `PodTopologySpread` | Check topology spread | None |
| `InterPodAffinity` | Check Pod affinity/anti-affinity | None |
| `NodeVolumeLimits` | Check volume count limits | None |

### Score Plugins

| Plugin | Purpose | Weight | Configuration |
|--------|---------|--------|---------------|
| `NodeResourcesBalancedAllocation` | Balance resource usage | 1 | `resources` |
| `NodeResourcesLeastAllocated` | Prefer least allocated | 1 | `resources` |
| `ImageLocality` | Prefer nodes with image | 1 | None |
| `InterPodAffinity` | Score by affinity rules | 1 | `hardPodAffinityWeight` |
| `NodeAffinity` | Score by node affinity | 1 | None |
| `PodTopologySpread` | Spread Pods evenly | 2 | `defaultConstraints`, `defaultingType` |
| `TaintToleration` | Prefer untainted nodes | 1 | None |
| `NodeResourcesMostAllocated` | Prefer most allocated (bin packing) | 1 | `resources` |

---

## Practical Examples

### Example 1: CPU-Optimized Scheduler

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: cpu-optimized
  plugins:
    score:
      disabled:
      - name: NodeResourcesBalancedAllocation
      enabled:
      - name: NodeResourcesLeastAllocated
        weight: 10
  pluginConfig:
  - name: NodeResourcesLeastAllocated
    args:
      resources:
      - name: cpu
        weight: 10  # Heavily prioritize CPU
      - name: memory
        weight: 1
```

### Example 2: Memory-Optimized Scheduler

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: memory-optimized
  plugins:
    score:
      enabled:
      - name: NodeResourcesLeastAllocated
        weight: 10
  pluginConfig:
  - name: NodeResourcesLeastAllocated
    args:
      resources:
      - name: memory
        weight: 10  # Heavily prioritize memory
      - name: cpu
        weight: 1
```

### Example 3: Bin Packing (Pack Tightly)

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: bin-packing
  plugins:
    score:
      disabled:
      - name: NodeResourcesBalancedAllocation
      - name: NodeResourcesLeastAllocated
      enabled:
      - name: NodeResourcesMostAllocated  # Pack nodes tightly
        weight: 10
```

### Example 4: Locality-Aware Scheduler

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: locality-aware
  plugins:
    score:
      enabled:
      - name: ImageLocality
        weight: 10  # Strongly prefer image locality
      - name: NodeAffinity
        weight: 5
      - name: InterPodAffinity
        weight: 5
      - name: NodeResourcesBalancedAllocation
        weight: 1
```

### Example 5: GPU Scheduler with Custom Resources

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: gpu-scheduler
  plugins:
    score:
      enabled:
      - name: NodeResourcesLeastAllocated
        weight: 10
  pluginConfig:
  - name: NodeResourcesLeastAllocated
    args:
      resources:
      - name: nvidia.com/gpu
        weight: 100  # GPU is most important
      - name: cpu
        weight: 5
      - name: memory
        weight: 5
```

### Example 6: Topology-Aware Scheduler

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: topology-aware
  plugins:
    score:
      enabled:
      - name: PodTopologySpread
        weight: 10  # Strong topology spreading
      - name: InterPodAffinity
        weight: 5
  pluginConfig:
  - name: PodTopologySpread
    args:
      defaultConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: ScheduleAnyway
      - maxSkew: 2
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: ScheduleAnyway
```

### Example 7: Disable Preemption

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: no-preemption
  plugins:
    postFilter:
      disabled:
      - name: DefaultPreemption  # Disable preemption
```

### Example 8: Custom Filter and Score

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: custom-logic
  plugins:
    # Custom filtering
    filter:
      enabled:
      - name: NodeUnschedulable
      - name: TaintToleration
      - name: NodeResourcesFit
      # Disable others for simplicity
      disabled:
      - name: NodePorts
      - name: VolumeBinding
      - name: PodTopologySpread
    
    # Custom scoring
    score:
      enabled:
      - name: NodeResourcesLeastAllocated
        weight: 20
      - name: ImageLocality
        weight: 10
      disabled:
      - name: NodeResourcesBalancedAllocation
      - name: InterPodAffinity
      - name: PodTopologySpread
```

---

## Plugin Configuration Examples

### NodeResourcesFit Configuration

```yaml
pluginConfig:
- name: NodeResourcesFit
  args:
    ignoredResources:
    - "example.com/special-resource"  # Ignore this resource
    ignoredResourceGroups:
    - "example.com"  # Ignore all resources from this group
```

### PodTopologySpread Configuration

```yaml
pluginConfig:
- name: PodTopologySpread
  args:
    defaultConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule
    - maxSkew: 3
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: ScheduleAnyway
    defaultingType: List  # or System
```

### InterPodAffinity Configuration

```yaml
pluginConfig:
- name: InterPodAffinity
  args:
    hardPodAffinityWeight: 10  # Weight for hard affinity (default: 1)
```

### VolumeBinding Configuration

```yaml
pluginConfig:
- name: VolumeBinding
  args:
    bindTimeoutSeconds: 600  # Timeout for volume binding (default: 600)
```

---

## Deploying Scheduler with Custom Profile

### Step 1: Create ConfigMap with Profile

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: scheduler-config
  namespace: kube-system
data:
  scheduler-config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
    - schedulerName: custom-scheduler
      plugins:
        score:
          disabled:
          - name: NodeResourcesBalancedAllocation
          enabled:
          - name: NodeResourcesLeastAllocated
            weight: 10
          - name: ImageLocality
            weight: 5
```

### Step 2: Deploy Scheduler Using ConfigMap

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: custom-scheduler
  namespace: kube-system
spec:
  replicas: 1
  selector:
    matchLabels:
      component: custom-scheduler
  template:
    metadata:
      labels:
        component: custom-scheduler
    spec:
      serviceAccountName: custom-scheduler
      containers:
      - name: kube-scheduler
        image: registry.k8s.io/kube-scheduler:v1.28.0
        command:
        - kube-scheduler
        - --config=/etc/kubernetes/scheduler-config.yaml
        - --v=2
        volumeMounts:
        - name: config
          mountPath: /etc/kubernetes
          readOnly: true
      volumes:
      - name: config
        configMap:
          name: scheduler-config
```

### Step 3: Use Custom Scheduler

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
spec:
  schedulerName: custom-scheduler
  containers:
  - name: nginx
    image: nginx
```

---

## Debugging Scheduler Profiles

### View Scheduler Configuration

```bash
# If scheduler uses ConfigMap
kubectl get configmap scheduler-config -n kube-system -o yaml

# Describe scheduler Pod
kubectl describe pod -n kube-system custom-scheduler-xxx

# Check scheduler logs for plugin activity
kubectl logs -n kube-system custom-scheduler-xxx | grep -i plugin
```

### Enable Verbose Logging

```yaml
# In scheduler deployment
command:
- kube-scheduler
- --config=/etc/kubernetes/scheduler-config.yaml
- --v=5  # Verbose level 0-10 (10 = most verbose)
```

```bash
# Watch logs for detailed plugin execution
kubectl logs -n kube-system custom-scheduler-xxx -f | grep -E '(Filter|Score|Bind)'
```

### Example Log Output

```
I1112 Filtering nodes for pod default/test-pod
I1112 [NodeUnschedulable] Node node-1: passed
I1112 [TaintToleration] Node node-1: passed
I1112 [NodeResourcesFit] Node node-1: passed
I1112 Scoring nodes for pod default/test-pod
I1112 [NodeResourcesLeastAllocated] Node node-1: score 85
I1112 [ImageLocality] Node node-1: score 0
I1112 Final score for node-1: 85
I1112 Binding pod default/test-pod to node-1
```

---

## Performance Tuning

### Reduce Scoring Overhead

```yaml
# Disable expensive scoring plugins
score:
  disabled:
  - name: InterPodAffinity  # Can be expensive
  - name: ImageLocality     # Requires image inspection
  enabled:
  - name: NodeResourcesLeastAllocated
    weight: 1
```

### Optimize for Speed

```yaml
# Minimal plugins for fast scheduling
profiles:
- schedulerName: fast-scheduler
  plugins:
    filter:
      enabled:
      - name: NodeUnschedulable
      - name: NodeResourcesFit
    score:
      enabled:
      - name: NodeResourcesLeastAllocated
        weight: 1
```

### Percentages of Nodes to Score

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
percentageOfNodesToScore: 50  # Score only 50% of nodes (default: 50)
profiles:
- schedulerName: default-scheduler
```

---

## Troubleshooting

### Plugin Not Running

```bash
# Check scheduler configuration
kubectl get configmap -n kube-system scheduler-config -o yaml

# Verify plugin is enabled in profile
# Check logs for plugin errors
kubectl logs -n kube-system scheduler-pod | grep "plugin-name"
```

### Pod Not Scheduled (Filter Issue)

```bash
# Check Pod events
kubectl describe pod <pod-name>

# Look for filter failures:
# "0/3 nodes are available: 3 Insufficient cpu."

# Enable verbose logging to see which plugin filtered nodes
kubectl logs -n kube-system scheduler-pod -f | grep Filter
```

### Unexpected Node Selection (Score Issue)

```bash
# Check scoring in logs
kubectl logs -n kube-system scheduler-pod | grep Score

# Review plugin weights
kubectl get configmap scheduler-config -n kube-system -o yaml

# Verify plugin configuration
```

### Configuration Syntax Error

```bash
# Scheduler won't start with invalid config

# Check Pod status
kubectl get pods -n kube-system | grep scheduler

# Check logs for validation errors
kubectl logs -n kube-system scheduler-pod

# Common errors:
# - Invalid API version
# - Unknown plugin name
# - Invalid plugin arguments
# - YAML syntax errors
```

---

## Best Practices

1. **Start with defaults**: Modify default configuration incrementally
2. **Test in non-production**: Validate custom profiles before production use
3. **Use weights carefully**: Small weight differences (1-10) usually sufficient
4. **Monitor performance**: Track scheduling latency with custom plugins
5. **Document profiles**: Clearly document why each customization was made
6. **Version configuration**: Store scheduler configs in version control
7. **Enable verbose logs**: Use for debugging, disable in production
8. **Validate plugins**: Ensure plugin names are correct and supported
9. **Consider trade-offs**: More plugins = more latency
10. **Profile per workload**: Create specific profiles for different workload types

---

## Exam Tips

1. **Extension points**: Know the order (QueueSort → PreFilter → Filter → PostFilter → PreScore → Score → Reserve → Permit → PreBind → Bind → PostBind)
2. **Filter vs Score**: Filter eliminates nodes, Score ranks them
3. **Plugin weights**: Only apply to Score plugins
4. **Profile configuration**: Use `KubeSchedulerConfiguration` API
5. **Multiple profiles**: One scheduler can run multiple profiles
6. **Default plugins**: Know common plugins (NodeResourcesFit, TaintToleration, etc.)
7. **ConfigMap deployment**: Scheduler config often via ConfigMap
8. **schedulerName**: Pod specifies profile via `schedulerName` field
9. **Bind plugin**: Only ONE Bind plugin runs (first successful)
10. **PostBind failures**: Don't affect binding (informational only)

---

## Quick Commands Reference

```bash
# View scheduler configuration
kubectl get configmap -n kube-system scheduler-config -o yaml

# Check scheduler logs
kubectl logs -n kube-system -l component=kube-scheduler

# Enable verbose logging (edit deployment/pod)
--v=5

# Check Pod's scheduler
kubectl get pod <pod-name> -o jsonpath='{.spec.schedulerName}'

# View scheduling events
kubectl describe pod <pod-name> | grep -A 10 Events

# Check which plugins ran (in logs)
kubectl logs -n kube-system scheduler-pod | grep -E '(Filter|Score|Bind)'

# Deploy scheduler with custom config
kubectl apply -f scheduler-configmap.yaml
kubectl apply -f scheduler-deployment.yaml

# Update scheduler configuration
kubectl edit configmap scheduler-config -n kube-system
kubectl rollout restart deployment custom-scheduler -n kube-system
```

---

## Complete Example: Production Setup

```yaml
# Complete scheduler configuration with multiple profiles
apiVersion: v1
kind: ConfigMap
metadata:
  name: multi-profile-config
  namespace: kube-system
data:
  config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    leaderElection:
      leaderElect: true
    profiles:
    
    # Profile 1: Default balanced scheduling
    - schedulerName: default-scheduler
      plugins:
        score:
          enabled:
          - name: NodeResourcesBalancedAllocation
            weight: 1
          - name: ImageLocality
            weight: 1
    
    # Profile 2: GPU workloads
    - schedulerName: gpu-scheduler
      plugins:
        score:
          enabled:
          - name: NodeResourcesLeastAllocated
            weight: 10
      pluginConfig:
      - name: NodeResourcesLeastAllocated
        args:
          resources:
          - name: nvidia.com/gpu
            weight: 100
          - name: cpu
            weight: 1
          - name: memory
            weight: 1
    
    # Profile 3: Batch jobs (bin packing)
    - schedulerName: batch-scheduler
      plugins:
        score:
          disabled:
          - name: NodeResourcesBalancedAllocation
          enabled:
          - name: NodeResourcesMostAllocated
            weight: 10
          - name: ImageLocality
            weight: 5
    
    # Profile 4: Latency-sensitive (spread)
    - schedulerName: latency-scheduler
      plugins:
        score:
          enabled:
          - name: PodTopologySpread
            weight: 10
          - name: NodeResourcesBalancedAllocation
            weight: 1
      pluginConfig:
      - name: PodTopologySpread
        args:
          defaultConstraints:
          - maxSkew: 1
            topologyKey: topology.kubernetes.io/zone
            whenUnsatisfiable: DoNotSchedule

---
# Deploy scheduler with multi-profile config
apiVersion: apps/v1
kind: Deployment
metadata:
  name: multi-profile-scheduler
  namespace: kube-system
spec:
  replicas: 2
  selector:
    matchLabels:
      component: multi-profile-scheduler
  template:
    metadata:
      labels:
        component: multi-profile-scheduler
    spec:
      serviceAccountName: custom-scheduler
      containers:
      - name: kube-scheduler
        image: registry.k8s.io/kube-scheduler:v1.28.0
        command:
        - kube-scheduler
        - --config=/etc/kubernetes/config.yaml
        - --v=2
        livenessProbe:
          httpGet:
            path: /healthz
            port: 10259
            scheme: HTTPS
        volumeMounts:
        - name: config
          mountPath: /etc/kubernetes
      volumes:
      - name: config
        configMap:
          name: multi-profile-config

---
# Example Pods using different profiles

# Default balanced scheduling
apiVersion: v1
kind: Pod
metadata:
  name: web-app
spec:
  schedulerName: default-scheduler
  containers:
  - name: nginx
    image: nginx

---
# GPU workload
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

---
# Batch job
apiVersion: batch/v1
kind: Job
metadata:
  name: data-processing
spec:
  template:
    spec:
      schedulerName: batch-scheduler
      restartPolicy: Never
      containers:
      - name: processor
        image: data-processor:latest

---
# Latency-sensitive app
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-server
spec:
  replicas: 10
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      schedulerName: latency-scheduler
      containers:
      - name: api
        image: api-server:latest
```

---

## Related Topics

- [kube_scheduler.md](kube_scheduler.md) – Default scheduler architecture and behavior
- [multiple_schedulers.md](multiple_schedulers.md) – Running multiple schedulers
- [node_selectors_affinity.md](node_selectors_affinity.md) – Node selection constraints
- [taints_tolerations.md](taints_tolerations.md) – Node taints and Pod tolerations
- [priorityclass.md](priorityclass.md) – Pod priority and preemption

[← Back to CKA Notes](../README.md)
