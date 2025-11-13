# Container Runtimes & Docker Deprecation

[← Back to CKA Notes](../README.md)

## Docker Deprecation in Kubernetes

Kubernetes v1.20 deprecated **dockershim**, the built-in component that allowed the kubelet to talk to Docker Engine. Docker was never a CRI-compliant runtime, so Kubernetes had to maintain dockershim as a bridge. In v1.24 (May 2022), dockershim was removed entirely.

**Key takeaway**: You can still build images with Docker, but kubelet no longer uses Docker as a container runtime. Workloads remain unaffected if you switch to a CRI-compatible runtime like containerd or CRI-O.

## Container Runtime Interface (CRI)

CRI is the standard API that lets Kubernetes work with any compliant container runtime. Instead of maintaining custom integrations, Kubernetes expects runtimes to implement the CRI gRPC interface.

**CRI-compatible runtimes**:
- **containerd** – lightweight, widely adopted; default in many distributions.
- **CRI-O** – purpose-built for Kubernetes; minimal and OCI-focused.
- **rkt** (archived) – CoreOS project, no longer actively maintained.

## Docker vs. containerd

- **Docker Engine** is a full platform (build, run, ship) that uses containerd under the hood for container lifecycle management.
- **containerd** is just the runtime layer; it's what Kubernetes actually needs. Removing Docker eliminates an extra layer (dockershim → Docker → containerd).

Switching from Docker to containerd improves efficiency and reduces complexity without changing how Pods or containers behave.

## Tools for Managing Containers

| Tool       | Purpose                                           | Scope                  |
|------------|---------------------------------------------------|------------------------|
| **docker** | Build images, run containers (Docker Engine CLI) | Docker-specific        |
| **nerdctl**| Docker-compatible CLI for containerd             | containerd namespaces  |
| **crictl** | Debug and inspect CRI-compliant runtimes         | Kubernetes CRI (Pods)  |
| **ctr**    | Low-level containerd CLI                         | containerd (advanced)  |

- **nerdctl**: Drop-in Docker replacement for containerd; supports `docker build`, `docker run`, etc.
- **crictl**: Official Kubernetes tool to troubleshoot CRI runtimes; inspects Pods and containers from the kubelet's perspective.
- **ctr**: Bare-bones containerd client; useful for low-level debugging but not Pod-aware.

## Summary

- **dockershim** removal forces migration to CRI runtimes (containerd, CRI-O).
- **containerd** is the go-to replacement; it's lightweight and already embedded in Docker.
- Use **crictl** for Kubernetes troubleshooting and **nerdctl** if you want Docker-like commands with containerd.

[← Back to CKA Notes](../README.md)
