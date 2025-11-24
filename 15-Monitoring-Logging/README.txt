================================================================================
                        15 - MONITORING AND LOGGING
================================================================================

OVERVIEW:
---------
This module covers implementing monitoring and logging for Jenkins to track
performance, identify issues, and maintain system health. Learn to collect
metrics, analyze logs, set up dashboards, and implement alerting.

LEARNING OBJECTIVES:
--------------------
- Configure Jenkins logging
- Implement monitoring solutions
- Create performance dashboards
- Set up log aggregation
- Analyze build metrics
- Monitor system resources
- Implement alerting
- Track Jenkins health
- Troubleshoot using logs
- Optimize Jenkins performance

PREREQUISITES:
--------------
- Completed Module 14: Backup and Restore
- Understanding of monitoring concepts
- Access to monitoring tools
- Administrative access to Jenkins

================================================================================
                    EXERCISE 1: JENKINS LOGGING BASICS
================================================================================

OBJECTIVE: Understand and configure Jenkins logging

JENKINS LOG LOCATIONS:
----------------------
Windows:
- Jenkins log: C:\Program Files\Jenkins\jenkins.log
- Windows Event Log: Application logs
- Service log: C:\Program Files\Jenkins\jenkins.err.log

Linux:
- System log: /var/log/jenkins/jenkins.log
- Systemd journal: journalctl -u jenkins

CONFIGURE LOGGING:
------------------
1. Access Log Configuration:
   - Manage Jenkins > System Log
   - View existing loggers
   - Add new loggers

2. Create Custom Logger:
   - Click "Add new log recorder"
   - Name: Build-Failures
   - Add logger:
     * Logger: hudson.model.Run
     * Log level: WARNING
   - Save

3. Common Loggers:
   - hudson.model.Run: Build execution
   - hudson.model.Queue: Build queue
   - hudson.security: Security events
   - hudson.plugins: Plugin activity
   - jenkins.model.Jenkins: Core Jenkins
   - org.jenkinsci.plugins: All plugins

4. Configure Log Levels:
   - ALL: Everything
   - FINEST: Very detailed
   - FINER: Detailed
   - FINE: Debug
   - CONFIG: Configuration
   - INFO: Informational
   - WARNING: Warnings
   - SEVERE: Errors

5. View Logs Pipeline:

pipeline {
    agent any
    
    stages {
        stage('View Jenkins Logs') {
            steps {
                bat 'type "C:\\Program Files\\Jenkins\\jenkins.log" | findstr /I "ERROR WARNING"'
            }
        }
        
        stage('View Build Logs') {
            steps {
                script {
                    def logFile = "${env.JENKINS_HOME}\\jobs\\${env.JOB_NAME}\\builds\\${env.BUILD_NUMBER}\\log"
                    bat "type \"${logFile}\""
                }
            }
        }
    }
}

VALIDATION:
-----------
- Log locations identified
- Custom loggers created
- Log levels configured
- Can view logs

PRACTICE SCENARIO:
------------------
Create custom log recorders for different categories: security, builds,
plugins, and system. Configure appropriate log levels.

================================================================================
                    EXERCISE 2: MONITORING PLUGIN
================================================================================

OBJECTIVE: Install and configure monitoring plugin

STEPS:
------
1. Install Monitoring Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "Monitoring"
   - Install and restart

2. Access Monitoring Dashboard:
   - Manage Jenkins > Monitoring
   - View system metrics:
     * CPU usage
     * Memory usage
     * Thread count
     * HTTP sessions
     * Build queue

3. Configure Monitoring:
   - Set monitoring period
   - Configure graph display
   - Set alert thresholds
   - Enable email alerts

4. View Metrics:
   - CPU: Current usage and history
   - Memory: Heap and non-heap
   - Threads: Active thread count
   - HTTP: Session count and duration
   - Builds: Queue length and wait time

5. Export Metrics:
   - CSV export
   - PDF reports
   - API access

6. Monitoring Pipeline:

pipeline {
    agent any
    
    stages {
        stage('Collect Metrics') {
            steps {
                script {
                    def jenkins = Jenkins.instance
                    def runtime = Runtime.getRuntime()
                    
                    def metrics = [
                        totalMemory: runtime.totalMemory(),
                        freeMemory: runtime.freeMemory(),
                        usedMemory: runtime.totalMemory() - runtime.freeMemory(),
                        maxMemory: runtime.maxMemory(),
                        processors: runtime.availableProcessors(),
                        queueLength: jenkins.queue.items.length,
                        executors: jenkins.computers.collect { it.executors.size() }.sum()
                    ]
                    
                    echo "Jenkins Metrics:"
                    metrics.each { key, value ->
                        echo "${key}: ${value}"
                    }
                }
            }
        }
    }
}

VALIDATION:
-----------
- Monitoring plugin installed
- Dashboard accessible
- Metrics displayed correctly
- Can export data

PRACTICE SCENARIO:
------------------
Set up monitoring dashboard with custom thresholds. Configure alerts
for high CPU, memory, and queue length.

================================================================================
                    EXERCISE 3: PROMETHEUS AND GRAFANA
================================================================================

OBJECTIVE: Integrate Jenkins with Prometheus and Grafana

STEPS:
------
1. Install Prometheus Metrics Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "Prometheus metrics plugin"
   - Install and restart

2. Configure Prometheus Plugin:
   - Manage Jenkins > Configure System
   - Find "Prometheus" section
   - Path: /prometheus
   - Collecting metrics period: 120 seconds
   - Save

3. Verify Metrics Endpoint:
   - Access: http://localhost:8080/prometheus
   - View available metrics:
     * jenkins_node_count_value
     * jenkins_queue_size_value
     * jenkins_executor_count_value
     * jenkins_job_count_value
     * jenkins_builds_duration_milliseconds_summary

4. Install Prometheus:
   - Download from https://prometheus.io/download/
   - Extract to C:\Prometheus
   - Create prometheus.yml:

global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'jenkins'
    metrics_path: '/prometheus'
    static_configs:
      - targets: ['localhost:8080']

5. Start Prometheus:
   bat "C:\Prometheus\prometheus.exe --config.file=C:\Prometheus\prometheus.yml"

6. Install Grafana:
   - Download from https://grafana.com/grafana/download
   - Install and start service
   - Access: http://localhost:3000
   - Default login: admin/admin

7. Configure Grafana:
   - Add Prometheus data source:
     * URL: http://localhost:9090
     * Access: Server
     * Save & Test

8. Import Jenkins Dashboard:
   - Dashboard ID: 9964
   - Or create custom dashboard with panels:
     * Build success rate
     * Build duration
     * Queue length
     * Executor usage
     * Node status

9. Create Custom Dashboard:

{
  "dashboard": {
    "title": "Jenkins Monitoring",
    "panels": [
      {
        "title": "Build Success Rate",
        "targets": [
          {
            "expr": "rate(jenkins_builds_success_total[5m])"
          }
        ]
      },
      {
        "title": "Build Duration",
        "targets": [
          {
            "expr": "jenkins_builds_duration_milliseconds_summary"
          }
        ]
      }
    ]
  }
}

VALIDATION:
-----------
- Prometheus collecting metrics
- Grafana displaying dashboards
- Metrics updating in real-time
- Custom dashboards created

PRACTICE SCENARIO:
------------------
Set up complete Prometheus and Grafana stack for Jenkins monitoring.
Create dashboards for builds, agents, and system resources.

================================================================================
                    EXERCISE 4: LOG AGGREGATION WITH ELK
================================================================================

OBJECTIVE: Implement centralized logging with ELK stack

ELK STACK SETUP:
----------------
1. Install Elasticsearch:
   - Download from https://www.elastic.co/downloads/elasticsearch
   - Extract and start:
   bat "C:\elasticsearch\bin\elasticsearch.bat"

2. Install Logstash:
   - Download from https://www.elastic.co/downloads/logstash
   - Create logstash.conf:

input {
  file {
    path => "C:/Program Files/Jenkins/jenkins.log"
    start_position => "beginning"
    type => "jenkins"
  }
  
  file {
    path => "C:/Program Files/Jenkins/jobs/*/builds/*/log"
    start_position => "beginning"
    type => "jenkins-build"
  }
}

