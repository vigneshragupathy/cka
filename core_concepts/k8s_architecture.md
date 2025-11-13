# Kubernetes Architecture

[← Back to CKA Notes](../README.md)

Kubernetes separates cluster responsibilities into a control plane (formerly called the master) and a set of worker nodes that run workloads. Control plane components provide the brain of the cluster; worker components provide the muscle.

## Control Plane

- **kube-apiserver** – front door for all cluster operations; validates requests and updates cluster state in `etcd`.
- **etcd** – distributed key-value store that holds desired and current cluster state.
- **kube-scheduler** – assigns Pods to nodes based on resource availability, constraints, and policies.
- **kube-controller-manager** – runs controllers that reconcile resources (Deployments, Nodes, Endpoints) toward their desired state.
- **cloud-controller-manager** (optional) – integrates with cloud provider APIs for load balancers, nodes, and storage.

## Worker Nodes (Data Plane)

- **kubelet** – node agent that ensures Pods are running as expected on the node.
- **kube-proxy** – programs network rules to expose Services on each node.
- **Container runtime** (containerd, CRI-O, etc.) – pulls images and runs containers for Pods.
- **Node OS + add-ons** – provides compute, networking (CNI plugins), and storage interfaces that Pods consume.

The control plane manages the desired cluster state, while the worker nodes execute workloads to match that state. Health and scaling hinge on keeping both sides healthy and communicating over the API server.

[← Back to CKA Notes](../README.md)
