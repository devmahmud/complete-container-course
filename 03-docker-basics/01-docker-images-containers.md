# Docker Images and Containers

Now that you understand the underlying technologies (namespaces, cgroups, and chroot), let's explore how Docker makes containers accessible and easy to use. Docker provides a user-friendly interface to the complex Linux kernel features we've been studying.

## 🎯 Understanding Docker Images

### What Are Docker Images?

Docker images are **read-only templates** that contain everything needed to run an application:

- **Application code** and dependencies
- **Runtime environment** (libraries, binaries)
- **Configuration files** and environment variables
- **Operating system files** (minimal)

Think of images as "blueprints" that define how to create containers.

### Image Layers

Docker images are built in layers, with each layer representing a change:

```bash
# View image layers
docker history nginx:latest

# Inspect image details
docker inspect nginx:latest
```

### Image vs Container

| Aspect        | Image                | Container           |
| ------------- | -------------------- | ------------------- |
| **State**     | Read-only            | Read-write          |
| **Purpose**   | Template             | Running instance    |
| **Storage**   | Layers               | Writable layer      |
| **Lifecycle** | Build once, use many | Create, run, delete |

## 🔍 Working with Docker Images

### Finding Images

```bash
# Search Docker Hub
docker search nginx

# Search with filters
docker search --filter=stars=100 nginx

# List local images
docker images

# List all images (including intermediate)
docker images -a
```

### Pulling Images

```bash
# Pull latest version
docker pull nginx

# Pull specific version
docker pull nginx:1.21

# Pull from different registry
docker pull registry.example.com/my-app:latest
```

### Inspecting Images

```bash
# View image details
docker inspect nginx:latest

# View image history
docker history nginx:latest

# View image layers
docker image ls --tree
```

## 🐳 Understanding Docker Containers

### What Are Containers?

Containers are **running instances** of Docker images:

- **Writable layer** on top of read-only image layers
- **Isolated environment** with its own filesystem, network, and processes
- **Ephemeral** - can be created and destroyed easily

### Container Lifecycle

```
Image → Container → Running → Stopped → Deleted
```

1. **Create**: `docker create` - creates container from image
2. **Start**: `docker start` - starts existing container
3. **Run**: `docker run` - creates and starts container
4. **Stop**: `docker stop` - gracefully stops container
5. **Remove**: `docker rm` - removes container

### Container States

| State       | Description                      | Commands                     |
| ----------- | -------------------------------- | ---------------------------- |
| **Created** | Container exists but not running | `docker create`              |
| **Running** | Container is actively executing  | `docker start`, `docker run` |
| **Paused**  | Container is suspended           | `docker pause`               |
| **Stopped** | Container has exited             | `docker stop`                |
| **Deleted** | Container has been removed       | `docker rm`                  |

## 🚀 Basic Container Operations

### Creating and Running Containers

```bash
# Run a simple container
docker run nginx

# Run in detached mode
docker run -d nginx

# Run with custom name
docker run -d --name my-nginx nginx

# Run with port mapping
docker run -d -p 8080:80 nginx

# Run with environment variables
docker run -d -e NODE_ENV=production my-app:latest
```

### Managing Containers

```bash
# List running containers
docker ps

# List all containers
docker ps -a

# Stop a container
docker stop container-name

# Start a stopped container
docker start container-name

# Restart a container
docker restart container-name

# Remove a container
docker rm container-name

# Remove all stopped containers
docker container prune
```

### Container Interaction

```bash
# Execute command in running container
docker exec container-name ls /app

# Get interactive shell
docker exec -it container-name /bin/bash

# View container logs
docker logs container-name

# Follow logs in real-time
docker logs -f container-name

# View container stats
docker stats container-name
```

## 📊 Container Information

### Inspecting Containers

```bash
# Get detailed container information
docker inspect container-name

# Get specific information
docker inspect -f '{{.State.Status}}' container-name

# Get container IP address
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container-name

# Get container resource usage
docker stats container-name --no-stream
```

### Container Logs

```bash
# View container logs
docker logs container-name

# View last N lines
docker logs --tail 100 container-name

# View logs since timestamp
docker logs --since "2023-01-01T00:00:00" container-name

# View logs with timestamps
docker logs -t container-name
```

## 🔧 Container Configuration

### Environment Variables

```bash
# Set environment variable
docker run -d -e DATABASE_URL=postgres://user:pass@db:5432/myapp my-app

# Use environment file
docker run -d --env-file .env my-app

# Multiple environment variables
docker run -d \
  -e NODE_ENV=production \
  -e PORT=3000 \
  -e DATABASE_URL=postgres://user:pass@db:5432/myapp \
  my-app
```

### Port Mapping

```bash
# Map host port to container port
docker run -d -p 8080:3000 my-app

# Map specific host IP
docker run -d -p 127.0.0.1:8080:3000 my-app

# Map random host port
docker run -d -P my-app

# Map multiple ports
docker run -d -p 8080:3000 -p 8081:3001 my-app
```

### Volume Mounting

```bash
# Mount host directory
docker run -d -v /host/path:/container/path my-app

# Mount named volume
docker run -d -v my-volume:/app/data my-app

# Mount with read-only
docker run -d -v /host/path:/container/path:ro my-app
```

## 🎯 Real-world Examples

### Web Application Container

```bash
# Run Node.js web application
docker run -d \
  --name my-web-app \
  -p 3000:3000 \
  -e NODE_ENV=production \
  -e DATABASE_URL=postgres://user:pass@db:5432/myapp \
  -v /app/logs:/app/logs \
  my-web-app:latest
```

### Database Container

```bash
# Run PostgreSQL database
docker run -d \
  --name postgres-db \
  -p 5432:5432 \
  -e POSTGRES_DB=myapp \
  -e POSTGRES_USER=user \
  -e POSTGRES_PASSWORD=password \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:13
```

### Development Container

```bash
# Run development environment
docker run -d \
  --name dev-container \
  -p 8080:3000 \
  -v $(pwd):/app \
  -v /app/node_modules \
  -e NODE_ENV=development \
  my-dev-app:latest
```

## 🔍 Troubleshooting

### Common Container Issues

1. **Container Won't Start**: Check logs and configuration
2. **Port Already in Use**: Change host port or stop conflicting container
3. **Permission Denied**: Check file permissions and user context
4. **Out of Memory**: Check resource limits and container memory usage

### Debugging Commands

```bash
# Check container status
docker ps -a

# View container logs
docker logs container-name

# Inspect container details
docker inspect container-name

# Execute debugging command
docker exec -it container-name /bin/bash

# Check container resource usage
docker stats container-name
```

## 🎉 What's Next

You now understand Docker images and containers. In the next lesson, we'll explore the Docker CLI - the command-line interface for managing Docker resources.

### Key Takeaways

- Images are read-only templates for containers
- Containers are running instances of images
- Docker provides easy-to-use commands for container management
- Understanding the container lifecycle is crucial
- Proper configuration ensures containers run correctly
- Troubleshooting skills are essential for container management

---

**Next**: [Docker CLI](./02-docker-cli.md) 