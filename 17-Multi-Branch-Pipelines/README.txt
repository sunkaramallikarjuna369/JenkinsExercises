================================================================================
                        17 - MULTI-BRANCH PIPELINES
================================================================================

OVERVIEW:
---------
This module covers implementing multi-branch pipelines for managing multiple
branches and pull requests automatically. Learn to create dynamic pipelines
that adapt to your branching strategy and automate PR validation.

LEARNING OBJECTIVES:
--------------------
- Understand multi-branch pipeline concepts
- Create multi-branch pipeline jobs
- Configure branch discovery
- Implement PR validation
- Use branch-specific configurations
- Implement branch protection
- Manage pipeline libraries
- Configure webhooks for automation
- Implement branch strategies
- Optimize multi-branch performance

PREREQUISITES:
--------------
- Completed Module 16: CI/CD Best Practices
- Understanding of Git branching strategies
- GitHub/GitLab/Bitbucket account
- Jenkins with appropriate plugins installed

================================================================================
                    EXERCISE 1: MULTI-BRANCH PIPELINE BASICS
================================================================================

OBJECTIVE: Understand and create multi-branch pipelines

MULTI-BRANCH PIPELINE CONCEPTS:
--------------------------------
1. AUTOMATIC BRANCH DISCOVERY:
   - Scans repository for branches
   - Creates pipeline for each branch
   - Automatically detects new branches
   - Removes pipelines for deleted branches

2. JENKINSFILE REQUIREMENT:
   - Each branch must have Jenkinsfile
   - Pipeline configuration in source control
   - Branch-specific pipeline logic
   - Version controlled with code

3. BRANCH INDEXING:
   - Periodic scanning
   - Webhook-triggered scanning
   - Manual scanning
   - Configurable scan frequency

4. PULL REQUEST SUPPORT:
   - Automatic PR validation
   - Build on PR creation/update
   - Status reporting to SCM
   - Merge validation

STEPS TO CREATE:
----------------
1. Install Required Plugins:
   - Manage Jenkins > Manage Plugins
   - Install:
     * GitHub Branch Source Plugin
     * GitLab Branch Source Plugin
     * Bitbucket Branch Source Plugin
     * Pipeline: Multibranch Plugin

2. Create Multi-Branch Pipeline:
   - New Item
   - Enter name: my-multibranch-pipeline
   - Select: Multibranch Pipeline
   - Click OK

3. Configure Branch Sources:
   - Add source: GitHub
   - Repository URL: https://github.com/user/repo
   - Credentials: Select GitHub credentials
   - Behaviors:
     * Discover branches
     * Discover pull requests from origin
     * Discover pull requests from forks

4. Build Configuration:
   - Script Path: Jenkinsfile
   - Scan Multibranch Pipeline Triggers:
     * Periodically if not otherwise run: 1 hour
     * Scan by webhook

5. Create Jenkinsfile in Repository:

// Jenkinsfile
pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo "Building branch: ${env.BRANCH_NAME}"
                sh './build.sh'
            }
        }
        
        stage('Test') {
            steps {
                sh './test.sh'
            }
        }
        
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                echo 'Deploying to production'
                sh './deploy.sh'
            }
        }
    }
}

6. Scan Repository:
   - Click "Scan Multibranch Pipeline Now"
   - View discovered branches
   - Check created pipeline jobs

VALIDATION:
-----------
- Multi-branch pipeline created
- Branches discovered automatically
- Jenkinsfile executed for each branch
- New branches detected

PRACTICE SCENARIO:
------------------
Create a multi-branch pipeline for a repository with multiple branches.
Configure automatic discovery and verify pipelines created for each branch.

================================================================================
                    EXERCISE 2: BRANCH-SPECIFIC CONFIGURATION
================================================================================

OBJECTIVE: Implement branch-specific pipeline logic

BRANCH-SPECIFIC JENKINSFILE:

pipeline {
    agent any
    
    environment {
        // Branch-specific environment
        DEPLOY_ENV = getBranchEnvironment()
        BUILD_TYPE = getBuildType()
    }
    
    stages {
        stage('Initialize') {
            steps {
                script {
                    echo "Branch: ${env.BRANCH_NAME}"
                    echo "Environment: ${env.DEPLOY_ENV}"
                    echo "Build Type: ${env.BUILD_TYPE}"
                }
            }
        }
        
        stage('Build') {
            steps {
                script {
                    if (env.BUILD_TYPE == 'debug') {
                        sh './build.sh --debug'
                    } else {
                        sh './build.sh --release'
                    }
                }
            }
        }
        
        stage('Test') {
            steps {
                script {
                    // Run different tests based on branch
                    if (env.BRANCH_NAME == 'main') {
                        sh './test.sh --full'
                    } else if (env.BRANCH_NAME.startsWith('release/')) {
                        sh './test.sh --regression'
                    } else {
                        sh './test.sh --unit'
                    }
                }
            }
        }
        
        stage('Deploy') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                    branch pattern: 'release/.*', comparator: 'REGEXP'
                }
            }
            steps {
                script {
                    deploy(env.DEPLOY_ENV)
                }
            }
        }
        
        stage('Notify') {
            steps {
                script {
                    def channel = getNotificationChannel()
                    slackSend(
                        channel: channel,
                        message: "Build ${currentBuild.result}: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
                    )
                }
            }
        }
    }
}

def getBranchEnvironment() {
    switch(env.BRANCH_NAME) {
        case 'main':
            return 'production'
        case 'develop':
            return 'development'
        case ~/release\/.*/:
            return 'staging'
        default:
            return 'dev'
    }
}

def getBuildType() {
    if (env.BRANCH_NAME == 'main' || env.BRANCH_NAME.startsWith('release/')) {
        return 'release'
    }
    return 'debug'
}

def getNotificationChannel() {
    if (env.BRANCH_NAME == 'main') {
        return '#production'
    } else if (env.BRANCH_NAME == 'develop') {
        return '#development'
    }
    return '#dev'
}

BRANCH PATTERNS:
----------------
1. EXACT MATCH:
   when { branch 'main' }

2. PATTERN MATCH:
   when { branch pattern: 'release/.*', comparator: 'REGEXP' }

3. MULTIPLE BRANCHES:
   when {
       anyOf {
           branch 'main'
           branch 'develop'
       }
   }

4. EXCLUDE BRANCHES:
   when {
       not { branch 'main' }
   }

VALIDATION:
-----------
- Branch-specific logic works
- Different environments configured
- Appropriate tests run
- Notifications sent correctly

PRACTICE SCENARIO:
------------------
Implement branch-specific configuration for main, develop, release, and
feature branches with different build types, tests, and deployments.

================================================================================
                    EXERCISE 3: PULL REQUEST VALIDATION
================================================================================

OBJECTIVE: Implement automated PR validation

PR VALIDATION JENKINSFILE:

pipeline {
    agent any
    
    stages {
        stage('PR Validation') {
            when {
                changeRequest()
            }
            steps {
                script {
                    echo "Validating PR #${env.CHANGE_ID}"
                    echo "PR Title: ${env.CHANGE_TITLE}"
                    echo "PR Author: ${env.CHANGE_AUTHOR}"
                    echo "Target Branch: ${env.CHANGE_TARGET}"
                }
            }
        }
        
        stage('Build') {
            steps {
                sh './build.sh'
            }
        }
        
        stage('Unit Tests') {
            steps {
                sh './test.sh --unit'
            }
        }
        
        stage('Integration Tests') {
            when {
                changeRequest target: 'main'
            }
            steps {
                sh './test.sh --integration'
            }
        }
        
        stage('Code Quality') {
            when {
                changeRequest()
            }
            steps {
                script {
                    // Run SonarQube analysis
                    sh 'mvn sonar:sonar'
                    
                    // Check quality gate
                    def qg = waitForQualityGate()
                    if (qg.status != 'OK') {
                        error "Quality gate failed: ${qg.status}"
                    }
                }
            }
        }
        
        stage('Security Scan') {
            when {
                changeRequest()
            }
            steps {
                sh 'npm audit'
                sh 'snyk test'
            }
        }
        
        stage('PR Comment') {
            when {
                changeRequest()
            }
            steps {
                script {
                    def comment = """
                    ## Build Results
                    
                    ✅ Build: SUCCESS
                    ✅ Tests: PASSED
                    ✅ Quality Gate: PASSED
                    ✅ Security Scan: PASSED
                    
                    Build URL: ${env.BUILD_URL}
                    """
                    
                    // Post comment to PR
                    postPRComment(comment)
                }
            }
        }
    }
    
    post {
        success {
            script {
                if (env.CHANGE_ID) {
                    // Update PR status
                    setBuildStatus('SUCCESS', 'All checks passed')
                }
            }
        }
        
        failure {
            script {
                if (env.CHANGE_ID) {
                    setBuildStatus('FAILURE', 'Some checks failed')
                    
                    def comment = """
                    ## Build Failed
                    
                    ❌ Build failed. Please check the logs.
                    
                    Build URL: ${env.BUILD_URL}console
                    """
                    
                    postPRComment(comment)
                }
            }
        }
    }
}

