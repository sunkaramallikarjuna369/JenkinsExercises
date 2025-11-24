================================================================================
                        20 - PERFORMANCE OPTIMIZATION
================================================================================

OVERVIEW:
---------
This module covers optimizing Jenkins performance for enterprise-scale
operations. Learn to identify bottlenecks, optimize configurations, improve
build times, and scale Jenkins for high-volume workloads.

LEARNING OBJECTIVES:
--------------------
- Identify performance bottlenecks
- Optimize Jenkins configuration
- Improve build performance
- Scale Jenkins infrastructure
- Optimize pipeline execution
- Manage resource utilization
- Implement caching strategies
- Optimize agent usage
- Monitor performance metrics
- Implement best practices

PREREQUISITES:
--------------
- Completed Module 19: Blue-Green Deployments
- Understanding of Jenkins architecture
- Access to Jenkins system configuration
- Monitoring tools configured
- Performance testing tools

================================================================================
                    EXERCISE 1: PERFORMANCE ASSESSMENT
================================================================================

OBJECTIVE: Assess current Jenkins performance

PERFORMANCE METRICS TO COLLECT:
--------------------------------
1. BUILD METRICS:
   - Average build duration
   - Build queue time
   - Build success rate
   - Concurrent builds
   - Builds per hour

2. RESOURCE METRICS:
   - CPU utilization
   - Memory usage
   - Disk I/O
   - Network bandwidth
   - Thread count

3. AGENT METRICS:
   - Executor utilization
   - Agent availability
   - Agent response time
   - Queue length

4. SYSTEM METRICS:
   - Jenkins startup time
   - UI response time
   - API response time
   - Plugin load time

ASSESSMENT PIPELINE:

pipeline {
    agent any
    
    triggers {
        cron('H 0 * * *') // Daily assessment
    }
    
    stages {
        stage('Collect Build Metrics') {
            steps {
                script {
                    def jenkins = Jenkins.instance
                    def allJobs = jenkins.allItems(hudson.model.Job)
                    
                    def totalBuilds = 0
                    def totalDuration = 0
                    def successfulBuilds = 0
                    def failedBuilds = 0
                    
                    allJobs.each { job ->
                        def builds = job.builds.limit(100)
                        
                        builds.each { build ->
                            totalBuilds++
                            totalDuration += build.duration
                            
                            if (build.result == hudson.model.Result.SUCCESS) {
                                successfulBuilds++
                            } else if (build.result == hudson.model.Result.FAILURE) {
                                failedBuilds++
                            }
                        }
                    }
                    
                    def avgDuration = totalBuilds > 0 ? totalDuration / totalBuilds : 0
                    def successRate = totalBuilds > 0 ? (successfulBuilds / totalBuilds) * 100 : 0
                    
                    echo "Build Metrics:"
                    echo "  Total Builds: ${totalBuilds}"
                    echo "  Average Duration: ${avgDuration / 1000 / 60} minutes"
                    echo "  Success Rate: ${successRate}%"
                    echo "  Failed Builds: ${failedBuilds}"
                }
            }
        }
        
        stage('Collect Resource Metrics') {
            steps {
                script {
                    def runtime = Runtime.getRuntime()
                    
                    def totalMemory = runtime.totalMemory()
                    def freeMemory = runtime.freeMemory()
                    def usedMemory = totalMemory - freeMemory
                    def maxMemory = runtime.maxMemory()
                    
                    def memoryUsage = (usedMemory / maxMemory) * 100
                    
                    echo "Resource Metrics:"
                    echo "  Used Memory: ${usedMemory / 1024 / 1024} MB"
                    echo "  Max Memory: ${maxMemory / 1024 / 1024} MB"
                    echo "  Memory Usage: ${memoryUsage}%"
                    echo "  Available Processors: ${runtime.availableProcessors()}"
                }
            }
        }
        
        stage('Collect Agent Metrics') {
            steps {
                script {
                    def jenkins = Jenkins.instance
                    def computers = jenkins.computers
                    
                    def totalExecutors = 0
                    def busyExecutors = 0
                    def offlineAgents = 0
                    
                    computers.each { computer ->
                        if (computer.isOffline()) {
                            offlineAgents++
                        } else {
                            computer.executors.each { executor ->
                                totalExecutors++
                                if (executor.isBusy()) {
                                    busyExecutors++
                                }
                            }
                        }
                    }
                    
                    def utilization = totalExecutors > 0 ? (busyExecutors / totalExecutors) * 100 : 0
                    def queueLength = jenkins.queue.items.length
                    
                    echo "Agent Metrics:"
                    echo "  Total Executors: ${totalExecutors}"
                    echo "  Busy Executors: ${busyExecutors}"
                    echo "  Utilization: ${utilization}%"
                    echo "  Offline Agents: ${offlineAgents}"
                    echo "  Queue Length: ${queueLength}"
                }
            }
        }
        
        stage('Identify Bottlenecks') {
            steps {
                script {
                    def bottlenecks = []
                    
                    // Check memory usage
                    def runtime = Runtime.getRuntime()
                    def memoryUsage = ((runtime.totalMemory() - runtime.freeMemory()) / runtime.maxMemory()) * 100
                    if (memoryUsage > 80) {
                        bottlenecks.add("High memory usage: ${memoryUsage}%")
                    }
                    
                    // Check queue length
                    def jenkins = Jenkins.instance
                    def queueLength = jenkins.queue.items.length
                    if (queueLength > 10) {
                        bottlenecks.add("Long build queue: ${queueLength} items")
                    }
                    
                    // Check executor utilization
                    def computers = jenkins.computers
                    def totalExecutors = 0
                    def busyExecutors = 0
                    
                    computers.each { computer ->
                        if (!computer.isOffline()) {
                            computer.executors.each { executor ->
                                totalExecutors++
                                if (executor.isBusy()) {
                                    busyExecutors++
                                }
                            }
                        }
                    }
                    
                    def utilization = totalExecutors > 0 ? (busyExecutors / totalExecutors) * 100 : 0
                    if (utilization > 90) {
                        bottlenecks.add("High executor utilization: ${utilization}%")
                    }
                    
                    if (bottlenecks.size() > 0) {
                        echo "Bottlenecks Identified:"
                        bottlenecks.each { bottleneck ->
                            echo "  - ${bottleneck}"
                        }
                    } else {
                        echo "No bottlenecks identified"
                    }
                }
            }
        }
        
        stage('Generate Report') {
            steps {
                script {
                    def report = generatePerformanceReport()
                    writeFile file: 'performance-report.html', text: report
                    publishHTML([
                        reportDir: '.',
                        reportFiles: 'performance-report.html',
                        reportName: 'Performance Assessment Report'
                    ])
                }
            }
        }
    }
}

