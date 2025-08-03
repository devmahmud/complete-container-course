# Image Size Optimization

Creating small, efficient container images is crucial for faster deployments, reduced storage costs, and improved security. In this lesson, we'll explore various techniques to minimize container image sizes.

## 🎯 Why Image Size Matters

### Benefits of Small Images

- **Faster Deployments**: Quicker image pulls and pushes
- **Reduced Storage Costs**: Less disk space usage
- **Better Security**: Smaller attack surface
- **Improved Performance**: Faster container startup
- **Bandwidth Savings**: Reduced network transfer time

### Size Impact on Performance

| Image Size | Pull Time | Storage Cost | Security Risk |
| ---------- | --------- | ------------ | ------------- |
| **1GB+**   | High      | High         | High          |
| **500MB**  | Medium    | Medium       | Medium        |
| **100MB**  | Low       | Low          | Low           |
| **<50MB**  | Very Low  | Very Low     | Very Low      |

## 🚀 Multi-stage Builds

### Basic Multi-stage Pattern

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
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/app.js"]
```

### Advanced Multi-stage

```dockerfile
# Build stage with dependencies
FROM node:16-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

# Build stage
FROM node:16-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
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

## 📦 Base Image Optimization

### Choose Minimal Base Images

```dockerfile
# ❌ Bad: Full OS image
FROM ubuntu:20.04
RUN apt-get update && apt-get install -y python3
COPY app.py .
CMD ["python3", "app.py"]

# ✅ Good: Minimal image
FROM python:3.9-alpine
COPY app.py .
CMD ["python", "app.py"]

# ✅ Better: Distroless image
FROM gcr.io/distroless/python3-debian11
COPY app.py .
CMD ["app.py"]
```

### Base Image Comparison

| Base Image               | Size  | Security | Features   |
| ------------------------ | ----- | -------- | ---------- |
| **ubuntu:20.04**         | ~70MB | Medium   | Full OS    |
| **debian:bullseye-slim** | ~80MB | Medium   | Minimal OS |
| **alpine:latest**        | ~5MB  | High     | Minimal    |
| **scratch**              | ~0MB  | Highest  | None       |

## 🔧 Layer Optimization

### Combine RUN Commands

```dockerfile
# ❌ Bad: Multiple layers
FROM ubuntu:20.04
RUN apt-get update
RUN apt-get install -y python3
RUN apt-get install -y python3-pip
RUN apt-get clean

# ✅ Good: Single layer
FROM ubuntu:20.04
RUN apt-get update && \
    apt-get install -y \
        python3 \
        python3-pip && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

### Optimize COPY Commands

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

### Use .dockerignore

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
.vscode
.idea
```

## 🧹 Cleanup Strategies

### Remove Package Caches

```dockerfile
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production && \
    npm cache clean --force
COPY . .
```

### Clean APT Cache

```dockerfile
FROM ubuntu:20.04
RUN apt-get update && \
    apt-get install -y python3 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

### Remove Unnecessary Files

```dockerfile
FROM node:16-alpine
WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm ci --only=production

# Copy application
COPY . .

