# Metrics Server and Logs

[← Back to CKA Notes](../README.md)

## Overview

Metrics Server is a cluster-wide aggregator of resource usage data. It collects metrics from kubelets and exposes them through the Kubernetes API server for use by Horizontal Pod Autoscaler (HPA), Vertical Pod Autoscaler (VPA), and `kubectl top` commands. Viewing logs with `kubectl logs` is essential for debugging and monitoring applications.

## Why Metrics Server and Logs?

- **Resource monitoring**: Track CPU and memory usage of Pods and Nodes
- **Autoscaling**: Enable HPA and VPA based on resource metrics
- **Capacity planning**: Understand resource consumption patterns
- **Debugging**: View application logs for troubleshooting
- **Performance analysis**: Identify resource bottlenecks
- **Real-time insights**: Get current resource usage without external tools

---

## Metrics Server

### What is Metrics Server?

- **Lightweight**: In-memory metrics aggregator
- **Short-term storage**: Keeps only recent metrics (typically last few minutes)
- **Not for long-term monitoring**: Use Prometheus/Grafana for historical data
- **API endpoint**: Exposes metrics via Metrics API
- **Resource metrics**: CPU and memory only (no disk, network, custom metrics)

### Architecture

```
┌─────────────────────────────────────────────────┐
│              kubectl top pods/nodes             │
│              HPA / VPA                          │
└────────────────┬────────────────────────────────┘
                 │
                 │ Query metrics
                 ▼
┌─────────────────────────────────────────────────┐
│         Kubernetes API Server                   │
│         (Metrics API endpoint)                  │
└────────────────┬────────────────────────────────┘
                 │
                 │ Aggregates metrics
                 ▼
┌─────────────────────────────────────────────────┐
│            Metrics Server                       │
│         (Collects & stores metrics)             │
└────────────────┬────────────────────────────────┘
                 │
                 │ Scrapes metrics every 15s
                 ▼
┌─────────────────────────────────────────────────┐
│            Kubelet (cAdvisor)                   │
│     /stats/summary endpoint on each node        │
└─────────────────────────────────────────────────┘
                 │
                 │ Monitors containers
                 ▼
┌─────────────────────────────────────────────────┐
│         Containers on Worker Nodes              │
└─────────────────────────────────────────────────┘
```

---

## Installing Metrics Server

### Method 1: Official Manifest

```bash
# Download and install latest Metrics Server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Verify installation
kubectl get deployment metrics-server -n kube-system
kubectl get pods -n kube-system | grep metrics-server
```

### Method 2: With Insecure TLS (Development/Testing)

```bash
# Download manifest
wget https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Edit to add --kubelet-insecure-tls flag
vi components.yaml
```

```yaml
# Find the Deployment section and add args:
apiVersion: apps/v1
kind: Deployment
metadata:
  name: metrics-server
  namespace: kube-system
spec:
  template:
    spec:
      containers:
      - name: metrics-server
        image: registry.k8s.io/metrics-server/metrics-server:v0.7.0
        args:
        - --cert-dir=/tmp
        - --secure-port=10250
        - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
        - --kubelet-use-node-status-port
        - --metric-resolution=15s
        - --kubelet-insecure-tls  # Add this for self-signed certs
```

```bash
# Apply modified manifest
kubectl apply -f components.yaml
```

### Method 3: Helm Installation

```bash
# Add Metrics Server helm repo
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/

# Install Metrics Server
helm upgrade --install metrics-server metrics-server/metrics-server \
  --namespace kube-system \
  --set args={--kubelet-insecure-tls}
```

### Verify Installation

```bash
# Check if Metrics Server is running
kubectl get deployment metrics-server -n kube-system

# Check pods
kubectl get pods -n kube-system -l k8s-app=metrics-server

# Check logs
kubectl logs -n kube-system -l k8s-app=metrics-server

# Test metrics API
kubectl get apiservices | grep metrics

# Should see:
# v1beta1.metrics.k8s.io     kube-system/metrics-server   True
```

