# Docker — Quick Revision Notes

## 1. What is Docker?

Docker is an open-source platform used to build, package, distribute and run applications inside isolated environments called **containers**.

It packages an application along with its dependencies, libraries and runtime so it can run consistently across different environments.

### Problems Docker Solves
- Environment inconsistency (works on my machine).
- Dependency and version conflicts.
- Difficult application deployment.
- Application isolation.
- Heavy resource usage compared to traditional VMs.

---

## 2. Docker vs Virtual Machine

| Docker | Virtual Machine |
|---|---|
| Shares host OS kernel | Has its own guest OS |
| Lightweight | Generally heavyweight |
| Fast startup | Slower startup |
| Less resource consumption | More resource consumption |
| OS-level isolation | Hardware-level virtualization |

---

## 3. Docker Architecture

Docker follows a **Client-Server Architecture**.

### Main Components

1. **Docker Client:** CLI used to execute Docker commands.
2. **Docker Daemon (dockerd):** Background service responsible for managing images, containers, networks and volumes.
3. **Docker REST API:** Communication interface between client and daemon.
4. **Docker Objects:** Images, containers, networks and volumes.
5. **Docker Registry:** Stores and distributes Docker images.

### Workflow

```text
Docker Client
     |
     v
Docker REST API
     |
     v
Docker Daemon
     |
     v
Docker Objects
(Images, Containers, Networks, Volumes)
```

---

## 4. Important Docker Terminologies

### 4.1 Docker Image
- Read-only template used to create containers.
- Contains application code, runtime and dependencies.
- Example: `node:22`, `nginx:alpine`.

### 4.2 Docker Container
- Runnable instance of a Docker image.
- Multiple containers can be created from one image.
- Isolated environment for running applications.

**Image = Blueprint | Container = Running instance**

### 4.3 Dockerfile
- Text file containing instructions to build a Docker image.
- Defines the application environment and build process.

### 4.4 Image Layers
- Docker images are built from multiple filesystem layers.
- Each applicable Dockerfile instruction contributes to the image.
- Docker uses layer caching to speed up builds.

### 4.5 Docker Registry
- Stores and distributes Docker images.
- Examples: Docker Hub, Amazon ECR, GitHub Container Registry.

### 4.6 Docker Repository
- A named collection of related images inside a registry.

### 4.7 Docker Tag
- Identifies a particular image version or variant.
- Example: `node:22`, `node:20`, `node:22-alpine`.

### 4.8 Docker Volume
- Stores persistent data outside the container's writable layer.
- Data survives container removal.

### 4.9 Docker Network
- Allows containers to communicate with each other and external systems.

### 4.10 Docker Compose
- Tool used to define and run multi-container applications.
- Uses a YAML file (`compose.yaml`).

### 4.11 Docker Engine
- Technology responsible for building and running containers.
- Includes Docker Daemon, API and CLI.

### 4.12 Docker Hub
- Public image registry where developers can upload, download and share images.

---

## 5. Important Docker Commands

### 5.1 Basic Commands

```bash
docker --version       # Docker version
docker version         # Client and server version
docker info            # Docker system information
docker help            # Help
```

### 5.2 Image Commands

```bash
docker pull nginx             # Download image
docker images                 # List images
docker build -t my-app .      # Build image
docker rmi my-app             # Remove image
docker image inspect nginx   # Inspect image
docker history nginx         # Image layer history
```

### 5.3 Container Commands

```bash
docker run nginx                    # Create and start container
docker run -d nginx                 # Run in background
docker run -d --name app nginx      # Assign container name
docker run -d -p 8080:80 nginx      # Port mapping

docker ps                           # Running containers
docker ps -a                        # All containers

docker stop app                     # Stop container
docker start app                    # Start container
docker restart app                  # Restart container
docker rm app                       # Remove container
docker rm -f app                    # Force remove

docker logs app                     # View logs
docker logs -f app                  # Follow live logs
docker exec -it app bash            # Enter container
docker exec -it app sh              # Alternative shell
docker inspect app                  # Container details
docker stats                        # Resource usage
docker top app                      # Container processes
```

### 5.4 Volume Commands

```bash
docker volume create my-volume
docker volume ls
docker volume inspect my-volume
docker volume rm my-volume
```

### 5.5 Network Commands

```bash
docker network ls
docker network create my-network
docker network inspect my-network
docker network connect my-network app
docker network disconnect my-network app
docker network rm my-network
```

### 5.6 Cleanup Commands

```bash
docker container prune    # Remove stopped containers
docker image prune        # Remove unused images
docker volume prune       # Remove unused volumes
docker network prune      # Remove unused networks
docker system prune       # General cleanup
```

