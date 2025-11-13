# CKA Notes

This directory collects concise, high-level notes to support Certified Kubernetes Administrator (CKA) exam preparation. Topics are organized by exam domain for easier navigation.

## Table of Contents


- [CKA Notes](#cka-notes)
  - [Table of Contents](#table-of-contents)
  - [Core Concepts](#core-concepts)
  - [Scheduling](#scheduling)
  - [Logging \& Monitoring](#logging--monitoring)
  - [Application Lifecycle Management](#application-lifecycle-management)
  - [Security](#security)
  - [Cluster Maintenance](#cluster-maintenance)
  - [Networking](#networking)
  - [Storage](#storage)
  - [Troubleshooting](#troubleshooting)
  - [Contributing](#contributing)

---

## Core Concepts

Fundamental Kubernetes architecture and components.

- [k8s_architecture.md](core_concepts/k8s_architecture.md) – Overview of Kubernetes master and worker components
- [container_runtimes.md](core_concepts/container_runtimes.md) – Docker deprecation, CRI, containerd, runtime tools (crictl, nerdctl, ctr)
- [etcd.md](core_concepts/etcd.md) – etcd key-value store, Raft consensus, installation, basic operations
- [kube_apiserver.md](core_concepts/kube_apiserver.md) – API server, authentication, authorization, admission control
- [kube_controller_manager.md](core_concepts/kube_controller_manager.md) – Controller loops, reconciliation, resource management
- [kube_scheduler.md](core_concepts/kube_scheduler.md) – Pod scheduling, node selection, affinity, taints, tolerations
- [kubelet.md](core_concepts/kubelet.md) – Node agent, Pod lifecycle, health probes, static Pods
- [kube_proxy.md](core_concepts/kube_proxy.md) – Service implementation, iptables/ipvs, network proxy
- [services.md](core_concepts/services.md) – Kubernetes Services (ClusterIP, NodePort, LoadBalancer), troubleshooting

---

## Scheduling

Pod scheduling, resource management, and workload placement.

- [manual_scheduling.md](scheduling/manual_scheduling.md) – Manual Pod scheduling using nodeName and Binding objects
- [labels_selectors.md](scheduling/labels_selectors.md) – Labels and selectors for organizing and querying resources
- [taints_tolerations.md](scheduling/taints_tolerations.md) – Taints and tolerations for controlling Pod placement on nodes
- [node_selectors_affinity.md](scheduling/node_selectors_affinity.md) – Node selectors and node affinity for constraining Pod placement
- [resource_requirements.md](scheduling/resource_requirements.md) – Resource requests, limits, QoS classes, LimitRange, ResourceQuota
- [daemonsets.md](scheduling/daemonsets.md) – DaemonSets for running one Pod per node (monitoring, logging, network plugins)
- [static_pods.md](scheduling/static_pods.md) – Static Pods managed by kubelet without API server, control plane components
- [priorityclass.md](scheduling/priorityclass.md) – PriorityClass for Pod scheduling priority and preemption
- [multiple_schedulers.md](scheduling/multiple_schedulers.md) – Running multiple schedulers and using custom schedulers for Pods
- [scheduler_profiles.md](scheduling/scheduler_profiles.md) – Scheduler profiles, extension points, plugins, filtering, scoring, binding

---

## Logging & Monitoring

Metrics collection, monitoring, and autoscaling.

- [metrics_and_logs.md](logging_monitoring/metrics_and_logs.md) – Metrics Server installation, kubectl top commands, viewing logs
- [hpa.md](logging_monitoring/hpa.md) – Horizontal Pod Autoscaler (HPA), CPU/memory/custom metrics, scaling behavior
- [vpa.md](logging_monitoring/vpa.md) – Vertical Pod Autoscaler (VPA), resource recommendations, update modes, VPA vs HPA
- [inplace_pod_resize.md](logging_monitoring/inplace_pod_resize.md) – In-place Pod resize (K8s 1.27+), resize policies, no-restart resource updates

---

## Application Lifecycle Management

Deployments, updates, configuration, and container patterns.

- [rolling_updates_rollbacks.md](application_lifecycle/rolling_updates_rollbacks.md) – Rolling updates, rollbacks, deployment strategies (RollingUpdate/Recreate)
- [env_configmaps_secrets.md](application_lifecycle/env_configmaps_secrets.md) – Environment variables, ConfigMaps, Secrets, configuration management
- [multi_container_pods.md](application_lifecycle/multi_container_pods.md) – Multi-container Pods, sidecar/ambassador/adapter patterns, shared resources
- [init_containers.md](application_lifecycle/init_containers.md) – Init containers, sequential execution, setup tasks, wait for dependencies
- [sidecar_containers.md](application_lifecycle/sidecar_containers.md) – Sidecar containers, native sidecars (1.28+), logging, proxying, monitoring patterns
- [probes.md](application_lifecycle/probes.md) – Liveness, readiness, and startup probes; HTTP/TCP/Exec mechanisms, health checks

---

## Security

Authentication, authorization, admission control, and data encryption.

- [admission_controllers.md](security/admission_controllers.md) – Admission controllers, mutating/validating webhooks, policy enforcement
- [encryption_at_rest.md](security/encryption_at_rest.md) – EncryptionConfiguration, encrypting Secrets in etcd, key rotation, KMS providers

---

## Cluster Maintenance

Node management, upgrades, and cluster operations.

- [node_maintenance.md](cluster_maintenance/node_maintenance.md) – Node cordon, drain, uncordon, pod eviction timeout, maintenance workflows
- [kubernetes_releases.md](cluster_maintenance/kubernetes_releases.md) – K8s versioning, release cycle, upgrade strategies, version skew policy
- [backup_and_restore.md](cluster_maintenance/backup_and_restore.md) – etcd backup/restore, Velero, disaster recovery, PV snapshots

---

## Networking

_(Section reserved for CNI, Network Policies, DNS, Ingress topics)_

---

## Storage

_(Section reserved for Volumes, PersistentVolumes, PersistentVolumeClaims, StorageClasses topics)_

---

## Troubleshooting

_(Section reserved for debugging Pods, Services, networking, cluster issues)_

---

## Contributing

Add new topics to the appropriate section above. Create new sections as needed to match CKA exam domains.
