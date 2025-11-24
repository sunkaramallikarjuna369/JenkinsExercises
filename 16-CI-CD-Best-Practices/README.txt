================================================================================
                        16 - CI/CD BEST PRACTICES
================================================================================

OVERVIEW:
---------
This module covers implementing CI/CD best practices for enterprise-grade
applications. Learn industry standards, patterns, and practices that ensure
reliable, efficient, and maintainable CI/CD pipelines.

LEARNING OBJECTIVES:
--------------------
- Understand CI/CD principles
- Implement pipeline best practices
- Design scalable CI/CD workflows
- Implement quality gates
- Optimize build performance
- Manage dependencies effectively
- Implement security in CI/CD
- Handle secrets and credentials
- Implement deployment strategies
- Document CI/CD processes

PREREQUISITES:
--------------
- Completed Module 15: Monitoring and Logging
- Understanding of CI/CD concepts
- Experience with Jenkins pipelines
- Knowledge of software development lifecycle

================================================================================
                    EXERCISE 1: CI/CD PRINCIPLES
================================================================================

OBJECTIVE: Understand fundamental CI/CD principles

CONTINUOUS INTEGRATION PRINCIPLES:
----------------------------------
1. COMMIT FREQUENTLY:
   - Small, incremental changes
   - Commit at least daily
   - Keep commits focused
   - Write meaningful commit messages

2. BUILD ON EVERY COMMIT:
   - Automated builds
   - Fast feedback
   - Fail fast
   - Fix broken builds immediately

3. AUTOMATED TESTING:
   - Unit tests
   - Integration tests
   - Test coverage requirements
   - Fast test execution

4. MAINTAIN SINGLE SOURCE REPOSITORY:
   - Version control everything
   - Single source of truth
   - Branch strategy
   - Code review process

5. KEEP BUILD FAST:
   - Target: < 10 minutes
   - Parallel execution
   - Incremental builds
   - Optimize dependencies

CONTINUOUS DELIVERY PRINCIPLES:
-------------------------------
1. AUTOMATE DEPLOYMENT:
   - Repeatable process
   - Environment parity
   - Configuration management
   - Infrastructure as code

2. DEPLOY TO PRODUCTION-LIKE ENVIRONMENTS:
   - Staging environment
   - Pre-production testing
   - Environment consistency
   - Smoke tests

3. ANYONE CAN DEPLOY:
   - Self-service deployment
   - Automated approval
   - Rollback capability
   - Audit trail

4. DEPLOY FREQUENTLY:
   - Small batches
   - Reduced risk
   - Faster feedback
   - Continuous improvement

CONTINUOUS DEPLOYMENT PRINCIPLES:
---------------------------------
1. AUTOMATED RELEASE:
   - No manual intervention
   - Automated quality gates
   - Automated testing
   - Automated rollback

2. MONITORING AND OBSERVABILITY:
   - Real-time monitoring
   - Alerting
   - Log aggregation
   - Performance metrics

3. FEATURE FLAGS:
   - Gradual rollout
   - A/B testing
   - Quick rollback
   - Risk mitigation

VALIDATION:
-----------
- Principles understood
- Can explain each principle
- Can identify violations
- Documentation created

PRACTICE SCENARIO:
------------------
Review your current CI/CD process against these principles. Identify
areas for improvement and create an action plan.

================================================================================
                    EXERCISE 2: PIPELINE STRUCTURE BEST PRACTICES
================================================================================

OBJECTIVE: Design well-structured pipelines

PIPELINE STRUCTURE:

pipeline {
    agent any
    
    options {
        // Build options
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
        timeout(time: 1, unit: 'HOURS')
        timestamps()
    }
    
    parameters {
        // Build parameters
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'production'])
        booleanParam(name: 'SKIP_TESTS', defaultValue: false)
    }
    
    environment {
        // Environment variables
        APP_NAME = 'myapp'
        BUILD_VERSION = "${env.BUILD_NUMBER}"
        DOCKER_REGISTRY = 'registry.example.com'
    }
    
    stages {
        stage('Initialize') {
            steps {
                script {
                    // Setup and validation
                    echo "Building ${APP_NAME} version ${BUILD_VERSION}"
                    validateEnvironment()
                }
            }
        }
        
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                }
            }
        }
        
        stage('Build') {
            steps {
                sh './build.sh'
            }
        }
        
        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh './run-unit-tests.sh'
                    }
                }
                stage('Integration Tests') {
                    steps {
                        sh './run-integration-tests.sh'
                    }
                }
            }
        }
        
        stage('Quality Gates') {
            steps {
                script {
                    checkCodeCoverage()
                    checkSecurityVulnerabilities()
                    checkCodeQuality()
                }
            }
        }
        
        stage('Package') {
            steps {
                sh 'docker build -t ${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_VERSION} .'
            }
        }
        
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                script {
                    deploy(params.ENVIRONMENT)
                }
            }
        }
    }
    
    post {
        always {
            // Cleanup
            cleanWs()
        }
        success {
            // Success notifications
            notifySuccess()
        }
        failure {
            // Failure notifications
            notifyFailure()
        }
    }
}

BEST PRACTICES:
---------------
1. CLEAR STAGE NAMES:
   - Descriptive names
   - Logical order
   - Consistent naming

2. FAIL FAST:
   - Quick validation
   - Early error detection
   - Stop on critical failures

3. PARALLEL EXECUTION:
   - Independent stages
   - Reduce total time
   - Optimize resources

4. PROPER ERROR HANDLING:
   - Try-catch blocks
   - Meaningful error messages
   - Cleanup on failure

5. REUSABLE FUNCTIONS:
   - Shared libraries
   - Common functions
   - DRY principle

VALIDATION:
-----------
- Pipeline well-structured
- Stages logical
- Error handling implemented
- Documentation complete

PRACTICE SCENARIO:
------------------
Refactor an existing pipeline to follow best practices. Document
improvements and measure performance gains.

================================================================================
                    EXERCISE 3: QUALITY GATES
================================================================================

OBJECTIVE: Implement quality gates in pipelines

QUALITY GATE PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        
        stage('Quality Gates') {
            parallel {
                stage('Code Coverage') {
                    steps {
                        script {
                            // Run tests with coverage
                            sh 'mvn test jacoco:report'
                            
                            // Check coverage threshold
                            def coverage = readFile('target/site/jacoco/index.html')
                            def coveragePercent = extractCoverage(coverage)
                            
                            if (coveragePercent < 80) {
                                error "Code coverage ${coveragePercent}% is below threshold 80%"
                            }
                            
                            echo "Code coverage: ${coveragePercent}%"
                        }
                    }
                }
                
                stage('Static Analysis') {
                    steps {
                        script {
                            // Run SonarQube analysis
                            sh 'mvn sonar:sonar'
                            
                            // Wait for quality gate
                            timeout(time: 5, unit: 'MINUTES') {
                                def qg = waitForQualityGate()
                                if (qg.status != 'OK') {
                                    error "Quality gate failed: ${qg.status}"
                                }
                            }
                        }
                    }
                }
                
                stage('Security Scan') {
                    steps {
                        script {
                            // OWASP Dependency Check
                            sh 'mvn dependency-check:check'
                            
                            // Check for vulnerabilities
                            def report = readFile('target/dependency-check-report.xml')
                            def vulnerabilities = extractVulnerabilities(report)
                            
                            if (vulnerabilities.critical > 0) {
                                error "Found ${vulnerabilities.critical} critical vulnerabilities"
                            }
                            
                            if (vulnerabilities.high > 5) {
                                unstable "Found ${vulnerabilities.high} high vulnerabilities"
                            }
                        }
                    }
                }
                
                stage('License Compliance') {
                    steps {
                        script {
                            // Check license compliance
                            sh 'mvn license:check'
                            
                            // Verify no GPL licenses
                            def licenses = sh(
                                script: 'mvn license:list | grep GPL',
                                returnStatus: true
                            )
                            
                            if (licenses == 0) {
                                error "GPL licenses found - not allowed"
                            }
                        }
                    }
                }
                
                stage('Performance Tests') {
                    steps {
                        script {
                            // Run performance tests
                            sh 'mvn gatling:test'
                            
                            // Check response times
                            def results = readJSON file: 'target/gatling/results.json'
                            
                            if (results.meanResponseTime > 1000) {
                                unstable "Mean response time ${results.meanResponseTime}ms exceeds 1000ms"
                            }
                        }
                    }
                }
            }
        }
        
        stage('Approval Gate') {
            when {
                branch 'main'
            }
            steps {
                script {
                    // Manual approval for production
                    input message: 'Deploy to production?',
                          ok: 'Deploy',
                          submitter: 'admin,release-manager'
                }
            }
        }
    }
}

