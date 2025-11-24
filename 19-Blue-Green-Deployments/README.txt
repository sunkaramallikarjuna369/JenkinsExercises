================================================================================
                        19 - BLUE-GREEN DEPLOYMENTS
================================================================================

OVERVIEW:
---------
This module covers implementing blue-green deployment strategies for
zero-downtime deployments. Learn to deploy new versions alongside existing
ones and switch traffic seamlessly for safe, reversible releases.

LEARNING OBJECTIVES:
--------------------
- Understand blue-green deployment concepts
- Implement blue-green deployments
- Manage traffic switching
- Implement health checks
- Handle rollback scenarios
- Monitor deployments
- Optimize deployment performance
- Implement canary releases
- Use feature flags
- Automate deployment workflows

PREREQUISITES:
--------------
- Completed Module 18: Shared Libraries
- Understanding of deployment strategies
- Load balancer or reverse proxy access
- Multiple deployment environments
- Monitoring tools configured

================================================================================
                    EXERCISE 1: BLUE-GREEN DEPLOYMENT CONCEPTS
================================================================================

OBJECTIVE: Understand blue-green deployment principles

BLUE-GREEN DEPLOYMENT:
----------------------
1. CONCEPT:
   - Two identical production environments
   - Blue: Current production (active)
   - Green: New version (staging)
   - Switch traffic from blue to green
   - Keep blue as backup for rollback

2. BENEFITS:
   - Zero downtime deployments
   - Instant rollback capability
   - Reduced deployment risk
   - Easy testing in production-like environment
   - No service interruption

3. CHALLENGES:
   - Double infrastructure cost
   - Database synchronization
   - Session management
   - Configuration management
   - Resource requirements

4. WORKFLOW:
   a. Deploy new version to green environment
   b. Run smoke tests on green
   c. Switch traffic from blue to green
   d. Monitor green environment
   e. Keep blue for rollback
   f. After validation, blue becomes next green

ARCHITECTURE:

                    Load Balancer
                         |
            +------------+------------+
            |                         |
        Blue Env                  Green Env
      (Current Prod)              (New Version)
            |                         |
        Database                  Database
         (Shared or Replicated)

COMPARISON WITH OTHER STRATEGIES:
----------------------------------
1. ROLLING DEPLOYMENT:
   - Gradual replacement
   - Lower resource cost
   - Longer deployment time
   - Harder rollback

2. CANARY DEPLOYMENT:
   - Gradual traffic shift
   - Risk mitigation
   - Complex monitoring
   - Slower rollout

3. BLUE-GREEN:
   - Instant switch
   - Easy rollback
   - Higher cost
   - All-or-nothing

VALIDATION:
-----------
- Concepts understood
- Benefits identified
- Challenges recognized
- Architecture documented

PRACTICE SCENARIO:
------------------
Document blue-green deployment strategy for your application including
architecture, benefits, challenges, and comparison with alternatives.

================================================================================
                    EXERCISE 2: BASIC BLUE-GREEN DEPLOYMENT
================================================================================

OBJECTIVE: Implement basic blue-green deployment

JENKINS PIPELINE:

