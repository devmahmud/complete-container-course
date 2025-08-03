# Control Groups (cgroups)

Control Groups (cgroups) are the Linux kernel feature that enables resource management and limits in containers. While namespaces provide isolation, cgroups provide resource control - limiting CPU, memory, disk I/O, and network usage for containers.

## 🎯 What Are Control Groups?

Control Groups (cgroups) are a Linux kernel feature that allows you to:

- **Limit resource usage** for groups of processes
- **Measure resource consumption** by containers
- **Prioritize resource allocation** between different groups
- **Prevent resource exhaustion** attacks

Think of cgroups as "resource quotas" that ensure containers can't consume more resources than allocated.

## 🔍 Cgroup Hierarchy

### Cgroup v1 vs v2

Linux has two versions of cgroups:

#### Cgroup v1 (Legacy)
- Multiple hierarchies for different resource types
- More complex but widely supported
- Used by Docker by default

#### Cgroup v2 (Modern)
- Single unified hierarchy
- Simplified interface
- Better performance and features

### Resource Controllers

Cgroups can control various resources:

1. **CPU**: CPU time allocation and limits
2. **Memory**: Memory usage limits
3. **I/O**: Disk and network I/O limits
4. **Network**: Network bandwidth control
5. **PIDs**: Process number limits

## 🛠️ Working with Cgroups

### Viewing Cgroup Information

```bash
# Check cgroup version
mount | grep cgroup

# View cgroup hierarchy
ls /sys/fs/cgroup/

# View current process cgroups
cat /proc/$$/cgroup
```

### Creating Cgroups

```bash
# Create a new cgroup
sudo mkdir /sys/fs/cgroup/memory/my-container

# Set memory limit (100MB)
echo 104857600 > /sys/fs/cgroup/memory/my-container/memory.limit_in_bytes

# Add current process to cgroup
echo $$ > /sys/fs/cgroup/memory/my-container/tasks
```

### Cgroup v2 Example

```bash
# Create cgroup v2 hierarchy
sudo mkdir /sys/fs/cgroup/my-container

# Set memory limit
echo 100M > /sys/fs/cgroup/my-container/memory.max

# Set CPU limit (50% of one core)
echo 50000 > /sys/fs/cgroup/my-container/cpu.max
```

## 🎯 Resource Management

### CPU Control

#### CPU Time Limits

```bash
# Set CPU limit (50% of one core)
echo 50000 > /sys/fs/cgroup/cpu/my-container/cpu.cfs_quota_us
echo 100000 > /sys/fs/cgroup/cpu/my-container/cpu.cfs_period_us

# CPU shares (relative priority)
echo 512 > /sys/fs/cgroup/cpu/my-container/cpu.shares
```

#### CPU Affinity

```bash
# Limit to specific CPU cores
echo 0,1 > /sys/fs/cgroup/cpuset/my-container/cpuset.cpus
```

### Memory Control

#### Memory Limits

```bash
# Set memory limit (512MB)
echo 536870912 > /sys/fs/cgroup/memory/my-container/memory.limit_in_bytes

# Set swap limit
echo 268435456 > /sys/fs/cgroup/memory/my-container/memory.memsw.limit_in_bytes
```

#### Memory Monitoring

```bash
# View current memory usage
cat /sys/fs/cgroup/memory/my-container/memory.usage_in_bytes

# View memory statistics
cat /sys/fs/cgroup/memory/my-container/memory.stat
```

### I/O Control

#### Disk I/O Limits

```bash
# Set read bandwidth limit (1MB/s)
echo "8:0 1048576" > /sys/fs/cgroup/blkio/my-container/blkio.throttle.read_bps_device

# Set write bandwidth limit (2MB/s)
echo "8:0 2097152" > /sys/fs/cgroup/blkio/my-container/blkio.throttle.write_bps_device
```

#### I/O Monitoring

```bash
# View I/O statistics
cat /sys/fs/cgroup/blkio/my-container/blkio.throttle.io_service_bytes
```

## 🐳 Docker and Cgroups

### Docker Cgroup Usage

Docker automatically creates cgroups for containers:

```bash
# Run container with resource limits
docker run -d \
  --name limited-container \
  --memory=512m \
  --cpus=0.5 \
  --pids-limit=100 \
  nginx

# View container cgroups
docker inspect limited-container | grep -i cgroup
```

### Docker Resource Limits

```bash
# Memory limits
docker run -d --memory=1g --memory-swap=2g nginx

# CPU limits
docker run -d --cpus=2.0 nginx

# CPU shares (relative priority)
docker run -d --cpu-shares=512 nginx

# I/O limits
docker run -d --device-read-bps=/dev/sda:1mb nginx
```

### Viewing Docker Cgroups

```bash
# Find container cgroup
docker inspect <container-id> | grep -i cgroup

# View cgroup files
ls /sys/fs/cgroup/memory/docker/<container-id>/

# Monitor resource usage
cat /sys/fs/cgroup/memory/docker/<container-id>/memory.usage_in_bytes
```

## 📊 Resource Monitoring

### Cgroup Statistics

```bash
# CPU usage
cat /sys/fs/cgroup/cpu/my-container/cpuacct.usage

# Memory usage
cat /sys/fs/cgroup/memory/my-container/memory.usage_in_bytes

# I/O statistics
cat /sys/fs/cgroup/blkio/my-container/blkio.throttle.io_service_bytes
```

