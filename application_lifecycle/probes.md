# Container Probes (Liveness, Readiness, Startup)

[← Back to CKA Notes](../README.md)

## Overview

Probes are diagnostic checks that Kubernetes performs on containers to determine their health and readiness. Kubernetes uses three types of probes to monitor container health: **Liveness Probes**, **Readiness Probes**, and **Startup Probes**. Each serves a different purpose in managing the container lifecycle.

## Why Probes?

- **Automatic recovery**: Restart unhealthy containers automatically
- **Traffic management**: Only send traffic to ready containers
- **Slow startup handling**: Give applications time to initialize
- **Self-healing**: Detect and recover from failures automatically
- **Zero-downtime deployments**: Ensure containers are ready before receiving traffic
- **Application health**: Monitor beyond process existence
- **Custom health checks**: Define application-specific health criteria

---

## Types of Probes

| Probe Type | Purpose | Failure Action | When to Use |
|------------|---------|----------------|-------------|
| **Liveness** | Is container alive? | Restart container | Detect deadlocks, infinite loops |
| **Readiness** | Can container serve traffic? | Remove from Service endpoints | Temporary unavailability, dependencies |
| **Startup** | Has container finished starting? | Restart container | Slow-starting applications |

---

## Liveness Probe

### Purpose

Determines if a container is running properly. If the liveness probe fails, Kubernetes **restarts the container**.

### When to Use

- **Detect deadlocks**: Application is running but stuck
- **Memory leaks**: Application becomes unresponsive over time
- **Infinite loops**: Process exists but not functioning
- **Crash detection**: Application crashes but container stays running

### Example: HTTP Liveness Probe

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-http
spec:
  containers:
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
    livenessProbe:
      httpGet:
        path: /health        # Health check endpoint
        port: 8080           # Port to check
        httpHeaders:         # Optional headers
        - name: Custom-Header
          value: Awesome
      initialDelaySeconds: 15  # Wait before first check
      periodSeconds: 10        # Check every 10 seconds
      timeoutSeconds: 5        # Timeout for each probe
      successThreshold: 1      # Min consecutive successes
      failureThreshold: 3      # Min consecutive failures to restart
```

**Behavior**:
- Waits 15 seconds after container starts
- Checks every 10 seconds
- If 3 consecutive failures: **restarts container**

### Example: TCP Liveness Probe

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-tcp
spec:
  containers:
  - name: redis
    image: redis:7
    ports:
    - containerPort: 6379
    livenessProbe:
      tcpSocket:
        port: 6379
      initialDelaySeconds: 15
      periodSeconds: 10
      timeoutSeconds: 5
      failureThreshold: 3
```

### Example: Exec Liveness Probe

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-exec
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh", "-c", "sleep 3600"]
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 3
```

```bash
# Create the pod
kubectl apply -f liveness-exec.yaml

# Create healthy file
kubectl exec liveness-exec -- touch /tmp/healthy

# Watch pod status (it's healthy)
kubectl get pod liveness-exec -w

# Delete healthy file (simulate failure)
kubectl exec liveness-exec -- rm /tmp/healthy

# Pod will restart after 3 failed checks (15 seconds)
# NAME             READY   STATUS    RESTARTS   AGE
# liveness-exec    1/1     Running   1          1m
```

---

## Readiness Probe

### Purpose

Determines if a container is ready to serve traffic. If the readiness probe fails, Kubernetes **removes the Pod from Service endpoints** (stops sending traffic) but does **NOT restart** the container.

### When to Use

- **Waiting for dependencies**: Database, cache, external APIs
- **Warm-up period**: Application needs time to load data
- **Temporary unavailability**: Graceful degradation
- **Rolling updates**: Ensure new Pods are ready before killing old ones
- **Circuit breaker**: Stop receiving traffic when overwhelmed

### Example: HTTP Readiness Probe

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: readiness-http
  labels:
    app: myapp
spec:
  containers:
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
      timeoutSeconds: 3
      successThreshold: 1
      failureThreshold: 3
```

**Behavior**:
- Waits 5 seconds after container starts
- Checks every 5 seconds
- If fails: **Removed from Service** (no traffic)
- If succeeds again: **Added back to Service**