def postPRComment(String comment) {
    // GitHub
    sh """
        curl -X POST \
            -H "Authorization: token ${env.GITHUB_TOKEN}" \
            -H "Content-Type: application/json" \
            -d '{"body": "${comment}"}' \
            https://api.github.com/repos/${env.CHANGE_FORK}/${env.CHANGE_ID}/comments
    """
}

def setBuildStatus(String state, String description) {
    // Update commit status
    sh """
        curl -X POST \
            -H "Authorization: token ${env.GITHUB_TOKEN}" \
            -H "Content-Type: application/json" \
            -d '{"state": "${state}", "description": "${description}", "context": "jenkins"}' \
            https://api.github.com/repos/${env.CHANGE_FORK}/statuses/${env.GIT_COMMIT}
    """
}

PR ENVIRONMENT VARIABLES:
-------------------------
- CHANGE_ID: PR number
- CHANGE_URL: PR URL
- CHANGE_TITLE: PR title
- CHANGE_AUTHOR: PR author
- CHANGE_TARGET: Target branch
- CHANGE_BRANCH: Source branch
- CHANGE_FORK: Fork repository

VALIDATION:
-----------
- PR validation runs automatically
- Status reported to SCM
- Comments posted to PR
- Quality gates enforced

PRACTICE SCENARIO:
------------------
Implement comprehensive PR validation including build, tests, quality
checks, and security scans. Configure status reporting and comments.

================================================================================
                    EXERCISE 4: WEBHOOK CONFIGURATION
================================================================================

OBJECTIVE: Configure webhooks for automatic triggering

GITHUB WEBHOOK SETUP:
---------------------
1. Configure Jenkins:
   - Manage Jenkins > Configure System
   - GitHub section
   - Add GitHub Server
   - API URL: https://api.github.com
   - Credentials: GitHub token
   - Manage hooks: Checked

2. Create GitHub Webhook:
   - Go to repository settings
   - Webhooks > Add webhook
   - Payload URL: http://jenkins-url/github-webhook/
   - Content type: application/json
   - Events:
     * Push events
     * Pull request events
     * Branch or tag creation
     * Branch or tag deletion
   - Active: Checked
   - Add webhook

3. Configure Multi-Branch Pipeline:
   - Scan Multibranch Pipeline Triggers
   - Check: Scan by webhook
   - Save

4. Test Webhook:
   - Create new branch
   - Push commit
   - Verify Jenkins triggered
   - Check webhook delivery in GitHub

GITLAB WEBHOOK SETUP:
---------------------
1. Configure Jenkins:
   - Install GitLab Plugin
   - Manage Jenkins > Configure System
   - GitLab section
   - Connection name: GitLab
   - GitLab host URL: https://gitlab.com
   - Credentials: GitLab token

2. Create GitLab Webhook:
   - Go to project settings
   - Webhooks
   - URL: http://jenkins-url/project/job-name
   - Trigger:
     * Push events
     * Merge request events
     * Tag push events
   - Add webhook

3. Configure Pipeline:
   - Build Triggers
   - Build when a change is pushed to GitLab
   - Enable GitLab triggers

WEBHOOK SECURITY:
-----------------
1. SECRET TOKEN:
   - Generate secret token
   - Configure in webhook
   - Validate in Jenkins

2. IP WHITELISTING:
   - Whitelist GitHub/GitLab IPs
   - Configure firewall rules
   - Restrict access

3. HTTPS:
   - Use HTTPS for webhook URL
   - Valid SSL certificate
   - Secure communication

VALIDATION:
-----------
- Webhooks configured correctly
- Automatic triggering works
- Security implemented
- Webhook delivery verified

PRACTICE SCENARIO:
------------------
Configure webhooks for GitHub and GitLab. Test automatic triggering
on push, PR creation, and branch creation events.

