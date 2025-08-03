# Advanced Container Security

Container security is critical for protecting applications and data in production environments. In this lesson, we'll explore advanced security practices, vulnerability scanning, and enterprise security patterns.

## 🎯 Advanced Security Overview

### Enterprise Security Challenges

Advanced container security addresses:
- **Supply Chain Attacks**: Compromised base images and dependencies
- **Runtime Exploitation**: Advanced attack vectors and techniques
- **Compliance Requirements**: Industry-specific security standards
- **Zero-Day Vulnerabilities**: Unknown security flaws
- **Advanced Persistent Threats**: Sophisticated attack campaigns

### Advanced Security Threats

| Threat Type              | Description                       | Impact   |
| ------------------------ | --------------------------------- | -------- |
| **Container Escape**     | Breaking out of container to host | Critical |
| **Supply Chain Attacks** | Compromised base images           | High     |
| **Runtime Exploitation** | Exploiting running containers     | High     |
| **Network Attacks**      | Advanced network-based attacks    | Medium   |
| **Data Exfiltration**    | Stealing sensitive data           | High     |

## 🔒 Advanced Image Security

### Vulnerability Scanning

```bash
# Install Trivy
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# Scan image for vulnerabilities
trivy image my-app:latest

# Scan with severity filter
trivy image --severity HIGH,CRITICAL my-app:latest

# Scan with output format
trivy image --format json my-app:latest

# Scan with policy
trivy image --policy policy.yaml my-app:latest
```

### Grype Scanner

```bash
# Install Grype
curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sh

# Scan image
grype my-app:latest

# Scan with output format
grype my-app:latest -o json

# Scan with severity filter
grype my-app:latest --fail-on high
```

### Docker Scan

```bash
# Scan with Docker
docker scan my-app:latest

# Scan with specific options
docker scan --severity high my-app:latest

# Scan with output format
docker scan --format json my-app:latest
```

### Multi-stage Security Scanning

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Security scan stage
FROM builder AS security-scan
RUN npm audit --audit-level=high
RUN npm audit fix

# Production stage
FROM gcr.io/distroless/nodejs-debian11 AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
CMD ["dist/app.js"]
```

## 🛡️ Advanced Runtime Security

### AppArmor Profiles

```bash
# Run with AppArmor profile
docker run -d \
  --security-opt apparmor=docker-default \
  my-app:latest