### Readiness vs Liveness

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probes-comparison
spec:
  containers:
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
    
    # Liveness: Is the app alive?
    livenessProbe:
      httpGet:
        path: /health
        port: 8080
      initialDelaySeconds: 30
      periodSeconds: 10
      failureThreshold: 3
    
    # Readiness: Is the app ready for traffic?
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 3
```

**Key Differences**:
- **Liveness failure** → Container restart
- **Readiness failure** → Removed from Service (no restart)

---

## Startup Probe

### Purpose

Determines if a container application has started. Used for **slow-starting containers**. While startup probe is active, liveness and readiness probes are **disabled**.

### When to Use

- **Slow initialization**: Applications that take minutes to start
- **Legacy applications**: Old apps with long startup times
- **Database migrations**: Apps that run migrations on startup
- **Large data loading**: Apps that load significant data on startup

### Example: Startup Probe

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: startup-probe
spec:
  containers:
  - name: slow-app
    image: slow-starting-app:latest
    ports:
    - containerPort: 8080
    
    # Startup probe - check for up to 5 minutes
    startupProbe:
      httpGet:
        path: /startup
        port: 8080
      initialDelaySeconds: 0
      periodSeconds: 10        # Check every 10 seconds
      failureThreshold: 30     # 30 failures = 300 seconds = 5 minutes
    
    # Liveness probe - only starts after startup succeeds
    livenessProbe:
      httpGet:
        path: /health
        port: 8080
      periodSeconds: 10
      failureThreshold: 3
    
    # Readiness probe - only starts after startup succeeds
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      periodSeconds: 5
      failureThreshold: 3
```

**Behavior**:
1. **Startup probe** runs first (every 10s, up to 30 times = 5 minutes)
2. Once startup succeeds, **liveness and readiness probes** begin
3. If startup fails 30 times, container is **restarted**

### Without Startup Probe (Problem)

```yaml
# ❌ Problem: Long initialDelaySeconds for slow apps
apiVersion: v1
kind: Pod
metadata:
  name: without-startup
spec:
  containers:
  - name: slow-app
    image: slow-app:latest
    livenessProbe:
      httpGet:
        path: /health
        port: 8080
      initialDelaySeconds: 300  # Wait 5 minutes - too long!
      periodSeconds: 10
      failureThreshold: 3
```

**Issue**: 
- Fast-starting containers wait unnecessarily
- Slow containers might still fail if they take >5 minutes

### With Startup Probe (Solution)

```yaml
# ✅ Solution: Use startup probe
apiVersion: v1
kind: Pod
metadata:
  name: with-startup
spec:
  containers:
  - name: slow-app
    image: slow-app:latest
    
    startupProbe:
      httpGet:
        path: /startup
        port: 8080
      periodSeconds: 10
      failureThreshold: 30  # Up to 5 minutes
    
    livenessProbe:
      httpGet:
        path: /health
        port: 8080
      periodSeconds: 10      # Fast checking after startup
      failureThreshold: 3
```

**Benefits**:
- Allows up to 5 minutes for startup
- Fast liveness checking after app is running
- No unnecessary waiting for fast startups

---

## Probe Mechanisms

Kubernetes supports three probe mechanisms:

### 1. HTTP GET

Makes an HTTP GET request to the specified path and port.

```yaml
livenessProbe:
  httpGet:
    path: /health              # Endpoint to check
    port: 8080                 # Port number or name
    scheme: HTTP               # HTTP or HTTPS
    httpHeaders:               # Optional headers
    - name: Authorization
      value: Bearer token123
  initialDelaySeconds: 10
  periodSeconds: 5
```

**Success**: HTTP status code 200-399  
**Failure**: Any other status code

### 2. TCP Socket

Attempts to open a TCP connection to the specified port.

```yaml
livenessProbe:
  tcpSocket:
    port: 3306                 # Port number or name
  initialDelaySeconds: 15
  periodSeconds: 10
```

**Success**: Connection established  
**Failure**: Cannot connect

### 3. Exec

Executes a command inside the container.

```yaml
livenessProbe:
  exec:
    command:
    - cat
    - /tmp/healthy
  initialDelaySeconds: 5
  periodSeconds: 5
```

**Success**: Command exit code 0  
**Failure**: Any non-zero exit code

---

## Probe Configuration Parameters

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  
  # How long to wait before first probe
  initialDelaySeconds: 30      # Default: 0
  
  # How often to perform probe
  periodSeconds: 10            # Default: 10
  
  # Timeout for each probe
  timeoutSeconds: 5            # Default: 1
  
  # Min consecutive successes to be considered successful
  successThreshold: 1          # Default: 1 (must be 1 for liveness/startup)
  
  # Min consecutive failures to be considered failed
  failureThreshold: 3          # Default: 3
