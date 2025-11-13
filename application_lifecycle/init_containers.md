# Init Containers

[← Back to CKA Notes](../README.md)

## Overview

Init containers are specialized containers that run and complete **before** the main application containers start in a Pod. They run sequentially, one at a time, and each must complete successfully before the next one starts. Once all init containers have completed, Kubernetes initializes the Pod and starts the main containers.

## Why Init Containers?

- **Separation of concerns**: Keep initialization logic separate from application code
- **Sequential execution**: Guaranteed order of execution
- **Wait for dependencies**: Wait for services, databases, or APIs to be ready
- **Setup operations**: Populate volumes, download data, configure files
- **Security**: Run privileged setup without giving privileges to main containers
- **Different images**: Use different tools/images for setup vs runtime
- **Retry logic**: Automatically restart on failure until successful

---

## Key Characteristics

| Feature | Init Containers | Main Containers |
|---------|----------------|-----------------|
| **Execution** | Sequential (one at a time) | Parallel (all at once) |
| **Timing** | Before main containers | After all init containers |
| **Restart** | Restart until success | Restart based on policy |
| **Probes** | No readiness/liveness probes | Support all probe types |
| **Resources** | Separate resource calculation | Combined resource calculation |
| **Lifecycle** | Must complete successfully | Run continuously |
| **Purpose** | One-time setup tasks | Application runtime |

---

## How Init Containers Work

```
Pod Lifecycle with Init Containers:

1. Pod Created
2. Init Container 1 starts → runs → completes ✓
3. Init Container 2 starts → runs → completes ✓
4. Init Container 3 starts → runs → completes ✓
5. All Main Containers start in parallel
6. Pod is Ready (when all containers are ready)
```

**Visual Flow**:
```
┌─────────────────────────────────────────┐
│              Pod                        │
│                                         │
│  Init Containers (Sequential):         │
│  ┌──────────┐                          │
│  │  Init 1  │ ──→ Success              │
│  └──────────┘                          │
│       ↓                                 │
│  ┌──────────┐                          │
│  │  Init 2  │ ──→ Success              │
│  └──────────┘                          │
│       ↓                                 │
│  ┌──────────┐                          │
│  │  Init 3  │ ──→ Success              │
│  └──────────┘                          │
│       ↓                                 │
│  Main Containers (Parallel):           │
│  ┌──────────┐  ┌──────────┐           │
│  │   App    │  │ Sidecar  │           │
│  └──────────┘  └──────────┘           │
└─────────────────────────────────────────┘
```

---

## Basic Syntax

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  initContainers:
  - name: init-myservice
    image: busybox
    command: ['sh', '-c', 'echo Init container 1']
  
  - name: init-mydb
    image: busybox
    command: ['sh', '-c', 'echo Init container 2']
  
  containers:
  - name: myapp
    image: nginx
    ports:
    - containerPort: 80
```

**Execution order**:
1. `init-myservice` runs and completes
2. `init-mydb` runs and completes
3. `myapp` container starts

---

## Common Use Cases

### 1. Wait for Service to be Ready

Wait for a dependent service before starting the application:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: wait-for-service
spec:
  initContainers:
  - name: wait-for-db
    image: busybox:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Waiting for database service to be ready..."
      until nslookup mysql-service.default.svc.cluster.local; do
        echo "Database not ready yet, waiting..."
        sleep 2
      done
      echo "Database service is ready!"
  
  - name: wait-for-redis
    image: busybox:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Waiting for Redis service..."
      until nc -z redis-service 6379; do
        echo "Redis not ready, waiting..."
        sleep 2
      done
      echo "Redis is ready!"
  
  containers:
  - name: app
    image: myapp:latest
    env:
    - name: DB_HOST
      value: mysql-service
    - name: REDIS_HOST
      value: redis-service
```

### 2. Clone Git Repository

Download code or configuration from Git before starting:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: git-clone-pod
spec:
  initContainers:
  - name: git-clone
    image: alpine/git:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Cloning repository..."
      git clone https://github.com/example/config.git /config
      echo "Clone completed!"
    volumeMounts:
    - name: config-volume
      mountPath: /config
  
  containers:
  - name: app
    image: nginx:1.21
    volumeMounts:
    - name: config-volume
      mountPath: /usr/share/nginx/html
      readOnly: true
  
  volumes:
  - name: config-volume
    emptyDir: {}
