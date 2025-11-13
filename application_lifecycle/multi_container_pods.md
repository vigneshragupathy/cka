# Multi-Container Pods

[← Back to CKA Notes](../README.md)

## Overview

A multi-container Pod is a Pod that contains more than one container running together on the same host. These containers share the same network namespace, IPC namespace, and can share volumes, allowing them to communicate efficiently and work together as a single cohesive unit.

## Why Multi-Container Pods?

- **Shared resources**: Containers share network (localhost), storage volumes, and IPC
- **Tight coupling**: Containers that need to work closely together
- **Separation of concerns**: Each container has a specific responsibility
- **Lifecycle management**: All containers managed as a single unit
- **Co-location**: Guaranteed to run on the same node
- **Simplified communication**: Containers communicate via localhost
- **Shared storage**: Easy data sharing through volumes

---

## Multi-Container Pod Patterns

### 1. Sidecar Pattern

A helper container that enhances or extends the main container's functionality.

**Use Cases**:
- Log shipping/aggregation
- Monitoring and metrics collection
- Configuration syncing
- File synchronization
- Service mesh proxies (Istio, Linkerd)

```
┌─────────────────────────────┐
│          Pod                │
│  ┌──────────┐  ┌──────────┐│
│  │   Main   │  │  Sidecar ││
│  │  (nginx) │  │  (logs)  ││
│  └────┬─────┘  └─────┬────┘│
│       │  Shared Vol   │     │
│       └───────────────┘     │
└─────────────────────────────┘
```

**Example**: Nginx with log shipper

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webserver-logs
spec:
  containers:
  # Main container - web server
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log/nginx
  
  # Sidecar container - log shipper
  - name: log-shipper
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      while true; do
        echo "Shipping logs..."
        cat /var/log/nginx/access.log
        sleep 10
      done
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log/nginx
  
  volumes:
  - name: shared-logs
    emptyDir: {}
```

### 2. Ambassador Pattern

A proxy container that simplifies connectivity from the main container to external services.

**Use Cases**:
- Database proxy (connection pooling)
- API gateway
- Service discovery
- Protocol translation
- Load balancing

```
┌────────────────────────────────┐
│          Pod                   │
│  ┌──────────┐  ┌────────────┐ │
│  │   Main   │→ │ Ambassador │─┼─→ External
│  │  (app)   │  │  (proxy)   │ │   Services
│  └──────────┘  └────────────┘ │
│       ↓              ↑         │
│    localhost:6379              │
└────────────────────────────────┘
```

**Example**: Application with Redis proxy

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-proxy
spec:
  containers:
  # Main container - application
  - name: app
    image: myapp:latest
    env:
    - name: REDIS_HOST
      value: "localhost"  # Ambassador on localhost
    - name: REDIS_PORT
      value: "6379"
  
  # Ambassador container - Redis proxy
  - name: redis-proxy
    image: redis-proxy:latest
    ports:
    - containerPort: 6379
    env:
    - name: REDIS_BACKEND
      value: "redis-cluster.example.com:6379"
```

### 3. Adapter Pattern

Transforms or standardizes the output from the main container to a common format.

**Use Cases**:
- Log format standardization
- Metrics format conversion
- Data transformation
- Protocol adaptation

```
┌────────────────────────────────┐
│          Pod                   │
│  ┌──────────┐  ┌────────────┐ │
│  │   Main   │→ │  Adapter   │─┼─→ Monitoring
│  │  (app)   │  │ (transform)│ │   System
│  └──────────┘  └────────────┘ │
│    custom         standard     │
│    format         format       │
└────────────────────────────────┘
```

**Example**: Application with metrics adapter

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-adapter
spec:
  containers:
  # Main container - app with custom metrics
  - name: app
    image: legacy-app:latest
    volumeMounts:
    - name: metrics
      mountPath: /var/metrics
  
  # Adapter container - converts metrics format
  - name: metrics-adapter
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      while true; do
        # Convert custom format to Prometheus format
        cat /var/metrics/custom.txt | \
        awk '{print "app_metric{type=\""$1"\"} "$2}' > \
        /var/metrics/prometheus.txt
        sleep 5
      done
    volumeMounts:
    - name: metrics
      mountPath: /var/metrics
  
  volumes:
  - name: metrics
    emptyDir: {}