```

### Parameter Guidelines

| Parameter | Liveness | Readiness | Startup |
|-----------|----------|-----------|---------|
| `initialDelaySeconds` | Wait for app to start | Short (5-10s) | Usually 0 |
| `periodSeconds` | 10-30s | 5-10s | 10s |
| `timeoutSeconds` | 1-5s | 1-3s | 1-5s |
| `successThreshold` | Always 1 | 1-2 | Always 1 |
| `failureThreshold` | 3-5 | 3 | 20-30 |

---

## Practical Examples

### Example 1: Web Application with All Probes

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: mywebapp:v1.0
        ports:
        - containerPort: 8080
        
        # Startup probe - initial startup (up to 2 minutes)
        startupProbe:
          httpGet:
            path: /startup
            port: 8080
          initialDelaySeconds: 0
          periodSeconds: 10
          failureThreshold: 12  # 12 * 10s = 120s = 2 minutes
        
        # Liveness probe - detect deadlocks
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 0  # Startup probe handles initial delay
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        
        # Readiness probe - ready for traffic
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 0
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3
        
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
---
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
spec:
  selector:
    app: webapp
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
```

### Example 2: Database with TCP Probes

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mysql
spec:
  containers:
  - name: mysql
    image: mysql:8.0
    ports:
    - containerPort: 3306
    env:
    - name: MYSQL_ROOT_PASSWORD
      valueFrom:
        secretKeyRef:
          name: mysql-secret
          key: password
    
    # Startup probe - MySQL initialization
    startupProbe:
      tcpSocket:
        port: 3306
      initialDelaySeconds: 10
      periodSeconds: 5
      failureThreshold: 30  # 30 * 5s = 150s
    
    # Liveness probe
    livenessProbe:
      tcpSocket:
        port: 3306
      periodSeconds: 10
      timeoutSeconds: 5
      failureThreshold: 3
    
    # Readiness probe - can accept connections
    readinessProbe:
      exec:
        command:
        - sh
        - -c
        - "mysqladmin ping -u root -p${MYSQL_ROOT_PASSWORD}"
      periodSeconds: 5
      timeoutSeconds: 3
      failureThreshold: 3
```

### Example 3: Redis with Exec Probes

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: redis
spec:
  containers:
  - name: redis
    image: redis:7
    ports:
    - containerPort: 6379
    
    # Liveness probe - Redis PING
    livenessProbe:
      exec:
        command:
        - redis-cli
        - ping
      initialDelaySeconds: 30
      periodSeconds: 10
      timeoutSeconds: 5
      failureThreshold: 3
    
    # Readiness probe - Redis ready for commands
    readinessProbe:
      exec:
        command:
        - redis-cli
        - ping
      initialDelaySeconds: 5
      periodSeconds: 5
      timeoutSeconds: 3
      failureThreshold: 3
```

### Example 4: Microservice with Dependencies

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: microservice
spec:
  containers:
  - name: app
    image: microservice:latest
    ports:
    - containerPort: 8080
    env:
    - name: DB_HOST
      value: "postgres-service"
    - name: CACHE_HOST
      value: "redis-service"
    
    # Startup probe - wait for app initialization
    startupProbe:
      httpGet:
        path: /startup
        port: 8080
      periodSeconds: 10
      failureThreshold: 18  # 3 minutes max
    
    # Liveness probe - app is running
    livenessProbe:
      httpGet:
        path: /health
        port: 8080
      periodSeconds: 10
      failureThreshold: 3
    
    # Readiness probe - dependencies are ready
    readinessProbe:
      httpGet:
        path: /ready  # Checks DB and cache connectivity
        port: 8080
      periodSeconds: 5
      failureThreshold: 3
```

**Application endpoints**:

```python
# Python Flask example
from flask import Flask, jsonify
import psycopg2
import redis

app = Flask(__name__)
db_connected = False
cache_connected = False
app_initialized = False

@app.route('/startup')
def startup():
    """Startup probe - has app finished initializing?"""
    if app_initialized:
        return jsonify({"status": "ready"}), 200
    return jsonify({"status": "initializing"}), 503