def generatePerformanceReport() {
    return """
    <html>
    <head><title>Jenkins Performance Report</title></head>
    <body>
        <h1>Jenkins Performance Assessment</h1>
        <h2>Summary</h2>
        <p>Generated: ${new Date()}</p>
        <!-- Add metrics and charts here -->
    </body>
    </html>
    """
}

VALIDATION:
-----------
- Metrics collected successfully
- Bottlenecks identified
- Report generated
- Baseline established

PRACTICE SCENARIO:
------------------
Run performance assessment on your Jenkins instance. Identify
bottlenecks and create a baseline for future comparisons.

================================================================================
                    EXERCISE 2: JENKINS CONFIGURATION OPTIMIZATION
================================================================================

OBJECTIVE: Optimize Jenkins system configuration

CONFIGURATION OPTIMIZATIONS:
-----------------------------

1. JVM HEAP SIZE:
   - Recommended: 25-50% of system RAM
   - Minimum: 2GB for small instances
   - Recommended: 4-8GB for medium instances
   - Large: 16GB+ for enterprise

Windows (jenkins.xml):
<arguments>-Xms4096m -Xmx8192m -XX:+UseG1GC -XX:MaxGCPauseMillis=100</arguments>

Linux (/etc/default/jenkins):
JAVA_ARGS="-Xms4096m -Xmx8192m -XX:+UseG1GC -XX:MaxGCPauseMillis=100"

2. GARBAGE COLLECTION:
   - Use G1GC for better performance
   - Set max GC pause time
   - Monitor GC logs

Additional JVM arguments:
-XX:+UseG1GC
-XX:MaxGCPauseMillis=100
-XX:+ParallelRefProcEnabled
-XX:+UseStringDeduplication
-XX:+DisableExplicitGC
-Djava.awt.headless=true

3. JENKINS HOME OPTIMIZATION:
   - Use SSD for JENKINS_HOME
   - Separate disk for builds
   - Regular cleanup of old builds
   - Archive artifacts externally

4. BUILD RETENTION:
   - Limit number of builds kept
   - Discard old builds automatically
   - Archive important builds

Configure in job:
properties([
    buildDiscarder(
        logRotator(
            numToKeepStr: '10',
            daysToKeepStr: '30',
            artifactNumToKeepStr: '5',
            artifactDaysToKeepStr: '14'
        )
    )
])

5. PLUGIN OPTIMIZATION:
   - Remove unused plugins
   - Update plugins regularly
   - Disable unnecessary features
   - Use lightweight plugins

6. SECURITY REALM:
   - Use external authentication (LDAP, AD)
   - Reduce authorization checks
   - Cache authentication results

7. SYSTEM PROPERTIES:
   - Optimize thread pools
   - Adjust timeouts
   - Configure connection limits

