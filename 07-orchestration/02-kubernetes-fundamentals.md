# Kubernetes Fundamentals

Kubernetes is the most popular container orchestration platform, designed to automate the deployment, scaling, and management of containerized applications. In this lesson, we'll explore the fundamental concepts and components of Kubernetes.

## 🎯 What Is Kubernetes?

### The Problem Kubernetes Solves

Managing containers at scale presents challenges:
- **Service Discovery**: How containers find each other
- **Load Balancing**: Distributing traffic across containers
- **Scaling**: Adding/removing containers based on demand
- **Rolling Updates**: Updating applications without downtime
- **Resource Management**: Efficiently using cluster resources
- **High Availability**: Ensuring services stay running

### Kubernetes Solution

Kubernetes provides:
- **Automated Deployment**: Deploy applications easily
- **Auto-scaling**: Scale based on demand
- **Self-healing**: Restart failed containers
- **Load Balancing**: Distribute traffic automatically
- **Rolling Updates**: Update without downtime
- **Resource Management**: Efficient resource allocation

## 🏗️ Kubernetes Architecture

### Cluster Components

```
┌─────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                      │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐    ┌─────────────────┐              │
│  │   Control Plane │    │   Worker Nodes  │              │
│  │                 │    │                 │              │
│  │ • API Server    │    │ • Kubelet       │              │
│  │ • etcd          │    │ • Container     │              │
│  │ • Scheduler     │    │   Runtime       │              │
│  │ • Controller    │    │ • Kube-proxy    │              │
│  │   Manager       │    │                 │              │
│  └─────────────────┘    └─────────────────┘              │
└─────────────────────────────────────────────────────────────┘
```

### Control Plane Components

| Component              | Purpose                     |
| ---------------------- | --------------------------- |
| **API Server**         | Central communication hub   |
| **etcd**               | Distributed key-value store |
| **Scheduler**          | Assigns pods to nodes       |
| **Controller Manager** | Manages cluster state       |

### Worker Node Components

| Component             | Purpose                              |
| --------------------- | ------------------------------------ |
| **Kubelet**           | Manages containers on node           |
| **Container Runtime** | Runs containers (Docker, containerd) |
| **Kube-proxy**        | Network proxy and load balancer      |

## 📦 Core Concepts

### Pods

Pods are the smallest deployable units in Kubernetes:

```yaml
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app-pod
  labels:
    app: my-app
spec:
  containers:
  - name: my-app
    image: my-app:latest
    ports:
    - containerPort: 3000
```

### Deployments

Deployments manage the desired state of your application:

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-app:latest
        ports:
        - containerPort: 3000
```

### Services

Services provide stable network endpoints:

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  selector:
    app: my-app
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
  type: LoadBalancer
```

## 🚀 Basic Kubernetes Operations

### Creating Resources

```bash
# Create a pod
kubectl apply -f pod.yaml

# Create a deployment
kubectl apply -f deployment.yaml

# Create a service
kubectl apply -f service.yaml
```

### Managing Resources

```bash
# List pods
kubectl get pods

# List deployments
kubectl get deployments

# List services
kubectl get services

# Get detailed information
kubectl describe pod my-app-pod

# View logs
kubectl logs my-app-pod
```

### Scaling Applications

```bash
# Scale deployment
kubectl scale deployment my-app-deployment --replicas=5

# Auto-scale deployment
kubectl autoscale deployment my-app-deployment --min=2 --max=10 --cpu-percent=80
```

## 🎯 Resource Types

### Workload Resources

| Resource        | Purpose                                 |
| --------------- | --------------------------------------- |
| **Pod**         | Single container or group of containers |
| **Deployment**  | Manages replicas of pods                |
| **ReplicaSet**  | Ensures desired number of pods          |
| **StatefulSet** | Manages stateful applications           |
| **DaemonSet**   | Runs pod on every node                  |
| **Job**         | Runs one-time tasks                     |
| **CronJob**     | Runs scheduled jobs                     |

### Network Resources

| Resource          | Purpose                            |
| ----------------- | ---------------------------------- |
| **Service**       | Exposes pods internally/externally |
| **Ingress**       | Manages external access            |
| **NetworkPolicy** | Controls network traffic           |

