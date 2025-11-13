# Kubernetes Services

[← Back to CKA Notes](../README.md)

## Overview

A Kubernetes Service is an abstraction that defines a logical set of Pods and a policy to access them. Services enable loose coupling between dependent Pods and provide stable network endpoints even as Pods are created and destroyed.

## Why Services?

- **Stable endpoint**: Pods are ephemeral; Services provide a consistent IP and DNS name
- **Load balancing**: Traffic is distributed across multiple Pod replicas
- **Service discovery**: Built-in DNS allows easy name-based communication between components

## Service Types

### 1. ClusterIP (Default)

Exposes the Service on an internal cluster IP. The Service is only accessible from within the cluster.

**Use case**: Internal microservices communication

**Example:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 80          # Service port
      targetPort: 8080  # Pod port
```

**Access from within cluster:**
```bash
# From another Pod
curl http://backend-service:80
curl http://backend-service.default.svc.cluster.local:80
```

**Create matching deployment:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 8080
```

---

### 2. NodePort

Exposes the Service on each Node's IP at a static port (30000-32767 range). A ClusterIP Service is automatically created, and the NodePort routes to it.

**Use case**: Expose Services externally for testing or development, or when you have your own load balancer

**Example:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
    - protocol: TCP
      port: 80          # Service port
      targetPort: 8080  # Pod port
      nodePort: 30080   # Optional: Kubernetes assigns if not specified
```

**Access patterns:**
```bash
# From outside the cluster
curl http://<NODE_IP>:30080

# Get node IPs
kubectl get nodes -o wide

# From within cluster (ClusterIP still works)
curl http://frontend-service:80
```

**Create matching deployment:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: webapp
        image: nginx:alpine
        ports:
        - containerPort: 8080
```

---

### 3. LoadBalancer

Creates an external load balancer in the cloud provider (AWS, GCP, Azure) and assigns a fixed external IP to the Service.

**Use case**: Production workloads that need external access with automatic load balancing

**Example:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - protocol: TCP
      port: 80          # Load balancer port
      targetPort: 8080  # Pod port
```

**Access patterns:**
```bash
# Get external IP (may take a few minutes to provision)
kubectl get svc web-service

# Access from anywhere
curl http://<EXTERNAL_IP>:80
```

**Create matching deployment:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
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
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 8080
```

**Cloud provider annotations (AWS example):**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
```

---

## Common Service Operations

### Create and inspect Services

```bash
# Create Service from YAML
kubectl apply -f service.yaml

# List all Services
kubectl get svc
kubectl get services

# Detailed Service information
kubectl describe svc <service-name>

# Get Service with extended output
kubectl get svc <service-name> -o wide

# Get Service YAML definition
kubectl get svc <service-name> -o yaml
```

### Test Service connectivity

```bash
# Get endpoints (actual Pod IPs)
kubectl get endpoints <service-name>

# Run temporary Pod for testing
kubectl run test-pod --rm -it --image=busybox -- sh
# Inside the Pod:
wget -qO- http://<service-name>:<port>

# Port forward to local machine
kubectl port-forward svc/<service-name> 8080:80
# Access via localhost:8080
```

### Service DNS

```bash
# Within the same namespace
http://<service-name>:<port>

# From different namespace
http://<service-name>.<namespace>.svc.cluster.local:<port>

# Test DNS resolution
kubectl run test-pod --rm -it --image=busybox -- nslookup <service-name>
```

---

## Service Selection Mechanism

Services use label selectors to determine which Pods to route traffic to:

```yaml
# Service selector
spec:
  selector:
    app: myapp
    tier: frontend

# Matching Pod labels
metadata:
  labels:
    app: myapp
    tier: frontend
```

**Endpoints controller** continuously monitors Pods matching the selector and updates the Service endpoints automatically.

---

## SessionAffinity

Control whether requests from the same client go to the same Pod:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: sticky-service
spec:
  type: ClusterIP
  sessionAffinity: ClientIP  # Default: None
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 10800  # 3 hours
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 8080
```

---

## Multi-Port Services

A Service can expose multiple ports:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: multi-port-service
spec:
  type: ClusterIP
  selector:
    app: myapp
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
    - name: https
      protocol: TCP
      port: 443
      targetPort: 8443
```

---

## Headless Services

For direct Pod-to-Pod communication without load balancing (ClusterIP set to `None`):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: database-headless
spec:
  clusterIP: None
  selector:
    app: database
  ports:
    - port: 3306
      targetPort: 3306
```

**Use cases:**
- StatefulSets needing stable network identities
- Client-side load balancing
- Direct Pod discovery via DNS (returns all Pod IPs)

```bash
# DNS returns all Pod IPs
nslookup database-headless
```

---

## ExternalName Service

Maps a Service to a DNS name (useful for external services):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: database.example.com
```

---

## Quick Comparison

| Type | Scope | IP Assignment | Use Case |
|------|-------|---------------|----------|
| **ClusterIP** | Internal only | Cluster IP | Internal microservices |
| **NodePort** | External via NodeIP:Port | Cluster IP + Node ports | Development/testing |
| **LoadBalancer** | External via cloud LB | Cluster IP + External IP | Production external access |
| **ExternalName** | DNS alias | None | External service mapping |

---

## Troubleshooting

```bash
# Check Service exists and has endpoints
kubectl get svc <service-name>
kubectl get endpoints <service-name>

# Verify Pod labels match Service selector
kubectl get pods --show-labels
kubectl describe svc <service-name>

# Check kube-proxy logs (runs on each node)
kubectl logs -n kube-system -l k8s-app=kube-proxy

# Test connectivity from within cluster
kubectl run debug --rm -it --image=nicolaka/netshoot -- bash
curl http://<service-name>:<port>

# Check iptables rules (NodePort/ClusterIP)
# On the node:
sudo iptables-save | grep <service-name>
```

---

## Exam Tips

1. **Know the differences** between ClusterIP, NodePort, and LoadBalancer
2. **Practice creating Services** imperatively:
   ```bash
   kubectl expose deployment <name> --port=80 --target-port=8080 --type=NodePort
   ```
3. **Understand selectors**: Service must match Pod labels exactly
4. **Remember port terminology**:
   - `port`: Service's port
   - `targetPort`: Pod's container port
   - `nodePort`: External port on Node (NodePort only)
5. **Check endpoints**: If no endpoints, Pods aren't matching the selector
6. **DNS naming**: `<service>.<namespace>.svc.cluster.local`

---

## Related Topics

- [kube_proxy.md](kube_proxy.md) – How kube-proxy implements Services
- Ingress – Layer 7 load balancing (HTTP/HTTPS routing)
- Network Policies – Control traffic between Pods
- EndpointSlices – Scalable endpoints tracking

[← Back to CKA Notes](../README.md)
