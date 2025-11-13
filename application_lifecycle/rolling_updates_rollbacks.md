# Rolling Updates and Rollbacks

[← Back to CKA Notes](../README.md)

## Overview

Rolling updates allow you to update applications with zero downtime by incrementally replacing old Pods with new ones. Rollbacks enable you to revert to previous versions if issues occur. Kubernetes Deployments support different strategies for updating applications: **RollingUpdate** (default) and **Recreate**.

## Why Rolling Updates?

- **Zero downtime**: Update applications without service interruption
- **Gradual rollout**: Deploy changes incrementally to minimize risk
- **Easy rollback**: Revert to previous versions quickly if issues arise
- **Version control**: Track deployment history and revisions
- **Safety**: Detect failures early and halt updates automatically
- **Flexibility**: Control update speed and batch size

---

## Deployment Strategies

### 1. RollingUpdate (Default)

**How it works**: 
- Gradually replaces old Pods with new Pods
- Creates new Pods before terminating old ones
- Ensures minimum number of Pods are always available
- Zero downtime deployment

**Use case**: 
- Production applications requiring high availability
- Services that cannot tolerate downtime
- Most common strategy

**Parameters**:
- `maxUnavailable`: Maximum Pods that can be unavailable during update
- `maxSurge`: Maximum Pods that can be created above desired count

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1  # Max 1 Pod can be unavailable (33%)
      maxSurge: 1        # Max 1 extra Pod during update (33%)
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.19
        ports:
        - containerPort: 80
```

**Update process**:
```
Initial state: 3 Pods (v1.19)
[Pod-1:v1.19] [Pod-2:v1.19] [Pod-3:v1.19]

Step 1: Create 1 new Pod (maxSurge=1)
[Pod-1:v1.19] [Pod-2:v1.19] [Pod-3:v1.19] [Pod-4:v1.20]

Step 2: Terminate 1 old Pod (maxUnavailable=1)
[Pod-2:v1.19] [Pod-3:v1.19] [Pod-4:v1.20]

Step 3: Create another new Pod
[Pod-2:v1.19] [Pod-3:v1.19] [Pod-4:v1.20] [Pod-5:v1.20]

Step 4: Terminate another old Pod
[Pod-3:v1.19] [Pod-4:v1.20] [Pod-5:v1.20]

Step 5: Create final new Pod
[Pod-3:v1.19] [Pod-4:v1.20] [Pod-5:v1.20] [Pod-6:v1.20]

Step 6: Terminate final old Pod
[Pod-4:v1.20] [Pod-5:v1.20] [Pod-6:v1.20]

Final state: 3 Pods (v1.20)
```

### 2. Recreate

**How it works**:
- Terminates all existing Pods first
- Creates new Pods after all old Pods are deleted
- Causes downtime during update

**Use case**:
- Development/testing environments
- Applications that cannot run multiple versions simultaneously
- When downtime is acceptable
- Stateful applications with conflicts between versions

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-deployment
spec:
  replicas: 3
  strategy:
    type: Recreate  # All old Pods deleted before new Pods created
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
        image: myapp:1.0
        ports:
        - containerPort: 8080
```

**Update process**:
```
Initial state: 3 Pods (v1.0)
[Pod-1:v1.0] [Pod-2:v1.0] [Pod-3:v1.0]

Step 1: Terminate ALL old Pods
[] [] []

Step 2: No Pods running (DOWNTIME)
[] [] []

Step 3: Create ALL new Pods
[Pod-4:v2.0] [Pod-5:v2.0] [Pod-6:v2.0]

Final state: 3 Pods (v2.0)
```

---

## RollingUpdate Parameters

### maxUnavailable

**Definition**: Maximum number of Pods that can be unavailable during update

**Values**:
- **Absolute number**: `1`, `2`, `3` (exact number of Pods)
- **Percentage**: `25%`, `50%` (percentage of total replicas)
- **Default**: `25%`

