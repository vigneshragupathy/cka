# kube-apiserver

[← Back to CKA Notes](../README.md)

## What is kube-apiserver?

The **kube-apiserver** is the front door of the Kubernetes control plane. Every operation—creating a Pod, listing Services, updating a ConfigMap—flows through the API server. It validates requests, authenticates users, enforces RBAC policies, and writes changes to etcd.

## Key Responsibilities

1. **Authentication & Authorization** – verifies who you are and what you can do.
2. **Admission Control** – runs plugins (mutating and validating webhooks) before persisting objects.
3. **API Endpoint** – exposes REST endpoints for all Kubernetes resources.
4. **etcd Interface** – only component that directly reads/writes cluster state.

## How It Works

```
kubectl apply -f pod.yaml
         ↓
   kube-apiserver
         ↓
  Authentication → Authorization → Admission Control
         ↓
      Write to etcd
         ↓
   Return success
```

Other components (scheduler, controller-manager, kubelet) watch the API server for changes and react accordingly.

## Example Usage

### View API server endpoints

```bash
kubectl api-resources
```

Lists all resource types (pods, services, deployments, etc.) the API server manages.

### Check API server health

```bash
kubectl get --raw /healthz
```

Returns `ok` if the API server is healthy.

### Direct API call with curl

```bash
kubectl proxy --port=8080 &
curl http://localhost:8080/api/v1/namespaces/default/pods
```

Fetches all Pods in the `default` namespace via REST.

## Configuration

The API server runs as a static Pod on control plane nodes. Key flags:

- `--etcd-servers` – list of etcd endpoints
- `--secure-port` – HTTPS port (default 6443)
- `--authorization-mode` – RBAC, ABAC, Node, Webhook
- `--enable-admission-plugins` – NamespaceLifecycle, ResourceQuota, PodSecurityPolicy, etc.

Check the running config:

```bash
kubectl -n kube-system get pod kube-apiserver-<node> -o yaml
```

## Summary

- **kube-apiserver** = gateway to the cluster; all operations go through it.
- Handles authentication, authorization, and admission control.
- Directly talks to etcd; other components communicate via the API server.
- Scale horizontally by running multiple API server instances behind a load balancer.

[← Back to CKA Notes](../README.md)
