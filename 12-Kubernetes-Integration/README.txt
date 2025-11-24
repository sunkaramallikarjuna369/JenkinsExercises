================================================================================
                        12 - KUBERNETES INTEGRATION
================================================================================

OVERVIEW:
---------
This module covers deploying applications to Kubernetes clusters from Jenkins.
Learn to integrate Jenkins with Kubernetes for container orchestration,
automated deployments, and scalable CI/CD workflows.

LEARNING OBJECTIVES:
--------------------
- Configure Kubernetes plugin in Jenkins
- Deploy applications to Kubernetes
- Use Kubernetes pods as Jenkins agents
- Implement rolling updates and rollbacks
- Manage Kubernetes secrets and configs
- Implement Helm chart deployments
- Monitor Kubernetes deployments
- Implement blue-green deployments on K8s
- Use kubectl in pipelines
- Troubleshoot Kubernetes deployments

PREREQUISITES:
--------------
- Completed Module 11: Docker Integration
- Kubernetes cluster available (minikube, kind, or cloud)
- kubectl installed and configured
- Basic Kubernetes knowledge
- Docker images from previous module

================================================================================
                    EXERCISE 1: KUBERNETES SETUP
================================================================================

OBJECTIVE: Set up Kubernetes integration with Jenkins

STEPS:
------
1. Install Kubernetes Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "Kubernetes plugin"
   - Install and restart

2. Set Up Local Kubernetes (if needed):
   - Install minikube:
     choco install minikube
   - Start cluster:
     minikube start
   - Verify:
     kubectl cluster-info
     kubectl get nodes

3. Configure kubectl Access:
   - Get kubeconfig:
     kubectl config view --raw > kubeconfig.yaml
   - Store in Jenkins credentials:
     * Manage Credentials
     * Add Secret file
     * Upload kubeconfig.yaml
     * ID: kubeconfig

4. Test Kubernetes Access:

pipeline {
    agent any
    
    stages {
        stage('Test K8s Access') {
            steps {
                bat 'kubectl version --client'
                bat 'kubectl cluster-info'
                bat 'kubectl get nodes'
                bat 'kubectl get namespaces'
            }
        }
    }
}

5. Create Jenkins Namespace:
   - kubectl create namespace jenkins
   - kubectl get namespaces

VALIDATION:
-----------
- Kubernetes plugin installed
- kubectl configured
- Can access cluster from Jenkins
- Test pipeline successful

PRACTICE SCENARIO:
------------------
Document your Kubernetes setup including cluster type, version, nodes,
and Jenkins integration configuration.

================================================================================
                    EXERCISE 2: DEPLOY TO KUBERNETES
================================================================================

OBJECTIVE: Deploy applications to Kubernetes from Jenkins

STEPS:
------
1. Create Kubernetes Deployment YAML:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: myapp:latest
        ports:
        - containerPort: 3000
---
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp
  ports:
  - port: 80
    targetPort: 3000
  type: LoadBalancer

2. Create Deployment Pipeline:

