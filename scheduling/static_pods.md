# Static Pods

[← Back to CKA Notes](../README.md)

## Overview

Static Pods are managed directly by the kubelet daemon on a specific node, without the API server observing them. The kubelet watches each static Pod and restarts it if it crashes. Unlike regular Pods created through the API server, static Pods are defined by manifest files placed in a specific directory on the node's filesystem.

## Why Static Pods?

- **Bootstrap control plane**: Run control plane components (kube-apiserver, etcd, etc.) before cluster is fully operational
- **No API server dependency**: Pods run even if API server is down
- **Node-specific workloads**: Run critical services tied to specific nodes
- **Disaster recovery**: Maintain critical services when cluster control plane fails
- **Testing**: Test Pod configurations without cluster access

## Key Characteristics

- **Kubelet-managed**: Created and managed by kubelet, not kube-apiserver
- **Node-bound**: Always run on the same node where they're defined
- **Mirror Pods**: API server creates read-only "mirror" Pods for visibility
- **Cannot be managed by controllers**: No Deployments, ReplicaSets, DaemonSets
- **Automatic restart**: Kubelet automatically restarts if Pod fails
- **Survives API server failures**: Continues running independently

---

## How Static Pods Work

### Workflow

1. **Kubelet watches directory**: Kubelet monitors static Pod manifest directory
2. **Reads manifests**: Finds YAML/JSON Pod definitions in the directory
3. **Creates Pods**: Kubelet creates and manages Pods directly
4. **Mirror Pod created**: API server creates read-only mirror Pod for visibility
5. **Continuous monitoring**: Kubelet ensures Pods match manifest definitions
6. **Auto-restart**: Kubelet restarts Pod if it crashes

### Architecture

```
┌─────────────────────────────────────────┐
│ Node                                    │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │ Kubelet                          │  │
│  │  - Watches manifest directory    │  │
│  │  - Creates static Pods           │  │
│  │  - Manages Pod lifecycle         │  │
│  └──────────────┬───────────────────┘  │
│                 │                       │
│                 │ Reads                 │
│                 ▼                       │
│  ┌──────────────────────────────────┐  │
│  │ /etc/kubernetes/manifests/       │  │
│  │  - pod1.yaml                     │  │
│  │  - pod2.yaml                     │  │
│  └──────────────────────────────────┘  │
│                                         │
└─────────────────────────────────────────┘
                  │
                  │ Reports to
                  ▼
┌─────────────────────────────────────────┐
│ API Server                              │
│  - Creates mirror Pod (read-only)      │
│  - Provides visibility via kubectl     │
└─────────────────────────────────────────┘
```

---

## Static Pod Configuration

### Find Static Pod Path

The kubelet configuration determines where static Pod manifests are stored.

#### Method 1: Check kubelet config file

```bash
# Find kubelet config file location
ps aux | grep kubelet | grep config

# Common locations:
# /var/lib/kubelet/config.yaml
# /etc/kubernetes/kubelet.conf

# Check static Pod path in config
cat /var/lib/kubelet/config.yaml | grep staticPodPath

# Output example:
# staticPodPath: /etc/kubernetes/manifests
```

#### Method 2: Check kubelet service

```bash
# Check systemd service file
systemctl cat kubelet

# Look for --pod-manifest-path flag
# Example: --pod-manifest-path=/etc/kubernetes/manifests
```

#### Method 3: Check running kubelet process

```bash
# Find kubelet command line arguments
ps aux | grep kubelet

# Look for one of:
# --pod-manifest-path=/etc/kubernetes/manifests
# --config=/var/lib/kubelet/config.yaml (then check config file)
```

### Common Static Pod Paths

```bash
# kubeadm clusters (default)
/etc/kubernetes/manifests

# Other common paths
/etc/kubelet.d/
/var/lib/kubelet/manifests
```

---

## Creating Static Pods

### Method 1: Place Manifest in Static Pod Directory

**Step 1: Find the static Pod path**

```bash
# Check kubelet config
cat /var/lib/kubelet/config.yaml | grep staticPodPath
# Output: staticPodPath: /etc/kubernetes/manifests
```

**Step 2: Create Pod manifest**

```bash
# Create static Pod manifest
cat <<EOF > /etc/kubernetes/manifests/static-web.yaml
apiVersion: v1
kind: Pod
metadata:
  name: static-web
  labels:
    app: static-web
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
EOF
```

**Step 3: Verify Pod creation**

