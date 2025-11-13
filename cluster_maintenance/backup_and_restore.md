# Kubernetes Backup and Restore

[← Back to CKA Notes](../README.md)

## Overview

Backup and restore are critical for disaster recovery, cluster migration, and data protection in Kubernetes. The primary focus is on backing up the cluster state stored in etcd, but also includes backing up application data, persistent volumes, and cluster configuration.

## Why Backup and Restore Matter?

- **Disaster recovery**: Recover from cluster failures
- **Data protection**: Prevent data loss from human errors
- **Cluster migration**: Move workloads between clusters
- **Testing and validation**: Create test environments from production
- **Compliance**: Meet regulatory requirements for data retention
- **Version upgrades**: Rollback capability during upgrades
- **Security incidents**: Restore to known good state after breaches

---

## What to Backup?

### 1. **etcd Data** (Most Critical)

etcd stores the entire cluster state:
- All Kubernetes objects (Pods, Services, Deployments, etc.)
- ConfigMaps and Secrets
- RBAC policies
- Network policies
- Custom Resource Definitions (CRDs)
- Cluster configuration

### 2. **Persistent Volume Data**

Application data stored in PersistentVolumes:
- Databases
- File storage
- Application state
- User data

### 3. **Cluster Configuration**

Infrastructure and configuration:
- Kubeadm configuration
- Certificate Authority (CA) certificates and keys
- Service account keys
- Encryption keys
- Cloud provider credentials

### 4. **Application Manifests**

YAML/JSON files defining resources:
- Deployment manifests
- StatefulSet configurations
- Service definitions
- Ingress rules

---

## Backup Strategies

### Strategy Comparison

| Strategy | Scope | Recovery Time | Complexity | Use Case |
|----------|-------|---------------|------------|----------|
| **etcd Snapshot** | Cluster state | Minutes | Low | Cluster-level recovery |
| **Velero** | Cluster + PVs | Minutes to hours | Medium | Full backup solution |
| **kubectl export** | Individual resources | Fast | Low | Resource-level backup |
| **GitOps** | Manifests only | Variable | Low | Configuration backup |
| **PV Snapshots** | Data only | Fast | Medium | Application data backup |

---

## etcd Backup and Restore

### Understanding etcd

```
┌────────────────────────────────────────────────────┐
│              etcd Architecture                     │
│                                                    │
│  kube-apiserver  ──────────► etcd cluster         │
│       │                          │                 │
│       │                          ├─ etcd-0 (leader)│
│       │                          ├─ etcd-1         │
│       └──────────────────────────┴─ etcd-2         │
│                                                    │
│  All cluster state stored in etcd:                │
│  - Pods, Services, Deployments                    │
│  - ConfigMaps, Secrets                            │
│  - RBAC, NetworkPolicies                          │
│  - Everything visible via kubectl                 │
│                                                    │
└────────────────────────────────────────────────────┘
```

### etcd Snapshot Backup

#### Method 1: Using etcdctl (Recommended)

```bash
# Install etcdctl (if not already installed)
ETCD_VERSION=v3.5.16
wget https://github.com/etcd-io/etcd/releases/download/${ETCD_VERSION}/etcd-${ETCD_VERSION}-linux-amd64.tar.gz
tar xzf etcd-${ETCD_VERSION}-linux-amd64.tar.gz
sudo mv etcd-${ETCD_VERSION}-linux-amd64/etcdctl /usr/local/bin/
rm -rf etcd-${ETCD_VERSION}-linux-amd64*

# Verify installation
etcdctl version

# Set etcdctl API version
export ETCDCTL_API=3

# Create etcd snapshot
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Verify snapshot
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-snapshot.db \
  --write-out=table

# Output:
# +----------+----------+------------+------------+
# |   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
# +----------+----------+------------+------------+
# | 8c5a1b3f |    12345 |       1250 |     3.2 MB |
# +----------+----------+------------+------------+
```

#### Method 2: Using etcd Pod exec

