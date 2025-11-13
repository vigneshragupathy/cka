# Environment Variables, ConfigMaps, and Secrets

[← Back to CKA Notes](../README.md)

## Overview

Kubernetes provides multiple ways to inject configuration data into containers: environment variables, ConfigMaps, and Secrets. These mechanisms decouple configuration from container images, allowing the same image to be used across different environments (dev, staging, production) with different configurations.

## Why ConfigMaps and Secrets?

- **Separation of concerns**: Decouple configuration from application code
- **Reusability**: Use same image with different configurations
- **Environment-specific config**: Different settings for dev/staging/production
- **Security**: Secrets provide basic encoding for sensitive data
- **Dynamic updates**: Update configuration without rebuilding images
- **Centralized management**: Store configuration in Kubernetes API
- **Version control**: Track configuration changes separately from code

---

## Environment Variables

### Basic Environment Variables

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: env-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh"]
    args: ["-c", "echo Hello $NAME; sleep 3600"]
    env:
    - name: NAME          # Environment variable name
      value: "Kubernetes" # Hardcoded value
    - name: VERSION
      value: "1.0"
```

```bash
# Create Pod
kubectl apply -f env-pod.yaml

# Verify environment variable
kubectl exec env-pod -- printenv NAME
# Output: Kubernetes

kubectl exec env-pod -- printenv VERSION
# Output: 1.0

# View all environment variables
kubectl exec env-pod -- printenv
```

### Field References (Downward API)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: downward-api-pod
  namespace: default
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh", "-c", "env; sleep 3600"]
    env:
    # Pod metadata
    - name: POD_NAME
      valueFrom:
        fieldRef:
          fieldPath: metadata.name
    - name: POD_NAMESPACE
      valueFrom:
        fieldRef:
          fieldPath: metadata.namespace
    - name: POD_IP
      valueFrom:
        fieldRef:
          fieldPath: status.podIP
    - name: NODE_NAME
      valueFrom:
        fieldRef:
          fieldPath: spec.nodeName
    - name: SERVICE_ACCOUNT
      valueFrom:
        fieldRef:
          fieldPath: spec.serviceAccountName
    
    # Container resource limits/requests
    - name: CPU_REQUEST
      valueFrom:
        resourceFieldRef:
          containerName: app
          resource: requests.cpu
    - name: MEMORY_LIMIT
      valueFrom:
        resourceFieldRef:
          containerName: app
          resource: limits.memory
    
    resources:
      requests:
        cpu: "100m"
        memory: "128Mi"
      limits:
        cpu: "200m"
        memory: "256Mi"
```

```bash
# Check Pod environment variables
kubectl exec downward-api-pod -- printenv | grep -E "POD_|NODE_|CPU_|MEMORY_"

# Output:
# POD_NAME=downward-api-pod
# POD_NAMESPACE=default
# POD_IP=10.244.1.5
# NODE_NAME=worker-1
# CPU_REQUEST=1
# MEMORY_LIMIT=268435456
```

---

## ConfigMaps

### What is a ConfigMap?

ConfigMap is a Kubernetes object that stores non-confidential configuration data as key-value pairs. Applications can consume ConfigMaps as:
- Environment variables
- Command-line arguments
- Configuration files in volumes

### Creating ConfigMaps

#### Method 1: From Literal Values

```bash
# Create ConfigMap from literal values
kubectl create configmap app-config \
  --from-literal=APP_ENV=production \
  --from-literal=LOG_LEVEL=info \
  --from-literal=MAX_CONNECTIONS=100

# Verify
kubectl get configmap app-config
kubectl describe configmap app-config
```

#### Method 2: From File

```bash
# Create config file
cat > app.properties <<EOF
database.host=mysql.example.com
database.port=3306
database.name=myapp
cache.enabled=true
cache.ttl=3600
EOF

# Create ConfigMap from file
kubectl create configmap app-config --from-file=app.properties

# The file name becomes the key, file contents become the value
```