pipeline {
    agent any
    
    environment {
        IMAGE_NAME = 'myapp'
        IMAGE_TAG = "${BUILD_NUMBER}"
        K8S_NAMESPACE = 'default'
    }
    
    stages {
        stage('Build Docker Image') {
            steps {
                bat "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }
        
        stage('Push to Registry') {
            steps {
                bat "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
            }
        }
        
        stage('Update K8s Manifest') {
            steps {
                bat "sed -i 's|image: myapp:.*|image: ${IMAGE_NAME}:${IMAGE_TAG}|' k8s-deployment.yaml"
            }
        }
        
        stage('Deploy to Kubernetes') {
            steps {
                bat "kubectl apply -f k8s-deployment.yaml -n ${K8S_NAMESPACE}"
            }
        }
        
        stage('Verify Deployment') {
            steps {
                bat "kubectl rollout status deployment/myapp -n ${K8S_NAMESPACE}"
                bat "kubectl get pods -n ${K8S_NAMESPACE} -l app=myapp"
            }
        }
    }
}

3. Test Deployment:
   - Run pipeline
   - Verify pods running: kubectl get pods
   - Check service: kubectl get svc
   - Test application: curl http://service-ip

VALIDATION:
-----------
- Application deploys successfully
- Pods running correctly
- Service accessible
- Deployment verified

PRACTICE SCENARIO:
------------------
Deploy a multi-tier application (frontend, backend, database) to Kubernetes.
Create separate deployments and services for each tier.

================================================================================
                    EXERCISE 3: KUBERNETES AGENTS
================================================================================

OBJECTIVE: Use Kubernetes pods as Jenkins agents

STEPS:
------
1. Configure Kubernetes Cloud:
   - Manage Jenkins > Manage Nodes and Clouds
   - Configure Clouds > Add a new cloud > Kubernetes
   - Name: kubernetes
   - Kubernetes URL: https://kubernetes.default.svc.cluster.local
   - Kubernetes Namespace: jenkins
   - Credentials: kubeconfig
   - Jenkins URL: http://jenkins:8080
   - Test Connection
   - Save

2. Create Pod Template:
   - Add Pod Template
   - Name: jenkins-agent
   - Namespace: jenkins
   - Labels: k8s-agent
   - Containers:
     * Name: jnlp
     * Docker image: jenkins/inbound-agent:latest
     * Working directory: /home/jenkins/agent
   - Save

3. Use Kubernetes Agent in Pipeline:

pipeline {
    agent {
        kubernetes {
            label 'k8s-agent'
            yaml """
apiVersion: v1
kind: Pod
metadata:
  labels:
    jenkins: agent
spec:
  containers:
  - name: maven
    image: maven:3.9-openjdk-17
    command:
    - cat
    tty: true
  - name: docker
    image: docker:latest
    command:
    - cat
    tty: true
    volumeMounts:
    - name: docker-sock
      mountPath: /var/run/docker.sock
  volumes:
  - name: docker-sock
    hostPath:
      path: /var/run/docker.sock
"""
        }
    }
    
    stages {
        stage('Build with Maven') {
            steps {
                container('maven') {
                    sh 'mvn --version'
                    sh 'mvn clean package'
                }
            }
        }
        
        stage('Build Docker Image') {
            steps {
                container('docker') {
                    sh 'docker build -t myapp .'
                }
            }
        }
    }
}

4. Multiple Container Agents:

pipeline {
    agent {
        kubernetes {
            yaml """
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: node
    image: node:18-alpine
    command: ['cat']
    tty: true
  - name: python
    image: python:3.11-slim
    command: ['cat']
    tty: true
"""
        }
    }
    
    stages {
        stage('Node Build') {
            steps {
                container('node') {
                    sh 'npm install'
                    sh 'npm run build'
                }
            }
        }
        
        stage('Python Tests') {
            steps {
                container('python') {
                    sh 'pip install pytest'
                    sh 'pytest'
                }
            }
        }
    }
}

VALIDATION:
-----------
- Kubernetes cloud configured
- Pods provision as agents
- Multiple containers work
- Agents cleaned up after builds

PRACTICE SCENARIO:
------------------
Create custom pod templates for different build types. Implement resource
limits and node selectors for optimal scheduling.

================================================================================
                    EXERCISE 4: ROLLING UPDATES AND ROLLBACKS
================================================================================

OBJECTIVE: Implement safe deployment strategies

ROLLING UPDATE PIPELINE:

pipeline {
    agent any
    
    environment {
        IMAGE_NAME = 'myapp'
        IMAGE_TAG = "${BUILD_NUMBER}"
        DEPLOYMENT_NAME = 'myapp'
        NAMESPACE = 'default'
    }
    
    stages {
        stage('Build and Push') {
            steps {
                bat "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                bat "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
            }
        }
        
        stage('Rolling Update') {
            steps {
                bat """
                    kubectl set image deployment/${DEPLOYMENT_NAME} \
                        myapp=${IMAGE_NAME}:${IMAGE_TAG} \
                        -n ${NAMESPACE} \
                        --record
                """
            }
        }
        
        stage('Monitor Rollout') {
            steps {
                bat "kubectl rollout status deployment/${DEPLOYMENT_NAME} -n ${NAMESPACE}"
            }
        }
        
        stage('Verify Deployment') {
            steps {
                script {
                    def pods = bat(
                        script: "kubectl get pods -n ${NAMESPACE} -l app=myapp -o jsonpath='{.items[*].status.phase}'",
                        returnStdout: true
                    ).trim()
                    
                    if (!pods.contains('Running')) {
                        error 'Deployment verification failed'
                    }
                }
            }
        }
    }
    
    post {
        failure {
            bat "kubectl rollout undo deployment/${DEPLOYMENT_NAME} -n ${NAMESPACE}"
        }
    }
}

ROLLBACK PIPELINE:

pipeline {
    agent any
    
    parameters {
        choice(name: 'ACTION', choices: ['rollback', 'rollback-to-revision'], 
               description: 'Rollback action')
        string(name: 'REVISION', defaultValue: '', 
               description: 'Revision number (for rollback-to-revision)')
    }
    
    stages {
        stage('Rollback') {
            steps {
                script {
                    if (params.ACTION == 'rollback') {
                        bat 'kubectl rollout undo deployment/myapp'
                    } else {
                        bat "kubectl rollout undo deployment/myapp --to-revision=${params.REVISION}"
                    }
                }
            }
        }
        
        stage('Verify Rollback') {
            steps {
                bat 'kubectl rollout status deployment/myapp'
            }
        }
    }
}

DEPLOYMENT HISTORY:

bat 'kubectl rollout history deployment/myapp'
bat 'kubectl rollout history deployment/myapp --revision=2'

VALIDATION:
-----------
- Rolling updates work correctly
- Rollback on failure automatic
- Can rollback to specific revision
- Deployment history tracked

PRACTICE SCENARIO:
------------------
Implement a complete deployment strategy with automated health checks,
gradual rollout, and automatic rollback on failure.

================================================================================
                    EXERCISE 5: KUBERNETES SECRETS AND CONFIGMAPS
================================================================================

OBJECTIVE: Manage application configuration in Kubernetes

STEPS:
------
1. Create Secrets in Pipeline:

pipeline {
    agent any
    
    stages {
        stage('Create Secrets') {
            steps {
                bat """
                    kubectl create secret generic app-secrets \
                        --from-literal=db-password=secretpass \
                        --from-literal=api-key=myapikey \
                        -n default \
                        --dry-run=client -o yaml | kubectl apply -f -
                """
            }
        }
        
        stage('Create ConfigMap') {
            steps {
                bat """
                    kubectl create configmap app-config \
                        --from-literal=db-host=postgres.default.svc \
                        --from-literal=db-port=5432 \
                        -n default \
                        --dry-run=client -o yaml | kubectl apply -f -
                """
            }
        }
    }
}

2. Use Secrets in Deployment:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  template:
    spec:
      containers:
      - name: myapp
        image: myapp:latest
        env:
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: db-host
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: db-password
        volumeMounts:
        - name: config-volume
          mountPath: /etc/config
      volumes:
      - name: config-volume
        configMap:
          name: app-config

3. Manage Secrets from Jenkins Credentials:

pipeline {
    agent any
    
    environment {
        DB_PASSWORD = credentials('db-password')
        API_KEY = credentials('api-key')
    }
    
    stages {
        stage('Update K8s Secrets') {
            steps {
                bat """
                    kubectl create secret generic app-secrets \
                        --from-literal=db-password=${DB_PASSWORD} \
                        --from-literal=api-key=${API_KEY} \
                        -n default \
                        --dry-run=client -o yaml | kubectl apply -f -
                """
            }
        }
    }
}

VALIDATION:
-----------
- Secrets created successfully
- ConfigMaps applied correctly
- Application uses secrets
- Secrets not exposed in logs

PRACTICE SCENARIO:
------------------
Implement a complete secrets management strategy using Jenkins credentials
and Kubernetes secrets. Include rotation procedures.

================================================================================
                    EXERCISE 6: HELM CHART DEPLOYMENTS
================================================================================

OBJECTIVE: Deploy applications using Helm charts

STEPS:
------
1. Install Helm:
   - choco install kubernetes-helm
   - helm version

2. Create Helm Chart:
   - helm create myapp
   - Customize values.yaml:

replicaCount: 3
image:
  repository: myapp
  tag: latest
  pullPolicy: IfNotPresent
service:
  type: LoadBalancer
  port: 80
resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 250m
    memory: 256Mi

3. Helm Deployment Pipeline:

pipeline {
    agent any
    
    environment {
        CHART_NAME = 'myapp'
        RELEASE_NAME = 'myapp-release'
        NAMESPACE = 'default'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }
    
    stages {
        stage('Build Image') {
            steps {
                bat "docker build -t myapp:${IMAGE_TAG} ."
                bat "docker push myapp:${IMAGE_TAG}"
            }
        }
        
        stage('Lint Helm Chart') {
            steps {
                bat "helm lint ${CHART_NAME}"
            }
        }
        
        stage('Deploy with Helm') {
            steps {
                bat """
                    helm upgrade --install ${RELEASE_NAME} ${CHART_NAME} \
                        --set image.tag=${IMAGE_TAG} \
                        --namespace ${NAMESPACE} \
                        --wait \
                        --timeout 5m
                """
            }
        }
        
        stage('Verify Deployment') {
            steps {
                bat "helm status ${RELEASE_NAME} -n ${NAMESPACE}"
                bat "helm get values ${RELEASE_NAME} -n ${NAMESPACE}"
            }
        }
    }
    
    post {
        failure {
            bat "helm rollback ${RELEASE_NAME} -n ${NAMESPACE}"
        }
    }
}

4. Helm Rollback:

bat "helm history ${RELEASE_NAME}"
bat "helm rollback ${RELEASE_NAME} 1"

VALIDATION:
-----------
- Helm charts deploy successfully
- Can upgrade releases
- Rollback works correctly
- Release history tracked

PRACTICE SCENARIO:
------------------
Create Helm charts for a complete application stack. Implement different
values files for dev, staging, and production environments.

================================================================================
                    EXERCISE 7: MONITORING KUBERNETES DEPLOYMENTS
================================================================================

OBJECTIVE: Monitor and validate Kubernetes deployments

MONITORING PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Check Deployment Status') {
            steps {
                bat 'kubectl get deployments -n default'
                bat 'kubectl get pods -n default'
                bat 'kubectl get services -n default'
            }
        }
        
        stage('Check Pod Health') {
            steps {
                script {
                    def pods = bat(
                        script: 'kubectl get pods -n default -o json',
                        returnStdout: true
                    )
                    
                    // Parse and check pod status
                    echo "Pod status: ${pods}"
                }
            }
        }
        
        stage('Check Resource Usage') {
            steps {
                bat 'kubectl top nodes'
                bat 'kubectl top pods -n default'
            }
        }
        
        stage('Check Events') {
            steps {
                bat 'kubectl get events -n default --sort-by=.metadata.creationTimestamp'
            }
        }
        
        stage('Application Health Check') {
            steps {
                script {
                    def serviceIP = bat(
                        script: 'kubectl get svc myapp-service -o jsonpath="{.status.loadBalancer.ingress[0].ip}"',
                        returnStdout: true
                    ).trim()
                    
                    bat "curl http://${serviceIP}/health"
                }
            }
        }
    }
}