```bash
# Wait a few seconds for kubelet to detect the file
sleep 5

# Check Pod (note the node suffix in name)
kubectl get pods

# Output:
# NAME                  READY   STATUS    RESTARTS   AGE
# static-web-node01     1/1     Running   0          10s

# Describe the Pod
kubectl describe pod static-web-node01
```

### Method 2: Using kubectl run with --dry-run

```bash
# Generate static Pod manifest
kubectl run static-nginx \
  --image=nginx:latest \
  --port=80 \
  --dry-run=client \
  -o yaml > /etc/kubernetes/manifests/static-nginx.yaml

# Kubelet automatically creates the Pod
# Check after a few seconds
kubectl get pods
```

### Method 3: Direct File Creation

```yaml
# /etc/kubernetes/manifests/critical-app.yaml
apiVersion: v1
kind: Pod
metadata:
  name: critical-app
  labels:
    role: critical
    tier: control-plane
spec:
  containers:
  - name: app
    image: myapp:latest
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "200m"
    volumeMounts:
    - name: config
      mountPath: /etc/config
  volumes:
  - name: config
    hostPath:
      path: /opt/config
      type: Directory
```

---

## Managing Static Pods

### View Static Pods

```bash
# List all Pods (static Pods have node suffix)
kubectl get pods -A

# Filter static Pods (running on specific node)
kubectl get pods -A | grep node01

# Describe static Pod
kubectl describe pod <pod-name>

# Check if Pod is static (look for controlled by Node/)
kubectl get pod <pod-name> -o yaml | grep "kubernetes.io/config"
```

### Update Static Pods

Static Pods are updated by modifying the manifest file:

```bash
# Edit the manifest file on the node
vi /etc/kubernetes/manifests/static-web.yaml

# Change image version or configuration
# Save the file

# Kubelet automatically detects changes and recreates the Pod
# Wait a few seconds

# Verify update
kubectl describe pod static-web-node01 | grep Image
```

**Note**: Changes are picked up automatically by kubelet (usually within 20 seconds).

### Delete Static Pods

#### Method 1: Remove manifest file (permanent deletion)

```bash
# Delete the manifest file from the node
rm /etc/kubernetes/manifests/static-web.yaml

# Kubelet automatically deletes the Pod
# Verify deletion
kubectl get pods
```

#### Method 2: Move manifest file (temporary removal)

```bash
# Move manifest to different location
mv /etc/kubernetes/manifests/static-web.yaml /tmp/

# Pod deleted by kubelet
# To restore:
mv /tmp/static-web.yaml /etc/kubernetes/manifests/

# Pod recreated by kubelet
```

#### What doesn't work:

```bash
# kubectl delete does NOT work for static Pods
kubectl delete pod static-web-node01
# Pod is recreated immediately by kubelet!

# To truly delete: remove the manifest file from the node
```

---

## Static Pods vs Regular Pods

| Feature | Static Pod | Regular Pod |
|---------|-----------|-------------|
| **Created by** | Kubelet | API server |
| **Managed by** | Kubelet directly | Controllers (Deployment, etc.) |
| **Manifest location** | Node filesystem | etcd via API server |
| **Node binding** | Always same node | Can be rescheduled |
| **API server dependency** | No | Yes |
| **Mirror Pod** | Yes (read-only) | N/A |
| **Delete via kubectl** | No (must remove manifest) | Yes |
| **Naming** | Pod-name + node-name | As specified |
| **Use case** | Control plane, critical services | Application workloads |

---

## Control Plane as Static Pods

In kubeadm-based clusters, control plane components run as static Pods:

### View Control Plane Static Pods

```bash
# List control plane Pods
kubectl get pods -n kube-system

# Common static Pods:
# kube-apiserver-master
# kube-controller-manager-master
# kube-scheduler-master
# etcd-master

# Check manifests on master node
ls -l /etc/kubernetes/manifests/

# Output:
# etcd.yaml
# kube-apiserver.yaml
# kube-controller-manager.yaml
# kube-scheduler.yaml
```

### Example: kube-apiserver Static Pod