#### Method 3: From Multiple Files

```bash
# Create multiple config files
cat > database.conf <<EOF
host=mysql.example.com
port=3306
EOF

cat > cache.conf <<EOF
enabled=true
ttl=3600
EOF

# Create ConfigMap from directory
kubectl create configmap multi-config \
  --from-file=database.conf \
  --from-file=cache.conf

# Or from entire directory
kubectl create configmap dir-config --from-file=./config-dir/
```

#### Method 4: From YAML Manifest

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: default
data:
  # Simple key-value pairs
  APP_ENV: "production"
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
  
  # File-like keys (multi-line)
  app.properties: |
    database.host=mysql.example.com
    database.port=3306
    database.name=myapp
    cache.enabled=true
    cache.ttl=3600
  
  nginx.conf: |
    server {
        listen 80;
        server_name example.com;
        location / {
            proxy_pass http://backend:8080;
        }
    }
```

```bash
# Apply ConfigMap
kubectl apply -f configmap.yaml

# View ConfigMap
kubectl get configmap app-config -o yaml
```

### Using ConfigMaps in Pods

#### Method 1: As Environment Variables (Individual Keys)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-env-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh", "-c", "env; sleep 3600"]
    env:
    - name: APP_ENVIRONMENT
      valueFrom:
        configMapKeyRef:
          name: app-config      # ConfigMap name
          key: APP_ENV          # Key within ConfigMap
    - name: LOG_LEVEL
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: LOG_LEVEL
```

```bash
# Create and check
kubectl apply -f configmap-env-pod.yaml
kubectl exec configmap-env-pod -- printenv | grep -E "APP_|LOG_"
```

#### Method 2: All Keys as Environment Variables

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-envfrom-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh", "-c", "env; sleep 3600"]
    envFrom:
    - configMapRef:
        name: app-config  # All keys from ConfigMap become env vars
```

```bash
# All ConfigMap keys available as environment variables
kubectl exec configmap-envfrom-pod -- printenv | grep -E "APP_ENV|LOG_LEVEL|MAX_CONNECTIONS"
```

#### Method 3: As Volume (Files)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-volume-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh", "-c", "ls -la /config; cat /config/*; sleep 3600"]
    volumeMounts:
    - name: config-volume
      mountPath: /config      # Mount path in container
      readOnly: true
  volumes:
  - name: config-volume
    configMap:
      name: app-config        # ConfigMap name
```

```bash
# Check mounted files
kubectl exec configmap-volume-pod -- ls -la /config
kubectl exec configmap-volume-pod -- cat /config/APP_ENV
```

#### Method 4: Specific Keys as Files

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-selective-pod
spec:
  containers:
  - name: nginx
    image: nginx
    volumeMounts:
    - name: nginx-config
      mountPath: /etc/nginx/nginx.conf
      subPath: nginx.conf       # Mount specific file
      readOnly: true
  volumes:
  - name: nginx-config
    configMap:
      name: app-config
      items:
      - key: nginx.conf         # Key in ConfigMap
        path: nginx.conf        # File name in volume
```

---

## Secrets

### What is a Secret?

Secret is similar to ConfigMap but intended for sensitive data like passwords, tokens, and keys. Secrets are:
- Base64 encoded (not encrypted by default)
- Can be encrypted at rest (requires configuration)
- Have size limit of 1MB
- Not logged by Kubernetes

### Secret Types

| Type | Description | Usage |
|------|-------------|-------|
| `Opaque` | Arbitrary user-defined data (default) | Passwords, tokens |
| `kubernetes.io/service-account-token` | Service account token | Auto-created by K8s |
| `kubernetes.io/dockercfg` | Serialized ~/.dockercfg | Image pull secrets (legacy) |
| `kubernetes.io/dockerconfigjson` | Serialized ~/.docker/config.json | Image pull secrets |
| `kubernetes.io/basic-auth` | Basic authentication | Username/password |
| `kubernetes.io/ssh-auth` | SSH authentication | SSH private key |
| `kubernetes.io/tls` | TLS certificate | TLS cert and key |
| `bootstrap.kubernetes.io/token` | Bootstrap token | Node bootstrapping |

### Creating Secrets

#### Method 1: From Literal Values

```bash
# Create generic secret
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=super-secret-password