```bash
# Find etcd Pod
kubectl -n kube-system get pods | grep etcd

# Create backup via exec
kubectl -n kube-system exec -it etcd-master -- sh -c \
  "ETCDCTL_API=3 etcdctl snapshot save /var/lib/etcd/snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key"

# Copy backup from Pod to host
kubectl -n kube-system cp etcd-master:/var/lib/etcd/snapshot.db ./etcd-snapshot.db
```

#### Finding etcd Certificates

```bash
# For kubeadm clusters, certificates are in:
ls /etc/kubernetes/pki/etcd/

# Output:
# ca.crt  ca.key  server.crt  server.key  peer.crt  peer.key

# Check etcd Pod manifest for certificate paths
cat /etc/kubernetes/manifests/etcd.yaml | grep -A5 "cert"

# For managed clusters, check etcd container args
kubectl -n kube-system describe pod etcd-master | grep -A10 "Command:"
```

### Automated Backup Script

```bash
#!/bin/bash
# etcd-backup.sh - Automated etcd backup script

# Configuration
BACKUP_DIR="/backup/etcd"
RETENTION_DAYS=7
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="${BACKUP_DIR}/etcd-snapshot-${DATE}.db"
ETCD_ENDPOINTS="https://127.0.0.1:2379"
ETCD_CACERT="/etc/kubernetes/pki/etcd/ca.crt"
ETCD_CERT="/etc/kubernetes/pki/etcd/server.crt"
ETCD_KEY="/etc/kubernetes/pki/etcd/server.key"

# Create backup directory
mkdir -p ${BACKUP_DIR}

# Create snapshot
echo "Creating etcd snapshot: ${BACKUP_FILE}"
ETCDCTL_API=3 etcdctl snapshot save ${BACKUP_FILE} \
  --endpoints=${ETCD_ENDPOINTS} \
  --cacert=${ETCD_CACERT} \
  --cert=${ETCD_CERT} \
  --key=${ETCD_KEY}

if [ $? -eq 0 ]; then
    echo "Backup successful!"
    
    # Verify snapshot
    ETCDCTL_API=3 etcdctl snapshot status ${BACKUP_FILE} --write-out=table
    
    # Remove old backups
    echo "Removing backups older than ${RETENTION_DAYS} days"
    find ${BACKUP_DIR} -name "etcd-snapshot-*.db" -mtime +${RETENTION_DAYS} -delete
    
    # Upload to remote storage (optional)
    # aws s3 cp ${BACKUP_FILE} s3://my-backup-bucket/etcd/
    # gsutil cp ${BACKUP_FILE} gs://my-backup-bucket/etcd/
else
    echo "Backup failed!"
    exit 1
fi
```

```bash
# Make script executable
chmod +x /usr/local/bin/etcd-backup.sh

# Add to crontab for daily backups at 2 AM
crontab -e
# Add line:
0 2 * * * /usr/local/bin/etcd-backup.sh >> /var/log/etcd-backup.log 2>&1
```

### etcd Restore

#### Pre-Restore Checklist

```bash
# 1. Stop kube-apiserver to prevent writes
systemctl stop kubelet

# OR move static pod manifest
mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/

# 2. Stop etcd
systemctl stop etcd  # For systemd-managed etcd

# OR for static pod etcd
mv /etc/kubernetes/manifests/etcd.yaml /tmp/

# 3. Verify all control plane Pods are down
docker ps | grep k8s_kube
# Should show no running control plane containers

# 4. Backup current etcd data (just in case)
mv /var/lib/etcd /var/lib/etcd.backup
```

#### Restore from Snapshot

```bash
# Restore etcd from snapshot
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
  --data-dir=/var/lib/etcd-from-backup \
  --initial-cluster=master-1=https://192.168.1.10:2380 \
  --initial-advertise-peer-urls=https://192.168.1.10:2380 \
  --name=master-1

# The restore command creates a new etcd data directory
# with the contents from the snapshot

# Output:
# 2025-11-13 10:00:00.123456 I | mvcc: restore compact to 12345
# 2025-11-13 10:00:00.234567 I | etcdserver: published {Name:master-1 ClientURLs:[https://192.168.1.10:2379]} to cluster
```

