# Production Best Practices

This lesson covers essential best practices for deploying and managing containers in production environments. We'll focus on operational excellence, monitoring, and deployment strategies.

## 🎯 Production Readiness

### Production Checklist

Before deploying to production, ensure:

- [ ] **Security**: Non-root users, read-only filesystems, minimal base images
- [ ] **Monitoring**: Health checks, logging, metrics collection
- [ ] **Resource Management**: CPU, memory, and storage limits
- [ ] **Networking**: Proper network isolation and security
- [ ] **Data Management**: Persistent storage and backup strategies
- [ ] **CI/CD**: Automated testing and deployment pipelines
- [ ] **Documentation**: Clear documentation and runbooks

## 📊 Monitoring and Observability

### Health Checks

```dockerfile
# HTTP health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1

# Custom health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD /app/health-check.sh
```

### Logging

```dockerfile
# Configure logging
ENV NODE_ENV=production
ENV LOG_LEVEL=info

# Use structured logging
CMD ["node", "-r", "pino-pretty", "app.js"]
```

### Metrics Collection

```bash
# Expose metrics endpoint
EXPOSE 3000 9090

# Use Prometheus metrics
ENV METRICS_PORT=9090
```

## 🚀 Deployment Strategies

### Blue-Green Deployment

```yaml
# docker-compose.yml
version: '3.8'
services:
  app-blue:
    image: my-app:blue
    ports:
      - "8080:3000"
  
  app-green:
    image: my-app:green
    ports:
      - "8081:3000"
```

### Rolling Updates

```bash
# Update with zero downtime
docker service update --image my-app:v2 my-app-service

# Update with specific parameters
docker service update \
  --image my-app:v2 \
  --update-parallelism 2 \
  --update-delay 10s \
  my-app-service
```

## 💾 Resource Management

### Resource Limits

```yaml
# docker-compose.yml
version: '3.8'
services:
  my-app:
    image: my-app:latest
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M
```

### Kubernetes Resource Management

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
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
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

## 🔄 Auto-scaling

### Docker Swarm Auto-scaling

```bash
# Scale service based on CPU usage
docker service update \
  --replicas-max 10 \
  --replicas-min 2 \
  my-app-service
```

### Kubernetes HPA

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
    name: my-app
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

## 📈 Performance Optimization

### Container Optimization

```dockerfile
# Multi-stage build for production
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:16-alpine AS production
RUN adduser -S nodejs
WORKDIR /app
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist
USER nodejs
EXPOSE 3000
CMD ["node", "dist/app.js"]
```

### Database Optimization

```yaml
# postgres-production.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:13
        env:
        - name: POSTGRES_DB
          value: myapp
        - name: POSTGRES_USER
          value: user
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: postgres-storage
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
```

## 🔍 Troubleshooting

### Common Production Issues

1. **High Memory Usage**: Check for memory leaks and optimize
2. **Slow Response Times**: Monitor database queries and external calls
3. **Service Unavailability**: Check health checks and network connectivity
4. **Data Loss**: Verify backup strategies and data persistence

### Debugging Commands

```bash
# Check service status
docker service ls
docker service ps my-app-service

# View service logs
docker service logs my-app-service

# Check resource usage
docker stats

# Inspect service configuration
docker service inspect my-app-service
```

## 🚨 Incident Response

### Monitoring and Alerting

```yaml
# prometheus-alerts.yaml
groups:
- name: production_alerts
  rules:
  - alert: HighCPUUsage
    expr: rate(container_cpu_usage_seconds_total[5m]) > 0.8
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage detected"
      description: "Container {{ $labels.pod }} has high CPU usage"

  - alert: HighMemoryUsage
    expr: (container_memory_usage_bytes / container_spec_memory_limit_bytes) > 0.9
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "High memory usage detected"
      description: "Container {{ $labels.pod }} is using more than 90% of memory"
```

### Backup and Recovery

```bash
#!/bin/bash
# backup-script.sh

# Backup database
docker exec postgres pg_dump -U user myapp > backup.sql

# Backup volumes
docker run --rm -v my-app-data:/data -v $(pwd):/backup \
  alpine tar czf /backup/data-backup.tar.gz -C /data .

# Backup configuration
cp docker-compose.yml backup/
cp .env backup/
```

## 🎯 Production Checklist

### Pre-deployment Checklist

- [ ] Security scanning completed
- [ ] Performance testing passed
- [ ] Resource limits configured
- [ ] Monitoring and alerting set up
- [ ] Backup strategy implemented
- [ ] Documentation updated
- [ ] Rollback plan prepared

### Post-deployment Checklist

- [ ] Health checks passing
- [ ] Metrics collection working
- [ ] Logs being captured
- [ ] Performance within expected ranges
- [ ] Security monitoring active
- [ ] Backup jobs running successfully

## 🎉 What's Next

You now understand production best practices for containerized applications. This completes the course! You have learned:

### Course Summary

- **Container Fundamentals**: Linux kernel features and container concepts
- **Docker Mastery**: Images, containers, CLI, and Dockerfiles
- **Optimization**: Minimal images, security hardening, and performance
- **Advanced Features**: Volumes, networking, and development containers
- **Orchestration**: Kubernetes, deployment strategies, and service mesh
- **Production Practices**: Security, monitoring, and deployment strategies

### Next Steps

1. **Practice**: Build and deploy real applications using containers
2. **Explore**: Dive deeper into Kubernetes and advanced orchestration
3. **Specialize**: Focus on specific areas like security or monitoring
4. **Community**: Join container communities and contribute to open source

### Resources

- **Official Documentation**: [Docker Docs](https://docs.docker.com/), [Kubernetes Docs](https://kubernetes.io/docs/)
- **Community**: Docker Community Forums, Kubernetes Slack
- **Books**: "Docker in Action", "Kubernetes in Action"
- **Courses**: Advanced Kubernetes, Service Mesh, Cloud Native

---

**Congratulations on completing the Complete Container Course!** 🎉 