```

### 3. Database Schema Migration

Run database migrations before starting the application:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-migration
spec:
  initContainers:
  - name: db-migration
    image: myapp/migrator:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Running database migrations..."
      ./migrate -database "postgres://user:pass@db:5432/mydb" up
      echo "Migrations completed!"
    env:
    - name: DB_HOST
      value: postgres-service
    - name: DB_USER
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: username
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
  
  containers:
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
```

### 4. Download/Generate Configuration

Download or generate configuration files:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-generator
spec:
  initContainers:
  - name: generate-config
    image: busybox
    command: ['sh', '-c']
    args:
    - |
      echo "Generating configuration..."
      cat > /config/app.conf <<EOF
      server {
          listen 80;
          server_name example.com;
          root /usr/share/nginx/html;
      }
      EOF
      echo "Configuration generated!"
    volumeMounts:
    - name: config
      mountPath: /config
  
  - name: download-assets
    image: curlimages/curl:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Downloading assets..."
      curl -o /assets/logo.png https://example.com/logo.png
      curl -o /assets/style.css https://example.com/style.css
      echo "Assets downloaded!"
    volumeMounts:
    - name: assets
      mountPath: /assets
  
  containers:
  - name: nginx
    image: nginx:1.21
    volumeMounts:
    - name: config
      mountPath: /etc/nginx/conf.d
    - name: assets
      mountPath: /usr/share/nginx/html/assets
  
  volumes:
  - name: config
    emptyDir: {}
  - name: assets
    emptyDir: {}
```

### 5. Security Setup (Privileged Operations)

Perform privileged operations without giving privileges to main containers:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-setup
spec:
  initContainers:
  - name: set-permissions
    image: busybox
    command: ['sh', '-c']
    args:
    - |
      echo "Setting up permissions..."
      chown -R 1000:1000 /data
      chmod 755 /data
      echo "Permissions set!"
    volumeMounts:
    - name: data
      mountPath: /data
    securityContext:
      runAsUser: 0  # Run as root
  
  - name: install-certificates
    image: alpine:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Installing certificates..."
      cp /tmp/certs/* /usr/local/share/ca-certificates/
      update-ca-certificates
      echo "Certificates installed!"
    volumeMounts:
    - name: certs
      mountPath: /tmp/certs
    securityContext:
      privileged: true
  
  containers:
  - name: app
    image: myapp:latest
    volumeMounts:
    - name: data
      mountPath: /data
    securityContext:
      runAsUser: 1000  # Run as non-root
      runAsNonRoot: true
  
  volumes:
  - name: data
    emptyDir: {}
  - name: certs
    secret:
      secretName: app-certs
```

### 6. Wait for External Resource

Wait for external API or service:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: wait-for-api
spec:
  initContainers:
  - name: wait-for-external-api
    image: curlimages/curl:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Waiting for external API..."
      until curl -f https://api.example.com/health; do
        echo "API not ready, retrying in 5 seconds..."
        sleep 5
      done
      echo "API is ready!"
  
  containers:
  - name: app
    image: myapp:latest
    env:
    - name: API_ENDPOINT
      value: "https://api.example.com"
```

---

## Resource Management

### Resource Requests and Limits

Each init container can have its own resource specifications:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-init
spec:
  initContainers:
  - name: heavy-init
    image: myapp/setup:latest
    command: ['sh', '-c', 'echo Setup && sleep 10']
    resources:
      requests:
        memory: "256Mi"
        cpu: "500m"
      limits:
        memory: "512Mi"
        cpu: "1000m"
  
  containers:
  - name: app
    image: myapp:latest
    resources:
      requests:
        memory: "128Mi"
        cpu: "250m"
      limits:
        memory: "256Mi"
        cpu: "500m"
```

### Pod Resource Calculation

The **effective Pod resources** are calculated as:
- **Maximum** of any init container's request/limit
- **Sum** of all main containers' requests/limits

**Example**:
```yaml
initContainers:
- resources:
    requests:
      cpu: "1000m"    # Init 1
      memory: "512Mi"

containers:
- resources:
    requests:
      cpu: "500m"     # Main 1
      memory: "256Mi"
- resources:
    requests:
      cpu: "300m"     # Main 2
      memory: "128Mi"

# Effective Pod resources:
# CPU: max(1000m, 500m+300m) = 1000m
# Memory: max(512Mi, 256Mi+128Mi) = 512Mi
```

---

## Init Container States

View init container status:

```bash
# Get pod details
kubectl get pod myapp-pod

# Output shows init containers status
NAME         READY   STATUS     RESTARTS   AGE
myapp-pod    0/1     Init:0/2   0          5s

# Possible Init statuses:
# Init:0/2     - 0 of 2 init containers completed
# Init:1/2     - 1 of 2 init containers completed
# PodInitializing - All init containers completed, starting main containers
# Running      - All containers running
```

### Check Init Container Logs

```bash
# View logs from specific init container
kubectl logs myapp-pod -c init-myservice

# View logs from init container (if it failed)
kubectl logs myapp-pod -c init-mydb --previous

# Describe pod to see init container events
kubectl describe pod myapp-pod
```

### Init Container Failure

If an init container fails, the Pod will restart according to `restartPolicy`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: failing-init
spec:
  restartPolicy: Always  # Default - retry failed init containers
  
  initContainers:
  - name: will-fail
    image: busybox
    command: ['sh', '-c', 'exit 1']  # Will fail
  
  containers:
  - name: app
    image: nginx
    # This will never start because init container fails
```

```bash
# Pod will keep restarting
kubectl get pod failing-init

# Output:
# NAME           READY   STATUS                  RESTARTS   AGE
# failing-init   0/1     Init:CrashLoopBackOff   3          2m

# Check what went wrong
kubectl logs failing-init -c will-fail
kubectl describe pod failing-init
```

---

## Practical Examples

### Example 1: WordPress with MySQL Init Check

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: wordpress
spec:
  initContainers:
  - name: wait-for-mysql
    image: busybox:1.35
    command: ['sh', '-c']
    args:
    - |
      echo "Checking MySQL availability..."
      until nc -z mysql-service 3306; do
        echo "MySQL is unavailable - sleeping"
        sleep 2
      done
      echo "MySQL is up - continuing"
  
  containers:
  - name: wordpress
    image: wordpress:latest
    ports:
    - containerPort: 80
    env:
    - name: WORDPRESS_DB_HOST
      value: mysql-service:3306
    - name: WORDPRESS_DB_USER
      value: wordpress
    - name: WORDPRESS_DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: mysql-secret
          key: password
```

### Example 2: Application with Multiple Setup Steps

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: complex-app
spec:
  initContainers:
  # Step 1: Wait for dependencies
  - name: check-dependencies
    image: busybox:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Step 1: Checking dependencies..."
      until nc -z redis-service 6379; do
        echo "Waiting for Redis..."
        sleep 2
      done
      until nc -z postgres-service 5432; do
        echo "Waiting for PostgreSQL..."
        sleep 2
      done
      echo "All dependencies ready!"
  
  # Step 2: Download configuration
  - name: fetch-config
    image: curlimages/curl:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Step 2: Downloading configuration..."
      curl -o /config/app.json https://config-server/app/production
      echo "Configuration downloaded!"
    volumeMounts:
    - name: config
      mountPath: /config
  
  # Step 3: Run database migrations
  - name: db-migrate
    image: myapp/migrator:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Step 3: Running database migrations..."
      ./migrate up
      echo "Migrations completed!"
    env:
    - name: DATABASE_URL
      value: "postgresql://postgres-service:5432/myapp"
  
  # Step 4: Seed initial data
  - name: seed-data
    image: myapp/seeder:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Step 4: Seeding initial data..."
      ./seed --env production
      echo "Data seeding completed!"
  
  containers:
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
    volumeMounts:
    - name: config
      mountPath: /app/config
  
  volumes:
  - name: config
    emptyDir: {}
```

### Example 3: Populate Volume from Git

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: static-website
spec:
  initContainers:
  - name: git-clone
    image: alpine/git:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Cloning website content..."
      git clone --depth 1 --branch main \
        https://github.com/example/website.git /website
      echo "Content cloned successfully!"
    volumeMounts:
    - name: website-content
      mountPath: /website
  
  - name: build-assets
    image: node:16-alpine
    command: ['sh', '-c']
    args:
    - |
      echo "Building static assets..."
      cd /website
      npm install
      npm run build
      echo "Build completed!"
    volumeMounts:
    - name: website-content
      mountPath: /website
  
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
    volumeMounts:
    - name: website-content
      mountPath: /usr/share/nginx/html
      subPath: dist
      readOnly: true
  
  volumes:
  - name: website-content
    emptyDir: {}
```

