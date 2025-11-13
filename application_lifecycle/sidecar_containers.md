# Sidecar Containers

[← Back to CKA Notes](../README.md)

## Overview

Sidecar containers are helper containers that run alongside the main application container in the same Pod. They extend and enhance the main container's functionality without modifying the application code. In Kubernetes 1.28+, sidecar containers became a native feature with dedicated lifecycle management.

## Why Sidecar Containers?

- **Separation of concerns**: Keep auxiliary functions separate from application logic
- **Reusability**: Same sidecar can be used across multiple applications
- **Independent updates**: Update sidecar without changing main application
- **Cross-cutting concerns**: Logging, monitoring, security, proxying
- **Enhanced functionality**: Add features without modifying application code
- **Shared resources**: Share network namespace, volumes, and lifecycle
- **Service mesh**: Foundation for Istio, Linkerd, and other mesh solutions

---

## Sidecar vs Init Container vs Regular Container

| Feature | Sidecar Container | Init Container | Regular Container |
|---------|------------------|----------------|-------------------|
| **Timing** | Runs alongside main | Before main containers | Runs alongside main |
| **Lifecycle** | Starts before main (1.28+) | Sequential, must complete | Parallel start |
| **Purpose** | Enhance main container | Setup/initialization | Application runtime |
| **Termination** | Can outlive main (1.28+) | Must complete successfully | Runs continuously |
| **Restart** | Independent restart (1.28+) | Restart on failure | Independent restart |
| **Startup order** | Controlled (1.28+) | Always first | No guaranteed order |
| **Use cases** | Logging, proxying, monitoring | Setup, wait, download | Main application |

---

## Native Sidecar Containers (Kubernetes 1.28+)

Starting in Kubernetes 1.28, sidecar containers have native support with the `restartPolicy: Always` field in init containers.

### Key Features

1. **Start before main containers**: Sidecars start and become ready before main containers
2. **Stay running**: Unlike init containers, sidecars continue running
3. **Controlled shutdown**: Sidecars can outlive main containers during Pod termination
4. **Independent restarts**: Sidecars restart independently if they fail

### Syntax

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: native-sidecar-pod
spec:
  initContainers:
  - name: log-collector
    image: fluent/fluentd:latest
    restartPolicy: Always  # Makes it a native sidecar
    volumeMounts:
    - name: logs
      mountPath: /var/log
  
  containers:
  - name: app
    image: myapp:latest
    volumeMounts:
    - name: logs
      mountPath: /var/log
  
  volumes:
  - name: logs
    emptyDir: {}
```

**Behavior**:
1. `log-collector` sidecar starts first
2. `log-collector` becomes ready
3. `app` container starts
4. Both run together
5. On Pod termination, `app` stops first, then `log-collector`

---

## Classic Sidecar Pattern (Before 1.28)

Before native sidecar support, sidecars were implemented as regular containers:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: classic-sidecar-pod
spec:
  containers:
  # Main application
  - name: app
    image: nginx:1.21
    ports:
    - containerPort: 80
    volumeMounts:
    - name: logs
      mountPath: /var/log/nginx
  
  # Sidecar - log shipper
  - name: log-shipper
    image: fluent/fluentd:latest
    volumeMounts:
    - name: logs
      mountPath: /var/log/nginx
  
  volumes:
  - name: logs
    emptyDir: {}
```

**Limitations**:
- No guaranteed startup order
- Both start in parallel
- No controlled shutdown sequence

---

## Common Sidecar Patterns

### 1. Logging Sidecar

Collect and forward logs from the main container:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-logging
spec:
  containers:
  # Main container - web server
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
    volumeMounts:
    - name: nginx-logs
      mountPath: /var/log/nginx
  
  # Sidecar - log aggregator
  - name: log-agent
    image: fluent/fluentd:v1.14
    env:
    - name: FLUENTD_ARGS
      value: "-c /fluentd/etc/fluent.conf"
    volumeMounts:
    - name: nginx-logs
      mountPath: /var/log/nginx
      readOnly: true
    - name: fluentd-config
      mountPath: /fluentd/etc
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "200m"
  
  volumes:
  - name: nginx-logs
    emptyDir: {}
  - name: fluentd-config
    configMap:
      name: fluentd-config
```

**ConfigMap for Fluentd**:
```yaml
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
      <parse>
        @type nginx
      </parse>
    </source>
    
    <match nginx.access>
      @type elasticsearch
      host elasticsearch.logging.svc.cluster.local
      port 9200
      logstash_format true
      logstash_prefix nginx
    </match>