LIVENESS AND READINESS PROBES:

apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      containers:
      - name: myapp
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5

VALIDATION:
-----------
- Can monitor deployment status
- Health checks configured
- Resource usage tracked
- Events monitored

PRACTICE SCENARIO:
------------------
Set up comprehensive monitoring for Kubernetes deployments including
metrics collection, alerting, and automated health checks.

================================================================================
                    EXERCISE 8: BLUE-GREEN DEPLOYMENTS
================================================================================

OBJECTIVE: Implement blue-green deployment strategy

BLUE-GREEN PIPELINE:

pipeline {
    agent any
    
    environment {
        IMAGE_TAG = "${BUILD_NUMBER}"
        CURRENT_COLOR = 'blue'
        NEW_COLOR = 'green'
    }
    
    stages {
        stage('Determine Current Color') {
            steps {
                script {
                    def currentService = bat(
                        script: 'kubectl get svc myapp -o jsonpath="{.spec.selector.color}"',
                        returnStdout: true
                    ).trim()
                    
                    if (currentService == 'blue') {
                        env.CURRENT_COLOR = 'blue'
                        env.NEW_COLOR = 'green'
                    } else {
                        env.CURRENT_COLOR = 'green'
                        env.NEW_COLOR = 'blue'
                    }
                }
            }
        }
        
        stage('Deploy New Version') {
            steps {
                bat """
                    kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-${NEW_COLOR}
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      color: ${NEW_COLOR}
  template:
    metadata:
      labels:
        app: myapp
        color: ${NEW_COLOR}
    spec:
      containers:
      - name: myapp
        image: myapp:${IMAGE_TAG}
EOF
                """
            }
        }
        
        stage('Wait for New Deployment') {
            steps {
                bat "kubectl rollout status deployment/myapp-${NEW_COLOR}"
            }
        }
        
        stage('Test New Version') {
            steps {
                // Run smoke tests against new deployment
                bat "kubectl port-forward deployment/myapp-${NEW_COLOR} 8080:3000 &"
                bat 'timeout /t 5 /nobreak'
                bat 'curl http://localhost:8080/health'
            }
        }
        
        stage('Switch Traffic') {
            steps {
                bat """
                    kubectl patch service myapp -p '{"spec":{"selector":{"color":"${NEW_COLOR}"}}}'
                """
            }
        }
        
        stage('Verify Switch') {
            steps {
                bat 'kubectl get svc myapp -o yaml'
                // Run production tests
            }
        }
    }
    
    post {
        failure {
            bat "kubectl patch service myapp -p '{\"spec\":{\"selector\":{\"color\":\"${CURRENT_COLOR}\"}}}''"
        }
        success {
            bat "kubectl delete deployment myapp-${CURRENT_COLOR}"
        }
    }
}