# Verify (data is base64 encoded)
kubectl get secret db-secret -o yaml
```

#### Method 2: From Files

```bash
# Create secret files
echo -n 'admin' > username.txt
echo -n 'super-secret-password' > password.txt

# Create secret from files
kubectl create secret generic db-secret \
  --from-file=username=username.txt \
  --from-file=password=password.txt

# Clean up sensitive files
rm username.txt password.txt
```

#### Method 3: From YAML Manifest

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  # Values must be base64 encoded
  username: YWRtaW4=               # "admin" in base64
  password: c3VwZXItc2VjcmV0LXBhc3N3b3Jk  # "super-secret-password" in base64
```

```bash
# Encode values to base64
echo -n 'admin' | base64
# Output: YWRtaW4=

echo -n 'super-secret-password' | base64
# Output: c3VwZXItc2VjcmV0LXBhc3N3b3Jk

# Apply secret
kubectl apply -f secret.yaml

# Decode to verify
kubectl get secret db-secret -o jsonpath='{.data.username}' | base64 -d
# Output: admin
```

#### Method 4: Using stringData (No Encoding Needed)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  # Plain text - Kubernetes will encode automatically
  username: admin
  password: super-secret-password
```

```bash
# Apply - Kubernetes handles encoding
kubectl apply -f secret.yaml

# Verify - stored as base64
kubectl get secret db-secret -o yaml
```

#### TLS Secret

```bash
# Generate TLS certificate (self-signed for testing)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=example.com/O=example"

# Create TLS secret
kubectl create secret tls tls-secret \
  --cert=tls.crt \
  --key=tls.key

# Verify
kubectl get secret tls-secret -o yaml
```

#### Docker Registry Secret

```bash
# Create Docker registry secret
kubectl create secret docker-registry regcred \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=myusername \
  --docker-password=mypassword \
  --docker-email=myemail@example.com

# Use in Pod
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-image-pod
spec:
  imagePullSecrets:
  - name: regcred
  containers:
  - name: app
    image: myusername/private-image:latest
```

### Using Secrets in Pods

#### Method 1: As Environment Variables (Individual Keys)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-env-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh", "-c", "env; sleep 3600"]
    env:
    - name: DB_USERNAME
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: username
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
```

```bash
# Check environment variables
kubectl exec secret-env-pod -- printenv | grep DB_
```

#### Method 2: All Keys as Environment Variables

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-envfrom-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh", "-c", "env; sleep 3600"]
    envFrom:
    - secretRef:
        name: db-secret
```

#### Method 3: As Volume (Files)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-volume-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh", "-c", "ls -la /secrets; cat /secrets/*; sleep 3600"]
    volumeMounts:
    - name: secret-volume
      mountPath: /secrets
      readOnly: true
  volumes:
  - name: secret-volume
    secret:
      secretName: db-secret
```

```bash
# Check mounted secrets (decoded automatically)
kubectl exec secret-volume-pod -- cat /secrets/username
# Output: admin

kubectl exec secret-volume-pod -- cat /secrets/password
# Output: super-secret-password
```

#### Method 4: Specific Keys as Files

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-selective-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh", "-c", "sleep 3600"]
    volumeMounts:
    - name: secret-volume
      mountPath: /secrets
      readOnly: true
  volumes:
  - name: secret-volume
    secret:
      secretName: db-secret
      items:
      - key: username
        path: db-username
        mode: 0400        # File permissions
      - key: password
        path: db-password
        mode: 0400
