# Monitoring and Observability

Monitoring and observability are crucial for maintaining healthy containerized applications in production. In this lesson, we'll explore comprehensive monitoring strategies, tools, and best practices.

## 🎯 Monitoring and Observability Overview

### Why Monitoring Matters

Monitoring is essential because:
- **Proactive Problem Detection**: Identify issues before they impact users
- **Performance Optimization**: Understand application behavior and bottlenecks
- **Capacity Planning**: Plan for growth and resource needs
- **Incident Response**: Quickly diagnose and resolve issues
- **Business Metrics**: Track application success and user experience

### Observability Pillars

| Pillar      | Description                      | Tools                         |
| ----------- | -------------------------------- | ----------------------------- |
| **Metrics** | Numerical measurements over time | Prometheus, Grafana, Datadog  |
| **Logs**    | Structured event records         | ELK Stack, Fluentd, Loki      |
| **Traces**  | Request flow through services    | Jaeger, Zipkin, OpenTelemetry |

## 📊 Metrics Collection

### Container Metrics

```bash
# Docker container stats
docker stats

# Kubernetes pod metrics
kubectl top pods

# Node metrics
kubectl top nodes

# Custom metrics with cAdvisor
curl http://localhost:8080/api/v1.3/docker/
```

### Prometheus Configuration

```yaml
# prometheus-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
  namespace: monitoring
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
      evaluation_interval: 15s
    
    rule_files:
      - "alert.rules"
    
    scrape_configs:
      - job_name: 'kubernetes-pods'
        kubernetes_sd_configs:
          - role: pod
        relabel_configs:
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
            action: keep
            regex: true
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
            action: replace
            target_label: __metrics_path__
            regex: (.+)
          - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
            action: replace
            regex: ([^:]+)(?::\d+)?;(\d+)
            replacement: $1:$2
            target_label: __address__
          - source_labels: [__meta_kubernetes_namespace]
            action: replace
            target_label: kubernetes_namespace
          - source_labels: [__meta_kubernetes_pod_name]
            action: replace
            target_label: kubernetes_pod_name
```

### Application Metrics

```javascript
// Node.js application metrics
const prometheus = require('prom-client');

// Create metrics
const httpRequestDuration = new prometheus.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code']
});

const httpRequestsTotal = new prometheus.Counter({
  name: 'http_requests_total',
  help: 'Total number of HTTP requests',
  labelNames: ['method', 'route', 'status_code']
});

// Middleware to collect metrics
app.use((req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000;
    httpRequestDuration
      .labels(req.method, req.route?.path || req.path, res.statusCode)
      .observe(duration);
    httpRequestsTotal
      .labels(req.method, req.route?.path || req.path, res.statusCode)
      .inc();
  });
  
  next();
});

// Metrics endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', prometheus.register.contentType);
  res.end(await prometheus.register.metrics());
});
```

## 📝 Logging Strategies

### Structured Logging

```javascript
// Structured logging with Winston
const winston = require('winston');

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: { service: 'user-service' },
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' })
  ]
});

// Usage
logger.info('User login attempt', {
  userId: '12345',
  ip: '192.168.1.1',
  userAgent: 'Mozilla/5.0...',
  success: true
});

logger.error('Database connection failed', {
  error: error.message,
  stack: error.stack,
  database: 'postgres',
  host: 'db.example.com'
});
```

### Docker Logging

```yaml
# docker-compose with logging
version: '3.8'
services:
  my-app:
    image: my-app:latest
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    environment:
      - LOG_LEVEL=info
      - LOG_FORMAT=json

  fluentd:
    image: fluent/fluentd:v1.14
    volumes:
      - ./fluentd/conf:/fluentd/etc
      - /var/log:/var/log
    ports:
      - "24224:24224"
      - "24224:24224/udp"
```

### Kubernetes Logging

```yaml
# fluentd-daemonset.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: logging
spec:
  selector:
    matchLabels:
      name: fluentd
  template:
    metadata:
      labels:
        name: fluentd
    spec:
      serviceAccount: fluentd
      containers:
      - name: fluentd
        image: fluent/fluentd-kubernetes-daemonset:v1.14-debian-elasticsearch7-1
        env:
        - name: FLUENT_ELASTICSEARCH_HOST
          value: "elasticsearch.logging"
        - name: FLUENT_ELASTICSEARCH_PORT
          value: "9200"
        - name: FLUENT_ELASTICSEARCH_SCHEME
          value: "http"
        volumeMounts:
        - name: varlog
          mountPath: /var/log
        - name: varlibdockercontainers
          mountPath: /var/lib/docker/containers
          readOnly: true
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
```