VALIDATION:
-----------
- Blue-green deployment works
- Traffic switches correctly
- Can rollback instantly
- Old deployment cleaned up

PRACTICE SCENARIO:
------------------
Implement blue-green deployment with automated testing and gradual
traffic shifting. Add monitoring and automatic rollback.

================================================================================
                    EXERCISE 9: KUBECTL IN PIPELINES
================================================================================

OBJECTIVE: Master kubectl usage in Jenkins pipelines

COMMON KUBECTL COMMANDS:

pipeline {
    agent any
    
    stages {
        stage('Cluster Info') {
            steps {
                bat 'kubectl cluster-info'
                bat 'kubectl version'
                bat 'kubectl config current-context'
            }
        }
        
        stage('Resource Management') {
            steps {
                // Get resources
                bat 'kubectl get all -n default'
                bat 'kubectl get pods -o wide'
                bat 'kubectl get deployments'
                bat 'kubectl get services'
                
                // Describe resources
                bat 'kubectl describe pod <pod-name>'
                bat 'kubectl describe deployment myapp'
                
                // Logs
                bat 'kubectl logs -l app=myapp --tail=100'
                bat 'kubectl logs deployment/myapp'
            }
        }
        
        stage('Resource Operations') {
            steps {
                // Apply manifests
                bat 'kubectl apply -f k8s/'
                
                // Scale deployment
                bat 'kubectl scale deployment myapp --replicas=5'
                
                // Delete resources
                bat 'kubectl delete pod <pod-name>'
                
                // Execute commands in pod
                bat 'kubectl exec -it <pod-name> -- /bin/sh -c "ls -la"'
            }
        }
        
        stage('Advanced Operations') {
            steps {
                // Port forwarding
                bat 'kubectl port-forward svc/myapp 8080:80'
                
                // Copy files
                bat 'kubectl cp <pod-name>:/path/to/file ./local-file'
                
                // Resource usage
                bat 'kubectl top nodes'
                bat 'kubectl top pods'
                
                // Events
                bat 'kubectl get events --sort-by=.metadata.creationTimestamp'
            }
        }
    }
}

