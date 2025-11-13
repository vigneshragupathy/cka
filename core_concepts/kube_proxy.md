# kube-proxy

[← Back to CKA Notes](../README.md)

## What is kube-proxy?

**kube-proxy** is a network proxy that runs on every node. It implements Kubernetes Services by programming network rules (iptables, ipvs, or nftables) so that traffic to a Service's ClusterIP gets load-balanced to the correct Pod endpoints.

## Key Responsibilities

1. **Service Discovery** – watches API server for Services and Endpoints.
2. **Traffic Routing** – programs packet-forwarding rules so ClusterIP traffic reaches backend Pods.
3. **Load Balancing** – distributes requests across multiple Pod replicas.
4. **Session Affinity** – optionally sticks client connections to the same Pod.

## How It Works

```
1. You create a Service (ClusterIP, NodePort, LoadBalancer)
2. kube-proxy watches for the new Service
3. Creates iptables/ipvs rules to forward traffic to Pod IPs
4. Client sends request to Service ClusterIP
5. Node's network stack (via iptables/ipvs) forwards to a Pod
6. Pod responds; client sees it as coming from the Service IP
```

## Service Types

### ClusterIP (default)

Exposes the Service on an internal cluster IP; only accessible from within the cluster.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
```

kube-proxy forwards `my-service:80` → Pod on port 8080.

### NodePort

Exposes the Service on each node's IP at a static port (30000–32767).

```yaml
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30001
```

Access via `http://<node-ip>:30001`. kube-proxy routes it to the Pod.

### LoadBalancer

Provisions an external load balancer (cloud provider) that forwards to NodePort.

```yaml
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 8080
```

Cloud controller creates an ELB/ALB/NLB; kube-proxy handles internal forwarding.

### ExternalName

Maps a Service to a DNS name (no proxying by kube-proxy).

```yaml
spec:
  type: ExternalName
  externalName: my.database.example.com
```

## Proxy Modes

### iptables (default)

- Programs iptables rules for each Service and Endpoint.
- Good for small/medium clusters (<1000 Services).
- Random load balancing (no session affinity by default).

### ipvs

- Uses IP Virtual Server for more efficient load balancing.
- Supports multiple algorithms: round-robin, least-connection, etc.
- Better performance for large clusters (>1000 Services).

Enable ipvs mode:

```yaml
# kube-proxy config
mode: "ipvs"
```

### userspace (deprecated)

Old mode; kube-proxy itself proxies traffic (slow). Avoid.

## Example Usage

### Check kube-proxy status

```bash
kubectl -n kube-system get pods -l k8s-app=kube-proxy
```

### View kube-proxy logs

```bash
kubectl -n kube-system logs kube-proxy-<node>
```

### Inspect iptables rules (on a node)

```bash
sudo iptables -t nat -L -n | grep my-service
```

Shows DNAT rules forwarding Service IP → Pod IPs.

### Inspect ipvs rules (if using ipvs mode)

```bash
sudo ipvsadm -L -n
```

## Session Affinity

Stick client connections to the same Pod:

```yaml
spec:
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 3600
```

kube-proxy ensures traffic from the same client IP hits the same backend.

## Headless Service (No kube-proxy)

Set `clusterIP: None` to bypass kube-proxy and get Pod IPs directly via DNS:

```yaml
spec:
  clusterIP: None
  selector:
    app: database
```

Useful for StatefulSets where you want stable Pod DNS names.

## Troubleshooting

### Service not reachable

1. Check Service exists: `kubectl get svc`
2. Check Endpoints populated: `kubectl get endpoints my-service`
3. Verify selector matches Pod labels
4. Check kube-proxy logs for errors
5. Inspect iptables/ipvs rules on a node

### Pods not receiving traffic

- Ensure Pods are Ready (readiness probe passes)
- Check kube-proxy is running on all nodes
- Verify network plugin (CNI) is working

## Summary

- **kube-proxy** = implements Services by programming network rules.
- Watches API server for Services/Endpoints; updates iptables/ipvs.
- Supports ClusterIP, NodePort, LoadBalancer, and ExternalName.
- **Does not** run in the data path (traffic doesn't flow through kube-proxy process); it just sets up forwarding rules.
- Use ipvs mode for large-scale clusters.

[← Back to CKA Notes](../README.md)