```yaml
# /etc/kubernetes/manifests/kube-apiserver.yaml
apiVersion: v1
kind: Pod
metadata:
  name: kube-apiserver
  namespace: kube-system
  labels:
    component: kube-apiserver
    tier: control-plane
spec:
  containers:
  - name: kube-apiserver
    image: k8s.gcr.io/kube-apiserver:v1.28.0
    command:
    - kube-apiserver
    - --advertise-address=192.168.1.10
    - --allow-privileged=true
    - --authorization-mode=Node,RBAC
    - --etcd-servers=https://127.0.0.1:2379
    # ... many more flags
    volumeMounts:
    - name: etcd-certs
      mountPath: /etc/kubernetes/pki/etcd
      readOnly: true
    - name: k8s-certs
      mountPath: /etc/kubernetes/pki
      readOnly: true
  hostNetwork: true
  priorityClassName: system-node-critical
  volumes:
  - name: etcd-certs
    hostPath:
      path: /etc/kubernetes/pki/etcd
      type: DirectoryOrCreate
  - name: k8s-certs
    hostPath:
      path: /etc/kubernetes/pki
      type: DirectoryOrCreate
```

---

## Practical Examples

### Example 1: Simple Web Server

```yaml
# /etc/kubernetes/manifests/static-webserver.yaml
apiVersion: v1
kind: Pod
metadata:
  name: static-webserver
  labels:
    app: webserver
spec:
  containers:
  - name: nginx
    image: nginx:alpine
    ports:
    - containerPort: 80
      hostPort: 8080  # Accessible on node's IP:8080
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
  volumes:
  - name: html
    hostPath:
      path: /opt/web/html
      type: Directory
```

### Example 2: Monitoring Agent

```yaml
# /etc/kubernetes/manifests/node-monitor.yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-monitor
  labels:
    app: monitoring
spec:
  containers:
  - name: node-exporter
    image: prom/node-exporter:latest
    args:
    - --path.procfs=/host/proc
    - --path.sysfs=/host/sys
    ports:
    - containerPort: 9100
      hostPort: 9100
    volumeMounts:
    - name: proc
      mountPath: /host/proc
      readOnly: true
    - name: sys
      mountPath: /host/sys
      readOnly: true
  hostNetwork: true
  hostPID: true
  volumes:
  - name: proc
    hostPath:
      path: /proc
  - name: sys
    hostPath:
      path: /sys
```

### Example 3: Log Collector

```yaml
# /etc/kubernetes/manifests/log-collector.yaml
apiVersion: v1
kind: Pod
metadata:
  name: log-collector
  labels:
    app: logging
spec:
  containers:
  - name: fluentd
    image: fluent/fluentd:latest
    env:
    - name: FLUENTD_CONF
      value: fluent.conf
    volumeMounts:
    - name: varlog
      mountPath: /var/log
    - name: config
      mountPath: /fluentd/etc
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "200m"
  volumes:
  - name: varlog
    hostPath:
      path: /var/log
  - name: config
    hostPath:
      path: /etc/fluentd
```

### Example 4: Database (Not Recommended but Possible)

```yaml
# /etc/kubernetes/manifests/static-db.yaml
apiVersion: v1
kind: Pod
metadata:
  name: static-postgres
  labels:
    app: database
spec:
  containers:
  - name: postgres
    image: postgres:14
    env:
    - name: POSTGRES_PASSWORD
      value: "mysecretpassword"
    - name: PGDATA
      value: /var/lib/postgresql/data/pgdata
    ports:
    - containerPort: 5432
      hostPort: 5432
    volumeMounts:
    - name: data
      mountPath: /var/lib/postgresql/data
    resources:
      requests:
        memory: "512Mi"
        cpu: "500m"
      limits:
        memory: "1Gi"
        cpu: "1000m"
  volumes:
  - name: data
    hostPath:
      path: /opt/postgres/data
      type: DirectoryOrCreate
```

### Example 5: Custom Initialization

```yaml
# /etc/kubernetes/manifests/init-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-pod
  labels:
    app: initialization
spec:
  initContainers:
  - name: init-setup
    image: busybox:latest
    command:
    - sh
    - -c
    - |
      echo "Running initialization..."
      mkdir -p /work/config
      echo "Config initialized" > /work/config/status.txt
    volumeMounts:
    - name: workdir
      mountPath: /work
  containers:
  - name: main-app
    image: nginx:alpine
    volumeMounts:
    - name: workdir
      mountPath: /app
    ports:
    - containerPort: 80
  volumes:
  - name: workdir
    hostPath:
      path: /opt/app-workdir
      type: DirectoryOrCreate
```

---

## Identifying Static Pods

### Method 1: Check Pod Naming Convention

Static Pods have node name appended:

```bash
# Static Pod naming: <pod-name>-<node-name>
kubectl get pods -A

# Examples:
# kube-apiserver-master         (static)
# etcd-master                   (static)
# coredns-5d78c9869d-abc12      (regular - managed by Deployment)
# nginx-deployment-xyz-123      (regular - managed by Deployment)
```

### Method 2: Check ownerReferences

```bash
# Static Pods are owned by Node
kubectl get pod kube-apiserver-master -n kube-system -o yaml | grep -A5 ownerReferences

# Output:
# ownerReferences:
# - apiVersion: v1
#   kind: Node
#   name: master
#   uid: ...

# Regular Pods are owned by ReplicaSet, etc.
kubectl get pod nginx-xyz-123 -o yaml | grep -A5 ownerReferences

# Output:
# ownerReferences:
# - apiVersion: apps/v1
#   kind: ReplicaSet
#   name: nginx-xyz
```

### Method 3: Check annotations

```bash
# Static Pods have specific annotations
kubectl get pod etcd-master -n kube-system -o jsonpath='{.metadata.annotations}'

# Look for:
# kubernetes.io/config.source: "file"
# kubernetes.io/config.mirror: "..."
```

### Method 4: Check on node filesystem

```bash
# SSH to the node
ssh node01

# Check manifest directory
ls /etc/kubernetes/manifests/

# If manifest exists here, it's a static Pod
```

---

## Static Pod Path Configuration

### View Current Configuration

```bash
# Check kubelet config file
cat /var/lib/kubelet/config.yaml | grep staticPodPath

# Or check kubelet systemd service
systemctl cat kubelet | grep pod-manifest-path
```

### Change Static Pod Path

**Step 1: Edit kubelet configuration**

```bash
# Edit kubelet config file
sudo vi /var/lib/kubelet/config.yaml

# Update staticPodPath
staticPodPath: /etc/kubernetes/manifests  # Change to desired path
```

**Step 2: Restart kubelet**

```bash
# Restart kubelet service
sudo systemctl restart kubelet

# Verify kubelet is running
sudo systemctl status kubelet
```

**Step 3: Move manifests**

```bash
# Move existing manifests to new location
sudo mv /old/path/*.yaml /etc/kubernetes/manifests/

# Kubelet will pick up manifests from new location
```

---

## Troubleshooting

### Static Pod Not Created

```bash
# 1. Check if manifest file exists
ls -l /etc/kubernetes/manifests/

# 2. Verify YAML syntax
kubectl apply --dry-run=client -f /etc/kubernetes/manifests/pod.yaml

# 3. Check kubelet logs
journalctl -u kubelet -f

# Look for errors like:
# - "Unable to read config path"
# - "Error parsing manifest"
# - "Failed to create pod"

# 4. Verify static Pod path configuration
cat /var/lib/kubelet/config.yaml | grep staticPodPath

# 5. Check file permissions
ls -l /etc/kubernetes/manifests/pod.yaml
# Should be readable by kubelet (root)
```

### Static Pod Keeps Restarting

```bash
# Check Pod logs
kubectl logs static-pod-node01

# Check Pod events
kubectl describe pod static-pod-node01

# Check container status
kubectl get pod static-pod-node01 -o jsonpath='{.status.containerStatuses[0].state}'

# Common issues:
# - Image pull errors
# - Missing volumes
# - Resource constraints
# - Application errors
```

### Cannot Delete Static Pod

```bash
# kubectl delete doesn't work for static Pods
kubectl delete pod static-pod-node01
# Pod recreated immediately!

# Solution: Remove manifest file
ssh node01
sudo rm /etc/kubernetes/manifests/static-pod.yaml

# Verify deletion
kubectl get pods
```

### Mirror Pod Not Appearing

```bash
# 1. Check if API server is running
kubectl cluster-info

# 2. Check kubelet connection to API server
journalctl -u kubelet | grep apiserver

# 3. Verify kubelet is reporting to API server
kubectl get nodes

# 4. Check for kubelet errors
journalctl -u kubelet -f
```

### Static Pod Path Not Working

```bash
# 1. Verify kubelet config
cat /var/lib/kubelet/config.yaml | grep staticPodPath

# 2. Check directory exists and has correct permissions
ls -ld /etc/kubernetes/manifests
# Should be: drwxr-xr-x

# 3. Restart kubelet after config changes
sudo systemctl restart kubelet

# 4. Check kubelet status
sudo systemctl status kubelet
```

---

