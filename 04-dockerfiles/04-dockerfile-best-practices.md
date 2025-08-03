# Dockerfile Best Practices

Creating efficient, secure, and maintainable Dockerfiles is crucial for production applications. In this lesson, we'll explore best practices that will help you write better Dockerfiles and avoid common pitfalls.

## 🎯 Dockerfile Best Practices Overview

### Why Best Practices Matter

Good Dockerfile practices lead to:
- **Smaller Images**: Faster pulls and pushes
- **Better Security**: Reduced attack surface
- **Faster Builds**: Optimized layer caching
- **Easier Maintenance**: Clear, readable Dockerfiles
- **Better Performance**: Optimized runtime behavior

## 🚀 Layer Optimization

### Layer Caching Strategy

```dockerfile
# ❌ Bad: Poor layer caching
FROM node:16-alpine
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build

# ✅ Good: Optimized layer caching
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
```

### Copy Order Matters

```dockerfile
# Copy files that change less frequently first
FROM node:16-alpine
WORKDIR /app

# 1. Copy package files (changes less often)
COPY package*.json ./
RUN npm ci

# 2. Copy source code (changes more often)
COPY . .

# 3. Build application
RUN npm run build
```

### Multi-line Commands

```dockerfile
# ❌ Bad: Multiple RUN commands
FROM ubuntu:20.04
RUN apt-get update
RUN apt-get install -y python3
RUN apt-get install -y python3-pip
RUN apt-get clean

# ✅ Good: Single RUN command
FROM ubuntu:20.04
RUN apt-get update && \
    apt-get install -y \
        python3 \
        python3-pip && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

## 🔒 Security Best Practices

### Non-root User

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

### Minimal Base Images

```dockerfile
# ❌ Bad: Full OS image
FROM ubuntu:20.04

# ✅ Good: Minimal image
FROM alpine:latest

# ✅ Better: Distroless image
FROM gcr.io/distroless/nodejs:16
```

### Security Scanning

```dockerfile
# Include security scanning in build
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Security scan stage
FROM builder AS security-scan
RUN npm audit --audit-level=high

# Production stage
FROM node:16-alpine AS production
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/app.js"]
```

## 📦 Package Management

### Use Specific Versions

```dockerfile
# ❌ Bad: Latest tag
FROM node:latest

# ✅ Good: Specific version
FROM node:16.20.0-alpine

# ✅ Better: SHA-based version
FROM node:16.20.0-alpine@sha256:abc123...
```

### Lockfile Optimization

```dockerfile
# Copy lockfile for reproducible builds
FROM node:16-alpine
WORKDIR /app

# Copy package files including lockfile
COPY package*.json ./
COPY yarn.lock ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .
```

### Clean Package Cache

```dockerfile
FROM node:16-alpine
WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production && \
    npm cache clean --force

COPY . .
```

## 🎯 Environment Configuration

### Environment Variables

```dockerfile
# Set environment variables
FROM node:16-alpine
WORKDIR /app

# Set NODE_ENV
ENV NODE_ENV=production

# Set other environment variables
ENV PORT=3000
ENV HOST=0.0.0.0

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000
CMD ["node", "app.js"]
```

### Build Arguments

```dockerfile
# Use build arguments for flexibility
FROM node:16-alpine

# Define build arguments
ARG NODE_ENV=production
ARG VERSION=1.0.0

# Set environment variables from build args
ENV NODE_ENV=$NODE_ENV
ENV VERSION=$VERSION

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000
CMD ["node", "app.js"]
```

## 🔧 Multi-stage Builds

### Optimized Multi-stage

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci

# Copy source code
COPY . .

# Build application
RUN npm run build

# Production stage
FROM node:16-alpine AS production
WORKDIR /app

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

# Copy package files
COPY package*.json ./
RUN npm ci --only=production

# Copy built application
COPY --from=builder /app/dist ./dist

# Change ownership
RUN chown -R nodejs:nodejs /app

USER nodejs

EXPOSE 3000

CMD ["node", "dist/app.js"]
```

### Testing in Multi-stage

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Test stage
FROM builder AS test
RUN npm test

# Production stage
FROM node:16-alpine AS production
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/app.js"]
```

## 📊 Performance Optimization

### .dockerignore File

```dockerignore
# .dockerignore
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.nyc_output
coverage
.DS_Store
*.log
dist
build
```

### Layer Minimization

```dockerfile
# Minimize layers by combining commands
FROM node:16-alpine
WORKDIR /app

