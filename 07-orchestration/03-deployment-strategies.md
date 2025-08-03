# Deployment Strategies

Deployment strategies are crucial for safely updating applications in production environments. In this lesson, we'll explore various deployment strategies and how to implement them effectively.

## 🎯 Deployment Strategy Overview

### Why Deployment Strategies Matter

Deployment strategies are essential because:
- **Zero Downtime**: Update applications without service interruption
- **Risk Mitigation**: Minimize the impact of failed deployments
- **Rollback Capability**: Quickly revert to previous versions
- **User Experience**: Maintain consistent service quality
- **Business Continuity**: Ensure critical services remain available

### Deployment Strategy Types

| Strategy           | Description                                       | Pros                             | Cons                       |
| ------------------ | ------------------------------------------------- | -------------------------------- | -------------------------- |
| **Rolling Update** | Gradually replace old pods with new ones          | Zero downtime, easy rollback     | Slower deployment          |
| **Blue-Green**     | Switch traffic between two identical environments | Fast switchover, easy rollback   | Requires double resources  |
| **Canary**         | Deploy to small subset first                      | Risk mitigation, gradual rollout | Complex monitoring         |
| **Recreate**       | Stop old version, deploy new version              | Simple, resource efficient       | Downtime during deployment |

## 🔄 Rolling Updates

### Kubernetes Rolling Updates

```yaml
# rolling-update-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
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
        image: my-app:v2
        ports:
        - containerPort: 3000
        readinessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
```

### Docker Swarm Rolling Updates

```yaml
# docker-compose-rolling.yml
version: '3.8'
services:
  my-app:
    image: my-app:v2
    deploy:
      replicas: 5
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
        failure_action: rollback
        monitor: 60s
        max_failure_ratio: 0.3
      rollback_config:
        parallelism: 1
        delay: 5s
        order: stop-first
    ports:
      - "3000:3000"
```

### Rolling Update Commands

```bash
# Update deployment
kubectl set image deployment/my-app-deployment my-app=my-app:v2

# Check rollout status
kubectl rollout status deployment/my-app-deployment

# Pause rollout
kubectl rollout pause deployment/my-app-deployment

# Resume rollout
kubectl rollout resume deployment/my-app-deployment

# Rollback to previous version
kubectl rollout undo deployment/my-app-deployment

# Rollback to specific version
kubectl rollout undo deployment/my-app-deployment --to-revision=2
```

## 🔵🟢 Blue-Green Deployment

### Blue-Green Strategy

```yaml
# blue-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-blue
  labels:
    version: blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
      version: blue
  template:
    metadata:
      labels:
        app: my-app
        version: blue
    spec:
      containers:
      - name: my-app
        image: my-app:v1
        ports:
        - containerPort: 3000

---
# green-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-green
  labels:
    version: green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
      version: green
  template:
    metadata:
      labels:
        app: my-app
        version: green
    spec:
      containers:
      - name: my-app
        image: my-app:v2
        ports:
        - containerPort: 3000

---
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  selector:
    app: my-app
    version: blue  # Switch to green for deployment
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
  type: LoadBalancer
```

### Blue-Green Switch Script

```bash
#!/bin/bash
# blue-green-switch.sh

CURRENT_VERSION=$(kubectl get service my-app-service -o jsonpath='{.spec.selector.version}')

if [ "$CURRENT_VERSION" = "blue" ]; then
    echo "Switching from Blue to Green..."
    kubectl patch service my-app-service -p '{"spec":{"selector":{"version":"green"}}}'
    echo "Traffic now routed to Green deployment"
else
    echo "Switching from Green to Blue..."
    kubectl patch service my-app-service -p '{"spec":{"selector":{"version":"blue"}}}'
    echo "Traffic now routed to Blue deployment"
fi
```

## 🐦 Canary Deployment

### Canary Strategy

```yaml
# canary-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-canary
  labels:
    app: my-app
    version: canary
spec:
  replicas: 1  # Small subset
  selector:
    matchLabels:
      app: my-app
      version: canary
  template:
    metadata:
      labels:
        app: my-app
        version: canary
    spec:
      containers:
      - name: my-app
        image: my-app:v2
        ports:
        - containerPort: 3000

---
# main-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-main
  labels:
    app: my-app
    version: main
spec:
  replicas: 4  # Majority of traffic
  selector:
    matchLabels:
      app: my-app
      version: main
  template:
    metadata:
      labels:
        app: my-app
        version: main
    spec:
      containers:
      - name: my-app
        image: my-app:v1
        ports:
        - containerPort: 3000
```

### Canary with Service Mesh

```yaml
# istio-virtual-service.yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: my-app-virtual-service
spec:
  hosts:
  - my-app.example.com
  http:
  - route:
    - destination:
        host: my-app-service
        subset: main
      weight: 90
    - destination:
        host: my-app-service
        subset: canary
      weight: 10
```

## 🔄 Recreate Strategy

### Recreate Deployment

```yaml
# recreate-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
spec:
  replicas: 3
  strategy:
    type: Recreate  # Stop all, then start new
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
        image: my-app:v2
        ports:
        - containerPort: 3000
```

## 🚀 Advanced Deployment Patterns

### Progressive Delivery

