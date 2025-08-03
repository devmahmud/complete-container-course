# Working with Docker CLI

The Docker CLI is your primary interface for interacting with Docker. In this lesson, we'll explore advanced Docker commands, CLI options, and best practices for managing containers and images effectively.

## 🎯 Docker CLI Overview

### Command Structure

Docker CLI follows a consistent pattern:
```bash
docker [OPTIONS] COMMAND [ARG...]
```

### Common Command Categories

- **Container Management**: `run`, `start`, `stop`, `rm`
- **Image Management**: `build`, `pull`, `push`, `images`
- **System Management**: `info`, `system`, `network`, `volume`
- **Inspection**: `inspect`, `logs`, `exec`, `stats`

## 🔍 Container Management Commands

### Running Containers

```bash
# Basic container run
docker run nginx

# Run in detached mode
docker run -d nginx

# Run with custom name
docker run -d --name my-nginx nginx

# Run with port mapping
docker run -d -p 8080:80 nginx

# Run with environment variables
docker run -d -e NGINX_HOST=example.com nginx

# Run with volume mount
docker run -d -v /host/path:/container/path nginx

# Run with resource limits
docker run -d --memory=512m --cpus=1.0 nginx
```

### Container Lifecycle

```bash
# Create container without starting
docker create --name my-container nginx

# Start existing container
docker start my-container

# Stop running container
docker stop my-container

# Restart container
docker restart my-container

# Pause container
docker pause my-container

# Unpause container
docker unpause my-container

# Remove container
docker rm my-container

# Force remove running container
docker rm -f my-container
```

### Container Inspection

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# List containers with specific format
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# Inspect container details
docker inspect my-container

# View container logs
docker logs my-container

# Follow logs in real-time
docker logs -f my-container

# View last N lines
docker logs --tail=100 my-container

# View logs with timestamps
docker logs -t my-container
```

## 🐳 Image Management Commands

### Building Images

```bash
# Build from current directory
docker build .

# Build with specific Dockerfile
docker build -f Dockerfile.prod .

# Build with tag
docker build -t my-app:latest .

# Build with multiple tags
docker build -t my-app:latest -t my-app:v1.0 .

# Build with build arguments
docker build --build-arg VERSION=1.0.0 .

# Build without cache
docker build --no-cache .
```

### Image Operations

```bash
# List images
docker images

# List all images (including intermediate)
docker images -a

# Remove image
docker rmi my-image:latest

# Force remove image (even if used by containers)
docker rmi -f my-image:latest

# Remove all unused images
docker image prune -a

# Pull image from registry
docker pull nginx:latest

# Push image to registry
docker push my-registry/my-image:latest
```

### Image Inspection

```bash
# Inspect image details
docker inspect nginx:latest

# View image history
docker history nginx:latest

# View image layers
docker image ls --tree

# Save image to tar file
docker save -o nginx.tar nginx:latest

# Load image from tar file
docker load -i nginx.tar
```

## 🔧 Advanced CLI Features

### Container Interaction

```bash
# Execute command in running container
docker exec my-container ls /app

# Get interactive shell
docker exec -it my-container bash

# Execute as specific user
docker exec -u root my-container whoami

# Execute with environment variables
docker exec -e DEBUG=1 my-container npm start
```

### Container Statistics

```bash
# View container stats
docker stats

# View stats for specific container
docker stats my-container

# View stats without streaming
docker stats --no-stream

# View stats with custom format
docker stats --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

### Container Processes

```bash
# View processes in container
docker top my-container

# View processes with custom format
docker top my-container -o pid,ppid,cmd
```

## 🚀 Network Management

### Network Commands

```bash
# List networks
docker network ls

# Create network
docker network create my-network

# Inspect network
docker network inspect my-network

# Remove network
docker network rm my-network

# Connect container to network
docker network connect my-network my-container

# Disconnect container from network
docker network disconnect my-network my-container
```

### Network Types

```bash
# Bridge network (default)
docker network create --driver bridge my-bridge

# Host network
docker run --network host nginx

# None network (no networking)
docker run --network none nginx

# Custom network with subnet
docker network create --subnet=172.20.0.0/16 my-network
```

## 💾 Volume Management

### Volume Commands

```bash
# List volumes
docker volume ls

# Create volume
docker volume create my-volume

# Inspect volume
docker volume inspect my-volume

# Remove volume
docker volume rm my-volume

# Remove unused volumes
docker volume prune
```

### Volume Operations

