# Admission Controllers

[← Back to CKA Notes](../README.md)

## Overview

Admission controllers are plugins that intercept requests to the Kubernetes API server after authentication and authorization but before the object is persisted to etcd. They can validate, mutate, or reject requests. Admission controllers are essential for enforcing security policies, setting defaults, validating configurations, and maintaining cluster integrity.

## Why Admission Controllers?

- **Security enforcement**: Enforce Pod Security Standards, prevent privileged containers
- **Resource governance**: Enforce resource quotas and limits
- **Configuration validation**: Ensure objects meet cluster policies
- **Mutation/defaults**: Automatically set default values or inject sidecars
- **Policy enforcement**: Implement organizational policies
- **Multi-tenancy**: Isolate tenants and enforce namespace restrictions
- **Compliance**: Meet regulatory and security compliance requirements

## Key Concepts

- **Mutating admission**: Modify objects before persistence (e.g., inject sidecars, set defaults)
- **Validating admission**: Validate objects, accept or reject (cannot modify)
- **Admission chain**: Multiple controllers execute in sequence
- **Built-in controllers**: Compiled into kube-apiserver
- **Dynamic admission**: External webhooks for custom logic
- **Admission order**: Mutating → Validating

---

## How Admission Controllers Work

### Request Flow

```
┌──────────────────────────────────────────────────────┐
│  1. kubectl apply -f pod.yaml                        │
└────────────────────┬─────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────┐
│  2. Authentication (Who are you?)                    │
│     - Service account tokens                         │
│     - Client certificates                            │
│     - Bearer tokens                                  │
└────────────────────┬─────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────┐
│  3. Authorization (What can you do?)                 │
│     - RBAC                                           │
│     - ABAC                                           │
│     - Node authorization                             │
└────────────────────┬─────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────┐
│  4. Mutating Admission Controllers                   │
│     - NamespaceAutoProvision                         │
│     - MutatingAdmissionWebhook                       │
│     - PodNodeSelector                                │
│     - ServiceAccount                                 │
│     - Modify request object                          │
└────────────────────┬─────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────┐
│  5. Object Schema Validation                         │
│     - Validate against OpenAPI schema                │
└────────────────────┬─────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────┐
│  6. Validating Admission Controllers                 │
│     - NamespaceLifecycle                             │
│     - LimitRanger                                    │
│     - ResourceQuota                                  │
│     - ValidatingAdmissionWebhook                     │
│     - Accept or Reject                               │
└────────────────────┬─────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────┐
│  7. Persisted to etcd                                │
└──────────────────────────────────────────────────────┘
```

### Mutating vs Validating

| Aspect | Mutating | Validating |
|--------|----------|------------|
| **Purpose** | Modify request | Validate request |
| **Can change object** | Yes | No |
| **Order** | Runs first | Runs after mutating |
| **Example** | Set default values | Check resource limits |
| **Webhook** | MutatingWebhookConfiguration | ValidatingWebhookConfiguration |
| **Failure impact** | Request rejected | Request rejected |

---

## Built-in Admission Controllers

### Commonly Enabled Controllers

#### 1. NamespaceLifecycle

**Type**: Validating

**Purpose**: 
- Prevents creation of objects in non-existent namespaces
- Prevents deletion of system namespaces (default, kube-system, kube-public)
- Rejects objects being created in terminating namespaces

```yaml
# Rejected - namespace doesn't exist
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
  namespace: non-existent-namespace
spec:
  containers:
  - name: nginx
    image: nginx
# Error: namespace "non-existent-namespace" not found
```

#### 2. LimitRanger

**Type**: Mutating + Validating

**Purpose**:
- Enforces LimitRange constraints in namespace
- Sets default resource requests/limits
- Validates resource requests/limits

```yaml
# LimitRange in namespace
apiVersion: v1
kind: LimitRange
metadata:
  name: mem-limit-range
  namespace: default
spec:
  limits:
  - default:        # Default limits
      memory: 512Mi
    defaultRequest: # Default requests
      memory: 256Mi
    max:           # Maximum allowed
      memory: 1Gi
    min:           # Minimum allowed
      memory: 128Mi
    type: Container

---
# Pod without resource requests - LimitRanger adds defaults
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
spec:
  containers:
  - name: nginx
    image: nginx
    # LimitRanger automatically adds:
    # resources:
    #   requests:
    #     memory: 256Mi
    #   limits:
    #     memory: 512Mi
```

