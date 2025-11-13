# Labels and Selectors

[← Back to CKA Notes](../README.md)

## Overview

Labels are key-value pairs attached to Kubernetes objects (Pods, Services, Deployments, Nodes, etc.) that identify and organize resources. Selectors allow you to filter and query objects based on their labels. Together, they form the foundation for grouping, selecting, and managing resources in Kubernetes.

## Why Labels and Selectors?

- **Organization**: Group related resources logically (environment, tier, version)
- **Selection**: Query and filter objects based on criteria
- **Loose coupling**: Services find Pods, ReplicaSets manage Pods, all via labels
- **Flexibility**: Add/remove/modify labels without recreating objects

---

## Labels

### Label Format

Labels are key-value pairs with specific syntax rules:

**Key rules:**
- Optional prefix (max 253 chars) + name (max 63 chars)
- Format: `prefix/name` or just `name`
- Valid characters: alphanumeric, `-`, `_`, `.`
- Must start and end with alphanumeric

**Value rules:**
- Max 63 characters
- Valid characters: alphanumeric, `-`, `_`, `.`
- Can be empty

### Common Label Patterns

```yaml
# Environment labels
environment: production
environment: staging
environment: development

# Application tier
tier: frontend
tier: backend
tier: cache
tier: database

# Release/version
version: v1.2.3
release: stable
release: canary

# Team/ownership
team: platform
owner: devops

# Custom business logic
customer: acme-corp
cost-center: engineering
```

### Adding Labels to Pods

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
  labels:
    app: web-server
    environment: production
    tier: frontend
    version: v1.0.0
spec:
  containers:
  - name: nginx
    image: nginx:latest
```

### Adding Labels to Other Resources

```yaml
# Deployment with labels
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-deployment
  labels:
    app: backend
    tier: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
        tier: api
        version: v2.1.0
    spec:
      containers:
      - name: api
        image: myapi:2.1.0
```

### Node Labels

Nodes can have labels for scheduling decisions:

```yaml
# Built-in node labels
kubernetes.io/hostname: node01
kubernetes.io/os: linux
kubernetes.io/arch: amd64
node.kubernetes.io/instance-type: m5.large

# Custom node labels
disktype: ssd
environment: production
zone: us-east-1a
gpu: nvidia-tesla
```

---

## Managing Labels

### Imperative Commands

```bash
# Add label to a Pod
kubectl label pod web-pod app=frontend

# Add multiple labels
kubectl label pod web-pod tier=frontend environment=prod

# Add label to a node
kubectl label node node01 disktype=ssd

# Update existing label (requires --overwrite)
kubectl label pod web-pod version=v2.0.0 --overwrite

# Remove a label (use minus sign)
kubectl label pod web-pod environment-

# Label all Pods in a namespace
kubectl label pods --all environment=production

# Label resources matching a selector
kubectl label pods -l app=web tier=frontend
```

### Show Labels

```bash
# Show all Pods with labels
kubectl get pods --show-labels

# Show specific label columns
kubectl get pods -L app,environment,tier

# Show node labels
kubectl get nodes --show-labels

# Describe to see all labels
kubectl describe pod web-pod
```

---

## Selectors

Selectors filter resources based on label criteria. There are two types:

### 1. Equality-Based Selectors

Match labels using `=`, `==`, or `!=`:

```bash
# Get Pods where app=frontend
kubectl get pods -l app=frontend

# Get Pods where environment is production
kubectl get pods -l environment=production

# Get Pods where tier is NOT backend
kubectl get pods -l tier!=backend

# Multiple conditions (AND logic)
kubectl get pods -l app=web,environment=production
```

**In YAML (equality-based):**

```yaml
selector:
  app: frontend
  tier: web
```

### 2. Set-Based Selectors

More expressive selection using `in`, `notin`, and `exists`:

```bash
# Get Pods where environment is production OR staging
kubectl get pods -l 'environment in (production,staging)'

# Get Pods where tier is NOT frontend or backend
kubectl get pods -l 'tier notin (frontend,backend)'

# Get Pods that have the 'app' label (any value)
kubectl get pods -l app

# Get Pods that don't have the 'app' label
kubectl get pods -l '!app'

