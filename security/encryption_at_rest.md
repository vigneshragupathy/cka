# Encryption at Rest (EncryptionConfiguration)

[← Back to CKA Notes](../README.md)

## Overview

Encryption at rest protects sensitive data stored in etcd by encrypting it before writing to disk. By default, Kubernetes stores all resources (including Secrets) in etcd as **plain text**. EncryptionConfiguration enables encryption of sensitive resources using various encryption providers.

## Why Encryption at Rest?

- **Protect Secrets**: Encrypt passwords, tokens, and certificates in etcd
- **Compliance requirements**: Meet security and regulatory standards
- **Defense in depth**: Protect data even if etcd backup is compromised
- **Selective encryption**: Encrypt only sensitive resources to minimize overhead
- **Multiple providers**: Support for different encryption mechanisms

**Important**: Without encryption at rest, Secrets are only base64 encoded in etcd, which is NOT secure.

---

## How It Works

1. **API Server processes request**: User creates a Secret via kubectl
2. **Encryption occurs**: API Server encrypts data using EncryptionConfiguration
3. **Store in etcd**: Encrypted data is written to etcd
4. **Decryption on read**: API Server decrypts data when reading from etcd
5. **Return to user**: Decrypted data is returned to authorized users

```
┌──────────┐                 ┌────────────┐                 ┌──────┐
│  kubectl │────Create────>  │ API Server │────Encrypt────> │ etcd │
│          │    Secret       │            │   (AES-CBC)     │      │
└──────────┘                 └────────────┘                 └──────┘
                                   │
                                   │ Read & Decrypt
                                   ▼
                             ┌────────────┐
                             │   Secret   │
                             │ (plaintext)│
                             └────────────┘
```

---

## Encryption Providers

Kubernetes supports multiple encryption providers (listed in order of strongest to weakest):

| Provider | Description | Use Case | Performance |
|----------|-------------|----------|-------------|
| `aescbc` | AES-CBC with PKCS#7 padding | Production (most common) | Good |
| `aesgcm` | AES-GCM with random nonce | Production (stronger) | Good |
| `secretbox` | XSalsa20 and Poly1305 | High security | Good |
| `kms` | Envelope encryption with external KMS | Enterprise (AWS KMS, Azure Key Vault) | Variable |
| `identity` | No encryption (plain text) | Default or testing | Fastest |

**Recommendation**: Use `aescbc` for most production environments, or `kms` for enterprise deployments.

---

## EncryptionConfiguration File Structure

The EncryptionConfiguration file defines how resources are encrypted:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets                    # Resource types to encrypt
    providers:
      - aescbc:                    # Primary encryption provider
          keys:
            - name: key1           # Key name
              secret: <base64-encoded-32-byte-key>
      - identity: {}               # Fallback (read unencrypted data)
```

### Key Components

1. **resources**: List of resource types to encrypt
   - `secrets` - Kubernetes Secrets
   - `configmaps` - ConfigMaps (if needed)
   - Custom resources

2. **providers**: Ordered list of encryption providers
   - **First provider**: Used for writing (encryption)
   - **Subsequent providers**: Used for reading (decryption fallback)
   - **identity**: Must be last to read unencrypted existing data

---

## Setting Up Encryption at Rest

### Step 1: Generate Encryption Key

```bash
# Generate a 32-byte random key and base64 encode it
head -c 32 /dev/urandom | base64

# Output example:
# k8sEncryptionKey1234567890ABCDEF1234567890ABCD==
```

### Step 2: Create EncryptionConfiguration File

```bash
# Create encryption config file on master node
cat <<EOF | sudo tee /etc/kubernetes/enc/enc.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: k8sEncryptionKey1234567890ABCDEF1234567890ABCD==
      - identity: {}
EOF

