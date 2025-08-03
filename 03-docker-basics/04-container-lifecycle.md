# Container Lifecycle

Understanding the complete lifecycle of containers is essential for effective container management. In this lesson, we'll explore how containers are created, run, managed, and eventually cleaned up.

## 🎯 Container Lifecycle Overview

### Container States

Containers go through several states during their lifecycle:

```
Created → Running → Paused → Stopped → Deleted
    ↑         ↓        ↓        ↓
    └─────────┴────────┴────────┘
```

### State Transitions

1. **Created**: Container exists but not running
2. **Running**: Container is actively executing
3. **Paused**: Container is suspended but preserved
4. **Stopped**: Container has exited
5. **Deleted**: Container has been removed

## 🔍 Container Creation

### Creating Containers

```bash
# Create container without starting
docker create --name my-container nginx

# Create with specific configuration
docker create \
  --name my-app \
  --env NODE_ENV=production \
  --publish 3000:3000 \
  my-app:latest

# Create with resource limits
docker create \
  --name my-app \
  --memory=512m \
  --cpus=1.0 \
  my-app:latest
```

### Container Configuration

```bash
# Create with custom network
docker create \
  --name my-app \
  --network my-network \
  my-app:latest

# Create with volumes
docker create \
  --name my-app \
  --volume app-data:/app/data \
  my-app:latest

# Create with environment variables
docker create \
  --name my-app \
  --env-file .env \
  my-app:latest
```

## 🚀 Container Execution

### Starting Containers

```bash
# Start existing container
docker start my-container

# Start with specific configuration
docker start -a my-container

# Start in detached mode
docker start -d my-container

# Start with interactive mode
docker start -i my-container
```

### Running Containers

```bash
# Run container (create and start)
docker run nginx

# Run in detached mode
docker run -d nginx

# Run with custom name
docker run -d --name my-nginx nginx

# Run with port mapping
docker run -d -p 8080:80 nginx

# Run with environment variables
docker run -d -e NGINX_HOST=example.com nginx
```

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

## ⏸️ Container Management

### Pausing and Unpausing

```bash
# Pause container
docker pause my-container

# Unpause container
docker unpause my-container

# Check container status
docker ps -a
```

### Stopping Containers

```bash
# Stop container gracefully
docker stop my-container

# Stop with timeout
docker stop --time=30 my-container

# Force stop container
docker kill my-container

# Restart container
docker restart my-container
```

### Container Inspection

```bash
# List all containers
docker ps -a

# Inspect container details
docker inspect my-container

# View container logs
docker logs my-container

# Follow logs in real-time
docker logs -f my-container

# View container statistics
docker stats my-container
```

## 🧹 Container Cleanup

### Removing Containers

```bash
# Remove stopped container
docker rm my-container

# Force remove running container
docker rm -f my-container

# Remove all stopped containers
docker container prune

# Remove all containers
docker rm $(docker ps -aq)
```

### Cleanup Strategies

```bash
# Stop and remove all containers
docker stop $(docker ps -q) && docker rm $(docker ps -aq)

# Remove containers older than 24 hours
docker container prune --filter "until=24h"

# Remove containers with specific label
docker container prune --filter "label=environment=test"
```

## 📊 Lifecycle Monitoring

### Container Events

```bash
# Monitor container events
docker events

# Monitor specific container events
docker events --filter container=my-container

# Monitor events with timestamps
docker events --format "{{.Time}} {{.Type}} {{.Actor.ID}}"
```

### Health Monitoring

```bash
# Check container health
docker inspect --format='{{.State.Health.Status}}' my-container

# View health check logs
docker inspect --format='{{.State.Health.Log}}' my-container

# Monitor container resource usage
docker stats --no-stream my-container
```

## 🔄 Container Updates

### Updating Running Containers

```bash
# Update container configuration
docker update --memory=1g my-container

# Update container restart policy
docker update --restart=unless-stopped my-container

# Update container CPU limits
docker update --cpus=2.0 my-container
```

### Rolling Updates

```bash
# Stop old container
docker stop my-app-v1

# Start new container
docker run -d --name my-app-v2 my-app:v2

# Verify new container is running
docker ps

# Remove old container
docker rm my-app-v1
```