@app.route('/health')
def health():
    """Liveness probe - is app alive?"""
    # Basic health check - is process responsive?
    return jsonify({"status": "alive"}), 200

@app.route('/ready')
def ready():
    """Readiness probe - ready for traffic?"""
    # Check dependencies
    try:
        # Check database
        db = psycopg2.connect("host=postgres-service")
        db.close()
        
        # Check cache
        r = redis.Redis(host='redis-service')
        r.ping()
        
        return jsonify({"status": "ready"}), 200
    except Exception as e:
        return jsonify({"status": "not ready", "error": str(e)}), 503
```

### Example 5: Custom Health Check Script

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: custom-health
spec:
  containers:
  - name: app
    image: myapp:latest
    volumeMounts:
    - name: health-script
      mountPath: /health
    
    livenessProbe:
      exec:
        command:
        - /bin/sh
        - /health/check-health.sh
      initialDelaySeconds: 30
      periodSeconds: 10
      timeoutSeconds: 5
      failureThreshold: 3
    
    readinessProbe:
      exec:
        command:
        - /bin/sh
        - /health/check-ready.sh
      periodSeconds: 5
      failureThreshold: 3
  
  volumes:
  - name: health-script
    configMap:
      name: health-scripts
      defaultMode: 0755
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: health-scripts
data:
  check-health.sh: |
    #!/bin/sh
    # Check if process is running
    if ! pgrep -f "myapp" > /dev/null; then
      echo "Process not running"
      exit 1
    fi
    
    # Check memory usage
    MEM_USAGE=$(ps aux | grep myapp | awk '{print $4}' | head -1)
    if [ $(echo "$MEM_USAGE > 90" | bc) -eq 1 ]; then
      echo "Memory usage too high: $MEM_USAGE%"
      exit 1
    fi
    
    echo "Health check passed"
    exit 0
  
  check-ready.sh: |
    #!/bin/sh
    # Check if app is listening on port
    if ! nc -z localhost 8080; then
      echo "App not listening on port 8080"
      exit 1
    fi
    
    # Check if dependencies are reachable
    if ! nc -z postgres-service 5432; then
      echo "Cannot reach database"
      exit 1
    fi
    
    echo "Ready check passed"
    exit 0
```

---

## Debugging Probes

### Check Probe Status

```bash
# Get pod details
kubectl get pod myapp

# Describe pod - see probe failures
kubectl describe pod myapp

# Look for events:
# Events:
#   Type     Reason     Age   From               Message
#   ----     ------     ----  ----               -------
#   Warning  Unhealthy  30s   kubelet            Liveness probe failed: HTTP probe failed with statuscode: 500
#   Normal   Killing    25s   kubelet            Container app failed liveness probe, will be restarted
```

### View Probe Configuration

```bash
# View liveness probe config
kubectl get pod myapp -o jsonpath='{.spec.containers[0].livenessProbe}'

# View readiness probe config
kubectl get pod myapp -o jsonpath='{.spec.containers[0].readinessProbe}'

# View all probe configs
kubectl get pod myapp -o yaml | grep -A 10 "Probe:"
```

### Test Probes Manually

```bash
# Test HTTP probe
kubectl exec myapp -- curl -f http://localhost:8080/health

# Test TCP probe
kubectl exec myapp -- nc -zv localhost 8080

# Test exec probe
kubectl exec myapp -- cat /tmp/healthy
```

### Common Issues

#### Issue 1: Probe Timeout Too Short

```yaml
# ❌ Problem: Timeout too short for slow endpoint
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  timeoutSeconds: 1  # Too short!

# ✅ Solution: Increase timeout
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  timeoutSeconds: 5
```

#### Issue 2: Too Many Failures During Startup

```yaml
# ❌ Problem: Liveness probe kills container during startup
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
  failureThreshold: 3  # App takes 60s to start!

# ✅ Solution: Use startup probe
startupProbe:
  httpGet:
    path: /startup
    port: 8080
  periodSeconds: 10
  failureThreshold: 12  # 120 seconds

livenessProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 10
  failureThreshold: 3
```

#### Issue 3: Readiness Probe Never Succeeds

```bash
# Check why readiness is failing
kubectl logs myapp
kubectl exec myapp -- curl -v http://localhost:8080/ready

# Common causes:
# - Dependencies not ready
# - Wrong port number
# - Path doesn't exist
# - Application error
```

---

## Best Practices