QUALITY GATE CRITERIA:
----------------------
1. CODE COVERAGE:
   - Minimum: 80%
   - Target: 90%
   - Trend: Increasing

2. CODE QUALITY:
   - No critical issues
   - < 5 major issues
   - Technical debt < 5%

3. SECURITY:
   - No critical vulnerabilities
   - < 5 high vulnerabilities
   - All dependencies up to date

4. PERFORMANCE:
   - Response time < 1s
   - Throughput > 100 req/s
   - Error rate < 1%

5. COMPLIANCE:
   - License compliance
   - Regulatory compliance
   - Policy compliance

VALIDATION:
-----------
- Quality gates implemented
- Thresholds appropriate
- Gates enforced
- Metrics tracked

PRACTICE SCENARIO:
------------------
Implement comprehensive quality gates for your application. Define
thresholds, implement checks, and track metrics over time.

================================================================================
                    EXERCISE 4: DEPENDENCY MANAGEMENT
================================================================================

OBJECTIVE: Manage dependencies effectively

DEPENDENCY MANAGEMENT PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Dependency Resolution') {
            steps {
                script {
                    // Use dependency caching
                    cache(maxCacheSize: 1000, caches: [
                        arbitraryFileCache(
                            path: '.m2/repository',
                            cacheValidityDecidingFile: 'pom.xml'
                        )
                    ]) {
                        sh 'mvn dependency:resolve'
                    }
                }
            }
        }
        
        stage('Dependency Analysis') {
            steps {
                script {
                    // List all dependencies
                    sh 'mvn dependency:tree > dependency-tree.txt'
                    
                    // Check for updates
                    sh 'mvn versions:display-dependency-updates'
                    
                    // Check for conflicts
                    sh 'mvn dependency:analyze'
                }
            }
        }
        
        stage('Vulnerability Scan') {
            steps {
                script {
                    // OWASP Dependency Check
                    sh 'mvn dependency-check:check'
                    
                    // Snyk scan
                    sh 'snyk test --severity-threshold=high'
                    
                    // Publish results
                    publishHTML([
                        reportDir: 'target',
                        reportFiles: 'dependency-check-report.html',
                        reportName: 'Dependency Vulnerability Report'
                    ])
                }
            }
        }
        
        stage('License Check') {
            steps {
                script {
                    // Check licenses
                    sh 'mvn license:aggregate-add-third-party'
                    
                    // Verify allowed licenses
                    def allowedLicenses = ['Apache-2.0', 'MIT', 'BSD']
                    def licenses = readFile('target/generated-sources/license/THIRD-PARTY.txt')
                    
                    // Parse and validate
                    validateLicenses(licenses, allowedLicenses)
                }
            }
        }
        
        stage('Dependency Updates') {
            when {
                branch 'dependency-updates'
            }
            steps {
                script {
                    // Update dependencies
                    sh 'mvn versions:use-latest-releases'
                    
                    // Run tests
                    sh 'mvn test'
                    
                    // Commit if successful
                    sh '''
                        git config user.email "jenkins@example.com"
                        git config user.name "Jenkins"
                        git add pom.xml
                        git commit -m "Update dependencies"
                        git push origin dependency-updates
                    '''
                }
            }
        }
    }
}

BEST PRACTICES:
---------------
1. DEPENDENCY CACHING:
   - Cache dependencies
   - Reduce download time
   - Improve build speed

2. REGULAR UPDATES:
   - Automated update checks
   - Security patches
   - Version management

3. VULNERABILITY SCANNING:
   - Continuous scanning
   - Automated alerts
   - Remediation tracking

4. LICENSE COMPLIANCE:
   - Whitelist allowed licenses
   - Automated checking
   - Legal review process

5. DEPENDENCY PINNING:
   - Lock file usage
   - Reproducible builds
   - Version control

VALIDATION:
-----------
- Dependencies managed effectively
- Vulnerabilities tracked
- Licenses compliant
- Updates automated

PRACTICE SCENARIO:
------------------
Implement comprehensive dependency management including caching,
scanning, updates, and compliance checking.

================================================================================
                    EXERCISE 5: SECRETS MANAGEMENT