---

## 6. Dockerfile Instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Defines base image |
| `WORKDIR` | Sets working directory |
| `COPY` | Copies files into image |
| `ADD` | Copies files with additional features |
| `RUN` | Executes commands during image building |
| `CMD` | Defines default startup command |
| `ENTRYPOINT` | Defines main container executable |
| `EXPOSE` | Documents intended container port |
| `ENV` | Defines environment variables |
| `ARG` | Defines build-time variables |
| `VOLUME` | Declares a mount point |
| `USER` | Sets the execution user |
| `LABEL` | Adds image metadata |
| `HEALTHCHECK` | Defines a container health check |

### Important Differences

**RUN vs CMD vs ENTRYPOINT**

- RUN: Executes during image building.
- CMD: Sets the default command at container startup.
- ENTRYPOINT: Defines the main executable at container startup.

**COPY vs ADD**

- COPY: Copies files and directories.
- ADD: Supports additional features such as extracting local tar archives.

**ARG vs ENV**

- ARG: Primarily used during image building.
- ENV: Sets environment variables in the resulting image configuration and containers.

---

## 7. Port Mapping

Port mapping connects a host machine port to a container port.

Syntax:

```bash
docker run -p HOST_PORT:CONTAINER_PORT image
```

Example:

```bash
docker run -d -p 3000:3000 my-app
```

- First `3000`: Host port.
- Second `3000`: Container port.

Access:

```text
http://localhost:3000
```

**Important:** EXPOSE does not publish ports. The `-p` option publishes them.

---

## 8. Docker Storage

Docker provides three main storage mechanisms.

### 8.1 Volume
- Managed by Docker.
- Used for persistent data.
- Survives container removal.

```bash
docker volume create my-data

docker run -d \
  -v my-data:/data \
  nginx
```

### 8.2 Bind Mount
- Mounts a specific host file or directory inside a container.
- Useful during development.

```bash
docker run -v "${PWD}:/app" my-app
```

### 8.3 tmpfs Mount
- Stores temporary data in memory.
- Data does not persist after the container stops.

---

## 9. Docker Networking

Docker networking allows containers to communicate.

### Types of Networks

1. **Bridge:** Default networking driver for containers on a single Docker host.
2. **Host:** Container shares the host's network namespace.
3. **None:** Disables normal container networking.

### Container Communication

Containers connected to the same user-defined bridge network can communicate using container names.

Example:

```bash
docker network create my-network

docker run -d \
  --name mongo \
  --network my-network \
  mongo

docker run -d \
  --name backend \
  --network my-network \
  my-backend
```

Backend connection string:

```text
mongodb://mongo:27017/mydb
```

---

## 10. Docker Compose

Docker Compose manages multiple containers using a YAML configuration file.

Example: MERN application with backend and MongoDB.

### compose.yaml

```yaml
services:
  backend:
    build: ./backend
    ports:
      - "3000:3000"
    environment:
      - MONGO_URL=mongodb://mongo:27017/mydb
    depends_on:
      - mongo

  mongo:
    image: mongo
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
```

### Important Commands

```bash
docker compose up -d       # Start services
docker compose down        # Stop and remove services
docker compose build       # Build images
docker compose up --build  # Build and start
docker compose ps          # List services
docker compose logs        # View logs
docker compose logs -f     # Follow logs
docker compose exec backend sh  # Enter backend
```

---

## 11. Multi-Stage Docker Build

Multi-stage builds use multiple `FROM` instructions in one Dockerfile.

Used to separate the build environment from the final runtime environment.

Example: React + Nginx.

```dockerfile
# Build stage
FROM node:22 AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80
```

### Benefits
- Smaller final image.
- Removes unnecessary build dependencies.
- Separates build and production environments.

---

## 12. Docker Hub and Image Sharing

Docker Hub is a registry for storing and sharing Docker images.

### Workflow

**1. Login**

```bash
docker login
```

**2. Build image**

```bash
docker build -t username/my-app:v1 .
```

**3. Push image**

```bash
docker push username/my-app:v1
```

**4. Pull image**

```bash
docker pull username/my-app:v1
```

**5. Run image**

```bash
docker run -d -p 3000:3000 username/my-app:v1
```

---

## 13. Docker and AWS Deployment

Docker packages the application, while AWS services store and run it.

### Important AWS Services

| Service | Purpose |
|---|---|
| ECR | Stores Docker images |
| ECS | Manages and runs containers |
| Fargate | Runs containers without managing EC2 servers |
| EC2 | Provides virtual servers |
| ALB | Distributes incoming traffic |
| IAM | Manages permissions |
| CloudWatch | Logs and monitoring |

