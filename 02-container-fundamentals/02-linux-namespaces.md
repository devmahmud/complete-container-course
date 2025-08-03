# Linux Namespaces

Linux namespaces are the fundamental technology that enables container isolation. They allow processes to have their own isolated view of system resources, making containers possible. Understanding namespaces is crucial for grasping how containers work under the hood.

## 🎯 What Are Namespaces?

Namespaces are a Linux kernel feature that provides isolation for different aspects of the system. They allow processes to have their own isolated view of:

- **Process IDs** (PID namespace)
- **Network interfaces** (Network namespace)
- **Mount points** (Mount namespace)
- **Hostname and domain** (UTS namespace)
- **Inter-process communication** (IPC namespace)
- **User IDs** (User namespace)

Think of namespaces as creating "virtual walls" around processes, giving them the illusion that they're running in their own isolated environment.

## 🔍 Types of Namespaces

### 1. PID Namespace (Process Isolation)

The PID namespace isolates process IDs, allowing containers to have their own process tree.

```bash
# View processes in the current namespace
ps aux

# Create a new PID namespace
unshare --pid --fork bash

# Inside the new namespace, process IDs start from 1
ps aux
```

**What it does:**
- Processes in a container see only their own processes
- Process IDs can start from 1 within the container
- The container can't see processes from other containers or the host

### 2. Network Namespace (Network Isolation)

Network namespaces provide isolated network stacks for containers.

```bash
# View network interfaces in current namespace
ip addr show

# Create a new network namespace
ip netns add my-container

# List network namespaces
ip netns list

# Execute command in the new namespace
ip netns exec my-container ip addr show
```

**What it does:**
- Each container has its own network interfaces
- Containers can have their own IP addresses
- Network isolation prevents interference between containers

### 3. Mount Namespace (Filesystem Isolation)

Mount namespaces isolate filesystem mount points.

```bash
# View current mounts
mount

# Create a new mount namespace
unshare --mount --fork bash

# Inside the new namespace, mount changes are isolated
mount --bind /tmp /mnt
```

**What it does:**
- Containers can mount/unmount filesystems without affecting the host
- Each container can have its own root filesystem
- Filesystem changes are isolated to the container

### 4. UTS Namespace (Hostname Isolation)

UTS namespaces isolate hostname and domain name.

```bash
# View current hostname
hostname

# Create a new UTS namespace
unshare --uts --fork bash

# Change hostname in the new namespace
hostname my-container
hostname
```

**What it does:**
- Each container can have its own hostname
- Hostname changes don't affect other containers or the host
- Useful for applications that depend on hostname

### 5. IPC Namespace (Inter-Process Communication)

IPC namespaces isolate System V IPC and POSIX message queues.

```bash
# View current IPC objects
ipcs

# Create a new IPC namespace
unshare --ipc --fork bash

# Inside the new namespace, IPC objects are isolated
ipcs
```

**What it does:**
- Containers can't access IPC objects from other containers
- Each container has its own message queues and semaphores
- Prevents inter-container communication through IPC

### 6. User Namespace (User ID Isolation)

User namespaces allow mapping of user IDs between host and container.

```bash
# View current user
whoami

# Create a new user namespace
unshare --user --fork bash

# Inside the new namespace, you can be root
whoami
```

**What it does:**
- Allows running containers as non-root users
- Maps container user IDs to host user IDs
- Provides security benefits by limiting privileges

## 🛠️ Working with Namespaces

### Creating Isolated Environments

Let's create a simple container-like environment using namespaces:

```bash
# Create a new namespace environment
sudo unshare --pid --net --mount --uts --ipc --user --fork bash

# Inside this environment:
# - Process IDs are isolated
# - Network is isolated
# - Mount points are isolated
# - Hostname can be changed
# - IPC is isolated
# - User mapping is isolated
```

### Practical Example: Container Simulation

```bash
# Create a minimal container environment
sudo unshare \
  --pid \
  --net \
  --mount \
  --uts \
  --ipc \
  --user \
  --fork \
  --mount-proc \
  bash

# Inside this environment:
hostname my-container
mount -t proc none /proc
ip link set lo up
echo "Hello from isolated environment!"
```

## 🔧 Namespace Management

### Viewing Namespaces

```bash
# List all namespaces for current process
ls -la /proc/$$/ns/

# View namespace IDs
readlink /proc/$$/ns/pid
readlink /proc/$$/ns/net
readlink /proc/$$/ns/mnt
```

### Joining Existing Namespaces

