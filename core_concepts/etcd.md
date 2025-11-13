# etcd

[← Back to CKA Notes](../README.md)

## What is etcd?

**etcd** is a distributed, reliable key-value store that Kubernetes uses to persist all cluster state—Pods, Services, ConfigMaps, Secrets, and more. It provides strong consistency and high availability through the Raft consensus algorithm.

## Key-Value Store vs. Traditional Database

| Feature              | Key-Value Store (etcd)          | Traditional RDBMS (PostgreSQL, MySQL) |
|----------------------|---------------------------------|---------------------------------------|
| Data model           | Simple key → value pairs        | Tables, rows, columns, relationships  |
| Query language       | Get/Put by key                  | SQL (joins, aggregations, etc.)       |
| Schema               | Schema-less                     | Fixed schema                          |
| Use case             | Fast lookups, configuration     | Complex queries, transactions         |
| Consistency model    | Strong (Raft consensus)         | ACID transactions                     |

etcd trades query flexibility for speed and simplicity; you store small pieces of data under hierarchical keys and retrieve them directly.

## Raft Consensus

Raft is the algorithm that keeps multiple etcd nodes in sync. It elects a **leader** that handles writes and replicates changes to **followers**. If the leader fails, followers elect a new leader automatically. This ensures data isn't lost even if some nodes go down.

**Quorum**: You need a majority (e.g., 2 out of 3, or 3 out of 5) of nodes to agree on changes. That's why production clusters run odd-numbered etcd instances (3, 5, 7).

## Installation

### Install etcd on Linux

```bash
# Download the latest release
ETCD_VER=v3.5.10
wget https://github.com/etcd-io/etcd/releases/download/${ETCD_VER}/etcd-${ETCD_VER}-linux-amd64.tar.gz

# Extract and move binaries
tar xzf etcd-${ETCD_VER}-linux-amd64.tar.gz
sudo mv etcd-${ETCD_VER}-linux-amd64/etcd* /usr/local/bin/

# Verify installation
etcd --version
```

### Run a single-node etcd

```bash
etcd
```

By default, etcd listens on `localhost:2379` for client requests.

## Basic Operations

### Put a key-value pair

```bash
etcdctl put mykey "Hello, etcd"
```

### Get a value

```bash
etcdctl get mykey
```

Output:
```
mykey
Hello, etcd
```

### Get all keys with a prefix

```bash
etcdctl get --prefix /registry/
```

(Kubernetes stores cluster objects under `/registry/` by default.)

### Delete a key

```bash
etcdctl del mykey
```

### Watch for changes

```bash
etcdctl watch mykey
```

Any updates to `mykey` will print in real time.

## etcd in Kubernetes

- All cluster state lives in etcd (Pods, Deployments, Secrets, etc.).
- Only the **kube-apiserver** talks to etcd; other components go through the API server.
- Backing up etcd snapshots is critical for disaster recovery.

### Backup etcd

```bash
etcdctl snapshot save /backup/etcd-snapshot.db
```

### Restore etcd

```bash
etcdctl snapshot restore /backup/etcd-snapshot.db --data-dir=/var/lib/etcd-restored
```

Then reconfigure etcd to use the restored data directory.

## Summary

- **etcd** = distributed key-value store; Kubernetes' source of truth.
- **Raft** = consensus algorithm that keeps etcd replicas in sync.
- Use **etcdctl** to `put`, `get`, `delete`, and `watch` keys.
- Always run etcd in a clustered setup (3 or 5 nodes) for production.

[← Back to CKA Notes](../README.md)