## Best Practices

1. **Use for control plane only**: Reserve static Pods for critical system components
2. **Consistent naming**: Use descriptive names to identify purpose
3. **Resource limits**: Always set resource requests and limits
4. **Host paths carefully**: Use hostPath volumes sparingly and securely
5. **Documentation**: Add labels and annotations explaining purpose
6. **Backup manifests**: Keep copies of static Pod manifests
7. **Version control**: Track changes to static Pod configurations
8. **Test before production**: Validate manifests before deploying
9. **Monitor health**: Use liveness and readiness probes
10. **Minimize dependencies**: Avoid external dependencies when possible

---

## Exam Tips

1. **Know the location**: Default is `/etc/kubernetes/manifests`
2. **Find the path**: Check kubelet config file for `staticPodPath`
3. **Naming convention**: Static Pods have node name appended
4. **Cannot use kubectl delete**: Must remove manifest file to delete
5. **Mirror Pods**: API server creates read-only mirrors for visibility
6. **Control plane**: API server, scheduler, controller-manager run as static Pods
7. **Owned by Node**: Check `ownerReferences` to identify static Pods
8. **Auto-restart**: Kubelet automatically restarts failed static Pods
9. **Update method**: Edit manifest file; kubelet detects and recreates
10. **Quick identification**: `kubectl get pods -A` shows node suffix

---

## Quick Commands Reference

```bash
# Find static Pod path
cat /var/lib/kubelet/config.yaml | grep staticPodPath
ps aux | grep kubelet | grep pod-manifest-path

# Create static Pod
kubectl run static-pod --image=nginx --dry-run=client -o yaml > /etc/kubernetes/manifests/static-pod.yaml

# List all Pods (identify static Pods by node suffix)
kubectl get pods -A

# View static Pod manifests on node
ls -l /etc/kubernetes/manifests/

# Update static Pod
vi /etc/kubernetes/manifests/static-pod.yaml
# Save and wait for kubelet to detect changes

# Delete static Pod
rm /etc/kubernetes/manifests/static-pod.yaml

# Check if Pod is static
kubectl get pod <pod-name> -o yaml | grep -A5 ownerReferences

# View kubelet logs
journalctl -u kubelet -f

# Restart kubelet
sudo systemctl restart kubelet
sudo systemctl status kubelet

# Validate manifest syntax
kubectl apply --dry-run=client -f /etc/kubernetes/manifests/pod.yaml
```

---

## Complete Example: Setting Up Static Pod

```bash
# Step 1: Find static Pod path
STATIC_PATH=$(cat /var/lib/kubelet/config.yaml | grep staticPodPath | awk '{print $2}')
echo "Static Pod path: $STATIC_PATH"

# Step 2: Create static Pod manifest
cat <<EOF > $STATIC_PATH/critical-service.yaml
apiVersion: v1
kind: Pod
metadata:
  name: critical-service
  labels:
    app: critical
    tier: system
spec:
  containers:
  - name: app
    image: nginx:alpine
    ports:
    - containerPort: 80
      hostPort: 8080
    resources:
      requests:
        memory: "64Mi"
        cpu: "50m"
      limits:
        memory: "128Mi"
        cpu: "100m"
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 10
      periodSeconds: 5
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 3
EOF

# Step 3: Wait for kubelet to create Pod
sleep 10

# Step 4: Verify Pod creation
kubectl get pods

# Step 5: Check Pod details
POD_NAME=$(kubectl get pods -o name | grep critical-service)
kubectl describe $POD_NAME

# Step 6: Test service (accessible on node:8080)
NODE_IP=$(kubectl get node -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
curl http://$NODE_IP:8080

# Step 7: Update Pod (change image)
sed -i 's/nginx:alpine/nginx:latest/' $STATIC_PATH/critical-service.yaml

# Wait for recreation
sleep 10

# Verify update
kubectl describe $POD_NAME | grep Image

# Step 8: Delete Pod
rm $STATIC_PATH/critical-service.yaml

# Verify deletion
kubectl get pods
```

---

## Related Topics

- [kubelet.md](kubelet.md) – Kubelet agent that manages static Pods
- [kube_apiserver.md](kube_apiserver.md) – API server and mirror Pods
- [daemonsets.md](daemonsets.md) – Similar concept but managed by API server
- Control Plane Components – Components that run as static Pods
- Pod Lifecycle – Understanding Pod creation and management

[← Back to CKA Notes](../README.md)
