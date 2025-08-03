# Security Hardening

Container security is crucial for production environments. In this lesson, we'll explore basic security techniques to harden your containers and reduce vulnerabilities.

## 🎯 Basic Security Overview

### Why Security Matters

Container security is essential because:
- **Attack Surface**: Containers can be compromised
- **Data Protection**: Sensitive data must be secured
- **Compliance**: Many industries require security standards
- **Reputation**: Security breaches damage trust
- **Cost**: Security incidents are expensive

### Common Security Issues

| Issue                     | Description                             | Impact |
| ------------------------- | --------------------------------------- | ------ |
| **Running as Root**       | Container runs with elevated privileges | High   |
| **Large Attack Surface**  | Unnecessary packages and tools          | Medium |
| **Hardcoded Secrets**     | Passwords and keys in images            | High   |
| **Outdated Images**       | Vulnerable base images                  | High   |
| **Excessive Permissions** | More capabilities than needed           | Medium |

## 🔒 Basic Security Practices

### Non-root User

Always run containers as non-root users:

```dockerfile
# Create non-root user
FROM node:16-alpine
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

WORKDIR /app

# Copy files with proper ownership
COPY --chown=nodejs:nodejs package*.json ./
RUN npm ci --only=production

COPY --chown=nodejs:nodejs . .

# Switch to non-root user
USER nodejs

EXPOSE 3000
CMD ["node", "app.js"]
```

### Python Non-root User

```dockerfile
FROM python:3.9-slim
RUN useradd --create-home --shell /bin/bash app

WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

COPY --chown=app:app . .

USER app
ENV PATH=/home/app/.local/bin:$PATH

EXPOSE 8000
CMD ["python", "app.py"]
```

### Go Non-root User

```dockerfile
FROM golang:1.19-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o main .

FROM alpine:latest
RUN adduser -D -s /bin/sh app
WORKDIR /app
COPY --from=builder /app/main .
USER app
EXPOSE 8080
CMD ["./main"]
```

## 🛡️ Security Options

### Basic Security Flags

```bash
# Run container with basic security options
docker run -d \
  --security-opt=no-new-privileges \
  --read-only \
  --tmpfs /tmp \
  my-app:latest
```

### Capability Management

```bash
# Drop unnecessary capabilities
docker run -d \
  --cap-drop=ALL \
  --cap-add=CHOWN \
  --cap-add=SETGID \
  --cap-add=SETUID \
  my-app:latest
```

### Read-only Filesystem

```bash
# Run with read-only root filesystem
docker run -d \
  --read-only \
  --tmpfs /tmp \
  --tmpfs /var/tmp \
  my-app:latest
```

## 🔐 Secrets Management

### Environment Variables

```dockerfile
# Use build args for secrets
FROM node:16-alpine
ARG DATABASE_URL
ARG API_KEY
ENV DATABASE_URL=$DATABASE_URL
ENV API_KEY=$API_KEY

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .

USER node
EXPOSE 3000
CMD ["node", "app.js"]
```

### Docker Secrets (Swarm)

```bash
# Create secret
echo "my-secret-password" | docker secret create db_password -

# Use secret in service
docker service create \
  --secret db_password \
  --name my-app \
  my-app:latest
```

## 🏗️ Secure Image Building

### Minimal Base Images

```dockerfile
# Use minimal base images
FROM alpine:3.19

# Install only necessary packages
RUN apk add --no-cache nodejs npm

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
```

### Multi-stage Security

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:16-alpine AS production
RUN adduser -S nodejs
WORKDIR /app
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist
USER nodejs
EXPOSE 3000
CMD ["node", "dist/app.js"]
```

### .dockerignore

```dockerignore
# Exclude sensitive files
.env
.env.local
.env.production
*.key
*.pem
secrets/
.git/
node_modules/
```

## 🔍 Basic Security Checks

### Image Inspection

```bash
# Check image layers
docker history my-app:latest

# Inspect image details
docker inspect my-app:latest

# Check for secrets in image
docker run --rm my-app:latest find / -name "*.key" -o -name "*.pem"
```

### Runtime Security

```bash
# Check running processes
docker exec container-name ps aux

# Check file permissions
docker exec container-name ls -la /

# Check network connections
docker exec container-name netstat -tuln
```

## 🚫 Security Anti-patterns

### Avoid Running as Root

```dockerfile
# ❌ Bad: Running as root
FROM node:16-alpine
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "app.js"]

# ✅ Good: Non-root user
FROM node:16-alpine
RUN adduser -S nodejs
WORKDIR /app
COPY --chown=nodejs:nodejs . .
RUN npm install
USER nodejs
CMD ["node", "app.js"]
```

### Avoid Hardcoded Secrets

```dockerfile
# ❌ Bad: Hardcoded secrets
FROM node:16-alpine
ENV DATABASE_PASSWORD=secret123
ENV API_KEY=abc123

# ✅ Good: Use build args or secrets
FROM node:16-alpine
ARG DATABASE_PASSWORD
ARG API_KEY
ENV DATABASE_PASSWORD=$DATABASE_PASSWORD
ENV API_KEY=$API_KEY
```

### Avoid Privileged Containers

```bash
# ❌ Bad: Privileged container
docker run -d --privileged my-app:latest

# ✅ Good: Minimal privileges
docker run -d \
  --cap-drop=ALL \
  --security-opt=no-new-privileges \
  my-app:latest
```

## 🎯 Real-world Examples

### Secure Node.js Application

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:16-alpine AS production
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

WORKDIR /app

# Copy built application
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist

# Set security options
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD ["node", "healthcheck.js"]

USER nodejs
CMD ["node", "dist/app.js"]
```

### Secure Python Application

```dockerfile
# Build stage
FROM python:3.9-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

# Production stage
FROM python:3.9-slim AS production
RUN useradd --create-home --shell /bin/bash app

WORKDIR /app

# Copy Python packages
COPY --from=builder /root/.local /home/app/.local

# Copy application
COPY --chown=app:app app.py .

# Set PATH
ENV PATH=/home/app/.local/bin:$PATH

EXPOSE 8000
USER app
CMD ["python", "app.py"]
```

## 🔍 Troubleshooting

### Common Security Issues

1. **Permission Denied**: Check user permissions and ownership
2. **Port Binding**: Ensure non-root users can bind to ports >1024
3. **File Access**: Verify file permissions and ownership
4. **Network Access**: Check network capabilities and security options

### Security Debugging

```bash
# Check container security
docker inspect container-name | grep -A 10 "SecurityOpt"

# Check running processes
docker exec container-name ps aux

# Check file permissions
docker exec container-name ls -la /

# Check network connections
docker exec container-name netstat -tuln
```

## 🎉 What's Next

You now understand basic container security practices. In the next lesson, we'll explore advanced security topics including vulnerability scanning, advanced threats, and enterprise security patterns.

### Key Takeaways

- Always run containers as non-root users
- Use minimal base images to reduce attack surface
- Implement proper secrets management
- Apply security options and capability restrictions
- Avoid common security anti-patterns
- Regular security checks are essential

---

**Next**: [Bind Mounts and Volumes](../06-docker-features/01-bind-mounts-volumes.md)