```bash
# Join a specific namespace
nsenter --target <PID> --mount --net --pid --uts --ipc bash
```

### Namespace Persistence

```bash
# Create a persistent namespace
ip netns add persistent-ns

# Use the namespace
ip netns exec persistent-ns bash

# Clean up
ip netns del persistent-ns
```

## 🎯 Container Isolation in Action

### Process Isolation Example

```bash
# Start a container
docker run -d --name test-container nginx

# View processes from host perspective
ps aux | grep nginx

# View processes from container perspective
docker exec test-container ps aux
```

### Network Isolation Example

```bash
# Start two containers
docker run -d --name container1 nginx
docker run -d --name container2 nginx

# Check network interfaces in each container
docker exec container1 ip addr show
docker exec container2 ip addr show

# Each container has its own network namespace
```

### Filesystem Isolation Example

```bash
# Start a container
docker run -d --name fs-test alpine

# Create a file in the container
docker exec fs-test touch /tmp/test-file

# Check if the file exists on the host
ls -la /tmp/test-file

# The file is isolated to the container's mount namespace
```

## 🔍 Security Implications

### Namespace Security Benefits

1. **Process Isolation**: Containers can't see or kill processes from other containers
2. **Network Isolation**: Containers have separate network stacks
3. **Filesystem Isolation**: Container filesystem changes don't affect the host
4. **User Isolation**: Container users are mapped to host users

### Security Considerations

1. **Privileged Containers**: Can access host namespaces
2. **Namespace Escapes**: Potential vulnerabilities in namespace implementation
3. **Resource Limits**: Namespaces don't limit resource usage (that's cgroups)
4. **Kernel Vulnerabilities**: Namespace bugs can affect isolation

## 🚀 Advanced Namespace Features

### Nested Namespaces

```bash
# Create nested namespaces
unshare --pid --fork bash
unshare --net --fork bash
unshare --mount --fork bash

# Each level provides additional isolation
```

### Namespace Sharing

```bash
# Share namespaces between containers
docker run -d --name container1 nginx
docker run -d --name container2 --pid=container:container1 nginx

# container2 shares the PID namespace with container1
```

### Custom Namespace Configurations

```bash
# Create container with specific namespace configuration
docker run -d \
  --name custom-ns \
  --pid=host \
  --net=host \
  --uts=host \
  nginx

# This container shares host namespaces (less isolation)
```

## 📊 Namespace Comparison

| Namespace   | Purpose              | Isolation Level | Common Use Cases            |
| ----------- | -------------------- | --------------- | --------------------------- |
| **PID**     | Process isolation    | High            | Container processes         |
| **Network** | Network isolation    | High            | Container networking        |
| **Mount**   | Filesystem isolation | High            | Container filesystems       |
| **UTS**     | Hostname isolation   | Medium          | Container hostnames         |
| **IPC**     | IPC isolation        | Medium          | Inter-process communication |
| **User**    | User ID isolation    | High            | Security and privileges     |

## 🎯 Real-World Applications

### Docker Namespace Usage

Docker uses namespaces to create isolated containers:

```bash
# Docker automatically creates namespaces for containers
docker run -d --name my-app nginx

# Check the namespaces created
docker inspect my-app | grep -i namespace
```

### Kubernetes Namespace Usage

Kubernetes uses namespaces for resource organization:

```bash
# Create a Kubernetes namespace
kubectl create namespace my-app

# Deploy to the namespace
kubectl apply -f deployment.yaml -n my-app
```

## 🔧 Troubleshooting Namespaces

### Common Issues

1. **Permission Denied**: Need appropriate privileges for namespace operations
2. **Namespace Not Found**: Namespace may have been deleted
3. **Isolation Breaks**: Privileged containers can access host namespaces

### Debugging Commands

```bash
# Check current namespaces
ls -la /proc/$$/ns/

# View namespace information
cat /proc/$$/status | grep NStgid

# Check namespace capabilities
cat /proc/$$/status | grep CapEff
```

## 🎉 What's Next

Namespaces provide the foundation for container isolation, but they don't limit resource usage. In the next lesson, we'll explore Control Groups (cgroups) - the technology that enables resource management and limits in containers.

### Key Takeaways

- Namespaces provide isolation for different system resources
- Six main namespace types: PID, Network, Mount, UTS, IPC, and User
- Namespaces create the illusion of isolated environments
- Security benefits come from proper namespace isolation
- Docker and Kubernetes leverage namespaces for container isolation

---

**Next**: [Control Groups (cgroups)](./03-control-groups.md) 