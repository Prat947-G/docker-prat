# Unit V: Maven and GitHub Actions

This file contains 10 practical questions with simple solutions for Unit V topics:

- Maven build automation
- POM and lifecycle
- Plugins and dependency management
- Dockerizing Maven apps
- GitHub Actions CI workflows

## 1. Why do we use Maven? Explain its advantages.

### Solution

Maven is a build automation and dependency management tool mainly used for Java projects.

Advantages:

- Standard project structure
- Easy dependency management
- Automated build lifecycle
- Plugin support
- Better project consistency

Maven solves problems like:

- Manual jar handling
- Repeated build commands
- Version conflicts
- Complex project packaging

## 2. Write the standard Maven project directory structure.

### Solution

Standard Maven structure:

```text
project-name/
|-- pom.xml
|-- src/
|   |-- main/
|   |   |-- java/
|   |   |-- resources/
|   |-- test/
|       |-- java/
|       |-- resources/
|-- target/
```

Meaning:

- `src/main/java`: application source code
- `src/main/resources`: config files
- `src/test/java`: test classes
- `target`: compiled output and jar files

## 3. Explain important Maven lifecycle phases.

### Solution

Important Maven lifecycle phases:

1. `validate` checks project structure
2. `compile` compiles source code
3. `test` runs unit tests
4. `package` creates jar or war
5. `verify` checks package quality
6. `install` installs artifact to local repository
7. `deploy` uploads artifact to remote repository

Common command:

```bash
mvn clean install
```

## 4. Write a simple `pom.xml` for a Java project with JUnit dependency.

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

Here:

- `groupId` identifies organization
- `artifactId` identifies project
- `version` identifies release version
- `scope test` means dependency is only used during testing

## 5. Explain dependency scope and transitive dependency.

### Solution

Dependency scope tells Maven where a dependency should be used.

Common scopes:

- `compile`
- `test`
- `provided`
- `runtime`

Transitive dependency means:

- If project A depends on B
- And B depends on C
- Then Maven can automatically bring C into A

Problem:

- Multiple libraries may use different versions of same dependency

Solution:

- Use `dependencyManagement`
- Set explicit versions in `pom.xml`

## 6. Write a Maven plugin example for compiler and surefire plugin.

### Solution

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.11.0</version>
            <configuration>
                <source>17</source>
                <target>17</target>
            </configuration>
        </plugin>

        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>3.2.5</version>
        </plugin>
    </plugins>
</build>
```

Use:

- Compiler plugin compiles Java code
- Surefire plugin runs unit tests

## 7. How do you dockerize a Maven-based Java application?

### Solution

Example Dockerfile:

```dockerfile
FROM maven:3.9.6-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

FROM eclipse-temurin:17
WORKDIR /app
COPY --from=build /app/target/demo-app-1.0.0.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Benefits:

- Uses Maven to build the jar
- Uses smaller runtime image for execution
- Supports multi-stage build

## 8. What is GitHub Actions? Explain workflow, job, step, and runner.

### Solution

GitHub Actions is a CI/CD service used to automate build, test, and deployment tasks.

Main terms:

- `Workflow`: automation file inside `.github/workflows`
- `Job`: a group of steps
- `Step`: one command or action
- `Runner`: machine that executes the workflow

Example flow:

1. Push code to GitHub
2. Workflow starts
3. Runner checks out the code
4. Build and test commands execute

## 9. Write a simple GitHub Actions workflow for a Maven project.

### Solution

File: `.github/workflows/maven.yml`

```yaml
name: Maven CI

on:
  push:
    branches: [ "main" ]
  pull_request:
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

      - name: Build with Maven
        run: mvn clean install
```

This workflow:

- Runs on push and pull request
- Sets up Java
- Builds project using Maven

## 10. How can GitHub Actions build and push a Docker image to GHCR?

### Solution

Example workflow:

```yaml
name: Docker Build and Push

on:
  push:
    branches: [ "main" ]

jobs:
  docker:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ghcr.io/username/demo-app:latest
```

Important points:

- `docker/login-action` logs in to registry
- `docker/build-push-action` builds and pushes the image
- GitHub secrets are used for safe authentication

Conclusion:

Maven automates Java project builds, while GitHub Actions automates CI/CD workflows such as build, test, and container image publishing.