#### Update etcd Configuration

```bash
# For static pod etcd, update the data directory in manifest
vim /tmp/etcd.yaml

# Change hostPath from /var/lib/etcd to /var/lib/etcd-from-backup
# Before:
#   hostPath:
#     path: /var/lib/etcd
#     type: DirectoryOrCreate

# After:
#   hostPath:
#     path: /var/lib/etcd-from-backup
#     type: DirectoryOrCreate

# Set proper ownership
chown -R etcd:etcd /var/lib/etcd-from-backup

# OR for kubeadm static pods
chown -R root:root /var/lib/etcd-from-backup
chmod 700 /var/lib/etcd-from-backup
```

#### Start Control Plane

```bash
# Move manifests back to start control plane
mv /tmp/etcd.yaml /etc/kubernetes/manifests/
mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/

# OR restart services
systemctl start etcd
systemctl start kubelet

# Wait for control plane to come up
watch kubectl get pods -n kube-system

# Verify cluster state
kubectl get nodes
kubectl get pods --all-namespaces
kubectl get deployments --all-namespaces
```

#### Verify Restore

```bash
# Check etcd health
ETCDCTL_API=3 etcdctl endpoint health \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Check cluster info
kubectl cluster-info

# Verify resources exist
kubectl get all --all-namespaces

# Check specific resources that existed before
kubectl get deployment nginx -n production
kubectl get configmap app-config -n default
```

### Multi-Node etcd Restore

For HA clusters with multiple etcd members:

```bash
# 1. Stop all etcd members
# On each master node:
systemctl stop kubelet
mv /etc/kubernetes/manifests/etcd.yaml /tmp/

# 2. Restore on each node with unique names
# On master-1:
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
  --data-dir=/var/lib/etcd-from-backup \
  --name=master-1 \
  --initial-cluster=master-1=https://192.168.1.10:2380,master-2=https://192.168.1.11:2380,master-3=https://192.168.1.12:2380 \
  --initial-advertise-peer-urls=https://192.168.1.10:2380

# On master-2:
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
  --data-dir=/var/lib/etcd-from-backup \
  --name=master-2 \
  --initial-cluster=master-1=https://192.168.1.10:2380,master-2=https://192.168.1.11:2380,master-3=https://192.168.1.12:2380 \
  --initial-advertise-peer-urls=https://192.168.1.11:2380

# On master-3:
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
  --data-dir=/var/lib/etcd-from-backup \
  --name=master-3 \
  --initial-cluster=master-1=https://192.168.1.10:2380,master-2=https://192.168.1.11:2380,master-3=https://192.168.1.12:2380 \
  --initial-advertise-peer-urls=https://192.168.1.12:2380

# 3. Update etcd manifest on each node
# Change data-dir path in /tmp/etcd.yaml

# 4. Start etcd on all nodes
# Move manifests back
mv /tmp/etcd.yaml /etc/kubernetes/manifests/

# 5. Verify cluster
ETCDCTL_API=3 etcdctl member list \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

---

## Resource-Level Backup

### Using kubectl to Export Resources

#### Export All Resources in a Namespace

```bash
# Export all resources in a namespace
kubectl get all -n production -o yaml > production-backup.yaml

# Export specific resource types
kubectl get deployments,services,configmaps,secrets -n production -o yaml > production-resources.yaml

# Export cluster-wide resources
kubectl get clusterroles,clusterrolebindings -o yaml > cluster-rbac.yaml
kubectl get namespaces -o yaml > namespaces.yaml
kubectl get persistentvolumes -o yaml > pvs.yaml
kubectl get storageclasses -o yaml > storageclasses.yaml
```

#### Export Individual Resources

```bash
# Export specific deployment
kubectl get deployment nginx -n production -o yaml > nginx-deployment.yaml