VALIDATION:
-----------
- All kubectl commands work
- Can manage resources
- Can troubleshoot issues
- Commands documented

PRACTICE SCENARIO:
------------------
Create a kubectl command reference guide for your team. Include common
operations, troubleshooting commands, and examples.

================================================================================
                    EXERCISE 10: TROUBLESHOOTING K8S DEPLOYMENTS
================================================================================

OBJECTIVE: Diagnose and fix Kubernetes deployment issues

TROUBLESHOOTING PIPELINE:

pipeline {
    agent any
    
    parameters {
        string(name: 'DEPLOYMENT_NAME', defaultValue: 'myapp')
        string(name: 'NAMESPACE', defaultValue: 'default')
    }
    
    stages {
        stage('Check Deployment Status') {
            steps {
                bat "kubectl get deployment ${params.DEPLOYMENT_NAME} -n ${params.NAMESPACE}"
                bat "kubectl rollout status deployment/${params.DEPLOYMENT_NAME} -n ${params.NAMESPACE}"
            }
        }
        
        stage('Check Pods') {
            steps {
                bat "kubectl get pods -n ${params.NAMESPACE} -l app=${params.DEPLOYMENT_NAME}"
                bat "kubectl describe pods -n ${params.NAMESPACE} -l app=${params.DEPLOYMENT_NAME}"
            }
        }
        
        stage('Check Logs') {
            steps {
                bat "kubectl logs -n ${params.NAMESPACE} -l app=${params.DEPLOYMENT_NAME} --tail=100"
            }
        }
        
        stage('Check Events') {
            steps {
                bat "kubectl get events -n ${params.NAMESPACE} --field-selector involvedObject.name=${params.DEPLOYMENT_NAME}"
            }
        }
        
        stage('Check Resources') {
            steps {
                bat "kubectl top pods -n ${params.NAMESPACE} -l app=${params.DEPLOYMENT_NAME}"
            }
        }
    }
}

