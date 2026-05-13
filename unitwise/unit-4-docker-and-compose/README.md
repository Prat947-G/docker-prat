# Unit IV: Docker and Docker Compose

Prepared by: `hackerpra`

## 1. Deployment of WordPress with MySQL using Docker Compose

### Question

Using Docker Compose, write a `docker-compose.yml` file to deploy a WordPress application with a MySQL database using the images WordPress and MySQL. The configuration should include version, services, volumes, and networks, and define environment variables such as `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, and `MYSQL_PASSWORD` for the database service. Configure port mapping to access WordPress on port `8080` of the host, establish a persistent volume for database storage, and ensure service dependency ordering so that the WordPress service starts after the MySQL service.

### Solution

#### Step 1: Create Project Folder

Open PowerShell / Terminal and run:

```powershell
mkdir wordpress-docker
cd wordpress-docker
```

#### Step 2: Create Docker Compose File

Create a file named `docker-compose.yml`

```powershell
notepad docker-compose.yml
```

Paste the following code:

```yaml
version: "3.8"

services:
  db:
    image: mysql:5.7
    container_name: wordpress_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppassword
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - wpnet

  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    restart: always
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppassword
      WORDPRESS_DB_NAME: wordpress
    depends_on:
      - db
    networks:
      - wpnet

volumes:
  db_data:

networks:
  wpnet:
```

#### Step 3: Start Containers

```powershell
docker compose up -d
```

#### Step 4: Check Running Containers

```powershell
docker ps
```

You should see:

- `wordpress_app`
- `wordpress_db`

#### Step 5: Open WordPress in Browser

Open browser and go to:

`http://localhost:8080`

#### Step 6: Complete WordPress Setup

Fill these details:

- Site Title
- Username
- Password
- Email

Click `Install WordPress`.

## 2. Explain Docker architecture with Docker daemon, CLI, and registry.

### Question

Explain Docker architecture and write the role of Docker daemon, Docker CLI, Docker registry, image, and container.

### Solution

Docker architecture has the following parts:

- `Docker CLI`: used to run commands like `docker build`, `docker run`
- `Docker Daemon`: main service that builds images and runs containers
- `Docker Registry`: stores Docker images
- `Image`: template used to create a container
- `Container`: running instance of an image

Working:

1. User gives command through Docker CLI.
2. Docker CLI sends request to Docker daemon.
3. Docker daemon pulls image from Docker Hub if needed.
4. Docker daemon creates and starts the container.

## 3. Write a Dockerfile for a simple Node.js application.

### Question

Write a Dockerfile to containerize a simple Node.js application running on port `3000`.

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

Build and run:

```powershell
docker build -t node-app .
docker run -d -p 3000:3000 node-app
```

## 4. Explain image layering and `.dockerignore`.

### Question

What is image layering in Docker? Also explain the purpose of `.dockerignore`.

### Solution

Image layering means every instruction in a Dockerfile creates a separate layer.

Example layers:

- `FROM`
- `RUN`
- `COPY`
- `CMD`

Benefits:

- Faster build
- Better caching
- Smaller updates

Example `.dockerignore`:

```text
node_modules
.git
*.log
.env
dist
```

It removes unwanted files from build context.

## 5. Explain Docker volumes and bind mounts with one example each.

### Question

Differentiate between Docker volumes and bind mounts with suitable examples.

### Solution

### Volume

- Managed by Docker
- Best for database and persistent application data

Example:

```powershell
docker run -d -v mysql_data:/var/lib/mysql mysql:8
```

### Bind Mount

- Directly links host folder to container folder
- Best for development

Example:

```powershell
docker run -d -v ${PWD}:/app node:18
```

Difference:

- Volume is managed by Docker
- Bind mount uses local host path

## 6. Explain Docker networking and port mapping.

### Question

Write short notes on Docker bridge network, host network, DNS inside Docker, and port mapping.

### Solution

Docker networking allows containers to communicate with each other and with the host.

Types:

- `bridge`: default network
- `host`: shares host network
- `overlay`: used for multi-host communication

Port mapping example:

```powershell
docker run -d -p 8080:80 nginx
```

Meaning:

- Host port = `8080`
- Container port = `80`

Inside Docker network, containers can use service names like `db`, `backend`, and `frontend` for communication.