#### 3. ResourceQuota

**Type**: Validating

**Purpose**:
- Enforces ResourceQuota in namespace
- Tracks resource usage (CPU, memory, Pods, services, etc.)
- Rejects requests exceeding quota

```yaml
# ResourceQuota
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: default
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
    pods: "10"

---
# Pod that would exceed quota is rejected
apiVersion: v1
kind: Pod
metadata:
  name: large-pod
spec:
  containers:
  - name: app
    image: nginx
    resources:
      requests:
        cpu: "15"  # Exceeds quota - REJECTED
```

#### 4. ServiceAccount

**Type**: Mutating

**Purpose**:
- Automatically adds ServiceAccount to Pods
- Injects ServiceAccount token as volume
- Sets default ServiceAccount if not specified

```yaml
# Pod without ServiceAccount specified
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
spec:
  containers:
  - name: nginx
    image: nginx

# ServiceAccount controller mutates to:
# spec:
#   serviceAccountName: default  # Added automatically
#   automountServiceAccountToken: true
#   volumes:
#   - name: kube-api-access-xxxxx
#     projected:
#       sources:
#       - serviceAccountToken:
#           path: token
```

#### 5. DefaultStorageClass

**Type**: Mutating

**Purpose**:
- Adds default StorageClass to PVC if not specified
- Ensures PVCs have a StorageClass

```yaml
# PVC without storageClassName
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi

# DefaultStorageClass mutates to add:
# storageClassName: standard  # (default StorageClass)
```

#### 6. MutatingAdmissionWebhook

**Type**: Mutating

**Purpose**:
- Calls external webhooks for custom mutation logic
- Allows dynamic, custom admission control
- Used by service meshes, policy engines, etc.

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: istio-sidecar-injector
webhooks:
- name: sidecar-injector.istio.io
  clientConfig:
    service:
      name: istio-sidecar-injector
      namespace: istio-system
      path: "/inject"
  rules:
  - operations: ["CREATE"]
    apiGroups: [""]
    apiVersions: ["v1"]
    resources: ["pods"]
```

#### 7. ValidatingAdmissionWebhook

**Type**: Validating

**Purpose**:
- Calls external webhooks for custom validation
- Policy enforcement via external services
- Used by OPA, Kyverno, etc.

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: pod-policy-validator
webhooks:
- name: validate.pods.policy.io
  clientConfig:
    service:
      name: policy-validator
      namespace: policy-system
      path: "/validate"
  rules:
  - operations: ["CREATE", "UPDATE"]
    apiGroups: [""]
    apiVersions: ["v1"]
    resources: ["pods"]
```

#### 8. PodSecurity (formerly PodSecurityPolicy)

**Type**: Validating

**Purpose**:
- Enforces Pod Security Standards
- Three levels: Privileged, Baseline, Restricted
- Namespace-level enforcement

```yaml
# Namespace with Pod Security enforcement
apiVersion: v1
kind: Namespace
metadata:
  name: restricted-namespace
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted

---
# This Pod is rejected in restricted namespace
apiVersion: v1
kind: Pod
metadata:
  name: privileged-pod
  namespace: restricted-namespace
spec:
  containers:
  - name: nginx
    image: nginx
    securityContext:
      privileged: true  # REJECTED - violates restricted policy
```

#### 9. NamespaceAutoProvision

**Type**: Mutating

**Purpose**:
- Automatically creates namespace if it doesn't exist
- Usually disabled by default

#### 10. NodeRestriction

**Type**: Validating

**Purpose**:
- Limits kubelet to only modify its own Node and Pods
- Security feature preventing node impersonation
- Prevents kubelet from modifying labels with `node-restriction.kubernetes.io/` prefix

---

## Viewing Enabled Admission Controllers

### Check API Server Configuration

```bash
# View kube-apiserver Pod
kubectl get pod -n kube-system kube-apiserver-master -o yaml

# Look for --enable-admission-plugins flag
kubectl get pod -n kube-system kube-apiserver-master -o yaml | grep enable-admission-plugins

# Example output:
# --enable-admission-plugins=NodeRestriction,NamespaceLifecycle,LimitRanger,ServiceAccount,DefaultStorageClass,ResourceQuota,MutatingAdmissionWebhook,ValidatingAdmissionWebhook
```

