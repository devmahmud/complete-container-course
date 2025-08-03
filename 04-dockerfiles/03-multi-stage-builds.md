# Multi-stage Builds

Multi-stage builds are a powerful Docker feature that allows you to create optimized production images by using multiple stages in a single Dockerfile. This technique helps reduce image size, improve security, and separate build and runtime environments.

## 🎯 What Are Multi-stage Builds?

### The Problem with Single-stage Builds

Traditional Dockerfiles often include build tools and dependencies that aren't needed at runtime:

```dockerfile
# Single-stage build (inefficient)
FROM node:16
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
CMD ["npm", "start"]
```

**Problems:**
- Build tools remain in final image
- Larger image size
- Security vulnerabilities from build dependencies
- Unnecessary runtime overhead

### Multi-stage Solution

Multi-stage builds use multiple `FROM` statements to create separate build and runtime stages:

```dockerfile
# Multi-stage build (efficient)
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM node:16-alpine AS production
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist
CMD ["npm", "start"]
```

## 🚀 Basic Multi-stage Patterns

### Node.js Application

```dockerfile
# Build stage
FROM node:16 AS builder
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

# Copy built application from builder stage
COPY --from=builder /app/dist ./dist

# Change ownership
RUN chown -R nodejs:nodejs /app

USER nodejs

EXPOSE 3000

CMD ["node", "dist/app.js"]
```

### Go Application

```dockerfile
# Build stage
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

# Copy binary from builder stage
COPY --from=builder /app/main .

CMD ["./main"]
```

### Python Application

```dockerfile
# Build stage
FROM python:3.9-slim AS builder
WORKDIR /app

# Install build dependencies
RUN apt-get update && apt-get install -y gcc

# Copy requirements
COPY requirements.txt .

# Install dependencies
RUN pip install --user -r requirements.txt

# Production stage
FROM python:3.9-slim AS production
WORKDIR /app

# Create non-root user
RUN useradd --create-home --shell /bin/bash app

# Copy Python packages from builder
COPY --from=builder /root/.local /home/app/.local

# Copy application code
COPY --chown=app:app . .

USER app

# Add local bin to PATH
ENV PATH=/home/app/.local/bin:$PATH

EXPOSE 8000

CMD ["python", "app.py"]
```

## 🔧 Advanced Multi-stage Patterns

### Testing Stage

```dockerfile
# Build stage
FROM node:16 AS builder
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

### Development Stage

```dockerfile
# Base stage
FROM node:16-alpine AS base
WORKDIR /app
COPY package*.json ./

# Development stage
FROM base AS development
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]

# Production stage
FROM base AS production
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

### Conditional Builds

```dockerfile
# Use build arguments for conditional logic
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

## 📊 Size Comparison

### Before Multi-stage Build

```dockerfile
# Single-stage: 1.2GB
FROM node:16
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
CMD ["npm", "start"]
```

### After Multi-stage Build

```dockerfile
# Multi-stage: 200MB
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM node:16-alpine AS production
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/app.js"]
```

## 🎯 Real-world Examples

### React Application

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci

# Copy source code
COPY . .

# Build React application
RUN npm run build

# Production stage
FROM nginx:alpine AS production

# Copy built application
COPY --from=builder /app/build /usr/share/nginx/html

# Copy nginx configuration
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Java Spring Boot Application

```dockerfile
# Build stage
FROM maven:3.8.4-openjdk-17 AS builder
WORKDIR /app

# Copy pom.xml
COPY pom.xml .
RUN mvn dependency:go-offline

# Copy source code
COPY src ./src

# Build application
RUN mvn clean package -DskipTests

# Production stage
FROM openjdk:17-jre-slim AS production
WORKDIR /app

# Create non-root user
RUN useradd --create-home --shell /bin/bash app