```yaml
# progressive-deployment.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: my-app-rollout
spec:
  replicas: 5
  strategy:
    canary:
      steps:
      - setWeight: 20
      - pause: {duration: 60s}
      - setWeight: 40
      - pause: {duration: 60s}
      - setWeight: 60
      - pause: {duration: 60s}
      - setWeight: 80
      - pause: {duration: 60s}
      - setWeight: 100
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
        image: my-app:v2
        ports:
        - containerPort: 3000
```

### A/B Testing Deployment

```yaml
# ab-test-deployment.yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: my-app-ab-test
spec:
  hosts:
  - my-app.example.com
  http:
  - match:
    - headers:
        user-agent:
          regex: ".*Chrome.*"
    route:
    - destination:
        host: my-app-service
        subset: version-a
      weight: 100
  - route:
    - destination:
        host: my-app-service
        subset: version-b
      weight: 100
```

## 📊 Deployment Monitoring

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
        image: my-app:v2
        ports:
        - containerPort: 3000
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        startupProbe:
          httpGet:
            path: /startup
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 30
```

### Deployment Monitoring

```bash
# Monitor deployment progress
kubectl rollout status deployment/my-app-deployment

# Check deployment history
kubectl rollout history deployment/my-app-deployment

# View deployment events
kubectl describe deployment my-app-deployment

# Monitor pod status
kubectl get pods -l app=my-app

# Check service endpoints
kubectl get endpoints my-app-service
```

## 🔧 Deployment Automation

### CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy Application
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Build image
      run: docker build -t my-app:${{ github.sha }} .
    
    - name: Push image
      run: |
        docker tag my-app:${{ github.sha }} my-registry/my-app:${{ github.sha }}
        docker push my-registry/my-app:${{ github.sha }}
    
    - name: Deploy to Kubernetes
      run: |
        kubectl set image deployment/my-app-deployment \
          my-app=my-registry/my-app:${{ github.sha }}
        kubectl rollout status deployment/my-app-deployment
```

### Automated Rollback

```bash
#!/bin/bash
# auto-rollback.sh

DEPLOYMENT_NAME="my-app-deployment"
HEALTH_CHECK_URL="http://my-app-service/health"
TIMEOUT=300  # 5 minutes

echo "Starting deployment monitoring..."

# Wait for deployment to complete
kubectl rollout status deployment/$DEPLOYMENT_NAME --timeout=${TIMEOUT}s

if [ $? -ne 0 ]; then
    echo "Deployment failed, rolling back..."
    kubectl rollout undo deployment/$DEPLOYMENT_NAME
    exit 1
fi

# Health check
for i in {1..30}; do
    if curl -f $HEALTH_CHECK_URL > /dev/null 2>&1; then
        echo "Health check passed"
        exit 0
    fi
    echo "Health check failed, attempt $i/30"
    sleep 10
done

echo "Health check failed, rolling back..."
kubectl rollout undo deployment/$DEPLOYMENT_NAME
exit 1
```

## 🎯 Real-world Examples

### E-commerce Application

```yaml
# ecommerce-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ecommerce-app
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2
      maxUnavailable: 1
  selector:
    matchLabels:
      app: ecommerce
  template:
    metadata:
      labels:
        app: ecommerce
    spec:
      containers:
      - name: ecommerce-app
        image: ecommerce:v2.1.0
        ports:
        - containerPort: 8080
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: url
        - name: REDIS_URL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: redis_url
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        readinessProbe:
          httpGet:
            path: /api/health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /api/health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
```

### Microservices Deployment

```yaml
# microservices-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
      - name: user-service
        image: user-service:v1.2.0
        ports:
        - containerPort: 3001
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: user-db-secret
              key: url
        readinessProbe:
          httpGet:
            path: /health
            port: 3001
          initialDelaySeconds: 5
          periodSeconds: 5

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
      - name: order-service
        image: order-service:v1.1.0
        ports:
        - containerPort: 3002
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: order-db-secret
              key: url
        readinessProbe:
          httpGet:
            path: /health
            port: 3002
          initialDelaySeconds: 5
          periodSeconds: 5
```

## 🔍 Troubleshooting

### Common Deployment Issues

1. **Deployment Stuck**: Check resource constraints and events
2. **Health Check Failures**: Verify endpoint availability
3. **Image Pull Errors**: Check image registry access
4. **Resource Exhaustion**: Monitor CPU and memory usage

### Debugging Commands

```bash
# Check deployment status
kubectl get deployments

# View deployment events
kubectl describe deployment my-app-deployment

# Check pod status
kubectl get pods -l app=my-app

# View pod logs
kubectl logs deployment/my-app-deployment

# Check service endpoints
kubectl get endpoints my-app-service

# Test service connectivity
kubectl run test-pod --image=busybox --rm -it -- wget -O- my-app-service
```

## 🎉 What's Next

You now understand various deployment strategies and how to implement them safely. In the next lesson, we'll explore service mesh patterns - advanced networking and observability patterns for microservices.

### Key Takeaways

- Rolling updates provide zero-downtime deployments
- Blue-green deployments offer fast rollback capability
- Canary deployments minimize risk with gradual rollout
- Health checks ensure deployment success
- Automation reduces human error
- Monitoring is crucial for deployment success

---

**Next**: [Service Mesh and Advanced Patterns](./04-service-mesh-patterns.md) 