---

## Using kubectl top

### View Node Metrics

```bash
# Show CPU and memory usage for all nodes
kubectl top nodes

# Output:
# NAME       CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
# master     250m         12%    1024Mi          25%
# worker-1   180m         9%     1536Mi          38%
# worker-2   210m         10%    1280Mi          32%

# Show metrics for specific node
kubectl top node master

# Sort by CPU
kubectl top nodes --sort-by=cpu

# Sort by memory
kubectl top nodes --sort-by=memory
```

### View Pod Metrics

```bash
# Show metrics for all Pods in current namespace
kubectl top pods

# Output:
# NAME              CPU(cores)   MEMORY(bytes)
# nginx-pod         10m          20Mi
# redis-pod         50m          100Mi

# Show metrics for all Pods in all namespaces
kubectl top pods --all-namespaces
kubectl top pods -A

# Show metrics for specific namespace
kubectl top pods -n kube-system

# Show metrics for specific Pod
kubectl top pod nginx-pod

# Sort by CPU
kubectl top pods --sort-by=cpu

# Sort by memory
kubectl top pods --sort-by=memory

# Show containers within Pods
kubectl top pods --containers

# Output:
# POD               CONTAINER    CPU(cores)   MEMORY(bytes)
# nginx-pod         nginx        10m          20Mi
# app-pod           app          30m          50Mi
# app-pod           sidecar      5m           10Mi
```

### Useful Flags

```bash
# Show with selectors
kubectl top pods -l app=nginx

# Show with namespace
kubectl top pods -n production

# Use specific context
kubectl top pods --context=prod-cluster

# Show resource percentages (if requests/limits set)
kubectl top pods --use-protocol-buffers

# No headers
kubectl top pods --no-headers
```

---

## Understanding Metrics

### CPU Metrics

**Units**:
- `m` = millicores (1000m = 1 core)
- `1 core` = 1 vCPU/core on cloud provider or 1 hyperthread on bare metal

**Examples**:
- `250m` = 0.25 cores = 25% of 1 core
- `1000m` = `1` = 1 full core
- `2000m` = `2` = 2 cores

**CPU %**: Percentage of node's total CPU capacity

### Memory Metrics

**Units**:
- `Mi` = Mebibyte (1024² bytes)
- `Gi` = Gibibyte (1024³ bytes)
- `Ki` = Kibibyte (1024 bytes)
- `M` = Megabyte (1000² bytes)
- `G` = Gigabyte (1000³ bytes)

**Examples**:
- `100Mi` = 104.86 MB
- `1Gi` = 1.074 GB

**Memory %**: Percentage of node's total memory

---

## kubectl logs

### Basic Log Commands

```bash
# View logs from a Pod (single container)
kubectl logs pod-name

# View logs from specific container in multi-container Pod
kubectl logs pod-name -c container-name

# Follow logs (stream in real-time)
kubectl logs pod-name -f
kubectl logs pod-name --follow

# View logs with timestamps
kubectl logs pod-name --timestamps

# View last N lines
kubectl logs pod-name --tail=50

# View logs from last N time period
kubectl logs pod-name --since=1h
kubectl logs pod-name --since=30m
kubectl logs pod-name --since=2024-01-01T10:00:00Z

# Combine options
kubectl logs pod-name --tail=100 --follow --timestamps
```

### Logs from Different Sources

```bash
# Logs from Deployment (picks first Pod)
kubectl logs deployment/nginx-deployment

# Logs from all Pods in Deployment
kubectl logs deployment/nginx-deployment --all-containers=true

# Logs from StatefulSet
kubectl logs statefulset/web

# Logs from DaemonSet
kubectl logs daemonset/fluentd

# Logs from Job
kubectl logs job/batch-job

# Logs from previous container instance (after crash/restart)
kubectl logs pod-name --previous
kubectl logs pod-name -p
```

### Multi-Container Pod Logs