**Examples**:
```yaml
# Absolute value
rollingUpdate:
  maxUnavailable: 2  # Max 2 Pods unavailable

# Percentage
rollingUpdate:
  maxUnavailable: 30%  # Max 30% of Pods unavailable

# If replicas=10 and maxUnavailable=30%
# Max unavailable = 10 * 30% = 3 Pods
```

### maxSurge

**Definition**: Maximum number of Pods that can be created above desired replica count

**Values**:
- **Absolute number**: `1`, `2`, `3`
- **Percentage**: `25%`, `50%`
- **Default**: `25%`

**Examples**:
```yaml
# Absolute value
rollingUpdate:
  maxSurge: 1  # Max 1 extra Pod during update

# Percentage
rollingUpdate:
  maxSurge: 50%  # Max 50% extra Pods

# If replicas=10 and maxSurge=50%
# Max surge = 10 * 50% = 5 Pods
# Maximum Pods during update = 10 + 5 = 15
```

### Parameter Combinations

```yaml
# Fast update (more aggressive)
rollingUpdate:
  maxUnavailable: 50%  # Half can be down
  maxSurge: 50%        # Create 50% extra

# Slow update (more conservative)
rollingUpdate:
  maxUnavailable: 1    # Only 1 Pod down at a time
  maxSurge: 1          # Only 1 extra Pod

# No downtime (safest)
rollingUpdate:
  maxUnavailable: 0    # No Pods can be unavailable
  maxSurge: 1          # Create new Pods first

# Minimum extra resources
rollingUpdate:
  maxUnavailable: 1    # Some downtime OK
  maxSurge: 0          # No extra Pods (replace in place)
```

---

## Performing Rolling Updates

### Update via kubectl set image

```bash
# Update container image
kubectl set image deployment/nginx-deployment nginx=nginx:1.20

# Update multiple containers
kubectl set image deployment/myapp \
  app=myapp:2.0 \
  sidecar=sidecar:1.5

# Update and record change
kubectl set image deployment/nginx-deployment nginx=nginx:1.20 --record

# Verify update
kubectl rollout status deployment/nginx-deployment
```

### Update via kubectl edit

```bash
# Edit deployment interactively
kubectl edit deployment nginx-deployment

# Change image version in editor:
# spec:
#   template:
#     spec:
#       containers:
#       - image: nginx:1.20  # Changed from 1.19

# Save and exit - update starts automatically
```

### Update via kubectl apply

```bash
# Modify YAML file
cat <<EOF > nginx-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.20  # Updated version
        ports:
        - containerPort: 80
EOF

# Apply changes
kubectl apply -f nginx-deployment.yaml

# Watch rollout
kubectl rollout status deployment/nginx-deployment
```

### Update via kubectl patch

```bash
# Patch image
kubectl patch deployment nginx-deployment \
  -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","image":"nginx:1.20"}]}}}}'

# Patch with JSON file
cat <<EOF > patch.json
{
  "spec": {
    "template": {
      "spec": {
        "containers": [
          {
            "name": "nginx",
            "image": "nginx:1.20"
          }
        ]
      }
    }
  }
}
EOF

kubectl patch deployment nginx-deployment --patch-file patch.json
```

---

## Monitoring Rollouts

### Check Rollout Status

```bash
# Watch rollout progress
kubectl rollout status deployment/nginx-deployment

# Output during rollout:
# Waiting for deployment "nginx-deployment" rollout to finish: 1 out of 3 new replicas have been updated...
# Waiting for deployment "nginx-deployment" rollout to finish: 2 out of 3 new replicas have been updated...
# Waiting for deployment "nginx-deployment" rollout to finish: 1 old replicas are pending termination...
# deployment "nginx-deployment" successfully rolled out

# Check with timeout
kubectl rollout status deployment/nginx-deployment --timeout=5m
```

### View Rollout History

```bash
# View revision history
kubectl rollout history deployment/nginx-deployment

# Output:
# REVISION  CHANGE-CAUSE
# 1         <none>
# 2         kubectl set image deployment/nginx-deployment nginx=nginx:1.20
# 3         kubectl set image deployment/nginx-deployment nginx=nginx:1.21

# View specific revision details
kubectl rollout history deployment/nginx-deployment --revision=2

# Output shows full deployment spec for that revision
```

