# Distroless Containers

Distroless containers are a security-focused approach to creating minimal container images that contain only your application and its runtime dependencies. In this lesson, we'll explore how to use distroless images to create more secure and smaller containers.

## 🎯 What Are Distroless Containers?

### The Problem with Traditional Images

Traditional container images include unnecessary components:

```dockerfile
# Traditional image with full OS
FROM ubuntu:20.04
RUN apt-get update && apt-get install -y python3
COPY app.py .
CMD ["python3", "app.py"]
```

**Problems:**
- Full operating system included
- Package managers and shells
- Unnecessary binaries and libraries
- Larger attack surface
- More vulnerabilities

### Distroless Solution

Distroless images contain only your application and runtime:

```dockerfile
# Distroless image - minimal and secure
FROM gcr.io/distroless/python3-debian11
COPY app.py .
CMD ["app.py"]
```

## 🚀 Distroless Image Types

### Available Distroless Images

| Language    | Base Image                           | Size  | Use Case             |
| ----------- | ------------------------------------ | ----- | -------------------- |
| **Python**  | `gcr.io/distroless/python3-debian11` | ~50MB | Python applications  |
| **Node.js** | `gcr.io/distroless/nodejs-debian11`  | ~60MB | Node.js applications |
| **Java**    | `gcr.io/distroless/java-debian11`    | ~70MB | Java applications    |
| **Go**      | `gcr.io/distroless/static-debian11`  | ~2MB  | Go binaries          |
| **C++**     | `gcr.io/distroless/cc-debian11`      | ~80MB | C++ applications     |

### Static vs Non-static Images

```dockerfile
# Static image (smallest)
FROM gcr.io/distroless/static-debian11
COPY my-binary .
CMD ["./my-binary"]

# Non-static image (includes runtime)
FROM gcr.io/distroless/python3-debian11
COPY app.py .
CMD ["app.py"]
```

## 🔧 Building with Distroless

### Multi-stage Build Pattern

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage with distroless
FROM gcr.io/distroless/nodejs-debian11
WORKDIR /app
COPY --from=builder /app/dist ./dist
CMD ["dist/app.js"]
```

### Python Application

```dockerfile
# Build stage
FROM python:3.9-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt
COPY . .

# Production stage with distroless
FROM gcr.io/distroless/python3-debian11
WORKDIR /app
COPY --from=builder /root/.local /home/app/.local
COPY --from=builder /app .
ENV PATH=/home/app/.local/bin:$PATH
CMD ["app.py"]
```

### Go Application

```dockerfile
# Build stage
FROM golang:1.19-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

# Production stage with distroless
FROM gcr.io/distroless/static-debian11
WORKDIR /app
COPY --from=builder /app/main .
CMD ["./main"]
```

## 🔒 Security Benefits

### Reduced Attack Surface

```dockerfile
# Traditional image (vulnerable)
FROM ubuntu:20.04
RUN apt-get update && apt-get install -y python3
COPY app.py .
CMD ["python3", "app.py"]

# Distroless image (secure)
FROM gcr.io/distroless/python3-debian11
COPY app.py .
CMD ["app.py"]
```

### No Shell Access

```bash
# Traditional image - has shell
docker run -it ubuntu:20.04 bash

# Distroless image - no shell
docker run -it gcr.io/distroless/python3-debian11 bash
# Error: container has no shell
```

### Minimal Dependencies

```dockerfile
# Only runtime dependencies included
FROM gcr.io/distroless/nodejs-debian11
COPY app.js .
CMD ["app.js"]
```

## 📊 Size Comparison

### Before and After

```dockerfile
# Traditional approach: 200MB+
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
CMD ["node", "app.js"]

# Distroless approach: 60MB
FROM gcr.io/distroless/nodejs-debian11
WORKDIR /app
COPY --from=builder /app/dist ./dist
CMD ["dist/app.js"]
```

### Size Comparison Table

| Approach        | Base Image                          | Size   | Security |
| --------------- | ----------------------------------- | ------ | -------- |
| **Traditional** | `node:16-alpine`                    | ~170MB | Medium   |
| **Distroless**  | `gcr.io/distroless/nodejs-debian11` | ~60MB  | High     |
| **Static**      | `gcr.io/distroless/static-debian11` | ~2MB   | Highest  |

## 🎯 Real-world Examples

### Node.js Application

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

# Production stage with distroless
FROM gcr.io/distroless/nodejs-debian11
WORKDIR /app

# Copy built application
COPY --from=builder /app/dist ./dist

# Expose port
EXPOSE 3000

# Start application
CMD ["dist/app.js"]
```

### Python Web Application

```dockerfile
# Build stage
FROM python:3.9-slim AS builder
WORKDIR /app

# Copy requirements
COPY requirements.txt .

# Install dependencies
RUN pip install --user -r requirements.txt

# Copy application code
COPY . .

# Production stage with distroless
FROM gcr.io/distroless/python3-debian11
WORKDIR /app

# Copy Python packages
COPY --from=builder /root/.local /home/app/.local

# Copy application code
COPY --from=builder /app .

# Set PATH
ENV PATH=/home/app/.local/bin:$PATH

# Expose port
EXPOSE 8000

# Start application
CMD ["app.py"]
```