1. **Always use readiness probes**: Ensure traffic only goes to ready Pods
2. **Use startup probes for slow apps**: Avoid long initialDelaySeconds
3. **Different endpoints**: Use different paths for liveness and readiness
4. **Lightweight checks**: Probes should be fast (< 1 second)
5. **Don't check dependencies in liveness**: Only check the app itself
6. **Check dependencies in readiness**: Can temporarily remove from Service
7. **Set appropriate timeouts**: Balance between false positives and responsiveness
8. **Test probe endpoints**: Ensure they work correctly
9. **Monitor probe failures**: Set up alerts for frequent failures
10. **Use HTTP probes when possible**: Easier to debug than exec probes

---

## Probe Decision Tree

```
Is your application slow to start (>30s)?
├─ Yes → Use Startup Probe (failureThreshold * periodSeconds = max startup time)
│         Then configure Liveness and Readiness
└─ No  → Just use Liveness and Readiness

Does your app depend on external services?
├─ Yes → Check dependencies in Readiness Probe
│         Check only app in Liveness Probe
└─ No  → Simple health checks for both

Can your app expose HTTP endpoints?
├─ Yes → Use HTTP probes (easier to debug)
└─ No  → Use TCP or Exec probes

Liveness Probe checks:
- Is the application alive?
- Is it deadlocked?
- Is it in an unrecoverable state?
→ If yes to any: restart container

Readiness Probe checks:
- Can the app serve requests?
- Are dependencies available?
- Is the app overloaded?
→ If no to any: remove from Service
```

---

## Exam Tips

1. **Three probe types**: Liveness (restart), Readiness (traffic), Startup (slow start)
2. **Three mechanisms**: HTTP GET, TCP Socket, Exec
3. **Liveness failure** → Container restart
4. **Readiness failure** → Remove from Service (no restart)
5. **Startup probe** → Delays liveness/readiness until startup completes
6. **initialDelaySeconds**: Wait before first probe
7. **periodSeconds**: How often to probe
8. **failureThreshold**: Consecutive failures before action
9. **HTTP success**: Status 200-399
10. **Common ports**: Check the correct port number

---

## Quick Commands Reference

```bash
# Check pod status
kubectl get pod pod-name
kubectl describe pod pod-name

# View probe failures in events
kubectl describe pod pod-name | grep -A 5 Events

# View probe configuration
kubectl get pod pod-name -o yaml | grep -A 10 livenessProbe
kubectl get pod pod-name -o yaml | grep -A 10 readinessProbe
kubectl get pod pod-name -o yaml | grep -A 10 startupProbe

# Test HTTP probe manually
kubectl exec pod-name -- curl http://localhost:8080/health

# Test TCP probe manually
kubectl exec pod-name -- nc -zv localhost 8080

# Test exec probe manually
kubectl exec pod-name -- cat /tmp/healthy

# View logs
kubectl logs pod-name
kubectl logs pod-name --previous  # Previous container instance

# Get restart count
kubectl get pod pod-name -o jsonpath='{.status.containerStatuses[0].restartCount}'
```

---

## Complete Example: Production-Grade Application

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: production-app
  labels:
    app: production-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: production-app
  template:
    metadata:
      labels:
        app: production-app
    spec:
      containers:
      - name: app
        image: production-app:v2.0.0
        ports:
        - containerPort: 8080
          name: http
        - containerPort: 9090
          name: metrics
        
        env:
        - name: DATABASE_URL
          value: "postgresql://postgres-service:5432/mydb"
        - name: REDIS_URL
          value: "redis://redis-service:6379"
        - name: LOG_LEVEL
          value: "info"
        
        # Startup Probe - Application initialization
        # Max startup time: 30 * 10s = 300s = 5 minutes
        startupProbe:
          httpGet:
            path: /healthz/startup
            port: 8080
            httpHeaders:
            - name: X-Probe-Type
              value: Startup
          initialDelaySeconds: 0
          periodSeconds: 10
          timeoutSeconds: 5
          successThreshold: 1
          failureThreshold: 30
        
        # Liveness Probe - Detect deadlocks/crashes
        # After startup succeeds, check app is alive
        livenessProbe:
          httpGet:
            path: /healthz/live
            port: 8080
            httpHeaders:
            - name: X-Probe-Type
              value: Liveness
          initialDelaySeconds: 0
          periodSeconds: 10
          timeoutSeconds: 5
          successThreshold: 1
          failureThreshold: 3
        
        # Readiness Probe - Ready to serve traffic
        # Checks app + dependencies
        readinessProbe:
          httpGet:
            path: /healthz/ready
            port: 8080
            httpHeaders:
            - name: X-Probe-Type
              value: Readiness
          initialDelaySeconds: 0
          periodSeconds: 5
          timeoutSeconds: 3
          successThreshold: 1
          failureThreshold: 3
        
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        
        securityContext:
          runAsNonRoot: true
          runAsUser: 1000
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
---
apiVersion: v1
kind: Service
metadata:
  name: production-app-service