# Export all deployments
kubectl get deployments --all-namespaces -o yaml > all-deployments.yaml

# Export with labels
kubectl get pods -l app=nginx -o yaml > nginx-pods.yaml
```

#### Comprehensive Backup Script

```bash
#!/bin/bash
# k8s-resource-backup.sh - Backup all Kubernetes resources

BACKUP_DIR="/backup/k8s-resources/$(date +%Y%m%d_%H%M%S)"
mkdir -p ${BACKUP_DIR}

# Namespaced resources
NAMESPACED_RESOURCES=(
    "configmaps"
    "secrets"
    "services"
    "deployments"
    "statefulsets"
    "daemonsets"
    "replicasets"
    "pods"
    "jobs"
    "cronjobs"
    "ingresses"
    "persistentvolumeclaims"
    "serviceaccounts"
    "roles"
    "rolebindings"
    "networkpolicies"
)

# Cluster-wide resources
CLUSTER_RESOURCES=(
    "namespaces"
    "persistentvolumes"
    "storageclasses"
    "clusterroles"
    "clusterrolebindings"
    "customresourcedefinitions"
    "priorityclasses"
)

# Backup namespaced resources
for ns in $(kubectl get ns -o jsonpath='{.items[*].metadata.name}'); do
    echo "Backing up namespace: $ns"
    mkdir -p ${BACKUP_DIR}/namespaces/$ns
    
    for resource in "${NAMESPACED_RESOURCES[@]}"; do
        echo "  - Backing up $resource"
        kubectl get $resource -n $ns -o yaml > ${BACKUP_DIR}/namespaces/$ns/$resource.yaml 2>/dev/null
    done
done

# Backup cluster-wide resources
echo "Backing up cluster-wide resources"
mkdir -p ${BACKUP_DIR}/cluster

for resource in "${CLUSTER_RESOURCES[@]}"; do
    echo "  - Backing up $resource"
    kubectl get $resource -o yaml > ${BACKUP_DIR}/cluster/$resource.yaml 2>/dev/null
done

# Create archive
echo "Creating archive"
tar -czf ${BACKUP_DIR}.tar.gz -C /backup/k8s-resources $(basename ${BACKUP_DIR})

echo "Backup completed: ${BACKUP_DIR}.tar.gz"
```

### Restore from Resource Backups

```bash
# Restore single resource
kubectl apply -f nginx-deployment.yaml

# Restore all resources in a namespace
kubectl apply -f production-backup.yaml

# Restore from directory
kubectl apply -f /backup/k8s-resources/20251113_100000/ --recursive

# Restore with caution (check first)
kubectl apply -f backup.yaml --dry-run=client
kubectl apply -f backup.yaml --dry-run=server

# Force replace (if exists)
kubectl replace -f nginx-deployment.yaml --force
```

---

## Velero - Full Cluster Backup Solution

Velero (formerly Heptio Ark) is a comprehensive backup and restore tool.

### Velero Architecture

```
┌────────────────────────────────────────────────────┐
│              Velero Architecture                   │
│                                                    │
│  ┌──────────────┐        ┌──────────────┐        │
│  │ Velero CLI   │        │  Velero CRDs │        │
│  └──────┬───────┘        └──────┬───────┘        │
│         │                       │                 │
│         └───────────┬───────────┘                 │
│                     │                             │
│           ┌─────────▼─────────┐                   │
│           │  Velero Server    │                   │
│           │  (K8s Deployment) │                   │
│           └─────────┬─────────┘                   │
│                     │                             │
│         ┌───────────┼───────────┐                 │
│         │           │           │                 │
│    ┌────▼────┐ ┌────▼────┐ ┌───▼────┐           │
│    │ Backup  │ │ Restore │ │ Schedule│           │
│    │Controller│ │Controller│ │Controller│          │
│    └────┬────┘ └────┬────┘ └───┬────┘           │
│         │           │           │                 │
│         └───────────┼───────────┘                 │
│                     │                             │
│           ┌─────────▼─────────┐                   │
│           │  Object Storage   │                   │
│           │  (S3, GCS, Azure) │                   │
│           └───────────────────┘                   │
│                                                    │
└────────────────────────────────────────────────────┘
```

### Install Velero

```bash
# Download Velero CLI
VELERO_VERSION=v1.14.0
wget https://github.com/vmware-tanzu/velero/releases/download/${VELERO_VERSION}/velero-${VELERO_VERSION}-linux-amd64.tar.gz
tar -xvf velero-${VELERO_VERSION}-linux-amd64.tar.gz
sudo mv velero-${VELERO_VERSION}-linux-amd64/velero /usr/local/bin/
rm -rf velero-${VELERO_VERSION}-linux-amd64*

