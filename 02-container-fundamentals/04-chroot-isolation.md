# Chroot and Process Isolation

Chroot (change root) is a Unix system call that changes the apparent root directory for the current running process and its children. Combined with namespaces and cgroups, chroot provides the filesystem isolation that completes the container puzzle.

## 🎯 What Is Chroot?

Chroot stands for "change root" and is one of the oldest Unix security features. It allows a process to see a different directory as the root of the filesystem, effectively creating a "jail" for the process.

### Basic Concept

```bash
# Normal process sees the entire filesystem
ls /

# After chroot, process sees only the new root
chroot /path/to/new/root
ls /  # Now shows contents of /path/to/new/root
```

## 🔍 How Chroot Works

### Filesystem Isolation

Chroot provides filesystem isolation by:

1. **Changing Root Directory**: Process sees a different directory as `/`
2. **Limiting Access**: Process can't access files outside the new root
3. **Creating Jails**: Process is "jailed" within the new filesystem

### Example: Creating a Simple Jail

```bash
# Create a minimal filesystem
mkdir -p /tmp/my-jail/{bin,lib,usr}

# Copy essential binaries
cp /bin/bash /tmp/my-jail/bin/
cp /bin/ls /tmp/my-jail/bin/

# Copy required libraries
ldd /bin/bash | grep "=>" | awk '{print $3}' | xargs -I {} cp {} /tmp/my-jail/lib/

# Enter the jail
sudo chroot /tmp/my-jail /bin/bash
```

## 🛠️ Building Container Filesystems

### Creating a Minimal Container Root

```bash
# Create container filesystem structure
mkdir -p container-root/{bin,lib,usr,etc,proc,sys,tmp}

# Copy essential binaries
cp /bin/bash container-root/bin/
cp /bin/ls container-root/bin/
cp /bin/cat container-root/bin/

# Copy required libraries
for binary in container-root/bin/*; do
  ldd "$binary" | grep "=>" | awk '{print $3}' | xargs -I {} cp {} container-root/lib/
done

# Create basic configuration
echo "container-host" > container-root/etc/hostname
echo "127.0.0.1 localhost" > container-root/etc/hosts
```

### Alpine Linux Example

```bash
# Download Alpine Linux rootfs
wget https://dl-cdn.alpinelinux.org/alpine/v3.19/releases/x86_64/alpine-minirootfs-3.19.0-x86_64.tar.gz

# Extract to container root
tar -xzf alpine-minirootfs-3.19.0-x86_64.tar.gz -C container-root/

# Enter the container
sudo chroot container-root /bin/sh
```

## 🐳 Docker and Chroot

### Docker Filesystem Layers

Docker uses a layered filesystem approach:

```bash
# Docker image layers
docker history nginx:latest

# View filesystem layers
docker inspect nginx:latest | grep -A 10 "Layers"
```

### Union Filesystems

Docker uses union filesystems (like overlay2) to combine layers:

```bash
# Check Docker storage driver
docker info | grep "Storage Driver"

# View overlay filesystem
ls /var/lib/docker/overlay2/
```

## 🎯 Process Isolation Techniques

### Combining Chroot with Namespaces

```bash
# Create isolated environment
sudo unshare \
  --pid \
  --net \
  --mount \
  --uts \
  --ipc \
  --user \
  --fork \
  chroot container-root /bin/bash
```

### Complete Container Simulation

```bash
#!/bin/bash
# Simple container implementation

CONTAINER_ROOT="/tmp/container-root"
CONTAINER_NAME="my-container"

# Create container filesystem
mkdir -p "$CONTAINER_ROOT"
cp -r /bin /lib /usr "$CONTAINER_ROOT/" 2>/dev/null || true

# Create isolated environment
sudo unshare \
  --pid \
  --net \
  --mount \
  --uts \
  --ipc \
  --user \
  --fork \
  --mount-proc \
  chroot "$CONTAINER_ROOT" /bin/bash
```

## 🔧 Advanced Chroot Techniques

### Bind Mounts

```bash
# Mount host directories into container
sudo mount --bind /tmp /tmp/container-root/tmp
sudo mount --bind /dev /tmp/container-root/dev

# Enter container with mounted directories
sudo chroot /tmp/container-root /bin/bash
```

### Proc and Sys Filesystems

```bash
# Mount proc filesystem
sudo mount -t proc none /tmp/container-root/proc

# Mount sys filesystem
sudo mount -t sysfs none /tmp/container-root/sys

# Enter container with full filesystem
sudo chroot /tmp/container-root /bin/bash
```

### Network Namespace Integration

```bash
# Create network namespace
sudo ip netns add my-container

# Create veth pair
sudo ip link add veth0 type veth peer name veth1

# Move one end to container namespace
sudo ip link set veth1 netns my-container

# Configure networking
sudo ip addr add 10.0.0.1/24 dev veth0
sudo ip link set veth0 up

# Enter container with network
sudo ip netns exec my-container chroot /tmp/container-root /bin/bash
```

## 🚀 Security Considerations

### Chroot Limitations

1. **Not a Complete Jail**: Processes can escape with privileges
2. **Kernel Access**: Can still access kernel interfaces
3. **Device Access**: May access hardware devices
4. **Namespace Dependency**: Works best with namespaces

### Security Best Practices