### Storage Resources

| Resource                  | Purpose                      |
| ------------------------- | ---------------------------- |
| **PersistentVolume**      | Storage provisioned by admin |
| **PersistentVolumeClaim** | Storage request by user      |
| **StorageClass**          | Dynamic storage provisioning |

## 🔧 Configuration Management

### ConfigMaps

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-app-config
data:
  database_url: "postgres://user:pass@db:5432/myapp"
  redis_url: "redis://redis:6379"
  environment: "production"
```

### Secrets

```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-app-secret
type: Opaque
data:
  username: dXNlcm5hbWU=  # base64 encoded
  password: cGFzc3dvcmQ=  # base64 encoded
```

### Using ConfigMaps and Secrets

```yaml
# deployment-with-config.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-app:latest
        env:
        - name: DATABASE_URL
          valueFrom:
            configMapKeyRef:
              name: my-app-config
              key: database_url
        - name: USERNAME
          valueFrom:
            secretKeyRef:
              name: my-app-secret
              key: username
        ports:
        - containerPort: 3000
```

## 🌐 Networking

### Service Types

```yaml
# ClusterIP (default)
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 3000

# NodePort
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 3000
    nodePort: 30000

# LoadBalancer
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 3000
```

### Ingress

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-app-service
            port:
              number: 80
```

## 💾 Storage

### Persistent Volumes

```yaml
# pv.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-app-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data"
```

### Persistent Volume Claims

```yaml
# pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-app-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```

### Using Storage in Pods

```yaml
# pod-with-storage.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app-pod
spec:
  containers:
  - name: my-app
    image: my-app:latest
    volumeMounts:
    - name: my-app-storage
      mountPath: /app/data
  volumes:
  - name: my-app-storage
    persistentVolumeClaim:
      claimName: my-app-pvc
```

## 🔍 Monitoring and Debugging

### Health Checks

```yaml
# deployment-with-health-checks.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-app:latest
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
        ports:
        - containerPort: 3000
```

### Resource Limits

```yaml
# deployment-with-resources.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-app:latest
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
        ports:
        - containerPort: 3000
```

## 🚀 Advanced Features

### Rolling Updates

```bash
# Update deployment
kubectl set image deployment/my-app-deployment my-app=my-app:v2

# Check rollout status
kubectl rollout status deployment/my-app-deployment

# Rollback to previous version
kubectl rollout undo deployment/my-app-deployment
```

### Horizontal Pod Autoscaler

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

### Namespaces

```bash
# Create namespace
kubectl create namespace my-app

# Apply resources to namespace
kubectl apply -f deployment.yaml -n my-app

# List resources in namespace
kubectl get pods -n my-app
```

## 🎯 Real-world Examples

### Multi-tier Application

```yaml
# frontend-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: frontend:latest
        ports:
        - containerPort: 80

---
# backend-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: backend:latest
        ports:
        - containerPort: 3000

---
# database-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: database-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: database
  template:
    metadata:
      labels:
        app: database
    spec:
      containers:
      - name: database
        image: postgres:13
        ports:
        - containerPort: 5432
```

## 🔍 Troubleshooting

### Common Issues

1. **Pod Not Starting**: Check events and logs
2. **Service Not Accessible**: Verify selectors and ports
3. **Storage Issues**: Check PVC and PV status
4. **Network Problems**: Verify service configuration

### Debugging Commands

```bash
# Check pod status
kubectl get pods

# View pod events
kubectl describe pod my-app-pod

# View pod logs
kubectl logs my-app-pod

# Execute command in pod
kubectl exec -it my-app-pod -- /bin/bash

# Check service endpoints
kubectl get endpoints my-app-service
```

## 🎉 What's Next

You now understand Kubernetes fundamentals. In the next lesson, we'll explore deployment strategies - how to safely update applications in Kubernetes.

### Key Takeaways

- Kubernetes automates container orchestration
- Pods are the smallest deployable units
- Deployments manage application state
- Services provide network access
- ConfigMaps and Secrets manage configuration
- Health checks ensure application reliability
- Resource limits prevent resource exhaustion

---

**Next**: [Deployment Strategies](./03-deployment-strategies.md) 