# Verify installation
velero version --client-only
```

### Setup Velero with AWS S3

```bash
# Create S3 bucket
aws s3 mb s3://my-velero-backup-bucket --region us-east-1

# Create IAM user for Velero
aws iam create-user --user-name velero

# Attach policy (create policy first with required permissions)
cat > velero-policy.json <<EOF
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeVolumes",
                "ec2:DescribeSnapshots",
                "ec2:CreateTags",
                "ec2:CreateVolume",
                "ec2:CreateSnapshot",
                "ec2:DeleteSnapshot"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:DeleteObject",
                "s3:PutObject",
                "s3:AbortMultipartUpload",
                "s3:ListMultipartUploadParts"
            ],
            "Resource": "arn:aws:s3:::my-velero-backup-bucket/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::my-velero-backup-bucket"
        }
    ]
}
EOF

aws iam create-policy --policy-name VeleroPolicy --policy-document file://velero-policy.json

# Create access key
aws iam create-access-key --user-name velero

# Create credentials file
cat > credentials-velero <<EOF
[default]
aws_access_key_id=<ACCESS_KEY_ID>
aws_secret_access_key=<SECRET_ACCESS_KEY>
EOF

# Install Velero in cluster
velero install \
    --provider aws \
    --plugins velero/velero-plugin-for-aws:v1.10.0 \
    --bucket my-velero-backup-bucket \
    --backup-location-config region=us-east-1 \
    --snapshot-location-config region=us-east-1 \
    --secret-file ./credentials-velero

# Verify installation
kubectl get pods -n velero
velero version
```

### Setup Velero with GCP

```bash
# Set project
PROJECT_ID=my-project-id
gcloud config set project ${PROJECT_ID}

# Create GCS bucket
gsutil mb gs://my-velero-backup-bucket/

# Create service account
gcloud iam service-accounts create velero \
    --display-name "Velero service account"

# Grant permissions
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
    --member serviceAccount:velero@${PROJECT_ID}.iam.gserviceaccount.com \
    --role roles/compute.storageAdmin

gcloud projects add-iam-policy-binding ${PROJECT_ID} \
    --member serviceAccount:velero@${PROJECT_ID}.iam.gserviceaccount.com \
    --role roles/storage.admin

# Create key file
gcloud iam service-accounts keys create credentials-velero \
    --iam-account velero@${PROJECT_ID}.iam.gserviceaccount.com

# Install Velero
velero install \
    --provider gcp \
    --plugins velero/velero-plugin-for-gcp:v1.10.0 \
    --bucket my-velero-backup-bucket \
    --secret-file ./credentials-velero
```

### Velero Backup Operations

```bash
# Create on-demand backup of entire cluster
velero backup create full-cluster-backup

# Backup specific namespace
velero backup create prod-backup --include-namespaces production

# Backup multiple namespaces
velero backup create app-backup --include-namespaces production,staging

# Backup with label selector
velero backup create app-backup --selector app=nginx

# Exclude namespaces
velero backup create backup --exclude-namespaces kube-system,kube-public

# Backup with TTL (time to live)
velero backup create backup --ttl 720h  # 30 days

# Include cluster-scoped resources
velero backup create backup --include-cluster-resources=true

# Backup specific resources
velero backup create backup \
    --include-resources deployments,services,configmaps \
    --include-namespaces production