```

---

## Shared Resources

### 1. Network Namespace (localhost)

All containers in a Pod share the same network namespace:
- **Same IP address**: All containers have the same Pod IP
- **localhost communication**: Containers communicate via localhost
- **Port conflicts**: Cannot bind same port in multiple containers
- **Network policies**: Applied at Pod level

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: network-sharing
spec:
  containers:
  # Container 1 - web server on port 80
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
  
  # Container 2 - can access nginx on localhost:80
  - name: client
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      while true; do
        wget -O- http://localhost:80
        sleep 5
      done
```

**Testing**:
```bash
kubectl apply -f network-sharing.yaml
kubectl logs network-sharing -c client
# Will show nginx response from localhost
```

### 2. Shared Volumes

Containers can share data through volumes:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-sharing
spec:
  containers:
  # Writer container
  - name: writer
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      while true; do
        echo "$(date): Hello from writer" >> /data/log.txt
        sleep 5
      done
    volumeMounts:
    - name: shared-data
      mountPath: /data
  
  # Reader container
  - name: reader
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      while true; do
        echo "=== Latest logs ==="
        tail -n 5 /data/log.txt
        sleep 10
      done
    volumeMounts:
    - name: shared-data
      mountPath: /data
  
  volumes:
  - name: shared-data
    emptyDir: {}
```

### 3. IPC Namespace

Containers can use System V IPC or POSIX message queues:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ipc-sharing
spec:
  # Enable IPC sharing (default is true)
  shareProcessNamespace: true
  containers:
  - name: producer
    image: alpine
    command: ["/bin/sh", "-c"]
    args:
    - |
      while true; do
        echo "Producer running"
        sleep 30
      done
  
  - name: consumer
    image: alpine
    command: ["/bin/sh", "-c"]
    args:
    - |
      while true; do
        ps aux  # Can see processes from other containers
        sleep 30
      done
```

---

## Container Lifecycle and Dependencies

### Container Startup Order

**Regular containers** start in parallel (no guaranteed order):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: parallel-start
spec:
  containers:
  - name: container-1
    image: nginx
  - name: container-2
    image: redis
  - name: container-3
    image: postgres
  # All three start simultaneously
```

**Init containers** run sequentially before main containers:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sequential-init
spec:
  initContainers:
  - name: init-1
    image: busybox
    command: ['sh', '-c', 'echo Init 1 && sleep 5']
  - name: init-2
    image: busybox
    command: ['sh', '-c', 'echo Init 2 && sleep 5']
  
  containers:
  - name: main
    image: nginx
    # Starts only after init-1 and init-2 complete
```

### Readiness and Liveness Probes

Each container has independent health checks:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: health-checks
spec:
  containers:
  - name: web
    image: nginx
    ports:
    - containerPort: 80
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 10
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 5
  
  - name: sidecar
    image: busybox
    command: ["/bin/sh", "-c", "sleep 3600"]
    livenessProbe:
      exec:
        command: ["echo", "ok"]
      initialDelaySeconds: 5
      periodSeconds: 10
```

---

## Practical Examples

### Example 1: Web Server with Log Aggregator

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-logging
  labels:
    app: webserver
spec:
  containers:
  # Main container - Nginx web server
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
    volumeMounts:
    - name: log-volume
      mountPath: /var/log/nginx
  
  # Sidecar - Fluentd log aggregator
  - name: fluentd
    image: fluent/fluentd:latest
    env:
    - name: FLUENTD_ARGS
      value: "-c /fluentd/etc/fluent.conf"
    volumeMounts:
    - name: log-volume
      mountPath: /var/log/nginx
    - name: fluentd-config
      mountPath: /fluentd/etc
  
  volumes:
  - name: log-volume
    emptyDir: {}
  - name: fluentd-config
    configMap:
      name: fluentd-config
```