```bash
# List containers in Pod
kubectl get pod pod-name -o jsonpath='{.spec.containers[*].name}'

# View logs from specific container
kubectl logs pod-name -c container-name

# View logs from all containers
kubectl logs pod-name --all-containers=true

# View logs from all containers with container prefix
kubectl logs pod-name --all-containers=true --prefix=true

# Example output:
# [container-1] Log message from container 1
# [container-2] Log message from container 2
```

### Logs with Selectors

```bash
# View logs from Pods matching label
kubectl logs -l app=nginx

# View logs from all matching Pods
kubectl logs -l app=nginx --all-containers=true

# Follow logs from all matching Pods
kubectl logs -l app=nginx -f --max-log-requests=10

# View logs from specific namespace
kubectl logs -n kube-system -l k8s-app=metrics-server
```

### Advanced Log Options

```bash
# Limit bytes returned
kubectl logs pod-name --limit-bytes=1024

# View logs since absolute time
kubectl logs pod-name --since-time='2024-01-01T10:00:00Z'

# Interactive log viewer (stern alternative)
kubectl logs pod-name -f --tail=50 | grep ERROR

# Export logs to file
kubectl logs pod-name > pod-logs.txt

# View logs from multiple Pods
for pod in $(kubectl get pods -l app=nginx -o name); do
  echo "=== $pod ==="
  kubectl logs $pod --tail=10
done
```

---

## Practical Examples

### Example 1: Monitoring Resource Usage

```bash
# Create test deployment
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: stress-test
spec:
  replicas: 3
  selector:
    matchLabels:
      app: stress
  template:
    metadata:
      labels:
        app: stress
    spec:
      containers:
      - name: stress
        image: polinux/stress
        command: ["stress"]
        args: ["--cpu", "2", "--vm", "1", "--vm-bytes", "256M"]
        resources:
          requests:
            cpu: "500m"
            memory: "256Mi"
          limits:
            cpu: "1000m"
            memory: "512Mi"
EOF

# Wait for Pods to start
kubectl wait --for=condition=ready pod -l app=stress --timeout=60s

# Monitor node resources
kubectl top nodes

# Monitor Pod resources
kubectl top pods -l app=stress

# Monitor with continuous updates
watch kubectl top pods -l app=stress

# View detailed container metrics
kubectl top pods -l app=stress --containers

# Cleanup
kubectl delete deployment stress-test
```

### Example 2: Debugging Application Logs

```bash
# Create application with logging
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: logger-pod
spec:
  containers:
  - name: logger
    image: busybox
    command: ["/bin/sh"]
    args: ["-c", "while true; do echo \$(date) - INFO: Application running; sleep 5; done"]
EOF

# View logs
kubectl logs logger-pod

# Follow logs in real-time
kubectl logs logger-pod -f

# View with timestamps
kubectl logs logger-pod --timestamps

# View last 10 lines
kubectl logs logger-pod --tail=10

# View logs from last 1 minute
kubectl logs logger-pod --since=1m

# Cleanup
kubectl delete pod logger-pod
```

### Example 3: Multi-Container Logging

```bash
# Create Pod with multiple containers
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh"]
    args: ["-c", "while true; do echo 'APP: Processing request'; sleep 3; done"]
  - name: sidecar
    image: busybox
    command: ["/bin/sh"]
    args: ["-c", "while true; do echo 'SIDECAR: Sending metrics'; sleep 5; done"]
EOF

# List containers
kubectl get pod multi-container-pod -o jsonpath='{.spec.containers[*].name}'

# View logs from app container
kubectl logs multi-container-pod -c app

# View logs from sidecar container
kubectl logs multi-container-pod -c sidecar

# View logs from all containers
kubectl logs multi-container-pod --all-containers=true

# Follow all containers with prefix
kubectl logs multi-container-pod --all-containers=true --prefix=true -f

# Cleanup
kubectl delete pod multi-container-pod
```

### Example 4: Analyzing Failed Pod