# Check backup status
velero backup describe full-cluster-backup
velero backup logs full-cluster-backup

# List backups
velero backup get

# Download backup locally
velero backup download full-cluster-backup
```

### Velero Scheduled Backups

```bash
# Create daily backup schedule
velero schedule create daily-backup \
    --schedule="0 2 * * *" \
    --include-namespaces production

# Create hourly backup with 7-day retention
velero schedule create hourly-backup \
    --schedule="0 * * * *" \
    --ttl 168h

# Create weekly backup
velero schedule create weekly-backup \
    --schedule="0 0 * * 0" \
    --include-namespaces production,staging

# List schedules
velero schedule get

# Describe schedule
velero schedule describe daily-backup

# Pause schedule
velero schedule pause daily-backup

# Unpause schedule
velero schedule unpause daily-backup

# Delete schedule
velero schedule delete weekly-backup
```

### Velero Restore Operations

```bash
# Restore from latest backup
velero restore create --from-backup full-cluster-backup

# Restore to different namespace
velero restore create --from-backup prod-backup \
    --namespace-mappings production:production-new

# Restore specific namespace
velero restore create --from-backup full-cluster-backup \
    --include-namespaces production

# Restore with resource filtering
velero restore create --from-backup backup \
    --include-resources deployments,services

# Exclude resources from restore
velero restore create --from-backup backup \
    --exclude-resources secrets,configmaps

# Restore with label selector
velero restore create --from-backup backup \
    --selector app=nginx

# Check restore status
velero restore describe restore-20251113100000
velero restore logs restore-20251113100000

# List restores
velero restore get
```

### Velero Troubleshooting

```bash
# Check Velero server logs
kubectl logs -n velero deployment/velero

# Check backup location
velero backup-location get
velero backup-location describe default

# Check snapshot location
velero snapshot-location get

# Debug backup
velero backup describe <backup-name> --details

# Debug restore
velero restore describe <restore-name> --details

# Check for errors
kubectl get backups -n velero
kubectl describe backup <backup-name> -n velero
```

---

## Persistent Volume Backup

### Volume Snapshot API

```yaml
# VolumeSnapshotClass
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: csi-hostpath-snapclass
driver: hostpath.csi.k8s.io
deletionPolicy: Delete
```

```yaml
# VolumeSnapshot
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: mysql-snapshot
  namespace: database
spec:
  volumeSnapshotClassName: csi-hostpath-snapclass
  source:
    persistentVolumeClaimName: mysql-pvc
```

```bash
# Create snapshot
kubectl apply -f volume-snapshot.yaml

# List snapshots
kubectl get volumesnapshot -n database

# Check snapshot status
kubectl describe volumesnapshot mysql-snapshot -n database

# Restore from snapshot (create new PVC)
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc-restored
  namespace: database
spec:
  dataSource:
    name: mysql-snapshot
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
EOF
```

### Cloud Provider Snapshots

#### AWS EBS Snapshots

```bash
# Using AWS CLI
VOLUME_ID=$(kubectl get pv <pv-name> -o jsonpath='{.spec.awsElasticBlockStore.volumeID}' | cut -d'/' -f4)

# Create snapshot
aws ec2 create-snapshot \
    --volume-id ${VOLUME_ID} \
    --description "Backup of PV <pv-name>" \
    --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=k8s-pv-backup}]'

# List snapshots
aws ec2 describe-snapshots --owner-ids self

# Restore from snapshot (create volume)
aws ec2 create-volume \
    --snapshot-id snap-1234567890abcdef0 \
    --availability-zone us-east-1a \
    --volume-type gp3
```

#### GCP Persistent Disk Snapshots

```bash
# Get disk name
DISK_NAME=$(kubectl get pv <pv-name> -o jsonpath='{.spec.gcePersistentDisk.pdName}')

# Create snapshot
gcloud compute disks snapshot ${DISK_NAME} \
    --snapshot-names=k8s-pv-backup-$(date +%Y%m%d) \
    --zone=us-central1-a