```

### 2. Service Mesh Proxy (Istio Pattern)

Intercept and manage network traffic:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-istio
  labels:
    app: myapp
  annotations:
    sidecar.istio.io/inject: "true"  # Auto-injected by Istio
spec:
  containers:
  # Main application
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
  
  # Istio sidecar (auto-injected)
  - name: istio-proxy
    image: istio/proxyv2:1.19.0
    args:
    - proxy
    - sidecar
    - --domain
    - $(POD_NAMESPACE).svc.cluster.local
    - --proxyLogLevel=warning
    - --proxyComponentLogLevel=misc:error
    env:
    - name: POD_NAME
      valueFrom:
        fieldRef:
          fieldPath: metadata.name
    - name: POD_NAMESPACE
      valueFrom:
        fieldRef:
          fieldPath: metadata.namespace
    - name: INSTANCE_IP
      valueFrom:
        fieldRef:
          fieldPath: status.podIP
    ports:
    - containerPort: 15090  # Prometheus metrics
      name: http-envoy-prom
      protocol: TCP
    - containerPort: 15021  # Health check
      name: status-port
      protocol: TCP
    resources:
      requests:
        cpu: 100m
        memory: 128Mi
      limits:
        cpu: 2000m
        memory: 1024Mi
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop:
        - ALL
      runAsUser: 1337
      runAsGroup: 1337
```

### 3. Monitoring/Metrics Sidecar

Export metrics to monitoring systems:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-metrics
spec:
  containers:
  # Main application
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
    volumeMounts:
    - name: metrics
      mountPath: /var/metrics
  
  # Sidecar - Prometheus exporter
  - name: metrics-exporter
    image: prom/node-exporter:latest
    args:
    - --collector.textfile.directory=/var/metrics
    - --web.listen-address=:9100
    ports:
    - containerPort: 9100
      name: metrics
    volumeMounts:
    - name: metrics
      mountPath: /var/metrics
      readOnly: true
    resources:
      requests:
        memory: "64Mi"
        cpu: "50m"
      limits:
        memory: "128Mi"
        cpu: "100m"
  
  volumes:
  - name: metrics
    emptyDir: {}
```

### 4. Configuration Sync Sidecar

Keep configuration synchronized:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-config-sync
spec:
  containers:
  # Main application
  - name: app
    image: myapp:latest
    volumeMounts:
    - name: config
      mountPath: /etc/app/config
      readOnly: true
  
  # Sidecar - config synchronizer
  - name: config-sync
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      while true; do
        echo "Fetching latest configuration..."
        # Download config from remote source
        wget -O /config/app.conf https://config-server/api/config/app
        if [ $? -eq 0 ]; then
          echo "Configuration updated at $(date)"
          # Notify app to reload (via HTTP endpoint)
          wget -O- http://localhost:8080/reload 2>/dev/null || true
        fi
        sleep 300  # Check every 5 minutes
      done
    volumeMounts:
    - name: config
      mountPath: /config
    resources:
      requests:
        memory: "32Mi"
        cpu: "25m"
      limits:
        memory: "64Mi"
        cpu: "50m"
  
  volumes:
  - name: config
    emptyDir: {}
```

### 5. Git Sync Sidecar

Continuously sync files from Git:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-git-sync
spec:
  containers:
  # Main container - Nginx
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
      readOnly: true
  
  # Sidecar - Git sync
  - name: git-sync
    image: k8s.gcr.io/git-sync/git-sync:v3.6.3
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
    - name: GIT_SYNC_ONE_TIME
      value: "false"  # Continuous sync
    volumeMounts:
    - name: html
      mountPath: /git
    resources:
      requests:
        memory: "64Mi"
        cpu: "50m"
      limits:
        memory: "128Mi"
        cpu: "100m"
    securityContext:
      runAsUser: 65533  # git-sync user
      runAsGroup: 65533
  
  volumes:
  - name: html
    emptyDir: {}