# Complex query
kubectl get pods -l 'environment in (production),tier=frontend'
```

**In YAML (set-based):**

```yaml
selector:
  matchLabels:
    app: web
  matchExpressions:
  - key: environment
    operator: In
    values:
    - production
    - staging
  - key: tier
    operator: NotIn
    values:
    - cache
```

---

## Practical Examples

### Example 1: Service Selecting Pods

```yaml
# Pods with labels
apiVersion: v1
kind: Pod
metadata:
  name: web-1
  labels:
    app: nginx
    tier: frontend
spec:
  containers:
  - name: nginx
    image: nginx

---
# Service selecting those Pods
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: nginx
    tier: frontend
  ports:
  - port: 80
    targetPort: 80
```

### Example 2: Deployment with Label Selectors

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-deployment
  labels:
    app: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
      tier: backend
    matchExpressions:
    - key: environment
      operator: In
      values:
      - production
      - staging
  template:
    metadata:
      labels:
        app: api
        tier: backend
        environment: production
    spec:
      containers:
      - name: api
        image: myapi:latest
```

### Example 3: Node Selector for Pod Placement

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod
spec:
  nodeSelector:
    gpu: nvidia-tesla
    disktype: ssd
  containers:
  - name: ml-app
    image: tensorflow:latest
```

**Setup:**

```bash
# Label the node first
kubectl label node node01 gpu=nvidia-tesla disktype=ssd

# Create the Pod
kubectl apply -f gpu-pod.yaml

# Verify placement
kubectl get pod gpu-pod -o wide
```

### Example 4: ReplicaSet Using Labels

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
      version: v1
  template:
    metadata:
      labels:
        app: frontend
        version: v1
        tier: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
```

---

## Advanced Selector Queries

### Using kubectl with Complex Selectors

```bash
# AND condition (comma-separated)
kubectl get pods -l app=web,environment=production

# OR condition using 'in'
kubectl get pods -l 'environment in (dev,staging,production)'

# NOT condition
kubectl get pods -l app!=cache

# Exclude multiple values
kubectl get pods -l 'tier notin (cache,queue)'

# Check if label exists
kubectl get pods -l version

# Check if label doesn't exist
kubectl get pods -l '!version'

# Combine multiple conditions
kubectl get pods -l 'app=web,environment in (production,staging),tier!=cache'
```

### Field Selector (Bonus)

Not labels, but similar concept for filtering by object fields:

```bash
# Get Running Pods
kubectl get pods --field-selector status.phase=Running

# Get Pods on specific node
kubectl get pods --field-selector spec.nodeName=node01

# Combine field and label selectors
kubectl get pods --field-selector status.phase=Running -l app=web
```

---

## Recommended Labels (Kubernetes Best Practices)

Kubernetes suggests these standard labels:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
  labels:
    app.kubernetes.io/name: myapp
    app.kubernetes.io/instance: myapp-prod
    app.kubernetes.io/version: "1.2.3"
    app.kubernetes.io/component: backend
    app.kubernetes.io/part-of: myplatform
    app.kubernetes.io/managed-by: helm
spec:
  containers:
  - name: app
    image: myapp:1.2.3
```

**Common recommended labels:**

- `app.kubernetes.io/name` – Application name
- `app.kubernetes.io/instance` – Unique instance identifier
- `app.kubernetes.io/version` – Application version
- `app.kubernetes.io/component` – Component within architecture (database, cache, etc.)
- `app.kubernetes.io/part-of` – Higher-level application this is part of
- `app.kubernetes.io/managed-by` – Tool managing this resource (helm, kustomize, etc.)

---

## Label Selector Operators

| Operator | Type | Description | Example |
|----------|------|-------------|---------|
| `=` or `==` | Equality | Equals | `app=web` |
| `!=` | Inequality | Not equals | `tier!=cache` |
| `in` | Set | Value in list | `env in (prod,staging)` |
| `notin` | Set | Value not in list | `tier notin (cache,queue)` |
| `exists` | Existence | Label exists | `version` |
| `!` | Non-existence | Label doesn't exist | `!deprecated` |

---

## Common Patterns and Use Cases

### 1. Blue-Green Deployment

```yaml
# Blue version
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: blue
  template:
    metadata:
      labels:
        app: myapp
        version: blue
    spec:
      containers:
      - name: app
        image: myapp:v1

---
# Green version
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: green
  template:
    metadata:
      labels:
        app: myapp
        version: green
    spec:
      containers:
      - name: app
        image: myapp:v2

