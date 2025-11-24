================================================================================
                        13 - NOTIFICATIONS
================================================================================

OVERVIEW:
---------
This module covers implementing notifications for build status, deployments,
and alerts through various channels. Learn to keep teams informed about
CI/CD pipeline status using email, Slack, Microsoft Teams, and webhooks.

LEARNING OBJECTIVES:
--------------------
- Configure email notifications
- Integrate Slack notifications
- Set up Microsoft Teams alerts
- Implement webhook notifications
- Create custom notification templates
- Configure notification triggers
- Implement notification best practices
- Set up escalation procedures
- Monitor notification delivery
- Troubleshoot notification issues

PREREQUISITES:
--------------
- Completed Module 12: Kubernetes Integration
- SMTP server access (for email)
- Slack workspace (for Slack integration)
- Microsoft Teams (for Teams integration)
- Understanding of notification patterns

================================================================================
                    EXERCISE 1: EMAIL NOTIFICATIONS
================================================================================

OBJECTIVE: Configure email notifications for build status

STEPS:
------
1. Install Email Extension Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "Email Extension Plugin"
   - Install and restart

2. Configure SMTP Server:
   - Manage Jenkins > Configure System
   - Find "Extended E-mail Notification" section
   - SMTP server: smtp.gmail.com
   - SMTP Port: 587
   - Click "Advanced"
   - Use SMTP Authentication: Checked
   - Username: your-email@gmail.com
   - Password: app-specific-password
   - Use SSL: Checked
   - Default Recipients: team@example.com
   - Save

3. Test Email Configuration:
   - Click "Test configuration by sending test e-mail"
   - Enter test recipient
   - Click "Test configuration"
   - Check inbox for test email