```

### 6. Security/Auth Proxy Sidecar

Handle authentication and authorization:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-auth-proxy
spec:
  containers:
  # Main application (no auth logic)
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
  
  # Sidecar - OAuth2 Proxy
  - name: oauth2-proxy
    image: quay.io/oauth2-proxy/oauth2-proxy:latest
    args:
    - --provider=google
    - --email-domain=example.com
    - --upstream=http://localhost:8080
    - --http-address=0.0.0.0:4180
    - --cookie-secret=SECRET
    env:
    - name: OAUTH2_PROXY_CLIENT_ID
      valueFrom:
        secretKeyRef:
          name: oauth2-credentials
          key: client-id
    - name: OAUTH2_PROXY_CLIENT_SECRET
      valueFrom:
        secretKeyRef:
          name: oauth2-credentials
          key: client-secret
    ports:
    - containerPort: 4180
      name: http
    resources:
      requests:
        memory: "64Mi"
        cpu: "50m"
      limits:
        memory: "128Mi"
        cpu: "100m"
```

### 7. Backup Sidecar

Perform automated backups:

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
      valueFrom:
        secretKeyRef:
          name: postgres-secret
          key: password
    - name: PGDATA
      value: /var/lib/postgresql/data/pgdata
    ports:
    - containerPort: 5432
    volumeMounts:
    - name: postgres-data
      mountPath: /var/lib/postgresql/data
  
  # Sidecar - Backup agent
  - name: backup-agent
    image: postgres:14
    command: ["/bin/bash"]
    args:
    - -c
    - |
      while true; do
        echo "Starting backup at $(date)"
        BACKUP_FILE="/backup/backup-$(date +%Y%m%d-%H%M%S).dump"
        
        PGPASSWORD=$POSTGRES_PASSWORD pg_dump \
          -h localhost \
          -U postgres \
          -d postgres \
          -F c \
          -f "$BACKUP_FILE"
        
        if [ $? -eq 0 ]; then
          echo "Backup completed: $BACKUP_FILE"
          # Upload to S3 or other storage
          # aws s3 cp "$BACKUP_FILE" s3://backups/postgres/
          
          # Cleanup old backups (keep last 7 days)
          find /backup -name "backup-*.dump" -mtime +7 -delete
        else
          echo "Backup failed!"
        fi
        
        # Backup every 6 hours
        sleep 21600
      done
    env:
    - name: POSTGRES_PASSWORD
      valueFrom:
        secretKeyRef:
          name: postgres-secret
          key: password
    volumeMounts:
    - name: backup-storage
      mountPath: /backup
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "200m"
  
  volumes:
  - name: postgres-data
    persistentVolumeClaim:
      claimName: postgres-pvc
  - name: backup-storage
    persistentVolumeClaim:
      claimName: backup-pvc
```

### 8. Adapter/Transformer Sidecar

Transform data format between containers:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-adapter
spec:
  containers:
  # Main application (produces custom format logs)
  - name: legacy-app
    image: legacy-app:latest
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
  
  # Sidecar - Log format adapter
  - name: log-adapter
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      while true; do
        # Convert custom log format to JSON
        if [ -f /var/log/app/application.log ]; then
          tail -n 0 -F /var/log/app/application.log | while read line; do
            # Parse custom format: "TIMESTAMP|LEVEL|MESSAGE"
            TIMESTAMP=$(echo $line | cut -d'|' -f1)
            LEVEL=$(echo $line | cut -d'|' -f2)
            MESSAGE=$(echo $line | cut -d'|' -f3)
            
            # Output as JSON
            echo "{\"timestamp\":\"$TIMESTAMP\",\"level\":\"$LEVEL\",\"message\":\"$MESSAGE\"}" >> /var/log/json/app.json
          done
        fi
        sleep 1
      done
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
      readOnly: true
    - name: json-logs
      mountPath: /var/log/json
    resources:
      requests:
        memory: "32Mi"
        cpu: "25m"
      limits:
        memory: "64Mi"
        cpu: "50m"
  
  # Another sidecar - ships JSON logs
  - name: log-shipper
    image: fluent/fluentd:latest
    volumeMounts:
    - name: json-logs
      mountPath: /var/log/json
      readOnly: true
  
  volumes:
  - name: logs
    emptyDir: {}
  - name: json-logs
    emptyDir: {}
```

---

## Native Sidecar Examples (Kubernetes 1.28+)

### Example 1: Logging with Native Sidecar

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: native-logging-sidecar
spec:
  initContainers:
  # Native sidecar - starts before and outlives main container
  - name: log-collector
    image: fluent/fluentd:v1.14
    restartPolicy: Always  # Native sidecar
    volumeMounts:
    - name: logs
      mountPath: /var/log
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "200m"
  
  containers:
  - name: app
    image: nginx:1.21
    volumeMounts:
    - name: logs
      mountPath: /var/log/nginx
  
  volumes:
  - name: logs
    emptyDir: {}