```bash
# Create fluentd config
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluentd-config
data:
  fluent.conf: |
    <source>
      @type tail
      path /var/log/nginx/access.log
      pos_file /var/log/nginx/access.log.pos
      tag nginx.access
      format none
    </source>
    <match nginx.access>
      @type stdout
    </match>
EOF

# Deploy the pod
kubectl apply -f web-with-logging.yaml

# Generate traffic
kubectl port-forward pod/web-with-logging 8080:80
curl http://localhost:8080

# View aggregated logs
kubectl logs web-with-logging -c fluentd
```

### Example 2: Application with Configuration Watcher

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-config-watcher
spec:
  containers:
  # Main application
  - name: app
    image: myapp:latest
    volumeMounts:
    - name: config
      mountPath: /etc/config
  
  # Sidecar - watches for config changes
  - name: config-watcher
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      LAST_HASH=""
      while true; do
        CURRENT_HASH=$(md5sum /etc/config/app.conf | awk '{print $1}')
        if [ "$LAST_HASH" != "$CURRENT_HASH" ]; then
          echo "Configuration changed! Notifying app..."
          # Signal app to reload (via localhost HTTP endpoint)
          wget -O- http://localhost:8080/reload
          LAST_HASH=$CURRENT_HASH
        fi
        sleep 10
      done
    volumeMounts:
    - name: config
      mountPath: /etc/config
  
  volumes:
  - name: config
    configMap:
      name: app-config
```

### Example 3: Database with Backup Sidecar

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: postgres-with-backup
spec:
  containers:
  # Main container - PostgreSQL
  - name: postgres
    image: postgres:14
    env:
    - name: POSTGRES_PASSWORD
      value: "secretpassword"
    - name: PGDATA
      value: /var/lib/postgresql/data/pgdata
    ports:
    - containerPort: 5432
    volumeMounts:
    - name: postgres-data
      mountPath: /var/lib/postgresql/data
    - name: backup
      mountPath: /backup
  
  # Sidecar - Automated backup
  - name: backup-agent
    image: postgres:14
    command: ["/bin/bash"]
    args:
    - -c
    - |
      while true; do
        echo "Starting backup at $(date)"
        PGPASSWORD=secretpassword pg_dump \
          -h localhost \
          -U postgres \
          -d postgres \
          -F c \
          -f /backup/backup-$(date +%Y%m%d-%H%M%S).dump
        echo "Backup completed"
        # Backup every 6 hours
        sleep 21600
      done
    volumeMounts:
    - name: backup
      mountPath: /backup
  
  volumes:
  - name: postgres-data
    emptyDir: {}
  - name: backup
    emptyDir: {}
```

### Example 4: Istio Service Mesh Pattern

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-istio
  labels:
    app: myapp
spec:
  containers:
  # Main application container
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
  
  # Istio sidecar proxy (Envoy)
  - name: istio-proxy
    image: istio/proxyv2:1.12.0
    args:
    - proxy
    - sidecar
    - --domain
    - $(POD_NAMESPACE).svc.cluster.local
    - --configPath
    - /etc/istio/proxy
    env:
    - name: POD_NAME
      valueFrom:
        fieldRef:
          fieldPath: metadata.name
    - name: POD_NAMESPACE
      valueFrom:
        fieldRef:
          fieldPath: metadata.namespace
    ports:
    - containerPort: 15001  # Envoy admin
    - containerPort: 15090  # Envoy metrics
    volumeMounts:
    - name: istio-envoy
      mountPath: /etc/istio/proxy
  
  volumes:
  - name: istio-envoy
    emptyDir: {}