jenkins.model.Jenkins.buildsDir=${JENKINS_HOME}/builds/${ITEM_FULL_NAME}
hudson.model.DirectoryBrowserSupport.CSP=
hudson.slaves.ChannelPinger.pingIntervalSeconds=300
hudson.slaves.NodeProvisioner.initialDelay=0

OPTIMIZATION SCRIPT:

// Groovy script to optimize Jenkins
import jenkins.model.Jenkins
import hudson.model.*

def jenkins = Jenkins.instance

// Optimize build retention globally
jenkins.allItems(Job).each { job ->
    if (job.buildDiscarder == null) {
        job.buildDiscarder = new LogRotator(10, 30, 5, 14)
        job.save()
    }
}

// Clean up old workspaces
jenkins.computers.each { computer ->
    computer.workspaceList.each { workspace ->
        def lastModified = new File(workspace).lastModified()
        def daysSinceModified = (System.currentTimeMillis() - lastModified) / (1000 * 60 * 60 * 24)
        
        if (daysSinceModified > 30) {
            println "Cleaning old workspace: ${workspace}"
            new File(workspace).deleteDir()
        }
    }
}

// Optimize queue
def queue = jenkins.queue
queue.items.each { item ->
    if (item.inQueueSince < System.currentTimeMillis() - (24 * 60 * 60 * 1000)) {
        println "Canceling stuck queue item: ${item}"
        queue.cancel(item)
    }
}

println "Optimization complete"

VALIDATION:
-----------
- JVM settings optimized
- Build retention configured
- Plugins optimized
- System properties set

PRACTICE SCENARIO:
------------------
Review and optimize Jenkins configuration. Apply JVM settings, configure
build retention, and optimize plugins.

================================================================================
                    EXERCISE 3: BUILD PERFORMANCE OPTIMIZATION
================================================================================

OBJECTIVE: Optimize individual build performance

BUILD OPTIMIZATION TECHNIQUES:

1. PARALLEL EXECUTION:

pipeline {
    agent any
    
    stages {
        stage('Parallel Build') {
            parallel {
                stage('Backend') {
                    steps {
                        dir('backend') {
                            sh 'mvn clean package -T 4'
                        }
                    }
                }
                stage('Frontend') {
                    steps {
                        dir('frontend') {
                            sh 'npm ci && npm run build'
                        }
                    }
                }
                stage('Mobile') {
                    steps {
                        dir('mobile') {
                            sh './gradlew assembleRelease'
                        }
                    }
                }
            }
        }
        
        stage('Parallel Tests') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'mvn test'
                    }
                }
                stage('Integration Tests') {
                    steps {
                        sh 'mvn verify -P integration'
                    }
                }
                stage('E2E Tests') {
                    steps {
                        sh 'npm run test:e2e'
                    }
                }
            }
        }
    }
}

2. INCREMENTAL BUILDS:

pipeline {
    agent any
    
    stages {
        stage('Incremental Build') {
            steps {
                script {
                    // Get changed files
                    def changedFiles = sh(
                        script: 'git diff --name-only HEAD~1',
                        returnStdout: true
                    ).trim().split('\n')
                    
                    // Determine affected modules
                    def affectedModules = []
                    changedFiles.each { file ->
                        if (file.startsWith('backend/')) {
                            affectedModules.add('backend')
                        } else if (file.startsWith('frontend/')) {
                            affectedModules.add('frontend')
                        }
                    }
                    
                    // Build only affected modules
                    affectedModules.unique().each { module ->
                        echo "Building ${module}"
                        dir(module) {
                            sh 'mvn clean package'
                        }
                    }
                }
            }
        }
    }
}

3. DEPENDENCY CACHING:

pipeline {
    agent any
    
    stages {
        stage('Build with Cache') {
            steps {
                script {
                    // Maven cache
                    cache(maxCacheSize: 1000, caches: [
                        arbitraryFileCache(
                            path: '.m2/repository',
                            cacheValidityDecidingFile: 'pom.xml'
                        )
                    ]) {
                        sh 'mvn clean package'
                    }
                    
                    // npm cache
                    cache(maxCacheSize: 1000, caches: [
                        arbitraryFileCache(
                            path: 'node_modules',
                            cacheValidityDecidingFile: 'package-lock.json'
                        )
                    ]) {
                        sh 'npm ci'
                    }
                }
            }
        }
    }
}

4. SKIP UNNECESSARY STEPS:

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        
        stage('Unit Tests') {
            when {
                not { changeRequest() }
            }
            steps {
                sh 'mvn test'
            }
        }
        
        stage('Integration Tests') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                }
            }
            steps {
                sh 'mvn verify -P integration'
            }
        }
        
        stage('Performance Tests') {
            when {
                branch 'main'
            }
            steps {
                sh 'mvn verify -P performance'
            }
        }
    }
}

5. OPTIMIZE CHECKOUT:

pipeline {
    agent any
    
    options {
        skipDefaultCheckout()
    }
    
    stages {
        stage('Checkout') {
            steps {
                // Shallow clone
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],
                    extensions: [
                        [$class: 'CloneOption', depth: 1, shallow: true],
                        [$class: 'CleanBeforeCheckout']
                    ],
                    userRemoteConfigs: [[url: 'https://github.com/user/repo.git']]
                ])
            }
        }
    }
}

6. OPTIMIZE DOCKER BUILDS:

pipeline {
    agent any
    
    stages {
        stage('Docker Build') {
            steps {
                script {
                    // Use BuildKit for faster builds
                    sh '''
                        export DOCKER_BUILDKIT=1
                        docker build \
                            --cache-from myapp:latest \
                            --build-arg BUILDKIT_INLINE_CACHE=1 \
                            -t myapp:${BUILD_NUMBER} .
                    '''
                }
            }
        }
    }
}

// Multi-stage Dockerfile
FROM maven:3.8-openjdk-11 AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn package -DskipTests

FROM openjdk:11-jre-slim
COPY --from=builder /app/target/app.jar /app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]

VALIDATION:
-----------
- Parallel execution implemented
- Incremental builds working
- Caching effective
- Build time reduced

PRACTICE SCENARIO:
------------------
Optimize a slow build using parallel execution, incremental builds,
and caching. Measure before/after build times.

================================================================================
                    EXERCISE 4: AGENT OPTIMIZATION
================================================================================

OBJECTIVE: Optimize agent configuration and usage

AGENT OPTIMIZATION:

1. AGENT SIZING:
   - Right-size agent resources
   - Match agent to workload
   - Use labels effectively

2. AGENT CONFIGURATION:

// Configure agent with appropriate resources
pipeline {
    agent {
        label 'high-memory'
    }
    
    stages {
        stage('Memory-Intensive Task') {
            steps {
                sh './memory-intensive-task.sh'
            }
        }
    }
}

// Use Docker agents for isolation
pipeline {
    agent {
        docker {
            image 'maven:3.8-openjdk-11'
            args '-v $HOME/.m2:/root/.m2'
        }
    }
    
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
}

3. DYNAMIC AGENT PROVISIONING:

// Configure Kubernetes cloud
pipeline {
    agent {
        kubernetes {
            yaml """
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: maven
    image: maven:3.8-openjdk-11
    command: ['cat']
    tty: true
    resources:
      requests:
        memory: "2Gi"
        cpu: "1000m"
      limits:
        memory: "4Gi"
        cpu: "2000m"
"""
        }
    }
    
    stages {
        stage('Build') {
            steps {
                container('maven') {
                    sh 'mvn clean package'
                }
            }
        }
    }
}

4. AGENT CLEANUP:

// Groovy script to clean up agents
import jenkins.model.Jenkins
import hudson.model.*

def jenkins = Jenkins.instance

jenkins.computers.each { computer ->
    if (computer.isOffline() && computer.getOfflineCauseReason() == "Connection was broken") {
        def lastSeen = computer.getLastConnectTime()
        def hoursSinceLastSeen = (System.currentTimeMillis() - lastSeen) / (1000 * 60 * 60)
        
        if (hoursSinceLastSeen > 24) {
            println "Removing offline agent: ${computer.name}"
            jenkins.removeNode(computer.node)
        }
    }
}

5. WORKSPACE MANAGEMENT:

pipeline {
    agent any
    
    options {
        // Skip default checkout
        skipDefaultCheckout()
        
        // Disable concurrent builds
        disableConcurrentBuilds()
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
    
    post {
        always {
            // Clean workspace after build
            cleanWs()
        }
    }
}

6. AGENT POOL OPTIMIZATION:

// Configure agent pools based on workload
def getAgent(String workloadType) {
    switch(workloadType) {
        case 'build':
            return 'build-agent'
        case 'test':
            return 'test-agent'
        case 'deploy':
            return 'deploy-agent'
        default:
            return 'default-agent'
    }
}

pipeline {
    agent none
    
    stages {
        stage('Build') {
            agent {
                label getAgent('build')
            }
            steps {
                sh 'mvn clean package'
            }
        }
        
        stage('Test') {
            agent {
                label getAgent('test')
            }
            steps {
                sh 'mvn test'
            }
        }
        
        stage('Deploy') {
            agent {
                label getAgent('deploy')
            }
            steps {
                sh './deploy.sh'
            }
        }
    }
}

VALIDATION:
-----------
- Agents sized appropriately
- Dynamic provisioning working
- Workspace cleanup automated
- Agent pools optimized

PRACTICE SCENARIO:
------------------
Optimize agent configuration including sizing, dynamic provisioning,
and workspace management. Monitor agent utilization.

================================================================================
                    EXERCISE 5: PIPELINE OPTIMIZATION
================================================================================

OBJECTIVE: Optimize pipeline execution

PIPELINE OPTIMIZATION TECHNIQUES:

1. SHARED LIBRARIES:

@Library('shared-library') _

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                // Use shared library function
                buildApp(buildTool: 'maven')
            }
        }
        
        stage('Test') {
            steps {
                runTests(type: 'unit')
            }
        }
        
        stage('Deploy') {
            steps {
                deployApp('staging')
            }
        }
    }
}

