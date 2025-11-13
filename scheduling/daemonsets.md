# DaemonSets

[← Back to CKA Notes](../README.md)

## Overview

A DaemonSet ensures that all (or some) nodes run a copy of a Pod. As nodes are added to the cluster, Pods are added to them. As nodes are removed, those Pods are garbage collected. DaemonSets are ideal for deploying infrastructure components that need to run on every node.

## Why DaemonSets?

- **Node-level services**: Deploy monitoring, logging, or networking agents on every node
- **Automatic scaling**: Pods automatically added/removed as nodes join/leave cluster
- **System daemons**: Run background services that support cluster operations
- **Per-node workloads**: Ensure exactly one Pod per node
- **Infrastructure pods**: Deploy CNI plugins, storage drivers, or monitoring agents

## Common Use Cases

- **Monitoring agents**: Prometheus Node Exporter, Datadog agent
- **Log collectors**: Fluentd, Filebeat, Logstash
- **Storage daemons**: Ceph, GlusterFS clients
- **Network plugins**: Calico, Weave, Flannel CNI
- **Security agents**: Falco, Twistlock
- **Node maintenance**: Cleanup scripts, backup agents

---

## Basic DaemonSet

### Simple DaemonSet Example

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: monitoring-agent
  namespace: default
  labels:
    app: monitoring
spec:
  selector:
    matchLabels:
      name: monitoring-agent
  template:
    metadata:
      labels:
        name: monitoring-agent
    spec:
      containers:
      - name: agent
        image: monitoring-agent:latest
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
```

### How DaemonSet Works

1. **Controller watches nodes**: DaemonSet controller monitors cluster nodes
2. **Creates Pods**: One Pod scheduled on each eligible node
3. **Automatic scaling**: New node added → Pod scheduled automatically
4. **Cleanup**: Node removed → Pod deleted automatically
5. **Updates**: Rolling updates supported like Deployments

---

## Creating DaemonSets

### Imperative Command

```bash
# Create DaemonSet from image (limited - use YAML for production)
kubectl create deployment fluentd --image=fluentd:latest --dry-run=client -o yaml > daemonset.yaml
# Edit to change kind from Deployment to DaemonSet
sed -i 's/kind: Deployment/kind: DaemonSet/' daemonset.yaml
# Remove replicas field (not used in DaemonSet)
kubectl apply -f daemonset.yaml
```

### Declarative YAML

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: kube-system
  labels:
    app: fluentd
spec:
  selector:
    matchLabels:
      app: fluentd
  template:
    metadata:
      labels:
        app: fluentd
    spec:
      tolerations:
      # Allow scheduling on master nodes
      - key: node-role.kubernetes.io/control-plane
        operator: Exists
        effect: NoSchedule
      - key: node-role.kubernetes.io/master
        operator: Exists
        effect: NoSchedule
      containers:
      - name: fluentd
        image: fluentd:v1.14
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        volumeMounts:
        - name: varlog
          mountPath: /var/log
        - name: varlibdockercontainers
          mountPath: /var/lib/docker/containers
          readOnly: true
      terminationGracePeriodSeconds: 30
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
```

---

## DaemonSet Operations

### Create and View DaemonSets

```bash
# Create DaemonSet
kubectl apply -f daemonset.yaml

# List DaemonSets
kubectl get daemonsets
kubectl get ds  # Short form

# List DaemonSets in all namespaces
kubectl get ds --all-namespaces
kubectl get ds -A

# Detailed information
kubectl describe daemonset <daemonset-name>

# Get DaemonSet YAML
kubectl get daemonset <daemonset-name> -o yaml

# Watch DaemonSet status
kubectl get ds -w
```

### Check DaemonSet Pods

```bash
# Get Pods managed by DaemonSet
kubectl get pods -l app=fluentd

# Check Pod distribution across nodes
kubectl get pods -o wide -l app=fluentd

# Count Pods per node
kubectl get pods -o wide -l app=fluentd | awk '{print $7}' | sort | uniq -c
```

### Update DaemonSet

```bash
# Edit DaemonSet
kubectl edit daemonset <daemonset-name>

# Update image
kubectl set image daemonset/<daemonset-name> <container-name>=<new-image>

# Example
kubectl set image ds/fluentd fluentd=fluentd:v1.15

# Patch DaemonSet
kubectl patch daemonset <daemonset-name> -p '{"spec":{"template":{"spec":{"containers":[{"name":"agent","image":"new-image:latest"}]}}}}'
```