```

### Example 5: Git Sync Sidecar

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-git-sync
spec:
  containers:
  # Main container - Nginx serving content
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
  
  # Sidecar - Git sync
  - name: git-sync
    image: k8s.gcr.io/git-sync:v3.1.6
    env:
    - name: GIT_SYNC_REPO
      value: "https://github.com/example/website.git"
    - name: GIT_SYNC_BRANCH
      value: "main"
    - name: GIT_SYNC_ROOT
      value: "/git"
    - name: GIT_SYNC_DEST
      value: "html"
    - name: GIT_SYNC_WAIT
      value: "60"  # Sync every 60 seconds
    volumeMounts:
    - name: html
      mountPath: /git
  
  volumes:
  - name: html
    emptyDir: {}
```

---

## Managing Multi-Container Pods

### View Container Status

```bash
# Get pod details
kubectl get pod multi-container-pod

# Describe pod (shows all containers)
kubectl describe pod multi-container-pod

# Get pod with container statuses
kubectl get pod multi-container-pod -o jsonpath='{.status.containerStatuses[*].name}'

# Check which containers are ready
kubectl get pod multi-container-pod -o jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.ready}{"\n"}{end}'
```

### View Logs

```bash
# View logs from specific container
kubectl logs multi-container-pod -c container-name

# View logs from all containers
kubectl logs multi-container-pod --all-containers=true

# Follow logs from specific container
kubectl logs multi-container-pod -c container-name -f

# View previous container logs (if crashed)
kubectl logs multi-container-pod -c container-name --previous

# Tail last 100 lines
kubectl logs multi-container-pod -c container-name --tail=100
```

### Execute Commands

```bash
# Execute command in specific container
kubectl exec multi-container-pod -c container-name -- ls -la

# Get shell in specific container
kubectl exec -it multi-container-pod -c container-name -- /bin/bash

# Execute in first container (default)
kubectl exec multi-container-pod -- ps aux
```

### Debug Containers

```bash
# Port forward from specific container
kubectl port-forward pod/multi-container-pod 8080:80

# Copy files from specific container
kubectl cp multi-container-pod:/path/to/file ./local-file -c container-name

# Copy files to specific container
kubectl cp ./local-file multi-container-pod:/path/to/file -c container-name

# Get resource usage per container
kubectl top pod multi-container-pod --containers
```

---

## Resource Management

### Resource Limits per Container

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-limits
spec:
  containers:
  - name: main-app
    image: myapp:latest
    resources:
      requests:
        memory: "256Mi"
        cpu: "500m"
      limits:
        memory: "512Mi"
        cpu: "1000m"
  
  - name: sidecar
    image: logging-agent:latest
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "200m"

# Total Pod resources = sum of all containers
# Requests: 384Mi memory, 600m CPU
# Limits: 768Mi memory, 1200m CPU
```

### QoS Classes with Multiple Containers

```yaml
# Guaranteed QoS - All containers must have requests = limits
apiVersion: v1
kind: Pod
metadata:
  name: guaranteed-qos
spec:
  containers:
  - name: container-1
    image: nginx
    resources:
      requests:
        memory: "256Mi"
        cpu: "500m"
      limits:
        memory: "256Mi"  # Same as request
        cpu: "500m"      # Same as request
  - name: container-2
    image: redis
    resources:
      requests:
        memory: "128Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"  # Same as request
        cpu: "250m"      # Same as request
```

---

## Communication Patterns

### 1. Via Localhost (Network)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: localhost-comm
spec:
  containers:
  - name: server
    image: nginx
    ports:
    - containerPort: 80
  
  - name: client
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      while true; do
        wget -O- http://localhost:80
        sleep 5
      done
```

### 2. Via Shared Volume (Files)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: file-comm
spec:
  containers:
  - name: writer
    image: busybox
    command: ["/bin/sh", "-c"]
    args:
    - |
      while true; do
        echo "Message at $(date)" > /shared/message.txt
        sleep 5
      done
    volumeMounts:
    - name: shared
      mountPath: /shared
  
  - name: reader
    image: busybox
    command: ["/bin/sh", "-c"]
    args:
    - |
      while true; do
        cat /shared/message.txt
        sleep 5
      done
    volumeMounts:
    - name: shared
      mountPath: /shared
  
  volumes:
  - name: shared
    emptyDir: {}