### Check API Server Process

```bash
# SSH to master node
ps aux | grep kube-apiserver | grep admission

# Look for:
# --enable-admission-plugins=...
# --disable-admission-plugins=...
```

---

## Enabling/Disabling Admission Controllers

### Enable Admission Controller

Edit kube-apiserver manifest (static Pod):

```bash
# Edit kube-apiserver manifest
sudo vi /etc/kubernetes/manifests/kube-apiserver.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: kube-apiserver
  namespace: kube-system
spec:
  containers:
  - command:
    - kube-apiserver
    - --enable-admission-plugins=NodeRestriction,NamespaceLifecycle,LimitRanger,ServiceAccount,ResourceQuota,MutatingAdmissionWebhook,ValidatingAdmissionWebhook
    # Add new controller to comma-separated list
```

### Disable Admission Controller

```yaml
spec:
  containers:
  - command:
    - kube-apiserver
    - --disable-admission-plugins=NamespaceAutoProvision
    # Comma-separated list of controllers to disable
```

### Recommended Admission Controllers (v1.28+)

```
--enable-admission-plugins=NodeRestriction,NamespaceLifecycle,LimitRanger,ServiceAccount,DefaultStorageClass,ResourceQuota,MutatingAdmissionWebhook,ValidatingAdmissionWebhook,PodSecurity
```

---

## Dynamic Admission Control (Webhooks)

### Mutating Admission Webhook

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: demo-mutating-webhook
webhooks:
- name: mutate.example.com
  clientConfig:
    service:
      name: webhook-service
      namespace: webhook-system
      path: "/mutate"
    caBundle: LS0tLS1CRUdJTi...  # Base64 encoded CA cert
  rules:
  - operations: ["CREATE", "UPDATE"]
    apiGroups: [""]
    apiVersions: ["v1"]
    resources: ["pods"]
  admissionReviewVersions: ["v1", "v1beta1"]
  sideEffects: None
  timeoutSeconds: 10
  failurePolicy: Fail  # or Ignore
  namespaceSelector:
    matchLabels:
      webhook: enabled
```

**Parameters**:
- `clientConfig`: Webhook service location
- `rules`: When to invoke webhook (operations, resources)
- `failurePolicy`: What to do if webhook fails (Fail/Ignore)
- `timeoutSeconds`: Timeout for webhook call
- `namespaceSelector`: Only apply to specific namespaces
- `objectSelector`: Only apply to specific objects

### Validating Admission Webhook

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: demo-validating-webhook
webhooks:
- name: validate.example.com
  clientConfig:
    service:
      name: webhook-service
      namespace: webhook-system
      path: "/validate"
    caBundle: LS0tLS1CRUdJTi...
  rules:
  - operations: ["CREATE", "UPDATE"]
    apiGroups: ["apps"]
    apiVersions: ["v1"]
    resources: ["deployments"]
  admissionReviewVersions: ["v1"]
  sideEffects: None
  timeoutSeconds: 5
  failurePolicy: Fail
```

### Webhook Server Example (Simplified)

```go
// Webhook server handling admission review
func mutatePods(w http.ResponseWriter, r *http.Request) {
    // 1. Receive AdmissionReview
    var admissionReview admissionv1.AdmissionReview
    json.NewDecoder(r.Body).Decode(&admissionReview)
    
    // 2. Extract Pod
    pod := corev1.Pod{}
    json.Unmarshal(admissionReview.Request.Object.Raw, &pod)
    
    // 3. Mutate Pod (e.g., add label)
    if pod.Labels == nil {
        pod.Labels = make(map[string]string)
    }
    pod.Labels["mutated"] = "true"
    
    // 4. Create JSON patch
    patch := []map[string]interface{}{
        {
            "op": "add",
            "path": "/metadata/labels/mutated",
            "value": "true",
        },
    }
    patchBytes, _ := json.Marshal(patch)
    
    // 5. Return AdmissionResponse
    response := &admissionv1.AdmissionResponse{
        UID: admissionReview.Request.UID,
        Allowed: true,
        Patch: patchBytes,
        PatchType: func() *admissionv1.PatchType {
            pt := admissionv1.PatchTypeJSONPatch
            return &pt
        }(),
    }
    
    // 6. Send response
    admissionReview.Response = response
    json.NewEncoder(w).Encode(admissionReview)
}
```

