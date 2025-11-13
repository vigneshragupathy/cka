# Manual Scheduling

[← Back to CKA Notes](../README.md)

## Overview

Kubernetes normally relies on the kube-scheduler to assign Pods to nodes automatically. However, you can bypass the scheduler and manually schedule Pods using either the `nodeName` field or by creating a `Binding` object. This is useful for testing, debugging, or when you need precise control over Pod placement.

## Why Manual Scheduling?

- **Testing**: Verify node-specific behavior without scheduler interference
- **Debugging**: Troubleshoot scheduler issues by placing Pods directly
- **Custom logic**: Implement your own scheduling logic outside the default scheduler
- **Scheduler failure**: Manually place Pods when kube-scheduler is unavailable

---

## Method 1: Using nodeName

The simplest way to manually schedule a Pod is to set the `nodeName` field in the Pod spec. This tells Kubernetes to run the Pod on a specific node, completely bypassing the scheduler.

### Basic Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: manual-pod
spec:
  nodeName: node01  # Directly assign to node01
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

### How it Works

1. **Scheduler bypass**: When `nodeName` is set, the scheduler ignores this Pod
2. **Direct assignment**: The kubelet on the specified node picks up the Pod
3. **No validation**: Kubernetes doesn't check if the node has enough resources
4. **Immediate binding**: Pod is bound to the node immediately upon creation

### Practical Example with Resource Requests

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-server
  labels:
    app: web
spec:
  nodeName: worker-node-2
  containers:
  - name: nginx
    image: nginx:1.21
    resources:
      requests:
        memory: "128Mi"
        cpu: "250m"
      limits:
        memory: "256Mi"
        cpu: "500m"
    ports:
    - containerPort: 80
```

### Important Considerations

- **Node must exist**: If the node doesn't exist, the Pod will remain in Pending state
- **No resource checking**: Pod may fail if the node lacks sufficient resources
- **No affinity/taints**: nodeName bypasses node affinity, taints, and tolerations
- **Irreversible**: Once set, you cannot change nodeName (must delete and recreate)

### Testing nodeName

```bash
# Get available nodes
kubectl get nodes

# Create Pod with nodeName
kubectl apply -f pod-with-nodename.yaml

# Verify Pod is on the correct node
kubectl get pod manual-pod -o wide

# Check Pod status
kubectl describe pod manual-pod
```

---

## Method 2: Using Binding Object

A more advanced method is to create a `Binding` object. This mimics what the scheduler does internally and is useful when working with Pods that are already created but not yet scheduled.

### What is a Binding?

A Binding is a Kubernetes object that associates a Pod with a node. When the scheduler assigns a Pod to a node, it creates a Binding object behind the scenes.

### Binding Workflow

1. Create a Pod **without** `nodeName` (it will stay in Pending state)
2. Create a Binding object that links the Pod to a target node
3. The kubelet on that node starts running the Pod

### Step 1: Create Pod Without Scheduling

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: unscheduled-pod
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

```bash
# Create the Pod (it will be Pending)
kubectl apply -f unscheduled-pod.yaml

# Verify Pod is Pending
kubectl get pods
# NAME                READY   STATUS    RESTARTS   AGE
# unscheduled-pod     0/1     Pending   0          5s
```

### Step 2: Create Binding Object

```yaml
apiVersion: v1
kind: Binding
metadata:
  name: unscheduled-pod  # Must match the Pod name
target:
  apiVersion: v1
  kind: Node
  name: node01  # Target node name
```

### Step 3: Apply Binding via API

**Note**: Bindings cannot be created with `kubectl apply`. You must POST directly to the API server.

```bash
# Create binding JSON
cat <<EOF > binding.json
{
  "apiVersion": "v1",
  "kind": "Binding",
  "metadata": {
    "name": "unscheduled-pod"
  },
  "target": {
    "apiVersion": "v1",
    "kind": "Node",
    "name": "node01"
  }
}
EOF

# POST to the API server
kubectl proxy &  # Start proxy in background
PROXY_PID=$!

curl -X POST \
  http://localhost:8001/api/v1/namespaces/default/pods/unscheduled-pod/binding \
  -H "Content-Type: application/json" \
  -d @binding.json

kill $PROXY_PID  # Stop proxy
```

### Alternative: Using kubectl with --raw

```bash
# Create binding YAML
cat <<EOF > binding.yaml
apiVersion: v1
kind: Binding
metadata:
  name: unscheduled-pod
target:
  apiVersion: v1
  kind: Node
  name: node01
EOF

# Convert to JSON and POST
kubectl create --raw /api/v1/namespaces/default/pods/unscheduled-pod/binding \
  -f binding.yaml
```

### Verify Binding

```bash
# Check Pod is now Running on node01
kubectl get pod unscheduled-pod -o wide

# Describe Pod to see binding event
kubectl describe pod unscheduled-pod
```

---

## Complete Manual Scheduling Example

### Scenario: Schedule Pod to Specific Node

```bash
# List available nodes
kubectl get nodes

# Create Pod manifest
cat <<EOF > nginx-manual.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-manual
  labels:
    app: nginx
    environment: production