# Set appropriate permissions
sudo chmod 600 /etc/kubernetes/enc/enc.yaml
sudo chown root:root /etc/kubernetes/enc/enc.yaml
```

### Step 3: Configure kube-apiserver

#### For kubeadm Clusters

Edit the API Server manifest:

```bash
sudo vi /etc/kubernetes/manifests/kube-apiserver.yaml
```

Add the encryption configuration flag:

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
    - --encryption-provider-config=/etc/kubernetes/enc/enc.yaml  # Add this line
    # ... other flags ...
    volumeMounts:
    - name: enc                           # Add this mount
      mountPath: /etc/kubernetes/enc
      readOnly: true
    # ... other mounts ...
  volumes:
  - name: enc                             # Add this volume
    hostPath:
      path: /etc/kubernetes/enc
      type: DirectoryOrCreate
  # ... other volumes ...
```

The API Server will automatically restart when the manifest is updated.

#### Verify API Server is Running

```bash
# Wait for API Server to restart
kubectl get pods -n kube-system | grep kube-apiserver

# Check API Server logs
sudo crictl logs <apiserver-container-id>

# If issues, check for errors
sudo journalctl -u kubelet -f
```

### Step 4: Encrypt Existing Secrets

New Secrets are encrypted automatically, but existing Secrets must be rewritten:

```bash
# Encrypt all existing Secrets in all namespaces
kubectl get secrets --all-namespaces -o json | \
  kubectl replace -f -

# Verify encryption worked (check etcd directly)
# This requires etcdctl and etcd certificates
```

---

## Verifying Encryption

### Method 1: Check etcd Directly

```bash
# Get etcd pod name
ETCD_POD=$(kubectl get pods -n kube-system -l component=etcd -o jsonpath='{.items[0].metadata.name}')

# Create a test Secret
kubectl create secret generic test-secret \
  --from-literal=username=admin \
  --from-literal=password=secret123

# Read raw data from etcd
kubectl exec -n kube-system $ETCD_POD -- sh -c \
  "ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/test-secret" | hexdump -C

# If encrypted: You should see "k8s:enc:aescbc:v1:key1:" prefix
# If NOT encrypted: You'll see plain text "admin" and "secret123"
```

**Encrypted output example**:
```
00000000  2f 72 65 67 69 73 74 72  79 2f 73 65 63 72 65 74  |/registry/secret|
00000010  73 2f 64 65 66 61 75 6c  74 2f 74 65 73 74 2d 73  |s/default/test-s|
00000020  65 63 72 65 74 0a 6b 38  73 3a 65 6e 63 3a 61 65  |ecret.k8s:enc:ae|
00000030  73 63 62 63 3a 76 31 3a  6b 65 79 31 3a           |scbc:v1:key1:...|
```

**Unencrypted output example**:
```
You would see "admin" and "secret123" in plain text
```

### Method 2: Using etcdctl (Simpler)

```bash
# Set etcd environment variables
export ETCDCTL_API=3
export ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt
export ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt
export ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key
export ETCDCTL_ENDPOINTS=https://127.0.0.1:2379

# Check if Secret is encrypted
sudo etcdctl get /registry/secrets/default/test-secret

# Look for "k8s:enc:aescbc:v1:" at the beginning
```

---

## Multiple Encryption Keys (Key Rotation)

### Why Rotate Keys?

- **Security best practice**: Regular key rotation limits exposure
- **Compliance**: Many standards require periodic key rotation
- **Compromised keys**: Replace potentially compromised keys

### Key Rotation Process

#### Step 1: Add New Key as Primary

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key2                    # New key (primary for writes)
              secret: <new-base64-key>
            - name: key1                    # Old key (for reading)
              secret: <old-base64-key>
      - identity: {}
```

**Order matters**: First key is used for encryption, all keys can decrypt.

#### Step 2: Update kube-apiserver Configuration

```bash
# Update encryption config file
sudo vi /etc/kubernetes/enc/enc.yaml

# API Server will automatically restart (kubeadm) or restart manually
```

#### Step 3: Re-encrypt All Secrets

```bash
# Force re-encryption of all Secrets with new key
kubectl get secrets --all-namespaces -o json | kubectl replace -f -
```

#### Step 4: Remove Old Key

After all Secrets are re-encrypted:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key2              # Only new key remains
              secret: <new-base64-key>
      - identity: {}
```

---