```

**Lifecycle**:
1. `log-collector` starts and becomes ready
2. `app` starts
3. Both run together
4. On termination: `app` stops, then `log-collector` (ensures all logs are shipped)

### Example 2: Database Proxy with Native Sidecar

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-db-proxy
spec:
  initContainers:
  # Native sidecar - Cloud SQL Proxy
  - name: cloud-sql-proxy
    image: gcr.io/cloudsql-docker/gce-proxy:latest
    restartPolicy: Always  # Native sidecar
    command:
    - /cloud_sql_proxy
    - -instances=project:region:instance=tcp:5432
    - -credential_file=/secrets/service-account.json
    volumeMounts:
    - name: service-account
      mountPath: /secrets
      readOnly: true
    resources:
      requests:
        memory: "64Mi"
        cpu: "50m"
      limits:
        memory: "128Mi"
        cpu: "100m"
    securityContext:
      runAsNonRoot: true
      allowPrivilegeEscalation: false
  
  containers:
  - name: app
    image: myapp:latest
    env:
    - name: DB_HOST
      value: "127.0.0.1"  # Connect via sidecar proxy
    - name: DB_PORT
      value: "5432"
  
  volumes:
  - name: service-account
    secret:
      secretName: gcp-service-account
```

---

## Resource Management for Sidecars

### Resource Allocation Strategy

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-sidecar-resources
spec:
  containers:
  # Main application - highest resources
  - name: app
    image: myapp:latest
    resources:
      requests:
        memory: "512Mi"
        cpu: "500m"
      limits:
        memory: "1Gi"
        cpu: "1000m"
  
  # Logging sidecar - medium resources
  - name: log-collector
    image: fluent/fluentd:latest
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "200m"
  
  # Metrics sidecar - low resources
  - name: metrics-exporter
    image: prom/node-exporter:latest
    resources:
      requests:
        memory: "64Mi"
        cpu: "50m"
      limits:
        memory: "128Mi"
        cpu: "100m"
  
  # Config sync sidecar - minimal resources
  - name: config-sync
    image: busybox
    resources:
      requests:
        memory: "32Mi"
        cpu: "25m"
      limits:
        memory: "64Mi"
        cpu: "50m"

# Total Pod Resources:
# Requests: 736Mi memory, 675m CPU
# Limits: 1600Mi memory, 1350m CPU
```

---

## Managing Sidecar Containers

### View Sidecar Status

```bash
# Get pod with container details
kubectl get pod myapp -o wide

# List all containers
kubectl get pod myapp -o jsonpath='{.spec.containers[*].name}'

# Check individual container status
kubectl get pod myapp -o jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.ready}{"\t"}{.state}{"\n"}{end}'

# Check resource usage per container
kubectl top pod myapp --containers
```

### View Sidecar Logs

```bash
# View logs from specific sidecar
kubectl logs myapp -c log-collector

# Follow logs in real-time
kubectl logs myapp -c log-collector -f

# View logs from all containers
kubectl logs myapp --all-containers=true

# View recent logs
kubectl logs myapp -c log-collector --tail=100 --since=1h
```

### Execute Commands in Sidecar

```bash
# Execute command in sidecar
kubectl exec myapp -c log-collector -- ps aux

# Get shell in sidecar
kubectl exec -it myapp -c log-collector -- /bin/sh

# Check sidecar connectivity
kubectl exec myapp -c log-collector -- curl localhost:8080
```

### Debug Sidecar Issues

```bash
# Describe pod (see sidecar events)
kubectl describe pod myapp

# Check sidecar container configuration
kubectl get pod myapp -o yaml | grep -A 20 "name: log-collector"

# Port forward from sidecar
kubectl port-forward pod/myapp 9090:9090

# Copy files from sidecar
kubectl cp myapp:/var/log/app.log ./app.log -c log-collector
```

---

## Best Practices

1. **Single responsibility**: Each sidecar should have one clear purpose
2. **Resource limits**: Always set appropriate limits for sidecars
3. **Minimal images**: Use lightweight images (alpine, distroless) when possible
4. **Health checks**: Add probes for sidecar containers
5. **Shared volumes**: Use emptyDir for inter-container file sharing
6. **Security context**: Run sidecars with minimal privileges
7. **Logging**: Ensure sidecars log to stdout/stderr
8. **Versioning**: Version sidecar images alongside main application
9. **Monitoring**: Monitor sidecar health and performance
10. **Graceful shutdown**: Handle termination signals properly

---

## Common Pitfalls

### 1. Port Conflicts

```yaml
# ❌ Wrong - both containers try to use port 8080
containers:
- name: app
  image: myapp:latest
  ports:
  - containerPort: 8080