```bash
# Drop privileges
sudo chroot /tmp/container-root /bin/bash -c "su - nobody"

# Use read-only filesystem
sudo mount -o bind,ro /tmp/container-root /tmp/container-root

# Limit capabilities
sudo setcap -r /tmp/container-root/bin/* 2>/dev/null || true
```

### Container Security Features

```bash
# Run container with security options
docker run -d \
  --security-opt=no-new-privileges \
  --read-only \
  --tmpfs /tmp \
  nginx
```

## 📊 Filesystem Isolation Comparison

### Different Isolation Levels

| Method                  | Isolation Level | Use Case                       |
| ----------------------- | --------------- | ------------------------------ |
| **Chroot Only**         | Low             | Simple application isolation   |
| **Chroot + Namespaces** | Medium          | Container-like isolation       |
| **Docker Containers**   | High            | Production container isolation |
| **VM Filesystems**      | Very High       | Complete OS isolation          |

### Performance Impact

```bash
# Measure chroot overhead
time chroot /tmp/container-root /bin/ls

# Compare with native execution
time /bin/ls

# Compare with Docker
time docker run alpine ls
```

## 🎯 Real-World Applications

### Application Sandboxing

```bash
# Sandbox untrusted application
sudo chroot /tmp/sandbox /usr/bin/untrusted-app

# Monitor sandbox activity
sudo strace -f -e trace=file chroot /tmp/sandbox /usr/bin/untrusted-app
```

### Development Environments

```bash
# Create development container
mkdir -p /tmp/dev-env/{bin,lib,usr,home}

# Copy development tools
cp -r /usr/bin/gcc /usr/bin/make /tmp/dev-env/bin/
cp -r /usr/include /tmp/dev-env/usr/

# Enter development environment
sudo chroot /tmp/dev-env /bin/bash
```

### Testing Environments

```bash
# Create test environment
mkdir -p /tmp/test-env

# Copy application and dependencies
cp -r /opt/my-app /tmp/test-env/opt/
cp -r /usr/lib/python3 /tmp/test-env/usr/lib/

# Run tests in isolated environment
sudo chroot /tmp/test-env /opt/my-app/run-tests.sh
```

## 🔍 Troubleshooting Chroot

### Common Issues

1. **Missing Libraries**: Process can't find required libraries
2. **Missing Devices**: No access to `/dev` devices
3. **Permission Denied**: Insufficient privileges
4. **Broken Symlinks**: Absolute paths don't work

### Debugging Commands

```bash
# Check what libraries are missing
ldd /bin/bash

# Find missing files
strace -f chroot /tmp/container-root /bin/bash 2>&1 | grep "No such file"

# Check filesystem structure
tree /tmp/container-root -L 2
```

### Fixing Common Problems

```bash
# Copy missing libraries
for lib in $(ldd /bin/bash | grep "=>" | awk '{print $3}'); do
  cp "$lib" /tmp/container-root/lib/
done

# Create essential directories
mkdir -p /tmp/container-root/{dev,proc,sys,tmp}

# Create essential devices
sudo mknod /tmp/container-root/dev/null c 1 3
sudo mknod /tmp/container-root/dev/zero c 1 5
sudo mknod /tmp/container-root/dev/random c 1 8
```

## 🚀 Advanced Techniques

### Multi-Stage Container Building

```bash
# Build minimal container
FROM alpine:latest AS builder
RUN apk add --no-cache build-base
COPY . /app
WORKDIR /app
RUN make

FROM scratch AS runtime
COPY --from=builder /app/binary /binary
CMD ["/binary"]
```

### Custom Root Filesystems

```bash
# Create custom rootfs
mkdir -p custom-rootfs/{bin,lib,usr,etc}

# Add custom applications
cp my-app custom-rootfs/bin/
cp my-lib custom-rootfs/lib/

# Create minimal OS
echo "#!/bin/sh" > custom-rootfs/init
chmod +x custom-rootfs/init

# Build container image
tar -czf custom-rootfs.tar.gz -C custom-rootfs .
```

## 📈 Performance Optimization

### Filesystem Optimization

```bash
# Use tmpfs for temporary files
mount -t tmpfs none /tmp/container-root/tmp

# Use overlay filesystem for efficiency
mount -t overlay overlay \
  -o lowerdir=/base,upperdir=/changes,workdir=/work \
  /tmp/container-root
```

### Memory Optimization

```bash
# Use shared libraries efficiently
cp -r /usr/lib /tmp/container-root/usr/
ln -s /usr/lib /tmp/container-root/lib

# Minimize filesystem size
find /tmp/container-root -type f -exec strip {} \; 2>/dev/null || true
```

## 🎉 What's Next

You've now completed the foundational understanding of containers! You've learned about:

- **Namespaces**: Process, network, and filesystem isolation
- **Cgroups**: Resource management and limits
- **Chroot**: Filesystem isolation and process jailing

In the next section, we'll move from the theoretical foundations to practical Docker usage, starting with Docker images and containers.

### Key Takeaways

- Chroot provides filesystem isolation by changing the root directory
- It works best when combined with namespaces and cgroups
- Docker uses layered filesystems for efficient image storage
- Security considerations are important when using chroot
- Filesystem isolation is the final piece of the container puzzle

---

**Next**: [Docker Images and Containers](../03-docker-basics/01-docker-images-containers.md) 