```

---

## Practical Examples

### Example 1: Application with ConfigMap and Secret

```bash
# Create ConfigMap for app configuration
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
  API_URL: "https://api.example.com"
  MAX_RETRIES: "3"
EOF

# Create Secret for sensitive data
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
stringData:
  API_KEY: "abc123-secret-key"
  DB_PASSWORD: "super-secret-password"
EOF

# Create Deployment using both
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: app
        image: myapp:latest
        env:
        # From ConfigMap
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_ENV
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: LOG_LEVEL
        # From Secret
        - name: API_KEY
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: API_KEY
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: DB_PASSWORD
EOF

# Verify
kubectl get configmap app-config
kubectl get secret app-secret
kubectl get deployment myapp
```

### Example 2: Nginx with Custom Configuration

```bash
# Create ConfigMap with nginx.conf
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
data:
  nginx.conf: |
    events {
        worker_connections 1024;
    }
    http {
        server {
            listen 80;
            server_name example.com;
            
            location / {
                root /usr/share/nginx/html;
                index index.html;
            }
            
            location /api {
                proxy_pass http://backend:8080;
            }
        }
    }
  
  index.html: |
    <html>
    <head><title>Welcome</title></head>
    <body><h1>Hello from Kubernetes!</h1></body>
    </html>
EOF

# Create Pod using ConfigMap
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: nginx-custom
spec:
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
    volumeMounts:
    - name: nginx-config
      mountPath: /etc/nginx/nginx.conf
      subPath: nginx.conf
    - name: html
      mountPath: /usr/share/nginx/html/index.html
      subPath: index.html
  volumes:
  - name: nginx-config
    configMap:
      name: nginx-config
  - name: html
    configMap:
      name: nginx-config
EOF

# Test
kubectl port-forward pod/nginx-custom 8080:80
# Visit http://localhost:8080
```

### Example 3: Database Connection

```bash
# Create Secret for database credentials
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
type: Opaque
stringData:
  POSTGRES_USER: "myuser"
  POSTGRES_PASSWORD: "mypassword"
  POSTGRES_DB: "mydb"
EOF

# Create PostgreSQL Pod
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: postgres
spec:
  containers:
  - name: postgres
    image: postgres:14
    envFrom:
    - secretRef:
        name: postgres-secret
    ports:
    - containerPort: 5432
EOF

# Create application Pod that connects to database
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  containers:
  - name: app
    image: myapp:latest
    env:
    - name: DB_HOST
      value: "postgres"
    - name: DB_PORT
      value: "5432"
    - name: DB_USER
      valueFrom:
        secretKeyRef:
          name: postgres-secret
          key: POSTGRES_USER
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: postgres-secret
          key: POSTGRES_PASSWORD
    - name: DB_NAME
      valueFrom:
        secretKeyRef:
          name: postgres-secret
          key: POSTGRES_DB
EOF
```

### Example 4: Multi-Environment Configuration

```bash
# Development ConfigMap
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config-dev
  namespace: dev
data:
  APP_ENV: "development"
  LOG_LEVEL: "debug"
  API_URL: "http://api.dev.example.com"
EOF

# Production ConfigMap (same keys, different values)
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config-prod
  namespace: prod
data:
  APP_ENV: "production"
  LOG_LEVEL: "warn"
  API_URL: "https://api.example.com"
EOF

# Same Deployment template for both environments
# (just change namespace and ConfigMap name)
```

### Example 5: Hot Reload with ConfigMap

```bash
# Create initial ConfigMap
kubectl create configmap app-settings --from-literal=message="Hello v1"

# Create Pod with ConfigMap volume
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: hot-reload-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh"]
    args:
    - -c
    - |
      while true; do
        echo "Current message: $(cat /config/message)"
        sleep 5
      done
    volumeMounts:
    - name: config
      mountPath: /config
  volumes:
  - name: config
    configMap:
      name: app-settings
EOF

