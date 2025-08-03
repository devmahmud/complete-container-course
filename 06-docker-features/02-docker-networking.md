# Docker Networking

Docker networking enables containers to communicate with each other and with the outside world. Understanding Docker networking is crucial for building multi-container applications. In this lesson, we'll explore Docker's networking concepts and how to configure them effectively.

## 🎯 Docker Networking Overview

### Why Container Networking Matters

Containers need to communicate for:
- **Microservices**: Services talking to each other
- **Database Connections**: Apps connecting to databases
- **Load Balancing**: Distributing traffic across containers
- **Service Discovery**: Finding other services dynamically

### Docker Network Types

Docker provides several network drivers:

| Network Type | Driver    | Use Case                        |
| ------------ | --------- | ------------------------------- |
| **Bridge**   | `bridge`  | Default network for containers  |
| **Host**     | `host`    | Direct host networking          |
| **None**     | `none`    | No networking                   |
| **Overlay**  | `overlay` | Multi-host networking           |
| **Macvlan**  | `macvlan` | Direct network interface access |

## 🌉 Bridge Networks

### Default Bridge Network

```bash
# Run container on default bridge
docker run -d --name web nginx

# Run another container
docker run -d --name app my-app:latest

# Containers can communicate by IP
docker exec app ping web
```

### Custom Bridge Network

```bash
# Create custom bridge network
docker network create my-network

# Run containers on custom network
docker run -d --name web --network my-network nginx
docker run -d --name app --network my-network my-app:latest

# Containers can communicate by name
docker exec app ping web
```

### Bridge Network Configuration

```bash
# Create network with custom subnet
docker network create \
  --driver bridge \
  --subnet=172.20.0.0/16 \
  --gateway=172.20.0.1 \
  my-network

# Run container with static IP
docker run -d \
  --name web \
  --network my-network \
  --ip 172.20.0.10 \
  nginx
```

## 🏠 Host Networking

### Host Network Mode

```bash
# Run container with host networking
docker run -d --network host nginx

# Container uses host's network directly
# No port mapping needed
curl http://localhost:80
```

### Host Network Benefits

```bash
# Better performance (no NAT)
docker run -d --network host my-app:latest

# Direct access to host interfaces
docker run -d --network host --privileged network-tool
```

## 🚫 None Network

### No Networking

```bash
# Run container without networking
docker run -d --network none my-app:latest

# Container is completely isolated
docker exec container ping google.com
# Error: no network
```

## 🔧 Network Management

### Creating Networks

```bash
# Create bridge network
docker network create my-bridge

# Create overlay network (for Swarm)
docker network create --driver overlay my-overlay

# Create network with labels
docker network create \
  --label environment=production \
  --label team=backend \
  prod-network
```

### Inspecting Networks

```bash
# List all networks
docker network ls

# Inspect network details
docker network inspect my-network

# View network configuration
docker network inspect --format='{{.IPAM.Config}}' my-network
```

### Connecting Containers

```bash
# Connect running container to network
docker network connect my-network existing-container

# Disconnect container from network
docker network disconnect my-network existing-container

# Run container on multiple networks
docker run -d \
  --name app \
  --network frontend \
  --network backend \
  my-app:latest
```

## 🎯 Real-world Examples

### Web Application Stack

```bash
# Create networks
docker network create frontend
docker network create backend

# Run database
docker run -d \
  --name postgres \
  --network backend \
  -e POSTGRES_PASSWORD=secret \
  postgres:13

# Run Redis
docker run -d \
  --name redis \
  --network backend \
  redis:6

# Run application
docker run -d \
  --name app \
  --network frontend \
  --network backend \
  -p 3000:3000 \
  -e DATABASE_URL=postgres://postgres:secret@postgres:5432/myapp \
  -e REDIS_URL=redis://redis:6379 \
  my-app:latest

# Run load balancer
docker run -d \
  --name nginx \
  --network frontend \
  -p 80:80 \
  -v /path/to/nginx.conf:/etc/nginx/nginx.conf \
  nginx:alpine
```

### Microservices Architecture

```bash
# Create service networks
docker network create user-service
docker network create order-service
docker network create shared

# User service
docker run -d \
  --name user-service \
  --network user-service \
  --network shared \
  -p 3001:3000 \
  user-service:latest

# Order service
docker run -d \
  --name order-service \
  --network order-service \
  --network shared \
  -p 3002:3000 \
  order-service:latest

# Shared database
docker run -d \
  --name database \
  --network shared \
  postgres:13
```

## 🔍 Network Troubleshooting

### Common Issues