## Encrypting Multiple Resource Types

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  # Encrypt Secrets
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: secret-key1
              secret: <base64-key-for-secrets>
      - identity: {}
  
  # Encrypt ConfigMaps
  - resources:
      - configmaps
    providers:
      - aescbc:
          keys:
            - name: configmap-key1
              secret: <base64-key-for-configmaps>
      - identity: {}
  
  # Encrypt Custom Resources
  - resources:
      - customresource.example.com
    providers:
      - aescbc:
          keys:
            - name: cr-key1
              secret: <base64-key-for-custom-resources>
      - identity: {}
```

```bash
# Re-encrypt all specified resources
kubectl get secrets --all-namespaces -o json | kubectl replace -f -
kubectl get configmaps --all-namespaces -o json | kubectl replace -f -
```

---

## Using KMS Provider (External Key Management)

### KMS Provider Architecture

```
┌────────────┐          ┌────────────┐          ┌──────────┐
│ API Server │─Encrypt─>│ KMS Plugin │─Encrypt─>│ External │
│            │          │  (Socket)  │          │   KMS    │
│            │<─DEK────<│            │<─DEK────<│(AWS/Azure│
└────────────┘          └────────────┘          └──────────┘
       │
       │ Encrypt data with DEK
       ▼
   ┌──────┐
   │ etcd │  (Stores encrypted DEK + encrypted data)
   └──────┘
```

**Envelope Encryption**:
1. KMS generates Data Encryption Key (DEK)
2. KMS encrypts DEK with master key
3. API Server encrypts data with DEK
4. Both encrypted DEK and encrypted data stored in etcd

### KMS Configuration Example (AWS KMS)

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - kms:
          name: aws-kms-plugin
          endpoint: unix:///var/run/kmsplugin/socket.sock
          cachesize: 100        # Number of DEKs to cache
          timeout: 3s           # Timeout for KMS operations
      - identity: {}
```

### Popular KMS Providers

- **AWS KMS**: Use AWS Key Management Service
- **Azure Key Vault**: Use Azure Key Vault
- **Google Cloud KMS**: Use GCP Key Management
- **HashiCorp Vault**: Use Vault Transit Secrets Engine

---

## Practical Examples

### Example 1: Basic Setup with aescbc

```bash
# Step 1: Generate key
KEY=$(head -c 32 /dev/urandom | base64)
echo "Generated key: $KEY"

# Step 2: Create encryption config
sudo mkdir -p /etc/kubernetes/enc
cat <<EOF | sudo tee /etc/kubernetes/enc/enc.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: $KEY
      - identity: {}
EOF

sudo chmod 600 /etc/kubernetes/enc/enc.yaml

# Step 3: Update kube-apiserver manifest
sudo vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Add: --encryption-provider-config=/etc/kubernetes/enc/enc.yaml
# Add volume and volumeMount

# Step 4: Wait for API Server restart
sleep 30
kubectl get nodes

# Step 5: Create test Secret
kubectl create secret generic encrypted-secret \
  --from-literal=password=supersecret

# Step 6: Verify encryption
ETCD_POD=$(kubectl get pods -n kube-system -l component=etcd -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n kube-system $ETCD_POD -- sh -c \
  "ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/encrypted-secret" | grep "k8s:enc:aescbc"

# Should see: k8s:enc:aescbc:v1:key1
```

### Example 2: Key Rotation

```bash
# Generate new key
NEW_KEY=$(head -c 32 /dev/urandom | base64)

# Update encryption config with both keys
cat <<EOF | sudo tee /etc/kubernetes/enc/enc.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key2
              secret: $NEW_KEY
            - name: key1
              secret: $OLD_KEY
      - identity: {}
EOF

# Wait for API Server restart
sleep 30

# Re-encrypt all Secrets
kubectl get secrets --all-namespaces -o json | kubectl replace -f -

# Verify new key is used
kubectl create secret generic test-new-key --from-literal=data=test
ETCD_POD=$(kubectl get pods -n kube-system -l component=etcd -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n kube-system $ETCD_POD -- sh -c \
  "ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/test-new-key" | grep "k8s:enc:aescbc:v1:key2"

# Should see: k8s:enc:aescbc:v1:key2 (new key)
```

### Example 3: Disabling Encryption

```yaml
# Update encryption config to use identity only
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - identity: {}           # No encryption
      - aescbc:                # Can still decrypt old data
          keys:
            - name: key1
              secret: <old-key>
```

```bash
# Re-write all Secrets as unencrypted
kubectl get secrets --all-namespaces -o json | kubectl replace -f -

# Verify Secrets are no longer encrypted in etcd
```

---

## Troubleshooting

### Problem: API Server Won't Start

```bash
# Check API Server logs
sudo crictl ps -a | grep kube-apiserver
sudo crictl logs <container-id>

# Common issues:
# 1. Invalid encryption config syntax
# 2. Wrong file path in --encryption-provider-config
# 3. Permission issues on encryption config file
# 4. Invalid base64 key

# Verify encryption config syntax
kubectl --kubeconfig=/etc/kubernetes/admin.conf \
  get --raw /api/v1/namespaces/default

# If API Server won't start, temporarily remove encryption flag
sudo vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Comment out: --encryption-provider-config line
```

### Problem: "Unable to Decrypt Data"

```bash
# Cause: Encryption key changed but Secrets not re-encrypted

# Solution: Add old key to providers list
# Edit encryption config to include both old and new keys
sudo vi /etc/kubernetes/enc/enc.yaml
```

```yaml
providers:
  - aescbc:
      keys:
        - name: new-key
          secret: <new-key>
        - name: old-key        # Add old key
          secret: <old-key>
  - identity: {}
```

### Problem: Secrets Still Unencrypted

```bash
# Check if encryption config is loaded
kubectl get --raw /api/v1/namespaces/default

# Verify API Server has encryption flag
kubectl get pod -n kube-system kube-apiserver-<node> -o yaml | grep encryption

# Re-encrypt existing Secrets
kubectl get secrets --all-namespaces -o json | kubectl replace -f -
```

### Problem: Performance Issues

```bash
# Encryption adds overhead
# Monitor API Server performance
kubectl top pod -n kube-system kube-apiserver-<node>

# Solutions:
# 1. Use faster encryption (aescbc is good balance)
# 2. Only encrypt sensitive resources (Secrets)
# 3. Consider KMS with caching
```

---

## Best Practices

1. **Always use encryption in production**: Protect Secrets and sensitive data
2. **Use strong encryption**: Prefer `aescbc`, `aesgcm`, or `kms`
3. **Keep identity provider last**: Allows reading unencrypted data during migration
4. **Secure encryption config file**: Set permissions to 600, owner root
5. **Rotate keys regularly**: Implement key rotation policy (quarterly/annually)
6. **Backup encryption keys securely**: Store keys in secure vault (not in cluster)
7. **Test encryption**: Verify encryption before production deployment
8. **Encrypt only what's needed**: Balance security and performance
9. **Use KMS for enterprise**: Leverage external key management for better security
10. **Re-encrypt after key changes**: Always re-write Secrets after key rotation

---

## Security Considerations

1. **Encryption config file protection**:
   ```bash
   sudo chmod 600 /etc/kubernetes/enc/enc.yaml
   sudo chown root:root /etc/kubernetes/enc/enc.yaml
   ```

2. **Key backup**:
   - Store encryption keys securely (e.g., HashiCorp Vault)
   - Never commit keys to version control
   - Use separate keys per cluster

3. **Access control**:
   - Limit access to etcd
   - Use RBAC to restrict Secret access
   - Audit Secret access with audit logs

4. **Defense in depth**:
   - Encryption at rest (etcd)
   - Encryption in transit (TLS)
   - Network policies
   - Pod security policies

---

## Exam Tips

1. **Encryption config location**: `/etc/kubernetes/enc/enc.yaml` (common location)
2. **API Server flag**: `--encryption-provider-config=/path/to/enc.yaml`
3. **Generate key**: `head -c 32 /dev/urandom | base64`
4. **Provider order**: First provider encrypts, others decrypt
5. **Identity provider**: Must be last to read unencrypted data
6. **Re-encrypt Secrets**: `kubectl get secrets -A -o json | kubectl replace -f -`
7. **Verify encryption**: Check etcd for `k8s:enc:aescbc:v1:` prefix
8. **Volume mount**: Add encryption config as volume in API Server manifest
9. **Key rotation**: Add new key first, re-encrypt, remove old key
10. **Common provider**: `aescbc` is most commonly used in production

---

## Quick Commands Reference

```bash
# Generate encryption key
head -c 32 /dev/urandom | base64

# Create encryption config directory
sudo mkdir -p /etc/kubernetes/enc
sudo chmod 700 /etc/kubernetes/enc

# Edit kube-apiserver manifest
sudo vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Add: --encryption-provider-config=/etc/kubernetes/enc/enc.yaml

# Re-encrypt all Secrets
kubectl get secrets --all-namespaces -o json | kubectl replace -f -

# Check if Secret is encrypted (etcdctl)
sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/<secret-name>

# Look for: k8s:enc:aescbc:v1:key1

# Check API Server logs
sudo crictl logs $(sudo crictl ps | grep kube-apiserver | awk '{print $1}')
```

---

## Complete Example: Full Setup

```bash
# ============================================
# Complete Encryption at Rest Setup
# ============================================

# Step 1: Generate encryption key
echo "Generating encryption key..."
ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)
echo "Key: $ENCRYPTION_KEY"
echo "Save this key securely!"

# Step 2: Create encryption configuration
echo "Creating encryption configuration..."
sudo mkdir -p /etc/kubernetes/enc

cat <<EOF | sudo tee /etc/kubernetes/enc/enc.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: $ENCRYPTION_KEY
      - identity: {}
EOF

# Set secure permissions
sudo chmod 600 /etc/kubernetes/enc/enc.yaml
sudo chown root:root /etc/kubernetes/enc/enc.yaml

# Step 3: Backup current API Server manifest
echo "Backing up API Server manifest..."
sudo cp /etc/kubernetes/manifests/kube-apiserver.yaml \
        /etc/kubernetes/kube-apiserver.yaml.backup

# Step 4: Update API Server manifest
echo "Updating API Server manifest..."
# Note: You need to manually edit the manifest to add:
# - --encryption-provider-config=/etc/kubernetes/enc/enc.yaml
# - Volume mount for /etc/kubernetes/enc

cat <<EOF

Manual steps required:
1. Edit: sudo vi /etc/kubernetes/manifests/kube-apiserver.yaml
2. Add flag: --encryption-provider-config=/etc/kubernetes/enc/enc.yaml
3. Add volume mount:
   volumeMounts:
   - name: enc
     mountPath: /etc/kubernetes/enc
     readOnly: true
4. Add volume:
   volumes:
   - name: enc
     hostPath:
       path: /etc/kubernetes/enc
       type: DirectoryOrCreate

EOF

read -p "Press enter when API Server manifest is updated..."

# Step 5: Wait for API Server to restart
echo "Waiting for API Server to restart..."
sleep 30

# Step 6: Verify API Server is running
echo "Verifying API Server..."
kubectl get nodes

# Step 7: Create test Secret
echo "Creating test Secret..."
kubectl create secret generic encryption-test \
  --from-literal=username=admin \
  --from-literal=password=secretpass

# Step 8: Verify encryption
echo "Verifying encryption in etcd..."
ETCD_POD=$(kubectl get pods -n kube-system -l component=etcd -o jsonpath='{.items[0].metadata.name}')

kubectl exec -n kube-system $ETCD_POD -- sh -c \
  "ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/encryption-test" | head -20

echo ""
echo "Look for: k8s:enc:aescbc:v1:key1"
echo ""

# Step 9: Re-encrypt all existing Secrets
echo "Re-encrypting all existing Secrets..."
kubectl get secrets --all-namespaces -o json | kubectl replace -f -

echo ""
echo "✅ Encryption at rest setup complete!"
echo ""
echo "IMPORTANT: Save the encryption key securely:"
echo "$ENCRYPTION_KEY"
echo ""
```

---

## Related Topics

- [env_configmaps_secrets.md](env_configmaps_secrets.md) – ConfigMaps and Secrets
- [etcd.md](etcd.md) – etcd key-value store
- [kube_apiserver.md](kube_apiserver.md) – API Server configuration
- RBAC – Access control for Secrets
- Audit Logs – Track Secret access

[← Back to CKA Notes](../README.md)