```

### 3. Via Process Signals (IPC)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: signal-comm
spec:
  shareProcessNamespace: true  # Enable process namespace sharing
  containers:
  - name: process-1
    image: busybox
    command: ["/bin/sh", "-c"]
    args:
    - |
      trap "echo 'Received SIGUSR1'" USR1
      while true; do sleep 1; done
  
  - name: process-2
    image: busybox
    command: ["/bin/sh", "-c"]
    args:
    - |
      sleep 10
      # Find and signal process-1
      kill -USR1 $(pidof sleep)
      sleep 3600
```

---

## Best Practices

1. **Keep containers focused**: Each container should have a single responsibility
2. **Use sidecar for cross-cutting concerns**: Logging, monitoring, proxying
3. **Share volumes carefully**: Only share what's necessary
4. **Set resource limits**: Define limits for each container
5. **Handle container failures**: One container failure doesn't crash the Pod (unless critical)
6. **Use init containers for setup**: Pre-configuration, waiting for dependencies
7. **Avoid tight coupling**: Containers should be independently replaceable
8. **Monitor all containers**: Each container needs health checks
9. **Log to stdout**: Let log aggregators handle collection
10. **Consider alternatives**: StatefulSets for databases, Deployments for apps

---

## Common Pitfalls

1. **Port conflicts**: Containers can't bind to the same port
   ```yaml
   # ❌ Wrong - both bind to port 80
   containers:
   - name: nginx
     image: nginx  # Port 80
   - name: apache
     image: httpd  # Port 80 - CONFLICT!
   ```

2. **Container interdependencies**: No guaranteed startup order for regular containers
   ```yaml
   # ❌ Wrong - app might start before db is ready
   containers:
   - name: app
     image: myapp  # Connects to localhost:5432
   - name: db
     image: postgres  # Might not be ready
   
   # ✅ Better - use init container or readiness probes
   ```

3. **Resource starvation**: One container consuming all resources
   ```yaml
   # ✅ Set limits for all containers
   containers:
   - name: main
     resources:
       limits:
         memory: "512Mi"
   - name: sidecar
     resources:
       limits:
         memory: "256Mi"
   ```

4. **Logging to files**: Without shared volumes, logs are lost
   ```yaml
   # ✅ Use shared volume for logs
   volumeMounts:
   - name: logs
     mountPath: /var/log/app
   ```

---

## Exam Tips

1. **Container specification**: Use `-c` flag to specify container for logs/exec
2. **All containers must be ready**: Pod is Ready only when all containers are Ready
3. **Shared network**: All containers share same Pod IP and localhost
4. **Shared volumes**: Use emptyDir{} for inter-container file sharing
5. **No startup order**: Regular containers start in parallel
6. **Resource requests**: Total Pod resources = sum of all containers
7. **Common patterns**: Sidecar (helper), Ambassador (proxy), Adapter (transform)
8. **kubectl logs -c**: Always specify container name in multi-container pods
9. **Port conflicts**: Each port can only be used by one container
10. **Health checks**: Each container can have its own liveness/readiness probes

---

## Quick Commands Reference

```bash
# Create multi-container pod
kubectl run pod-name --image=image1 --dry-run=client -o yaml > pod.yaml
# Edit to add second container

# View all containers in pod
kubectl get pod pod-name -o jsonpath='{.spec.containers[*].name}'

# View container statuses
kubectl get pod pod-name -o jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.state}{"\n"}{end}'

# Logs from specific container
kubectl logs pod-name -c container-name
kubectl logs pod-name -c container-name -f
kubectl logs pod-name --all-containers=true

# Execute in specific container
kubectl exec pod-name -c container-name -- command
kubectl exec -it pod-name -c container-name -- /bin/bash

# Describe pod (shows all containers)
kubectl describe pod pod-name

# Port forward
kubectl port-forward pod/pod-name 8080:80

# Resource usage per container
kubectl top pod pod-name --containers

# Delete pod
kubectl delete pod pod-name
```

---