### Watch Update in Real-time

```bash
# Watch Pods
kubectl get pods -l app=nginx --watch

# Watch ReplicaSets
kubectl get rs -l app=nginx --watch

# Watch deployment
kubectl get deployment nginx-deployment --watch

# Describe deployment (shows events)
kubectl describe deployment nginx-deployment
```

---

## Rollbacks

### Rollback to Previous Revision

```bash
# Rollback to previous revision (undo last update)
kubectl rollout undo deployment/nginx-deployment

# Verify rollback
kubectl rollout status deployment/nginx-deployment

# Check current image version
kubectl get deployment nginx-deployment -o jsonpath='{.spec.template.spec.containers[0].image}'
```

### Rollback to Specific Revision

```bash
# View revision history
kubectl rollout history deployment/nginx-deployment

# Rollback to specific revision
kubectl rollout undo deployment/nginx-deployment --to-revision=2

# Verify
kubectl rollout status deployment/nginx-deployment
```

### Rollback Process

```
Current state: Revision 3 (nginx:1.21)
[Pod-1:v1.21] [Pod-2:v1.21] [Pod-3:v1.21]

Command: kubectl rollout undo deployment/nginx-deployment --to-revision=1

Rollback to Revision 1 (nginx:1.19) begins:
[Pod-1:v1.21] [Pod-2:v1.21] [Pod-3:v1.21] [Pod-4:v1.19] (new Pod created)
[Pod-2:v1.21] [Pod-3:v1.21] [Pod-4:v1.19] (old Pod terminated)
[Pod-2:v1.21] [Pod-3:v1.21] [Pod-4:v1.19] [Pod-5:v1.19]
[Pod-3:v1.21] [Pod-4:v1.19] [Pod-5:v1.19]
[Pod-3:v1.21] [Pod-4:v1.19] [Pod-5:v1.19] [Pod-6:v1.19]
[Pod-4:v1.19] [Pod-5:v1.19] [Pod-6:v1.19]

Final state: Revision 4 (rolled back to v1.19)
```

---

## Pausing and Resuming Rollouts

### Pause Rollout

```bash
# Pause ongoing rollout
kubectl rollout pause deployment/nginx-deployment

# Make multiple changes while paused
kubectl set image deployment/nginx-deployment nginx=nginx:1.22
kubectl set resources deployment/nginx-deployment -c nginx --limits=cpu=200m,memory=512Mi

# Resume rollout (applies all changes at once)
kubectl rollout resume deployment/nginx-deployment

# Verify
kubectl rollout status deployment/nginx-deployment
```

**Use case**: 
- Apply multiple changes in single rollout
- Fix issues before continuing update
- Perform canary testing

---

## Revision History Limit

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  revisionHistoryLimit: 10  # Keep last 10 revisions (default)
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.19
```

```bash
# View how many old ReplicaSets are kept
kubectl get rs

# Clean up old ReplicaSets by reducing limit
kubectl patch deployment nginx-deployment -p '{"spec":{"revisionHistoryLimit":3}}'
```

---

## Practical Examples

### Example 1: Basic Rolling Update

```bash
# Create deployment
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: app
        image: nginx:1.19
        ports:
        - containerPort: 80
EOF

# Watch Pods
kubectl get pods -l app=webapp --watch

# In another terminal, perform update
kubectl set image deployment/webapp app=nginx:1.20 --record

# Monitor rollout
kubectl rollout status deployment/webapp

# View history
kubectl rollout history deployment/webapp

# Verify new version
kubectl get pods -l app=webapp -o jsonpath='{.items[0].spec.containers[0].image}'
```

### Example 2: Rollback After Failed Update

```bash
# Update to bad image (typo)
kubectl set image deployment/webapp app=nginx:1.999-bad --record

