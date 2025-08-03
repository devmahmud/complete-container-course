# Docker Compose

Docker Compose is a tool for defining and running multi-container Docker applications. It allows you to use a YAML file to configure your application's services, networks, and volumes. In this lesson, we'll explore how to use Docker Compose effectively.

## 🎯 What Is Docker Compose?

### The Problem with Multiple Containers

Running complex applications often requires multiple containers:

```bash
# Manual approach (tedious)
docker run -d --name postgres -e POSTGRES_PASSWORD=secret postgres:13
docker run -d --name redis redis:6
docker run -d --name app --link postgres --link redis my-app:latest
```

**Problems:**
- Complex command-line arguments
- Difficult to manage dependencies
- Hard to reproduce environments
- No easy way to scale services

### Docker Compose Solution

Docker Compose uses a declarative YAML file to define your application:

```yaml
# docker-compose.yml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - postgres
      - redis
    environment:
      - DATABASE_URL=postgres://postgres:secret@postgres:5432/myapp
      - REDIS_URL=redis://redis:6379

  postgres:
    image: postgres:13
    environment:
      - POSTGRES_PASSWORD=secret
      - POSTGRES_DB=myapp
    volumes:
      - postgres-data:/var/lib/postgresql/data

  redis:
    image: redis:6

volumes:
  postgres-data:
```

## 🚀 Basic Docker Compose

### Simple Application

```yaml
# docker-compose.yml
version: '3.8'
services:
  web:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./html:/usr/share/nginx/html

  api:
    build: ./api
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
```

### Running with Docker Compose

```bash
# Start all services
docker compose up

# Start in detached mode
docker compose up -d

# Stop all services
docker compose down

# View service logs
docker compose logs

# Follow logs
docker compose logs -f

# View running services
docker compose ps
```

## 🔧 Service Configuration

### Basic Service Definition

```yaml
services:
  app:
    image: my-app:latest
    container_name: my-app
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgres://user:pass@db:5432/myapp
    volumes:
      - ./app:/app
      - app-logs:/app/logs
    networks:
      - app-network
    depends_on:
      - database
    restart: unless-stopped
```

### Building Services

```yaml
services:
  app:
    build:
      context: ./app
      dockerfile: Dockerfile
      args:
        NODE_ENV: production
    ports:
      - "3000:3000"

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.prod
    ports:
      - "80:80"
```

### Environment Variables

```yaml
services:
  app:
    image: my-app:latest
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgres://user:pass@db:5432/myapp
      - REDIS_URL=redis://redis:6379

  # Or use env_file
  app:
    image: my-app:latest
    env_file:
      - .env
      - .env.production
```

## 🌐 Networking

### Custom Networks

```yaml
version: '3.8'
services:
  app:
    image: my-app:latest
    networks:
      - frontend
      - backend

  database:
    image: postgres:13
    networks:
      - backend

  redis:
    image: redis:6
    networks:
      - backend

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true
```

### Network Aliases

```yaml
services:
  app:
    image: my-app:latest
    networks:
      app-network:
        aliases:
          - api
          - backend

networks:
  app-network:
    driver: bridge
```

## 💾 Volumes and Data

### Named Volumes

```yaml
services:
  database:
    image: postgres:13
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql

  redis:
    image: redis:6
    volumes:
      - redis-data:/data

volumes:
  postgres-data:
    driver: local
  redis-data:
    driver: local
```

### Bind Mounts

```yaml
services:
  app:
    image: my-app:latest
    volumes:
      - ./src:/app/src
      - ./config:/app/config:ro
      - app-logs:/app/logs

  nginx:
    image: nginx:alpine
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./static:/usr/share/nginx/html:ro
```

## 🎯 Real-world Examples

### Full-stack Application

```yaml
# docker-compose.yml
version: '3.8'
services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "80:80"
    depends_on:
      - api

  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgres://postgres:secret@database:5432/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      - database
      - redis

  database:
    image: postgres:13
    environment:
      - POSTGRES_PASSWORD=secret
      - POSTGRES_DB=myapp
    volumes:
      - postgres-data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:6
    volumes:
      - redis-data:/data
    ports:
      - "6379:6379"

volumes:
  postgres-data:
  redis-data:
```

### Microservices Architecture