```bash
# Backup volume data
docker run --rm -v my-volume:/data -v $(pwd):/backup \
  alpine tar czf /backup/backup.tar.gz -C /data .

# Restore volume data
docker run --rm -v my-volume:/data -v $(pwd):/backup \
  alpine tar xzf /backup/backup.tar.gz -C /data
```

## 🔍 System Management

### System Information

```bash
# View Docker system info
docker info

# View Docker version
docker version

# View system disk usage
docker system df

# View detailed disk usage
docker system df -v
```

### System Cleanup

```bash
# Remove unused containers
docker container prune

# Remove unused images
docker image prune

# Remove unused networks
docker network prune

# Remove unused volumes
docker volume prune

# Remove everything unused
docker system prune -a
```

## 📊 Monitoring and Debugging

### Container Monitoring

```bash
# Monitor container events
docker events

# Monitor specific container events
docker events --filter container=my-container

# View container resource usage
docker stats --no-stream my-container

# Monitor container logs
docker logs -f --tail=100 my-container
```

### Debugging Commands

```bash
# Check container health
docker inspect --format='{{.State.Health.Status}}' my-container

# View container configuration
docker inspect --format='{{.Config}}' my-container

# View container network settings
docker inspect --format='{{.NetworkSettings}}' my-container

# View container mounts
docker inspect --format='{{.Mounts}}' my-container
```

## 🎯 Advanced CLI Techniques

### Command Chaining

```bash
# Stop and remove all containers
docker stop $(docker ps -q) && docker rm $(docker ps -aq)

# Remove all images
docker rmi $(docker images -q)

# Clean up everything
docker system prune -a -f
```

### Custom Formatting

```bash
# List containers with custom format
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"

# List images with custom format
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"

# Inspect specific fields
docker inspect --format='{{.Config.Env}}' my-container
```

### Batch Operations

```bash
# Stop all running containers
docker stop $(docker ps -q)

# Remove all stopped containers
docker container prune -f

# Update all images
docker images --format "{{.Repository}}:{{.Tag}}" | xargs -L1 docker pull
```

## 🔒 Security Commands

### Security Options

```bash
# Run container with security options
docker run -d \
  --security-opt=no-new-privileges \
  --read-only \
  --tmpfs /tmp \
  nginx

# Run with specific user
docker run -d --user 1000:1000 nginx

# Run with dropped capabilities
docker run -d --cap-drop=ALL nginx

# Run with read-only root filesystem
docker run -d --read-only --tmpfs /tmp nginx
```

### Resource Limits

```bash
# Set memory limit
docker run -d --memory=512m nginx

# Set CPU limit
docker run -d --cpus=1.0 nginx

# Set process limit
docker run -d --pids-limit=100 nginx

# Set I/O limits
docker run -d --device-read-bps=/dev/sda:1mb nginx
```

## 🚀 Best Practices

### CLI Best Practices

1. **Use Specific Tags**: Always specify image tags
2. **Clean Up Regularly**: Remove unused resources
3. **Use Named Resources**: Give containers, networks, and volumes meaningful names
4. **Monitor Resources**: Keep track of disk and memory usage
5. **Security First**: Use security options when possible

### Command Organization

```bash
# Group related commands
docker run -d \
  --name my-app \
  --network my-network \
  --memory=512m \
  --cpus=1.0 \
  -p 8080:3000 \
  -v app-data:/app/data \
  my-app:latest
```

### Scripting with Docker CLI

```bash
#!/bin/bash
# Docker management script

# Function to clean up containers
cleanup_containers() {
  echo "Cleaning up stopped containers..."
  docker container prune -f
}

# Function to backup volumes
backup_volumes() {
  echo "Backing up volumes..."
  for volume in $(docker volume ls -q); do
    docker run --rm -v $volume:/data -v $(pwd):/backup \
      alpine tar czf /backup/${volume}.tar.gz -C /data .
  done
}

# Main script
case "$1" in
  "cleanup")
    cleanup_containers
    ;;
  "backup")
    backup_volumes
    ;;
  *)
    echo "Usage: $0 {cleanup|backup}"
    ;;
esac
```

## 🎉 What's Next

You now have a comprehensive understanding of the Docker CLI. In the next lesson, we'll explore Docker Hub and container registries - how to share and distribute your container images.

### Key Takeaways

- Docker CLI provides powerful container and image management
- Use specific commands for different resource types
- Monitor and clean up resources regularly
- Security options are important for production
- Custom formatting helps with automation
- Best practices improve efficiency and security

---

**Next**: [Docker Hub and Registries](./03-docker-hub-registries.md) 