filter {
  if [type] == "jenkins" {
    grok {
      match => { "message" => "%{TIMESTAMP_ISO8601:timestamp} %{LOGLEVEL:level} %{JAVACLASS:class} %{GREEDYDATA:message}" }
    }
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "jenkins-%{+YYYY.MM.dd}"
  }
}

3. Start Logstash:
   bat "C:\logstash\bin\logstash.bat -f logstash.conf"

4. Install Kibana:
   - Download from https://www.elastic.co/downloads/kibana
   - Configure kibana.yml:
   
elasticsearch.hosts: ["http://localhost:9200"]
server.port: 5601

   - Start Kibana:
   bat "C:\kibana\bin\kibana.bat"

5. Configure Kibana:
   - Access: http://localhost:5601
   - Create index pattern: jenkins-*
   - Set time field: @timestamp

6. Create Visualizations:
   - Error rate over time
   - Build failures by job
   - Log level distribution
   - Top error messages

7. Create Dashboard:
   - Add visualizations
   - Configure refresh interval
   - Save dashboard

8. Jenkins Pipeline for Log Shipping:

pipeline {
    agent any
    
    post {
        always {
            script {
                def buildLog = currentBuild.rawBuild.getLog(1000).join('\n')
                
                def logEntry = [
                    timestamp: new Date().format("yyyy-MM-dd'T'HH:mm:ss'Z'"),
                    job: env.JOB_NAME,
                    build: env.BUILD_NUMBER,
                    result: currentBuild.result,
                    duration: currentBuild.duration,
                    log: buildLog
                ]
                
                def logJson = groovy.json.JsonOutput.toJson(logEntry)
                
                bat """
                    curl -X POST "http://localhost:9200/jenkins-builds/_doc" ^
                        -H "Content-Type: application/json" ^
                        -d '${logJson}'
                """
            }
        }
    }
}

VALIDATION:
-----------
- ELK stack running
- Logs being collected
- Kibana dashboards created
- Can search and analyze logs

PRACTICE SCENARIO:
------------------
Set up complete ELK stack for Jenkins. Create dashboards for build
analysis, error tracking, and performance monitoring.

================================================================================
                    EXERCISE 5: BUILD METRICS AND ANALYTICS
================================================================================

OBJECTIVE: Track and analyze build metrics

METRICS TO TRACK:
-----------------
1. Build Performance:
   - Build duration
   - Queue time
   - Success rate
   - Failure rate

2. Resource Usage:
   - Executor utilization
   - Node availability
   - Workspace size
   - Artifact size

3. Quality Metrics:
   - Test pass rate
   - Code coverage
   - Static analysis results
   - Security scan results

4. Trend Analysis:
   - Build time trends
   - Failure trends
   - Resource trends
   - Quality trends