# List snapshots
gcloud compute snapshots list

# Create disk from snapshot
gcloud compute disks create restored-disk \
    --source-snapshot=k8s-pv-backup-20251113 \
    --zone=us-central1-a
```

---

## Application-Level Backup

### Database Backups

#### MySQL/MariaDB

```bash
# Backup using kubectl exec
kubectl exec -n database mysql-pod -- \
    mysqldump -u root -p${MYSQL_ROOT_PASSWORD} --all-databases \
    > mysql-backup-$(date +%Y%m%d).sql

# Backup with compression
kubectl exec -n database mysql-pod -- \
    sh -c 'mysqldump -u root -p${MYSQL_ROOT_PASSWORD} --all-databases | gzip' \
    > mysql-backup-$(date +%Y%m%d).sql.gz

# Restore
cat mysql-backup-20251113.sql | kubectl exec -i -n database mysql-pod -- \
    mysql -u root -p${MYSQL_ROOT_PASSWORD}
```

#### PostgreSQL

```bash
# Backup
kubectl exec -n database postgres-pod -- \
    pg_dumpall -U postgres > postgres-backup-$(date +%Y%m%d).sql

# Backup single database
kubectl exec -n database postgres-pod -- \
    pg_dump -U postgres mydb > mydb-backup-$(date +%Y%m%d).sql

# Restore
cat postgres-backup-20251113.sql | kubectl exec -i -n database postgres-pod -- \
    psql -U postgres
```

#### MongoDB

```bash
# Backup
kubectl exec -n database mongo-pod -- \
    mongodump --archive --gzip --username admin --password ${MONGO_PASSWORD} \
    > mongo-backup-$(date +%Y%m%d).gz

# Restore
cat mongo-backup-20251113.gz | kubectl exec -i -n database mongo-pod -- \
    mongorestore --archive --gzip --username admin --password ${MONGO_PASSWORD}
```

---

## Disaster Recovery Scenarios

### Scenario 1: Accidental Resource Deletion

```bash
# Problem: Accidentally deleted deployment
kubectl delete deployment nginx -n production  # Oops!

# Solution: Restore from etcd backup
# 1. Restore etcd snapshot from before deletion
# 2. Restart control plane
# 3. Verify deployment exists

# OR restore from Velero
velero restore create --from-backup daily-backup \
    --include-namespaces production \
    --include-resources deployments \
    --selector app=nginx
```

### Scenario 2: Full Cluster Failure

```bash
# Problem: Complete cluster failure, need to rebuild

# Solution 1: Restore etcd on new cluster
# 1. Install fresh Kubernetes cluster
# 2. Stop control plane
# 3. Restore etcd from backup
# 4. Start control plane
# 5. Rejoin worker nodes

# Solution 2: Use Velero to new cluster
# 1. Install fresh cluster
# 2. Install Velero with same storage
# 3. Restore from backup
velero restore create --from-backup full-cluster-backup
```

### Scenario 3: Corrupted etcd Data

```bash
# Problem: etcd data corruption

# Symptoms:
# - API server errors
# - Inconsistent cluster state
# - Resources disappearing

# Solution: Restore from healthy backup
# 1. Identify last known good backup
# 2. Stop control plane
# 3. Restore etcd
# 4. Start control plane
# 5. Validate cluster state
```

### Scenario 4: Failed Upgrade

```bash
# Problem: Kubernetes upgrade failed, cluster unstable