================================================================================
                    EXERCISE 5: BRANCH PROTECTION
================================================================================

OBJECTIVE: Implement branch protection with Jenkins

BRANCH PROTECTION PIPELINE:

pipeline {
    agent any
    
    stages {
        stage('Validate Branch Protection') {
            when {
                changeRequest target: 'main'
            }
            steps {
                script {
                    // Check PR has required approvals
                    def approvals = getPRApprovals()
                    if (approvals < 2) {
                        error "PR requires at least 2 approvals"
                    }
                    
                    // Check all checks passed
                    def checks = getPRChecks()
                    if (!checks.allPassed) {
                        error "Not all required checks passed"
                    }
                    
                    // Check no merge conflicts
                    if (hasMergeConflicts()) {
                        error "PR has merge conflicts"
                    }
                    
                    // Check branch is up to date
                    if (!isBranchUpToDate()) {
                        error "Branch is not up to date with target"
                    }
                }
            }
        }
        
        stage('Required Checks') {
            parallel {
                stage('Build') {
                    steps {
                        sh './build.sh'
                    }
                }
                
                stage('Tests') {
                    steps {
                        sh './test.sh'
                    }
                }
                
                stage('Lint') {
                    steps {
                        sh './lint.sh'
                    }
                }
                
                stage('Security') {
                    steps {
                        sh './security-scan.sh'
                    }
                }
            }
        }
        
        stage('Quality Gate') {
            steps {
                script {
                    def quality = checkQuality()
                    
                    if (quality.coverage < 80) {
                        error "Code coverage ${quality.coverage}% below 80%"
                    }
                    
                    if (quality.bugs > 0) {
                        error "Found ${quality.bugs} bugs"
                    }
                    
                    if (quality.vulnerabilities > 0) {
                        error "Found ${quality.vulnerabilities} vulnerabilities"
                    }
                }
            }
        }
        
        stage('Merge Validation') {
            when {
                changeRequest target: 'main'
            }
            steps {
                script {
                    // Validate commit messages
                    validateCommitMessages()
                    
                    // Validate no WIP commits
                    if (hasWIPCommits()) {
                        error "PR contains WIP commits"
                    }
                    
                    // Validate PR title
                    if (!isValidPRTitle()) {
                        error "PR title does not follow convention"
                    }
                }
            }
        }
    }
    
    post {
        success {
            script {
                if (env.CHANGE_ID && env.CHANGE_TARGET == 'main') {
                    // Auto-merge if all checks pass
                    if (params.AUTO_MERGE) {
                        mergePR()
                    }
                }
            }
        }
    }
}

GITHUB BRANCH PROTECTION:
-------------------------
1. Configure in GitHub:
   - Repository Settings > Branches
   - Add rule for 'main'
   - Require pull request reviews: 2
   - Require status checks: Jenkins
   - Require branches to be up to date
   - Include administrators

2. Required Status Checks:
   - Jenkins build
   - Jenkins tests
   - Jenkins quality gate
   - Jenkins security scan

VALIDATION:
-----------
- Branch protection configured
- Required checks enforced
- PRs validated correctly
- Merge blocked on failures

PRACTICE SCENARIO:
------------------
Implement comprehensive branch protection for main branch including
required approvals, status checks, and quality gates.

================================================================================
                    EXERCISE 6: SHARED PIPELINE LIBRARIES
================================================================================

OBJECTIVE: Create and use shared pipeline libraries

SHARED LIBRARY STRUCTURE:

vars/
├── buildApp.groovy
├── deployApp.groovy
├── notifyTeam.groovy
└── runTests.groovy

src/
└── com/
    └── example/
        └── Utils.groovy

resources/
└── templates/
    └── email.html

SHARED LIBRARY FILES:

// vars/buildApp.groovy
def call(Map config = [:]) {
    def buildTool = config.buildTool ?: 'maven'
    
    stage('Build') {
        switch(buildTool) {
            case 'maven':
                sh 'mvn clean package'
                break
            case 'gradle':
                sh './gradlew build'
                break
            case 'npm':
                sh 'npm run build'
                break
        }
    }
}

// vars/runTests.groovy
def call(Map config = [:]) {
    def testType = config.type ?: 'unit'
    
    stage("${testType} Tests") {
        sh "./test.sh --${testType}"
    }
}