METRICS COLLECTION PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Collect Build Metrics') {
            steps {
                script {
                    def jenkins = Jenkins.instance
                    def job = jenkins.getItemByFullName(env.JOB_NAME)
                    
                    def builds = job.builds.limit(100)
                    
                    def metrics = [
                        totalBuilds: 0,
                        successfulBuilds: 0,
                        failedBuilds: 0,
                        totalDuration: 0,
                        avgDuration: 0,
                        minDuration: Long.MAX_VALUE,
                        maxDuration: 0
                    ]
                    
                    builds.each { build ->
                        metrics.totalBuilds++
                        
                        if (build.result == hudson.model.Result.SUCCESS) {
                            metrics.successfulBuilds++
                        } else if (build.result == hudson.model.Result.FAILURE) {
                            metrics.failedBuilds++
                        }
                        
                        def duration = build.duration
                        metrics.totalDuration += duration
                        metrics.minDuration = Math.min(metrics.minDuration, duration)
                        metrics.maxDuration = Math.max(metrics.maxDuration, duration)
                    }
                    
                    metrics.avgDuration = metrics.totalDuration / metrics.totalBuilds
                    metrics.successRate = (metrics.successfulBuilds / metrics.totalBuilds) * 100
                    
                    echo "Build Metrics for ${env.JOB_NAME}:"
                    echo "Total Builds: ${metrics.totalBuilds}"
                    echo "Success Rate: ${metrics.successRate}%"
                    echo "Average Duration: ${metrics.avgDuration}ms"
                    echo "Min Duration: ${metrics.minDuration}ms"
                    echo "Max Duration: ${metrics.maxDuration}ms"
                    
                    // Store metrics
                    writeJSON file: 'metrics.json', json: metrics
                    archiveArtifacts artifacts: 'metrics.json'
                }
            }
        }
        
        stage('Generate Report') {
            steps {
                script {
                    def metrics = readJSON file: 'metrics.json'
                    
                    def report = """
                    <html>
                    <head><title>Build Metrics Report</title></head>
                    <body>
                        <h1>Build Metrics: ${env.JOB_NAME}</h1>
                        <table border="1">
                            <tr><th>Metric</th><th>Value</th></tr>
                            <tr><td>Total Builds</td><td>${metrics.totalBuilds}</td></tr>
                            <tr><td>Success Rate</td><td>${metrics.successRate}%</td></tr>
                            <tr><td>Average Duration</td><td>${metrics.avgDuration}ms</td></tr>
                        </table>
                    </body>
                    </html>
                    """
                    
                    writeFile file: 'report.html', text: report
                    publishHTML([
                        reportDir: '.',
                        reportFiles: 'report.html',
                        reportName: 'Build Metrics Report'
                    ])
                }
            }
        }
    }
}

VALIDATION:
-----------
- Metrics collected correctly
- Reports generated
- Trends identified
- Data archived

PRACTICE SCENARIO:
------------------
Implement comprehensive build metrics collection. Create reports and
dashboards to track performance over time.

================================================================================
                    EXERCISE 6: SYSTEM RESOURCE MONITORING
================================================================================

OBJECTIVE: Monitor Jenkins system resources

RESOURCE MONITORING PIPELINE:

pipeline {
    agent any
    
    triggers {
        cron('*/5 * * * *') // Every 5 minutes
    }
    
    stages {
        stage('Monitor CPU') {
            steps {
                script {
                    def cpuUsage = bat(
                        script: 'wmic cpu get loadpercentage /value',
                        returnStdout: true
                    ).trim()
                    
                    echo "CPU Usage: ${cpuUsage}"
                    
                    if (cpuUsage.toInteger() > 80) {
                        echo "WARNING: High CPU usage!"
                    }
                }
            }
        }
        
        stage('Monitor Memory') {
            steps {
                script {
                    def runtime = Runtime.getRuntime()
                    def totalMemory = runtime.totalMemory()
                    def freeMemory = runtime.freeMemory()
                    def usedMemory = totalMemory - freeMemory
                    def maxMemory = runtime.maxMemory()
                    
                    def usagePercent = (usedMemory / maxMemory) * 100
                    
                    echo "Memory Usage: ${usagePercent}%"
                    echo "Used: ${usedMemory / 1024 / 1024} MB"
                    echo "Max: ${maxMemory / 1024 / 1024} MB"
                    
                    if (usagePercent > 80) {
                        echo "WARNING: High memory usage!"
                    }
                }
            }
        }
        
        stage('Monitor Disk') {
            steps {
                script {
                    def diskInfo = bat(
                        script: 'wmic logicaldisk get size,freespace,caption',
                        returnStdout: true
                    )
                    
                    echo "Disk Information:\n${diskInfo}"
                }
            }
        }
        
        stage('Monitor Build Queue') {
            steps {
                script {
                    def jenkins = Jenkins.instance
                    def queueLength = jenkins.queue.items.length
                    
                    echo "Build Queue Length: ${queueLength}"
                    
                    if (queueLength > 10) {
                        echo "WARNING: Long build queue!"
                    }
                }
            }
        }
        
        stage('Monitor Executors') {
            steps {
                script {
                    def jenkins = Jenkins.instance
                    def totalExecutors = 0
                    def busyExecutors = 0
                    
                    jenkins.computers.each { computer ->
                        computer.executors.each { executor ->
                            totalExecutors++
                            if (executor.isBusy()) {
                                busyExecutors++
                            }
                        }
                    }
                    
                    def utilization = (busyExecutors / totalExecutors) * 100
                    
                    echo "Executor Utilization: ${utilization}%"
                    echo "Busy: ${busyExecutors} / ${totalExecutors}"
                }
            }
        }
        
        stage('Store Metrics') {
            steps {
                script {
                    def metrics = [
                        timestamp: new Date().format("yyyy-MM-dd'T'HH:mm:ss'Z'"),
                        cpu: cpuUsage,
                        memory: usagePercent,
                        queue: queueLength,
                        executors: utilization
                    ]
                    
                    // Send to monitoring system
                    def metricsJson = groovy.json.JsonOutput.toJson(metrics)
                    
                    bat """
                        curl -X POST http://monitoring-server/metrics ^
                            -H "Content-Type: application/json" ^
                            -d '${metricsJson}'
                    """
                }
            }
        }
    }
}