---

## Common Use Cases

### Use Case 1: Inject Sidecar Container

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: sidecar-injector
webhooks:
- name: sidecar.example.com
  clientConfig:
    service:
      name: sidecar-injector
      namespace: default
      path: "/inject-sidecar"
  rules:
  - operations: ["CREATE"]
    apiGroups: [""]
    apiVersions: ["v1"]
    resources: ["pods"]
  namespaceSelector:
    matchLabels:
      sidecar-injection: enabled
```

**Result**: Automatically adds logging/monitoring sidecar to Pods

### Use Case 2: Enforce Image Registry

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: image-registry-validator
webhooks:
- name: validate-registry.example.com
  clientConfig:
    service:
      name: registry-validator
      namespace: policy-system
      path: "/validate-image"
  rules:
  - operations: ["CREATE", "UPDATE"]
    apiGroups: ["", "apps"]
    apiVersions: ["v1"]
    resources: ["pods", "deployments"]
```

**Webhook Logic**: Reject images not from approved registry (e.g., only allow `myregistry.io/*`)

### Use Case 3: Enforce Resource Limits

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: resource-limit-validator
webhooks:
- name: validate-resources.example.com
  clientConfig:
    service:
      name: resource-validator
      namespace: policy-system
      path: "/validate-resources"
  rules:
  - operations: ["CREATE", "UPDATE"]
    apiGroups: [""]
    apiVersions: ["v1"]
    resources: ["pods"]
```

**Webhook Logic**: Reject Pods without resource requests/limits

### Use Case 4: Label Enforcement

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: required-labels-validator
webhooks:
- name: validate-labels.example.com
  clientConfig:
    service:
      name: label-validator
      namespace: policy-system
      path: "/validate-labels"
  rules:
  - operations: ["CREATE"]
    apiGroups: [""]
    apiVersions: ["v1"]
    resources: ["namespaces", "pods", "services"]
```

**Webhook Logic**: Require specific labels (e.g., `team`, `environment`, `cost-center`)

### Use Case 5: Service Mesh Injection (Istio)

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: istio-sidecar-injector
webhooks:
- name: sidecar-injector.istio.io
  clientConfig:
    service:
      name: istiod
      namespace: istio-system
      path: "/inject"
    caBundle: ...
  rules:
  - operations: ["CREATE"]
    apiGroups: [""]
    apiVersions: ["v1"]
    resources: ["pods"]
  namespaceSelector:
    matchLabels:
      istio-injection: enabled