```yaml
# docker-compose.yml
version: '3.8'
services:
  user-service:
    build: ./user-service
    ports:
      - "3001:3000"
    environment:
      - DATABASE_URL=postgres://postgres:secret@database:5432/users
    depends_on:
      - database

  order-service:
    build: ./order-service
    ports:
      - "3002:3000"
    environment:
      - DATABASE_URL=postgres://postgres:secret@database:5432/orders
      - REDIS_URL=redis://redis:6379
    depends_on:
      - database
      - redis

  payment-service:
    build: ./payment-service
    ports:
      - "3003:3000"
    environment:
      - DATABASE_URL=postgres://postgres:secret@database:5432/payments
    depends_on:
      - database

  database:
    image: postgres:13
    environment:
      - POSTGRES_PASSWORD=secret
    volumes:
      - postgres-data:/var/lib/postgresql/data

  redis:
    image: redis:6
    volumes:
      - redis-data:/data

volumes:
  postgres-data:
  redis-data:
```

## 🔧 Advanced Features

### Health Checks

```yaml
services:
  app:
    image: my-app:latest
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  database:
    image: postgres:13
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
```

### Resource Limits

```yaml
services:
  app:
    image: my-app:latest
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M

  database:
    image: postgres:13
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
```

### Secrets Management

```yaml
services:
  app:
    image: my-app:latest
    secrets:
      - db_password
      - api_key

secrets:
  db_password:
    file: ./secrets/db_password.txt
  api_key:
    external: true
```

## 🚀 Development Workflows

### Development Environment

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

  database:
    image: postgres:13
    environment:
      - POSTGRES_PASSWORD=dev
      - POSTGRES_DB=myapp_dev
    ports:
      - "5432:5432"
    volumes:
      - postgres-dev-data:/var/lib/postgresql/data

volumes:
  postgres-dev-data:
```

### Production Environment

```yaml
# docker-compose.prod.yml
version: '3.8'
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.prod
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    deploy:
      replicas: 3
      restart_policy:
        condition: on-failure

  database:
    image: postgres:13
    environment:
      - POSTGRES_PASSWORD_FILE=/run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - postgres-prod-data:/var/lib/postgresql/data

volumes:
  postgres-prod-data:

secrets:
  db_password:
    external: true
```

## 📊 Service Management

### Scaling Services

```bash
# Scale a service
docker compose up --scale app=3

# Scale specific service
docker compose up --scale app=5 --scale worker=2
```

### Service Updates

```bash
# Update service configuration
docker compose up -d --force-recreate app

# Update specific service
docker compose up -d --no-deps --build app

# Rollback to previous version
docker compose up -d --no-deps app
```

### Service Monitoring

```bash
# View service status
docker compose ps

# View service logs
docker compose logs app

# View all logs
docker compose logs

# Follow logs
docker compose logs -f
```

## 🔍 Troubleshooting

### Common Issues

1. **Service Dependencies**: Use `depends_on` and health checks
2. **Port Conflicts**: Check for port conflicts on host
3. **Volume Permissions**: Set proper file permissions
4. **Network Issues**: Verify network configuration

### Debugging Commands

```bash
# View service configuration
docker compose config

# Validate compose file
docker compose config --quiet

# View service logs
docker compose logs app

# Execute command in service
docker compose exec app bash

# View service details
docker compose ps
```

### Development Tips

```bash
# Rebuild services
docker compose build

# Rebuild specific service
docker compose build app

# Clean up
docker compose down -v

# Remove all containers and volumes
docker compose down --volumes --remove-orphans
```

## 🎯 Best Practices

### Compose Best Practices

1. **Use Specific Versions**: Always specify image versions
2. **Environment Separation**: Use different files for dev/prod
3. **Health Checks**: Implement proper health checks
4. **Resource Limits**: Set appropriate resource limits
5. **Security**: Use secrets for sensitive data
6. **Documentation**: Document service dependencies

### File Organization

```yaml
# docker-compose.yml (base configuration)
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"

# docker-compose.override.yml (development overrides)
version: '3.8'
services:
  app:
    volumes:
      - .:/app
    environment:
      - NODE_ENV=development
```

## 🎉 What's Next

You now understand how to use Docker Compose for multi-container applications. In the next lesson, we'll explore Docker networking - how containers communicate with each other and the outside world.

### Key Takeaways

- Docker Compose simplifies multi-container application management
- Use YAML files for declarative service configuration
- Proper networking and volumes are essential for complex applications
- Health checks and resource limits improve reliability
- Environment-specific configurations enable development and production workflows
- Best practices ensure maintainable and scalable applications

---

**Next**: [Introduction to Orchestration](../07-orchestration/01-intro-orchestration.md)