pipeline {
    agent any
    
    environment {
        APP_NAME = 'myapp'
        VERSION = "${env.BUILD_NUMBER}"
        BLUE_ENV = 'production-blue'
        GREEN_ENV = 'production-green'
    }
    
    stages {
        stage('Determine Current Environment') {
            steps {
                script {
                    // Check which environment is currently active
                    def activeEnv = sh(
                        script: 'curl -s http://load-balancer/active-env',
                        returnStdout: true
                    ).trim()
                    
                    if (activeEnv == BLUE_ENV) {
                        env.CURRENT_ENV = BLUE_ENV
                        env.TARGET_ENV = GREEN_ENV
                        env.CURRENT_COLOR = 'blue'
                        env.TARGET_COLOR = 'green'
                    } else {
                        env.CURRENT_ENV = GREEN_ENV
                        env.TARGET_ENV = BLUE_ENV
                        env.CURRENT_COLOR = 'green'
                        env.TARGET_COLOR = 'blue'
                    }
                    
                    echo "Current environment: ${env.CURRENT_ENV}"
                    echo "Target environment: ${env.TARGET_ENV}"
                }
            }
        }
        
        stage('Build Application') {
            steps {
                sh 'mvn clean package'
                sh "docker build -t ${APP_NAME}:${VERSION} ."
                sh "docker tag ${APP_NAME}:${VERSION} ${APP_NAME}:${TARGET_COLOR}"
            }
        }
        
        stage('Deploy to Target Environment') {
            steps {
                script {
                    echo "Deploying to ${TARGET_ENV}"
                    
                    // Stop target environment
                    sh "docker-compose -f docker-compose.${TARGET_COLOR}.yml down"
                    
                    // Deploy new version
                    sh """
                        docker-compose -f docker-compose.${TARGET_COLOR}.yml up -d
                    """
                    
                    // Wait for deployment
                    sleep 30
                }
            }
        }
        
        stage('Health Check') {
            steps {
                script {
                    def targetUrl = "http://${TARGET_ENV}.example.com/health"
                    def maxRetries = 10
                    def retryCount = 0
                    def healthy = false
                    
                    while (retryCount < maxRetries && !healthy) {
                        try {
                            def response = sh(
                                script: "curl -s -o /dev/null -w '%{http_code}' ${targetUrl}",
                                returnStdout: true
                            ).trim()
                            
                            if (response == '200') {
                                healthy = true
                                echo "Health check passed"
                            } else {
                                echo "Health check failed: ${response}"
                                retryCount++
                                sleep 10
                            }
                        } catch (Exception e) {
                            echo "Health check error: ${e.message}"
                            retryCount++
                            sleep 10
                        }
                    }
                    
                    if (!healthy) {
                        error "Health check failed after ${maxRetries} attempts"
                    }
                }
            }
        }
        
        stage('Smoke Tests') {
            steps {
                script {
                    echo "Running smoke tests on ${TARGET_ENV}"
                    
                    // Run basic smoke tests
                    sh """
                        curl -f http://${TARGET_ENV}.example.com/api/status
                        curl -f http://${TARGET_ENV}.example.com/api/version
                    """
                }
            }
        }
        
        stage('Switch Traffic') {
            steps {
                input message: "Switch traffic to ${TARGET_COLOR} environment?",
                      ok: 'Switch',
                      submitter: 'admin,release-manager'
                
                script {
                    echo "Switching traffic to ${TARGET_ENV}"
                    
                    // Update load balancer configuration
                    sh """
                        curl -X POST http://load-balancer/switch \
                            -d '{"active_env": "${TARGET_ENV}"}'
                    """
                    
                    // Verify switch
                    sleep 10
                    def activeEnv = sh(
                        script: 'curl -s http://load-balancer/active-env',
                        returnStdout: true
                    ).trim()
                    
                    if (activeEnv != TARGET_ENV) {
                        error "Traffic switch failed"
                    }
                    
                    echo "Traffic successfully switched to ${TARGET_ENV}"
                }
            }
        }
        
        stage('Monitor New Environment') {
            steps {
                script {
                    echo "Monitoring ${TARGET_ENV} for 5 minutes"
                    
                    timeout(time: 5, unit: 'MINUTES') {
                        // Monitor error rates, response times, etc.
                        def errorRate = monitorErrorRate(TARGET_ENV)
                        
                        if (errorRate > 1.0) {
                            error "Error rate too high: ${errorRate}%"
                        }
                    }
                    
                    echo "Monitoring successful"
                }
            }
        }
    }
    
    post {
        success {
            echo "Deployment successful. ${TARGET_COLOR} is now active."
            echo "${CURRENT_COLOR} environment kept for rollback."
        }
        
        failure {
            script {
                echo "Deployment failed. Rolling back to ${CURRENT_ENV}"
                
                // Switch back to previous environment
                sh """
                    curl -X POST http://load-balancer/switch \
                        -d '{"active_env": "${CURRENT_ENV}"}'
                """
            }
        }
    }
}

def monitorErrorRate(String environment) {
    // Implement monitoring logic
    return 0.5 // Example: 0.5% error rate
}

DOCKER COMPOSE FILES:

// docker-compose.blue.yml
version: '3.8'
services:
  app:
    image: myapp:blue
    container_name: myapp-blue
    ports:
      - "8081:8080"
    environment:
      - ENV=production-blue
      - COLOR=blue

// docker-compose.green.yml
version: '3.8'
services:
  app:
    image: myapp:green
    container_name: myapp-green
    ports:
      - "8082:8080"
    environment:
      - ENV=production-green
      - COLOR=green

VALIDATION:
-----------
- Deployment to target environment works
- Health checks pass
- Traffic switches successfully
- Rollback functional

PRACTICE SCENARIO:
------------------
Implement basic blue-green deployment for a simple application. Test
deployment, traffic switching, and rollback scenarios.

================================================================================
                    EXERCISE 3: KUBERNETES BLUE-GREEN DEPLOYMENT
================================================================================

OBJECTIVE: Implement blue-green deployment on Kubernetes

KUBERNETES MANIFESTS:

// deployment-blue.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-blue
  labels:
    app: myapp
    version: blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: blue
  template:
    metadata:
      labels:
        app: myapp
        version: blue
    spec:
      containers:
      - name: myapp
        image: myapp:1.0.0
        ports:
        - containerPort: 8080
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5

// deployment-green.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-green
  labels:
    app: myapp
    version: green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: green
  template:
    metadata:
      labels:
        app: myapp
        version: green
    spec:
      containers:
      - name: myapp
        image: myapp:2.0.0
        ports:
        - containerPort: 8080
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5

// service.yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp
    version: blue  # Switch to 'green' to change traffic
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer

JENKINS PIPELINE:

pipeline {
    agent any
    
    environment {
        IMAGE_NAME = 'myapp'
        IMAGE_TAG = "${env.BUILD_NUMBER}"
        NAMESPACE = 'production'
    }
    
    stages {
        stage('Determine Active Version') {
            steps {
                script {
                    def service = sh(
                        script: "kubectl get svc myapp-service -n ${NAMESPACE} -o jsonpath='{.spec.selector.version}'",
                        returnStdout: true
                    ).trim()
                    
                    if (service == 'blue') {
                        env.CURRENT_VERSION = 'blue'
                        env.TARGET_VERSION = 'green'
                    } else {
                        env.CURRENT_VERSION = 'green'
                        env.TARGET_VERSION = 'blue'
                    }
                    
                    echo "Current version: ${env.CURRENT_VERSION}"
                    echo "Target version: ${env.TARGET_VERSION}"
                }
            }
        }
        
        stage('Build and Push Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                sh "docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:${TARGET_VERSION}"
                sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                sh "docker push ${IMAGE_NAME}:${TARGET_VERSION}"
            }
        }
        
        stage('Deploy to Target') {
            steps {
                script {
                    sh """
                        kubectl set image deployment/myapp-${TARGET_VERSION} \
                            myapp=${IMAGE_NAME}:${IMAGE_TAG} \
                            -n ${NAMESPACE}
                        
                        kubectl rollout status deployment/myapp-${TARGET_VERSION} \
                            -n ${NAMESPACE} \
                            --timeout=5m
                    """
                }
            }
        }
        
        stage('Verify Target Deployment') {
            steps {
                script {
                    // Check all pods are ready
                    def ready = sh(
                        script: """
                            kubectl get deployment myapp-${TARGET_VERSION} \
                                -n ${NAMESPACE} \
                                -o jsonpath='{.status.readyReplicas}'
                        """,
                        returnStdout: true
                    ).trim().toInteger()
                    
                    def desired = sh(
                        script: """
                            kubectl get deployment myapp-${TARGET_VERSION} \
                                -n ${NAMESPACE} \
                                -o jsonpath='{.spec.replicas}'
                        """,
                        returnStdout: true
                    ).trim().toInteger()
                    
                    if (ready != desired) {
                        error "Not all pods are ready: ${ready}/${desired}"
                    }
                    
                    echo "All pods ready: ${ready}/${desired}"
                }
            }
        }
        
        stage('Run Tests Against Target') {
            steps {
                script {
                    // Get pod IP for testing
                    def podName = sh(
                        script: """
                            kubectl get pods -n ${NAMESPACE} \
                                -l app=myapp,version=${TARGET_VERSION} \
                                -o jsonpath='{.items[0].metadata.name}'
                        """,
                        returnStdout: true
                    ).trim()
                    
                    // Port forward and test
                    sh """
                        kubectl port-forward ${podName} 8080:8080 -n ${NAMESPACE} &
                        sleep 5
                        curl -f http://localhost:8080/health
                        curl -f http://localhost:8080/api/status
                        pkill -f 'kubectl port-forward'
                    """
                }
            }
        }
        
        stage('Switch Traffic') {
            steps {
                input message: "Switch traffic to ${TARGET_VERSION}?",
                      ok: 'Switch'
                
                script {
                    sh """
                        kubectl patch service myapp-service \
                            -n ${NAMESPACE} \
                            -p '{"spec":{"selector":{"version":"${TARGET_VERSION}"}}}'
                    """
                    
                    echo "Traffic switched to ${TARGET_VERSION}"
                }
            }
        }
        
        stage('Monitor') {
            steps {
                script {
                    echo "Monitoring for 5 minutes..."
                    sleep 300
                    
                    // Check pod status
                    sh """
                        kubectl get pods -n ${NAMESPACE} \
                            -l app=myapp,version=${TARGET_VERSION}
                    """
                }
            }
        }
    }
    
    post {
        failure {
            script {
                echo "Rolling back to ${CURRENT_VERSION}"
                sh """
                    kubectl patch service myapp-service \
                        -n ${NAMESPACE} \
                        -p '{"spec":{"selector":{"version":"${CURRENT_VERSION}"}}}'
                """
            }
        }
    }
}

VALIDATION:
-----------
- K8s deployments work
- Traffic switches correctly
- Pods scale properly
- Rollback functional

PRACTICE SCENARIO:
------------------
Implement blue-green deployment on Kubernetes. Test with multiple
replicas, health checks, and traffic switching.

================================================================================
                    EXERCISE 4: DATABASE MANAGEMENT
================================================================================

OBJECTIVE: Handle database changes in blue-green deployments

DATABASE STRATEGIES:
--------------------
1. SHARED DATABASE:
   - Both environments use same database
   - Backward compatible schema changes
   - Forward compatible application code
   - Careful migration planning

2. SEPARATE DATABASES:
   - Each environment has own database
   - Database replication
   - Data synchronization
   - Higher complexity

3. EXPAND-CONTRACT PATTERN:
   - Expand: Add new schema (compatible with both)
   - Deploy: Switch to new version
   - Contract: Remove old schema