# Copy JAR file from builder
COPY --from=builder /app/target/*.jar app.jar

USER app

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
```

### Rust Application

```dockerfile
# Build stage
FROM rust:1.70 AS builder
WORKDIR /app

# Copy Cargo files
COPY Cargo.toml Cargo.lock ./

# Create dummy main.rs to build dependencies
RUN mkdir src && echo "fn main() {}" > src/main.rs
RUN cargo build --release

# Copy source code
COPY src ./src

# Build application
RUN cargo build --release

# Production stage
FROM debian:bullseye-slim AS production
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy binary from builder
COPY --from=builder /app/target/release/my-app .

EXPOSE 8080

CMD ["./my-app"]
```

## 🔒 Security Benefits

### Reduced Attack Surface

```dockerfile
# Build stage with build tools
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Production stage with minimal dependencies
FROM node:16-alpine AS production
WORKDIR /app

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

# Copy only production dependencies
COPY package*.json ./
RUN npm ci --only=production

# Copy built application
COPY --from=builder /app/dist ./dist

# Remove unnecessary files
RUN rm -rf /var/cache/apk/*

USER nodejs

EXPOSE 3000

CMD ["node", "dist/app.js"]
```

### Vulnerability Scanning

```dockerfile
# Build stage
FROM node:16 AS builder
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

## 🚀 Performance Optimization

### Build Cache Optimization

```dockerfile
# Base stage for shared dependencies
FROM node:16-alpine AS base
WORKDIR /app
COPY package*.json ./
RUN npm ci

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

### Parallel Builds

```dockerfile
# Build multiple applications in parallel
FROM node:16-alpine AS base
WORKDIR /app

# Build frontend
FROM base AS frontend-builder
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ .
RUN npm run build

# Build backend
FROM base AS backend-builder
COPY backend/package*.json ./
RUN npm ci
COPY backend/ .
RUN npm run build

# Production stage
FROM node:16-alpine AS production
WORKDIR /app

# Copy built applications
COPY --from=frontend-builder /app/dist ./frontend
COPY --from=backend-builder /app/dist ./backend

EXPOSE 3000 3001

CMD ["node", "backend/server.js"]
```

## 🔍 Troubleshooting

### Common Issues

1. **Build Context Too Large**: Use `.dockerignore`
2. **Cache Invalidation**: Order instructions properly
3. **Missing Files**: Verify COPY paths
4. **Permission Issues**: Set proper ownership

### Debugging Commands

```bash
# Build specific stage
docker build --target builder .

# Build with no cache
docker build --no-cache .

# Inspect intermediate stages
docker build --target builder . -t temp-image
docker run --rm temp-image ls -la

# Compare image sizes
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"
```

### Build Optimization

```dockerfile
# Use .dockerignore to reduce build context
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

# Optimize layer caching
FROM node:16-alpine AS builder
WORKDIR /app

# Copy package files first (changes less frequently)
COPY package*.json ./
RUN npm ci

# Copy source code last (changes more frequently)
COPY . .
RUN npm run build
```

## 🎯 Best Practices

### Multi-stage Best Practices

1. **Use Descriptive Stage Names**: `AS builder`, `AS production`
2. **Optimize Layer Caching**: Copy dependencies before source code
3. **Minimize Final Image**: Only copy necessary files
4. **Security First**: Use non-root users and minimal base images
5. **Test Each Stage**: Build and test individual stages

### Stage Organization

```dockerfile
# Logical stage order
FROM base-image AS base
# Common setup

FROM base AS builder
# Build tools and compilation

FROM base AS tester
# Testing environment

FROM base AS production
# Minimal runtime environment
```

## 🎉 What's Next

You now understand how to create efficient multi-stage builds. In the next lesson, we'll explore Dockerfile best practices - guidelines for creating maintainable and secure Dockerfiles.

### Key Takeaways

- Multi-stage builds separate build and runtime environments
- They significantly reduce final image size
- Security is improved by excluding build tools from production
- Layer caching optimization improves build performance
- Multiple stages can be used for testing and development
- Best practices ensure maintainable and secure builds

---

**Next**: [Dockerfile Best Practices](./04-dockerfile-best-practices.md) 