2. PIPELINE CACHING:

@Library('pipeline-cache') _

pipeline {
    agent any
    
    stages {
        stage('Build with Cache') {
            steps {
                withCache(
                    path: '.m2/repository',
                    key: 'maven-${hashFiles("pom.xml")}'
                ) {
                    sh 'mvn clean package'
                }
            }
        }
    }
}

3. CONDITIONAL EXECUTION:

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        
        stage('Deploy to Dev') {
            when {
                branch 'develop'
            }
            steps {
                sh './deploy.sh dev'
            }
        }
        
        stage('Deploy to Staging') {
            when {
                branch pattern: 'release/.*', comparator: 'REGEXP'
            }
            steps {
                sh './deploy.sh staging'
            }
        }
        
        stage('Deploy to Production') {
            when {
                allOf {
                    branch 'main'
                    expression { currentBuild.result == 'SUCCESS' }
                }
            }
            steps {
                input message: 'Deploy to production?'
                sh './deploy.sh production'
            }
        }
    }
}

4. OPTIMIZE STAGE EXECUTION:

pipeline {
    agent any
    
    stages {
        stage('Fast Feedback') {
            parallel {
                stage('Compile') {
                    steps {
                        sh 'mvn compile'
                    }
                }
                stage('Lint') {
                    steps {
                        sh 'mvn checkstyle:check'
                    }
                }
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }
        
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
    }
}

5. REDUCE PIPELINE OVERHEAD:

pipeline {
    agent any
    
    options {
        // Reduce overhead
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
        timeout(time: 1, unit: 'HOURS')
        skipDefaultCheckout()
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
}

6. OPTIMIZE SCRIPT EXECUTION:

pipeline {
    agent any
    
    stages {
        stage('Optimized Script') {
            steps {
                script {
                    // Use @NonCPS for better performance
                    @NonCPS
                    def processData(List data) {
                        return data.collect { it * 2 }
                    }
                    
                    def result = processData([1, 2, 3, 4, 5])
                    echo "Result: ${result}"
                }
            }
        }
    }
}

VALIDATION:
-----------
- Shared libraries used
- Caching implemented
- Conditional execution working
- Pipeline overhead reduced

PRACTICE SCENARIO:
------------------
Optimize a complex pipeline using shared libraries, caching, and
conditional execution. Measure execution time improvements.

================================================================================
                    EXERCISE 6: RESOURCE MANAGEMENT
================================================================================

OBJECTIVE: Manage Jenkins resources effectively

RESOURCE MANAGEMENT:

1. EXECUTOR MANAGEMENT:

// Groovy script to optimize executors
import jenkins.model.Jenkins
import hudson.model.*

def jenkins = Jenkins.instance

// Adjust executors based on load
jenkins.computers.each { computer ->
    if (!computer.isOffline()) {
        def executors = computer.executors
        def busyCount = executors.findAll { it.isBusy() }.size()
        def utilization = (busyCount / executors.size()) * 100
        
        println "${computer.name}: ${utilization}% utilized"
        
        // Recommend adjustments
        if (utilization > 90) {
            println "  Recommendation: Add more executors"
        } else if (utilization < 20) {
            println "  Recommendation: Reduce executors"
        }
    }
}

2. MEMORY MANAGEMENT:

pipeline {
    agent any
    
    stages {
        stage('Monitor Memory') {
            steps {
                script {
                    def runtime = Runtime.getRuntime()
                    def maxMemory = runtime.maxMemory()
                    def totalMemory = runtime.totalMemory()
                    def freeMemory = runtime.freeMemory()
                    def usedMemory = totalMemory - freeMemory
                    
                    echo "Memory Status:"
                    echo "  Max: ${maxMemory / 1024 / 1024} MB"
                    echo "  Total: ${totalMemory / 1024 / 1024} MB"
                    echo "  Used: ${usedMemory / 1024 / 1024} MB"
                    echo "  Free: ${freeMemory / 1024 / 1024} MB"
                    
                    def usage = (usedMemory / maxMemory) * 100
                    if (usage > 80) {
                        echo "WARNING: High memory usage: ${usage}%"
                        
                        // Trigger garbage collection
                        System.gc()
                    }
                }
            }
        }
    }
}

3. DISK SPACE MANAGEMENT:

// Groovy script to manage disk space
import jenkins.model.Jenkins
import hudson.model.*

def jenkins = Jenkins.instance
def jenkinsHome = jenkins.getRootDir()

// Clean old builds
jenkins.allItems(Job).each { job ->
    def builds = job.builds
    def oldBuilds = builds.findAll { build ->
        def age = (System.currentTimeMillis() - build.getTimeInMillis()) / (1000 * 60 * 60 * 24)
        age > 30
    }
    
    oldBuilds.each { build ->
        println "Deleting old build: ${job.name} #${build.number}"
        build.delete()
    }
}

// Clean old workspaces
jenkins.computers.each { computer ->
    def workspaceRoot = computer.getWorkspaceRoot()
    if (workspaceRoot != null) {
        workspaceRoot.listFiles().each { workspace ->
            def lastModified = workspace.lastModified()
            def age = (System.currentTimeMillis() - lastModified) / (1000 * 60 * 60 * 24)
            
            if (age > 7) {
                println "Cleaning workspace: ${workspace.name}"
                workspace.deleteRecursive()
            }
        }
    }
}

4. THREAD POOL OPTIMIZATION:

// System properties for thread pool optimization
hudson.model.LoadStatistics.clock=5000
hudson.model.LoadStatistics.decay=0.9
hudson.slaves.NodeProvisioner.initialDelay=0
hudson.slaves.NodeProvisioner.MARGIN=0.5
hudson.slaves.NodeProvisioner.MARGIN0=0.7

5. CONNECTION POOL OPTIMIZATION:

// Configure connection pools
hudson.slaves.ChannelPinger.pingIntervalSeconds=300
hudson.slaves.ChannelPinger.pingTimeoutSeconds=30
hudson.remoting.Launcher.pingIntervalSec=300

VALIDATION:
-----------
- Executors managed effectively
- Memory usage optimized
- Disk space managed
- Thread pools optimized

PRACTICE SCENARIO:
------------------
Implement resource management including executor optimization, memory
management, and disk space cleanup.

================================================================================
                    EXERCISE 7: MONITORING AND PROFILING
================================================================================

OBJECTIVE: Monitor and profile Jenkins performance

MONITORING SETUP:

1. ENABLE JMX MONITORING:

// JVM arguments
-Dcom.sun.management.jmxremote
-Dcom.sun.management.jmxremote.port=9999
-Dcom.sun.management.jmxremote.authenticate=false
-Dcom.sun.management.jmxremote.ssl=false

2. PROMETHEUS METRICS:

// Install Prometheus plugin
// Configure metrics endpoint: /prometheus

// Grafana dashboard queries
// Build duration
rate(jenkins_builds_duration_milliseconds_summary[5m])

// Queue length
jenkins_queue_size_value

// Executor utilization
jenkins_executor_in_use_value / jenkins_executor_count_value

3. PERFORMANCE PROFILING:

pipeline {
    agent any
    
    stages {
        stage('Profile Build') {
            steps {
                script {
                    def startTime = System.currentTimeMillis()
                    
                    // Stage 1
                    def stage1Start = System.currentTimeMillis()
                    sh 'mvn compile'
                    def stage1Duration = System.currentTimeMillis() - stage1Start
                    
                    // Stage 2
                    def stage2Start = System.currentTimeMillis()
                    sh 'mvn test'
                    def stage2Duration = System.currentTimeMillis() - stage2Start
                    
                    // Stage 3
                    def stage3Start = System.currentTimeMillis()
                    sh 'mvn package'
                    def stage3Duration = System.currentTimeMillis() - stage3Start
                    
                    def totalDuration = System.currentTimeMillis() - startTime
                    
                    echo "Performance Profile:"
                    echo "  Compile: ${stage1Duration}ms (${(stage1Duration/totalDuration)*100}%)"
                    echo "  Test: ${stage2Duration}ms (${(stage2Duration/totalDuration)*100}%)"
                    echo "  Package: ${stage3Duration}ms (${(stage3Duration/totalDuration)*100}%)"
                    echo "  Total: ${totalDuration}ms"
                }
            }
        }
    }
}

4. LOG ANALYSIS:

// Analyze Jenkins logs for performance issues
pipeline {
    agent any
    
    stages {
        stage('Analyze Logs') {
            steps {
                script {
                    def logFile = "${env.JENKINS_HOME}/jenkins.log"
                    
                    // Find slow operations
                    sh """
                        grep -i "took.*ms" ${logFile} | \
                        awk '{print \$NF}' | \
                        sort -n | \
                        tail -20
                    """
                    
                    // Find errors
                    sh """
                        grep -i "error\\|exception" ${logFile} | \
                        tail -50
                    """
                }
            }
        }
    }
}

VALIDATION:
-----------
- Monitoring configured
- Metrics collected
- Profiling implemented
- Logs analyzed

PRACTICE SCENARIO:
------------------
Set up comprehensive monitoring with Prometheus and Grafana. Profile
builds to identify slow stages.

================================================================================
                    EXERCISE 8: SCALING JENKINS
================================================================================

OBJECTIVE: Scale Jenkins for high-volume workloads

SCALING STRATEGIES:

1. HORIZONTAL SCALING:
   - Multiple Jenkins masters
   - Load balancing
   - Shared storage
   - Session affinity

2. VERTICAL SCALING:
   - Increase master resources
   - More CPU/memory
   - Faster storage
   - Better network

3. AGENT SCALING:
   - Dynamic agent provisioning
   - Auto-scaling groups
   - Kubernetes pods
   - Docker containers

KUBERNETES SCALING:

// Configure Kubernetes cloud with auto-scaling
pipeline {
    agent {
        kubernetes {
            yaml """
apiVersion: v1
kind: Pod
metadata:
  labels:
    jenkins: agent
spec:
  containers:
  - name: jnlp
    image: jenkins/inbound-agent
    resources:
      requests:
        memory: "512Mi"
        cpu: "500m"
      limits:
        memory: "1Gi"
        cpu: "1000m"
"""
        }
    }
    
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
}

// Kubernetes HPA for agent pods
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: jenkins-agent-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: jenkins-agent
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70

LOAD BALANCING:

// HAProxy configuration
frontend jenkins_frontend
    bind *:80
    default_backend jenkins_backend

backend jenkins_backend
    balance roundrobin
    option httpchk GET /login
    server jenkins1 jenkins1:8080 check
    server jenkins2 jenkins2:8080 check
    server jenkins3 jenkins3:8080 check

VALIDATION:
-----------
- Scaling strategy defined
- Horizontal scaling implemented
- Agent auto-scaling working
- Load balancing configured

PRACTICE SCENARIO:
------------------
Implement scaling strategy for Jenkins including horizontal scaling,
agent auto-scaling, and load balancing.

================================================================================
                    EXERCISE 9: CACHING STRATEGIES
================================================================================

OBJECTIVE: Implement effective caching strategies

CACHING TECHNIQUES:

1. DEPENDENCY CACHING:

pipeline {
    agent any
    
    stages {
        stage('Build with Dependency Cache') {
            steps {
                script {
                    // Maven dependencies
                    def m2Cache = "${env.WORKSPACE}/.m2"
                    
                    sh """
                        mkdir -p ${m2Cache}
                        mvn -Dmaven.repo.local=${m2Cache} clean package
                    """
                    
                    // Cache for next build
                    stash includes: '.m2/**', name: 'maven-cache'
                }
            }
        }
    }
}

2. DOCKER LAYER CACHING:

pipeline {
    agent any
    
    stages {
        stage('Docker Build with Cache') {
            steps {
                sh '''
                    export DOCKER_BUILDKIT=1
                    docker build \
                        --cache-from myapp:latest \
                        --build-arg BUILDKIT_INLINE_CACHE=1 \
                        -t myapp:${BUILD_NUMBER} \
                        -t myapp:latest .
                    
                    docker push myapp:${BUILD_NUMBER}
                    docker push myapp:latest
                '''
            }
        }
    }
}

3. ARTIFACT CACHING:

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
                
                // Archive artifacts
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
        
        stage('Deploy') {
            steps {
                script {
                    // Use cached artifact
                    copyArtifacts(
                        projectName: env.JOB_NAME,
                        selector: lastSuccessful(),
                        filter: 'target/*.jar'
                    )
                    
                    sh './deploy.sh target/*.jar'
                }
            }
        }
    }
}