## 🎯 Lifecycle Best Practices

### Container Design

```bash
# Use specific image tags
docker run my-app:1.0.0

# Set resource limits
docker run --memory=512m --cpus=1.0 my-app

# Use restart policies
docker run --restart=unless-stopped my-app

# Set proper labels
docker run --label environment=production my-app
```

### Monitoring and Logging

```bash
# Configure log driver
docker run --log-driver=json-file --log-opt max-size=10m my-app

# Use structured logging
docker run --log-driver=fluentd my-app

# Monitor container metrics
docker stats --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

## 🔧 Advanced Lifecycle Management

### Container Orchestration

```bash
# Docker Swarm service
docker service create --name my-app my-app:latest

# Update service
docker service update --image my-app:v2 my-app

# Scale service
docker service scale my-app=3

# Remove service
docker service rm my-app
```

### Automated Lifecycle

```bash
#!/bin/bash
# Container lifecycle management script

# Function to start container
start_container() {
  local name=$1
  local image=$2
  
  echo "Starting container $name..."
  docker run -d --name $name $image
  
  # Wait for container to be healthy
  while [ "$(docker inspect --format='{{.State.Health.Status}}' $name)" != "healthy" ]; do
    sleep 2
  done
  
  echo "Container $name is healthy"
}

# Function to stop and remove container
cleanup_container() {
  local name=$1
  
  echo "Stopping container $name..."
  docker stop $name
  
  echo "Removing container $name..."
  docker rm $name
}

# Function to update container
update_container() {
  local name=$1
  local new_image=$2
  
  echo "Updating container $name..."
  
  # Stop old container
  docker stop $name
  
  # Remove old container
  docker rm $name
  
  # Start new container
  docker run -d --name $name $new_image
}

# Main script
case "$1" in
  "start")
    start_container $2 $3
    ;;
  "stop")
    cleanup_container $2
    ;;
  "update")
    update_container $2 $3
    ;;
  *)
    echo "Usage: $0 {start|stop|update} [container_name] [image]"
    ;;
esac
```

## 🔍 Troubleshooting

### Common Lifecycle Issues

1. **Container Won't Start**: Check logs and configuration
2. **Container Exits Immediately**: Verify CMD/ENTRYPOINT
3. **Resource Exhaustion**: Monitor memory and CPU usage
4. **Network Issues**: Check network configuration

### Debugging Commands

```bash
# Check container status
docker ps -a

# View container logs
docker logs my-container

# Inspect container configuration
docker inspect my-container

# Check container processes
docker top my-container

# View container filesystem
docker exec my-container ls -la
```

### Recovery Procedures

```bash
# Restart failed container
docker restart my-container

# Recreate container from image
docker rm my-container
docker run -d --name my-container my-image:latest

# Backup container data
docker commit my-container my-container-backup

# Restore from backup
docker run -d --name my-container-restored my-container-backup
```

## 📈 Performance Optimization

### Resource Management

```bash
# Monitor resource usage
docker stats --no-stream

# Set appropriate limits
docker run --memory=1g --cpus=2.0 my-app

# Use resource reservations
docker run --memory-reservation=512m my-app

# Monitor disk usage
docker system df
```

### Lifecycle Optimization

```bash
# Use appropriate restart policies
docker run --restart=unless-stopped my-app

# Implement health checks
docker run --health-cmd="curl -f http://localhost/health" my-app

# Use proper logging
docker run --log-driver=json-file --log-opt max-size=10m my-app
```

## 🎉 What's Next

You now understand the complete container lifecycle. In the next lesson, we'll explore multi-stage builds - a powerful technique for creating optimized production images.

### Key Takeaways

- Containers have distinct states: Created, Running, Paused, Stopped, Deleted
- Proper lifecycle management ensures efficient resource usage
- Monitoring and logging are essential for production containers
- Automation improves reliability and reduces manual errors
- Best practices include resource limits and health checks
- Troubleshooting skills are crucial for container management

---

**Next**: [Introduction to Dockerfiles](../04-dockerfiles/01-intro-dockerfiles.md) 