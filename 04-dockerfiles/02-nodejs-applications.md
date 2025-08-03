# Building Node.js Applications

Node.js is one of the most popular platforms for building containerized applications. In this lesson, we'll explore how to create efficient Dockerfiles for Node.js applications, covering development and production scenarios.

## 🎯 Node.js Container Basics

### Node.js Image Variants

Docker provides several Node.js base images:

```dockerfile
# Official Node.js images
FROM node:16          # Full Node.js with build tools
FROM node:16-alpine   # Minimal Alpine-based image
FROM node:16-slim     # Debian-based slim image
FROM node:16-bullseye # Debian Bullseye-based image
```

### Choosing the Right Base Image

| Image Variant        | Size   | Use Case                        |
| -------------------- | ------ | ------------------------------- |
| **node:16**          | ~900MB | Development with build tools    |
| **node:16-alpine**   | ~170MB | Production applications         |
| **node:16-slim**     | ~200MB | Production with Debian packages |
| **node:16-bullseye** | ~900MB | Full Debian environment         |

## 🚀 Basic Node.js Dockerfile

### Simple Node.js Application

```dockerfile
# Use Alpine for smaller size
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

### Development Dockerfile

```dockerfile
# Development with hot reload
FROM node:16-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install all dependencies (including dev)
RUN npm install

# Copy application code
COPY . .

# Expose port
EXPOSE 3000

# Start with nodemon for development
CMD ["npm", "run", "dev"]
```

## 🔧 Advanced Node.js Patterns

### Multi-stage Build for Production

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install all dependencies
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

# Install only production dependencies
RUN npm ci --only=production

# Copy built application from builder stage
COPY --from=builder /app/dist ./dist

# Change ownership
RUN chown -R nodejs:nodejs /app

# Switch to non-root user
USER nodejs

# Expose port
EXPOSE 3000

# Start application
CMD ["node", "dist/app.js"]
```

### Environment-specific Builds

```dockerfile
# Use build arguments for environment
ARG NODE_ENV=production
ARG BUILD_TARGET=production

FROM node:16-alpine AS base
WORKDIR /app
COPY package*.json ./

# Install dependencies based on environment
RUN if [ "$NODE_ENV" = "development" ]; then \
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

## 📦 Package Management

### npm vs yarn

```dockerfile
# Using npm
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
CMD ["npm", "start"]

# Using yarn
FROM node:16-alpine
WORKDIR /app
COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile --production
COPY . .
CMD ["yarn", "start"]
```

### Lockfile Optimization

```dockerfile
# Copy lockfile first for better caching
FROM node:16-alpine
WORKDIR /app

# Copy package files (including lockfile)
COPY package*.json ./
COPY yarn.lock ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

CMD ["npm", "start"]
```

## 🔒 Security Best Practices

### Non-root User

```dockerfile
FROM node:16-alpine

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY --chown=nodejs:nodejs . .

# Switch to non-root user
USER nodejs

EXPOSE 3000

CMD ["node", "app.js"]
```

### Security Scanning

```dockerfile
# Use specific Node.js version
FROM node:16.20.0-alpine

# Install security updates
RUN apk update && apk upgrade

# Remove unnecessary packages
RUN apk del apk-tools

WORKDIR /app

# Copy and install dependencies
COPY package*.json ./
RUN npm ci --only=production

# Copy application code
COPY . .

# Run security scan
RUN npm audit --audit-level=high

EXPOSE 3000

CMD ["node", "app.js"]
```

## 🚀 Performance Optimization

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

EXPOSE 3000
CMD ["node", "app.js"]
```

### Alpine Package Optimization

```dockerfile
FROM node:16-alpine

# Install only necessary packages
RUN apk add --no-cache \
    dumb-init \
    && rm -rf /var/cache/apk/*

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

# Use dumb-init for proper signal handling
ENTRYPOINT ["dumb-init", "--"]
CMD ["node", "app.js"]
```

## 🎯 Real-world Examples

### Express.js Application

```dockerfile
# Multi-stage build for Express.js app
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

CMD ["node", "dist/server.js"]
```

### Next.js Application

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci

# Copy source code
COPY . .

# Build Next.js application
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
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public

# Change ownership
RUN chown -R nodejs:nodejs /app

USER nodejs

EXPOSE 3000

CMD ["npm", "start"]
```

### NestJS Application

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci

# Copy source code
COPY . .

# Build NestJS application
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

CMD ["node", "dist/main.js"]
```

## 🔧 Development Workflows

### Development with Volume Mounts

```dockerfile
# Development Dockerfile
FROM node:16-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install all dependencies
RUN npm install

# Expose port
EXPOSE 3000

# Start development server
CMD ["npm", "run", "dev"]
```

### Docker Compose for Development

```yaml
# docker-compose.dev.yml
version: '3.8'
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - DEBUG=*
    command: npm run dev
```

## 📊 Health Checks

### Application Health Checks

```dockerfile
FROM node:16-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1

CMD ["node", "app.js"]
```

### Custom Health Check Script

```dockerfile
FROM node:16-alpine

# Install curl for health checks
RUN apk add --no-cache curl

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

# Copy health check script
COPY health-check.js ./

EXPOSE 3000

# Custom health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node health-check.js

CMD ["node", "app.js"]
```

## 🔍 Troubleshooting

### Common Issues

1. **Permission Errors**: Use non-root user
2. **Missing Dependencies**: Check package.json and lockfile
3. **Build Failures**: Verify Node.js version compatibility
4. **Memory Issues**: Set appropriate memory limits

### Debugging Commands

```bash
# Check Node.js version in container
docker run node:16-alpine node --version

# Inspect container environment
docker exec -it my-app env

# Check application logs
docker logs my-app

# Execute shell in container
docker exec -it my-app sh
```

## 🎉 What's Next

You now understand how to build efficient Node.js applications with Docker. In the next lesson, we'll explore multi-stage builds - a powerful technique for creating optimized production images.

### Key Takeaways

- Choose appropriate Node.js base images for your use case
- Use multi-stage builds for production optimization
- Implement security best practices with non-root users
- Optimize layer caching for faster builds
- Use health checks for production reliability
- Separate development and production configurations

---

**Next**: [Multi-stage Builds](./03-multi-stage-builds.md) 