4. WORKSPACE CACHING:

pipeline {
    agent any
    
    options {
        // Don't clean workspace
        skipDefaultCheckout()
    }
    
    stages {
        stage('Incremental Checkout') {
            steps {
                script {
                    if (fileExists('.git')) {
                        // Update existing workspace
                        sh 'git pull'
                    } else {
                        // Fresh checkout
                        checkout scm
                    }
                }
            }
        }
    }
}

VALIDATION:
-----------
- Dependency caching working
- Docker layers cached
- Artifacts reused
- Workspace caching effective

PRACTICE SCENARIO:
------------------
Implement comprehensive caching strategy including dependencies,
Docker layers, and artifacts. Measure build time improvements.

================================================================================
                    EXERCISE 10: PERFORMANCE BEST PRACTICES
================================================================================

OBJECTIVE: Implement performance best practices

BEST PRACTICES CHECKLIST:
-------------------------

1. JENKINS CONFIGURATION:
   [ ] JVM heap size optimized
   [ ] Garbage collection tuned
   [ ] Build retention configured
   [ ] Plugins optimized
   [ ] System properties set

2. BUILD OPTIMIZATION:
   [ ] Parallel execution used
   [ ] Incremental builds implemented
   [ ] Dependency caching enabled
   [ ] Unnecessary steps skipped
   [ ] Checkout optimized

