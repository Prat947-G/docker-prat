# Unit IV: Docker and Docker Compose

This file contains 10 practical questions with simple solutions for Unit IV topics:

- Containers and Docker basics
- Docker architecture
- Dockerfile
- Images, volumes, networks
- Docker Compose and multi-container applications

## 1. What is the difference between a virtual machine and a container?

### Solution

A virtual machine contains a full guest operating system, while a container shares the host OS kernel.

- VM is heavier and uses more resources.
- Container is lightweight and starts faster.
- VM provides full OS isolation.
- Container provides process-level isolation.

Example:

- Virtual machine: runs Ubuntu on top of VirtualBox.
- Container: runs Nginx using Docker on the same host kernel.

## 2. Write basic Docker architecture and explain its components.

### Solution

Docker architecture mainly includes:

- `Docker Client`: where commands like `docker run` are executed.
- `Docker Daemon`: service that builds, runs, and manages containers.
- `Docker Registry`: stores Docker images.
- `Docker Objects`: images, containers, volumes, and networks.

Flow:

1. User runs a command using Docker CLI.
2. Docker CLI sends request to Docker daemon.
3. Docker daemon pulls image from registry if needed.
4. Docker daemon creates and runs the container.

## 3. Write a command to pull and run an Nginx container on port 8080.

### Solution

Command:

```bash
docker run -d -p 8080:80 --name mynginx nginx
```

Explanation:

- `-d` runs the container in detached mode.
- `-p 8080:80` maps host port 8080 to container port 80.
- `--name mynginx` gives the container a custom name.
- `nginx` is the image name.

To verify:

```bash
docker ps
```

Open:

`http://localhost:8080`

## 4. Explain container images and image layers.

### Solution

A Docker image is a read-only template used to create containers.

Each Docker image is built in layers:

- Base layer from `FROM`
- Package installation layer from `RUN`
- File copy layer from `COPY`
- Configuration layer from `ENV`, `CMD`, etc.

Advantages of layers:

- Faster builds because unchanged layers are reused
- Efficient storage
- Easy image sharing

Example:

```dockerfile
FROM python:3.11
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

## 5. Write a Dockerfile for a simple Node.js application.

### Solution

```dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

Explanation:

- `FROM node:18` uses Node.js base image.
- `WORKDIR /app` sets working directory.
- `COPY package*.json ./` copies package files first.
- `RUN npm install` installs dependencies.
- `COPY . .` copies application files.
- `EXPOSE 3000` documents container port.
- `CMD` starts the app.

Build and run:

```bash
docker build -t my-node-app .
docker run -d -p 3000:3000 my-node-app
```

## 6. What is the use of `.dockerignore`? Give an example.

### Solution

`.dockerignore` is used to exclude unnecessary files from the build context.

Benefits:

- Faster image build
- Smaller build context
- Better security

Example:

```text
node_modules
.git
*.log
.env
dist
```

This prevents Docker from sending these files during `docker build`.

## 7. Explain Docker volumes and bind mounts with examples.

### Solution

Docker volumes and bind mounts are used for persistent data.

Volume:

- Managed by Docker
- Better for databases and container data

Example:

```bash
docker run -d -v mydata:/var/lib/mysql mysql:8
```

Bind mount:

- Maps a host folder to a container folder
- Useful during development

Example:

```bash
docker run -d -v ${PWD}:/app node:18
```

Difference:

- Volume is Docker-managed.
- Bind mount directly uses host path.

## 8. Write short notes on Docker networking and port mapping.

### Solution

Docker networking connects containers with each other and with the outside world.

Common network types:

- `bridge`: default network for containers on one host
- `host`: container shares host network
- `overlay`: used in multi-host environments

Port mapping:

```bash
docker run -d -p 5000:80 nginx
```

This maps:

- Host port `5000`
- Container port `80`

Inside a user-defined Docker network, containers can talk using service or container names.

## 9. Write a simple `docker-compose.yml` file for WordPress and MySQL.

### Solution

```yaml
version: "3.8"

services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root123
      MYSQL_DATABASE: wordpress_db
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wp123
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    depends_on:
      - db
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_NAME: wordpress_db
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wp123

volumes:
  db_data:
```

Run command:

```bash
docker compose up -d
```

## 10. Explain image tagging, registries, and pushing an image to Docker Hub.

### Solution

Image tagging is used to give version names to Docker images.

Build image:

```bash
docker build -t myapp:1.0 .
```

Tag for Docker Hub:

```bash
docker tag myapp:1.0 username/myapp:1.0
```

Login:

```bash
docker login
```

Push:

```bash
docker push username/myapp:1.0
```

Important registries:

- Docker Hub
- GitHub Container Registry (GHCR)
- Private registries

Conclusion:

Docker makes application packaging, deployment, and scaling easier by using containers, images, networks, volumes, and Compose.