# Custom AppArmor profile
cat > my-profile << EOF
#include <tunables/global>
profile my-app flags=(attach_disconnected) {
  #include <abstractions/base>
  #include <abstractions/nodejs>
  
  /app/** r,
  /app/node_modules/** r,
  
  # Deny access to sensitive files
  deny /etc/passwd r,
  deny /etc/shadow r,
}
EOF

docker run -d \
  --security-opt apparmor=my-profile \
  my-app:latest
```

### SELinux

```bash
# Run with SELinux labels
docker run -d \
  --security-opt label=type:container_runtime_t \
  my-app:latest

# Custom SELinux context
docker run -d \
  --security-opt label=user:system_u \
  --security-opt label=role:system_r \
  --security-opt label=type:container_t \
  my-app:latest
```

### Seccomp Profiles

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64"],
  "syscalls": [
    {
      "names": ["read", "write", "exit", "exit_group"],
      "action": "SCMP_ACT_ALLOW"
    },
    {
      "names": ["socket", "bind", "listen", "accept"],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
```

```bash
# Run with custom seccomp profile
docker run -d \
  --security-opt seccomp=profile.json \
  my-app:latest
```

## 🔐 Advanced Secrets Management

### HashiCorp Vault Integration

```yaml
# vault-config.yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-app-secret
  annotations:
    vault.hashicorp.com/agent-inject: "true"
    vault.hashicorp.com/agent-inject-secret-db-password: "secret/data/my-app"
type: Opaque
```

### AWS Secrets Manager

```yaml
# aws-secrets.yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-app-secret
  annotations:
    aws-secrets-manager.aws.com/secret-name: "my-app/database"
type: Opaque
```

### Kubernetes External Secrets

```yaml
# external-secret.yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: my-app-secret
spec:
  secretStoreRef:
    name: vault-backend
    kind: SecretStore
  target:
    name: my-app-secret
  data:
  - secretKey: database-url
    remoteRef:
      key: my-app/database-url
```

## 🌐 Advanced Network Security

### Network Policies

```yaml
# network-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: my-app-network-policy
spec:
  podSelector:
    matchLabels:
      app: my-app
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 3000
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: database
    ports:
    - protocol: TCP
      port: 5432
```

### Container Network Security

```bash
# Run container with network security
docker run -d \
  --network my-secure-network \
  --cap-drop=NET_RAW \
  --security-opt=no-new-privileges \
  my-app:latest

# Use custom network with security
docker network create \
  --driver bridge \
  --internal \
  --opt com.docker.network.bridge.enable_icc=false \
  secure-network
```

## 🔍 Advanced Security Monitoring

### Runtime Security Monitoring

```bash
# Monitor container processes
docker exec container-name ps aux

# Check container capabilities
docker exec container-name cat /proc/1/status | grep CapEff

# Monitor file changes
docker exec container-name find / -type f -mtime -1

# Check network connections
docker exec container-name netstat -tuln

# Monitor system calls
docker exec container-name strace -p 1
```

### Security Scanning Tools

```bash
# Runtime security scan
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image my-app:latest

# Container runtime security
docker run --rm --privileged \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nicolaka/netshoot:latest

# Security audit
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy fs /path/to/container
```

## 🚀 Security Automation

### CI/CD Security Pipeline

```yaml
# .github/workflows/security.yml
name: Security Scan
on: [push, pull_request]
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Build image
      run: docker build -t my-app .
    
    - name: Run Trivy scan
      run: |
        docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
          aquasec/trivy image my-app
    
    - name: Run Grype scan
      run: |
        docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
          anchore/grype my-app
    
    - name: Run Docker scan
      run: docker scan my-app
    
    - name: Run security tests
      run: |
        docker run --rm my-app npm audit
        docker run --rm my-app npm audit fix
```

### Automated Security Checks

```bash
#!/bin/bash
# advanced-security-check.sh

# Build image
docker build -t my-app .

# Run comprehensive security scans
echo "Running Trivy scan..."
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image --severity HIGH,CRITICAL my-app

echo "Running Grype scan..."
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  anchore/grype my-app

echo "Running Docker scan..."
docker scan my-app

echo "Running npm audit..."
docker run --rm my-app npm audit --audit-level=high

echo "Running security tests..."
docker run --rm my-app npm run test:security
```

## 🎯 Enterprise Security Examples

### Secure Microservices Architecture

```yaml
# secure-microservices.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: secure-app
  template:
    metadata:
      labels:
        app: secure-app
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      containers:
      - name: secure-app
        image: secure-app:latest
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop:
            - ALL
        ports:
        - containerPort: 3000
        volumeMounts:
        - name: tmp
          mountPath: /tmp
      volumes:
      - name: tmp
        emptyDir: {}
```

### Compliance-Ready Container

```dockerfile
# compliance-ready.Dockerfile
FROM gcr.io/distroless/nodejs-debian11 AS production

# Add compliance metadata
LABEL org.opencontainers.image.title="Secure Application"
LABEL org.opencontainers.image.description="Compliance-ready container"
LABEL org.opencontainers.image.vendor="My Company"
LABEL org.opencontainers.image.version="1.0.0"
LABEL org.opencontainers.image.revision="abc123"

# Set security context
USER 1000:1000

WORKDIR /app

# Copy application
COPY --chown=1000:1000 dist/ ./dist/

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD ["node", "healthcheck.js"]

EXPOSE 3000
CMD ["node", "dist/app.js"]
```

## 🔍 Advanced Security Testing

### Container Security Testing

```bash
# Run security tests
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image my-app:latest

# Run with specific checks
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image --severity HIGH,CRITICAL my-app:latest

# Test for privilege escalation
docker run --rm --privileged \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nicolaka/netshoot:latest

# Test container breakout
docker run --rm --privileged \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nicolaka/netshoot:latest
```

### Penetration Testing

```bash
# Run penetration tests
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image --format json my-app:latest

# Test for common vulnerabilities
docker run --rm my-app:latest \
  npm audit --audit-level=high

# Test for secrets in images
docker run --rm my-app:latest \
  find / -name "*.key" -o -name "*.pem" -o -name "*.env"
```

## 🎯 Security Checklist

### Advanced Security Checklist

- [ ] Implement vulnerability scanning in CI/CD
- [ ] Use advanced security profiles (AppArmor, SELinux, Seccomp)
- [ ] Implement network policies and segmentation
- [ ] Set up automated security monitoring
- [ ] Use enterprise secrets management
- [ ] Implement compliance and audit logging
- [ ] Regular security assessments and penetration testing
- [ ] Advanced threat detection and response

### Enterprise Security Checklist

- [ ] Compliance with industry standards (SOC2, PCI-DSS, HIPAA)
- [ ] Advanced monitoring and alerting
- [ ] Incident response procedures
- [ ] Security training and awareness
- [ ] Regular security audits
- [ ] Advanced threat intelligence
- [ ] Zero-trust security model
- [ ] Security automation and orchestration

## 🔍 Troubleshooting

### Advanced Security Issues

1. **AppArmor/SELinux Conflicts**: Check security policy compatibility
2. **Seccomp Profile Errors**: Verify system call permissions
3. **Network Policy Violations**: Check network policy configuration
4. **Vulnerability Scan Failures**: Update scanning tools and policies

### Advanced Security Debugging

```bash
# Check AppArmor status
docker inspect container-name | grep -A 10 "AppArmorProfile"

# Check SELinux context
docker inspect container-name | grep -A 10 "SecurityOpt"

# Check Seccomp profile
docker inspect container-name | grep -A 10 "SeccompProfile"

# Check network policies
kubectl get networkpolicies
kubectl describe networkpolicy my-app-network-policy
```

## 🎉 What's Next

You now understand advanced container security practices. In the next lesson, we'll explore monitoring and observability - how to monitor and troubleshoot containerized applications.

### Key Takeaways

- Advanced security requires multiple layers of protection
- Vulnerability scanning is essential for production
- Enterprise security requires compliance and audit capabilities
- Security automation improves consistency and reduces human error
- Advanced monitoring detects sophisticated threats
- Security testing validates protection measures

---

**Next**: [Monitoring and Observability](./02-monitoring-observability.md) 