# Combine related operations
RUN apk add --no-cache \
    dumb-init \
    && rm -rf /var/cache/apk/*

COPY package*.json ./
RUN npm ci --only=production

COPY . .

# Use dumb-init for proper signal handling
ENTRYPOINT ["dumb-init", "--"]
CMD ["node", "app.js"]
```

### Health Checks

```dockerfile
FROM node:16-alpine
WORKDIR /app

# Install curl for health checks
RUN apk add --no-cache curl

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1

CMD ["node", "app.js"]
```

## 🔍 Common Anti-patterns

### Anti-pattern: Copy Everything

```dockerfile
# ❌ Bad: Copying everything
FROM node:16-alpine
WORKDIR /app
COPY . .
RUN npm install
```

### Anti-pattern: Running as Root

```dockerfile
# ❌ Bad: Running as root
FROM node:16-alpine
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "app.js"]
```

### Anti-pattern: Not Cleaning Up

```dockerfile
# ❌ Bad: Not cleaning up
FROM ubuntu:20.04
RUN apt-get update
RUN apt-get install -y python3
```

## 🎯 Language-Specific Best Practices

### Node.js Best Practices

```dockerfile
# Node.js optimized Dockerfile
FROM node:16-alpine

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production && \
    npm cache clean --force

# Copy application code
COPY --chown=nodejs:nodejs . .

# Switch to non-root user
USER nodejs

EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node healthcheck.js

CMD ["node", "app.js"]
```

### Python Best Practices

```dockerfile
# Python optimized Dockerfile
FROM python:3.9-slim

# Create non-root user
RUN useradd --create-home --shell /bin/bash app

WORKDIR /app

# Copy requirements first
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY --chown=app:app . .

USER app

EXPOSE 8000

CMD ["python", "app.py"]
```

### Go Best Practices

```dockerfile
# Go optimized Dockerfile
FROM golang:1.19-alpine AS builder
WORKDIR /app

# Copy go mod files
COPY go.mod go.sum ./
RUN go mod download

# Copy source code
COPY . .

# Build application
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

# Production stage
FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/

# Copy binary
COPY --from=builder /app/main .

CMD ["./main"]
```

## 🔧 Advanced Techniques

### Conditional Builds

```dockerfile
# Conditional build based on target
ARG TARGET=production
ARG NODE_ENV=production

FROM node:16-alpine AS base
WORKDIR /app
COPY package*.json ./

# Install dependencies based on target
RUN if [ "$TARGET" = "development" ]; then \
        npm install; \
    else \
        npm ci --only=production; \
    fi

# Development stage
FROM base AS development
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]

# Production stage
FROM base AS production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

### Build Cache Optimization

```dockerfile
# Optimize build cache
FROM node:16-alpine AS builder
WORKDIR /app

# Copy package files first (changes less frequently)
COPY package*.json ./
RUN npm ci

# Copy source code last (changes more frequently)
COPY . .
RUN npm run build

# Production stage
FROM node:16-alpine AS production
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/app.js"]
```

## 🔍 Troubleshooting

### Common Issues

1. **Build Context Too Large**: Use `.dockerignore`
2. **Cache Invalidation**: Order instructions properly
3. **Permission Issues**: Set proper ownership
4. **Security Vulnerabilities**: Use minimal base images

### Debugging Commands

```bash
# Check image size
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"

# Inspect image layers
docker history my-image:latest

# Build with no cache
docker build --no-cache .

# Build specific stage
docker build --target builder .
```

## 🎯 Best Practices Checklist

### ✅ Essential Practices

- [ ] Use specific image tags
- [ ] Create non-root user
- [ ] Optimize layer caching
- [ ] Use multi-stage builds
- [ ] Include health checks
- [ ] Clean up package caches
- [ ] Use .dockerignore
- [ ] Set proper ownership
- [ ] Minimize image size
- [ ] Scan for vulnerabilities

### ✅ Security Practices

- [ ] Run as non-root user
- [ ] Use minimal base images
- [ ] Scan for vulnerabilities
- [ ] Remove unnecessary packages
- [ ] Use secrets for sensitive data
- [ ] Set proper file permissions

### ✅ Performance Practices

- [ ] Optimize layer caching
- [ ] Use multi-stage builds
- [ ] Minimize image size
- [ ] Clean up package caches
- [ ] Use appropriate base images
- [ ] Implement health checks

## 🎉 What's Next

You now understand Dockerfile best practices. In the next lesson, we'll explore distroless containers - a security-focused approach to creating minimal container images.

### Key Takeaways

- Layer optimization improves build performance
- Security best practices reduce attack surface
- Multi-stage builds create optimized images
- Health checks improve reliability
- Proper package management ensures reproducibility
- Best practices lead to maintainable Dockerfiles

---

**Next**: [Alpine Linux and Minimal Images](../05-container-optimization/01-alpine-minimal-images.md) 