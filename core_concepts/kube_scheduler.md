# kube-scheduler

[← Back to CKA Notes](../README.md)

## What is kube-scheduler?

The **kube-scheduler** assigns newly created Pods to nodes. It watches for unscheduled Pods (those with no `nodeName` set) and picks the best node based on resource requirements, constraints, policies, and affinity rules.

## How It Works

```
1. Watch API server for Pods with nodeName == ""
2. Filter nodes (remove those that don't meet requirements)
3. Score remaining nodes (rank by resource availability, affinity, etc.)
4. Pick the highest-scoring node
5. Bind Pod to node (update nodeName field)
6. kubelet on that node pulls the image and starts containers
```

## Scheduling Criteria

### Resource Requests

```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "250m"
  limits:
    memory: "128Mi"
    cpu: "500m"
```

Scheduler ensures the node has enough allocatable CPU and memory to satisfy the Pod's `requests`.

### Node Selector

```yaml
nodeSelector:
  disktype: ssd
```

Pod only lands on nodes with the label `disktype=ssd`.

### Node Affinity

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: region
          operator: In
          values:
          - us-west
```

More flexible than `nodeSelector`; supports required and preferred rules.

### Pod Affinity/Anti-Affinity

```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchLabels:
          app: web
      topologyKey: kubernetes.io/hostname
```

Ensures Pods with `app=web` don't run on the same node (spread for high availability).

### Taints and Tolerations

**Taint a node** (repel Pods):

```bash
kubectl taint nodes node1 key=value:NoSchedule
```

**Tolerate the taint** in Pod spec:

```yaml
tolerations:
- key: "key"
  operator: "Equal"
  value: "value"
  effect: "NoSchedule"
```

Only Pods with matching tolerations can schedule on tainted nodes.

## Example Usage

### Check scheduler status

```bash
kubectl -n kube-system get pods -l component=kube-scheduler
```

### View scheduler logs

```bash
kubectl -n kube-system logs kube-scheduler-<node>
```

Shows which Pods are being scheduled and why.

### Manually assign a Pod to a node (bypass scheduler)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  nodeName: worker-node-1  # Hard-coded; scheduler skips this Pod
  containers:
  - name: nginx
    image: nginx
```

### View Pod scheduling events

```bash
kubectl describe pod my-pod
```

Look for `Events` section to see scheduling decisions or failures (e.g., "Insufficient cpu").

## Advanced: Multiple Schedulers

You can run custom schedulers alongside the default one:

```yaml
spec:
  schedulerName: my-custom-scheduler
```

Useful for specialized workloads (GPU, batch processing).

## Summary

- **kube-scheduler** = assigns Pods to nodes.
- Filters nodes (capacity, taints, selectors) then scores them (affinity, resource balance).
- Does **not** start containers; it only sets `nodeName`—kubelet does the rest.
- Respects resource requests, node/Pod affinity, taints, and tolerations.

[← Back to CKA Notes](../README.md)
