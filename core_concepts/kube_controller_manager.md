# kube-controller-manager

[← Back to CKA Notes](../README.md)

## What is kube-controller-manager?

The **kube-controller-manager** runs a collection of controllers that watch cluster state and reconcile it toward the desired state. Each controller is a control loop that continuously checks "what is" vs. "what should be" and takes corrective action.

## Key Controllers

| Controller              | Responsibility                                           |
|-------------------------|----------------------------------------------------------|
| **Node Controller**     | Monitors node health; marks nodes as NotReady if down    |
| **Replication Controller** | Ensures the right number of Pod replicas are running  |
| **Endpoints Controller** | Populates Endpoints objects for Services                |
| **Service Account & Token Controller** | Creates default ServiceAccounts and API tokens |
| **Deployment Controller** | Manages ReplicaSets for Deployments                    |
| **Job Controller**      | Runs Pods to completion for batch jobs                   |
| **CronJob Controller**  | Schedules Jobs on a cron-like schedule                   |
| **Namespace Controller** | Cleans up resources when a namespace is deleted         |

## How It Works

Controllers use a **watch** mechanism:

```
1. Watch API server for resource changes (Pods, Deployments, etc.)
2. Compare current state (from etcd) with desired state (spec)
3. Take action (create Pods, delete ReplicaSets, etc.)
4. Update status back to API server
5. Repeat
```

### Example: Deployment Controller

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3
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
        image: nginx:1.21
```

When you apply this:

1. **Deployment Controller** sees the new Deployment.
2. Creates a ReplicaSet with 3 replicas.
3. **ReplicaSet Controller** sees the ReplicaSet.
4. Creates 3 Pods.
5. **Scheduler** assigns Pods to nodes; **kubelet** runs them.

If a Pod dies, the ReplicaSet Controller detects the mismatch (2 running vs. 3 desired) and creates a replacement.

## Example Usage

### Check controller-manager status

```bash
kubectl -n kube-system get pods -l component=kube-controller-manager
```

### View controller-manager logs

```bash
kubectl -n kube-system logs kube-controller-manager-<node>
```

Useful for debugging why a controller isn't reconciling resources.

### Common flags

- `--node-monitor-period` – how often to check node health (default 5s)
- `--node-monitor-grace-period` – how long to wait before marking node NotReady (default 40s)
- `--controllers` – list of controllers to enable (default `*` = all)

## Summary

- **kube-controller-manager** = brain of resource reconciliation.
- Runs multiple controllers in a single process.
- Each controller watches for changes and drives cluster state toward desired state.
- Critical for self-healing: automatically replaces failed Pods, scales workloads, and cleans up resources.

[← Back to CKA Notes](../README.md)