## 🔍 Distributed Tracing

### OpenTelemetry Setup

```javascript
// OpenTelemetry instrumentation
const { NodeTracerProvider } = require('@opentelemetry/node');
const { SimpleSpanProcessor } = require('@opentelemetry/tracing');
const { JaegerExporter } = require('@opentelemetry/exporter-jaeger');
const { registerInstrumentations } = require('@opentelemetry/instrumentation');
const { HttpInstrumentation } = require('@opentelemetry/instrumentation-http');
const { ExpressInstrumentation } = require('@opentelemetry/instrumentation-express');

// Initialize tracing
const provider = new NodeTracerProvider();
const exporter = new JaegerExporter({
  endpoint: 'http://jaeger:14268/api/traces'
});

provider.addSpanProcessor(new SimpleSpanProcessor(exporter));
provider.register();

// Register instrumentations
registerInstrumentations({
  instrumentations: [
    new HttpInstrumentation(),
    new ExpressInstrumentation()
  ]
});
```

### Jaeger Configuration

```yaml
# jaeger-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jaeger
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jaeger
  template:
    metadata:
      labels:
        app: jaeger
    spec:
      containers:
      - name: jaeger
        image: jaegertracing/all-in-one:latest
        ports:
        - containerPort: 16686
          name: http-query
        - containerPort: 14268
          name: http-collector
        env:
        - name: COLLECTOR_OTLP_ENABLED
          value: "true"
        - name: COLLECTOR_ZIPKIN_HOST_PORT
          value: ":9411"
        - name: MEMORY_MAX_TRACES
          value: "50000"
```

## 📈 Monitoring Dashboards

### Grafana Dashboard

```json
{
  "dashboard": {
    "id": null,
    "title": "Container Metrics",
    "tags": ["containers", "kubernetes"],
    "timezone": "browser",
    "panels": [
      {
        "id": 1,
        "title": "CPU Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(container_cpu_usage_seconds_total{container!=\"\"}[5m])",
            "legendFormat": "{{pod}}"
          }
        ]
      },
      {
        "id": 2,
        "title": "Memory Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "container_memory_usage_bytes{container!=\"\"}",
            "legendFormat": "{{pod}}"
          }
        ]
      },
      {
        "id": 3,
        "title": "HTTP Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_requests_total[5m])",
            "legendFormat": "{{method}} {{route}}"
          }
        ]
      }
    ]
  }
}
```

### Alerting Rules

```yaml
# alert-rules.yaml
groups:
- name: container_alerts
  rules:
  - alert: HighCPUUsage
    expr: rate(container_cpu_usage_seconds_total{container!=""}[5m]) > 0.8
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage detected"
      description: "Container {{ $labels.pod }} has high CPU usage"

  - alert: HighMemoryUsage
    expr: (container_memory_usage_bytes{container!=""} / container_spec_memory_limit_bytes{container!=""}) > 0.9
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "High memory usage detected"
      description: "Container {{ $labels.pod }} is using more than 90% of memory"

  - alert: PodRestarting
    expr: increase(kube_pod_container_status_restarts_total[15m]) > 0
    for: 1m
    labels:
      severity: warning
    annotations:
      summary: "Pod is restarting frequently"
      description: "Pod {{ $labels.pod }} has restarted {{ $value }} times in the last 15 minutes"
```

## 🚨 Health Checks

### Application Health Checks

```javascript
// Health check endpoint
app.get('/health', (req, res) => {
  const health = {
    status: 'healthy',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    memory: process.memoryUsage(),
    checks: {}
  };

  // Database health check
  db.query('SELECT 1')
    .then(() => {
      health.checks.database = 'healthy';
    })
    .catch(err => {
      health.checks.database = 'unhealthy';
      health.status = 'unhealthy';
    })
    .finally(() => {
      // Redis health check
      redis.ping()
        .then(() => {
          health.checks.redis = 'healthy';
        })
        .catch(err => {
          health.checks.redis = 'unhealthy';
          health.status = 'unhealthy';
        })
        .finally(() => {
          res.status(health.status === 'healthy' ? 200 : 503)
            .json(health);
        });
    });
});

// Readiness check
app.get('/ready', (req, res) => {
  // Check if application is ready to receive traffic
  if (app.locals.ready) {
    res.status(200).json({ status: 'ready' });
  } else {
    res.status(503).json({ status: 'not ready' });
  }
});

// Liveness check
app.get('/live', (req, res) => {
  // Simple check to see if application is alive
  res.status(200).json({ status: 'alive' });
});
```