================================================================================

OBJECTIVE: Handle secrets and credentials securely

SECRETS MANAGEMENT PIPELINE:

pipeline {
    agent any
    
    environment {
        // Use Jenkins credentials
        DB_CREDENTIALS = credentials('database-credentials')
        API_KEY = credentials('api-key')
        AWS_CREDENTIALS = credentials('aws-credentials')
    }
    
    stages {
        stage('Validate Secrets') {
            steps {
                script {
                    // Verify secrets exist
                    if (!env.DB_CREDENTIALS) {
                        error "Database credentials not found"
                    }
                    
                    // Never log secrets
                    echo "Using database user: ${DB_CREDENTIALS_USR}"
                    // DO NOT: echo "Password: ${DB_CREDENTIALS_PSW}"
                }
            }
        }
        
        stage('Use Secrets Safely') {
            steps {
                script {
                    // Use withCredentials for temporary access
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'database-credentials',
                            usernameVariable: 'DB_USER',
                            passwordVariable: 'DB_PASS'
                        ),
                        string(
                            credentialsId: 'api-key',
                            variable: 'API_KEY'
                        )
                    ]) {
                        // Secrets available only in this block
                        sh '''
                            # Use secrets in commands
                            mysql -u $DB_USER -p$DB_PASS -e "SELECT 1"
                            curl -H "X-API-Key: $API_KEY" https://api.example.com
                        '''
                    }
                    // Secrets no longer available here
                }
            }
        }
        
        stage('External Secrets') {
            steps {
                script {
                    // Fetch from HashiCorp Vault
                    def secrets = getVaultSecrets('secret/myapp')
                    
                    // Use secrets
                    withEnv([
                        "DB_HOST=${secrets.db_host}",
                        "DB_PORT=${secrets.db_port}"
                    ]) {
                        sh 'deploy.sh'
                    }
                }
            }
        }
        
        stage('Rotate Secrets') {
            when {
                expression { params.ROTATE_SECRETS }
            }
            steps {
                script {
                    // Rotate database password
                    def newPassword = generateSecurePassword()
                    
                    // Update in database
                    updateDatabasePassword(newPassword)
                    
                    // Update in Jenkins
                    updateJenkinsCredential('database-credentials', newPassword)
                    
                    // Update in Vault
                    updateVaultSecret('secret/myapp/db', newPassword)
                }
            }
        }
    }
    
    post {
        always {
            // Clean up any temporary files with secrets
            sh 'rm -f /tmp/secrets-*'
        }
    }
}

SECRETS BEST PRACTICES:
-----------------------
1. NEVER COMMIT SECRETS:
   - Use .gitignore
   - Scan for secrets
   - Pre-commit hooks

2. USE CREDENTIAL MANAGEMENT:
   - Jenkins credentials
   - HashiCorp Vault
   - AWS Secrets Manager
   - Azure Key Vault

3. ROTATE REGULARLY:
   - Automated rotation
   - Scheduled updates
   - Audit trail

4. LIMIT ACCESS:
   - Principle of least privilege
   - Role-based access
   - Audit access

5. ENCRYPT IN TRANSIT AND AT REST:
   - TLS/SSL
   - Encrypted storage
   - Secure transmission

VALIDATION:
-----------
- Secrets managed securely
- No secrets in code
- Rotation implemented
- Access controlled

PRACTICE SCENARIO:
------------------
Implement comprehensive secrets management including Jenkins credentials,
external secret stores, rotation, and access control.

================================================================================
                    EXERCISE 6: BUILD OPTIMIZATION
================================================================================

OBJECTIVE: Optimize build performance

OPTIMIZATION TECHNIQUES:

pipeline {
    agent any
    
    options {
        // Optimize build options
        skipDefaultCheckout()
        disableConcurrentBuilds()
    }
    
    stages {
        stage('Checkout') {
            steps {
                script {
                    // Shallow clone for faster checkout
                    checkout([
                        $class: 'GitSCM',
                        branches: [[name: '*/main']],
                        extensions: [
                            [$class: 'CloneOption', depth: 1, shallow: true]
                        ],
                        userRemoteConfigs: [[url: 'https://github.com/user/repo.git']]
                    ])
                }
            }
        }
        
        stage('Parallel Build') {
            parallel {
                stage('Build Backend') {
                    steps {
                        dir('backend') {
                            sh 'mvn clean package -DskipTests'
                        }
                    }
                }
                stage('Build Frontend') {
                    steps {
                        dir('frontend') {
                            sh 'npm ci && npm run build'
                        }
                    }
                }
            }
        }
        
        stage('Cached Dependencies') {
            steps {
                script {
                    // Use caching plugin
                    cache(maxCacheSize: 1000, caches: [
                        arbitraryFileCache(
                            path: 'node_modules',
                            cacheValidityDecidingFile: 'package-lock.json'
                        ),
                        arbitraryFileCache(
                            path: '.m2/repository',
                            cacheValidityDecidingFile: 'pom.xml'
                        )
                    ]) {
                        sh 'npm ci'
                        sh 'mvn dependency:resolve'
                    }
                }
            }
        }
        
        stage('Incremental Build') {
            steps {
                script {
                    // Only build changed modules
                    def changedFiles = sh(
                        script: 'git diff --name-only HEAD~1',
                        returnStdout: true
                    ).trim()
                    
                    if (changedFiles.contains('backend/')) {
                        sh 'mvn -pl backend clean package'
                    }
                    
                    if (changedFiles.contains('frontend/')) {
                        sh 'npm run build --workspace=frontend'
                    }
                }
            }
        }
        
        stage('Parallel Tests') {
            steps {
                script {
                    // Split tests across executors
                    def testGroups = splitTests()
                    
                    parallel testGroups.collectEntries { group ->
                        ["Test Group ${group.id}": {
                            sh "mvn test -Dtest=${group.tests.join(',')}"
                        }]
                    }
                }
            }
        }
    }
}

OPTIMIZATION CHECKLIST:
-----------------------
[ ] Shallow Git clones
[ ] Dependency caching
[ ] Parallel execution
[ ] Incremental builds
[ ] Test parallelization
[ ] Artifact reuse
[ ] Build tool optimization
[ ] Resource allocation
[ ] Network optimization
[ ] Workspace cleanup

VALIDATION:
-----------
- Build time reduced
- Resources optimized
- Caching effective
- Metrics tracked

PRACTICE SCENARIO:
------------------
Analyze a slow build and implement optimizations. Measure before/after
performance and document improvements.

================================================================================
                    EXERCISE 7: DEPLOYMENT STRATEGIES
================================================================================

OBJECTIVE: Implement safe deployment strategies

BLUE-GREEN DEPLOYMENT:

pipeline {
    agent any
    
    environment {
        BLUE_ENV = 'production-blue'
        GREEN_ENV = 'production-green'
        CURRENT_ENV = getCurrentEnvironment()
        TARGET_ENV = CURRENT_ENV == BLUE_ENV ? GREEN_ENV : BLUE_ENV
    }
    
    stages {
        stage('Deploy to Target') {
            steps {
                script {
                    deploy(TARGET_ENV, env.BUILD_VERSION)
                }
            }
        }
        
        stage('Smoke Tests') {
            steps {
                script {
                    runSmokeTests(TARGET_ENV)
                }
            }
        }
        
        stage('Switch Traffic') {
            steps {
                input message: 'Switch traffic to new environment?'
                script {
                    switchTraffic(TARGET_ENV)
                }
            }
        }
        
        stage('Monitor') {
            steps {
                script {
                    // Monitor for 5 minutes
                    timeout(time: 5, unit: 'MINUTES') {
                        monitorDeployment(TARGET_ENV)
                    }
                }
            }
        }
    }
    
    post {
        failure {
            script {
                // Rollback on failure
                switchTraffic(CURRENT_ENV)
            }
        }
    }
}

CANARY DEPLOYMENT:

pipeline {
    agent any
    
    stages {
        stage('Deploy Canary') {
            steps {
                script {
                    // Deploy to 10% of servers
                    deployCanary(env.BUILD_VERSION, percentage: 10)
                }
            }
        }
        
        stage('Monitor Canary') {
            steps {
                script {
                    // Monitor metrics
                    def metrics = monitorCanary(duration: 10)
                    
                    if (metrics.errorRate > 1.0) {
                        error "Canary error rate too high: ${metrics.errorRate}%"
                    }
                }
            }
        }
        
        stage('Gradual Rollout') {
            steps {
                script {
                    // Increase to 50%
                    deployCanary(env.BUILD_VERSION, percentage: 50)
                    sleep 300
                    
                    // Increase to 100%
                    deployCanary(env.BUILD_VERSION, percentage: 100)
                }
            }
        }
    }
}

