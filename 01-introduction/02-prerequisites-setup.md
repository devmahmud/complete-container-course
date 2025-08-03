# Prerequisites and Setup

Before we dive into containers, let's ensure your development environment is properly configured. This lesson will guide you through installing Docker and setting up everything you need to follow along with the course.

## 🖥️ System Requirements

### Minimum Requirements
- **RAM**: 8GB (16GB recommended)
- **Storage**: 20GB free space
- **OS**: Windows 10/11, macOS 10.15+, or Linux
- **Processor**: 64-bit x86 or ARM64

### Recommended Setup
- **RAM**: 16GB or more
- **Storage**: 50GB free space (containers can use significant disk space)
- **Network**: Stable internet connection for downloading images

## 🐳 Installing Docker

### Docker Desktop Overview
Docker Desktop is the easiest way to get started with containers. It provides:
- Docker Engine (container runtime)
- Docker CLI (command line interface)
- Docker Compose (multi-container orchestration)
- Visual management interface

### Installation by Operating System

#### Windows
1. **Enable WSL 2** (Windows Subsystem for Linux):
   ```powershell
   # Run as Administrator
   dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
   dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
   ```

2. **Download Docker Desktop**:
   - Visit [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/)
   - Download the installer for your Windows version
   - Run the installer and follow the setup wizard

3. **Enable Virtualization**:
   - Restart your computer
   - Enable virtualization in BIOS (Intel VT-x or AMD-V)
   - Install WSL 2 kernel update from Microsoft

#### macOS
1. **Download Docker Desktop**:
   - Visit [Docker Desktop for Mac](https://docs.docker.com/desktop/install/mac-install/)
   - Choose the appropriate version (Intel or Apple Silicon)
   - Download and run the installer

2. **Post-Installation**:
   - Docker Desktop will start automatically
   - You may need to grant permissions in System Preferences
   - The Docker whale icon will appear in your menu bar

#### Linux
1. **Install Docker Engine**:
   ```bash
   # Ubuntu/Debian
   sudo apt-get update
   sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
   
   # CentOS/RHEL
   sudo yum install docker-ce docker-ce-cli containerd.io docker-compose-plugin
   ```

2. **Start Docker Service**:
   ```bash
   sudo systemctl start docker
   sudo systemctl enable docker
   ```

3. **Add User to Docker Group**:
   ```bash
   sudo usermod -aG docker $USER
   # Log out and back in for changes to take effect
   ```

## 🔧 Verifying Your Installation

### Test Docker Installation
After installation, verify everything is working:

```bash
# Check Docker version
docker --version

# Run a test container
docker run hello-world
```

You should see output similar to:
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

### Check Docker Compose
```bash
docker compose version
```

## 🛠️ Development Environment Setup

### Code Editor
We recommend using Visual Studio Code with these extensions:

1. **Docker Extension**:
   - Install the official Docker extension
   - Provides syntax highlighting for Dockerfiles
   - Integrated container management

2. **Dev Containers Extension**:
   - Enables development inside containers
   - Consistent development environments
   - We'll cover this in detail later

### Terminal Setup
Ensure you have a good terminal experience:

#### Windows
- Use Windows Terminal (recommended)
- Or PowerShell with Oh My Posh
- WSL 2 terminal for Linux commands

#### macOS
- Use Terminal.app or iTerm2
- Install Homebrew for package management
- Consider Oh My Zsh for enhanced shell experience

#### Linux
- Use your preferred terminal emulator
- Consider installing Oh My Zsh or Starship prompt

## 📦 Essential Tools

### Package Managers
Install these tools for a better development experience:

#### Windows (with Chocolatey)
```powershell
# Install Chocolatey first, then:
choco install git nodejs vscode
```

#### macOS (with Homebrew)
```bash
# Install Homebrew first, then:
brew install git node
```

#### Linux
```bash
# Ubuntu/Debian
sudo apt install git nodejs npm

# CentOS/RHEL
sudo yum install git nodejs npm
```

### Git Configuration
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

## 🔍 Docker Desktop Configuration

### Resource Allocation
Docker Desktop uses significant system resources. Configure appropriately:

1. **Open Docker Desktop**
2. **Go to Settings/Preferences**
3. **Navigate to Resources**
4. **Adjust allocations**:
   - **Memory**: 4-8GB (depending on your system)
   - **CPU**: 2-4 cores
   - **Disk**: 50GB minimum

### Advanced Settings
- **Enable WSL 2 integration** (Windows)
- **Enable Kubernetes** (optional, we'll cover this later)
- **Configure proxy settings** if behind corporate firewall

## 🚀 First Steps with Docker

### Understanding Docker Commands
Let's run a few basic commands to get familiar:

```bash
# List Docker images
docker images

# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Get Docker system information
docker info
```

### Docker Hub Account (Optional)
Create a free Docker Hub account for:
- Storing your custom images
- Accessing private repositories
- Following along with advanced examples

## ⚠️ Common Issues and Solutions

### Windows Issues
1. **WSL 2 not working**:
   - Ensure virtualization is enabled in BIOS
   - Update WSL 2 kernel
   - Restart computer after enabling features

2. **Docker Desktop won't start**:
   - Check Windows version compatibility
   - Ensure Hyper-V is enabled
   - Restart Docker Desktop service

### macOS Issues
1. **Permission denied errors**:
   - Grant full disk access to Docker Desktop
   - Check System Preferences > Security & Privacy

2. **Performance issues**:
   - Increase memory allocation in Docker Desktop settings
   - Consider using Docker Desktop with Rosetta 2 (Apple Silicon)

### Linux Issues
1. **Permission denied for Docker commands**:
   - Add user to docker group: `sudo usermod -aG docker $USER`
   - Log out and back in
   - Or use `sudo` with Docker commands

2. **Docker service not starting**:
   - Check system logs: `journalctl -u docker`
   - Ensure Docker daemon is running: `sudo systemctl start docker`

## 📚 Additional Resources

### Official Documentation
- [Docker Documentation](https://docs.docker.com/)
- [Docker Desktop Documentation](https://docs.docker.com/desktop/)
- [Docker Hub](https://hub.docker.com/)

### Community Resources
- [Docker Community Forums](https://forums.docker.com/)
- [Stack Overflow Docker Tag](https://stackoverflow.com/questions/tagged/docker)
- [Reddit r/docker](https://www.reddit.com/r/docker/)

## ✅ Verification Checklist

Before proceeding to the next lesson, ensure you can:

- [ ] Docker Desktop is installed and running
- [ ] `docker --version` shows the installed version
- [ ] `docker run hello-world` executes successfully
- [ ] Docker Compose is available (`docker compose version`)
- [ ] You have a code editor with Docker extensions
- [ ] Terminal/command line is working properly
- [ ] You have sufficient disk space (20GB+ free)

## 🎉 Ready to Continue

Once you've completed the setup and verified everything is working, you're ready to dive into the world of containers! The next lesson will introduce you to the fundamental concepts of containerization.

---

**Next**: [What Are Containers?](../02-container-fundamentals/01-what-are-containers.md) 