```

**Result**: Injects Envoy sidecar proxy into Pods

---

## All Built-in Admission Controllers

### Complete List

| Name | Type | Purpose | Recommended |
|------|------|---------|-------------|
| `AlwaysAdmit` | Validating | Always allows (deprecated) | No |
| `AlwaysDeny` | Validating | Always denies (testing) | No |
| `AlwaysPullImages` | Mutating | Forces imagePullPolicy to Always | Optional |
| `CertificateApproval` | Validating | Approves certificate signing requests | Yes |
| `CertificateSigning` | Validating | Signs certificates | Yes |
| `CertificateSubjectRestriction` | Validating | Restricts certificate subjects | Optional |
| `DefaultIngressClass` | Mutating | Sets default IngressClass | Yes |
| `DefaultStorageClass` | Mutating | Sets default StorageClass | Yes |
| `DefaultTolerationSeconds` | Mutating | Sets default toleration seconds | Optional |
| `DenyServiceExternalIPs` | Validating | Denies external IPs on Services | Optional |
| `EventRateLimit` | Validating | Rate limits event creation | Optional |
| `ExtendedResourceToleration` | Mutating | Adds tolerations for extended resources | Optional |
| `ImagePolicyWebhook` | Validating | External image policy webhook | Optional |
| `LimitPodHardAntiAffinityTopology` | Validating | Restricts anti-affinity topology | Optional |
| `LimitRanger` | Mutating+Validating | Enforces LimitRange | **Yes** |
| `MutatingAdmissionWebhook` | Mutating | External mutation webhooks | **Yes** |
| `NamespaceAutoProvision` | Mutating | Auto-creates namespaces | No |
| `NamespaceExists` | Validating | Checks namespace exists (deprecated) | No |
| `NamespaceLifecycle` | Validating | Namespace lifecycle checks | **Yes** |
| `NodeRestriction` | Validating | Restricts kubelet permissions | **Yes** |
| `OwnerReferencesPermissionEnforcement` | Validating | Enforces owner reference permissions | Yes |
| `PersistentVolumeClaimResize` | Validating | Validates PVC resize | Yes |
| `PodNodeSelector` | Mutating | Adds node selectors to Pods | Optional |
| `PodSecurity` | Validating | Pod Security Standards | **Yes** |
| `PodSecurityPolicy` | Validating | PSP enforcement (deprecated) | No |
| `PodTolerationRestriction` | Mutating | Restricts Pod tolerations | Optional |
| `Priority` | Mutating | Sets Pod priority from PriorityClass | Yes |
| `ResourceQuota` | Validating | Enforces ResourceQuota | **Yes** |
| `RuntimeClass` | Validating | Validates RuntimeClass | Yes |
| `SecurityContextDeny` | Validating | Denies privileged security contexts | Optional |
| `ServiceAccount` | Mutating | Auto-sets ServiceAccount | **Yes** |
| `StorageObjectInUseProtection` | Validating | Protects in-use PVs/PVCs | Yes |
| `TaintNodesByCondition` | Mutating | Taints nodes by conditions | Yes |
| `ValidatingAdmissionWebhook` | Validating | External validation webhooks | **Yes** |

---

## Practical Examples

### Example 1: LimitRanger in Action

```bash
# Create namespace
kubectl create namespace demo

# Create LimitRange
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: LimitRange
metadata:
  name: demo-limits
  namespace: demo
spec:
  limits:
  - max:
      cpu: "2"
      memory: 2Gi
    min:
      cpu: "100m"
      memory: 128Mi
    default:
      cpu: "500m"
      memory: 512Mi
    defaultRequest:
      cpu: "250m"
      memory: 256Mi
    type: Container
EOF

# Create Pod without resource specs
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: demo-pod
  namespace: demo
spec:
  containers:
  - name: nginx
    image: nginx
EOF

# Check Pod - defaults were added by LimitRanger
kubectl get pod demo-pod -n demo -o yaml | grep -A 10 resources

# Output shows defaults applied:
# resources:
#   limits:
#     cpu: 500m
#     memory: 512Mi
#   requests:
#     cpu: 250m
#     memory: 256Mi
```

### Example 2: ResourceQuota Enforcement

```bash
# Create ResourceQuota
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ResourceQuota
metadata:
  name: demo-quota
  namespace: demo
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 4Gi
    limits.cpu: "4"
    limits.memory: 8Gi
    pods: "5"
EOF

# Check quota
kubectl get resourcequota -n demo
kubectl describe resourcequota demo-quota -n demo

# Try to exceed quota
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: large-pod
  namespace: demo
spec:
  containers:
  - name: nginx
    image: nginx
    resources:
      requests:
        cpu: "3"      # Exceeds quota!
        memory: 6Gi
EOF

# Error: exceeded quota: demo-quota, requested: requests.cpu=3, used: requests.cpu=0, limited: requests.cpu=2
```

### Example 3: Pod Security Admission

```bash
# Create restricted namespace
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: restricted-ns
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
EOF

# Try to create privileged Pod - REJECTED
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: privileged-pod
  namespace: restricted-ns
spec:
  containers:
  - name: nginx
    image: nginx
    securityContext:
      privileged: true
EOF

# Error: pods "privileged-pod" is forbidden: violates PodSecurity "restricted:latest": privileged

# Create compliant Pod - ALLOWED
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
  namespace: restricted-ns
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: nginx
    image: nginx
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop:
        - ALL
EOF
```

### Example 4: Simple Validating Webhook

```yaml
# Webhook that requires all Pods to have "team" label
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: require-team-label
webhooks:
- name: require-team-label.example.com
  clientConfig:
    url: https://webhook.example.com/validate
    caBundle: LS0tLS1...
  rules:
  - operations: ["CREATE"]
    apiGroups: [""]
    apiVersions: ["v1"]
    resources: ["pods"]
  admissionReviewVersions: ["v1"]
  sideEffects: None
  failurePolicy: Fail