VALIDATION:
-----------
- Resource monitoring working
- Metrics collected regularly
- Alerts triggered appropriately
- Data stored for analysis

PRACTICE SCENARIO:
------------------
Set up comprehensive resource monitoring with alerts for CPU, memory,
disk, queue, and executor utilization.

================================================================================
                    EXERCISE 7: ALERTING AND NOTIFICATIONS
================================================================================

OBJECTIVE: Implement alerting for monitoring events

ALERTING PIPELINE:

pipeline {
    agent any
    
    triggers {
        cron('*/10 * * * *') // Every 10 minutes
    }
    
    stages {
        stage('Check System Health') {
            steps {
                script {
                    def alerts = []
                    
                    // Check CPU
                    def cpuUsage = getCPUUsage()
                    if (cpuUsage > 80) {
                        alerts.add("High CPU usage: ${cpuUsage}%")
                    }
                    
                    // Check Memory
                    def memoryUsage = getMemoryUsage()
                    if (memoryUsage > 80) {
                        alerts.add("High memory usage: ${memoryUsage}%")
                    }
                    
                    // Check Disk
                    def diskUsage = getDiskUsage()
                    if (diskUsage > 90) {
                        alerts.add("Low disk space: ${diskUsage}% used")
                    }
                    
                    // Check Build Queue
                    def queueLength = getQueueLength()
                    if (queueLength > 20) {
                        alerts.add("Long build queue: ${queueLength} items")
                    }
                    
                    // Check Failed Builds
                    def recentFailures = getRecentFailures()
                    if (recentFailures > 5) {
                        alerts.add("Multiple build failures: ${recentFailures} in last hour")
                    }
                    
                    // Send Alerts
                    if (alerts.size() > 0) {
                        sendAlerts(alerts)
                    }
                }
            }
        }
    }
}

def getCPUUsage() {
    def usage = bat(
        script: 'wmic cpu get loadpercentage /value | findstr LoadPercentage',
        returnStdout: true
    ).trim().split('=')[1].toInteger()
    return usage
}

def getMemoryUsage() {
    def runtime = Runtime.getRuntime()
    def used = runtime.totalMemory() - runtime.freeMemory()
    def max = runtime.maxMemory()
    return (used / max) * 100
}

def sendAlerts(List alerts) {
    def severity = determineSeverity(alerts)
    def message = "Jenkins Health Alert (${severity}):\n\n" + alerts.join('\n')
    
    // Send email
    emailext(
        to: 'admin@example.com',
        subject: "Jenkins Alert: ${severity}",
        body: message
    )
    
    // Send Slack
    slackSend(
        channel: '#alerts',
        color: severity == 'CRITICAL' ? 'danger' : 'warning',
        message: message
    )
    
    // Send PagerDuty for critical
    if (severity == 'CRITICAL') {
        triggerPagerDuty(message)
    }
}

VALIDATION:
-----------
- Alerts configured correctly
- Notifications sent appropriately
- Severity levels working
- Escalation functioning

PRACTICE SCENARIO:
------------------
Implement multi-level alerting with different notification channels
based on severity. Test all alert conditions.