// vars/deployApp.groovy
def call(String environment) {
    stage("Deploy to ${environment}") {
        echo "Deploying to ${environment}"
        sh "./deploy.sh ${environment}"
    }
}

// src/com/example/Utils.groovy
package com.example

class Utils {
    static String getBranchEnvironment(String branch) {
        switch(branch) {
            case 'main':
                return 'production'
            case 'develop':
                return 'development'
            default:
                return 'dev'
        }
    }
}

CONFIGURE SHARED LIBRARY:
--------------------------
1. Create Library Repository:
   - Create Git repository
   - Add library files
   - Commit and push

2. Configure in Jenkins:
   - Manage Jenkins > Configure System
   - Global Pipeline Libraries
   - Add:
     * Name: shared-library
     * Default version: main
     * Retrieval method: Modern SCM
     * Source Code Management: Git
     * Project Repository: library-repo-url

3. Use in Jenkinsfile:

@Library('shared-library') _

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                buildApp(buildTool: 'maven')
            }
        }
        
        stage('Test') {
            steps {
                runTests(type: 'unit')
                runTests(type: 'integration')
            }
        }
        
        stage('Deploy') {
            steps {
                script {
                    def env = com.example.Utils.getBranchEnvironment(env.BRANCH_NAME)
                    deployApp(env)
                }
            }
        }
    }
}

VALIDATION:
-----------
- Shared library created
- Library configured in Jenkins
- Can use library in pipelines
- Code reused across projects

PRACTICE SCENARIO:
------------------
Create a shared pipeline library with common functions for build, test,
deploy, and notifications. Use in multiple projects.

================================================================================
                    EXERCISE 7: BRANCH STRATEGIES
================================================================================

OBJECTIVE: Implement different branching strategies

GIT FLOW STRATEGY:

pipeline {
    agent any
    
    stages {
        stage('Validate Branch') {
            steps {
                script {
                    // Validate branch naming
                    if (!isValidBranchName()) {
                        error "Invalid branch name: ${env.BRANCH_NAME}"
                    }
                }
            }
        }
        
        stage('Build') {
            steps {
                buildApp()
            }
        }
        
        stage('Test') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'develop' || env.BRANCH_NAME.startsWith('release/')) {
                        runTests(type: 'full')
                    } else {
                        runTests(type: 'unit')
                    }
                }
            }
        }
        
        stage('Deploy to Dev') {
            when {
                branch 'develop'
            }
            steps {
                deployApp('development')
            }
        }
        
        stage('Deploy to Staging') {
            when {
                branch pattern: 'release/.*', comparator: 'REGEXP'
            }
            steps {
                deployApp('staging')
            }
        }
        
        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                input message: 'Deploy to production?'
                deployApp('production')
            }
        }
        
        stage('Create Release') {
            when {
                branch 'main'
            }
            steps {
                script {
                    def version = getVersion()
                    sh "git tag -a v${version} -m 'Release ${version}'"
                    sh "git push origin v${version}"
                }
            }
        }
    }
}

def isValidBranchName() {
    def validPatterns = [
        'main',
        'develop',
        ~/feature\/.*/,
        ~/release\/.*/,
        ~/hotfix\/.*/
    ]
    
    return validPatterns.any { pattern ->
        if (pattern instanceof String) {
            return env.BRANCH_NAME == pattern
        } else {
            return env.BRANCH_NAME ==~ pattern
        }
    }
}

TRUNK-BASED DEVELOPMENT:

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                buildApp()
            }
        }
        
        stage('Test') {
            steps {
                runTests(type: 'full')
            }
        }
        
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                script {
                    // Feature flags for gradual rollout
                    deployWithFeatureFlags()
                }
            }
        }
    }
}

GITHUB FLOW:

pipeline {
    agent any
    
    stages {
        stage('Build and Test') {
            steps {
                buildApp()
                runTests(type: 'full')
            }
        }
        
        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                deployApp('production')
            }
        }
    }
}

VALIDATION:
-----------
- Branch strategy implemented
- Naming conventions enforced
- Appropriate deployments configured
- Strategy documented

PRACTICE SCENARIO:
------------------
Implement Git Flow, Trunk-Based Development, and GitHub Flow strategies.
Compare and document pros/cons of each.

================================================================================
                    EXERCISE 8: PERFORMANCE OPTIMIZATION
================================================================================