### Delete DaemonSet

```bash
# Delete DaemonSet and its Pods
kubectl delete daemonset <daemonset-name>

# Delete DaemonSet but keep Pods (orphan)
kubectl delete daemonset <daemonset-name> --cascade=orphan
```

---

## Node Selection

### NodeSelector

Limit DaemonSet to specific nodes using labels:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: ssd-monitor
spec:
  selector:
    matchLabels:
      app: ssd-monitor
  template:
    metadata:
      labels:
        app: ssd-monitor
    spec:
      nodeSelector:
        disktype: ssd  # Only runs on nodes with this label
      containers:
      - name: monitor
        image: ssd-monitor:latest
```

```bash
# Label nodes
kubectl label node node01 disktype=ssd
kubectl label node node02 disktype=ssd

# Verify DaemonSet Pods only on labeled nodes
kubectl get pods -o wide -l app=ssd-monitor
```

### Node Affinity

More complex node selection:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: gpu-monitor
spec:
  selector:
    matchLabels:
      app: gpu-monitor
  template:
    metadata:
      labels:
        app: gpu-monitor
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: gpu
                operator: Exists
      containers:
      - name: monitor
        image: gpu-monitor:latest
```

---

## Tolerations

DaemonSets typically need tolerations to run on all nodes, including tainted nodes.

### Common Tolerations

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      tolerations:
      # Tolerate master/control-plane taints
      - key: node-role.kubernetes.io/control-plane
        operator: Exists
        effect: NoSchedule
      - key: node-role.kubernetes.io/master
        operator: Exists
        effect: NoSchedule
      # Tolerate any taint (run on all nodes)
      - operator: Exists
      containers:
      - name: node-exporter
        image: prom/node-exporter:latest
        ports:
        - containerPort: 9100
          hostPort: 9100
          name: metrics
```

### Tolerate All Taints

```yaml
spec:
  template:
    spec:
      tolerations:
      - operator: Exists  # Tolerates all taints
```

---

## Update Strategies

DaemonSets support two update strategies:

### 1. RollingUpdate (Default)

Updates Pods one node at a time:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
spec:
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1  # Max Pods unavailable during update
  selector:
    matchLabels:
      app: fluentd
  template:
    metadata:
      labels:
        app: fluentd
    spec:
      containers:
      - name: fluentd
        image: fluentd:v1.14
```

**Parameters:**
- `maxUnavailable`: Maximum number of Pods that can be unavailable (default: 1)
- Can be number (e.g., `2`) or percentage (e.g., `10%`)

### 2. OnDelete

Manual updates - Pods updated only when deleted:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: custom-daemon
spec:
  updateStrategy:
    type: OnDelete
  selector:
    matchLabels:
      app: custom-daemon
  template:
    metadata:
      labels:
        app: custom-daemon
    spec:
      containers:
      - name: daemon
        image: daemon:v1.0
```

**Workflow:**
1. Update DaemonSet spec
2. Manually delete Pods to trigger update
3. New Pods created with updated spec

```bash
# Update DaemonSet
kubectl set image ds/custom-daemon daemon=daemon:v2.0

# Pods not updated automatically - manually delete
kubectl delete pod <pod-name>

# New Pod created with v2.0 image
```

---

## Rollout Management

### Check Rollout Status

```bash
# Check rollout status
kubectl rollout status daemonset/<daemonset-name>

# View rollout history
kubectl rollout history daemonset/<daemonset-name>

# View specific revision
kubectl rollout history daemonset/<daemonset-name> --revision=2
```

### Rollback

```bash
# Rollback to previous version
kubectl rollout undo daemonset/<daemonset-name>

# Rollback to specific revision
kubectl rollout undo daemonset/<daemonset-name> --to-revision=2

# Pause rollout (RollingUpdate only)
kubectl rollout pause daemonset/<daemonset-name>