================================================================================
                    EXERCISE 8: PERFORMANCE ANALYSIS
================================================================================

OBJECTIVE: Analyze Jenkins performance and identify bottlenecks

PERFORMANCE ANALYSIS PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Analyze Build Performance') {
            steps {
                script {
                    def jenkins = Jenkins.instance
                    def slowJobs = []
                    
                    jenkins.allItems(hudson.model.Job).each { job ->
                        def recentBuilds = job.builds.limit(10)
                        def avgDuration = 0
                        def count = 0
                        
                        recentBuilds.each { build ->
                            if (build.duration > 0) {
                                avgDuration += build.duration
                                count++
                            }
                        }
                        
                        if (count > 0) {
                            avgDuration = avgDuration / count
                            
                            if (avgDuration > 600000) { // 10 minutes
                                slowJobs.add([
                                    name: job.fullName,
                                    avgDuration: avgDuration / 1000 / 60
                                ])
                            }
                        }
                    }
                    
                    echo "Slow Jobs (>10 minutes):"
                    slowJobs.each { job ->
                        echo "${job.name}: ${job.avgDuration} minutes"
                    }
                }
            }
        }
        
        stage('Analyze Resource Usage') {
            steps {
                script {
                    // Analyze executor utilization
                    def jenkins = Jenkins.instance
                    def computers = jenkins.computers
                    
                    computers.each { computer ->
                        def totalExecutors = computer.executors.size()
                        def busyExecutors = computer.executors.findAll { it.isBusy() }.size()
                        def utilization = (busyExecutors / totalExecutors) * 100
                        
                        echo "${computer.name}: ${utilization}% utilized"
                        
                        if (utilization < 20) {
                            echo "WARNING: Low utilization on ${computer.name}"
                        } else if (utilization > 90) {
                            echo "WARNING: High utilization on ${computer.name}"
                        }
                    }
                }
            }
        }
        
        stage('Analyze Plugin Performance') {
            steps {
                script {
                    // Check for problematic plugins
                    def jenkins = Jenkins.instance
                    def plugins = jenkins.pluginManager.plugins
                    
                    plugins.each { plugin ->
                        if (!plugin.isEnabled()) {
                            echo "Disabled plugin: ${plugin.shortName}"
                        }
                        if (plugin.hasUpdate()) {
                            echo "Update available: ${plugin.shortName}"
                        }
                    }
                }
            }
        }
        
        stage('Generate Performance Report') {
            steps {
                script {
                    def report = generatePerformanceReport()
                    writeFile file: 'performance-report.html', text: report
                    publishHTML([
                        reportDir: '.',
                        reportFiles: 'performance-report.html',
                        reportName: 'Performance Report'
                    ])
                }
            }
        }
    }
}

VALIDATION:
-----------
- Performance analyzed
- Bottlenecks identified
- Reports generated
- Recommendations provided

PRACTICE SCENARIO:
------------------
Conduct comprehensive performance analysis of your Jenkins instance.
Identify slow jobs, underutilized resources, and optimization opportunities.

================================================================================
                    EXERCISE 9: LOG ANALYSIS AND TROUBLESHOOTING
================================================================================

OBJECTIVE: Use logs to troubleshoot issues

LOG ANALYSIS PIPELINE:

pipeline {
    agent any
    
    parameters {
        choice(name: 'LOG_TYPE', choices: ['jenkins', 'build', 'security', 'plugin'])
        string(name: 'SEARCH_PATTERN', defaultValue: 'ERROR')
    }
    
    stages {
        stage('Analyze Logs') {
            steps {
                script {
                    def logFile = getLogFile(params.LOG_TYPE)
                    
                    echo "Analyzing ${logFile} for pattern: ${params.SEARCH_PATTERN}"
                    
                    def matches = bat(
                        script: "findstr /I \"${params.SEARCH_PATTERN}\" \"${logFile}\"",
                        returnStdout: true
                    )
                    
                    echo "Matches found:\n${matches}"
                    
                    // Count occurrences
                    def count = matches.split('\n').length
                    echo "Total matches: ${count}"
                    
                    // Extract error patterns
                    def errors = extractErrors(matches)
                    
                    // Generate report
                    generateLogReport(errors)
                }
            }
        }
        
        stage('Identify Common Issues') {
            steps {
                script {
                    def commonIssues = [
                        'OutOfMemoryError': 'Increase heap size',
                        'PermGen space': 'Increase PermGen size',
                        'Connection refused': 'Check network connectivity',
                        'Permission denied': 'Check file permissions',
                        'Plugin failed to load': 'Check plugin dependencies'
                    ]
                    
                    commonIssues.each { pattern, solution ->
                        def found = bat(
                            script: "findstr /I \"${pattern}\" \"${logFile}\"",
                            returnStatus: true
                        )
                        
                        if (found == 0) {
                            echo "Found: ${pattern}"
                            echo "Solution: ${solution}"
                        }
                    }
                }
            }
        }
    }
}

