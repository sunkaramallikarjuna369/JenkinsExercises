================================================================================
                        11 - DOCKER INTEGRATION
================================================================================

OVERVIEW:
---------
This module covers integrating Docker with Jenkins for containerized builds,
testing, and deployments. Learn to build Docker images, run containers,
and implement container-based CI/CD workflows.

LEARNING OBJECTIVES:
--------------------
- Build Docker images in Jenkins
- Run tests in Docker containers
- Use Docker agents for builds
- Implement multi-stage Docker builds
- Push images to Docker registries
- Deploy containerized applications
- Use Docker Compose in pipelines
- Implement Docker security best practices
- Optimize Docker builds
- Troubleshoot Docker integration issues

PREREQUISITES:
--------------
- Completed Module 10: Distributed Builds
- Docker installed on Jenkins server or agents
- Basic Docker knowledge
- Docker Hub or private registry account

================================================================================
                    EXERCISE 1: DOCKER BASICS IN JENKINS
================================================================================

OBJECTIVE: Set up Docker integration with Jenkins

STEPS:
------
1. Install Docker on Jenkins Server:
   - Windows: Install Docker Desktop
   - Linux: 
     sudo apt-get update
     sudo apt-get install docker.io
     sudo usermod -aG docker jenkins
     sudo systemctl restart jenkins

2. Install Docker Plugins:
   - Manage Jenkins > Manage Plugins
   - Install:
     * Docker plugin
     * Docker Pipeline plugin
     * Docker Commons plugin
   - Restart Jenkins

3. Configure Docker in Jenkins:
   - Manage Jenkins > Configure System
   - Find "Docker" section
   - Add Docker installation:
     * Name: docker
     * Install automatically: Unchecked
     * Docker executable: docker
   - Save

4. Test Docker Access:
   - Create pipeline:

pipeline {
    agent any
    stages {
        stage('Test Docker') {
            steps {
                bat 'docker --version'
                bat 'docker ps'
                bat 'docker images'
            }
        }
    }
}

5. Verify Docker Works:
   - Build pipeline
   - Check console output
   - Verify Docker commands execute

VALIDATION:
-----------
- Docker installed correctly
- Jenkins can execute Docker commands
- Docker plugin configured
- Test pipeline successful

PRACTICE SCENARIO:
------------------
Document your Docker installation and configuration. Include version
information, installation steps, and verification procedures.

================================================================================
                    EXERCISE 2: BUILD DOCKER IMAGES
================================================================================

OBJECTIVE: Build Docker images in Jenkins pipelines

STEPS:
------
1. Create Sample Application:
   - Create directory: C:\Jenkins\docker-app
   - Create app.js:

const express = require('express');
const app = express();
app.get('/', (req, res) => res.send('Hello from Docker!'));
app.listen(3000, () => console.log('Server running on port 3000'));

   - Create package.json:

{
  "name": "docker-app",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.18.0"
  },
  "scripts": {
    "start": "node app.js"
  }
}

2. Create Dockerfile:

FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]

3. Create Build Pipeline:

pipeline {
    agent any
    
    environment {
        IMAGE_NAME = 'myapp'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }
    
    stages {
        stage('Checkout') {
            steps {
                git url: 'file:///C:/Jenkins/docker-app'
            }
        }
        
        stage('Build Docker Image') {
            steps {
                script {
                    bat "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                    bat "docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest"
                }
            }
        }
        
        stage('Verify Image') {
            steps {
                bat "docker images ${IMAGE_NAME}"
            }
        }
    }
}

4. Build and Verify:
   - Run pipeline
   - Check Docker images: docker images
   - Verify image created with correct tag

VALIDATION:
-----------
- Docker image builds successfully
- Image tagged correctly
- Can view image in Docker
- Build repeatable

PRACTICE SCENARIO:
------------------
Create Docker images for different application types: Java, Python, .NET.
Implement proper tagging strategy and document the process.

================================================================================
                    EXERCISE 3: MULTI-STAGE DOCKER BUILDS
================================================================================

OBJECTIVE: Implement efficient multi-stage Docker builds