# Resume rollout
kubectl rollout resume daemonset/<daemonset-name>
```

---

## Practical Examples

### Example 1: Log Collection with Fluentd

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: kube-system
  labels:
    app: fluentd-logging
    version: v1
spec:
  selector:
    matchLabels:
      app: fluentd-logging
  template:
    metadata:
      labels:
        app: fluentd-logging
        version: v1
    spec:
      tolerations:
      - operator: Exists
      serviceAccountName: fluentd
      containers:
      - name: fluentd
        image: fluent/fluentd-kubernetes-daemonset:v1-debian-elasticsearch
        env:
        - name: FLUENT_ELASTICSEARCH_HOST
          value: "elasticsearch.logging.svc.cluster.local"
        - name: FLUENT_ELASTICSEARCH_PORT
          value: "9200"
        resources:
          requests:
            memory: "200Mi"
            cpu: "100m"
          limits:
            memory: "400Mi"
            cpu: "200m"
        volumeMounts:
        - name: varlog
          mountPath: /var/log
        - name: varlibdockercontainers
          mountPath: /var/lib/docker/containers
          readOnly: true
      terminationGracePeriodSeconds: 30
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
```

### Example 2: Node Monitoring with Prometheus

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
  labels:
    app: node-exporter
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      hostNetwork: true
      hostPID: true
      tolerations:
      - operator: Exists
      containers:
      - name: node-exporter
        image: prom/node-exporter:v1.3.1
        args:
        - --path.procfs=/host/proc
        - --path.sysfs=/host/sys
        - --path.rootfs=/host/root
        - --collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)
        ports:
        - containerPort: 9100
          hostPort: 9100
          name: metrics
        resources:
          requests:
            memory: "50Mi"
            cpu: "50m"
          limits:
            memory: "100Mi"
            cpu: "100m"
        volumeMounts:
        - name: proc
          mountPath: /host/proc
          readOnly: true
        - name: sys
          mountPath: /host/sys
          readOnly: true
        - name: root
          mountPath: /host/root
          readOnly: true
      volumes:
      - name: proc
        hostPath:
          path: /proc
      - name: sys
        hostPath:
          path: /sys
      - name: root
        hostPath:
          path: /
```

### Example 3: Network Plugin (CNI)

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: calico-node
  namespace: kube-system
  labels:
    k8s-app: calico-node
spec:
  selector:
    matchLabels:
      k8s-app: calico-node
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
  template:
    metadata:
      labels:
        k8s-app: calico-node
    spec:
      hostNetwork: true
      tolerations:
      - operator: Exists
      serviceAccountName: calico-node
      priorityClassName: system-node-critical
      containers:
      - name: calico-node
        image: calico/node:v3.24.0
        env:
        - name: DATASTORE_TYPE
          value: "kubernetes"
        - name: FELIX_LOGSEVERITYSCREEN
          value: "info"
        - name: CALICO_NETWORKING_BACKEND
          value: "bird"
        - name: IP
          value: "autodetect"
        securityContext:
          privileged: true
        resources:
          requests:
            cpu: 250m
            memory: 256Mi
        volumeMounts:
        - name: lib-modules
          mountPath: /lib/modules
          readOnly: true
        - name: var-run-calico
          mountPath: /var/run/calico
        - name: var-lib-calico
          mountPath: /var/lib/calico
        - name: xtables-lock
          mountPath: /run/xtables.lock
      volumes:
      - name: lib-modules
        hostPath:
          path: /lib/modules
      - name: var-run-calico
        hostPath:
          path: /var/run/calico
      - name: var-lib-calico
        hostPath:
          path: /var/lib/calico
      - name: xtables-lock
        hostPath:
          path: /run/xtables.lock
```

### Example 4: Security Monitoring

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: falco
  namespace: security
  labels:
    app: falco
spec:
  selector:
    matchLabels:
      app: falco
  template:
    metadata:
      labels:
        app: falco
    spec:
      hostNetwork: true
      hostPID: true
      tolerations:
      - operator: Exists
      serviceAccountName: falco
      containers:
      - name: falco
        image: falcosecurity/falco:latest
        securityContext:
          privileged: true
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        volumeMounts:
        - name: dev
          mountPath: /host/dev
        - name: proc
          mountPath: /host/proc
          readOnly: true
        - name: boot
          mountPath: /host/boot
          readOnly: true
        - name: lib-modules
          mountPath: /host/lib/modules
          readOnly: true
        - name: usr
          mountPath: /host/usr
          readOnly: true
        - name: etc
          mountPath: /host/etc
          readOnly: true
      volumes:
      - name: dev
        hostPath:
          path: /dev
      - name: proc
        hostPath:
          path: /proc
      - name: boot
        hostPath:
          path: /boot
      - name: lib-modules
        hostPath:
          path: /lib/modules
      - name: usr
        hostPath:
          path: /usr
      - name: etc
        hostPath:
          path: /etc