# Watch logs
kubectl logs hot-reload-pod -f

# Update ConfigMap (in another terminal)
kubectl patch configmap app-settings -p '{"data":{"message":"Hello v2"}}'

# Logs will show new message after ~60 seconds (kubelet sync period)
# Note: Env vars are NOT updated automatically, only volume mounts
```

---

## Updating ConfigMaps and Secrets

### Update Methods

```bash
# Method 1: kubectl edit
kubectl edit configmap app-config
kubectl edit secret app-secret

# Method 2: kubectl patch
kubectl patch configmap app-config -p '{"data":{"LOG_LEVEL":"debug"}}'

# Method 3: kubectl apply
# Edit YAML file and reapply
kubectl apply -f configmap.yaml

# Method 4: kubectl create with --dry-run and -o yaml
kubectl create configmap app-config \
  --from-literal=APP_ENV=staging \
  --dry-run=client -o yaml | kubectl apply -f -
```

### Rolling Update After Config Change

```bash
# ConfigMaps/Secrets mounted as volumes update automatically
# But environment variables do NOT update

# To force Pod restart after config change:
kubectl rollout restart deployment/myapp

# Or annotate deployment to trigger update
kubectl patch deployment myapp \
  -p '{"spec":{"template":{"metadata":{"annotations":{"config-version":"'$(date +%s)'"}}}}}'
```

---

## Managing ConfigMaps and Secrets

### View ConfigMaps and Secrets

```bash
# List ConfigMaps
kubectl get configmaps
kubectl get cm

# List Secrets
kubectl get secrets

# Describe
kubectl describe configmap app-config
kubectl describe secret app-secret

# View as YAML
kubectl get configmap app-config -o yaml
kubectl get secret app-secret -o yaml

# View specific key
kubectl get configmap app-config -o jsonpath='{.data.LOG_LEVEL}'
kubectl get secret app-secret -o jsonpath='{.data.password}' | base64 -d

# View all keys
kubectl get configmap app-config -o jsonpath='{.data}'
```

### Delete ConfigMaps and Secrets

```bash
# Delete ConfigMap
kubectl delete configmap app-config

# Delete Secret
kubectl delete secret app-secret

# Delete all in namespace
kubectl delete configmaps --all
kubectl delete secrets --all
```

---

## Immutable ConfigMaps and Secrets

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: immutable-config
data:
  APP_ENV: "production"
immutable: true  # Cannot be updated
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: immutable-secret
type: Opaque
stringData:
  password: "secret"
immutable: true  # Cannot be updated
```