MIGRATION PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Backup Database') {
            steps {
                script {
                    echo "Creating database backup"
                    sh """
                        pg_dump -h db-host -U user -d myapp \
                            > backup-${env.BUILD_NUMBER}.sql
                    """
                }
            }
        }
        
        stage('Run Migrations (Expand)') {
            steps {
                script {
                    echo "Running expand migrations"
                    sh """
                        # Add new columns (nullable or with defaults)
                        psql -h db-host -U user -d myapp <<EOF
                        ALTER TABLE users ADD COLUMN email_verified BOOLEAN DEFAULT false;
                        CREATE INDEX CONCURRENTLY idx_users_email ON users(email);
EOF
                    """
                }
            }
        }
        
        stage('Deploy Green') {
            steps {
                script {
                    // Deploy new version that uses new schema
                    deployToGreen()
                }
            }
        }
        
        stage('Switch Traffic') {
            steps {
                input message: 'Switch traffic?'
                script {
                    switchTraffic('green')
                }
            }
        }
        
        stage('Monitor') {
            steps {
                script {
                    sleep 300 // Monitor for 5 minutes
                }
            }
        }
        
        stage('Run Migrations (Contract)') {
            when {
                expression { currentBuild.result == 'SUCCESS' }
            }
            steps {
                script {
                    echo "Running contract migrations"
                    sh """
                        # Remove old columns after confirming new version works
                        psql -h db-host -U user -d myapp <<EOF
                        ALTER TABLE users DROP COLUMN old_email_field;
EOF
                    """
                }
            }
        }
    }
    
    post {
        failure {
            script {
                echo "Restoring database from backup"
                sh """
                    psql -h db-host -U user -d myapp \
                        < backup-${env.BUILD_NUMBER}.sql
                """
            }
        }
    }
}

BACKWARD COMPATIBLE MIGRATIONS:

// Good: Add nullable column
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

// Good: Add column with default
ALTER TABLE users ADD COLUMN status VARCHAR(20) DEFAULT 'active';

// Bad: Add non-null column without default
ALTER TABLE users ADD COLUMN required_field VARCHAR(20) NOT NULL;

// Good: Rename column (expand-contract)
-- Step 1: Add new column
ALTER TABLE users ADD COLUMN new_name VARCHAR(100);
-- Step 2: Copy data
UPDATE users SET new_name = old_name;
-- Step 3: Deploy new code using new_name
-- Step 4: Drop old column
ALTER TABLE users DROP COLUMN old_name;

VALIDATION:
-----------
- Database migrations work
- Backward compatibility maintained
- Rollback possible
- Data integrity preserved

PRACTICE SCENARIO:
------------------
Implement database migration strategy for blue-green deployment.
Test with schema changes, data migrations, and rollback scenarios.

================================================================================
                    EXERCISE 5: SESSION MANAGEMENT
================================================================================

OBJECTIVE: Handle user sessions during traffic switch

SESSION STRATEGIES:
-------------------
1. STATELESS APPLICATIONS:
   - No server-side sessions
   - JWT tokens
   - Client-side state
   - Easiest for blue-green

2. SHARED SESSION STORE:
   - Redis, Memcached
   - Both environments access same store
   - Session persistence
   - Seamless switching

3. SESSION DRAINING:
   - Gradual traffic shift
   - Wait for sessions to expire
   - Graceful shutdown
   - Longer deployment time

STATELESS APPLICATION:

// Application code
@RestController
public class AuthController {
    @PostMapping("/login")
    public ResponseEntity<TokenResponse> login(@RequestBody LoginRequest request) {
        // Authenticate user
        User user = authenticate(request);
        
        // Generate JWT token (stateless)
        String token = jwtService.generateToken(user);
        
        return ResponseEntity.ok(new TokenResponse(token));
    }
    
    @GetMapping("/profile")
    public ResponseEntity<User> getProfile(@RequestHeader("Authorization") String token) {
        // Validate token (no server-side session needed)
        User user = jwtService.validateToken(token);
        
        return ResponseEntity.ok(user);
    }
}

SHARED SESSION STORE:

// Spring Boot configuration
@Configuration
public class SessionConfig {
    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        return new LettuceConnectionFactory("redis-host", 6379);
    }
    
    @Bean
    public RedisTemplate<String, Object> redisTemplate() {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(redisConnectionFactory());
        return template;
    }
}

// application.properties
spring.session.store-type=redis
spring.redis.host=redis-host
spring.redis.port=6379

SESSION DRAINING PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Deploy Green') {
            steps {
                deployToGreen()
            }
        }
        
        stage('Gradual Traffic Shift') {
            steps {
                script {
                    // Shift 10% traffic
                    updateLoadBalancer(blue: 90, green: 10)
                    sleep 60
                    
                    // Shift 25% traffic
                    updateLoadBalancer(blue: 75, green: 25)
                    sleep 60
                    
                    // Shift 50% traffic
                    updateLoadBalancer(blue: 50, green: 50)
                    sleep 120
                    
                    // Shift 75% traffic
                    updateLoadBalancer(blue: 25, green: 75)
                    sleep 60
                    
                    // Shift 100% traffic
                    updateLoadBalancer(blue: 0, green: 100)
                }
            }
        }
        
        stage('Wait for Session Drain') {
            steps {
                script {
                    echo "Waiting for sessions to drain from blue"
                    
                    def maxWait = 30 // minutes
                    def waited = 0
                    
                    while (waited < maxWait) {
                        def activeSessions = getActiveSessions('blue')
                        
                        if (activeSessions == 0) {
                            echo "All sessions drained"
                            break
                        }
                        
                        echo "Active sessions on blue: ${activeSessions}"
                        sleep 60
                        waited++
                    }
                }
            }
        }
        
        stage('Shutdown Blue') {
            steps {
                script {
                    echo "Shutting down blue environment"
                    sh "docker-compose -f docker-compose.blue.yml down"
                }
            }
        }
    }
}