# Check rollout status
kubectl rollout status deployment/webapp
# Will show: "Waiting for deployment rollout to finish..."

# Check Pods - some will be in ImagePullBackOff
kubectl get pods -l app=webapp

# Rollback to previous version
kubectl rollout undo deployment/webapp

# Verify rollback
kubectl rollout status deployment/webapp
kubectl get pods -l app=webapp
```

### Example 3: Canary Deployment with Pause

```bash
# Create deployment
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: canary-app
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      app: canary
  template:
    metadata:
      labels:
        app: canary
        version: v1
    spec:
      containers:
      - name: app
        image: myapp:v1
EOF

# Start update but pause immediately
kubectl set image deployment/canary-app app=myapp:v2
kubectl rollout pause deployment/canary-app

# Check - only 1 Pod will be updated (maxSurge=1)
kubectl get pods -l app=canary -L version

# Test new version with subset of traffic
# ... perform tests ...

# If tests pass, resume rollout
kubectl rollout resume deployment/canary-app

# If tests fail, rollback
kubectl rollout undo deployment/canary-app
```

### Example 4: Recreate Strategy

```bash
# Deployment with Recreate strategy
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: database-app
spec:
  replicas: 1
  strategy:
    type: Recreate  # All old Pods deleted first
  selector:
    matchLabels:
      app: database
  template:
    metadata:
      labels:
        app: database
    spec:
      containers:
      - name: postgres
        image: postgres:13
        env:
        - name: POSTGRES_PASSWORD
          value: mysecretpassword
EOF

# Update database version
kubectl set image deployment/database-app postgres=postgres:14

# Watch - all Pods will be terminated before new ones start
kubectl get pods -l app=database --watch

# There will be a period with 0 Pods (downtime)
```

### Example 5: Fast vs Slow Rollout

```bash
# Fast rollout (aggressive)
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fast-rollout
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 50%  # 5 Pods can be down
      maxSurge: 50%        # Can create 5 extra Pods
  selector:
    matchLabels:
      app: fast
  template:
    metadata:
      labels:
        app: fast
    spec:
      containers:
      - name: nginx
        image: nginx:1.19
EOF

# Update - will complete quickly
kubectl set image deployment/fast-rollout nginx=nginx:1.20
time kubectl rollout status deployment/fast-rollout

---

# Slow rollout (conservative)
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: slow-rollout
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1    # Only 1 Pod down at a time
      maxSurge: 1          # Only 1 extra Pod
  selector:
    matchLabels:
      app: slow
  template:
    metadata:
      labels:
        app: slow
    spec:
      containers:
      - name: nginx
        image: nginx:1.19
EOF

# Update - will take longer
kubectl set image deployment/slow-rollout nginx=nginx:1.20
time kubectl rollout status deployment/slow-rollout
```

### Example 6: Multiple Changes in One Rollout

```bash
# Create deployment
kubectl create deployment multi-change --image=nginx:1.19 --replicas=3

# Pause rollout
kubectl rollout pause deployment/multi-change

# Make multiple changes
kubectl set image deployment/multi-change nginx=nginx:1.21
kubectl set resources deployment/multi-change -c nginx --limits=cpu=200m,memory=512Mi
kubectl set env deployment/multi-change MY_ENV=production

# Resume - all changes applied in single rollout
kubectl rollout resume deployment/multi-change

# Verify
kubectl rollout status deployment/multi-change
kubectl describe deployment multi-change
```

---

## Advanced Rollout Patterns

### Blue-Green Deployment

```bash
# Blue deployment (current production)
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: blue
  template:
    metadata:
      labels:
        app: myapp
        version: blue
    spec:
      containers:
      - name: app
        image: myapp:v1
---
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp
    version: blue  # Points to blue
  ports:
  - port: 80
    targetPort: 8080
EOF

# Green deployment (new version)
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: green
  template:
    metadata:
      labels:
        app: myapp
        version: green
    spec:
      containers:
      - name: app
        image: myapp:v2
EOF

# Test green deployment
kubectl port-forward deployment/app-green 8080:8080