**Benefits**:
- Protects from accidental updates
- Improves cluster performance (API server doesn't watch for changes)
- Use for production configs that shouldn't change

**Note**: Cannot modify immutable ConfigMap/Secret - must delete and recreate

---

## Best Practices

1. **Use ConfigMaps for non-sensitive data**: Database hosts, URLs, feature flags
2. **Use Secrets for sensitive data**: Passwords, tokens, certificates
3. **Mount as volumes for dynamic updates**: Use volumes when you need hot reload
4. **Use env vars for static config**: Use env vars when config won't change
5. **Enable encryption at rest**: Configure encryption for Secrets in etcd
6. **Limit Secret access**: Use RBAC to control who can read Secrets
7. **Don't log Secrets**: Ensure Secrets aren't logged or exposed
8. **Use stringData for convenience**: No need to base64 encode manually
9. **Use namespaces**: Isolate ConfigMaps/Secrets per environment
10. **Version your configs**: Use labels/annotations to track versions

---

## Exam Tips

1. **ConfigMap for non-sensitive**: Use ConfigMap for configuration
2. **Secret for sensitive**: Use Secret for passwords, tokens
3. **Base64 encoding**: Secrets are base64 encoded, not encrypted
4. **stringData shortcut**: Use stringData to avoid manual encoding
5. **envFrom**: Load all keys at once with envFrom
6. **Volume updates**: Mounted files update automatically (~60s delay)
7. **Env var static**: Environment variables don't update after Pod creation
8. **Create from literal**: `kubectl create configmap name --from-literal=key=value`
9. **Create from file**: `kubectl create configmap name --from-file=file.txt`
10. **secretKeyRef vs configMapKeyRef**: Use correct reference type

---

## Quick Commands Reference

```bash
# ConfigMaps
kubectl create configmap name --from-literal=key=value
kubectl create configmap name --from-file=file.txt
kubectl create configmap name --from-file=dir/
kubectl get configmaps
kubectl describe configmap name
kubectl get configmap name -o yaml
kubectl edit configmap name
kubectl delete configmap name

# Secrets
kubectl create secret generic name --from-literal=key=value
kubectl create secret generic name --from-file=file.txt
kubectl create secret tls name --cert=cert.crt --key=key.key
kubectl create secret docker-registry name --docker-server=server --docker-username=user --docker-password=pass
kubectl get secrets
kubectl describe secret name
kubectl get secret name -o yaml
kubectl get secret name -o jsonpath='{.data.key}' | base64 -d
kubectl delete secret name

# Usage in Pods
# As env var: configMapKeyRef / secretKeyRef
# All keys: envFrom with configMapRef / secretRef
# As volume: volumes.configMap / volumes.secret

# Update Pods after config change
kubectl rollout restart deployment/name
```

---

## Complete Example: Full Application Stack

```bash
# Step 1: Create ConfigMap for application config
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  app.properties: |
    server.port=8080
    logging.level=INFO
    feature.new-ui=true
  nginx.conf: |
    server {
        listen 80;
        location / {
            proxy_pass http://localhost:8080;
        }
    }
EOF

# Step 2: Create Secret for credentials
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
stringData:
  database-url: "postgresql://db.example.com:5432/mydb"
  database-password: "super-secret-pass"
  api-key: "abc123-api-key"
EOF

# Step 3: Create Deployment
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fullstack-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: fullstack
  template:
    metadata:
      labels:
        app: fullstack
    spec:
      containers:
      # Application container
      - name: app
        image: myapp:1.0
        ports:
        - containerPort: 8080
        env:
        # Individual values from ConfigMap
        - name: SERVER_PORT
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: server.port
        # Values from Secret
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: database-url
        - name: DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: database-password
        - name: API_KEY
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: api-key
        volumeMounts:
        - name: config
          mountPath: /config
          readOnly: true
      
      # Nginx sidecar
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
        volumeMounts:
        - name: nginx-config
          mountPath: /etc/nginx/conf.d/default.conf
          subPath: nginx.conf
      
      volumes:
      - name: config
        configMap:
          name: app-config
      - name: nginx-config
        configMap:
          name: app-config
EOF

# Step 4: Verify
kubectl get configmap app-config
kubectl get secret app-secret
kubectl get deployment fullstack-app
kubectl get pods -l app=fullstack

# Step 5: Test configuration
POD=$(kubectl get pod -l app=fullstack -o jsonpath='{.items[0].metadata.name}')
kubectl exec $POD -c app -- cat /config/app.properties
kubectl exec $POD -c app -- printenv | grep -E "DATABASE|API_KEY"

# Step 6: Update config and rollout
kubectl patch configmap app-config -p '{"data":{"server.port":"8081"}}'
kubectl rollout restart deployment fullstack-app
kubectl rollout status deployment fullstack-app

# Cleanup
kubectl delete deployment fullstack-app
kubectl delete configmap app-config
kubectl delete secret app-secret
```

---

## Related Topics

- [services.md](services.md) – Service discovery via environment variables
- [static_pods.md](static_pods.md) – Static Pods configuration
- Volumes – Persistent storage for configuration files
- RBAC – Access control for Secrets
- Encryption at Rest – Securing Secrets in etcd

[← Back to CKA Notes](../README.md)