COMMON ISSUES:

1. ImagePullBackOff:
   - Check image name and tag
   - Verify registry credentials
   - Check network connectivity

2. CrashLoopBackOff:
   - Check application logs
   - Verify configuration
   - Check resource limits

3. Pending Pods:
   - Check node resources
   - Verify PVC availability
   - Check node selectors

4. Service Not Accessible:
   - Verify service selector
   - Check pod labels
   - Verify network policies

VALIDATION:
-----------
- Can diagnose deployment issues
- Know troubleshooting steps
- Can fix common problems
- Documentation created

PRACTICE SCENARIO:
------------------
Create a comprehensive troubleshooting guide for Kubernetes deployments.
Include common issues, diagnostic commands, and solutions.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Configure Kubernetes integration
[ ] Deploy applications to Kubernetes
[ ] Use Kubernetes pods as Jenkins agents
[ ] Implement rolling updates and rollbacks
[ ] Manage secrets and ConfigMaps
[ ] Deploy with Helm charts
[ ] Monitor Kubernetes deployments
[ ] Implement blue-green deployments
[ ] Use kubectl effectively in pipelines
[ ] Troubleshoot Kubernetes issues

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Kubernetes Plugin: https://plugins.jenkins.io/kubernetes/
- Kubernetes Docs: https://kubernetes.io/docs/
- Helm Docs: https://helm.sh/docs/

Best Practices:
- K8s Best Practices: https://kubernetes.io/docs/concepts/configuration/overview/
- Production Best Practices: https://learnk8s.io/production-best-practices

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
13-Notifications/README.txt

This will cover implementing notifications for build status, deployments,
and alerts through various channels.

================================================================================