3. AGENT OPTIMIZATION:
   [ ] Agents sized appropriately
   [ ] Dynamic provisioning enabled
   [ ] Workspace cleanup automated
   [ ] Agent pools optimized
   [ ] Labels used effectively

4. PIPELINE OPTIMIZATION:
   [ ] Shared libraries used
   [ ] Conditional execution implemented
   [ ] Pipeline overhead reduced
   [ ] Script execution optimized
   [ ] Caching strategies applied

5. RESOURCE MANAGEMENT:
   [ ] Executors managed effectively
   [ ] Memory usage monitored
   [ ] Disk space managed
   [ ] Thread pools optimized
   [ ] Connection pools configured

6. MONITORING:
   [ ] Metrics collected
   [ ] Performance profiled
   [ ] Logs analyzed
   [ ] Dashboards created
   [ ] Alerts configured

7. SCALING:
   [ ] Scaling strategy defined
   [ ] Horizontal scaling implemented
   [ ] Agent auto-scaling enabled
   [ ] Load balancing configured
   [ ] High availability ensured

COMPLETE OPTIMIZATION EXAMPLE:

@Library('shared-library') _

pipeline {
    agent {
        kubernetes {
            yaml """
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: maven
    image: maven:3.8-openjdk-11
    command: ['cat']
    tty: true
    resources:
      requests:
        memory: "2Gi"
        cpu: "1000m"
      limits:
        memory: "4Gi"
        cpu: "2000m"
"""
        }
    }
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
        timeout(time: 1, unit: 'HOURS')
        skipDefaultCheckout()
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],
                    extensions: [
                        [$class: 'CloneOption', depth: 1, shallow: true]
                    ],
                    userRemoteConfigs: [[url: env.GIT_URL]]
                ])
            }
        }
        
        stage('Build') {
            steps {
                container('maven') {
                    cache(maxCacheSize: 1000, caches: [
                        arbitraryFileCache(
                            path: '.m2/repository',
                            cacheValidityDecidingFile: 'pom.xml'
                        )
                    ]) {
                        sh 'mvn clean package -T 4 -DskipTests'
                    }
                }
            }
        }
        
        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        container('maven') {
                            sh 'mvn test'
                        }
                    }
                }
                stage('Integration Tests') {
                    when {
                        branch 'main'
                    }
                    steps {
                        container('maven') {
                            sh 'mvn verify -P integration'
                        }
                    }
                }
            }
        }
        
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                deployApp('production')
            }
        }
    }
    
    post {
        always {
            cleanWs()
        }
        success {
            notifyTeam('SUCCESS')
        }
        failure {
            notifyTeam('FAILURE')
        }
    }
}