### Example 4: Security and Permissions Setup

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-app
spec:
  # Security context for pod
  securityContext:
    fsGroup: 2000
    runAsNonRoot: true
    runAsUser: 1000
  
  initContainers:
  # Init container runs as root to set permissions
  - name: setup-permissions
    image: busybox
    command: ['sh', '-c']
    args:
    - |
      echo "Setting up directory permissions..."
      mkdir -p /data/logs /data/cache /data/uploads
      chown -R 1000:2000 /data
      chmod -R 775 /data
      echo "Permissions configured!"
    volumeMounts:
    - name: app-data
      mountPath: /data
    securityContext:
      runAsUser: 0  # Override to run as root
      runAsNonRoot: false
  
  # Copy configuration files
  - name: copy-config
    image: busybox
    command: ['sh', '-c']
    args:
    - |
      echo "Copying configuration files..."
      cp /config-template/* /app-config/
      sed -i 's/ENVIRONMENT/production/g' /app-config/app.conf
      echo "Configuration ready!"
    volumeMounts:
    - name: config-template
      mountPath: /config-template
    - name: app-config
      mountPath: /app-config
  
  containers:
  - name: app
    image: myapp:latest
    volumeMounts:
    - name: app-data
      mountPath: /data
    - name: app-config
      mountPath: /etc/app
  
  volumes:
  - name: app-data
    persistentVolumeClaim:
      claimName: app-pvc
  - name: config-template
    configMap:
      name: app-config-template
  - name: app-config
    emptyDir: {}
```

### Example 5: Conditional Init Container

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: conditional-init
spec:
  initContainers:
  - name: check-and-setup
    image: busybox
    command: ['sh', '-c']
    args:
    - |
      echo "Checking if setup is needed..."
      if [ ! -f /data/.initialized ]; then
        echo "First run - performing setup..."
        
        # Download initial data
        echo "Downloading data..."
        # wget https://example.com/data.tar.gz -O /tmp/data.tar.gz
        # tar -xzf /tmp/data.tar.gz -C /data
        
        # Mark as initialized
        touch /data/.initialized
        echo "Setup completed!"
      else
        echo "Already initialized - skipping setup"
      fi
    volumeMounts:
    - name: data
      mountPath: /data
  
  containers:
  - name: app
    image: myapp:latest
    volumeMounts:
    - name: data
      mountPath: /app/data
  
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: app-data
```

---

## Debugging Init Containers

### Check Init Container Status

```bash
# Get pod status
kubectl get pod myapp-pod

# Detailed pod description
kubectl describe pod myapp-pod

# Look for init container events:
# Events:
#   Type    Reason     Age   From               Message
#   ----    ------     ----  ----               -------
#   Normal  Scheduled  30s   default-scheduler  Successfully assigned default/myapp-pod to node1
#   Normal  Pulling    29s   kubelet            Pulling image "busybox"
#   Normal  Pulled     28s   kubelet            Successfully pulled image "busybox"
#   Normal  Created    28s   kubelet            Created container init-myservice
#   Normal  Started    27s   kubelet            Started container init-myservice
```

### View Init Container Logs

```bash
# List all containers (including init containers)
kubectl get pod myapp-pod -o jsonpath='{.spec.initContainers[*].name}'

# View logs from specific init container
kubectl logs myapp-pod -c init-myservice

# View logs from failed init container
kubectl logs myapp-pod -c init-myservice --previous

# Follow logs in real-time
kubectl logs myapp-pod -c init-myservice -f
```

### Common Issues and Solutions

#### Issue 1: Init Container Stuck Waiting

```bash
# Problem: Init container waiting for service that doesn't exist
kubectl logs myapp-pod -c wait-for-service

# Output: Waiting for service... (repeating)

# Solution: Check if service exists
kubectl get service mysql-service

# Create the missing service
kubectl apply -f mysql-service.yaml
```

#### Issue 2: Init Container Failing

```bash
# Check why init container failed
kubectl describe pod myapp-pod

# View logs
kubectl logs myapp-pod -c init-container-name

# Common causes:
# - Wrong command/script
# - Missing dependencies
# - Permission issues
# - Network issues
```

#### Issue 3: Wrong Image or Command

```bash
# Edit pod to fix init container
kubectl get pod myapp-pod -o yaml > pod.yaml
# Edit pod.yaml to fix the issue
kubectl delete pod myapp-pod
kubectl apply -f pod.yaml
```

---

## Init Containers vs. Main Containers

| Aspect | Init Containers | Main Containers |
|--------|----------------|-----------------|
| Purpose | Setup and initialization | Application runtime |
| Execution | Sequential, one at a time | Parallel, all at once |
| Timing | Before main containers | After all init containers succeed |
| Completion | Must complete successfully | Run continuously |
| Restart | Pod restarts if init fails | Individual container restarts |
| Probes | None (no readiness/liveness) | Support all probe types |
| Resources | Highest init container value | Sum of all containers |
| Use cases | Setup, wait, download, configure | Serve requests, process data |

---

## Best Practices

1. **Keep init containers simple**: Focus on single-purpose tasks
2. **Use appropriate images**: Use lightweight images (busybox, alpine) for simple tasks
3. **Handle failures gracefully**: Ensure init containers can retry safely
4. **Log clearly**: Add informative echo statements for debugging
5. **Set resource limits**: Prevent init containers from consuming too many resources
6. **Use for setup only**: Don't run long-running processes in init containers
7. **Idempotent operations**: Ensure init containers can run multiple times safely
8. **Avoid external dependencies**: Minimize dependencies on external services
9. **Use timeouts**: Add timeouts to prevent infinite waiting
10. **Test thoroughly**: Test init containers in isolation before deployment

---

## Common Patterns

### Pattern 1: Wait and Verify

```yaml
initContainers:
- name: wait-and-verify
  image: busybox
  command: ['sh', '-c']
  args:
  - |
    MAX_RETRIES=30
    RETRY_COUNT=0
    until nc -z service-name 80 || [ $RETRY_COUNT -eq $MAX_RETRIES ]; do
      echo "Waiting for service (attempt $RETRY_COUNT/$MAX_RETRIES)..."
      RETRY_COUNT=$((RETRY_COUNT+1))
      sleep 2
    done
    if [ $RETRY_COUNT -eq $MAX_RETRIES ]; then
      echo "Service not available after $MAX_RETRIES retries"
      exit 1
    fi
    echo "Service is ready!"
```

### Pattern 2: Download and Extract

```yaml
initContainers:
- name: download-extract
  image: busybox
  command: ['sh', '-c']
  args:
  - |
    echo "Downloading archive..."
    wget https://example.com/data.tar.gz -O /tmp/data.tar.gz
    echo "Extracting to /data..."
    tar -xzf /tmp/data.tar.gz -C /data
    echo "Cleanup..."
    rm /tmp/data.tar.gz
    echo "Done!"
  volumeMounts:
  - name: data
    mountPath: /data
```

### Pattern 3: Configuration Generation

```yaml
initContainers:
- name: generate-config
  image: busybox
  command: ['sh', '-c']
  args:
  - |
    cat > /config/app.conf <<EOF
    # Generated configuration
    server_name: $HOSTNAME
    environment: $ENVIRONMENT
    timestamp: $(date -u +%Y-%m-%dT%H:%M:%SZ)
    EOF
  env:
  - name: ENVIRONMENT
    value: "production"
  volumeMounts:
  - name: config
    mountPath: /config
```

---

## Exam Tips

1. **Sequential execution**: Init containers run one at a time in order
2. **Must succeed**: All init containers must complete successfully
3. **Syntax**: Use `initContainers` field (not `containers`)
4. **Logs**: Use `kubectl logs pod-name -c init-container-name`
5. **Status**: Check `Init:X/Y` in pod status (X completed, Y total)
6. **Resources**: Pod resources = max(any init, sum of main)
7. **Probes**: Init containers don't support readiness/liveness probes
8. **Common use**: Wait for dependencies, download data, setup tasks
9. **Restart policy**: Applies to init containers (they retry on failure)
10. **Shared volumes**: Init and main containers can share volumes

---

## Quick Commands Reference

```bash
# Create pod with init containers
kubectl apply -f pod-with-init.yaml

# Check pod status
kubectl get pod pod-name
# Look for: Init:0/2, Init:1/2, PodInitializing, Running

# Describe pod (see init container details)
kubectl describe pod pod-name

# View init container logs
kubectl logs pod-name -c init-container-name
kubectl logs pod-name -c init-container-name -f
kubectl logs pod-name -c init-container-name --previous

# List all containers including init
kubectl get pod pod-name -o jsonpath='{.spec.initContainers[*].name}'
kubectl get pod pod-name -o jsonpath='{.spec.containers[*].name}'

# Get init container status
kubectl get pod pod-name -o jsonpath='{.status.initContainerStatuses[*].state}'

# Delete and recreate
kubectl delete pod pod-name
kubectl apply -f pod-with-init.yaml

# Debug init container
kubectl describe pod pod-name | grep -A 10 "Init Containers"
```

---

## Complete Example: Production-Ready Application

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: production-app
  labels:
    app: myapp
    env: production
spec:
  # Init containers for setup
  initContainers:
  # 1. Wait for database
  - name: wait-for-db
    image: postgres:14-alpine
    command: ['sh', '-c']
    args:
    - |
      echo "Waiting for PostgreSQL..."
      until pg_isready -h postgres-service -p 5432; do
        echo "Database is unavailable - sleeping"
        sleep 2
      done
      echo "Database is ready!"
    env:
    - name: PGHOST
      value: postgres-service
    - name: PGPORT
      value: "5432"
  
  # 2. Wait for Redis
  - name: wait-for-redis
    image: redis:7-alpine
    command: ['sh', '-c']
    args:
    - |
      echo "Waiting for Redis..."
      until redis-cli -h redis-service ping; do
        echo "Redis is unavailable - sleeping"
        sleep 2
      done
      echo "Redis is ready!"
  
  # 3. Run database migrations
  - name: db-migrate
    image: myapp/migrations:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Running database migrations..."
      ./migrate -database "$DATABASE_URL" up
      if [ $? -eq 0 ]; then
        echo "Migrations completed successfully!"
      else
        echo "Migration failed!"
        exit 1
      fi
    env:
    - name: DATABASE_URL
      value: "postgresql://$(DB_USER):$(DB_PASSWORD)@postgres-service:5432/myapp"
    - name: DB_USER
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: username
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "200m"
  
  # 4. Download and setup static files
  - name: setup-static-files
    image: busybox:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Setting up static files..."
      mkdir -p /static/css /static/js /static/images
      # Download or copy static assets
      # wget https://cdn.example.com/assets.tar.gz -O /tmp/assets.tar.gz
      # tar -xzf /tmp/assets.tar.gz -C /static
      echo "Static files ready!"
    volumeMounts:
    - name: static-files
      mountPath: /static
  
  # 5. Setup permissions
  - name: setup-permissions
    image: busybox:latest
    command: ['sh', '-c']
    args:
    - |
      echo "Setting up permissions..."
      chown -R 1000:1000 /app/data
      chmod -R 755 /app/data
      echo "Permissions configured!"
    volumeMounts:
    - name: app-data
      mountPath: /app/data
    securityContext:
      runAsUser: 0
  
  # Main application containers
  containers:
  # Application server
  - name: app
    image: myapp:v1.2.3
    ports:
    - containerPort: 8080
      name: http
    env:
    - name: DATABASE_URL
      value: "postgresql://postgres-service:5432/myapp"
    - name: REDIS_URL
      value: "redis://redis-service:6379"
    - name: ENVIRONMENT
      value: "production"
    - name: DB_USER
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: username
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
    volumeMounts:
    - name: app-data
      mountPath: /app/data
    - name: static-files
      mountPath: /app/static
      readOnly: true
    resources:
      requests:
        memory: "512Mi"
        cpu: "500m"
      limits:
        memory: "1Gi"
        cpu: "1000m"
    livenessProbe:
      httpGet:
        path: /health
        port: 8080
      initialDelaySeconds: 30
      periodSeconds: 10
      timeoutSeconds: 5
      failureThreshold: 3
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 10
      periodSeconds: 5
      timeoutSeconds: 3
      failureThreshold: 3
  
  volumes:
  - name: app-data
    persistentVolumeClaim:
      claimName: app-data-pvc
  - name: static-files
    emptyDir: {}
  
  restartPolicy: Always
```

```bash
# Deploy the production app
kubectl apply -f production-app.yaml

# Watch the init containers complete
kubectl get pod production-app -w

# Check init container logs
kubectl logs production-app -c wait-for-db
kubectl logs production-app -c wait-for-redis
kubectl logs production-app -c db-migrate
kubectl logs production-app -c setup-static-files
kubectl logs production-app -c setup-permissions

# Once running, check main app
kubectl logs production-app -c app

# Verify app is healthy
kubectl get pod production-app
kubectl describe pod production-app

# Test the application
kubectl port-forward pod/production-app 8080:8080
curl http://localhost:8080/health
```

---

## Related Topics

- [multi_container_pods.md](multi_container_pods.md) – Multi-container Pods and patterns
- [static_pods.md](static_pods.md) – Static Pods with init containers
- [daemonsets.md](daemonsets.md) – DaemonSets using init containers
- Sidecar Containers – Native sidecar containers (K8s 1.28+)
- [env_configmaps_secrets.md](env_configmaps_secrets.md) – Configuration for init containers

[← Back to CKA Notes](../README.md)