def updateLoadBalancer(Map weights) {
    sh """
        curl -X POST http://load-balancer/weights \
            -d '{"blue": ${weights.blue}, "green": ${weights.green}}'
    """
}

def getActiveSessions(String environment) {
    def count = sh(
        script: "curl -s http://${environment}.example.com/metrics/sessions",
        returnStdout: true
    ).trim().toInteger()
    
    return count
}

VALIDATION:
-----------
- Sessions handled correctly
- No session loss during switch
- Users not logged out
- Seamless experience

PRACTICE SCENARIO:
------------------
Implement session management for blue-green deployment. Test with
stateless tokens, shared session store, and session draining.

================================================================================
                    EXERCISE 6: MONITORING AND VALIDATION
================================================================================

OBJECTIVE: Monitor deployments and validate success

MONITORING PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Deploy Green') {
            steps {
                deployToGreen()
            }
        }
        
        stage('Switch Traffic') {
            steps {
                switchTraffic('green')
            }
        }
        
        stage('Monitor Metrics') {
            steps {
                script {
                    def monitoringDuration = 10 // minutes
                    def checkInterval = 30 // seconds
                    def checks = (monitoringDuration * 60) / checkInterval
                    
                    for (int i = 0; i < checks; i++) {
                        def metrics = collectMetrics('green')
                        
                        echo "Check ${i+1}/${checks}:"
                        echo "  Error Rate: ${metrics.errorRate}%"
                        echo "  Response Time: ${metrics.responseTime}ms"
                        echo "  Throughput: ${metrics.throughput} req/s"
                        echo "  CPU Usage: ${metrics.cpuUsage}%"
                        echo "  Memory Usage: ${metrics.memoryUsage}%"
                        
                        // Validate metrics
                        if (metrics.errorRate > 1.0) {
                            error "Error rate too high: ${metrics.errorRate}%"
                        }
                        
                        if (metrics.responseTime > 1000) {
                            error "Response time too high: ${metrics.responseTime}ms"
                        }
                        
                        if (metrics.cpuUsage > 80) {
                            echo "WARNING: High CPU usage: ${metrics.cpuUsage}%"
                        }
                        
                        if (metrics.memoryUsage > 80) {
                            echo "WARNING: High memory usage: ${metrics.memoryUsage}%"
                        }
                        
                        sleep checkInterval
                    }
                    
                    echo "Monitoring complete - all checks passed"
                }
            }
        }
        
        stage('Compare with Baseline') {
            steps {
                script {
                    def greenMetrics = collectMetrics('green')
                    def blueMetrics = collectMetrics('blue')
                    
                    echo "Comparison:"
                    echo "  Error Rate: ${greenMetrics.errorRate}% vs ${blueMetrics.errorRate}%"
                    echo "  Response Time: ${greenMetrics.responseTime}ms vs ${blueMetrics.responseTime}ms"
                    
                    // Ensure green is not significantly worse
                    if (greenMetrics.errorRate > blueMetrics.errorRate * 1.5) {
                        error "Green error rate significantly higher than blue"
                    }
                    
                    if (greenMetrics.responseTime > blueMetrics.responseTime * 1.5) {
                        error "Green response time significantly higher than blue"
                    }
                }
            }
        }
        
        stage('Validate Business Metrics') {
            steps {
                script {
                    def metrics = collectBusinessMetrics('green')
                    
                    echo "Business Metrics:"
                    echo "  Conversion Rate: ${metrics.conversionRate}%"
                    echo "  Revenue: $${metrics.revenue}"
                    echo "  Active Users: ${metrics.activeUsers}"
                    
                    // Validate business metrics haven't degraded
                    if (metrics.conversionRate < 2.0) {
                        echo "WARNING: Low conversion rate"
                    }
                }
            }
        }
    }
    
    post {
        failure {
            script {
                echo "Monitoring failed - rolling back"
                switchTraffic('blue')
            }
        }
    }
}

def collectMetrics(String environment) {
    // Collect from Prometheus, CloudWatch, etc.
    return [
        errorRate: 0.5,
        responseTime: 250,
        throughput: 1000,
        cpuUsage: 45,
        memoryUsage: 60
    ]
}

def collectBusinessMetrics(String environment) {
    // Collect from analytics platform
    return [
        conversionRate: 3.5,
        revenue: 10000,
        activeUsers: 5000
    ]
}

GRAFANA DASHBOARD:

{
  "dashboard": {
    "title": "Blue-Green Deployment Monitoring",
    "panels": [
      {
        "title": "Error Rate Comparison",
        "targets": [
          {
            "expr": "rate(http_requests_total{status=~\"5..\",env=\"blue\"}[5m])",
            "legendFormat": "Blue"
          },
          {
            "expr": "rate(http_requests_total{status=~\"5..\",env=\"green\"}[5m])",
            "legendFormat": "Green"
          }
        ]
      },
      {
        "title": "Response Time Comparison",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, http_request_duration_seconds{env=\"blue\"})",
            "legendFormat": "Blue P95"
          },
          {
            "expr": "histogram_quantile(0.95, http_request_duration_seconds{env=\"green\"})",
            "legendFormat": "Green P95"
          }
        ]
      }
    ]
  }
}