ROLLING DEPLOYMENT:

pipeline {
    agent any
    
    stages {
        stage('Rolling Update') {
            steps {
                script {
                    def servers = getProductionServers()
                    
                    servers.each { server ->
                        // Remove from load balancer
                        removeFromLoadBalancer(server)
                        
                        // Deploy new version
                        deploy(server, env.BUILD_VERSION)
                        
                        // Health check
                        waitForHealthy(server)
                        
                        // Add back to load balancer
                        addToLoadBalancer(server)
                        
                        // Wait before next server
                        sleep 60
                    }
                }
            }
        }
    }
}

VALIDATION:
-----------
- Deployment strategy implemented
- Rollback capability tested
- Monitoring in place
- Documentation complete

PRACTICE SCENARIO:
------------------
Implement multiple deployment strategies for different environments.
Test rollback procedures and document the process.

================================================================================
                    EXERCISE 8: ENVIRONMENT MANAGEMENT
================================================================================

OBJECTIVE: Manage multiple environments effectively

ENVIRONMENT PIPELINE:

pipeline {
    agent any
    
    parameters {
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'production'])
    }
    
    stages {
        stage('Load Environment Config') {
            steps {
                script {
                    def config = loadEnvironmentConfig(params.ENVIRONMENT)
                    
                    env.APP_URL = config.appUrl
                    env.DB_HOST = config.dbHost
                    env.REPLICAS = config.replicas
                    env.RESOURCES = config.resources
                }
            }
        }
        
        stage('Validate Environment') {
            steps {
                script {
                    validateEnvironment(params.ENVIRONMENT)
                }
            }
        }
        
        stage('Deploy') {
            steps {
                script {
                    deploy(params.ENVIRONMENT, env.BUILD_VERSION)
                }
            }
        }
        
        stage('Environment-Specific Tests') {
            steps {
                script {
                    switch(params.ENVIRONMENT) {
                        case 'dev':
                            runDevelopmentTests()
                            break
                        case 'staging':
                            runStagingTests()
                            runPerformanceTests()
                            break
                        case 'production':
                            runSmokeTests()
                            runMonitoring()
                            break
                    }
                }
            }
        }
    }
}

ENVIRONMENT CONFIGURATION:

// config/dev.groovy
def config = [
    appUrl: 'https://dev.example.com',
    dbHost: 'dev-db.example.com',
    replicas: 1,
    resources: [
        cpu: '500m',
        memory: '512Mi'
    ],
    features: [
        debugMode: true,
        mockExternalServices: true
    ]
]

// config/production.groovy
def config = [
    appUrl: 'https://example.com',
    dbHost: 'prod-db.example.com',
    replicas: 5,
    resources: [
        cpu: '2000m',
        memory: '4Gi'
    ],
    features: [
        debugMode: false,
        mockExternalServices: false
    ]
]

VALIDATION:
-----------
- Environments configured correctly
- Configuration managed
- Environment parity maintained
- Promotion process defined

PRACTICE SCENARIO:
------------------
Set up complete environment management including dev, staging, and
production with appropriate configurations and promotion process.

================================================================================
                    EXERCISE 9: DOCUMENTATION AND STANDARDS
================================================================================

OBJECTIVE: Document CI/CD processes and standards

DOCUMENTATION TEMPLATE:

CI/CD DOCUMENTATION
===================

1. PIPELINE OVERVIEW
   - Purpose
   - Trigger conditions
   - Expected duration
   - Success criteria

2. STAGES
   - Stage 1: Checkout
     * Purpose: Get source code
     * Duration: 30 seconds
     * Failure handling: Retry 3 times
   
   - Stage 2: Build
     * Purpose: Compile application
     * Duration: 5 minutes
     * Failure handling: Notify team

3. QUALITY GATES
   - Code coverage: > 80%
   - Security scan: No critical
   - Performance: < 1s response time

4. DEPLOYMENT PROCESS
   - Strategy: Blue-green
   - Approval required: Yes (production)
   - Rollback procedure: Documented

5. TROUBLESHOOTING
   - Common issues
   - Solutions
   - Contacts