VALIDATION:
-----------
- Can analyze logs effectively
- Issues identified correctly
- Solutions provided
- Reports generated

PRACTICE SCENARIO:
------------------
Analyze Jenkins logs to identify and troubleshoot common issues.
Create a knowledge base of error patterns and solutions.

================================================================================
                    EXERCISE 10: MONITORING BEST PRACTICES
================================================================================

OBJECTIVE: Implement monitoring best practices

BEST PRACTICES CHECKLIST:
-------------------------

1. COMPREHENSIVE MONITORING:
   [ ] System resources (CPU, memory, disk)
   [ ] Build metrics (duration, success rate)
   [ ] Queue length and wait time
   [ ] Executor utilization
   [ ] Plugin health
   [ ] Security events
   [ ] Network connectivity

2. EFFECTIVE ALERTING:
   [ ] Define clear thresholds
   [ ] Avoid alert fatigue
   [ ] Implement escalation
   [ ] Test alert delivery
   [ ] Document response procedures

3. LOG MANAGEMENT:
   [ ] Centralized logging
   [ ] Log rotation
   [ ] Log retention policy
   [ ] Structured logging
   [ ] Log analysis tools

4. PERFORMANCE OPTIMIZATION:
   [ ] Regular performance reviews
   [ ] Identify bottlenecks
   [ ] Optimize slow jobs
   [ ] Right-size resources
   [ ] Update plugins regularly

5. DOCUMENTATION:
   [ ] Monitoring architecture
   [ ] Alert procedures
   [ ] Troubleshooting guides
   [ ] Performance baselines
   [ ] Contact information

IMPLEMENTATION PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Validate Monitoring Setup') {
            steps {
                script {
                    def checks = [
                        'Prometheus': checkPrometheus(),
                        'Grafana': checkGrafana(),
                        'ELK': checkELK(),
                        'Alerts': checkAlerts(),
                        'Backups': checkBackups()
                    ]
                    
                    checks.each { name, status ->
                        echo "${name}: ${status ? 'OK' : 'FAILED'}"
                    }
                }
            }
        }
    }
}

VALIDATION:
-----------
- Best practices documented
- Monitoring comprehensive
- Alerts configured correctly
- Documentation complete

PRACTICE SCENARIO:
------------------
Review your monitoring setup against best practices. Identify gaps
and implement improvements. Document the complete monitoring strategy.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Configure Jenkins logging
[ ] Use monitoring plugin
[ ] Integrate Prometheus and Grafana
[ ] Implement log aggregation with ELK
[ ] Track build metrics
[ ] Monitor system resources
[ ] Implement alerting
[ ] Analyze performance
[ ] Troubleshoot using logs
[ ] Follow monitoring best practices

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Monitoring Plugin: https://plugins.jenkins.io/monitoring/
- Prometheus Plugin: https://plugins.jenkins.io/prometheus/
- Jenkins Logging: https://www.jenkins.io/doc/book/system-administration/viewing-logs/

Tools:
- Prometheus: https://prometheus.io/
- Grafana: https://grafana.com/
- ELK Stack: https://www.elastic.co/elastic-stack

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
16-CI-CD-Best-Practices/README.txt

This will cover implementing CI/CD best practices for enterprise-grade
applications.

================================================================================