OBJECTIVE: Optimize multi-branch pipeline performance

OPTIMIZATION TECHNIQUES:

pipeline {
    agent any
    
    options {
        // Optimize build retention
        buildDiscarder(logRotator(
            numToKeepStr: '10',
            daysToKeepStr: '30',
            artifactNumToKeepStr: '5'
        ))
        
        // Skip default checkout
        skipDefaultCheckout()
        
        // Disable concurrent builds per branch
        disableConcurrentBuilds()
    }
    
    stages {
        stage('Checkout') {
            steps {
                script {
                    // Shallow clone for faster checkout
                    checkout([
                        $class: 'GitSCM',
                        branches: [[name: "*/${env.BRANCH_NAME}"]],
                        extensions: [
                            [$class: 'CloneOption', depth: 1, shallow: true],
                            [$class: 'CleanBeforeCheckout']
                        ],
                        userRemoteConfigs: [[url: env.GIT_URL]]
                    ])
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
                        dir('backend') {
                            buildApp()
                        }
                    }
                    
                    if (changedFiles.contains('frontend/')) {
                        dir('frontend') {
                            buildApp()
                        }
                    }
                }
            }
        }
        
        stage('Parallel Tests') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        runTests(type: 'unit')
                    }
                }
                stage('Integration Tests') {
                    steps {
                        runTests(type: 'integration')
                    }
                }
            }
        }
    }
}

BRANCH INDEXING OPTIMIZATION:
------------------------------
1. Configure Scan Triggers:
   - Reduce scan frequency
   - Use webhooks instead
   - Scan only on changes

2. Branch Discovery:
   - Limit discovered branches
   - Exclude stale branches
   - Filter by pattern

3. Build Retention:
   - Keep fewer builds
   - Clean old branches
   - Archive important builds

MULTI-BRANCH CONFIGURATION:

// Configure in job
properties([
    pipelineTriggers([
        cron('H H * * *') // Daily scan
    ]),
    buildDiscarder(
        logRotator(
            numToKeepStr: '10',
            daysToKeepStr: '30'
        )
    )
])

// Orphaned item strategy
orphanedItemStrategy {
    discardOldItems {
        daysToKeep(7)
        numToKeep(10)
    }
}

VALIDATION:
-----------
- Performance optimized
- Build times reduced
- Resource usage optimized
- Metrics tracked

PRACTICE SCENARIO:
------------------
Analyze multi-branch pipeline performance. Implement optimizations
and measure improvements in build time and resource usage.

================================================================================
                    EXERCISE 9: ADVANCED MULTI-BRANCH FEATURES
================================================================================

OBJECTIVE: Use advanced multi-branch pipeline features

CUSTOM BRANCH PROPERTIES:

pipeline {
    agent any
    
    stages {
        stage('Configure') {
            steps {
                script {
                    // Set branch-specific properties
                    properties([
                        buildDiscarder(
                            logRotator(
                                numToKeepStr: getBranchRetention()
                            )
                        ),
                        pipelineTriggers(
                            getBranchTriggers()
                        ),
                        parameters(
                            getBranchParameters()
                        )
                    ])
                }
            }
        }
    }
}

def getBranchRetention() {
    switch(env.BRANCH_NAME) {
        case 'main':
            return '100'
        case 'develop':
            return '50'
        default:
            return '10'
    }
}

def getBranchTriggers() {
    if (env.BRANCH_NAME == 'main') {
        return []  // Manual only
    }
    return [cron('H */4 * * *')]  // Every 4 hours
}

BRANCH-SPECIFIC AGENTS:

pipeline {
    agent none
    
    stages {
        stage('Build') {
            agent {
                label getBranchAgent()
            }
            steps {
                buildApp()
            }
        }
    }
}

def getBranchAgent() {
    switch(env.BRANCH_NAME) {
        case 'main':
            return 'production-builder'
        case 'develop':
            return 'dev-builder'
        default:
            return 'feature-builder'
    }
}

DYNAMIC STAGE GENERATION:

pipeline {
    agent any
    
    stages {
        stage('Dynamic Stages') {
            steps {
                script {
                    def stages = generateStages()
                    
                    stages.each { stageName, stageBody ->
                        stage(stageName) {
                            stageBody()
                        }
                    }
                }
            }
        }
    }
}