# Switch traffic to green (instant cutover)
kubectl patch service myapp-service -p '{"spec":{"selector":{"version":"green"}}}'

# If issues, rollback to blue
kubectl patch service myapp-service -p '{"spec":{"selector":{"version":"blue"}}}'

# After verification, delete blue
kubectl delete deployment app-blue
```

### Canary Deployment

```bash
# Main deployment (90% of traffic)
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-main
spec:
  replicas: 9
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
        version: stable
    spec:
      containers:
      - name: app
        image: myapp:v1
EOF

# Canary deployment (10% of traffic)
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
        version: canary
    spec:
      containers:
      - name: app
        image: myapp:v2
EOF

# Service routes to both (90-10 split)
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp  # Selects both deployments
  ports:
  - port: 80
    targetPort: 8080
EOF

# Monitor canary metrics
# If canary is good, gradually increase replicas
kubectl scale deployment app-canary --replicas=3  # 25%
kubectl scale deployment app-main --replicas=6

# Eventually replace main with canary
kubectl set image deployment/app-main app=myapp:v2
kubectl delete deployment app-canary
```

---

## Troubleshooting

### Rollout Stuck/Hanging

```bash
# Check rollout status
kubectl rollout status deployment/myapp

# Describe deployment for events
kubectl describe deployment myapp

# Check Pods
kubectl get pods -l app=myapp

# Common causes:
# 1. ImagePullBackOff - wrong image name/tag
# 2. CrashLoopBackOff - application crashes on startup
# 3. Insufficient resources - not enough CPU/memory
# 4. Failed health checks - readiness/liveness probes failing

# Check Pod events
kubectl describe pod <pod-name>

# View logs
kubectl logs <pod-name>

# Rollback if needed
kubectl rollout undo deployment/myapp
```

### Image Pull Errors

```bash
# Check Pod status
kubectl get pods -l app=myapp

# Pod shows ImagePullBackOff or ErrImagePull
# Describe Pod to see error
kubectl describe pod <pod-name>

# Error examples:
# - "image not found"
# - "unauthorized: authentication required"
# - "manifest unknown"

# Fix and update
kubectl set image deployment/myapp app=correct-image:tag

# Or rollback
kubectl rollout undo deployment/myapp
```

### Application Crashes

```bash
# Pods show CrashLoopBackOff
kubectl get pods -l app=myapp

# Check logs
kubectl logs <pod-name>
kubectl logs <pod-name> --previous  # Previous container

# Check resource limits
kubectl describe pod <pod-name> | grep -A 5 Limits

# Rollback to stable version
kubectl rollout undo deployment/myapp
```

### Rollout Taking Too Long

```bash
# Check rollout progress
kubectl rollout status deployment/myapp

# Check events
kubectl get events --sort-by='.lastTimestamp' | grep myapp

# Possible causes:
# 1. minReadySeconds is set high
# 2. Readiness probe has long delays
# 3. maxSurge/maxUnavailable too conservative

# Speed up by adjusting strategy
kubectl patch deployment myapp -p '{"spec":{"strategy":{"rollingUpdate":{"maxSurge":"50%","maxUnavailable":"25%"}}}}'
```

### Cannot Rollback

```bash
# Check revision history
kubectl rollout history deployment/myapp

# If no history:
# - revisionHistoryLimit is 0
# - Deployment recently created