- name: sidecar
  image: sidecar:latest
  ports:
  - containerPort: 8080  # CONFLICT!

# ✅ Correct - different ports
containers:
- name: app
  image: myapp:latest
  ports:
  - containerPort: 8080
- name: sidecar
  image: sidecar:latest
  ports:
  - containerPort: 9090
```

### 2. Resource Starvation

```yaml
# ❌ Wrong - no resource limits
containers:
- name: app
  image: myapp:latest
- name: log-collector
  image: fluentd:latest  # Could consume all resources!

# ✅ Correct - set limits
containers:
- name: app
  image: myapp:latest
  resources:
    limits:
      memory: "512Mi"
      cpu: "500m"
- name: log-collector
  image: fluentd:latest
  resources:
    limits:
      memory: "256Mi"
      cpu: "200m"
```

### 3. Startup Dependencies

```yaml
# ❌ Wrong - app might fail if sidecar proxy not ready
containers:
- name: app
  image: myapp:latest  # Immediately tries to connect to proxy
- name: proxy
  image: envoy:latest  # Might not be ready yet

# ✅ Better - use native sidecar (1.28+) or readiness probes
initContainers:
- name: proxy
  image: envoy:latest
  restartPolicy: Always  # Native sidecar
  readinessProbe:
    tcpSocket:
      port: 8080
    initialDelaySeconds: 5

containers:
- name: app
  image: myapp:latest
```

### 4. Log File Rotation Issues

```yaml
# ❌ Wrong - main container rotates logs, sidecar loses file handle
containers:
- name: app
  image: myapp:latest
  # App rotates /var/log/app.log
- name: log-collector
  image: fluentd:latest
  # Watches /var/log/app.log but doesn't handle rotation

# ✅ Correct - handle log rotation properly or use stdout
containers:
- name: app
  image: myapp:latest
  # Log to stdout instead
- name: log-collector
  image: fluentd:latest
  # Collect from container runtime
```

---

## Complete Example: Production Application with Multiple Sidecars

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: production-app
  labels:
    app: myapp
    version: v1.0.0
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "9090"
spec:
  # Use native sidecars (Kubernetes 1.28+)
  initContainers:
  # Sidecar 1: Service mesh proxy (native)
  - name: envoy-proxy
    image: envoyproxy/envoy:v1.28.0
    restartPolicy: Always
    command:
    - /usr/local/bin/envoy
    args:
    - -c
    - /etc/envoy/envoy.yaml
    ports:
    - containerPort: 15001
      name: proxy-admin
    - containerPort: 15000
      name: proxy-inbound
    volumeMounts:
    - name: envoy-config
      mountPath: /etc/envoy
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "500m"
    readinessProbe:
      httpGet:
        path: /ready
        port: 15001
      initialDelaySeconds: 5
      periodSeconds: 5
    livenessProbe:
      httpGet:
        path: /server_info
        port: 15001
      initialDelaySeconds: 15
      periodSeconds: 10
  
  containers:
  # Main application
  - name: app
    image: myapp:v1.0.0
    ports:
    - containerPort: 8080
      name: http
    env:
    - name: LOG_LEVEL
      value: "info"
    - name: METRICS_PORT
      value: "9090"
    volumeMounts:
    - name: app-logs
      mountPath: /var/log/app
    - name: app-config
      mountPath: /etc/app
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
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 10
      periodSeconds: 5
    securityContext:
      runAsUser: 1000
      runAsNonRoot: true
      allowPrivilegeEscalation: false
  
  # Sidecar 2: Log collector
  - name: log-collector
    image: fluent/fluentd:v1.14
    env:
    - name: FLUENTD_CONF
      value: "fluent.conf"
    volumeMounts:
    - name: app-logs
      mountPath: /var/log/app
      readOnly: true
    - name: fluentd-config
      mountPath: /fluentd/etc
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "200m"
    securityContext:
      runAsUser: 1000
      runAsNonRoot: true
  
  # Sidecar 3: Metrics exporter
  - name: metrics-exporter
    image: prom/statsd-exporter:latest
    args:
    - --statsd.listen-udp=:9125
    - --web.listen-address=:9090
    ports:
    - containerPort: 9090
      name: metrics
    - containerPort: 9125
      name: statsd
      protocol: UDP
    resources:
      requests:
        memory: "64Mi"
        cpu: "50m"
      limits:
        memory: "128Mi"
        cpu: "100m"
  
  # Sidecar 4: Config watcher
  - name: config-watcher
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      LAST_HASH=""
      while true; do
        CURRENT_HASH=$(md5sum /etc/app/config.yaml | awk '{print $1}')
        if [ "$LAST_HASH" != "" ] && [ "$LAST_HASH" != "$CURRENT_HASH" ]; then
          echo "Configuration changed! Notifying app..."
          wget -O- http://localhost:8080/reload >/dev/null 2>&1 || true
        fi
        LAST_HASH=$CURRENT_HASH
        sleep 10
      done
    volumeMounts:
    - name: app-config
      mountPath: /etc/app
      readOnly: true
    resources:
      requests:
        memory: "32Mi"
        cpu: "25m"
      limits:
        memory: "64Mi"
        cpu: "50m"
  
  volumes:
  - name: app-logs
    emptyDir: {}
  - name: app-config
    configMap:
      name: app-config
  - name: envoy-config
    configMap:
      name: envoy-config
  - name: fluentd-config
    configMap:
      name: fluentd-config
  
  restartPolicy: Always
  securityContext:
    fsGroup: 1000
```