VALIDATION:
-----------
- Best practices documented
- Checklist completed
- All optimizations implemented
- Performance improved

PRACTICE SCENARIO:
------------------
Review your Jenkins setup against best practices. Implement all
optimizations and measure overall performance improvements.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before completing this module, ensure you can:

[ ] Assess Jenkins performance
[ ] Optimize Jenkins configuration
[ ] Improve build performance
[ ] Optimize agent usage
[ ] Optimize pipeline execution
[ ] Manage resources effectively
[ ] Monitor and profile performance
[ ] Scale Jenkins infrastructure
[ ] Implement caching strategies
[ ] Follow performance best practices

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Jenkins Performance: https://www.jenkins.io/doc/book/scaling/
- Pipeline Best Practices: https://www.jenkins.io/doc/book/pipeline/pipeline-best-practices/
- Hardware Recommendations: https://www.jenkins.io/doc/book/scaling/hardware-recommendations/

Tools:
- JMeter: https://jmeter.apache.org/
- Prometheus: https://prometheus.io/
- Grafana: https://grafana.com/

Books:
- Jenkins: The Definitive Guide
- Continuous Delivery by Jez Humble

================================================================================
                            CONGRATULATIONS!
================================================================================

You have completed all 20 modules of the Jenkins Exercises!

You now have comprehensive knowledge of:
- Jenkins installation and configuration
- Job creation and management
- Pipeline development
- Source control integration
- Build tools and testing
- Security and authentication
- Distributed builds
- Docker and Kubernetes integration
- Notifications and monitoring
- Backup and disaster recovery
- CI/CD best practices
- Multi-branch pipelines
- Shared libraries
- Blue-green deployments
- Performance optimization

You are now equipped to implement any Jenkins use case in enterprise-grade
applications!

NEXT STEPS:
-----------
1. Practice all exercises in your environment
2. Implement learned concepts in real projects
3. Share knowledge with your team
4. Contribute to Jenkins community
5. Stay updated with Jenkins releases

FEEDBACK:
---------
If you have feedback or suggestions for improving these exercises,
please contribute to the repository or contact the maintainers.

Thank you for completing the Jenkins Exercises!

================================================================================