VALIDATION:
-----------
- Monitoring implemented
- Metrics collected correctly
- Thresholds enforced
- Comparison with baseline works

PRACTICE SCENARIO:
------------------
Implement comprehensive monitoring for blue-green deployment including
technical metrics, business metrics, and automated validation.

================================================================================
                    EXERCISE 7: CANARY RELEASE WITH BLUE-GREEN
================================================================================

OBJECTIVE: Combine canary and blue-green strategies

CANARY PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Deploy Green (Canary)') {
            steps {
                script {
                    deployToGreen()
                    
                    // Start with 5% traffic to green
                    updateLoadBalancer(blue: 95, green: 5)
                    echo "Canary deployed with 5% traffic"
                }
            }
        }
        
        stage('Monitor Canary') {
            steps {
                script {
                    echo "Monitoring canary for 10 minutes"
                    
                    for (int i = 0; i < 10; i++) {
                        def metrics = collectMetrics('green')
                        
                        if (metrics.errorRate > 1.0) {
                            error "Canary error rate too high"
                        }
                        
                        sleep 60
                    }
                    
                    echo "Canary validation successful"
                }
            }
        }
        
        stage('Gradual Rollout') {
            steps {
                script {
                    // Increase to 25%
                    updateLoadBalancer(blue: 75, green: 25)
                    echo "Increased to 25% traffic"
                    sleep 300
                    validateMetrics('green')
                    
                    // Increase to 50%
                    updateLoadBalancer(blue: 50, green: 50)
                    echo "Increased to 50% traffic"
                    sleep 300
                    validateMetrics('green')
                    
                    // Increase to 75%
                    updateLoadBalancer(blue: 25, green: 75)
                    echo "Increased to 75% traffic"
                    sleep 300
                    validateMetrics('green')
                    
                    // Full rollout
                    updateLoadBalancer(blue: 0, green: 100)
                    echo "Full rollout to green"
                }
            }
        }
        
        stage('Final Validation') {
            steps {
                script {
                    sleep 600 // Monitor for 10 minutes
                    validateMetrics('green')
                    echo "Deployment successful"
                }
            }
        }
    }
    
    post {
        failure {
            script {
                echo "Canary failed - rolling back"
                updateLoadBalancer(blue: 100, green: 0)
            }
        }
    }
}

def validateMetrics(String environment) {
    def metrics = collectMetrics(environment)
    
    if (metrics.errorRate > 1.0) {
        error "Error rate too high: ${metrics.errorRate}%"
    }
    
    if (metrics.responseTime > 1000) {
        error "Response time too high: ${metrics.responseTime}ms"
    }
}

VALIDATION:
-----------
- Canary deployment works
- Gradual rollout successful
- Metrics validated at each stage
- Rollback on failure

PRACTICE SCENARIO:
------------------
Implement canary release combined with blue-green deployment. Test
gradual rollout with monitoring and automatic rollback.

================================================================================
                    EXERCISE 8: FEATURE FLAGS
================================================================================

OBJECTIVE: Use feature flags with blue-green deployments

FEATURE FLAG IMPLEMENTATION:

// Feature flag service
@Service
public class FeatureFlagService {
    @Autowired
    private RedisTemplate<String, Boolean> redisTemplate;
    
    public boolean isFeatureEnabled(String featureName, String userId) {
        // Check user-specific override
        Boolean userOverride = redisTemplate.opsForValue()
            .get("feature:" + featureName + ":user:" + userId);
        if (userOverride != null) {
            return userOverride;
        }
        
        // Check global flag
        Boolean globalFlag = redisTemplate.opsForValue()
            .get("feature:" + featureName + ":enabled");
        return globalFlag != null && globalFlag;
    }
    
    public void enableFeature(String featureName) {
        redisTemplate.opsForValue().set("feature:" + featureName + ":enabled", true);
    }
    
    public void disableFeature(String featureName) {
        redisTemplate.opsForValue().set("feature:" + featureName + ":enabled", false);
    }
    
    public void enableFeatureForUser(String featureName, String userId) {
        redisTemplate.opsForValue()
            .set("feature:" + featureName + ":user:" + userId, true);
    }
}

// Application code
@RestController
public class ProductController {
    @Autowired
    private FeatureFlagService featureFlagService;
    
    @GetMapping("/products")
    public ResponseEntity<List<Product>> getProducts(@RequestHeader("User-Id") String userId) {
        List<Product> products = productService.getProducts();
        
        // Use new recommendation engine if feature enabled
        if (featureFlagService.isFeatureEnabled("new-recommendations", userId)) {
            products = newRecommendationEngine.rank(products, userId);
        } else {
            products = oldRecommendationEngine.rank(products, userId);
        }
        
        return ResponseEntity.ok(products);
    }
}

DEPLOYMENT WITH FEATURE FLAGS:

pipeline {
    agent any
    
    stages {
        stage('Deploy Green with Feature Disabled') {
            steps {
                script {
                    deployToGreen()
                    
                    // Ensure new feature is disabled initially
                    sh """
                        redis-cli SET feature:new-recommendations:enabled false
                    """
                }
            }
        }
        
        stage('Switch Traffic') {
            steps {
                switchTraffic('green')
            }
        }
        
        stage('Enable Feature for Internal Users') {
            steps {
                script {
                    // Enable for internal testing
                    def internalUsers = ['user1', 'user2', 'user3']
                    internalUsers.each { userId ->
                        sh """
                            redis-cli SET feature:new-recommendations:user:${userId} true
                        """
                    }
                    
                    echo "Feature enabled for internal users"
                    sleep 300 // Monitor for 5 minutes
                }
            }
        }
        
        stage('Gradual Feature Rollout') {
            steps {
                script {
                    // Enable for 10% of users
                    enableFeatureForPercentage('new-recommendations', 10)
                    sleep 600
                    validateMetrics('green')
                    
                    // Enable for 50% of users
                    enableFeatureForPercentage('new-recommendations', 50)
                    sleep 600
                    validateMetrics('green')
                    
                    // Enable for all users
                    sh """
                        redis-cli SET feature:new-recommendations:enabled true
                    """
                    echo "Feature enabled for all users"
                }
            }
        }
    }
    
    post {
        failure {
            script {
                // Disable feature on failure
                sh """
                    redis-cli SET feature:new-recommendations:enabled false
                """
            }
        }
    }
}

def enableFeatureForPercentage(String feature, int percentage) {
    sh """
        python3 <<EOF
import redis
import random

r = redis.Redis(host='redis-host', port=6379)
users = r.smembers('users')

for user in users:
    if random.randint(1, 100) <= ${percentage}:
        r.set(f'feature:${feature}:user:{user.decode()}', 'true')
EOF
    """
}

VALIDATION:
-----------
- Feature flags implemented
- Can enable/disable features
- Gradual rollout works
- Independent of deployment

PRACTICE SCENARIO:
------------------
Implement feature flags for blue-green deployment. Test enabling
features gradually and rolling back without redeployment.

================================================================================
                    EXERCISE 9: AUTOMATED ROLLBACK
================================================================================

OBJECTIVE: Implement automated rollback based on metrics

AUTOMATED ROLLBACK PIPELINE:

pipeline {
    agent any
    
    parameters {
        string(name: 'ERROR_RATE_THRESHOLD', defaultValue: '1.0')
        string(name: 'RESPONSE_TIME_THRESHOLD', defaultValue: '1000')
        string(name: 'MONITORING_DURATION', defaultValue: '10')
    }
    
    stages {
        stage('Deploy Green') {
            steps {
                deployToGreen()
            }
        }
        
        stage('Switch Traffic') {
            steps {
                switchTraffic('green')
            }
        }
        
        stage('Automated Monitoring') {
            steps {
                script {
                    def duration = params.MONITORING_DURATION.toInteger()
                    def checkInterval = 30 // seconds
                    def checks = (duration * 60) / checkInterval
                    def failureCount = 0
                    def maxFailures = 3
                    
                    for (int i = 0; i < checks; i++) {
                        def metrics = collectMetrics('green')
                        
                        echo "Check ${i+1}/${checks}:"
                        echo "  Error Rate: ${metrics.errorRate}%"
                        echo "  Response Time: ${metrics.responseTime}ms"
                        
                        // Check thresholds
                        def errorRateThreshold = params.ERROR_RATE_THRESHOLD.toDouble()
                        def responseTimeThreshold = params.RESPONSE_TIME_THRESHOLD.toInteger()
                        
                        if (metrics.errorRate > errorRateThreshold) {
                            failureCount++
                            echo "WARNING: Error rate exceeds threshold (${failureCount}/${maxFailures})"
                            
                            if (failureCount >= maxFailures) {
                                error "Error rate threshold exceeded ${maxFailures} times - triggering rollback"
                            }
                        } else if (metrics.responseTime > responseTimeThreshold) {
                            failureCount++
                            echo "WARNING: Response time exceeds threshold (${failureCount}/${maxFailures})"
                            
                            if (failureCount >= maxFailures) {
                                error "Response time threshold exceeded ${maxFailures} times - triggering rollback"
                            }
                        } else {
                            // Reset failure count on success
                            failureCount = 0
                        }
                        
                        sleep checkInterval
                    }
                    
                    echo "Monitoring complete - deployment successful"
                }
            }
        }
    }
    
    post {
        failure {
            script {
                echo "AUTOMATED ROLLBACK TRIGGERED"
                
                // Switch traffic back to blue
                switchTraffic('blue')
                
                // Verify rollback
                sleep 30
                def metrics = collectMetrics('blue')
                echo "Rolled back to blue - Error Rate: ${metrics.errorRate}%"
                
                // Send alert
                slackSend(
                    channel: '#alerts',
                    color: 'danger',
                    message: """
                        :rotating_light: AUTOMATED ROLLBACK EXECUTED
                        
                        Deployment: ${env.JOB_NAME} #${env.BUILD_NUMBER}
                        Reason: Metrics exceeded thresholds
                        Action: Traffic switched back to blue environment
                        
                        ${env.BUILD_URL}
                    """
                )
                
                // Create incident ticket
                createIncident("Automated rollback executed for ${env.JOB_NAME}")
            }
        }
        
        success {
            script {
                echo "Deployment successful - no rollback needed"
                
                // Mark blue environment for cleanup
                sh "echo 'green' > /tmp/active-environment"
            }
        }
    }
}