---
# Service (switch between blue/green by changing selector)
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp
    version: blue  # Change to 'green' to switch traffic
  ports:
  - port: 80
```

### 2. Canary Deployment

```yaml
# Stable version (90% traffic)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-stable
spec:
  replicas: 9
  selector:
    matchLabels:
      app: myapp
      track: stable
  template:
    metadata:
      labels:
        app: myapp
        track: stable
    spec:
      containers:
      - name: app
        image: myapp:v1

---
# Canary version (10% traffic)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
      track: canary
  template:
    metadata:
      labels:
        app: myapp
        track: canary
    spec:
      containers:
      - name: app
        image: myapp:v2

---
# Service selecting both
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp  # Selects both stable and canary
  ports:
  - port: 80
```

### 3. Multi-Tier Application

```yaml
# Database tier
kubectl run db --image=postgres --labels="app=myapp,tier=database,env=prod"

# Backend tier
kubectl run api --image=myapi --labels="app=myapp,tier=backend,env=prod"

# Frontend tier
kubectl run web --image=nginx --labels="app=myapp,tier=frontend,env=prod"

# Query by tier
kubectl get pods -l app=myapp,tier=backend

# Query all app components
kubectl get pods -l app=myapp

# Query production environment
kubectl get pods -l env=prod
```

---

## Troubleshooting

### Issue: Service Has No Endpoints

```bash
# Check Service selector
kubectl describe service myapp-service

# Check Pod labels
kubectl get pods --show-labels

# Verify labels match
kubectl get pods -l app=myapp  # Use Service's selector

# Common problem: Typo in labels or selector
```

### Issue: Deployment Not Managing Pods

```bash
# Check Deployment selector
kubectl get deployment myapp -o yaml | grep -A5 selector

# Check Pod labels
kubectl get pods --show-labels

# Ensure template labels match selector
kubectl describe deployment myapp
```

### Issue: Node Selector Not Working

```bash
# Check node labels
kubectl get nodes --show-labels

# Verify nodeSelector in Pod spec
kubectl get pod mypod -o yaml | grep -A5 nodeSelector

# Check if Pod is Pending
kubectl describe pod mypod
```

---

## Best Practices

1. **Use meaningful labels**: Choose descriptive, consistent naming
2. **Don't overuse labels**: Too many labels make queries complex
3. **Follow conventions**: Use recommended Kubernetes label prefixes
4. **Version everything**: Include version labels for rollback capability
5. **Environment labels**: Always tag resources with environment (prod, staging, dev)
6. **Avoid special characters**: Stick to alphanumeric, `-`, `_`, `.`
7. **Document label schema**: Maintain team documentation on label usage
8. **Immutable selectors**: Deployment/ReplicaSet selectors cannot change after creation

---

## Exam Tips

1. **Practice imperative commands**: `kubectl label` saves time
2. **Show labels quickly**: `kubectl get pods --show-labels` or `-L app,tier`
3. **Know selector syntax**: Both equality (`=`) and set-based (`in`)
4. **Remember the operators**: `in`, `notin`, `exists`, `!`
5. **Selector vs template labels**: Template labels must include selector labels
6. **Use quotes for set-based**: `-l 'environment in (prod,staging)'`
7. **Label removal**: Use minus sign: `kubectl label pod mypod app-`
8. **Common use case**: Services select Pods via labels

---

## Quick Commands Reference

```bash
# Add label
kubectl label pod mypod app=web

# Update label
kubectl label pod mypod app=api --overwrite

# Remove label
kubectl label pod mypod app-

# Show labels
kubectl get pods --show-labels
kubectl get pods -L app,tier,environment

# Select by label (equality)
kubectl get pods -l app=web
kubectl get pods -l app=web,tier=frontend

# Select by label (set-based)
kubectl get pods -l 'environment in (prod,staging)'
kubectl get pods -l 'tier notin (cache,queue)'
kubectl get pods -l app

# Label nodes
kubectl label node node01 disktype=ssd

# Label all resources
kubectl label pods --all environment=dev
```

---

## Related Topics

- [kube_scheduler.md](kube_scheduler.md) – Node selection using labels
- [services.md](services.md) – Services use selectors to find Pods
- Annotations – Non-identifying metadata
- Node Affinity – Advanced node selection using labels

[← Back to CKA Notes](../README.md)