MULTI-STAGE DOCKERFILE:

FROM maven:3.9-openjdk-17 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn clean package -DskipTests

FROM openjdk:17-jre-slim
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]

PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Build Multi-Stage Image') {
            steps {
                script {
                    bat """
                        docker build -t myapp:${BUILD_NUMBER} .
                        docker images myapp:${BUILD_NUMBER}
                    """
                }
            }
        }
        
        stage('Compare Image Sizes') {
            steps {
                bat 'docker images myapp --format "table {{.Repository}}\\t{{.Tag}}\\t{{.Size}}"'
            }
        }
    }
}

BENEFITS:
- Smaller final images
- Faster deployments
- Better security (no build tools in production)
- Cleaner image layers

VALIDATION:
-----------
- Multi-stage build works
- Final image smaller than single-stage
- Application runs correctly
- Build tools not in final image

PRACTICE SCENARIO:
------------------
Convert existing single-stage Dockerfiles to multi-stage. Measure size
reduction and document the improvements.

================================================================================
                    EXERCISE 4: RUN TESTS IN DOCKER CONTAINERS
================================================================================

OBJECTIVE: Execute tests inside Docker containers

PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Build Test Image') {
            steps {
                bat 'docker build -t myapp-test -f Dockerfile.test .'
            }
        }
        
        stage('Run Unit Tests') {
            steps {
                bat 'docker run --rm myapp-test npm test'
            }
        }
        
        stage('Run Integration Tests') {
            steps {
                bat 'docker run --rm -e TEST_ENV=integration myapp-test npm run test:integration'
            }
        }
        
        stage('Extract Test Results') {
            steps {
                bat 'docker run --rm -v %CD%/test-results:/app/test-results myapp-test npm test'
            }
        }
    }
    
    post {
        always {
            junit 'test-results/**/*.xml'
        }
    }
}

DOCKERFILE.TEST:

FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm install --save-dev jest
CMD ["npm", "test"]

VALIDATION:
-----------
- Tests run in containers
- Test results extracted
- Results published in Jenkins
- Containers cleaned up

PRACTICE SCENARIO:
------------------
Create test containers for different test types: unit, integration, e2e.
Configure parallel test execution in containers.

================================================================================
                    EXERCISE 5: DOCKER COMPOSE IN PIPELINES
================================================================================

OBJECTIVE: Use Docker Compose for multi-container applications

DOCKER-COMPOSE.YML:

version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DB_HOST=db
      - DB_PORT=5432
    depends_on:
      - db
  
  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=testdb
    ports:
      - "5432:5432"

PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Start Services') {
            steps {
                bat 'docker-compose up -d'
                bat 'timeout /t 10 /nobreak'
            }
        }
        
        stage('Run Tests') {
            steps {
                bat 'docker-compose exec -T app npm test'
            }
        }
        
        stage('Check Logs') {
            steps {
                bat 'docker-compose logs'
            }
        }
    }
    
    post {
        always {
            bat 'docker-compose down -v'
        }
    }
}

VALIDATION:
-----------
- Docker Compose services start
- Application connects to database
- Tests run successfully
- Services cleaned up

PRACTICE SCENARIO:
------------------
Create a complete microservices stack with Docker Compose. Implement
integration tests that verify service communication.

================================================================================
                    EXERCISE 6: PUSH TO DOCKER REGISTRY
================================================================================

OBJECTIVE: Push Docker images to registries

STEPS:
------
1. Configure Docker Hub Credentials:
   - Manage Jenkins > Manage Credentials
   - Add Credentials
   - Kind: Username with password
   - Username: dockerhub-username
   - Password: dockerhub-password
   - ID: dockerhub-credentials
   - Save

2. Create Push Pipeline:

pipeline {
    agent any
    
    environment {
        DOCKER_REGISTRY = 'docker.io'
        DOCKER_IMAGE = 'username/myapp'
        DOCKER_CREDS = credentials('dockerhub-credentials')
    }
    
    stages {
        stage('Build Image') {
            steps {
                bat "docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} ."
                bat "docker tag ${DOCKER_IMAGE}:${BUILD_NUMBER} ${DOCKER_IMAGE}:latest"
            }
        }
        
        stage('Login to Registry') {
            steps {
                bat "docker login -u ${DOCKER_CREDS_USR} -p ${DOCKER_CREDS_PSW} ${DOCKER_REGISTRY}"
            }
        }
        
        stage('Push Image') {
            steps {
                bat "docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}"
                bat "docker push ${DOCKER_IMAGE}:latest"
            }
        }
    }
    
    post {
        always {
            bat 'docker logout'
        }
    }
}

3. Private Registry:
   - For private registry, update DOCKER_REGISTRY
   - Add registry credentials
   - Configure insecure registry if needed

VALIDATION:
-----------
- Can login to registry
- Images push successfully
- Images visible in registry
- Credentials secured

PRACTICE SCENARIO:
------------------
Set up pushing to multiple registries: Docker Hub, AWS ECR, Azure ACR.
Implement tagging strategy for different environments.

================================================================================
                    EXERCISE 7: DOCKER AGENTS
================================================================================

OBJECTIVE: Use Docker containers as Jenkins agents

PIPELINE:

pipeline {
    agent {
        docker {
            image 'maven:3.9-openjdk-17'
            args '-v $HOME/.m2:/root/.m2'
        }
    }
    
    stages {
        stage('Build') {
            steps {
                sh 'mvn --version'
                sh 'mvn clean package'
            }
        }
    }
}

MULTIPLE DOCKER AGENTS:

pipeline {
    agent none
    
    stages {
        stage('Build Backend') {
            agent {
                docker {
                    image 'maven:3.9-openjdk-17'
                }
            }
            steps {
                sh 'mvn clean package'
            }
        }
        
        stage('Build Frontend') {
            agent {
                docker {
                    image 'node:18-alpine'
                }
            }
            steps {
                sh 'npm install'
                sh 'npm run build'
            }
        }
    }
}

CUSTOM DOCKER AGENT:

pipeline {
    agent {
        dockerfile {
            filename 'Dockerfile.agent'
            args '-v /var/run/docker.sock:/var/run/docker.sock'
        }
    }
    
    stages {
        stage('Build') {
            steps {
                sh 'docker build -t myapp .'
            }
        }
    }
}

VALIDATION:
-----------
- Docker agents provision correctly
- Builds execute in containers
- Volumes mount properly
- Containers cleaned up

PRACTICE SCENARIO:
------------------
Create custom Docker agent images for different build types. Implement
caching strategy to speed up agent provisioning.

================================================================================
                    EXERCISE 8: DOCKER SECURITY
================================================================================

OBJECTIVE: Implement Docker security best practices

SECURITY PRACTICES:
-------------------

1. SECURE DOCKERFILE:

FROM node:18-alpine
RUN addgroup -g 1001 appgroup && \
    adduser -D -u 1001 -G appgroup appuser
WORKDIR /app
COPY --chown=appuser:appgroup package*.json ./
USER appuser
RUN npm install
COPY --chown=appuser:appgroup . .
EXPOSE 3000
CMD ["node", "app.js"]

2. SCAN FOR VULNERABILITIES:

pipeline {
    agent any
    
    stages {
        stage('Build Image') {
            steps {
                bat 'docker build -t myapp:${BUILD_NUMBER} .'
            }
        }
        
        stage('Security Scan') {
            steps {
                bat 'docker scan myapp:${BUILD_NUMBER}'
            }
        }
        
        stage('Trivy Scan') {
            steps {
                bat 'trivy image myapp:${BUILD_NUMBER}'
            }
        }
    }
}

3. SIGN IMAGES:

pipeline {
    stages {
        stage('Sign Image') {
            steps {
                bat 'docker trust sign myapp:${BUILD_NUMBER}'
            }
        }
    }
}

4. SECURITY CHECKLIST:
[ ] Run as non-root user
[ ] Use minimal base images
[ ] Scan for vulnerabilities
[ ] Sign images
[ ] Use specific image versions
[ ] Remove unnecessary packages
[ ] Implement secrets management
[ ] Enable Docker Content Trust
[ ] Regular security updates
[ ] Audit Docker configurations

