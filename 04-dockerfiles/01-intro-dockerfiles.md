# Introduction to Dockerfiles

Dockerfiles are the blueprint for creating Docker images. They provide a declarative way to define how your application should be packaged into a container. Understanding Dockerfiles is essential for building custom images and deploying applications consistently.

## 🎯 What Are Dockerfiles?

A Dockerfile is a text file that contains instructions for building a Docker image. Each instruction creates a layer in the image, and Docker uses these layers to build the final image efficiently.

### Basic Dockerfile Structure

```dockerfile
# Use a base image
FROM ubuntu:20.04

# Set working directory
WORKDIR /app

# Copy application files
COPY . .

# Install dependencies
RUN apt-get update && apt-get install -y python3

# Expose port
EXPOSE 8080

# Define default command
CMD ["python3", "app.py"]
```

## 🔍 Dockerfile Instructions

### FROM - Base Image

The `FROM` instruction sets the base image for your container:

```dockerfile
# Use official Node.js image
FROM node:16

# Use Alpine Linux for smaller size
FROM alpine:3.19

# Use specific version
FROM ubuntu:20.04

# Use scratch for minimal images
FROM scratch
```

### WORKDIR - Working Directory

Sets the working directory for subsequent instructions:

```dockerfile
# Set working directory
WORKDIR /app

# Create and set working directory
WORKDIR /usr/src/app

# Use absolute path
WORKDIR /opt/myapp
```

### COPY - Copy Files

Copies files from the build context to the image:

```dockerfile
# Copy single file
COPY package.json /app/

# Copy entire directory
COPY . /app/

# Copy with wildcards
COPY *.js /app/

# Copy with specific permissions
COPY --chown=node:node . /app/
```

### ADD - Advanced Copy

Similar to COPY but with additional features:

```dockerfile
# Copy and extract tar files
ADD archive.tar.gz /app/

# Copy from URL
ADD https://example.com/file.txt /app/

# Copy with wildcards
ADD *.txt /app/
```

### RUN - Execute Commands

Runs commands during image build:

```dockerfile
# Single command
RUN apt-get update

# Multiple commands in one layer
RUN apt-get update && \
    apt-get install -y python3 && \
    rm -rf /var/lib/apt/lists/*

# Use shell form
RUN echo "Hello World"

# Use exec form (preferred)
RUN ["echo", "Hello World"]
```

### ENV - Environment Variables

Sets environment variables:

```dockerfile
# Set single variable
ENV NODE_ENV=production

# Set multiple variables
ENV NODE_ENV=production \
    PORT=3000 \
    DATABASE_URL=postgres://localhost/mydb
```

### ARG - Build Arguments

Defines variables available during build:

```dockerfile
# Define build argument
ARG VERSION=latest

# Use build argument
FROM node:${VERSION}

# Set default value
ARG BUILD_DATE=unknown
```

### EXPOSE - Document Ports

Documents which ports the container listens on:

```dockerfile
# Expose single port
EXPOSE 8080

# Expose multiple ports
EXPOSE 8080 8443

# Expose with protocol
EXPOSE 8080/tcp
```

### CMD - Default Command

Defines the default command to run:

```dockerfile
# Shell form
CMD echo "Hello World"

# Exec form (preferred)
CMD ["node", "app.js"]

# With parameters
CMD ["node", "app.js", "--port", "3000"]
```

### ENTRYPOINT - Container Entrypoint

Defines the executable for the container:

```dockerfile
# Set entrypoint
ENTRYPOINT ["node"]

# Use with CMD
ENTRYPOINT ["node"]
CMD ["app.js"]
```

## 🚀 Building Images

### Basic Build

```bash
# Build from current directory
docker build .

# Build with tag
docker build -t my-app:latest .

# Build with specific Dockerfile
docker build -f Dockerfile.prod -t my-app:prod .
```

### Build Context

```bash
# Build from specific context
docker build /path/to/context

# Build from URL
docker build https://github.com/user/repo.git

# Build from tar file
docker build - < context.tar.gz
```

### Build Arguments

```bash
# Pass build argument
docker build --build-arg VERSION=1.0.0 .

# Pass multiple arguments
docker build \
  --build-arg VERSION=1.0.0 \
  --build-arg BUILD_DATE=$(date) \
  .
```

## 🎯 Best Practices

