# Unit V: Maven and GitHub Actions

Prepared by: `hackerpra`

## 1. Create a simple Maven `pom.xml` file.

### Question

Write a simple `pom.xml` file for a Java project with JUnit dependency.

### Solution

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>demo-app</artifactId>
    <version>1.0.0</version>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.2</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

Use:

- `groupId` identifies the organization
- `artifactId` identifies the project
- `version` identifies release version

## 2. Explain the Maven build lifecycle with commands.

### Question

Explain important Maven lifecycle phases and give common commands.

### Solution

Important phases:

1. `validate`
2. `compile`
3. `test`
4. `package`
5. `verify`
6. `install`
7. `deploy`

Useful commands:

```powershell
mvn validate
mvn compile
mvn test
mvn package
mvn clean install
```

## 3. Write a Dockerfile for backend service.

### Question

Create a Dockerfile for a backend application.

### Solution

Example backend Dockerfile for Spring Boot:

```dockerfile
FROM maven:3.9.6-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

FROM eclipse-temurin:17
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

This Dockerfile:

- Builds the jar in stage 1
- Runs the jar in stage 2
- Uses multi-stage build

## 4. Write a Dockerfile for frontend service.

### Question

Create a Dockerfile for a frontend application.

### Solution

Example frontend Dockerfile for React app:

```dockerfile
FROM node:18 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:latest
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

This Dockerfile:

- Builds frontend using Node.js
- Serves built files through Nginx

## 5. Write `docker-compose.yml` and `init.sql` for a multi-container app.

### Question

Write a `docker-compose.yml` file for `frontend + backend + database` and also write a simple `init.sql` file if initialization is required.

### Solution

### `docker-compose.yml`

```yaml
version: "3.8"

services:
  db:
    image: mysql:8
    container_name: app_db
    environment:
      MYSQL_ROOT_PASSWORD: root123
      MYSQL_DATABASE: studentdb
    volumes:
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql

  backend:
    build: ./backend
    container_name: app_backend
    ports:
      - "8080:8080"
    depends_on:
      - db

  frontend:
    build: ./frontend
    container_name: app_frontend
    ports:
      - "3000:80"
    depends_on:
      - backend
```

### `init.sql`

```sql
CREATE TABLE IF NOT EXISTS students (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(100)
);

INSERT INTO students (name) VALUES ('hackerpra');
```

## 6. Write a complete GitHub Actions `ci-cd.yml` file.

### Question

Write a complete `ci-cd.yml` GitHub Actions workflow that builds the project when code is pushed to the `main` branch.

### Solution

Create file:

`.github/workflows/ci-cd.yml`

```yaml
name: CI-CD Pipeline

on:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: Build backend
        run: mvn clean package
        working-directory: ./backend

      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: 18

      - name: Install frontend dependencies
        run: npm install
        working-directory: ./frontend

      - name: Build frontend
        run: npm run build
        working-directory: ./frontend
```

Result:

- On every push to `main`
- Backend is built
- Frontend is built
- CI starts automatically