spec:
  selector:
    app: production-app
  ports:
  - name: http
    port: 80
    targetPort: 8080
  - name: metrics
    port: 9090
    targetPort: 9090
  type: ClusterIP
```

**Application health endpoints** (Python/Flask example):

```python
from flask import Flask, jsonify
import psycopg2
import redis
import time

app = Flask(__name__)

# Track initialization state
startup_complete = False
startup_time = time.time()

def init_app():
    """Initialize application"""
    global startup_complete
    # Simulate slow initialization
    time.sleep(10)
    # Load configuration, warm caches, etc.
    startup_complete = True

# Initialize in background
import threading
threading.Thread(target=init_app, daemon=True).start()

@app.route('/healthz/startup')
def startup_probe():
    """
    Startup probe - Has the application finished initializing?
    Returns 200 only after initialization is complete.
    """
    if startup_complete:
        return jsonify({
            "status": "started",
            "startup_duration": time.time() - startup_time
        }), 200
    else:
        return jsonify({
            "status": "starting",
            "elapsed": time.time() - startup_time
        }), 503

@app.route('/healthz/live')
def liveness_probe():
    """
    Liveness probe - Is the application process alive?
    Check only the application itself, not dependencies.
    Keep this lightweight and fast.
    """
    try:
        # Simple check - is the app responsive?
        # Don't check external dependencies here
        return jsonify({"status": "alive"}), 200
    except Exception as e:
        return jsonify({"status": "unhealthy", "error": str(e)}), 500

@app.route('/healthz/ready')
def readiness_probe():
    """
    Readiness probe - Is the application ready to serve traffic?
    Check application + critical dependencies.
    """
    try:
        # Check database connectivity
        db = psycopg2.connect("host=postgres-service dbname=mydb")
        db.close()
        
        # Check Redis connectivity
        r = redis.Redis(host='redis-service', port=6379)
        r.ping()
        
        # All checks passed
        return jsonify({
            "status": "ready",
            "checks": {
                "database": "ok",
                "cache": "ok"
            }
        }), 200
    
    except psycopg2.Error as e:
        return jsonify({
            "status": "not ready",
            "checks": {
                "database": "failed",
                "error": str(e)
            }
        }), 503
    
    except redis.RedisError as e:
        return jsonify({
            "status": "not ready",
            "checks": {
                "cache": "failed",
                "error": str(e)
            }
        }), 503
    
    except Exception as e:
        return jsonify({
            "status": "error",
            "error": str(e)
        }), 500

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

```bash
# Deploy the application
kubectl apply -f production-app.yaml

# Watch pods start up
kubectl get pods -l app=production-app -w

# Check startup probe status
kubectl describe pod -l app=production-app | grep -A 5 "Startup"

# Once running, test probes manually
POD=$(kubectl get pod -l app=production-app -o jsonpath='{.items[0].metadata.name}')
kubectl exec $POD -- curl http://localhost:8080/healthz/startup
kubectl exec $POD -- curl http://localhost:8080/healthz/live
kubectl exec $POD -- curl http://localhost:8080/healthz/ready

# Check service endpoints (only ready pods)
kubectl get endpoints production-app-service

# View probe failures
kubectl describe pod $POD | grep -A 10 Events

# Check restart count
kubectl get pod $POD -o jsonpath='{.status.containerStatuses[0].restartCount}'
```

---

## Related Topics

- [multi_container_pods.md](multi_container_pods.md) – Probes for multi-container Pods
- [rolling_updates_rollbacks.md](rolling_updates_rollbacks.md) – Readiness probes during updates
- [daemonsets.md](daemonsets.md) – Probes for DaemonSet Pods
- [services.md](services.md) – Service endpoints and readiness
- Container Lifecycle – PreStop hooks and termination

[← Back to CKA Notes](../README.md)