# Manually specify image
kubectl set image deployment/myapp app=previous-image:tag
```

---

## Best Practices

1. **Use RollingUpdate**: Default strategy for zero downtime
2. **Set appropriate limits**: Balance speed vs safety with maxSurge/maxUnavailable
3. **Use readiness probes**: Prevent routing traffic to non-ready Pods
4. **Record changes**: Use `--record` flag to track change-cause
5. **Test before production**: Validate updates in staging first
6. **Monitor rollouts**: Watch status and check for errors
7. **Keep revision history**: Set reasonable `revisionHistoryLimit` (5-10)
8. **Use health checks**: Configure liveness and readiness probes
9. **Gradual rollouts**: Start conservative, increase speed as confidence grows
10. **Have rollback plan**: Know how to quickly revert if issues occur

---

## Exam Tips

1. **Default strategy**: RollingUpdate is the default
2. **maxUnavailable default**: 25% of replicas
3. **maxSurge default**: 25% of replicas
4. **Rollback command**: `kubectl rollout undo`
5. **Check status**: `kubectl rollout status deployment/name`
6. **View history**: `kubectl rollout history deployment/name`
7. **Pause/resume**: `kubectl rollout pause/resume`
8. **Update image**: `kubectl set image deployment/name container=image:tag`
9. **Recreate strategy**: Causes downtime, all Pods deleted first
10. **Revision limit**: `revisionHistoryLimit` controls old ReplicaSets kept

---

## Quick Commands Reference

```bash
# Create deployment
kubectl create deployment nginx --image=nginx:1.19 --replicas=3

# Update image
kubectl set image deployment/nginx nginx=nginx:1.20
kubectl set image deployment/nginx nginx=nginx:1.20 --record

# Check rollout status
kubectl rollout status deployment/nginx
kubectl rollout status deployment/nginx --timeout=5m

# View rollout history
kubectl rollout history deployment/nginx
kubectl rollout history deployment/nginx --revision=2

# Rollback
kubectl rollout undo deployment/nginx
kubectl rollout undo deployment/nginx --to-revision=2

# Pause/resume
kubectl rollout pause deployment/nginx
kubectl rollout resume deployment/nginx

# Restart (rollout restart)
kubectl rollout restart deployment/nginx

# Watch updates
kubectl get pods -l app=nginx --watch
kubectl get deployment nginx --watch

# Edit deployment
kubectl edit deployment nginx
kubectl apply -f deployment.yaml

# Scale deployment
kubectl scale deployment nginx --replicas=5

# Delete deployment
kubectl delete deployment nginx
```

---

## Complete Example: Production Rollout

```bash
# Step 1: Create initial deployment
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: production-app
  labels:
    app: prod-app
spec:
  replicas: 5
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1    # Conservative
      maxSurge: 1
  selector:
    matchLabels:
      app: prod-app
  template:
    metadata:
      labels:
        app: prod-app
        version: v1.0
    spec:
      containers:
      - name: app
        image: myapp:v1.0
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "200m"
            memory: "256Mi"
        readinessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 15
          periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: prod-app-service
spec:
  selector:
    app: prod-app
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
EOF

# Step 2: Verify deployment
kubectl get deployment production-app
kubectl get pods -l app=prod-app
kubectl get svc prod-app-service

# Step 3: Perform rolling update
kubectl set image deployment/production-app app=myapp:v2.0 --record

# Step 4: Monitor rollout
kubectl rollout status deployment/production-app --watch

# Step 5: Watch Pods during update
kubectl get pods -l app=prod-app --watch

# Step 6: Check revision history
kubectl rollout history deployment/production-app

# Step 7: If issues occur, rollback
# kubectl rollout undo deployment/production-app

# Step 8: Verify new version
kubectl get deployment production-app -o jsonpath='{.spec.template.spec.containers[0].image}'
kubectl get pods -l app=prod-app -o jsonpath='{.items[*].spec.containers[0].image}' | tr ' ' '\n' | sort -u

# Step 9: Test application
kubectl port-forward deployment/production-app 8080:8080
# Test at http://localhost:8080

# Step 10: View final state
kubectl get all -l app=prod-app

# Cleanup (if needed)
kubectl delete deployment production-app
kubectl delete service prod-app-service
```

---

## Related Topics

- [daemonsets.md](daemonsets.md) – DaemonSet update strategies
- [static_pods.md](static_pods.md) – Static Pods (no rolling updates)
- Services – Load balancing during rolling updates
- Health Probes – Readiness and liveness probes for safe rollouts
- Horizontal Pod Autoscaler – Autoscaling during updates

[← Back to CKA Notes](../README.md)