```

### Example 5: Node Cleanup Job

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: disk-cleanup
  namespace: maintenance
spec:
  selector:
    matchLabels:
      app: disk-cleanup
  template:
    metadata:
      labels:
        app: disk-cleanup
    spec:
      tolerations:
      - operator: Exists
      containers:
      - name: cleanup
        image: busybox:latest
        command:
        - sh
        - -c
        - |
          while true; do
            echo "Running cleanup on $(hostname)"
            # Cleanup old logs
            find /var/log -name "*.log" -mtime +7 -delete
            # Cleanup temp files
            find /tmp -mtime +3 -delete
            # Sleep for 24 hours
            sleep 86400
          done
        resources:
          requests:
            memory: "32Mi"
            cpu: "50m"
          limits:
            memory: "64Mi"
            cpu: "100m"
        volumeMounts:
        - name: varlog
          mountPath: /var/log
        - name: tmp
          mountPath: /tmp
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
      - name: tmp
        hostPath:
          path: /tmp
```

---

## DaemonSet vs Deployment

| Feature | DaemonSet | Deployment |
|---------|-----------|------------|
| **Purpose** | One Pod per node | N replicas cluster-wide |
| **Replicas** | Not specified (auto) | Specified explicitly |
| **Scheduling** | Every eligible node | Distributed by scheduler |
| **Scaling** | Automatic with nodes | Manual/HPA |
| **Use case** | Node-level services | Application workloads |
| **Pod distribution** | One per node | Balanced across nodes |

---

## Advanced Features

### Priority Class

Ensure DaemonSet Pods are scheduled even under resource pressure:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: critical-daemon
spec:
  selector:
    matchLabels:
      app: critical-daemon
  template:
    metadata:
      labels:
        app: critical-daemon
    spec:
      priorityClassName: system-node-critical  # High priority
      containers:
      - name: daemon
        image: critical-daemon:latest
```

### Host Networking

Run Pod in host network namespace:

```yaml
spec:
  template:
    spec:
      hostNetwork: true
      containers:
      - name: daemon
        image: daemon:latest
        ports:
        - containerPort: 9100
          hostPort: 9100  # Accessible on node's IP
```

### Host Path Volumes

Access node filesystem:

```yaml
spec:
  template:
    spec:
      containers:
      - name: daemon
        volumeMounts:
        - name: host-root
          mountPath: /host
      volumes:
      - name: host-root
        hostPath:
          path: /
          type: Directory
```

---

## Troubleshooting

### DaemonSet Pods Not Scheduled

```bash
# Check DaemonSet status
kubectl get daemonset <name>

# Look for DESIRED vs READY mismatch
# DESIRED: Number of nodes
# CURRENT: Pods created
# READY: Pods ready
# AVAILABLE: Pods available

# Check Pod events
kubectl describe daemonset <name>

# Common issues:
# 1. Node taints (add tolerations)
# 2. Node selectors (verify labels)
# 3. Resource constraints (check node capacity)
# 4. Image pull errors (verify image)
```

### Pods Stuck in Pending

```bash
# Describe Pod
kubectl describe pod <pod-name>

# Check events for:
# - "Insufficient cpu/memory"
# - "node(s) had taint..."
# - "node(s) didn't match Pod's node affinity"

# Solutions:
# 1. Add tolerations for taints
# 2. Reduce resource requests
# 3. Fix node selector/affinity
```

### Update Not Rolling Out

```bash
# Check rollout status
kubectl rollout status daemonset/<name>

# Check update strategy
kubectl get daemonset <name> -o jsonpath='{.spec.updateStrategy}'

# If OnDelete, manually delete Pods
kubectl delete pod -l app=<label>

# Check for failed Pods
kubectl get pods -l app=<label> | grep -v Running
```

### DaemonSet on Some Nodes Only

```bash
# Check node labels
kubectl get nodes --show-labels

# Check DaemonSet nodeSelector
kubectl get daemonset <name> -o yaml | grep -A5 nodeSelector