```bash
# Deploy the production app
kubectl apply -f production-app.yaml

# Check all containers are running
kubectl get pod production-app -o jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.ready}{"\n"}{end}'

# View logs from each container
kubectl logs production-app -c app
kubectl logs production-app -c envoy-proxy
kubectl logs production-app -c log-collector
kubectl logs production-app -c metrics-exporter
kubectl logs production-app -c config-watcher

# Check resource usage
kubectl top pod production-app --containers

# Test the application
kubectl port-forward pod/production-app 8080:8080
curl http://localhost:8080

# View metrics
kubectl port-forward pod/production-app 9090:9090
curl http://localhost:9090/metrics

# Check proxy status
kubectl port-forward pod/production-app 15001:15001
curl http://localhost:15001/stats
```

---

## Exam Tips

1. **Definition**: Sidecars enhance main container without code changes
2. **Native sidecars**: Use `restartPolicy: Always` in initContainers (1.28+)
3. **Classic sidecars**: Regular containers in same Pod (before 1.28)
4. **Common patterns**: Logging, proxying, monitoring, config sync
5. **Shared resources**: Same network (localhost), volumes, IPC
6. **Container naming**: Use `-c` flag to specify sidecar for logs/exec
7. **Resource calculation**: Pod resources = sum of all containers
8. **No guaranteed order**: Classic sidecars start in parallel with main
9. **Controlled lifecycle**: Native sidecars start before and outlive main
10. **Service mesh**: Istio/Linkerd inject sidecar proxies automatically

---

## Quick Commands Reference

```bash
# List all containers in pod
kubectl get pod pod-name -o jsonpath='{.spec.containers[*].name}'

# View sidecar logs
kubectl logs pod-name -c sidecar-name
kubectl logs pod-name -c sidecar-name -f

# Execute in sidecar
kubectl exec pod-name -c sidecar-name -- command
kubectl exec -it pod-name -c sidecar-name -- /bin/sh

# Check sidecar status
kubectl get pod pod-name -o jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.ready}{"\n"}{end}'

# Describe pod (see all containers)
kubectl describe pod pod-name

# Resource usage per container
kubectl top pod pod-name --containers

# Port forward from sidecar
kubectl port-forward pod/pod-name local-port:sidecar-port

# Copy files from sidecar
kubectl cp pod-name:path local-path -c sidecar-name
```

---

## Related Topics

- [multi_container_pods.md](multi_container_pods.md) – Multi-container Pod patterns
- [init_containers.md](init_containers.md) – Init containers for setup tasks
- [env_configmaps_secrets.md](env_configmaps_secrets.md) – Configuration for sidecars
- Service Mesh – Istio, Linkerd sidecar injection
- [daemonsets.md](daemonsets.md) – DaemonSets with sidecars

[← Back to CKA Notes](../README.md)