---
# Pod without "team" label - REJECTED
apiVersion: v1
kind: Pod
metadata:
  name: no-label-pod
spec:
  containers:
  - name: nginx
    image: nginx
# Error: Pod must have 'team' label

---
# Pod with "team" label - ALLOWED
apiVersion: v1
kind: Pod
metadata:
  name: labeled-pod
  labels:
    team: platform
spec:
  containers:
  - name: nginx
    image: nginx
```

---

## Troubleshooting

### Admission Controller Blocking Requests

```bash
# Check if admission controller is enabled
kubectl get pod -n kube-system kube-apiserver-master -o yaml | grep admission

# Check API server logs
kubectl logs -n kube-system kube-apiserver-master | grep admission

# Disable specific controller (if needed)
# Edit /etc/kubernetes/manifests/kube-apiserver.yaml
# Add: --disable-admission-plugins=ControllerName
```

### Webhook Timeout

```bash
# Check webhook configuration
kubectl get validatingwebhookconfigurations
kubectl get mutatingwebhookconfigurations

# Describe webhook
kubectl describe validatingwebhookconfiguration <name>

# Check timeout setting
# timeoutSeconds: 10  # Increase if needed

# Check webhook service
kubectl get svc -n <webhook-namespace>

# Test webhook endpoint
kubectl run test --image=curlimages/curl --rm -it -- curl -k https://webhook-service.namespace.svc/validate
```

### Webhook Failures

```bash
# Check failurePolicy
kubectl get validatingwebhookconfiguration <name> -o yaml | grep failurePolicy

# Options:
# - Fail: Reject request if webhook fails
# - Ignore: Allow request if webhook fails

# Change to Ignore for troubleshooting
kubectl patch validatingwebhookconfiguration <name> \
  --type='json' -p='[{"op": "replace", "path": "/webhooks/0/failurePolicy", "value":"Ignore"}]'
```

### Resource Quota Issues

```bash
# Check current quota usage
kubectl describe resourcequota -n <namespace>

# Output shows:
# Name:           compute-quota
# Resource        Used   Hard
# --------        ----   ----
# limits.cpu      2      4
# limits.memory   4Gi    8Gi
# pods            3      10

# Delete unused resources
kubectl delete pod <unused-pod> -n <namespace>
```

### LimitRange Rejections

```bash
# Check LimitRange
kubectl get limitrange -n <namespace>
kubectl describe limitrange <name> -n <namespace>

# Adjust Pod resources to fit within limits
# Or modify LimitRange
kubectl edit limitrange <name> -n <namespace>
```

---

## Best Practices

1. **Enable recommended controllers**: At minimum enable `NodeRestriction`, `NamespaceLifecycle`, `LimitRanger`, `ServiceAccount`, `ResourceQuota`
2. **Use PodSecurity**: Replace deprecated PodSecurityPolicy with PodSecurity admission
3. **Set failurePolicy carefully**: Use `Fail` for security webhooks, consider `Ignore` for non-critical
4. **Webhook timeouts**: Keep timeouts short (5-10s) to avoid API slowdown
5. **Namespace selectors**: Use selectors to limit webhook scope
6. **Monitor webhook latency**: Track webhook response times
7. **Test webhooks**: Thoroughly test before production deployment
8. **Backup plans**: Have plan for webhook failures
9. **Use LimitRange**: Set sensible defaults for resource requests/limits
10. **Audit mode first**: Use audit mode for new policies before enforcement

---

## Exam Tips

1. **Order matters**: Mutating runs before Validating
2. **Cannot be changed at runtime**: Must edit kube-apiserver manifest
3. **Comma-separated**: Multiple controllers in comma-separated list
4. **Default enabled**: Most critical controllers enabled by default
5. **Webhook configurations**: Know MutatingWebhookConfiguration vs ValidatingWebhookConfiguration
6. **LimitRanger**: Sets defaults AND validates
7. **ResourceQuota**: Only validates (doesn't set defaults)
8. **NamespaceLifecycle**: Prevents deletion of system namespaces
9. **ServiceAccount**: Automatically adds ServiceAccount to Pods
10. **PodSecurity**: Replacement for deprecated PodSecurityPolicy

---

## Quick Commands Reference

```bash
# View enabled admission controllers
kubectl get pod -n kube-system kube-apiserver-master -o yaml | grep enable-admission-plugins