```bash
# Create failing Pod
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: failing-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh"]
    args: ["-c", "echo 'Starting...'; sleep 10; echo 'Error occurred!'; exit 1"]
  restartPolicy: Always
EOF

# Wait for crash
sleep 15

# Check Pod status
kubectl get pod failing-pod

# View current logs
kubectl logs failing-pod

# View previous container logs (before restart)
kubectl logs failing-pod --previous

# Follow logs
kubectl logs failing-pod -f

# Cleanup
kubectl delete pod failing-pod
```

### Example 5: HPA with Metrics Server

```bash
# Create deployment
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  replicas: 1
  selector:
    matchLabels:
      app: php-apache
  template:
    metadata:
      labels:
        app: php-apache
    spec:
      containers:
      - name: php-apache
        image: registry.k8s.io/hpa-example
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 200m
          limits:
            cpu: 500m
---
apiVersion: v1
kind: Service
metadata:
  name: php-apache
spec:
  ports:
  - port: 80
  selector:
    app: php-apache
EOF

# Create HPA
kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10

# View HPA
kubectl get hpa

# Check metrics used by HPA
kubectl top pods -l app=php-apache

# Generate load
kubectl run -it --rm load-generator --image=busybox --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache; done"

# Watch HPA scale (in another terminal)
kubectl get hpa php-apache --watch

# Check Pod count
kubectl get deployment php-apache

# View metrics
kubectl top pods -l app=php-apache

# Cleanup
kubectl delete hpa php-apache
kubectl delete deployment php-apache
kubectl delete service php-apache
```

---

## Logs Best Practices

### Structured Logging

```yaml
# Application should log in structured format (JSON)
apiVersion: v1
kind: Pod
metadata:
  name: structured-logs
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      while true; do
        echo "{\"timestamp\":\"$(date -Iseconds)\",\"level\":\"INFO\",\"message\":\"Request processed\",\"duration_ms\":42}"
        sleep 2
      done
```

```bash
# View and parse JSON logs
kubectl logs structured-logs | jq .

# Filter by log level
kubectl logs structured-logs | jq 'select(.level=="ERROR")'

# Extract specific fields
kubectl logs structured-logs | jq -r '.message'
```

### Log Rotation

```yaml
# Configure log rotation in container runtime
# For containerd, edit /etc/containerd/config.toml:
# [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
#   max_container_log_line_size = 16384
#   max_concurrent_downloads = 3
```

### Log Aggregation

```bash
# For production, use log aggregation tools:
# - EFK Stack (Elasticsearch, Fluentd, Kibana)
# - PLG Stack (Prometheus, Loki, Grafana)
# - Cloud solutions (CloudWatch, Stackdriver, etc.)

# Example: Deploy Fluentd DaemonSet
kubectl apply -f https://raw.githubusercontent.com/fluent/fluentd-kubernetes-daemonset/master/fluentd-daemonset-elasticsearch.yaml
```

---

## Troubleshooting

### Metrics Server Not Working

```bash
# Check if Metrics Server is running
kubectl get deployment metrics-server -n kube-system

# Check pods
kubectl get pods -n kube-system -l k8s-app=metrics-server

# View logs
kubectl logs -n kube-system -l k8s-app=metrics-server

# Common errors:

# 1. TLS certificate issues
# Solution: Add --kubelet-insecure-tls flag

# 2. Cannot reach kubelet
# Solution: Add --kubelet-preferred-address-types=InternalIP

# 3. No metrics available
# Wait 15-60 seconds for first collection

# 4. API service not available
kubectl get apiservices v1beta1.metrics.k8s.io
# If not available, reinstall Metrics Server
```

### kubectl top Shows No Resources

```bash
# Check Metrics Server API
kubectl get apiservices | grep metrics

# Should show:
# v1beta1.metrics.k8s.io     kube-system/metrics-server   True

# If False, check Metrics Server logs
kubectl logs -n kube-system -l k8s-app=metrics-server

# Manually query metrics API
kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes
kubectl get --raw /apis/metrics.k8s.io/v1beta1/pods

# Restart Metrics Server
kubectl rollout restart deployment metrics-server -n kube-system
```