spec:
  nodeName: worker-node-1  # Replace with actual node name
  containers:
  - name: nginx
    image: nginx:1.21-alpine
    ports:
    - containerPort: 80
      name: http
    resources:
      requests:
        memory: "64Mi"
        cpu: "100m"
      limits:
        memory: "128Mi"
        cpu: "200m"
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

# Apply the Pod
kubectl apply -f nginx-manual.yaml

# Verify placement
kubectl get pod nginx-manual -o wide
```

---

## Comparison: nodeName vs Binding

| Aspect | nodeName | Binding |
|--------|----------|---------|
| **Complexity** | Simple | Complex (requires API call) |
| **When to set** | At Pod creation | After Pod creation |
| **Use case** | Quick manual scheduling | Mimicking scheduler behavior |
| **API method** | Standard `kubectl apply` | Direct API POST |
| **Scheduler involvement** | Completely bypassed | Completely bypassed |
| **Reversibility** | Cannot change | Cannot change |

---

## Common Use Cases

### 1. Schedule Pod to Specific Node

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: database-pod
spec:
  nodeName: storage-optimized-node
  containers:
  - name: postgres
    image: postgres:14
    env:
    - name: POSTGRES_PASSWORD
      value: secret
```

### 2. Testing Node Failure Scenarios

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
spec:
  nodeName: node-to-test
  containers:
  - name: busybox
    image: busybox
    command: ["sleep", "3600"]
```

### 3. Custom Scheduler Implementation

When building a custom scheduler, you create Pods without nodeName, then your scheduler creates Binding objects.

```bash
# Watch for unscheduled Pods
kubectl get pods --field-selector=spec.nodeName=,status.phase=Pending

# Your custom scheduler would then create Bindings for these Pods
```

---

## Troubleshooting

### Pod Stuck in Pending

```bash
# Check if node exists
kubectl get nodes | grep <node-name>

# Check Pod events
kubectl describe pod <pod-name>

# Common issues:
# - Node doesn't exist
# - Node is NotReady
# - Node is cordoned (unschedulable)
```

### Pod Fails to Start After Binding

```bash
# Check node resources
kubectl describe node <node-name>

# Check kubelet logs on the node
ssh <node-name>
sudo journalctl -u kubelet -f

# Check Pod logs
kubectl logs <pod-name>
```

### Cannot Create Binding

```bash
# Ensure Pod exists and is in Pending state
kubectl get pod <pod-name>

# Verify API server connectivity
kubectl cluster-info

# Check RBAC permissions
kubectl auth can-i create bindings
```

---

## Best Practices

1. **Use nodeSelector or affinity instead**: For most cases, use declarative scheduling constraints
2. **Reserve manual scheduling for specific scenarios**: Testing, debugging, custom schedulers
3. **Verify node health**: Always check node status before manual scheduling
4. **Document why**: Add annotations explaining why manual scheduling was used
5. **Monitor resources**: Ensure the target node has sufficient capacity
6. **Avoid in production**: Manual scheduling breaks automation and scaling

### Better Alternatives for Production

```yaml
# Use nodeSelector for simple node selection
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  nodeSelector:
    disktype: ssd
    environment: production
  containers:
  - name: app
    image: myapp:latest

---
# Use node affinity for complex rules
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: kubernetes.io/hostname
            operator: In
            values:
            - node01
            - node02
  containers:
  - name: app
    image: myapp:latest
```

---

## Exam Tips

1. **Know nodeName**: Fastest way to manually schedule a Pod
2. **Understand Binding**: Know it exists and how scheduler uses it internally
3. **Practice both methods**: Be comfortable with nodeName and Binding creation
4. **Remember the API endpoint**: `/api/v1/namespaces/<namespace>/pods/<pod-name>/binding`
5. **Check node names**: Use `kubectl get nodes` to verify node names before scheduling
6. **Binding requires API call**: Cannot use `kubectl apply`, must use `kubectl create --raw` or curl
7. **Pod must be Pending**: Binding only works on Pods not yet scheduled

---

## Quick Commands Reference

```bash
# List all nodes
kubectl get nodes

# Get node details
kubectl get nodes -o wide

# Create Pod with nodeName
kubectl run test-pod --image=nginx --dry-run=client -o yaml > pod.yaml
# Edit pod.yaml to add nodeName field
kubectl apply -f pod.yaml

# Check Pod placement
kubectl get pod <pod-name> -o wide

# Describe Pod to see scheduling info
kubectl describe pod <pod-name>

# Delete and recreate to change node
kubectl delete pod <pod-name>
kubectl apply -f <modified-pod.yaml>

# Create Binding via API
kubectl create --raw /api/v1/namespaces/default/pods/<pod-name>/binding \
  -f binding.yaml
```

---

## Related Topics

- [kube_scheduler.md](kube_scheduler.md) – How the scheduler assigns Pods to nodes
- Node Affinity – Declarative node selection rules
- Taints and Tolerations – Node-level Pod placement control
- DaemonSets – Automatic Pod scheduling to all nodes

[← Back to CKA Notes](../README.md)