# Check disabled controllers
kubectl get pod -n kube-system kube-apiserver-master -o yaml | grep disable-admission-plugins

# List webhook configurations
kubectl get validatingwebhookconfigurations
kubectl get mutatingwebhookconfigurations

# Describe webhook
kubectl describe validatingwebhookconfiguration <name>
kubectl describe mutatingwebhookconfiguration <name>

# Check LimitRange
kubectl get limitrange -n <namespace>
kubectl describe limitrange <name> -n <namespace>

# Check ResourceQuota
kubectl get resourcequota -n <namespace>
kubectl describe resourcequota <name> -n <namespace>

# View API server logs
kubectl logs -n kube-system kube-apiserver-master | grep admission

# Edit kube-apiserver (static pod)
sudo vi /etc/kubernetes/manifests/kube-apiserver.yaml

# Delete webhook configuration
kubectl delete validatingwebhookconfiguration <name>
kubectl delete mutatingwebhookconfiguration <name>
```

---

## Complete Example: Production Setup

```bash
# Step 1: Enable admission controllers in kube-apiserver
sudo vi /etc/kubernetes/manifests/kube-apiserver.yaml

# Add/modify:
# --enable-admission-plugins=NodeRestriction,NamespaceLifecycle,LimitRanger,ServiceAccount,DefaultStorageClass,ResourceQuota,MutatingAdmissionWebhook,ValidatingAdmissionWebhook,PodSecurity

# Step 2: Create namespace with Pod Security
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
EOF

# Step 3: Set LimitRange
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: LimitRange
metadata:
  name: prod-limits
  namespace: production
spec:
  limits:
  - max:
      cpu: "4"
      memory: 8Gi
    min:
      cpu: "100m"
      memory: 128Mi
    default:
      cpu: "500m"
      memory: 512Mi
    defaultRequest:
      cpu: "250m"
      memory: 256Mi
    type: Container
  - max:
      storage: 50Gi
    min:
      storage: 1Gi
    type: PersistentVolumeClaim
EOF

# Step 4: Set ResourceQuota
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ResourceQuota
metadata:
  name: prod-quota
  namespace: production
spec:
  hard:
    requests.cpu: "50"
    requests.memory: 100Gi
    limits.cpu: "100"
    limits.memory: 200Gi
    pods: "50"
    services: "20"
    persistentvolumeclaims: "10"
  scopeSelector:
    matchExpressions:
    - operator: In
      scopeName: PriorityClass
      values: ["high", "medium"]
EOF

# Step 5: Deploy validating webhook for image policy
cat <<EOF | kubectl apply -f -
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: image-policy
webhooks:
- name: image-policy.example.com
  clientConfig:
    url: https://image-validator.example.com/validate
    caBundle: $(cat ca.crt | base64 | tr -d '\n')
  rules:
  - operations: ["CREATE", "UPDATE"]
    apiGroups: ["", "apps"]
    apiVersions: ["v1"]
    resources: ["pods", "deployments", "daemonsets", "statefulsets"]
  admissionReviewVersions: ["v1"]
  sideEffects: None
  timeoutSeconds: 5
  failurePolicy: Fail
  namespaceSelector:
    matchLabels:
      image-policy: enforced
EOF

# Step 6: Test deployment
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: production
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
        # LimitRanger adds resource requests/limits automatically
        # ServiceAccount controller adds serviceAccountName automatically
        # PodSecurity validates security context
EOF

# Step 7: Verify
kubectl get deployment web-app -n production
kubectl describe quota prod-quota -n production
kubectl describe limitrange prod-limits -n production
```

---

## Related Topics

- [kube_apiserver.md](kube_apiserver.md) – API Server authentication and authorization
- [resource_requirements.md](resource_requirements.md) – Resource requests, limits, and QoS
- RBAC – Role-Based Access Control
- Pod Security Standards – Security policies for Pods
- Network Policies – Network-level admission control

[← Back to CKA Notes](../README.md)
