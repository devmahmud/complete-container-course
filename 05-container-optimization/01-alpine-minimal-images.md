# Alpine Linux and Minimal Images

Container size matters! Smaller images mean faster deployments, reduced storage costs, and improved security. Alpine Linux is one of the most popular choices for creating minimal container images. In this lesson, we'll explore how to use Alpine Linux and other minimal base images to optimize your containers.

## 🎯 Why Minimal Images Matter

### Benefits of Small Images

1. **Faster Deployments**: Smaller images download and start faster
2. **Reduced Storage**: Lower storage costs in registries and hosts
3. **Improved Security**: Smaller attack surface with fewer packages
4. **Better Performance**: Less disk I/O and memory usage
5. **Network Efficiency**: Faster image pulls over slow connections

### Image Size Comparison

| Base Image        | Size   | Use Case                     |
| ----------------- | ------ | ---------------------------- |
| **ubuntu:latest** | ~70MB  | Full-featured applications   |
| **debian:latest** | ~120MB | General-purpose applications |
| **alpine:latest** | ~5MB   | Minimal applications         |
| **scratch**       | ~0MB   | Single binary applications   |

## 🔍 Alpine Linux Overview

### What Is Alpine Linux?

Alpine Linux is a security-oriented, lightweight Linux distribution based on musl libc and BusyBox. It's designed to be small, simple, and secure.

### Alpine Features

- **Tiny Size**: ~5MB base image
- **Security Focus**: Regular security updates
- **Package Manager**: `apk` for package management
- **Musl Libc**: Lightweight C library
- **BusyBox**: Minimal Unix utilities

### Alpine vs Traditional Distributions

| Feature              | Alpine  | Ubuntu/Debian |
| -------------------- | ------- | ------------- |
| **Base Size**        | ~5MB    | ~70-120MB     |
| **Package Manager**  | `apk`   | `apt`/`dpkg`  |
| **C Library**        | musl    | glibc         |
| **Security Updates** | Weekly  | Regular       |
| **Package Count**    | ~13,000 | ~50,000+      |

## 🚀 Using Alpine Linux

### Basic Alpine Container

```dockerfile
# Use Alpine as base image
FROM alpine:3.19

# Install packages
RUN apk add --no-cache nginx

# Expose port
EXPOSE 80

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
```

### Node.js with Alpine

```dockerfile
# Use Alpine Node.js image
FROM node:16-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Expose port
EXPOSE 3000

# Start application
CMD ["node", "app.js"]
```

### Python with Alpine

```dockerfile
# Use Alpine Python image
FROM python:3.9-alpine

# Set working directory
WORKDIR /app

# Install system dependencies
RUN apk add --no-cache gcc musl-dev

# Copy requirements
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Expose port
EXPOSE 8000

# Start application
CMD ["python", "app.py"]
```

## 🔧 Alpine Package Management

### Installing Packages

```dockerfile
# Install single package
RUN apk add nginx

# Install multiple packages
RUN apk add --no-cache \
    nginx \
    curl \
    bash

# Install development packages
RUN apk add --no-cache \
    build-base \
    python3-dev \
    libffi-dev
```

### Package Management Best Practices

```dockerfile
# Update package index and install in one layer
RUN apk update && \
    apk add --no-cache \
        nginx \
        curl && \
    rm -rf /var/cache/apk/*

# Use --no-cache to avoid storing package cache
RUN apk add --no-cache nginx
```

### Common Alpine Packages

```dockerfile
# Web servers
RUN apk add --no-cache nginx apache2

# Programming languages
RUN apk add --no-cache nodejs python3 go

# Development tools
RUN apk add --no-cache git make gcc

# Utilities
RUN apk add --no-cache curl wget bash
```

## 🎯 Multi-stage Builds with Alpine

### Build and Runtime Stages

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Go Application Example

```dockerfile
# Build stage
FROM golang:1.19-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

# Production stage
FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/main .
CMD ["./main"]
```

## 🔍 Alternative Minimal Images

### Distroless Images

```dockerfile
# Use distroless for Node.js
FROM gcr.io/distroless/nodejs:16

# Copy application
COPY app.js .

# Run application
CMD ["app.js"]
```

### Scratch Images

```dockerfile
# Build stage
FROM golang:1.19-alpine AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

# Production stage
FROM scratch
COPY --from=builder /app/main .
CMD ["./main"]
```

### BusyBox Images

```dockerfile
# Use BusyBox for simple utilities
FROM busybox:latest

# Copy static binary
COPY my-app /usr/local/bin/

# Run application
CMD ["my-app"]
```

## 📊 Image Size Optimization

### Layer Optimization