# Check node affinity
kubectl get daemonset <name> -o yaml | grep -A10 affinity

# Verify nodes meet selection criteria
kubectl get nodes -l <selector>
```

---

## Best Practices

1. **Use tolerations**: Ensure DaemonSet runs on all required nodes (including masters)
2. **Set resource limits**: Prevent DaemonSet from consuming excessive resources
3. **Use RollingUpdate**: Enable safe updates without manual intervention
4. **Monitor health**: Use liveness/readiness probes
5. **Namespace isolation**: Deploy in system namespaces (kube-system, monitoring)
6. **Priority class**: Use system-node-critical for essential DaemonSets
7. **Security context**: Run with least privilege when possible
8. **Update carefully**: Test updates in staging before production
9. **Host volumes**: Use hostPath sparingly and with caution
10. **Document purpose**: Add labels and annotations explaining DaemonSet purpose

---

## Exam Tips

1. **Know the purpose**: One Pod per node automatically
2. **No replicas field**: DaemonSet doesn't have replicas (unlike Deployment)
3. **Tolerations required**: Often need tolerations to run on all nodes
4. **Update strategies**: RollingUpdate (default) vs OnDelete
5. **Node selection**: nodeSelector and node affinity work same as Pods
6. **Check status**: `DESIRED` = number of eligible nodes
7. **Common use**: Monitoring, logging, network plugins
8. **Master nodes**: Need toleration for control-plane/master taints
9. **Quick create**: Start from Deployment YAML, change kind to DaemonSet
10. **Rollout commands**: Same as Deployment (status, undo, history)

---

## Quick Commands Reference

```bash
# Create DaemonSet
kubectl apply -f daemonset.yaml

# List DaemonSets
kubectl get daemonsets
kubectl get ds -A

# Describe DaemonSet
kubectl describe daemonset <name>

# Get DaemonSet YAML
kubectl get daemonset <name> -o yaml

# Update image
kubectl set image daemonset/<name> <container>=<new-image>

# Rollout operations
kubectl rollout status daemonset/<name>
kubectl rollout history daemonset/<name>
kubectl rollout undo daemonset/<name>

# Delete DaemonSet
kubectl delete daemonset <name>

# Get Pods managed by DaemonSet
kubectl get pods -l <label-selector>
kubectl get pods -o wide -l app=<name>

# Check Pod distribution
kubectl get pods -o wide -l app=<name> --sort-by=.spec.nodeName

# Edit DaemonSet
kubectl edit daemonset <name>

# Patch DaemonSet
kubectl patch daemonset <name> -p '<patch-json>'
```

---

## Complete Example: Monitoring Stack

```bash
# Create monitoring namespace
kubectl create namespace monitoring

# Deploy Node Exporter DaemonSet
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
  labels:
    app: node-exporter
spec:
  selector:
    matchLabels:
      app: node-exporter
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      hostNetwork: true
      hostPID: true
      tolerations:
      - operator: Exists
      containers:
      - name: node-exporter
        image: prom/node-exporter:v1.3.1
        args:
        - --path.procfs=/host/proc
        - --path.sysfs=/host/sys
        ports:
        - containerPort: 9100
          hostPort: 9100
          name: metrics
        resources:
          requests:
            memory: "50Mi"
            cpu: "50m"
          limits:
            memory: "100Mi"
            cpu: "100m"
        volumeMounts:
        - name: proc
          mountPath: /host/proc
          readOnly: true
        - name: sys
          mountPath: /host/sys
          readOnly: true
      volumes:
      - name: proc
        hostPath:
          path: /proc
      - name: sys
        hostPath:
          path: /sys
EOF

# Verify deployment
kubectl get daemonset -n monitoring
kubectl get pods -n monitoring -o wide

# Check metrics endpoint (from any node)
curl http://localhost:9100/metrics
```

---

## Related Topics

- [kube_scheduler.md](kube_scheduler.md) – How DaemonSet Pods are scheduled
- [taints_tolerations.md](taints_tolerations.md) – Tolerations for running on tainted nodes
- [resource_requirements.md](resource_requirements.md) – Setting resource limits for DaemonSets
- StatefulSets – Stateful workloads with stable identities
- Jobs and CronJobs – One-time and scheduled tasks

[← Back to CKA Notes](../README.md)