### No Logs Available

```bash
# Check if Pod is running
kubectl get pod pod-name

# If STATUS is Pending/Error
kubectl describe pod pod-name

# If Pod completed/terminated
kubectl logs pod-name --previous

# If no output
# - Container hasn't started yet
# - Container hasn't logged anything
# - Logs were rotated out

# Check container status
kubectl describe pod pod-name | grep -A 10 "State:"
```

### Logs Too Large

```bash
# Error: "logs exceeds limit"

# Use --tail to limit lines
kubectl logs pod-name --tail=1000

# Use --limit-bytes to limit size
kubectl logs pod-name --limit-bytes=1048576  # 1MB

# Use --since to get recent logs
kubectl logs pod-name --since=10m

# Export to file in chunks
kubectl logs pod-name --tail=1000 > logs-part1.txt
kubectl logs pod-name --tail=1000 --since=1h > logs-part2.txt
```

---

## Monitoring Scripts

### Monitor Node Health

```bash
#!/bin/bash
# monitor-nodes.sh

echo "Node Resource Usage:"
echo "===================="
kubectl top nodes --no-headers | while read node cpu cpu_pct mem mem_pct; do
  echo "Node: $node"
  echo "  CPU: $cpu ($cpu_pct)"
  echo "  Memory: $mem ($mem_pct)"
  
  # Alert if CPU > 80%
  if [ "${cpu_pct%\%}" -gt 80 ]; then
    echo "  ⚠️  WARNING: High CPU usage!"
  fi
  
  # Alert if Memory > 80%
  if [ "${mem_pct%\%}" -gt 80 ]; then
    echo "  ⚠️  WARNING: High memory usage!"
  fi
  echo ""
done
```

### Monitor Pod Resources

```bash
#!/bin/bash
# monitor-pods.sh

NAMESPACE=${1:-default}
THRESHOLD_CPU=${2:-80}  # CPU threshold in millicores
THRESHOLD_MEM=${3:-512}  # Memory threshold in Mi

echo "Monitoring Pods in namespace: $NAMESPACE"
echo "CPU Threshold: ${THRESHOLD_CPU}m"
echo "Memory Threshold: ${THRESHOLD_MEM}Mi"
echo "================================"

kubectl top pods -n $NAMESPACE --no-headers | while read pod cpu mem; do
  cpu_val=${cpu%m}
  mem_val=${mem%Mi}
  
  if [ "$cpu_val" -gt "$THRESHOLD_CPU" ] || [ "$mem_val" -gt "$THRESHOLD_MEM" ]; then
    echo "⚠️  Pod: $pod"
    echo "   CPU: $cpu, Memory: $mem"
  fi
done
```

### Collect Logs from All Pods

```bash
#!/bin/bash
# collect-logs.sh

NAMESPACE=${1:-default}
OUTPUT_DIR="logs-$(date +%Y%m%d-%H%M%S)"

mkdir -p $OUTPUT_DIR

echo "Collecting logs from namespace: $NAMESPACE"

kubectl get pods -n $NAMESPACE -o name | while read pod; do
  pod_name=${pod#pod/}
  echo "Collecting logs from: $pod_name"
  kubectl logs -n $NAMESPACE $pod_name --all-containers=true > "$OUTPUT_DIR/$pod_name.log" 2>&1
done

echo "Logs saved to: $OUTPUT_DIR"
```

---

## Best Practices

1. **Install Metrics Server**: Essential for HPA and resource monitoring
2. **Use structured logging**: Log in JSON format for easier parsing
3. **Set log levels**: Use INFO for normal, DEBUG for troubleshooting
4. **Include timestamps**: Always log with timestamps
5. **Avoid sensitive data**: Don't log passwords, tokens, or PII
6. **Use labels**: Tag logs with pod/container identifiers
7. **Aggregate logs**: Use centralized logging for production
8. **Monitor metrics**: Set up alerts for high resource usage
9. **Regular cleanup**: Archive or delete old logs
10. **Limit log size**: Configure log rotation in container runtime

