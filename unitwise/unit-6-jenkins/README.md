# Unit VI: Jenkins

This file contains 10 practical questions with simple solutions for Unit VI topics:

- Jenkins architecture
- Jenkins installation and configuration
- Freestyle and pipeline jobs
- Jenkinsfile
- Maven and Docker integration
- CI/CD deployment flow

## 1. Explain Jenkins architecture with Master and Agent model.

### Solution

Jenkins is a CI/CD automation server.

Architecture:

- `Jenkins Controller (Master)`: manages jobs, UI, plugins, and scheduling
- `Jenkins Agent`: executes build tasks on another machine

Benefits:

- Load distribution
- Faster builds
- Support for multiple environments

Example:

- Controller schedules build
- Agent runs Maven build
- Result is sent back to controller

## 2. Write the steps to install Jenkins.

### Solution

Basic installation steps:

1. Install Java
2. Download Jenkins war or installer
3. Start Jenkins
4. Open Jenkins in browser
5. Unlock Jenkins using initial admin password
6. Install suggested plugins
7. Create admin user

If using `jenkins.war`:

```bash
java -jar jenkins.war
```

Default URL:

`http://localhost:8080`

## 3. Explain Freestyle job and Pipeline job.

### Solution

Freestyle job:

- Simple UI-based configuration
- Good for small tasks
- Less flexible for complex automation

Pipeline job:

- Defined as code using `Jenkinsfile`
- Better for version control
- Better for CI/CD stages

Difference:

- Freestyle is manual and UI-driven
- Pipeline is code-driven and reusable

## 4. Write a simple declarative Jenkins pipeline.

### Solution

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/user/repo.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building project'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
            }
        }
    }
}
```

This pipeline:

- Uses any available agent
- Checks out code
- Runs build and test stages

## 5. Write a Jenkinsfile for a Maven project.

### Solution

```groovy
pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk 'JDK17'
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/user/java-project.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                bat 'mvn package'
            }
        }
    }
}
```

Note:

- `bat` is used on Windows agents
- `sh` is used on Linux agents

## 6. Explain environment variables and parameters in Jenkins pipeline.

### Solution

Environment variables store values used during pipeline execution.

Example:

```groovy
pipeline {
    agent any

    environment {
        APP_NAME = 'demo-app'
    }

    stages {
        stage('Print') {
            steps {
                echo "Application name is ${APP_NAME}"
            }
        }
    }
}
```

Parameters allow users to give input before build starts.

Example:

```groovy
parameters {
    string(name: 'BRANCH_NAME', defaultValue: 'main', description: 'Git branch')
}
```

## 7. How can Jenkins build a Docker image?

### Solution

Example pipeline:

```groovy
pipeline {
    agent any

    stages {
        stage('Build Docker Image') {
            steps {
                bat 'docker build -t myapp:1.0 .'
            }
        }
    }
}
```

Requirements:

- Docker must be installed on Jenkins machine or agent
- Jenkins user must have permission to run Docker

## 8. Write a Jenkins pipeline to build and push Docker image to Docker Hub.

### Solution

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'username/myapp:latest'
    }

    stages {
        stage('Build Image') {
            steps {
                bat 'docker build -t %IMAGE_NAME% .'
            }
        }

        stage('Login and Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat 'docker login -u %DOCKER_USER% -p %DOCKER_PASS%'
                    bat 'docker push %IMAGE_NAME%'
                }
            }
        }
    }
}
```

This pipeline:

- Builds Docker image
- Uses Jenkins credentials securely
- Pushes image to Docker Hub

## 9. Explain Jenkins triggers and post actions.

### Solution

Triggers start builds automatically.

Common triggers:

- `pollSCM`
- GitHub webhook
- Manual trigger
- Scheduled trigger

Post actions run after the pipeline finishes.

Example:

```groovy
post {
    success {
        echo 'Build successful'
    }
    failure {
        echo 'Build failed'
    }
    always {
        echo 'Pipeline finished'
    }
}
```

## 10. Write a complete simple Jenkins pipeline with checkout, build, test, and post actions.

### Solution

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/user/sample-project.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
            }
        }
    }

    post {
        success {
            echo 'Build completed successfully'
        }
        failure {
            echo 'Build failed'
        }
        always {
            echo 'Jenkins job finished'
        }
    }
}
```

Conclusion:

Jenkins is a powerful CI/CD tool used to automate code checkout, build, test, packaging, Docker image creation, and deployment through pipelines.
