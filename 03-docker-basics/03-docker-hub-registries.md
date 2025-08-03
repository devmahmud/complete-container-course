# Docker Hub and Registries

Container registries are essential for sharing and distributing Docker images. Docker Hub is the most popular public registry, but there are many other options for both public and private image storage. In this lesson, we'll explore how to work with registries effectively.

## 🎯 Understanding Container Registries

### What Are Container Registries?

Container registries are storage and distribution systems for Docker images. They allow you to:

- **Store Images**: Save your built images
- **Share Images**: Distribute images to others
- **Version Control**: Manage different versions of images
- **Security**: Control access to private images
- **CI/CD Integration**: Automate image publishing

### Registry Types

1. **Public Registries**: Free, open to everyone
2. **Private Registries**: Restricted access, often paid
3. **Self-hosted Registries**: Run your own registry
4. **Cloud Registries**: Managed by cloud providers

## 🔍 Docker Hub

### Docker Hub Overview

Docker Hub is the world's largest container registry with millions of images:

- **Public Images**: Free access to official and community images
- **Private Repositories**: Paid feature for private images
- **Automated Builds**: Connect to GitHub/Bitbucket for auto-builds
- **Webhooks**: Integrate with CI/CD pipelines

### Docker Hub Features

```bash
# Search for images
docker search nginx

# Search with filters
docker search --filter=stars=100 nginx

# Pull official images
docker pull nginx:latest

# Pull specific version
docker pull nginx:1.21.0
```

### Working with Docker Hub

```bash
# Login to Docker Hub
docker login

# Logout from Docker Hub
docker logout

# Push image to Docker Hub
docker push username/my-image:latest

# Pull image from Docker Hub
docker pull username/my-image:latest
```

## 🚀 Alternative Registries

### Amazon ECR (Elastic Container Registry)

```bash
# Install AWS CLI
pip install awscli

# Configure AWS credentials
aws configure

# Login to ECR
aws ecr get-login-password --region us-west-2 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-west-2.amazonaws.com

# Create repository
aws ecr create-repository --repository-name my-app

# Tag image for ECR
docker tag my-app:latest 123456789012.dkr.ecr.us-west-2.amazonaws.com/my-app:latest

# Push to ECR
docker push 123456789012.dkr.ecr.us-west-2.amazonaws.com/my-app:latest
```

### Google Container Registry (GCR)

```bash
# Install gcloud CLI
curl https://sdk.cloud.google.com | bash

# Login to GCR
gcloud auth configure-docker

# Tag image for GCR
docker tag my-app:latest gcr.io/my-project/my-app:latest

# Push to GCR
docker push gcr.io/my-project/my-app:latest
```

### Azure Container Registry (ACR)

```bash
# Install Azure CLI
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Login to Azure
az login

# Create ACR
az acr create --resource-group my-rg --name myacr --sku Basic

# Login to ACR
az acr login --name myacr

# Tag image for ACR
docker tag my-app:latest myacr.azurecr.io/my-app:latest

# Push to ACR
docker push myacr.azurecr.io/my-app:latest
```

## 🔧 Self-Hosted Registries

### Docker Registry

```bash
# Run local registry
docker run -d \
  --name registry \
  -p 5000:5000 \
  -v registry-data:/var/lib/registry \
  registry:2

# Tag image for local registry
docker tag my-app:latest localhost:5000/my-app:latest

# Push to local registry
docker push localhost:5000/my-app:latest

# Pull from local registry
docker pull localhost:5000/my-app:latest
```

### Harbor Registry

```bash
# Install Harbor
wget https://github.com/goharbor/harbor/releases/download/v2.5.0/harbor-offline-installer-v2.5.0.tgz
tar -xzf harbor-offline-installer-v2.5.0.tgz
cd harbor

# Configure Harbor
cp harbor.yml.tmpl harbor.yml
# Edit harbor.yml with your settings

# Install Harbor
./prepare
./install.sh
```

## 📊 Registry Management

### Image Tagging Strategies