def createIncident(String description) {
    sh """
        curl -X POST https://api.pagerduty.com/incidents \
            -H "Authorization: Token ${env.PAGERDUTY_TOKEN}" \
            -H "Content-Type: application/json" \
            -d '{
                "incident": {
                    "type": "incident",
                    "title": "${description}",
                    "service": {
                        "id": "SERVICE_ID",
                        "type": "service_reference"
                    },
                    "urgency": "high"
                }
            }'
    """
}

VALIDATION:
-----------
- Automated monitoring works
- Rollback triggers correctly
- Alerts sent
- Incidents created

PRACTICE SCENARIO:
------------------
Implement automated rollback with configurable thresholds. Test by
deploying a version with intentional issues.

================================================================================
                    EXERCISE 10: BLUE-GREEN BEST PRACTICES
================================================================================

OBJECTIVE: Implement blue-green deployment best practices

BEST PRACTICES CHECKLIST:
-------------------------

1. INFRASTRUCTURE:
   [ ] Identical environments
   [ ] Automated provisioning
   [ ] Infrastructure as code
   [ ] Resource monitoring

2. DEPLOYMENT:
   [ ] Automated deployment
   [ ] Health checks
   [ ] Smoke tests
   [ ] Gradual rollout option

3. DATABASE:
   [ ] Backward compatible migrations
   [ ] Database backups
   [ ] Rollback plan
   [ ] Data validation

4. MONITORING:
   [ ] Real-time metrics
   [ ] Automated validation
   [ ] Comparison with baseline
   [ ] Business metrics

5. ROLLBACK:
   [ ] Automated rollback
   [ ] Manual rollback option
   [ ] Rollback testing
   [ ] Incident response

6. TESTING:
   [ ] Automated tests
   [ ] Performance tests
   [ ] Security scans
   [ ] Integration tests

7. COMMUNICATION:
   [ ] Deployment notifications
   [ ] Status updates
   [ ] Incident alerts
   [ ] Documentation

COMPLETE EXAMPLE:

@Library('shared-library') _

pipeline {
    agent any
    
    options {
        timeout(time: 2, unit: 'HOURS')
        timestamps()
    }
    
    parameters {
        booleanParam(name: 'SKIP_TESTS', defaultValue: false)
        booleanParam(name: 'AUTO_APPROVE', defaultValue: false)
        string(name: 'MONITORING_DURATION', defaultValue: '10')
    }
    
    environment {
        APP_NAME = 'myapp'
        VERSION = "${env.BUILD_NUMBER}"
    }
    
    stages {
        stage('Initialize') {
            steps {
                script {
                    determineActiveEnvironment()
                    notifyTeam('STARTED', channel: '#deployments')
                }
            }
        }
        
        stage('Build and Test') {
            steps {
                buildApp(buildTool: 'maven')
                
                script {
                    if (!params.SKIP_TESTS) {
                        runTests(type: 'unit', coverage: true)
                        runTests(type: 'integration')
                    }
                }
            }
        }
        
        stage('Security Scan') {
            steps {
                runSecurityScan()
            }
        }
        
        stage('Deploy to Target') {
            steps {
                deployToTarget()
            }
        }
        
        stage('Health Checks') {
            steps {
                runHealthChecks()
            }
        }
        
        stage('Smoke Tests') {
            steps {
                runSmokeTests()
            }
        }
        
        stage('Switch Traffic') {
            steps {
                script {
                    if (params.AUTO_APPROVE) {
                        switchTraffic(env.TARGET_ENV)
                    } else {
                        input message: 'Switch traffic?'
                        switchTraffic(env.TARGET_ENV)
                    }
                }
            }
        }
        
        stage('Monitor') {
            steps {
                monitorDeployment(duration: params.MONITORING_DURATION)
            }
        }
    }
    
    post {
        success {
            script {
                notifyTeam('SUCCESS', channel: '#deployments')
                updateDocumentation()
            }
        }
        
        failure {
            script {
                rollback()
                notifyTeam('FAILURE', channel: '#alerts')
                createIncident()
            }
        }
    }
}

VALIDATION:
-----------
- Best practices documented
- Checklist completed
- All practices implemented
- Team trained

PRACTICE SCENARIO:
------------------
Review your blue-green deployment against best practices. Implement
missing practices and document the complete process.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Understand blue-green deployment concepts
[ ] Implement basic blue-green deployment
[ ] Deploy on Kubernetes
[ ] Handle database migrations
[ ] Manage user sessions
[ ] Monitor and validate deployments
[ ] Implement canary releases
[ ] Use feature flags
[ ] Implement automated rollback
[ ] Follow best practices

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Books and Articles:
- Continuous Delivery by Jez Humble
- Blue-Green Deployment: https://martinfowler.com/bliki/BlueGreenDeployment.html
- Feature Toggles: https://martinfowler.com/articles/feature-toggles.html

Tools:
- Kubernetes: https://kubernetes.io/
- Istio: https://istio.io/
- LaunchDarkly: https://launchdarkly.com/
- Split.io: https://www.split.io/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
20-Performance-Optimization/README.txt

This will cover optimizing Jenkins performance for enterprise-scale
operations.

================================================================================