### Docker Stats

```bash
# Real-time container statistics
docker stats

# Specific container stats
docker stats <container-name>

# Stats in JSON format
docker stats --no-stream --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

## 🔧 Advanced Cgroup Features

### Cgroup v2 Features

```bash
# Unified hierarchy
ls /sys/fs/cgroup/

# Pressure stall information
cat /sys/fs/cgroup/my-container/memory.pressure

# CPU weight (v2)
echo 100 > /sys/fs/cgroup/my-container/cpu.weight
```

### Subgroup Management

```bash
# Create subgroups
mkdir /sys/fs/cgroup/memory/my-container/subgroup1
mkdir /sys/fs/cgroup/memory/my-container/subgroup2

# Set different limits for subgroups
echo 256M > /sys/fs/cgroup/memory/my-container/subgroup1/memory.max
echo 128M > /sys/fs/cgroup/memory/my-container/subgroup2/memory.max
```

## 🎯 Real-World Examples

### Web Application Limits

```bash
# Run web app with resource limits
docker run -d \
  --name web-app \
  --memory=1g \
  --cpus=1.0 \
  --pids-limit=200 \
  --device-read-bps=/dev/sda:10mb \
  nginx
```

### Database Container Limits

```bash
# Run database with specific limits
docker run -d \
  --name postgres-db \
  --memory=2g \
  --cpus=2.0 \
  --pids-limit=500 \
  --device-write-bps=/dev/sda:5mb \
  postgres:13
```

### Development Environment

```bash
# Development container with generous limits
docker run -d \
  --name dev-env \
  --memory=4g \
  --cpus=4.0 \
  --pids-limit=1000 \
  --device-read-bps=/dev/sda:50mb \
  --device-write-bps=/dev/sda:25mb \
  node:16
```

## 🔍 Troubleshooting Cgroups

### Common Issues

1. **Permission Denied**: Need appropriate privileges for cgroup operations
2. **Resource Exhaustion**: Container hits resource limits
3. **Cgroup Not Found**: Cgroup may have been deleted
4. **Version Mismatch**: Using v1 commands with v2 cgroups

### Debugging Commands

```bash
# Check cgroup version
mount | grep cgroup

# View cgroup hierarchy
tree /sys/fs/cgroup/

# Check process cgroups
cat /proc/$$/cgroup

# Monitor resource usage
watch -n 1 'cat /sys/fs/cgroup/memory/my-container/memory.usage_in_bytes'
```

### Performance Monitoring

```bash
# CPU usage over time
while true; do
  echo "$(date): $(cat /sys/fs/cgroup/cpu/my-container/cpuacct.usage)"
  sleep 1
done

# Memory usage over time
while true; do
  echo "$(date): $(cat /sys/fs/cgroup/memory/my-container/memory.usage_in_bytes)"
  sleep 1
done
```

## 🚀 Best Practices

### Resource Planning

1. **Monitor Usage**: Track actual resource consumption
2. **Set Realistic Limits**: Don't set limits too low or too high
3. **Consider Burst**: Allow for temporary resource spikes
4. **Plan for Growth**: Leave room for application scaling

### Security Considerations

1. **Prevent DoS**: Use limits to prevent resource exhaustion attacks
2. **Isolate Resources**: Ensure containers can't affect each other
3. **Monitor Limits**: Alert when containers approach limits
4. **Graceful Degradation**: Handle resource exhaustion gracefully

### Performance Optimization

1. **Right-Size Limits**: Match limits to actual needs
2. **Use Appropriate Controllers**: Choose the right cgroup controllers
3. **Monitor Overhead**: Cgroups have minimal performance impact
4. **Update Regularly**: Keep cgroup configuration current

## 📈 Cgroup Metrics

### Key Metrics to Monitor

| Metric           | Description         | Impact              |
| ---------------- | ------------------- | ------------------- |
| **CPU Usage**    | CPU time consumed   | Performance         |
| **Memory Usage** | Memory consumed     | Stability           |
| **I/O Usage**    | Disk/network I/O    | Throughput          |
| **PIDs**         | Number of processes | Resource management |

### Monitoring Tools

```bash
# Built-in monitoring
docker stats

# Custom monitoring script
#!/bin/bash
while true; do
  echo "=== $(date) ==="
  echo "CPU: $(cat /sys/fs/cgroup/cpu/my-container/cpuacct.usage)"
  echo "Memory: $(cat /sys/fs/cgroup/memory/my-container/memory.usage_in_bytes)"
  echo "I/O: $(cat /sys/fs/cgroup/blkio/my-container/blkio.throttle.io_service_bytes)"
  sleep 5
done
```

## 🎉 What's Next

Cgroups provide the resource management capabilities that make containers practical for production use. In the next lesson, we'll explore chroot and process isolation - the final piece of the container puzzle.

### Key Takeaways

- Cgroups provide resource management and limits for containers
- They control CPU, memory, I/O, and other resources
- Docker automatically creates cgroups for containers
- Cgroup v2 provides a unified interface
- Resource monitoring is essential for container management
- Proper resource limits prevent resource exhaustion attacks

---

**Next**: [Chroot and Process Isolation](./04-chroot-isolation.md) 