```bash
# Semantic versioning
docker tag my-app:latest my-app:1.0.0
docker tag my-app:latest my-app:1.0
docker tag my-app:latest my-app:1

# Git commit SHA
docker tag my-app:latest my-app:$(git rev-parse --short HEAD)

# Build number
docker tag my-app:latest my-app:build-123

# Environment tags
docker tag my-app:latest my-app:staging
docker tag my-app:latest my-app:production
```

### Image Organization

```bash
# Organization structure
my-org/web-app:latest
my-org/api-server:latest
my-org/database:latest

# Project structure
my-project/frontend:latest
my-project/backend:latest
my-project/database:latest

# Environment structure
my-app:dev
my-app:staging
my-app:production
```

## 🔒 Security Best Practices

### Registry Security

```bash
# Use specific image tags
docker pull nginx:1.21.0

# Scan images for vulnerabilities
docker scan nginx:latest

# Sign images with Docker Content Trust
export DOCKER_CONTENT_TRUST=1
docker push my-app:latest

# Use private registries for sensitive images
docker push private-registry.com/my-app:latest
```

### Access Control

```bash
# Use service accounts for CI/CD
# Create service account in cloud provider
# Use service account credentials for registry access

# Example for GCR
gcloud iam service-accounts create docker-registry \
  --display-name="Docker Registry Service Account"

gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:docker-registry@my-project.iam.gserviceaccount.com" \
  --role="roles/storage.admin"
```

## 🎯 CI/CD Integration

### GitHub Actions Example

```yaml
# .github/workflows/docker.yml
name: Build and Push Docker Image
on:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Login to Docker Hub
      uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKER_HUB_USERNAME }}
        password: ${{ secrets.DOCKER_HUB_TOKEN }}
    
    - name: Build and push
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: |
          my-username/my-app:latest
          my-username/my-app:${{ github.sha }}
```

### GitLab CI Example

```yaml
# .gitlab-ci.yml
stages:
  - build
  - push

build:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t my-app:$CI_COMMIT_SHA .
    - docker tag my-app:$CI_COMMIT_SHA my-app:latest
  only:
    - main

push:
  stage: push
  image: docker:latest
  services:
    - docker:dind
  script:
    - echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
    - docker push my-app:$CI_COMMIT_SHA
    - docker push my-app:latest
  only:
    - main
```

## 📈 Registry Performance

### Image Optimization

```dockerfile
# Multi-stage build for smaller images
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:16-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
CMD ["node", "app.js"]
```

### Registry Mirroring

```bash
# Configure Docker daemon to use mirror
# /etc/docker/daemon.json
{
  "registry-mirrors": [
    "https://mirror.gcr.io",
    "https://dockerhub.azk8s.cn"
  ]
}
```

## 🔍 Troubleshooting

### Common Issues

1. **Authentication Errors**: Check credentials and permissions
2. **Push Failures**: Verify image tags and registry URL
3. **Pull Failures**: Check network connectivity and image existence
4. **Rate Limits**: Docker Hub has rate limits for free accounts

### Debugging Commands

```bash
# Check registry connectivity
curl -I https://registry-1.docker.io/v2/

# Inspect image before push
docker inspect my-app:latest

# Check registry logs
docker logs registry

# Verify image layers
docker history my-app:latest
```

## 🚀 Best Practices

### Registry Best Practices

1. **Use Specific Tags**: Avoid `latest` in production
2. **Scan Images**: Regularly scan for vulnerabilities
3. **Organize Images**: Use consistent naming conventions
4. **Backup Images**: Keep local copies of important images
5. **Monitor Usage**: Track registry usage and costs

### Image Management

```bash
# Clean up old images
docker image prune -a

# Keep only recent versions
docker images --format "{{.Repository}}:{{.Tag}}" | grep my-app | head -n 5

# Backup important images
docker save -o my-app-backup.tar my-app:latest
```

## 🎉 What's Next

You now understand how to work with container registries. In the next lesson, we'll explore container lifecycle management - how to manage the complete lifecycle of your containers from creation to deletion.

### Key Takeaways

- Docker Hub is the most popular public registry
- Cloud providers offer managed registries
- Self-hosted registries provide full control
- Security is crucial for registry management
- CI/CD integration automates image publishing
- Best practices improve efficiency and security

---

**Next**: [Container Lifecycle](./04-container-lifecycle.md) 