```dockerfile
# Bad: Multiple layers
RUN apk update
RUN apk add nginx
RUN apk add curl

# Good: Single layer
RUN apk update && \
    apk add --no-cache nginx curl && \
    rm -rf /var/cache/apk/*
```

### Copy Optimization

```dockerfile
# Copy package files first
COPY package*.json ./
RUN npm install

# Then copy application code
COPY . .

# This leverages Docker layer caching
```

### Cleanup Strategies

```dockerfile
# Remove package cache
RUN apk add --no-cache nginx && \
    rm -rf /var/cache/apk/*

# Remove build dependencies
RUN apk add --no-cache --virtual .build-deps \
        gcc \
        musl-dev && \
    npm install && \
    apk del .build-deps
```

## 🔒 Security Considerations

### Non-root Users

```dockerfile
# Create non-root user
RUN addgroup -g 1001 -S app && \
    adduser -S app -u 1001

# Switch to non-root user
USER app

# Copy files with correct ownership
COPY --chown=app:app . .
```

### Minimal Attack Surface

```dockerfile
# Use specific version
FROM alpine:3.19

# Install only necessary packages
RUN apk add --no-cache nginx

# Remove unnecessary files
RUN rm -rf /var/cache/apk/* /tmp/* /var/tmp/*
```

### Read-only Filesystem

```dockerfile
# Use read-only filesystem
FROM alpine:3.19

# Create writable directories
VOLUME /tmp
VOLUME /var/log

# Run with read-only root
CMD ["nginx", "-g", "daemon off;"]
```

## 🚀 Real-World Examples

### Web Application

```dockerfile
# Multi-stage build for web app
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### API Server

```dockerfile
# Minimal API server
FROM node:16-alpine

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci --only=production

# Copy application code
COPY --chown=nodejs:nodejs . .

# Switch to non-root user
USER nodejs

EXPOSE 3000

CMD ["node", "server.js"]
```

### Database Container

```dockerfile
# PostgreSQL with Alpine
FROM postgres:13-alpine

# Set environment variables
ENV POSTGRES_DB=myapp
ENV POSTGRES_USER=app
ENV POSTGRES_PASSWORD=secret

# Copy initialization scripts
COPY init.sql /docker-entrypoint-initdb.d/

EXPOSE 5432
```

## 🔍 Troubleshooting Alpine

### Common Issues

1. **Missing Libraries**: Alpine uses musl instead of glibc
2. **Package Names**: Different package names than Debian/Ubuntu
3. **Shell Compatibility**: Alpine uses ash instead of bash
4. **Debugging Tools**: Limited debugging tools by default

### Debugging Commands

```dockerfile
# Install debugging tools
RUN apk add --no-cache \
    curl \
    wget \
    bash \
    vim

# Use busybox utilities
RUN which sh
RUN ls -la
```

### Compatibility Solutions

```dockerfile
# Install compatibility packages
RUN apk add --no-cache \
    libc6-compat \
    bash

# Use bash explicitly
SHELL ["/bin/bash", "-c"]
```

## 📈 Performance Comparison

### Build Time Comparison

```bash
# Alpine build
time docker build -f Dockerfile.alpine .

# Ubuntu build
time docker build -f Dockerfile.ubuntu .
```

### Runtime Performance

```bash
# Measure container startup time
time docker run alpine:latest echo "Hello"

# Measure memory usage
docker stats --no-stream alpine-container
```

## 🎯 Best Practices

### Alpine Best Practices

1. **Use Specific Versions**: `alpine:3.19` instead of `alpine:latest`
2. **Minimize Packages**: Install only necessary packages
3. **Clean Package Cache**: Remove `/var/cache/apk/*`
4. **Use Multi-stage Builds**: Separate build and runtime
5. **Security First**: Use non-root users and read-only filesystems

### When to Use Alpine

✅ **Good for Alpine:**
- Web servers (nginx, Apache)
- API servers (Node.js, Python, Go)
- Static file serving
- Simple applications
- Microservices

❌ **Avoid Alpine for:**
- Applications requiring glibc
- Complex applications with many dependencies
- Applications with compatibility issues
- When debugging tools are needed

## 🎉 What's Next

You now understand how to create minimal container images using Alpine Linux. In the next lesson, we'll explore distroless containers - an even more minimal approach for production applications.

### Key Takeaways

- Alpine Linux provides minimal (~5MB) base images
- Use multi-stage builds to separate build and runtime
- Alpine uses `apk` package manager and musl libc
- Security benefits from smaller attack surface
- Performance benefits from faster deployments
- Best practices include cleanup and non-root users

---

**Next**: [Distroless Containers](./02-distroless-containers.md) 