---

## Exam Tips

1. **kubectl top**: Requires Metrics Server to be installed
2. **Metrics delay**: Wait 15-60 seconds after Metrics Server starts
3. **Previous logs**: Use `--previous` or `-p` flag for crashed containers
4. **Follow logs**: Use `-f` or `--follow` for real-time streaming
5. **Container name**: Use `-c` flag for multi-container Pods
6. **Tail logs**: Use `--tail=N` to limit output
7. **Timestamps**: Add `--timestamps` for debugging
8. **All containers**: Use `--all-containers=true` for all containers
9. **Label selectors**: Use `-l` for filtering by labels
10. **No metrics**: Check if Metrics Server is running in kube-system

---

## Quick Commands Reference

```bash
# Metrics Server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl get deployment metrics-server -n kube-system
kubectl top nodes
kubectl top pods
kubectl top pods --all-namespaces
kubectl top pods --containers
kubectl top pods --sort-by=cpu
kubectl top pods --sort-by=memory

# Logs - Basic
kubectl logs pod-name
kubectl logs pod-name -c container-name
kubectl logs pod-name -f
kubectl logs pod-name --tail=50
kubectl logs pod-name --since=1h
kubectl logs pod-name --timestamps

# Logs - Advanced
kubectl logs pod-name --previous
kubectl logs pod-name --all-containers=true
kubectl logs -l app=nginx
kubectl logs deployment/nginx
kubectl logs pod-name -c container --tail=100 -f --timestamps

# Troubleshooting
kubectl describe pod pod-name
kubectl get events --sort-by='.lastTimestamp'
kubectl logs -n kube-system -l k8s-app=metrics-server
```

---

## Complete Example: Production Monitoring

```bash
# Step 1: Install Metrics Server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Step 2: Wait for Metrics Server
kubectl wait --for=condition=ready pod -n kube-system -l k8s-app=metrics-server --timeout=60s

# Step 3: Create application
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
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
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "200m"
            memory: "256Mi"
        ports:
        - containerPort: 80
      - name: logger
        image: busybox
        command: ["/bin/sh"]
        args:
        - -c
        - |
          while true; do
            echo "{\"timestamp\":\"$(date -Iseconds)\",\"level\":\"INFO\",\"message\":\"Health check passed\"}"
            sleep 10
          done
EOF

# Step 4: Monitor resources
kubectl top nodes
kubectl top pods -l app=web
kubectl top pods -l app=web --containers

# Step 5: View logs
kubectl logs -l app=web -c nginx --tail=20
kubectl logs -l app=web -c logger --tail=20 --timestamps

# Step 6: Follow logs from all Pods
kubectl logs -l app=web --all-containers=true --prefix=true -f

# Step 7: Create HPA
kubectl autoscale deployment web-app --cpu-percent=50 --min=3 --max=10

# Step 8: Monitor HPA
kubectl get hpa
kubectl describe hpa web-app

# Step 9: Generate load and monitor
kubectl run -it --rm load-generator --image=busybox --restart=Never -- \
  /bin/sh -c "while sleep 0.01; do wget -q -O- http://web-app; done"

# In another terminal, watch:
watch kubectl get hpa
watch kubectl top pods -l app=web

# Step 10: Check logs during load
kubectl logs -l app=web -c nginx --tail=50 --since=1m

# Cleanup
kubectl delete deployment web-app
kubectl delete hpa web-app
```

---

## Related Topics

- [kube_apiserver.md](kube_apiserver.md) – Metrics API endpoint
- [kubelet.md](kubelet.md) – Kubelet cAdvisor metrics collection
- [resource_requirements.md](resource_requirements.md) – Resource requests and limits
- Horizontal Pod Autoscaler – Using metrics for autoscaling
- Monitoring and Observability – Production monitoring solutions

[← Back to CKA Notes](../README.md)