### Layer Optimization

```dockerfile
# Bad: Creates multiple layers
RUN apt-get update
RUN apt-get install -y python3
RUN apt-get install -y git

# Good: Single layer
RUN apt-get update && \
    apt-get install -y \
        python3 \
        git && \
    rm -rf /var/lib/apt/lists/*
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

### Security Best Practices

```dockerfile
# Use specific base image version
FROM node:16-alpine

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

# Switch to non-root user
USER nodejs

# Use read-only filesystem where possible
VOLUME /tmp
```

### Multi-stage Builds

```dockerfile
# Build stage
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Production stage
FROM node:16-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
CMD ["node", "app.js"]
```

## 📊 Real-World Examples

### Node.js Application

```dockerfile
# Use official Node.js image
FROM node:16-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001
USER nodejs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:3000/health || exit 1

# Start application
CMD ["node", "app.js"]
```

### Python Application

```dockerfile
# Use official Python image
FROM python:3.9-slim

# Set working directory
WORKDIR /app

# Install system dependencies
RUN apt-get update && \
    apt-get install -y \
        gcc \
        && \
    rm -rf /var/lib/apt/lists/*

# Copy requirements
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create non-root user
RUN useradd --create-home --shell /bin/bash app
USER app

# Expose port
EXPOSE 8000

# Start application
CMD ["python", "app.py"]
```

### Static Website

```dockerfile
# Build stage
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## 🔧 Advanced Techniques

### Conditional Builds

```dockerfile
# Use build arguments for conditional logic
ARG TARGET=production

FROM node:16-alpine AS base
WORKDIR /app
COPY package*.json ./

# Install different dependencies based on target
RUN if [ "$TARGET" = "development" ]; then \
        npm install; \
    else \
        npm ci --only=production; \
    fi

COPY . .

# Development stage
FROM base AS development
CMD ["npm", "run", "dev"]

# Production stage
FROM base AS production
CMD ["npm", "start"]
```

### Health Checks

```dockerfile
# HTTP health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1

# Command health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD pgrep -f "node app.js" || exit 1

# Custom health check script
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD /app/health-check.sh
```

### Labels and Metadata

```dockerfile
# Add labels for metadata
LABEL maintainer="dev@example.com"
LABEL version="1.0.0"
LABEL description="My application"

# Add multiple labels
LABEL \
    maintainer="dev@example.com" \
    version="1.0.0" \
    description="My application" \
    vendor="My Company"
```

## 🔍 Troubleshooting

### Common Issues

1. **Build Context Too Large**: Use `.dockerignore` to exclude files
2. **Layer Caching Issues**: Order instructions from least to most frequently changing
3. **Permission Issues**: Use `--chown` flag with COPY
4. **Security Vulnerabilities**: Use specific base image versions

### Debugging Builds

```bash
# Build with verbose output
docker build --progress=plain .

# Build without cache
docker build --no-cache .

# Build with specific target
docker build --target development .

# Inspect image layers
docker history my-image
```

### .dockerignore File

```dockerignore
# Exclude unnecessary files
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.nyc_output
coverage
.DS_Store
```

## 📈 Performance Optimization

### Layer Caching

```dockerfile
# Optimize for layer caching
FROM node:16-alpine
WORKDIR /app

# Copy package files first (changes less frequently)
COPY package*.json ./
RUN npm ci --only=production

# Copy application code last (changes more frequently)
COPY . .
```

### Image Size Reduction

```dockerfile
# Use multi-stage builds
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
```

### Build Speed

```bash
# Use build cache
docker build --build-arg BUILDKIT_INLINE_CACHE=1 .

# Use parallel builds
docker buildx build --platform linux/amd64,linux/arm64 .

# Use build cache from registry
docker build --cache-from my-registry/my-image:latest .
```

## 🎉 What's Next

You now understand how to create Dockerfiles and build custom images. In the next lesson, we'll explore building Node.js applications with Docker and learn more advanced Dockerfile techniques.

### Key Takeaways

- Dockerfiles provide declarative instructions for building images
- Each instruction creates a layer in the image
- Layer caching is crucial for build performance
- Multi-stage builds reduce image size
- Security best practices include using non-root users
- Proper ordering of instructions optimizes layer caching

---

**Next**: [Building Node.js Applications](./02-nodejs-applications.md) 