def generateStages() {
    def stages = [:]
    
    stages['Build'] = {
        buildApp()
    }
    
    if (env.BRANCH_NAME == 'main') {
        stages['Security Scan'] = {
            runSecurityScan()
        }
        stages['Performance Test'] = {
            runPerformanceTests()
        }
    }
    
    return stages
}

VALIDATION:
-----------
- Advanced features implemented
- Branch-specific configuration works
- Dynamic stages generated
- Custom properties applied

PRACTICE SCENARIO:
------------------
Implement advanced multi-branch features including custom properties,
branch-specific agents, and dynamic stage generation.

================================================================================
                    EXERCISE 10: MULTI-BRANCH BEST PRACTICES
================================================================================

OBJECTIVE: Implement multi-branch pipeline best practices

BEST PRACTICES CHECKLIST:
-------------------------

1. JENKINSFILE MANAGEMENT:
   [ ] Jenkinsfile in source control
   [ ] Version controlled with code
   [ ] Consistent across branches
   [ ] Well documented

2. BRANCH STRATEGY:
   [ ] Clear branching strategy
   [ ] Naming conventions
   [ ] Branch protection rules
   [ ] Merge requirements

3. AUTOMATION:
   [ ] Webhook configuration
   [ ] Automatic branch discovery
   [ ] PR validation
   [ ] Status reporting

4. PERFORMANCE:
   [ ] Shallow clones
   [ ] Incremental builds
   [ ] Parallel execution
   [ ] Build caching

5. SECURITY:
   [ ] Credential management
   [ ] Branch permissions
   [ ] Webhook security
   [ ] Audit logging

6. MONITORING:
   [ ] Build metrics
   [ ] Performance tracking
   [ ] Failure analysis
   [ ] Trend reporting

7. MAINTENANCE:
   [ ] Build retention
   [ ] Orphaned branch cleanup
   [ ] Regular updates
   [ ] Documentation

COMPLETE EXAMPLE:

@Library('shared-library') _

pipeline {
    agent {
        label getBranchAgent()
    }
    
    options {
        buildDiscarder(logRotator(numToKeepStr: getBranchRetention()))
        disableConcurrentBuilds()
        timeout(time: 1, unit: 'HOURS')
        timestamps()
    }
    
    environment {
        DEPLOY_ENV = getBranchEnvironment()
    }
    
    stages {
        stage('Initialize') {
            steps {
                script {
                    echo "Branch: ${env.BRANCH_NAME}"
                    echo "Environment: ${env.DEPLOY_ENV}"
                    validateBranch()
                }
            }
        }
        
        stage('Build') {
            steps {
                buildApp(buildTool: 'maven')
            }
        }
        
        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        runTests(type: 'unit')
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
                        runTests(type: 'integration')
                    }
                }
            }
        }
        
        stage('Quality Gates') {
            steps {
                checkQualityGates()
            }
        }
        
        stage('Deploy') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                }
            }
            steps {
                deployApp(env.DEPLOY_ENV)
            }
        }
    }
    
    post {
        always {
            cleanWs()
        }
        success {
            notifyTeam('success')
        }
        failure {
            notifyTeam('failure')
        }
    }
}

VALIDATION:
-----------
- Best practices implemented
- Pipeline optimized
- Documentation complete
- Team trained

PRACTICE SCENARIO:
------------------
Review your multi-branch pipelines against best practices. Identify
gaps and implement improvements. Document the complete setup.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Create multi-branch pipelines
[ ] Implement branch-specific configuration
[ ] Configure PR validation
[ ] Set up webhooks
[ ] Implement branch protection
[ ] Use shared pipeline libraries
[ ] Implement branching strategies
[ ] Optimize pipeline performance
[ ] Use advanced features
[ ] Follow best practices

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Multi-Branch Pipeline: https://www.jenkins.io/doc/book/pipeline/multibranch/
- Branch Source Plugin: https://plugins.jenkins.io/branch-api/
- GitHub Branch Source: https://plugins.jenkins.io/github-branch-source/

Best Practices:
- Git Flow: https://nvie.com/posts/a-successful-git-branching-model/
- Trunk-Based Development: https://trunkbaseddevelopment.com/
- GitHub Flow: https://guides.github.com/introduction/flow/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
18-Shared-Libraries/README.txt

This will cover creating and managing Jenkins shared libraries for
reusable pipeline code.

================================================================================