## Complete Example: Full Multi-Container Application

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
data:
  nginx.conf: |
    events { worker_connections 1024; }
    http {
        server {
            listen 80;
            access_log /var/log/nginx/access.log;
            location / {
                proxy_pass http://localhost:8080;
            }
        }
    }
---
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-app
  labels:
    app: demo
spec:
  # Init container - wait for dependencies
  initContainers:
  - name: init-check
    image: busybox
    command: ['sh', '-c']
    args:
    - |
      echo "Checking dependencies..."
      until nslookup kubernetes.default; do
        echo "Waiting for DNS..."
        sleep 2
      done
      echo "Dependencies ready!"
  
  # Main containers
  containers:
  # Application container
  - name: app
    image: hashicorp/http-echo
    args:
    - "-text=Hello from multi-container pod"
    - "-listen=:8080"
    ports:
    - containerPort: 8080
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
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 10
    readinessProbe:
      httpGet:
        path: /
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
    volumeMounts:
    - name: app-logs
      mountPath: /var/log/app
  
  # Nginx reverse proxy
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
    resources:
      requests:
        memory: "64Mi"
        cpu: "100m"
      limits:
        memory: "128Mi"
        cpu: "200m"
    volumeMounts:
    - name: nginx-config
      mountPath: /etc/nginx/nginx.conf
      subPath: nginx.conf
    - name: nginx-logs
      mountPath: /var/log/nginx
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 10
  
  # Log aggregator sidecar
  - name: log-aggregator
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      while true; do
        echo "=== Nginx Access Logs ==="
        tail -n 5 /var/log/nginx/access.log 2>/dev/null || echo "No logs yet"
        echo ""
        sleep 10
      done
    resources:
      requests:
        memory: "32Mi"
        cpu: "50m"
      limits:
        memory: "64Mi"
        cpu: "100m"
    volumeMounts:
    - name: nginx-logs
      mountPath: /var/log/nginx
    - name: app-logs
      mountPath: /var/log/app
  
  # Metrics exporter sidecar
  - name: metrics
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      while true; do
        echo "Exporting metrics..."
        echo "app_requests_total $(wc -l < /var/log/nginx/access.log 2>/dev/null || echo 0)"
        sleep 15
      done
    resources:
      requests:
        memory: "32Mi"
        cpu: "50m"
      limits:
        memory: "64Mi"
        cpu: "100m"
    volumeMounts:
    - name: nginx-logs
      mountPath: /var/log/nginx
  
  volumes:
  - name: nginx-config
    configMap:
      name: nginx-config
  - name: nginx-logs
    emptyDir: {}
  - name: app-logs
    emptyDir: {}
```

```bash
# Deploy the complete example
kubectl apply -f multi-container-app.yaml

# Wait for pod to be ready
kubectl wait --for=condition=ready pod/multi-container-app --timeout=60s

# Check all containers are running
kubectl get pod multi-container-app -o jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.ready}{"\n"}{end}'

# Test the application
kubectl port-forward pod/multi-container-app 8080:80

# In another terminal
curl http://localhost:8080
# Output: Hello from multi-container pod

# View logs from each container
kubectl logs multi-container-app -c app
kubectl logs multi-container-app -c nginx
kubectl logs multi-container-app -c log-aggregator
kubectl logs multi-container-app -c metrics

# Execute commands in different containers
kubectl exec multi-container-app -c app -- ps aux
kubectl exec multi-container-app -c nginx -- nginx -v
kubectl exec -it multi-container-app -c log-aggregator -- sh

# Check resource usage
kubectl top pod multi-container-app --containers

# Cleanup
kubectl delete pod multi-container-app
kubectl delete configmap nginx-config
```

---

## Related Topics

- [static_pods.md](static_pods.md) – Static Pods with multiple containers
- [daemonsets.md](daemonsets.md) – DaemonSets can use multi-container patterns
- [env_configmaps_secrets.md](env_configmaps_secrets.md) – Sharing config between containers
- Init Containers – Sequential initialization before main containers
- Sidecar Containers – Dedicated sidecar container type (K8s 1.28+)

[← Back to CKA Notes](../README.md)