1. **Container Can't Reach Each Other**: Check network configuration
2. **Port Conflicts**: Verify port mappings
3. **DNS Resolution**: Check container names and aliases
4. **Network Performance**: Monitor network usage

### Debugging Commands

```bash
# Check container network
docker inspect container-name | grep -A 20 "NetworkSettings"

# Test connectivity
docker exec container-name ping other-container

# View network interfaces
docker exec container-name ip addr show

# Check DNS resolution
docker exec container-name nslookup other-container

# Monitor network traffic
docker exec container-name tcpdump -i eth0
```

### Network Diagnostics

```bash
# Install network tools in container
docker run -it --rm \
  --network my-network \
  nicolaka/netshoot:latest

# Test network connectivity
docker run -it --rm \
  --network my-network \
  alpine:latest \
  ping other-container
```

## 🚀 Advanced Networking

### Network Aliases

```bash
# Create network with aliases
docker run -d \
  --name app \
  --network my-network \
  --network-alias api \
  --network-alias backend \
  my-app:latest

# Access by alias
docker exec other-container ping api
```

### Custom DNS

```bash
# Run container with custom DNS
docker run -d \
  --name app \
  --dns 8.8.8.8 \
  --dns 8.8.4.4 \
  my-app:latest

# Use custom DNS server
docker run -d \
  --name dns-server \
  --network my-network \
  dnsmasq:latest
```

### Network Security

```bash
# Run container with network security options
docker run -d \
  --name secure-app \
  --network my-network \
  --cap-drop=NET_RAW \
  --security-opt=no-new-privileges \
  my-app:latest
```

## 📊 Network Monitoring

### Network Statistics

```bash
# View network usage
docker stats

# Monitor network interfaces
docker exec container-name cat /proc/net/dev

# Check network connections
docker exec container-name netstat -tuln
```

### Network Performance

```bash
# Test network latency
docker exec container-name ping -c 4 other-container

# Test bandwidth
docker run --rm --network my-network \
  alpine:latest \
  wget -O /dev/null http://other-container:3000
```

## 🔧 Docker Compose Networking

### Compose Network Configuration

```yaml
# docker-compose.yml
version: '3.8'
services:
  app:
    image: my-app:latest
    networks:
      - frontend
      - backend
    ports:
      - "3000:3000"

  database:
    image: postgres:13
    networks:
      - backend
    environment:
      - POSTGRES_PASSWORD=secret

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true
```

### Network Aliases in Compose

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

## 🎯 Best Practices

### Network Best Practices

1. **Use Custom Networks**: Avoid default bridge for production
2. **Network Segmentation**: Separate frontend and backend networks
3. **Service Discovery**: Use container names for communication
4. **Security**: Use internal networks for databases
5. **Monitoring**: Monitor network performance and usage

### Security Considerations

```bash
# Use internal networks for sensitive services
docker network create --internal backend

# Run database on internal network only
docker run -d \
  --name database \
  --network backend \
  postgres:13

# Application can access database but external can't
docker run -d \
  --name app \
  --network backend \
  --network frontend \
  my-app:latest
```

### Performance Optimization

```bash
# Use host networking for high-performance apps
docker run -d --network host my-app:latest

# Use custom bridge for better isolation
docker network create --driver bridge my-network

# Optimize network settings
docker run -d \
  --name app \
  --network my-network \
  --sysctl net.core.somaxconn=65535 \
  my-app:latest
```

## 🔍 Troubleshooting Guide

### Common Network Issues

| Issue                            | Cause                    | Solution                 |
| -------------------------------- | ------------------------ | ------------------------ |
| **Containers can't communicate** | Wrong network            | Check network assignment |
| **DNS resolution fails**         | Container name issues    | Use network aliases      |
| **Port conflicts**               | Host port already in use | Change port mapping      |
| **Slow network**                 | NAT overhead             | Use host networking      |

### Debugging Steps

1. **Check Network Configuration**
   ```bash
   docker network inspect my-network
   ```

2. **Test Connectivity**
   ```bash
   docker exec container ping other-container
   ```

3. **Check DNS Resolution**
   ```bash
   docker exec container nslookup other-container
   ```

4. **Monitor Network Traffic**
   ```bash
   docker exec container tcpdump -i eth0
   ```

## 🎉 What's Next

You now understand Docker networking concepts. In the next lesson, we'll explore development containers - how to use containers for development environments.

### Key Takeaways

- Docker provides multiple network types for different use cases
- Bridge networks are the most common for container communication
- Custom networks provide better isolation and security
- Network aliases enable service discovery
- Proper network configuration is crucial for multi-container applications
- Monitoring and troubleshooting skills are essential for production

---

**Next**: [Development Containers](./03-development-containers.md) 