### Kubernetes Health Checks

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
        ports:
        - containerPort: 3000
        livenessProbe:
          httpGet:
            path: /live
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3
        startupProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 30
```

## 🔧 Monitoring Tools

### Prometheus Stack

```yaml
# prometheus-operator.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app-monitor
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: my-app
  endpoints:
  - port: metrics
    path: /metrics
    interval: 15s
    scrapeTimeout: 10s
```

### ELK Stack

```yaml
# elasticsearch-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: elasticsearch
  namespace: logging
spec:
  replicas: 3
  selector:
    matchLabels:
      app: elasticsearch
  template:
    metadata:
      labels:
        app: elasticsearch
    spec:
      containers:
      - name: elasticsearch
        image: docker.elastic.co/elasticsearch/elasticsearch:7.17.0
        env:
        - name: discovery.type
          value: single-node
        - name: ES_JAVA_OPTS
          value: "-Xms512m -Xmx512m"
        ports:
        - containerPort: 9200
        - containerPort: 9300
```

## 📊 Real-world Monitoring Examples

### E-commerce Application Monitoring

```yaml
# ecommerce-monitoring.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: ecommerce-monitor
spec:
  selector:
    matchLabels:
      app: ecommerce
  endpoints:
  - port: metrics
    path: /metrics
    interval: 15s
  - port: health
    path: /health
    interval: 30s
```

### Microservices Monitoring

```javascript
// Microservice monitoring
const express = require('express');
const prometheus = require('prom-client');

const app = express();

// Custom metrics
const orderProcessingDuration = new prometheus.Histogram({
  name: 'order_processing_duration_seconds',
  help: 'Time taken to process orders',
  labelNames: ['status', 'payment_method']
});

const activeUsers = new prometheus.Gauge({
  name: 'active_users_total',
  help: 'Number of active users'
});

// Business logic with metrics
app.post('/api/orders', async (req, res) => {
  const start = Date.now();
  
  try {
    const order = await processOrder(req.body);
    
    const duration = (Date.now() - start) / 1000;
    orderProcessingDuration
      .labels('success', order.paymentMethod)
      .observe(duration);
    
    res.json(order);
  } catch (error) {
    const duration = (Date.now() - start) / 1000;
    orderProcessingDuration
      .labels('error', req.body.paymentMethod)
      .observe(duration);
    
    res.status(500).json({ error: error.message });
  }
});

// Update active users metric
setInterval(() => {
  getActiveUsers().then(count => {
    activeUsers.set(count);
  });
}, 60000);
```

## 🔍 Troubleshooting

### Common Monitoring Issues

1. **High CPU Usage**: Check for infinite loops or inefficient algorithms
2. **Memory Leaks**: Monitor memory usage over time
3. **Slow Response Times**: Check database queries and external API calls
4. **High Error Rates**: Monitor application logs and error metrics

### Debugging Commands

```bash
# Check container resource usage
docker stats

# View container logs
docker logs container-name

# Check Kubernetes pod status
kubectl get pods -o wide

# View pod logs
kubectl logs pod-name

# Check node resources
kubectl top nodes

# View Prometheus targets
curl http://prometheus:9090/api/v1/targets

# Check Jaeger traces
curl http://jaeger:16686/api/services
```

## 🎉 What's Next

You now understand comprehensive monitoring and observability strategies. In the next lesson, we'll explore alternative container technologies - other container platforms and tools beyond Docker.

### Key Takeaways

- Metrics, logs, and traces provide complete observability
- Prometheus and Grafana are powerful monitoring tools
- Structured logging improves debugging capabilities
- Distributed tracing helps understand request flows
- Health checks ensure application reliability
- Alerting helps detect issues proactively

---

**Next**: [Alternative Container Technologies](./03-alternative-technologies.md) 