# Remove unnecessary files
RUN rm -rf /tmp/* && \
    rm -rf /var/cache/apk/* && \
    rm -rf /root/.npm
```

## 🎯 Language-Specific Optimization

### Node.js Optimization

```dockerfile
# Optimized Node.js Dockerfile
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:16-alpine AS production
WORKDIR /app

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

# Copy package files
COPY package*.json ./
RUN npm ci --only=production && \
    npm cache clean --force

# Copy built application
COPY --from=builder /app/dist ./dist

# Change ownership
RUN chown -R nodejs:nodejs /app

USER nodejs

EXPOSE 3000
CMD ["node", "dist/app.js"]
```

### Python Optimization

```dockerfile
# Optimized Python Dockerfile
FROM python:3.9-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

FROM python:3.9-slim AS production
WORKDIR /app

# Create non-root user
RUN useradd --create-home --shell /bin/bash app

# Copy Python packages
COPY --from=builder /root/.local /home/app/.local

# Copy application code
COPY --chown=app:app . .

USER app

# Add local bin to PATH
ENV PATH=/home/app/.local/bin:$PATH

EXPOSE 8000
CMD ["python", "app.py"]
```

### Go Optimization

```dockerfile
# Optimized Go Dockerfile
FROM golang:1.19-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/main .
CMD ["./main"]
```

## 📊 Size Analysis Tools

### Docker Image Analysis

```bash
# View image size
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"

# Inspect image layers
docker history my-image:latest

# Analyze image contents
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  wagoodman/dive my-image:latest
```

### Layer Analysis

```bash
# View layer sizes
docker history --format "table {{.CreatedBy}}\t{{.Size}}" my-image:latest

# Export and analyze layers
docker save my-image:latest | tar -tv
```

## 🔧 Advanced Techniques

### Scratch Images

```dockerfile
# Build static binary
FROM golang:1.19-alpine AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

# Use scratch image
FROM scratch
COPY --from=builder /app/main .
CMD ["./main"]
```

### Distroless Images

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Distroless runtime
FROM gcr.io/distroless/nodejs-debian11
WORKDIR /app
COPY --from=builder /app/dist ./dist
CMD ["dist/app.js"]
```

### Alpine Optimization

```dockerfile
FROM alpine:latest
RUN apk add --no-cache \
    nodejs \
    npm && \
    rm -rf /var/cache/apk/*
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
CMD ["node", "app.js"]
```

## 🎯 Real-world Examples

### React Application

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
COPY --from=builder /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Microservice

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM gcr.io/distroless/nodejs-debian11
WORKDIR /app
COPY --from=builder /app/dist ./dist
EXPOSE 3000
CMD ["dist/app.js"]
```

### API Service

```dockerfile
# Build stage
FROM golang:1.19-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o api .

# Production stage
FROM gcr.io/distroless/static-debian11
WORKDIR /app
COPY --from=builder /app/api .
EXPOSE 8080
CMD ["./api"]
```

## 📈 Performance Monitoring

### Size Tracking

```bash
# Track image sizes over time
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}\t{{.CreatedAt}}" | grep my-app

# Compare image sizes
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}" | sort -k3 -h
```

### Build Time Optimization

```bash
# Build with cache
docker build --cache-from my-app:latest .

# Build without cache
docker build --no-cache .

# Build specific stage
docker build --target production .
```

## 🔍 Troubleshooting

### Common Size Issues

1. **Large Base Images**: Use minimal base images
2. **Unnecessary Dependencies**: Remove unused packages
3. **Build Artifacts**: Clean up build files
4. **Package Caches**: Remove package manager caches

### Debugging Commands

```bash
# Find largest files in image
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  wagoodman/dive my-image:latest

# Analyze image layers
docker history my-image:latest

# Check image contents
docker run --rm my-image:latest du -sh /*
```

## 🎯 Best Practices

### Size Optimization Checklist

- [ ] Use multi-stage builds
- [ ] Choose minimal base images
- [ ] Combine RUN commands
- [ ] Use .dockerignore
- [ ] Remove package caches
- [ ] Clean up unnecessary files
- [ ] Use distroless images when possible
- [ ] Optimize layer caching
- [ ] Monitor image sizes
- [ ] Regular cleanup

### Performance Best Practices

1. **Layer Caching**: Order instructions for optimal caching
2. **Minimal Dependencies**: Only install required packages
3. **Clean Builds**: Remove build artifacts
4. **Regular Updates**: Keep base images updated
5. **Size Monitoring**: Track image sizes over time

## 🎉 What's Next

You now understand how to create optimized container images. In the next lesson, we'll explore security hardening - how to make your containers more secure.

### Key Takeaways

- Multi-stage builds significantly reduce image size
- Base image choice has major impact on size and security
- Layer optimization improves build performance
- Regular cleanup prevents size bloat
- Monitoring helps track optimization progress
- Best practices ensure maintainable optimizations

---

**Next**: [Security Hardening](./04-security-hardening.md) 