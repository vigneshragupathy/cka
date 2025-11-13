# kubelet

[← Back to CKA Notes](../README.md)

## What is kubelet?

The **kubelet** is the node agent that runs on every worker node. It ensures containers are running in Pods as instructed by the API server. Think of it as the "node manager"—it talks to the container runtime (containerd, CRI-O) to start, stop, and monitor containers.

## Key Responsibilities

1. **Pod Lifecycle Management** – creates and deletes Pods on the node.
2. **Health Checks** – runs liveness and readiness probes; restarts failed containers.
3. **Resource Monitoring** – reports node and Pod resource usage (CPU, memory) to the API server.
4. **Volume Management** – mounts volumes (ConfigMaps, Secrets, PVs) into Pods.
5. **Static Pods** – can run Pods from manifest files in `/etc/kubernetes/manifests` without API server involvement.

## How It Works

```
1. kubelet watches API server for Pods assigned to its node (nodeName == this-node)
2. Tells container runtime (containerd) to pull images and start containers
3. Monitors container health (liveness/readiness probes)
4. Reports status back to API server (Pod phase, container restarts, etc.)
5. Cleans up completed or deleted Pods
```

## Example Usage

### Check kubelet status (on a node)

```bash
systemctl status kubelet
```

### View kubelet logs

```bash
journalctl -u kubelet -f
```

Useful for debugging why Pods aren't starting.

### kubelet configuration file

Typically `/var/lib/kubelet/config.yaml`:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
authentication:
  anonymous:
    enabled: false
  webhook:
    enabled: true
authorization:
  mode: Webhook
clusterDomain: cluster.local
clusterDNS:
  - 10.96.0.10
```

### Static Pods

Place a Pod manifest in `/etc/kubernetes/manifests/`:

```bash
sudo cp my-static-pod.yaml /etc/kubernetes/manifests/
```

kubelet automatically detects and runs it. No `kubectl apply` needed. Control plane components (kube-apiserver, kube-scheduler) often run as static Pods.

## Health Probes

### Liveness Probe

Restarts the container if it fails:

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

### Readiness Probe

Removes Pod from Service endpoints if it fails:

```yaml
readinessProbe:
  tcpSocket:
    port: 3306
  initialDelaySeconds: 5
  periodSeconds: 10
```

### Startup Probe

Delays liveness/readiness checks until the app is fully started:

```yaml
startupProbe:
  httpGet:
    path: /startup
    port: 8080
  failureThreshold: 30
  periodSeconds: 10
```

## Pod Restart Policies

```yaml
restartPolicy: Always  # (default) restart on failure or exit
restartPolicy: OnFailure  # restart only if non-zero exit code
restartPolicy: Never  # don't restart; leave Pod in Failed state
```

kubelet enforces the policy by talking to the container runtime.

## Example: Debugging a Crashing Pod

```bash
kubectl get pods
# NAME      READY   STATUS             RESTARTS   AGE
# my-app    0/1     CrashLoopBackOff   5          3m

kubectl logs my-app
# Check container logs

kubectl describe pod my-app
# Check Events for kubelet errors (image pull failures, OOM kills, etc.)

# SSH into the node and check kubelet logs
journalctl -u kubelet | grep my-app
```

## Summary

- **kubelet** = node agent that runs and monitors Pods.
- Talks to container runtime (containerd, CRI-O) via CRI.
- Handles health probes, volume mounts, and resource reporting.
- Runs static Pods from local manifest files (used for control plane components).
- Does **not** create Pods; it only runs what the scheduler assigns (or static manifests).

[← Back to CKA Notes](../README.md)