# Solution: Rollback via etcd restore
# 1. Have etcd backup from before upgrade
# 2. Stop control plane
# 3. Restore etcd snapshot
# 4. Downgrade kubelet/kubeadm to previous version
# 5. Start control plane
# 6. Verify cluster health
```

---

## Backup Best Practices

1. **Automate backups**: Use cron jobs or scheduled backups
2. **Multiple backup strategies**: Combine etcd + Velero + app-level backups
3. **Test restores regularly**: Monthly restore drills
4. **Off-site storage**: Store backups in different region/cloud
5. **Encryption**: Encrypt backups at rest and in transit
6. **Retention policy**: Keep multiple versions (daily, weekly, monthly)
7. **Monitor backups**: Alert on backup failures
8. **Document procedures**: Maintain runbooks for restore
9. **Backup certificates**: Include PKI certificates and keys
10. **Version consistency**: Match backup/restore tools with K8s version

### Backup Frequency Recommendations

| Backup Type | Frequency | Retention | Priority |
|-------------|-----------|-----------|----------|
| **etcd snapshot** | Every 6 hours | 30 days | Critical |
| **Velero full backup** | Daily | 30 days | High |
| **Application data** | Hourly | 7 days | High |
| **Configuration** | On change | 90 days | Medium |
| **PV snapshots** | Daily | 14 days | High |

---

## Troubleshooting

### Problem 1: etcd snapshot fails

```bash
# Error: context deadline exceeded

# Check etcd health
ETCDCTL_API=3 etcdctl endpoint health \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Check disk space
df -h /var/lib/etcd

# Check etcd logs
journalctl -u etcd -f
kubectl logs -n kube-system etcd-master
```

### Problem 2: Restore fails with member already exists

```bash
# Error: etcd cluster ID mismatch

# Solution: Remove old data directory completely
rm -rf /var/lib/etcd/*

# Then restore to clean directory
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
  --data-dir=/var/lib/etcd
```

### Problem 3: Velero backup stuck in progress

```bash
# Check Velero logs
kubectl logs -n velero deployment/velero

# Check backup status
velero backup describe <backup-name> --details

# Check storage connectivity
velero backup-location get

# Delete stuck backup
velero backup delete <backup-name> --confirm

# Restart Velero
kubectl rollout restart deployment/velero -n velero
```

### Problem 4: Permissions error during restore

```bash
# Error: permission denied restoring etcd

# Ensure correct ownership
chown -R etcd:etcd /var/lib/etcd-from-backup

# Check SELinux context (if applicable)
ls -Z /var/lib/etcd-from-backup

# Restore SELinux context
restorecon -R /var/lib/etcd-from-backup
```

---

## Exam Tips

1. **Know etcdctl commands**: Snapshot save, status, restore
2. **Certificate paths**: /etc/kubernetes/pki/etcd/
3. **Data directory**: Default is /var/lib/etcd
4. **API version**: Always use ETCDCTL_API=3
5. **Restore creates new dir**: Don't restore to existing data-dir
6. **Stop API server**: Before restoring etcd
7. **Update manifest**: Change data-dir path after restore
8. **Ownership matters**: chown after restore
9. **Backup before changes**: Always backup before upgrades
10. **Test commands**: Practice restore in lab environment

---

## Quick Commands Reference

```bash
# etcd backup
ETCDCTL_API=3 etcdctl snapshot save /backup/snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Verify snapshot
ETCDCTL_API=3 etcdctl snapshot status /backup/snapshot.db --write-out=table

# etcd restore
ETCDCTL_API=3 etcdctl snapshot restore /backup/snapshot.db \
  --data-dir=/var/lib/etcd-from-backup

# Resource backup
kubectl get all -n production -o yaml > production-backup.yaml

# Velero backup
velero backup create my-backup --include-namespaces production

# Velero restore
velero restore create --from-backup my-backup

# Volume snapshot
kubectl get volumesnapshot -A
kubectl describe volumesnapshot <name> -n <namespace>

# Check etcd health
ETCDCTL_API=3 etcdctl endpoint health \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

---

## Related Topics

- [etcd.md](../core_concepts/etcd.md) – etcd architecture and operations
- [kubernetes_releases.md](kubernetes_releases.md) – Upgrade procedures and versioning
- [node_maintenance.md](node_maintenance.md) – Node maintenance and pod eviction
- PersistentVolumes – Volume management and storage
- StatefulSets – Stateful application backup considerations

[← Back to CKA Notes](../README.md)