### Deployment Architecture

```text
Application Code
      |
      v
  Dockerfile
      |
      v
  Docker Build
      |
      v
  Docker Image
      |
      v
  Amazon ECR
      |
      v
  Amazon ECS
      |
      v
   ECS Task
      |
      v
  Application
      |
      v
Application Load Balancer
      |
      v
   Internet
```

### Deployment Commands

**1. Build image**

```bash
docker build -t my-app .
```

**2. Create ECR repository**

```bash
aws ecr create-repository --repository-name my-app
```

**3. Authenticate Docker with ECR**

```bash
aws ecr get-login-password --region ap-south-1 |
docker login --username AWS --password-stdin ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com
```

**4. Tag image**

```bash
docker tag my-app:latest ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/my-app:latest
```

**5. Push image**

```bash
docker push ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/my-app:latest
```

**6. ECS deployment**

- Create ECS Task Definition.
- Configure container image, CPU, memory and port.
- Create ECS Service.
- Configure Application Load Balancer.
- Access application using ALB DNS.

### Important Distinction

- Docker: Builds and packages applications.
- ECR: Stores Docker images.
- ECS: Runs and manages containers.
- ALB: Routes incoming application traffic.

---

# 14. Important Docker Concepts to Remember

| Term | Meaning |
|---|---|
| Dockerfile | Instructions to build an image |
| Image | Read-only application template |
| Container | Running instance of an image |
| Registry | Stores images |
| Repository | Collection of related images |
| Tag | Image version identifier |
| Volume | Persistent storage |
| Network | Container communication |
| Compose | Multi-container management |
| Docker Engine | Builds and runs containers |
| Port Mapping | Connects host and container ports |
| Multi-stage Build | Separates build and runtime stages |

---

**Final workflow to remember:**

```text
Code → Dockerfile → Image → Container
                     |
                     v
                  Registry
                     |
                     v
                  Cloud
```


//Extra notes from apna college tutorial:

## Port Binding: 
Port binding in Docker is the process of mapping a host machine's port to a container's port to allow external access to the application running inside the container.
 docker run -p HOST_PORT:CONTAINER_PORT image  // syntax
 suppose host port => 8080 and container port =>3000
 when you type http://localhost:8080 in your browser it will redirect you to the container's port 3000

 ### Docker Network

A Docker Network allows containers to communicate with each other and external systems.

**Types of Docker Networks:**
- **Bridge:** Communication between containers on the same network (default).
- **Host:** Container shares the host machine's network.
- **None:** Disables container networking.
- **Overlay:** Communication between containers on different Docker hosts.

**Important Commands:**

```bash
docker network ls                      # List networks
docker network create my-network       # Create network
docker network inspect my-network      # Inspect network
docker network connect my-network app  # Connect container
docker network rm my-network           # Remove network

### Docker Compose

Docker Compose is a tool used to define and run multiple containers using a single YAML file (`docker-compose.yml`).

**Why use Docker Compose?**
- Runs multiple containers together.
- Manages services, networks, and volumes.
- Starts and stops the entire application with simple commands.

yaml file has instruction for creating the different containers and docker compose create the container by reading this file

**docker compose command:**
docker compose up          # Start services
docker compose up -d       # Run in background
docker compose down        # Stop and remove containers
docker compose build       # Build images
docker compose ps          # List running services
docker compose logs        # View logs

**Example: `docker-compose.yml`**   // identation is important in this file

```yaml
services:    //service name can be anything eg: backend   

  backend:   
    build: .
    ports:
      - "3000:3000"

  mongodb:
    image: mongo
    ports:
      - "27017:27017"

### Docker Volume

A **Docker Volume** is used to store data generated by containers so that it persists even after a container is stopped or deleted.

**Why use Docker Volumes?**
- Prevents data loss when containers are deleted.
- Allows multiple containers to share data.
- Keeps data separate from the container lifecycle.

**Important Commands:**

```bash
docker volume ls                  # List volumes
docker volume create my-volume    # Create volume
docker volume inspect my-volume   # Inspect volume
docker volume rm my-volume        # Remove volume
docker volume prune               # Remove unused volumes

Attach volume:
docker run -v myvolume:/app/data nginx

Types of Storage:
1. Volume     -> Docker managed storage.
2. Bind Mount -> Host directory mapped to container.
3. tmpfs      -> Temporary RAM storage.

Syntax of Docker Bind Mount:
docker run -d -v <host_path>:<container_path> <image_name> //


-----------------------------  ------------------------------------------ --------------------------------- -------------------------