4. Basic Email Pipeline:

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo 'Building application...'
            }
        }
    }
    
    post {
        success {
            emailext(
                subject: "SUCCESS: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                body: """
                    Build Successful!
                    
                    Job: ${env.JOB_NAME}
                    Build Number: ${env.BUILD_NUMBER}
                    Build URL: ${env.BUILD_URL}
                    
                    Check console output at ${env.BUILD_URL}console
                """,
                to: 'team@example.com'
            )
        }
        
        failure {
            emailext(
                subject: "FAILURE: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                body: """
                    Build Failed!
                    
                    Job: ${env.JOB_NAME}
                    Build Number: ${env.BUILD_NUMBER}
                    Build URL: ${env.BUILD_URL}
                    
                    Check console output at ${env.BUILD_URL}console
                """,
                to: 'team@example.com'
            )
        }
    }
}

5. Advanced Email with Attachments:

post {
    always {
        emailext(
            subject: "${currentBuild.result}: ${env.JOB_NAME} - #${env.BUILD_NUMBER}",
            body: '''${SCRIPT, template="groovy-html.template"}''',
            to: 'team@example.com',
            attachLog: true,
            attachmentsPattern: '**/target/*.jar'
        )
    }
}

VALIDATION:
-----------
- SMTP configured correctly
- Test email received
- Build notifications sent
- Attachments included

PRACTICE SCENARIO:
------------------
Configure email notifications for different build results with custom
templates. Include build logs and artifacts for failed builds.

================================================================================
                    EXERCISE 2: SLACK INTEGRATION
================================================================================

OBJECTIVE: Send build notifications to Slack

STEPS:
------
1. Install Slack Notification Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "Slack Notification Plugin"
   - Install and restart

2. Create Slack App:
   - Go to https://api.slack.com/apps
   - Click "Create New App"
   - Choose "From scratch"
   - App Name: Jenkins
   - Workspace: Select your workspace
   - Click "Create App"

3. Configure Slack App:
   - In app settings, go to "OAuth & Permissions"
   - Add Bot Token Scopes:
     * chat:write
     * chat:write.public
     * files:write
   - Click "Install to Workspace"
   - Copy Bot User OAuth Token

4. Configure Slack in Jenkins:
   - Manage Jenkins > Configure System
   - Find "Slack" section
   - Workspace: your-workspace-name
   - Credential: Add Secret text
     * Secret: Bot User OAuth Token
     * ID: slack-token
   - Default channel: #jenkins
   - Test Connection
   - Save

5. Basic Slack Pipeline:

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo 'Building application...'
            }
        }
    }
    
    post {
        success {
            slackSend(
                channel: '#jenkins',
                color: 'good',
                message: "SUCCESS: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}\n${env.BUILD_URL}"
            )
        }
        
        failure {
            slackSend(
                channel: '#jenkins',
                color: 'danger',
                message: "FAILURE: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}\n${env.BUILD_URL}"
            )
        }
    }
}

6. Advanced Slack Notifications:

def notifySlack(String buildStatus) {
    def color = buildStatus == 'SUCCESS' ? 'good' : 'danger'
    def emoji = buildStatus == 'SUCCESS' ? ':white_check_mark:' : ':x:'
    
    slackSend(
        channel: '#jenkins',
        color: color,
        message: """
            ${emoji} *${buildStatus}*: ${env.JOB_NAME}
            *Build*: #${env.BUILD_NUMBER}
            *Duration*: ${currentBuild.durationString}
            *URL*: ${env.BUILD_URL}
        """
    )
}

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                slackSend(channel: '#jenkins', message: "Starting build: ${env.JOB_NAME} #${env.BUILD_NUMBER}")
                echo 'Building...'
            }
        }
    }
    
    post {
        success {
            script {
                notifySlack('SUCCESS')
            }
        }
        failure {
            script {
                notifySlack('FAILURE')
            }
        }
    }
}

7. Slack with Blocks:

slackSend(
    channel: '#jenkins',
    blocks: [
        [
            type: "header",
            text: [
                type: "plain_text",
                text: "Build Notification"
            ]
        ],
        [
            type: "section",
            fields: [
                [type: "mrkdwn", text: "*Job:*\n${env.JOB_NAME}"],
                [type: "mrkdwn", text: "*Build:*\n#${env.BUILD_NUMBER}"],
                [type: "mrkdwn", text: "*Status:*\n${currentBuild.result}"],
                [type: "mrkdwn", text: "*Duration:*\n${currentBuild.durationString}"]
            ]
        ],
        [
            type: "actions",
            elements: [
                [
                    type: "button",
                    text: [type: "plain_text", text: "View Build"],
                    url: env.BUILD_URL
                ]
            ]
        ]
    ]
)

VALIDATION:
-----------
- Slack app configured
- Notifications sent to channel
- Colors and formatting correct
- Links work properly

PRACTICE SCENARIO:
------------------
Create rich Slack notifications with build details, test results, and
deployment status. Include interactive buttons for common actions.

================================================================================
                    EXERCISE 3: MICROSOFT TEAMS INTEGRATION
================================================================================

OBJECTIVE: Send notifications to Microsoft Teams

STEPS:
------
1. Install Office 365 Connector Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "Office 365 Connector"
   - Install and restart

2. Create Teams Webhook:
   - Open Microsoft Teams
   - Go to desired channel
   - Click "..." > Connectors
   - Search for "Incoming Webhook"
   - Click "Configure"
   - Name: Jenkins
   - Upload icon (optional)
   - Click "Create"
   - Copy webhook URL

3. Add Webhook to Jenkins:
   - Manage Jenkins > Manage Credentials
   - Add Credentials
   - Kind: Secret text
   - Secret: Webhook URL
   - ID: teams-webhook
   - Save

4. Teams Notification Pipeline:

pipeline {
    agent any
    
    environment {
        TEAMS_WEBHOOK = credentials('teams-webhook')
    }
    
    stages {
        stage('Build') {
            steps {
                echo 'Building application...'
            }
        }
    }
    
    post {
        success {
            office365ConnectorSend(
                webhookUrl: "${TEAMS_WEBHOOK}",
                message: "Build Successful",
                status: "Success",
                color: "00FF00"
            )
        }
        
        failure {
            office365ConnectorSend(
                webhookUrl: "${TEAMS_WEBHOOK}",
                message: "Build Failed",
                status: "Failure",
                color: "FF0000"
            )
        }
    }
}

5. Advanced Teams Card:

def sendTeamsNotification(String status, String color) {
    def message = """
    {
        "@type": "MessageCard",
        "@context": "https://schema.org/extensions",
        "summary": "Jenkins Build Notification",
        "themeColor": "${color}",
        "title": "Build ${status}",
        "sections": [
            {
                "activityTitle": "${env.JOB_NAME}",
                "activitySubtitle": "Build #${env.BUILD_NUMBER}",
                "facts": [
                    {
                        "name": "Status:",
                        "value": "${status}"
                    },
                    {
                        "name": "Duration:",
                        "value": "${currentBuild.durationString}"
                    },
                    {
                        "name": "Started by:",
                        "value": "${currentBuild.getBuildCauses()[0].userName}"
                    }
                ]
            }
        ],
        "potentialAction": [
            {
                "@type": "OpenUri",
                "name": "View Build",
                "targets": [
                    {
                        "os": "default",
                        "uri": "${env.BUILD_URL}"
                    }
                ]
            }
        ]
    }
    """
    
    bat "curl -H \"Content-Type: application/json\" -d '${message}' ${TEAMS_WEBHOOK}"
}

VALIDATION:
-----------
- Teams webhook configured
- Notifications appear in channel
- Cards formatted correctly
- Action buttons work

PRACTICE SCENARIO:
------------------
Create comprehensive Teams notifications with deployment information,
test results, and quick action buttons.

================================================================================
                    EXERCISE 4: WEBHOOK NOTIFICATIONS
================================================================================

OBJECTIVE: Implement custom webhook notifications

GENERIC WEBHOOK PIPELINE:

pipeline {
    agent any
    
    environment {
        WEBHOOK_URL = 'https://your-webhook-endpoint.com/notify'
    }
    
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }
    }
    
    post {
        always {
            script {
                def payload = [
                    job: env.JOB_NAME,
                    build: env.BUILD_NUMBER,
                    status: currentBuild.result,
                    url: env.BUILD_URL,
                    duration: currentBuild.duration,
                    timestamp: new Date().format("yyyy-MM-dd'T'HH:mm:ss'Z'")
                ]
                
                def payloadJson = groovy.json.JsonOutput.toJson(payload)
                
                bat """
                    curl -X POST ${WEBHOOK_URL} \
                        -H "Content-Type: application/json" \
                        -d '${payloadJson}'
                """
            }
        }
    }
}

WEBHOOK WITH AUTHENTICATION:

def sendWebhook(String url, String token, Map data) {
    def payload = groovy.json.JsonOutput.toJson(data)
    
    bat """
        curl -X POST ${url} \
            -H "Content-Type: application/json" \
            -H "Authorization: Bearer ${token}" \
            -d '${payload}'
    """
}

pipeline {
    agent any
    
    environment {
        WEBHOOK_URL = 'https://api.example.com/webhooks/jenkins'
        WEBHOOK_TOKEN = credentials('webhook-token')
    }
    
    post {
        always {
            script {
                def data = [
                    event: 'build_complete',
                    job: env.JOB_NAME,
                    build: env.BUILD_NUMBER,
                    status: currentBuild.result,
                    url: env.BUILD_URL
                ]
                
                sendWebhook(env.WEBHOOK_URL, env.WEBHOOK_TOKEN, data)
            }
        }
    }
}

VALIDATION:
-----------
- Webhooks send successfully
- Payload format correct
- Authentication works
- Endpoint receives data

PRACTICE SCENARIO:
------------------
Implement webhooks to integrate with custom monitoring systems, ticketing
systems, or deployment platforms.

================================================================================
                    EXERCISE 5: NOTIFICATION TEMPLATES
================================================================================

OBJECTIVE: Create custom notification templates

EMAIL TEMPLATE (groovy-html.template):

<!DOCTYPE html>
<html>
<head>
    <style>
        body { font-family: Arial, sans-serif; }
        .header { background-color: ${BUILD_STATUS == 'SUCCESS' ? '#4CAF50' : '#f44336'}; color: white; padding: 20px; }
        .content { padding: 20px; }
        .footer { background-color: #f1f1f1; padding: 10px; text-align: center; }
    </style>
</head>
<body>
    <div class="header">
        <h1>Build ${BUILD_STATUS}</h1>
    </div>
    <div class="content">
        <h2>Build Information</h2>
        <p><strong>Job:</strong> ${JOB_NAME}</p>
        <p><strong>Build Number:</strong> ${BUILD_NUMBER}</p>
        <p><strong>Duration:</strong> ${BUILD_DURATION}</p>
        <p><strong>Started by:</strong> ${BUILD_USER}</p>
        
        <h2>Changes</h2>
        <ul>
            <% BUILD_CHANGES.each { change -> %>
                <li>${change.author}: ${change.msg}</li>
            <% } %>
        </ul>
        
        <p><a href="${BUILD_URL}">View Build</a></p>
    </div>
    <div class="footer">
        <p>Jenkins Automated Build System</p>
    </div>
</body>
</html>

SLACK TEMPLATE FUNCTION:

def slackNotification(Map config) {
    def color = config.status == 'SUCCESS' ? 'good' : 'danger'
    def emoji = config.status == 'SUCCESS' ? ':white_check_mark:' : ':x:'
    
    def message = """
        ${emoji} *${config.status}*: ${config.job}
        *Build*: #${config.build}
        *Duration*: ${config.duration}
        *Branch*: ${config.branch}
        *Commit*: ${config.commit}
        *Author*: ${config.author}
        *URL*: ${config.url}
    """
    
    if (config.tests) {
        message += """
        
        *Tests*:
        - Total: ${config.tests.total}
        - Passed: ${config.tests.passed}
        - Failed: ${config.tests.failed}
        """
    }
    
    slackSend(
        channel: config.channel,
        color: color,
        message: message
    )
}

// Usage
slackNotification([
    status: currentBuild.result,
    job: env.JOB_NAME,
    build: env.BUILD_NUMBER,
    duration: currentBuild.durationString,
    branch: env.BRANCH_NAME,
    commit: env.GIT_COMMIT,
    author: env.GIT_AUTHOR,
    url: env.BUILD_URL,
    channel: '#jenkins',
    tests: [
        total: 100,
        passed: 95,
        failed: 5
    ]
])

VALIDATION:
-----------
- Templates render correctly
- Variables populated
- Formatting preserved
- Reusable across pipelines

PRACTICE SCENARIO:
------------------
Create a library of notification templates for different scenarios:
build, test, deployment, security scan results.

================================================================================
                    EXERCISE 6: CONDITIONAL NOTIFICATIONS
================================================================================

OBJECTIVE: Send notifications based on conditions

CONDITIONAL NOTIFICATION PIPELINE:

pipeline {
    agent any
    
    parameters {
        booleanParam(name: 'NOTIFY_ON_SUCCESS', defaultValue: false)
        booleanParam(name: 'NOTIFY_ON_FAILURE', defaultValue: true)
        choice(name: 'NOTIFICATION_CHANNEL', choices: ['email', 'slack', 'teams', 'all'])
    }
    
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }
    }
    
    post {
        success {
            script {
                if (params.NOTIFY_ON_SUCCESS) {
                    sendNotification('SUCCESS')
                }
            }
        }
        
        failure {
            script {
                if (params.NOTIFY_ON_FAILURE) {
                    sendNotification('FAILURE')
                }
            }
        }
    }
}

def sendNotification(String status) {
    switch(params.NOTIFICATION_CHANNEL) {
        case 'email':
            sendEmail(status)
            break
        case 'slack':
            sendSlack(status)
            break
        case 'teams':
            sendTeams(status)
            break
        case 'all':
            sendEmail(status)
            sendSlack(status)
            sendTeams(status)
            break
    }
}

BRANCH-SPECIFIC NOTIFICATIONS:

post {
    always {
        script {
            if (env.BRANCH_NAME == 'main' || env.BRANCH_NAME == 'master') {
                // Always notify for main branch
                slackSend(channel: '#production', message: "Production build: ${currentBuild.result}")
            } else if (env.BRANCH_NAME.startsWith('release/')) {
                // Notify for release branches
                slackSend(channel: '#releases', message: "Release build: ${currentBuild.result}")
            } else if (currentBuild.result == 'FAILURE') {
                // Only notify failures for feature branches
                slackSend(channel: '#dev', message: "Feature build failed: ${env.BRANCH_NAME}")
            }
        }
    }
}

TIME-BASED NOTIFICATIONS:

post {
    failure {
        script {
            def hour = new Date().format('HH').toInteger()
            
            if (hour >= 9 && hour < 18) {
                // Business hours: Send to Slack
                slackSend(channel: '#jenkins', message: "Build failed: ${env.JOB_NAME}")
            } else {
                // After hours: Send email to on-call
                emailext(to: 'oncall@example.com', subject: "URGENT: Build failed")
            }
        }
    }
}

VALIDATION:
-----------
- Conditions evaluated correctly
- Notifications sent appropriately
- Parameters work as expected
- Logic documented

PRACTICE SCENARIO:
------------------
Implement a notification strategy that considers branch, time of day,
build result, and user preferences.

================================================================================
                    EXERCISE 7: NOTIFICATION BEST PRACTICES
================================================================================

OBJECTIVE: Implement notification best practices

BEST PRACTICES CHECKLIST:
--------------------------

1. AVOID NOTIFICATION FATIGUE:
   - Don't notify on every build
   - Notify on state changes (success after failure)
   - Group related notifications
   - Use appropriate channels

2. PROVIDE CONTEXT:
   - Include job name and build number
   - Add direct links to builds
   - Include relevant metrics
   - Show what changed

3. ACTIONABLE INFORMATION:
   - Clear indication of what failed
   - Links to logs and artifacts
   - Suggested next steps
   - Contact information

4. APPROPRIATE URGENCY:
   - Critical: Production failures
   - High: Main branch failures
   - Medium: Feature branch failures
   - Low: Successful builds

5. CHANNEL SELECTION:
   - Email: Detailed reports, summaries
   - Slack/Teams: Real-time updates
   - SMS/PagerDuty: Critical alerts
   - Webhooks: System integrations

SMART NOTIFICATION PIPELINE:

def shouldNotify(String status) {
    // Only notify on state change or failures
    def previousBuild = currentBuild.previousBuild
    
    if (status == 'FAILURE') {
        return true // Always notify failures
    }
    
    if (status == 'SUCCESS' && previousBuild?.result == 'FAILURE') {
        return true // Notify when build is fixed
    }
    
    if (env.BRANCH_NAME == 'main') {
        return true // Always notify for main branch
    }
    
    return false
}

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }
    }
    
    post {
        always {
            script {
                if (shouldNotify(currentBuild.result)) {
                    def message = buildNotificationMessage()
                    sendNotification(message)
                }
            }
        }
    }
}

def buildNotificationMessage() {
    def status = currentBuild.result
    def previousStatus = currentBuild.previousBuild?.result
    
    def title = ""
    if (status == 'SUCCESS' && previousStatus == 'FAILURE') {
        title = "Build Fixed!"
    } else if (status == 'FAILURE') {
        title = "Build Failed!"
    } else {
        title = "Build ${status}"
    }
    
    return """
        ${title}
        
        Job: ${env.JOB_NAME}
        Build: #${env.BUILD_NUMBER}
        Branch: ${env.BRANCH_NAME}
        Duration: ${currentBuild.durationString}
        
        ${env.BUILD_URL}
    """
}

VALIDATION:
-----------
- Notification fatigue reduced
- Messages provide context
- Information actionable
- Best practices documented

PRACTICE SCENARIO:
------------------
Review your current notification strategy. Identify areas of notification
fatigue and implement improvements based on best practices.

================================================================================
                    EXERCISE 8: ESCALATION PROCEDURES
================================================================================

OBJECTIVE: Implement notification escalation

ESCALATION PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }
    }
    
    post {
        failure {
            script {
                def failureCount = getConsecutiveFailures()
                
                if (failureCount == 1) {
                    // First failure: Notify team channel
                    slackSend(
                        channel: '#dev',
                        message: "Build failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
                    )
                } else if (failureCount == 3) {
                    // Third failure: Notify team leads
                    emailext(
                        to: 'leads@example.com',
                        subject: "ATTENTION: Multiple build failures",
                        body: "Build has failed 3 times consecutively"
                    )
                } else if (failureCount >= 5) {
                    // Fifth failure: Page on-call
                    triggerPagerDuty()
                }
            }
        }
    }
}

def getConsecutiveFailures() {
    def count = 0
    def build = currentBuild
    
    while (build != null && build.result == 'FAILURE') {
        count++
        build = build.previousBuild
    }
    
    return count
}

def triggerPagerDuty() {
    def payload = [
        routing_key: env.PAGERDUTY_KEY,
        event_action: 'trigger',
        payload: [
            summary: "Jenkins build failing repeatedly: ${env.JOB_NAME}",
            severity: 'critical',
            source: 'jenkins',
            custom_details: [
                build_number: env.BUILD_NUMBER,
                build_url: env.BUILD_URL
            ]
        ]
    ]
    
    def payloadJson = groovy.json.JsonOutput.toJson(payload)
    
    bat """
        curl -X POST https://events.pagerduty.com/v2/enqueue \
            -H "Content-Type: application/json" \
            -d '${payloadJson}'
    """
}

TIME-BASED ESCALATION:

post {
    failure {
        script {
            def failureTime = System.currentTimeMillis()
            def lastNotification = env.LAST_NOTIFICATION_TIME?.toLong() ?: 0
            def timeSinceLastNotification = failureTime - lastNotification
            
            if (timeSinceLastNotification > 3600000) { // 1 hour
                // Escalate if still failing after 1 hour
                emailext(
                    to: 'management@example.com',
                    subject: "ESCALATION: Build still failing",
                    body: "Build has been failing for over 1 hour"
                )
                
                env.LAST_NOTIFICATION_TIME = failureTime.toString()
            }
        }
    }
}

VALIDATION:
-----------
- Escalation triggers correctly
- Different levels notify appropriate people
- Timing works as expected
- Procedures documented

PRACTICE SCENARIO:
------------------
Design a complete escalation strategy for your organization including
notification levels, timing, and responsible parties.

================================================================================
                    EXERCISE 9: MONITORING NOTIFICATION DELIVERY
================================================================================

OBJECTIVE: Monitor and validate notification delivery

MONITORING PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Send Notifications') {
            steps {
                script {
                    def notifications = [
                        [type: 'email', status: sendEmailNotification()],
                        [type: 'slack', status: sendSlackNotification()],
                        [type: 'teams', status: sendTeamsNotification()]
                    ]
                    
                    notifications.each { notification ->
                        if (!notification.status) {
                            echo "WARNING: ${notification.type} notification failed"
                            // Log to monitoring system
                            logNotificationFailure(notification.type)
                        }
                    }
                }
            }
        }
    }
}

def sendEmailNotification() {
    try {
        emailext(
            to: 'team@example.com',
            subject: "Test notification",
            body: "This is a test"
        )
        return true
    } catch (Exception e) {
        echo "Email notification failed: ${e.message}"
        return false
    }
}

NOTIFICATION HEALTH CHECK:

pipeline {
    triggers {
        cron('H */4 * * *') // Every 4 hours
    }
    
    agent any
    
    stages {
        stage('Test Email') {
            steps {
                script {
                    try {
                        emailext(
                            to: 'monitoring@example.com',
                            subject: "Jenkins notification health check",
                            body: "Email notifications working"
                        )
                        echo "Email: OK"
                    } catch (Exception e) {
                        error "Email notifications failing: ${e.message}"
                    }
                }
            }
        }
        
        stage('Test Slack') {
            steps {
                script {
                    try {
                        slackSend(
                            channel: '#monitoring',
                            message: "Health check: Slack notifications working"
                        )
                        echo "Slack: OK"
                    } catch (Exception e) {
                        error "Slack notifications failing: ${e.message}"
                    }
                }
            }
        }
    }
    
    post {
        failure {
            // Fallback notification method
            bat 'echo "Notification system failure" | mail -s "ALERT" admin@example.com'
        }
    }
}

VALIDATION:
-----------
- Delivery monitoring works
- Failures detected
- Fallback mechanisms in place
- Health checks running

PRACTICE SCENARIO:
------------------
Implement comprehensive monitoring for all notification channels. Set up
alerts for notification failures and fallback mechanisms.

================================================================================
                    EXERCISE 10: TROUBLESHOOTING NOTIFICATIONS
================================================================================

OBJECTIVE: Diagnose and fix notification issues

COMMON ISSUES AND SOLUTIONS:
-----------------------------

ISSUE 1: Emails Not Sending
----------------------------
Diagnosis:
- Check SMTP configuration
- Verify credentials
- Check firewall rules
- Review Jenkins logs

Solutions:
- Test SMTP connection
- Update credentials
- Configure firewall
- Check spam filters

ISSUE 2: Slack Messages Not Appearing
--------------------------------------
Diagnosis:
- Verify webhook URL
- Check bot permissions
- Review Slack app configuration
- Check channel settings

Solutions:
- Regenerate webhook
- Update bot scopes
- Reinstall Slack app
- Verify channel access

ISSUE 3: Notifications Delayed
-------------------------------
Diagnosis:
- Check Jenkins queue
- Review system resources
- Check network latency
- Review plugin logs

Solutions:
- Increase executors
- Add more resources
- Optimize network
- Update plugins

TROUBLESHOOTING PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Test All Notifications') {
            steps {
                script {
                    echo "Testing email..."
                    testEmail()
                    
                    echo "Testing Slack..."
                    testSlack()
                    
                    echo "Testing Teams..."
                    testTeams()
                    
                    echo "Testing webhooks..."
                    testWebhook()
                }
            }
        }
    }
}

def testEmail() {
    try {
        emailext(
            to: 'test@example.com',
            subject: "Test",
            body: "Test email from Jenkins"
        )
        echo "Email: SUCCESS"
    } catch (Exception e) {
        echo "Email: FAILED - ${e.message}"
    }
}

def testSlack() {
    try {
        slackSend(
            channel: '#test',
            message: "Test message from Jenkins"
        )
        echo "Slack: SUCCESS"
    } catch (Exception e) {
        echo "Slack: FAILED - ${e.message}"
    }
}

VALIDATION:
-----------
- Can diagnose issues
- Know troubleshooting steps
- Can fix common problems
- Documentation created

PRACTICE SCENARIO:
------------------
Create a troubleshooting guide for notification issues. Include diagnostic
steps, common problems, and solutions.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Configure email notifications
[ ] Integrate Slack notifications
[ ] Set up Microsoft Teams alerts
[ ] Implement webhook notifications
[ ] Create custom notification templates
[ ] Configure conditional notifications
[ ] Implement notification best practices
[ ] Set up escalation procedures
[ ] Monitor notification delivery
[ ] Troubleshoot notification issues

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Email Extension: https://plugins.jenkins.io/email-ext/
- Slack Plugin: https://plugins.jenkins.io/slack/
- Office 365 Connector: https://plugins.jenkins.io/Office-365-Connector/

Integration Guides:
- Slack API: https://api.slack.com/
- Teams Webhooks: https://docs.microsoft.com/microsoftteams/platform/webhooks-and-connectors/
- PagerDuty: https://developer.pagerduty.com/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
14-Backup-Restore/README.txt

This will cover implementing backup and disaster recovery strategies for
Jenkins.

================================================================================