6. RUNBOOK
   - Manual deployment steps
   - Rollback steps
   - Emergency procedures

PIPELINE AS CODE STANDARDS:

// Standard pipeline template
@Library('shared-library') _

pipeline {
    agent {
        label 'docker'
    }
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
        timeout(time: 1, unit: 'HOURS')
        timestamps()
    }
    
    parameters {
        // Standard parameters
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'production'])
        booleanParam(name: 'SKIP_TESTS', defaultValue: false)
    }
    
    environment {
        // Standard environment variables
        APP_NAME = 'myapp'
        BUILD_VERSION = "${env.BUILD_NUMBER}"
    }
    
    stages {
        // Standard stages
        stage('Initialize') { }
        stage('Checkout') { }
        stage('Build') { }
        stage('Test') { }
        stage('Quality Gates') { }
        stage('Package') { }
        stage('Deploy') { }
    }
    
    post {
        // Standard post actions
        always { }
        success { }
        failure { }
    }
}

VALIDATION:
-----------
- Documentation complete
- Standards defined
- Templates created
- Team trained

PRACTICE SCENARIO:
------------------
Create comprehensive CI/CD documentation for your organization including
pipeline documentation, standards, templates, and runbooks.

================================================================================
                    EXERCISE 10: CONTINUOUS IMPROVEMENT
================================================================================

OBJECTIVE: Implement continuous improvement process

METRICS TO TRACK:
-----------------
1. LEAD TIME:
   - Commit to production
   - Target: < 1 hour

2. DEPLOYMENT FREQUENCY:
   - Deployments per day
   - Target: Multiple per day

3. CHANGE FAILURE RATE:
   - Failed deployments
   - Target: < 15%

4. MEAN TIME TO RECOVERY:
   - Time to fix failures
   - Target: < 1 hour

5. BUILD SUCCESS RATE:
   - Successful builds
   - Target: > 95%

IMPROVEMENT PIPELINE:

pipeline {
    agent any
    
    triggers {
        cron('H 0 * * 0') // Weekly
    }
    
    stages {
        stage('Collect Metrics') {
            steps {
                script {
                    def metrics = collectMetrics()
                    
                    echo "Lead Time: ${metrics.leadTime}"
                    echo "Deployment Frequency: ${metrics.deploymentFrequency}"
                    echo "Change Failure Rate: ${metrics.changeFailureRate}%"
                    echo "MTTR: ${metrics.mttr}"
                    echo "Build Success Rate: ${metrics.buildSuccessRate}%"
                }
            }
        }
        
        stage('Analyze Trends') {
            steps {
                script {
                    def trends = analyzeTrends()
                    
                    if (trends.leadTime.increasing) {
                        echo "WARNING: Lead time increasing"
                    }
                    
                    if (trends.changeFailureRate.increasing) {
                        echo "WARNING: Failure rate increasing"
                    }
                }
            }
        }
        
        stage('Generate Report') {
            steps {
                script {
                    generateImprovementReport()
                }
            }
        }
        
        stage('Create Action Items') {
            steps {
                script {
                    def actionItems = identifyImprovements()
                    
                    actionItems.each { item ->
                        createJiraTicket(item)
                    }
                }
            }
        }
    }
}

VALIDATION:
-----------
- Metrics tracked
- Trends analyzed
- Improvements identified
- Actions implemented

PRACTICE SCENARIO:
------------------
Implement continuous improvement process including metrics collection,
trend analysis, and action item creation.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Understand CI/CD principles
[ ] Design well-structured pipelines
[ ] Implement quality gates
[ ] Manage dependencies effectively
[ ] Handle secrets securely
[ ] Optimize build performance
[ ] Implement deployment strategies
[ ] Manage multiple environments
[ ] Document processes and standards
[ ] Implement continuous improvement

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Books:
- Continuous Delivery by Jez Humble
- The DevOps Handbook
- Accelerate by Nicole Forsgren

Best Practices:
- 12 Factor App: https://12factor.net/
- DORA Metrics: https://www.devops-research.com/research.html
- CI/CD Best Practices: https://www.jenkins.io/doc/book/pipeline/pipeline-best-practices/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
17-Multi-Branch-Pipelines/README.txt

This will cover implementing multi-branch pipelines for managing multiple
branches and pull requests.

================================================================================
