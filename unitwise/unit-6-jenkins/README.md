# Unit VI: Jenkins

Prepared by: `hackerpra`

This unit is aligned with the provided Jenkins PDF topics.

## 1. Implementation of a CI pipeline using Jenkins for Python testing.

### Question

Implement a Continuous Integration pipeline using Jenkins for Python testing.

### Solution

#### Step 1: Create Python project files

Create `app.py`

```python
def add(a, b):
    return a + b
```

Create `test_app.py`

```python
from app import add

def test_add():
    assert add(2, 3) == 5
```

#### Step 2: Create Jenkins pipeline

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/user/python-project.git'
            }
        }

        stage('Test') {
            steps {
                bat 'pytest'
            }
        }
    }
}
```

Result:

- Jenkins checks out code
- Runs Python test automatically

## 2. Implementation of automatic build trigger using Poll SCM.

### Question

How do you configure Jenkins to trigger a build automatically using `Poll SCM`?

### Solution

Steps:

1. Open Jenkins job
2. Click `Configure`
3. Go to `Build Triggers`
4. Select `Poll SCM`
5. Add schedule:

```text
H/2 * * * *
```

Meaning:

- Jenkins checks Git changes every 2 minutes
- If changes are found, build starts automatically

## 3. Implementation of CI pipeline using Jenkinsfile with Pipeline Script from SCM.

### Question

Write the steps to run a Jenkins pipeline using `Jenkinsfile` from SCM.

### Solution

Steps:

1. Create `Jenkinsfile` in GitHub repository
2. Open Jenkins
3. Create new `Pipeline` job
4. In pipeline section choose `Pipeline script from SCM`
5. Select `Git`
6. Enter repository URL
7. Save and build

Sample `Jenkinsfile`:

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Build started from SCM Jenkinsfile'
            }
        }
    }
}
```

## 4. CI pipeline with GitHub webhook integration using Jenkins and ngrok.

### Question

Explain how to connect GitHub webhook with Jenkins using ngrok.

### Solution

Steps:

1. Start Jenkins on local machine
2. Start ngrok:

```powershell
ngrok http 8080
```

3. Copy public ngrok URL
4. Open GitHub repository
5. Go to `Settings > Webhooks`
6. Add webhook URL:

```text
https://your-ngrok-url/github-webhook/
```

7. In Jenkins job, enable `GitHub hook trigger for GITScm polling`

Result:

- Push to GitHub triggers Jenkins build automatically

## 5. Automated container deployment using Jenkins and Docker (NGINX).

### Question

Write a Jenkins pipeline to build and run an NGINX container automatically.

### Solution

```groovy
pipeline {
    agent any

    stages {
        stage('Pull NGINX Image') {
            steps {
                bat 'docker pull nginx'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker run -d -p 8085:80 --name mynginx nginx'
            }
        }
    }
}
```

Check container:

```powershell
docker ps
```

Open:

`http://localhost:8085`

## 6. Jenkins pipeline for Maven build, test, and package.

### Question

Write a Jenkins pipeline for a Maven-based Java project that performs build, test, and package stages.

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

    post {
        success {
            echo 'Build successful'
        }
        failure {
            echo 'Build failed'
        }
    }
}
```

This pipeline performs:

- source code checkout
- build
- test
- package