### Go Binary

```dockerfile
# Build stage
FROM golang:1.19-alpine AS builder
WORKDIR /app

# Copy go mod files
COPY go.mod go.sum ./
RUN go mod download

# Copy source code
COPY . .

# Build static binary
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

# Production stage with distroless
FROM gcr.io/distroless/static-debian11
WORKDIR /app

# Copy binary
COPY --from=builder /app/main .

# Expose port
EXPOSE 8080

# Start application
CMD ["./main"]
```

## 🔧 Advanced Techniques

### Custom Distroless Images

```dockerfile
# Create custom distroless image
FROM gcr.io/distroless/static-debian11 AS base

# Add CA certificates for HTTPS
COPY --from=gcr.io/distroless/static-debian11 /usr/share/ca-certificates /usr/share/ca-certificates
COPY --from=gcr.io/distroless/static-debian11 /etc/ssl/certs /etc/ssl/certs

# Copy your binary
COPY my-app .

# Set entrypoint
ENTRYPOINT ["./my-app"]
```

### Debugging Distroless Images

```dockerfile
# Debug stage with shell
FROM gcr.io/distroless/nodejs-debian11 AS debug
RUN apt-get update && apt-get install -y bash
COPY app.js .
CMD ["bash"]

# Production stage
FROM gcr.io/distroless/nodejs-debian11
COPY app.js .
CMD ["app.js"]
```

### Health Checks

```dockerfile
# Distroless with health check
FROM gcr.io/distroless/nodejs-debian11
COPY app.js .
COPY healthcheck.js .

# Health check (requires external tool)
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD ["node", "healthcheck.js"]

CMD ["app.js"]
```

## 🔍 Troubleshooting

### Common Issues

1. **No Shell Access**: Distroless images have no shell
2. **Missing Dependencies**: Ensure all dependencies are included
3. **File Permissions**: Set proper file permissions
4. **Debugging**: Use debug images for troubleshooting

### Debugging Strategies

```bash
# Use debug image for troubleshooting
docker run -it gcr.io/distroless/nodejs-debian11:debug bash

# Inspect image contents
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  nicolaka/netshoot:latest ls -la /app

# Check image layers
docker history gcr.io/distroless/nodejs-debian11
```

### Debug Images

```dockerfile
# Debug version with shell
FROM gcr.io/distroless/nodejs-debian11:debug
COPY app.js .
CMD ["bash"]
```

## 🚀 Best Practices

### Distroless Best Practices

1. **Use Multi-stage Builds**: Separate build and runtime
2. **Include Only Necessary Files**: Copy only required files
3. **Set Proper Permissions**: Ensure correct file ownership
4. **Use Debug Images**: For troubleshooting
5. **Test Thoroughly**: Ensure all functionality works
6. **Monitor Security**: Regular vulnerability scanning

### Security Considerations

```dockerfile
# Secure distroless configuration
FROM gcr.io/distroless/nodejs-debian11

# Create non-root user (if needed)
USER 1000:1000

# Copy only necessary files
COPY --chown=1000:1000 dist/app.js ./app.js

# Set proper permissions
RUN chmod 755 app.js

CMD ["app.js"]
```

## 📊 Performance Benefits

### Startup Time

```bash
# Compare startup times
time docker run gcr.io/distroless/nodejs-debian11 node --version
time docker run node:16-alpine node --version
```

### Memory Usage

```bash
# Monitor memory usage
docker stats $(docker ps -q)
```

### Network Performance

```bash
# Test network performance
docker run gcr.io/distroless/nodejs-debian11 node -e "console.log('Hello')"
```

## 🎯 When to Use Distroless

### Use Distroless When:

- ✅ **Security is Critical**: Production applications
- ✅ **Image Size Matters**: Microservices
- ✅ **Minimal Attack Surface**: High-security environments
- ✅ **Fast Deployments**: CI/CD pipelines

### Avoid Distroless When:

- ❌ **Debugging Required**: Development environments
- ❌ **Shell Access Needed**: Interactive containers
- ❌ **Dynamic Dependencies**: Applications with runtime dependencies
- ❌ **Complex Configurations**: Applications requiring shell scripts

## 🔧 Migration Strategy

### Step-by-step Migration

1. **Start with Multi-stage Builds**
2. **Test with Debug Images**
3. **Gradually Remove Dependencies**
4. **Validate Functionality**
5. **Deploy to Production**

### Migration Example

```dockerfile
# Step 1: Multi-stage build
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Step 2: Distroless runtime
FROM gcr.io/distroless/nodejs-debian11
WORKDIR /app
COPY --from=builder /app/dist ./dist
CMD ["dist/app.js"]
```

## 🎉 What's Next

You now understand how to create secure distroless containers. In the next lesson, we'll explore image size optimization techniques - how to create the smallest possible container images.

### Key Takeaways

- Distroless images provide maximum security
- Multi-stage builds are essential for distroless
- Debug images help with troubleshooting
- Distroless reduces attack surface significantly
- Proper testing is crucial for distroless adoption
- Security benefits outweigh debugging challenges

---

**Next**: [Image Size Optimization](./03-image-size-optimization.md) 