VALIDATION:
-----------
- Images run as non-root
- Vulnerability scans pass
- Images signed correctly
- Security practices documented

PRACTICE SCENARIO:
------------------
Conduct security audit of existing Docker images. Implement all security
best practices and document the improvements.

================================================================================
                    EXERCISE 9: OPTIMIZE DOCKER BUILDS
================================================================================

OBJECTIVE: Optimize Docker build performance

OPTIMIZATION TECHNIQUES:
------------------------

1. USE BUILD CACHE:

FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .

2. MULTI-STAGE BUILDS:
(See Exercise 3)

3. .DOCKERIGNORE:

node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.DS_Store

4. PARALLEL BUILDS:

pipeline {
    agent any
    
    stages {
        stage('Parallel Builds') {
            parallel {
                stage('Build App 1') {
                    steps {
                        bat 'docker build -t app1 ./app1'
                    }
                }
                stage('Build App 2') {
                    steps {
                        bat 'docker build -t app2 ./app2'
                    }
                }
            }
        }
    }
}

5. BUILDKIT:

pipeline {
    environment {
        DOCKER_BUILDKIT = '1'
    }
    stages {
        stage('Build with BuildKit') {
            steps {
                bat 'docker build -t myapp .'
            }
        }
    }
}

VALIDATION:
-----------
- Build cache utilized
- Build time reduced
- Image size optimized
- Parallel builds work

PRACTICE SCENARIO:
------------------
Optimize a slow Docker build. Measure before/after build times and
document all optimizations applied.

================================================================================
                    EXERCISE 10: DOCKER DEPLOYMENT
================================================================================

OBJECTIVE: Deploy containerized applications

DEPLOYMENT PIPELINE:

pipeline {
    agent any
    
    environment {
        IMAGE_NAME = 'myapp'
        DEPLOY_SERVER = 'deploy.example.com'
    }
    
    stages {
        stage('Build') {
            steps {
                bat "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} ."
            }
        }
        
        stage('Push') {
            steps {
                bat "docker push ${IMAGE_NAME}:${BUILD_NUMBER}"
            }
        }
        
        stage('Deploy') {
            steps {
                script {
                    bat """
                        ssh user@${DEPLOY_SERVER} "
                            docker pull ${IMAGE_NAME}:${BUILD_NUMBER} &&
                            docker stop myapp || true &&
                            docker rm myapp || true &&
                            docker run -d --name myapp -p 80:3000 ${IMAGE_NAME}:${BUILD_NUMBER}
                        "
                    """
                }
            }
        }
        
        stage('Health Check') {
            steps {
                bat 'curl http://${DEPLOY_SERVER}/health'
            }
        }
    }
}

DOCKER SWARM DEPLOYMENT:

stage('Deploy to Swarm') {
    steps {
        bat 'docker stack deploy -c docker-compose.yml myapp'
    }
}

VALIDATION:
-----------
- Application deploys successfully
- Container runs correctly
- Health checks pass
- Rollback possible

PRACTICE SCENARIO:
------------------
Implement complete Docker deployment pipeline including build, test,
push, deploy, and health check stages. Add rollback capability.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Set up Docker integration with Jenkins
[ ] Build Docker images in pipelines
[ ] Implement multi-stage Docker builds
[ ] Run tests in Docker containers
[ ] Use Docker Compose in pipelines
[ ] Push images to Docker registries
[ ] Use Docker containers as agents
[ ] Implement Docker security practices
[ ] Optimize Docker build performance
[ ] Deploy containerized applications

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Docker Plugin: https://plugins.jenkins.io/docker-plugin/
- Docker Pipeline: https://www.jenkins.io/doc/book/pipeline/docker/
- Docker Docs: https://docs.docker.com/

Best Practices:
- Dockerfile Best Practices: https://docs.docker.com/develop/dev-best-practices/
- Docker Security: https://docs.docker.com/engine/security/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
12-Kubernetes-Integration/README.txt

This will cover deploying applications to Kubernetes clusters from Jenkins
pipelines.

================================================================================
