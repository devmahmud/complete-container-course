# Development Containers

Development containers provide consistent, isolated development environments that can be shared across teams. In this lesson, we'll explore how to use containers for development workflows.

## 🎯 What Are Development Containers?

### The Problem with Local Development

Traditional development has challenges:
- **Environment Differences**: "Works on my machine"
- **Dependency Conflicts**: Multiple projects with different requirements
- **Setup Complexity**: Time-consuming environment setup
- **Team Consistency**: Different development environments
- **Production Mismatch**: Local vs production differences

### Development Container Solution

Development containers provide:
- **Consistent Environments**: Same environment for all developers
- **Isolation**: No conflicts between projects
- **Easy Setup**: One command to start development
- **Production Parity**: Match production environment
- **Version Control**: Environment configuration in code

## 🚀 VS Code Dev Containers

### Basic Dev Container

```json
// .devcontainer/devcontainer.json
{
  "name": "Node.js Development",
  "image": "node:16-alpine",
  "workspaceFolder": "/workspace",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-vscode.vscode-typescript-next",
        "esbenp.prettier-vscode",
        "ms-vscode.vscode-eslint"
      ]
    }
  },
  "forwardPorts": [3000],
  "postCreateCommand": "npm install"
}
```

### Multi-service Dev Container

```json
// .devcontainer/docker-compose.yml
version: '3.8'
services:
  app:
    build: .
    volumes:
      - .:/workspace:cached
    command: sleep infinity
    environment:
      - NODE_ENV=development
    ports:
      - "3000:3000"

  database:
    image: postgres:13
    environment:
      - POSTGRES_PASSWORD=dev
      - POSTGRES_DB=myapp_dev
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

### Dev Container Configuration

```json
// .devcontainer/devcontainer.json
{
  "name": "Full Stack Development",
  "dockerComposeFile": "docker-compose.yml",
  "service": "app",
  "workspaceFolder": "/workspace",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-vscode.vscode-typescript-next",
        "ms-vscode.vscode-json",
        "bradlc.vscode-tailwindcss"
      ],
      "settings": {
        "terminal.integrated.defaultProfile.linux": "bash",
        "editor.formatOnSave": true
      }
    }
  },
  "forwardPorts": [3000, 5432],
  "postCreateCommand": "npm install && npm run db:setup",
  "postStartCommand": "npm run dev"
}
```

## 🔧 Docker-based Development

### Development Dockerfile

```dockerfile
# Dockerfile.dev
FROM node:16-alpine

# Install development tools
RUN apk add --no-cache \
    git \
    vim \
    curl

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies (including dev dependencies)
RUN npm install

# Copy source code
COPY . .

# Expose development port
EXPOSE 3000

# Start development server
CMD ["npm", "run", "dev"]
```

### Development with Volume Mounts

```bash
# Run development container with volume mount
docker run -it --rm \
  -v $(pwd):/app \
  -v /app/node_modules \
  -p 3000:3000 \
  -e NODE_ENV=development \
  my-app:dev

# Run with hot reload
docker run -it --rm \
  -v $(pwd):/app \
  -v /app/node_modules \
  -p 3000:3000 \
  -e CHOKIDAR_USEPOLLING=true \
  my-app:dev
```

## 🎯 Language-Specific Dev Containers

### Node.js Development

```json
// .devcontainer/devcontainer.json
{
  "name": "Node.js Development",
  "image": "node:16-alpine",
  "workspaceFolder": "/workspace",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-vscode.vscode-typescript-next",
        "esbenp.prettier-vscode",
        "ms-vscode.vscode-eslint",
        "ms-vscode.vscode-npm-script"
      ]
    }
  },
  "forwardPorts": [3000],
  "postCreateCommand": "npm install",
  "postStartCommand": "npm run dev"
}
```

### Python Development

```json
// .devcontainer/devcontainer.json
{
  "name": "Python Development",
  "image": "python:3.9-slim",
  "workspaceFolder": "/workspace",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-python.python",
        "ms-python.flake8",
        "ms-python.black-formatter"
      ]
    }
  },
  "forwardPorts": [8000],
  "postCreateCommand": "pip install -r requirements.txt",
  "postStartCommand": "python manage.py runserver 0.0.0.0:8000"
}
```

### Go Development

```json
// .devcontainer/devcontainer.json
{
  "name": "Go Development",
  "image": "golang:1.19",
  "workspaceFolder": "/workspace",
  "customizations": {
    "vscode": {
      "extensions": [
        "golang.go",
        "ms-vscode.go"
      ]
    }
  },
  "forwardPorts": [8080],
  "postCreateCommand": "go mod download",
  "postStartCommand": "go run main.go"
}
```

## 🔧 Advanced Dev Container Features

### Multi-stage Development

```dockerfile
# Dockerfile.dev
FROM node:16-alpine AS base
WORKDIR /app
COPY package*.json ./
RUN npm install

FROM base AS development
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]

FROM base AS testing
COPY . .
CMD ["npm", "test"]
```

### Development with Services

```yaml
# .devcontainer/docker-compose.yml
version: '3.8'
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    volumes:
      - .:/app:cached
      - /app/node_modules
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgres://postgres:dev@database:5432/myapp_dev
    depends_on:
      - database
    command: npm run dev

  database:
    image: postgres:13
    environment:
      - POSTGRES_PASSWORD=dev
      - POSTGRES_DB=myapp_dev
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data

  redis:
    image: redis:6
    ports:
      - "6379:6379"

volumes:
  postgres-data:
```

## 🚀 Development Workflows

### Hot Reload Development

```bash
# Run with file watching
docker run -it --rm \
  -v $(pwd):/app \
  -v /app/node_modules \
  -p 3000:3000 \
  -e CHOKIDAR_USEPOLLING=true \
  -e WATCHPACK_POLLING=true \
  my-app:dev
```

### Debug Development

```json
// .devcontainer/devcontainer.json
{
  "name": "Debug Development",
  "image": "node:16-alpine",
  "workspaceFolder": "/workspace",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-vscode.vscode-typescript-next",
        "ms-vscode.js-debug"
      ]
    }
  },
  "forwardPorts": [3000, 9229],
  "postCreateCommand": "npm install",
  "postStartCommand": "npm run dev:debug"
}
```

### Testing in Dev Container

```json
// .devcontainer/devcontainer.json
{
  "name": "Test Development",
  "image": "node:16-alpine",
  "workspaceFolder": "/workspace",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-vscode.vscode-typescript-next",
        "ms-vscode.vscode-jest"
      ]
    }
  },
  "forwardPorts": [3000],
  "postCreateCommand": "npm install",
  "postStartCommand": "npm test -- --watch"
}
```

## 🔧 Development Tools

### Development Scripts

```json
// package.json
{
  "scripts": {
    "dev": "nodemon src/index.js",
    "dev:debug": "node --inspect=0.0.0.0:9229 src/index.js",
    "test": "jest",
    "test:watch": "jest --watch",
    "lint": "eslint src/",
    "format": "prettier --write src/"
  }
}
```

### Development Dependencies

```dockerfile
# Install development tools
FROM node:16-alpine

# Install development dependencies
RUN apk add --no-cache \
    git \
    vim \
    curl \
    jq \
    htop

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install all dependencies (including dev)
RUN npm install

# Copy source code
COPY . .

EXPOSE 3000

CMD ["npm", "run", "dev"]
```

## 🎯 Real-world Examples

### Full-stack Development

```yaml
# .devcontainer/docker-compose.yml
version: '3.8'
services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.dev
    volumes:
      - ./frontend:/app:cached
      - /app/node_modules
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
    command: npm run dev

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile.dev
    volumes:
      - ./backend:/app:cached
      - /app/node_modules
    ports:
      - "3001:3001"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgres://postgres:dev@database:5432/myapp_dev
    depends_on:
      - database
    command: npm run dev

  database:
    image: postgres:13
    environment:
      - POSTGRES_PASSWORD=dev
      - POSTGRES_DB=myapp_dev
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

### Microservices Development

```yaml
# .devcontainer/docker-compose.yml
version: '3.8'
services:
  user-service:
    build:
      context: ./user-service
      dockerfile: Dockerfile.dev
    volumes:
      - ./user-service:/app:cached
      - /app/node_modules
    ports:
      - "3001:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgres://postgres:dev@database:5432/users_dev
    depends_on:
      - database

  order-service:
    build:
      context: ./order-service
      dockerfile: Dockerfile.dev
    volumes:
      - ./order-service:/app:cached
      - /app/node_modules
    ports:
      - "3002:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgres://postgres:dev@database:5432/orders_dev
    depends_on:
      - database

  database:
    image: postgres:13
    environment:
      - POSTGRES_PASSWORD=dev
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

## 🔍 Development Debugging

### Debugging Commands

```bash
# Access development container
docker exec -it dev-container bash

# View logs
docker logs dev-container

# Check file changes
docker exec dev-container ls -la /app

# Monitor processes
docker exec dev-container ps aux

# Check environment variables
docker exec dev-container env
```

### Development Troubleshooting

```bash
# Rebuild development container
docker-compose -f .devcontainer/docker-compose.yml build

# Restart development services
docker-compose -f .devcontainer/docker-compose.yml restart

# Clean up development environment
docker-compose -f .devcontainer/docker-compose.yml down -v
```

## 🚀 Best Practices

### Development Best Practices

1. **Use Volume Mounts**: For live code editing
2. **Include Development Tools**: Git, editors, debugging tools
3. **Match Production**: Use similar base images
4. **Fast Feedback**: Enable hot reload
5. **Easy Setup**: One command to start development

### Performance Optimization

```bash
# Use volume mounts for better performance
docker run -it --rm \
  -v $(pwd):/app:cached \
  -v /app/node_modules \
  my-app:dev

# Use bind mounts for development
docker run -it --rm \
  --mount type=bind,source=$(pwd),target=/app \
  --mount type=volume,source=node_modules,target=/app/node_modules \
  my-app:dev
```

## 🎯 Development Workflows

### Git Integration

```json
// .devcontainer/devcontainer.json
{
  "name": "Git Development",
  "image": "node:16-alpine",
  "workspaceFolder": "/workspace",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-vscode.vscode-typescript-next",
        "eamodio.gitlens",
        "mhutchie.git-graph"
      ]
    }
  },
  "forwardPorts": [3000],
  "postCreateCommand": "npm install"
}
```

### Team Development

```json
// .devcontainer/devcontainer.json
{
  "name": "Team Development",
  "image": "node:16-alpine",
  "workspaceFolder": "/workspace",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-vscode.vscode-typescript-next",
        "ms-vscode.live-share",
        "ms-vscode.live-share-audio"
      ]
    }
  },
  "forwardPorts": [3000],
  "postCreateCommand": "npm install"
}
```

## 🎉 What's Next

You now understand how to use development containers. In the next lesson, we'll explore Kubernetes fundamentals - how to orchestrate containers at scale.

### Key Takeaways

- Development containers provide consistent environments
- VS Code integration makes development seamless
- Volume mounts enable live code editing
- Multi-service development is possible
- Development containers improve team productivity
- Best practices ensure smooth development workflows

---

**Next**: [Docker Compose](./04-docker-compose.md)