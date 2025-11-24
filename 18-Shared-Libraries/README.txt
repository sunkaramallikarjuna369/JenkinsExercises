================================================================================
                        18 - SHARED LIBRARIES
================================================================================

OVERVIEW:
---------
This module covers creating and managing Jenkins shared libraries for
reusable pipeline code. Learn to build, organize, and maintain shared
libraries that promote code reuse and standardization across projects.

LEARNING OBJECTIVES:
--------------------
- Understand shared library concepts
- Create shared library structure
- Implement reusable pipeline steps
- Use shared libraries in pipelines
- Version and manage libraries
- Implement library best practices
- Test shared libraries
- Document library functions
- Distribute libraries across teams
- Maintain library security

PREREQUISITES:
--------------
- Completed Module 17: Multi-Branch Pipelines
- Understanding of Groovy programming
- Git repository for library storage
- Jenkins with Pipeline: Shared Groovy Libraries plugin

================================================================================
                    EXERCISE 1: SHARED LIBRARY BASICS
================================================================================

OBJECTIVE: Understand shared library concepts and structure

SHARED LIBRARY STRUCTURE:
--------------------------
my-shared-library/
├── vars/
│   ├── buildApp.groovy          # Global variable (step)
│   ├── deployApp.groovy
│   ├── notifyTeam.groovy
│   └── runTests.groovy
├── src/
│   └── com/
│       └── example/
│           ├── Utils.groovy     # Helper classes
│           ├── Builder.groovy
│           └── Deployer.groovy
├── resources/
│   ├── templates/
│   │   ├── email.html          # Templates
│   │   └── slack.json
│   └── scripts/
│       ├── deploy.sh           # Scripts
│       └── test.sh
└── README.md                    # Documentation

DIRECTORY PURPOSES:
-------------------
1. vars/
   - Global variables (pipeline steps)
   - Accessible directly in Jenkinsfile
   - Each file is a step
   - Simple, declarative syntax

2. src/
   - Groovy classes
   - Complex logic
   - Object-oriented code
   - Requires import statements

3. resources/
   - Non-Groovy files
   - Templates, scripts, configs
   - Accessed via libraryResource()
   - Read-only access

BASIC LIBRARY EXAMPLE:

// vars/sayHello.groovy
def call(String name = 'World') {
    echo "Hello, ${name}!"
}

// vars/buildMaven.groovy
def call(Map config = [:]) {
    def goals = config.goals ?: 'clean package'
    def skipTests = config.skipTests ?: false
    
    sh "mvn ${goals} ${skipTests ? '-DskipTests' : ''}"
}

// src/com/example/Utils.groovy
package com.example

class Utils {
    static String getTimestamp() {
        return new Date().format('yyyyMMdd-HHmmss')
    }
    
    static String sanitize(String input) {
        return input.replaceAll('[^a-zA-Z0-9-]', '-')
    }
}

USING IN JENKINSFILE:

@Library('my-shared-library') _

pipeline {
    agent any
    
    stages {
        stage('Greet') {
            steps {
                sayHello('Jenkins')
            }
        }
        
        stage('Build') {
            steps {
                buildMaven(goals: 'clean install', skipTests: false)
            }
        }
        
        stage('Timestamp') {
            steps {
                script {
                    def timestamp = com.example.Utils.getTimestamp()
                    echo "Build timestamp: ${timestamp}"
                }
            }
        }
    }
}

VALIDATION:
-----------
- Library structure understood
- Directory purposes clear
- Basic examples work
- Can use in pipelines

PRACTICE SCENARIO:
------------------
Create a basic shared library with simple steps in vars/ and utility
classes in src/. Test in a sample pipeline.

================================================================================
                    EXERCISE 2: CREATE SHARED LIBRARY
================================================================================

OBJECTIVE: Create a complete shared library

STEPS:
------
1. Create Library Repository:
   - Create new Git repository
   - Name: jenkins-shared-library
   - Initialize with README

2. Create Directory Structure:
   mkdir -p vars src/com/example resources/templates resources/scripts

3. Create Global Variables (vars/):

// vars/buildApp.groovy
def call(Map config = [:]) {
    def buildTool = config.buildTool ?: 'maven'
    def skipTests = config.skipTests ?: false
    
    stage('Build Application') {
        echo "Building with ${buildTool}"
        
        switch(buildTool) {
            case 'maven':
                sh "mvn clean package ${skipTests ? '-DskipTests' : ''}"
                break
            case 'gradle':
                sh "./gradlew build ${skipTests ? '-x test' : ''}"
                break
            case 'npm':
                sh 'npm install && npm run build'
                break
            default:
                error "Unsupported build tool: ${buildTool}"
        }
    }
}

// vars/runTests.groovy
def call(Map config = [:]) {
    def testType = config.type ?: 'unit'
    def coverage = config.coverage ?: false
    
    stage("${testType.capitalize()} Tests") {
        echo "Running ${testType} tests"
        
        switch(testType) {
            case 'unit':
                sh 'mvn test'
                break
            case 'integration':
                sh 'mvn verify -P integration-tests'
                break
            case 'e2e':
                sh 'npm run test:e2e'
                break
        }
        
        if (coverage) {
            sh 'mvn jacoco:report'
            publishHTML([
                reportDir: 'target/site/jacoco',
                reportFiles: 'index.html',
                reportName: 'Code Coverage'
            ])
        }
    }
}

// vars/deployApp.groovy
def call(String environment, Map config = [:]) {
    def version = config.version ?: env.BUILD_NUMBER
    def replicas = config.replicas ?: 3
    
    stage("Deploy to ${environment}") {
        echo "Deploying version ${version} to ${environment}"
        
        withCredentials([
            string(credentialsId: "${environment}-api-key", variable: 'API_KEY')
        ]) {
            sh """
                kubectl set image deployment/myapp \
                    myapp=myapp:${version} \
                    -n ${environment}
                
                kubectl scale deployment/myapp \
                    --replicas=${replicas} \
                    -n ${environment}
                
                kubectl rollout status deployment/myapp -n ${environment}
            """
        }
    }
}

// vars/notifyTeam.groovy
def call(String status, Map config = [:]) {
    def channel = config.channel ?: '#jenkins'
    def mentions = config.mentions ?: []
    
    def color = status == 'SUCCESS' ? 'good' : 'danger'
    def emoji = status == 'SUCCESS' ? ':white_check_mark:' : ':x:'
    
    def message = """
        ${emoji} *${status}*: ${env.JOB_NAME}
        *Build*: #${env.BUILD_NUMBER}
        *Branch*: ${env.BRANCH_NAME}
        *Duration*: ${currentBuild.durationString}
        *URL*: ${env.BUILD_URL}
    """
    
    if (mentions) {
        message += "\n*Mentions*: ${mentions.join(' ')}"
    }
    
    slackSend(
        channel: channel,
        color: color,
        message: message
    )
}

4. Create Helper Classes (src/):

// src/com/example/Builder.groovy
package com.example

class Builder implements Serializable {
    def script
    
    Builder(script) {
        this.script = script
    }
    
    def buildMaven(Map config = [:]) {
        def goals = config.goals ?: 'clean package'
        script.sh "mvn ${goals}"
    }
    
    def buildGradle(Map config = [:]) {
        def tasks = config.tasks ?: 'build'
        script.sh "./gradlew ${tasks}"
    }
    
    def buildNpm(Map config = [:]) {
        script.sh 'npm install'
        script.sh 'npm run build'
    }
}

// src/com/example/Deployer.groovy
package com.example

class Deployer implements Serializable {
    def script
    
    Deployer(script) {
        this.script = script
    }
    
    def deployToKubernetes(String environment, String version) {
        script.sh """
            kubectl set image deployment/myapp \
                myapp=myapp:${version} \
                -n ${environment}
        """
    }
    
    def waitForDeployment(String environment) {
        script.sh "kubectl rollout status deployment/myapp -n ${environment}"
    }
    
    def rollback(String environment) {
        script.sh "kubectl rollout undo deployment/myapp -n ${environment}"
    }
}

// src/com/example/Utils.groovy
package com.example

class Utils implements Serializable {
    static String getTimestamp() {
        return new Date().format('yyyyMMdd-HHmmss')
    }
    
    static String getBranchEnvironment(String branch) {
        switch(branch) {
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
    
    static boolean isProductionBranch(String branch) {
        return branch == 'main' || branch.startsWith('release/')
    }
}

5. Create Resources:

// resources/templates/email.html
<!DOCTYPE html>
<html>
<head>
    <style>
        body { font-family: Arial, sans-serif; }
        .header { background-color: {{color}}; color: white; padding: 20px; }
        .content { padding: 20px; }
    </style>
</head>
<body>
    <div class="header">
        <h1>Build {{status}}</h1>
    </div>
    <div class="content">
        <p><strong>Job:</strong> {{jobName}}</p>
        <p><strong>Build:</strong> #{{buildNumber}}</p>
        <p><strong>URL:</strong> <a href="{{buildUrl}}">View Build</a></p>
    </div>
</body>
</html>

// resources/scripts/deploy.sh
#!/bin/bash
set -e

ENVIRONMENT=$1
VERSION=$2

echo "Deploying version ${VERSION} to ${ENVIRONMENT}"

kubectl set image deployment/myapp myapp=myapp:${VERSION} -n ${ENVIRONMENT}
kubectl rollout status deployment/myapp -n ${ENVIRONMENT}

echo "Deployment complete"

6. Commit and Push:
   git add .
   git commit -m "Initial shared library"
   git push origin main

VALIDATION:
-----------
- Library repository created
- All components implemented
- Code committed to Git
- Structure follows conventions

PRACTICE SCENARIO:
------------------
Create a complete shared library with build, test, deploy, and notify
functions. Include helper classes and resource files.

================================================================================
                    EXERCISE 3: CONFIGURE SHARED LIBRARY IN JENKINS
================================================================================

OBJECTIVE: Configure shared library in Jenkins

GLOBAL CONFIGURATION:
---------------------
1. Navigate to Configuration:
   - Manage Jenkins > Configure System
   - Scroll to "Global Pipeline Libraries"

2. Add Library:
   - Click "Add"
   - Name: shared-library
   - Default version: main
   - Load implicitly: Unchecked (explicit loading)
   - Allow default version to be overridden: Checked
   - Include @Library changes in job recent changes: Checked

3. Configure Retrieval:
   - Modern SCM
   - Git
   - Project Repository: https://github.com/user/jenkins-shared-library.git
   - Credentials: Select appropriate credentials
   - Behaviors: Discover branches

4. Save Configuration

FOLDER-LEVEL CONFIGURATION:
---------------------------
1. Navigate to Folder:
   - Select folder
   - Configure

2. Add Library:
   - Pipeline Libraries
   - Add library specific to this folder
   - Same configuration as global

PROJECT-LEVEL CONFIGURATION:
----------------------------
1. In Jenkinsfile:

// Load specific version
@Library('shared-library@v1.0.0') _

// Load from specific branch
@Library('shared-library@develop') _

// Load multiple libraries
@Library(['shared-library', 'another-library']) _

// Load with custom identifier
@Library('shared-library') import com.example.Utils

DYNAMIC LOADING:
----------------
pipeline {
    agent any
    
    stages {
        stage('Load Library') {
            steps {
                script {
                    // Load library dynamically
                    library identifier: 'shared-library@main',
                            retriever: modernSCM([
                                $class: 'GitSCMSource',
                                remote: 'https://github.com/user/jenkins-shared-library.git'
                            ])
                    
                    // Use library functions
                    buildApp(buildTool: 'maven')
                }
            }
        }
    }
}

VALIDATION:
-----------
- Library configured in Jenkins
- Can load library in pipelines
- Version control works
- Dynamic loading functional

PRACTICE SCENARIO:
------------------
Configure shared library at global, folder, and project levels. Test
different loading methods and version specifications.

================================================================================
                    EXERCISE 4: USE SHARED LIBRARY IN PIPELINES
================================================================================

OBJECTIVE: Use shared library functions in pipelines

BASIC USAGE:

@Library('shared-library') _

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                buildApp(buildTool: 'maven', skipTests: false)
            }
        }
        
        stage('Test') {
            steps {
                runTests(type: 'unit', coverage: true)
            }
        }
        
        stage('Deploy') {
            steps {
                deployApp('staging', version: env.BUILD_NUMBER, replicas: 3)
            }
        }
    }
    
    post {
        always {
            notifyTeam(currentBuild.result, channel: '#jenkins')
        }
    }
}

ADVANCED USAGE:

@Library('shared-library') import com.example.*

pipeline {
    agent any
    
    stages {
        stage('Initialize') {
            steps {
                script {
                    def timestamp = Utils.getTimestamp()
                    def environment = Utils.getBranchEnvironment(env.BRANCH_NAME)
                    
                    echo "Timestamp: ${timestamp}"
                    echo "Environment: ${environment}"
                    
                    env.BUILD_VERSION = "${env.BUILD_NUMBER}-${timestamp}"
                    env.DEPLOY_ENV = environment
                }
            }
        }
        
        stage('Build') {
            steps {
                script {
                    def builder = new Builder(this)
                    builder.buildMaven(goals: 'clean install')
                }
            }
        }
        
        stage('Deploy') {
            when {
                expression { Utils.isProductionBranch(env.BRANCH_NAME) }
            }
            steps {
                script {
                    def deployer = new Deployer(this)
                    deployer.deployToKubernetes(env.DEPLOY_ENV, env.BUILD_VERSION)
                    deployer.waitForDeployment(env.DEPLOY_ENV)
                }
            }
        }
    }
    
    post {
        failure {
            script {
                if (Utils.isProductionBranch(env.BRANCH_NAME)) {
                    def deployer = new Deployer(this)
                    deployer.rollback(env.DEPLOY_ENV)
                }
            }
        }
    }
}

USING RESOURCES:

@Library('shared-library') _

pipeline {
    agent any
    
    stages {
        stage('Deploy with Script') {
            steps {
                script {
                    // Load script from resources
                    def deployScript = libraryResource('scripts/deploy.sh')
                    writeFile file: 'deploy.sh', text: deployScript
                    sh 'chmod +x deploy.sh'
                    sh './deploy.sh staging v1.0.0'
                }
            }
        }
        
        stage('Send Email') {
            steps {
                script {
                    // Load email template
                    def template = libraryResource('templates/email.html')
                    
                    // Replace placeholders
                    def email = template
                        .replace('{{status}}', currentBuild.result)
                        .replace('{{jobName}}', env.JOB_NAME)
                        .replace('{{buildNumber}}', env.BUILD_NUMBER)
                        .replace('{{buildUrl}}', env.BUILD_URL)
                        .replace('{{color}}', currentBuild.result == 'SUCCESS' ? '#4CAF50' : '#f44336')
                    
                    // Send email
                    emailext(
                        subject: "Build ${currentBuild.result}",
                        body: email,
                        mimeType: 'text/html',
                        to: 'team@example.com'
                    )
                }
            }
        }
    }
}

VALIDATION:
-----------
- Can use library functions
- Classes instantiated correctly
- Resources loaded successfully
- Pipelines work as expected

PRACTICE SCENARIO:
------------------
Create multiple pipelines using shared library functions. Test all
features including vars, classes, and resources.

================================================================================
                    EXERCISE 5: VERSION AND MANAGE LIBRARIES
================================================================================

OBJECTIVE: Implement versioning and management strategies

VERSIONING STRATEGY:
--------------------
1. SEMANTIC VERSIONING:
   - v1.0.0: Major.Minor.Patch
   - v1.0.0: Initial release
   - v1.1.0: New features
   - v1.1.1: Bug fixes
   - v2.0.0: Breaking changes

2. GIT TAGS:
   git tag -a v1.0.0 -m "Release 1.0.0"
   git push origin v1.0.0

3. BRANCHES:
   - main: Stable releases
   - develop: Development
   - release/v1.0: Release branches
   - feature/*: Feature branches

USING VERSIONS IN JENKINSFILE:

// Use specific version
@Library('shared-library@v1.0.0') _

// Use latest from branch
@Library('shared-library@main') _

// Use development version
@Library('shared-library@develop') _

// Use commit hash
@Library('shared-library@abc123') _

CHANGELOG:

# Changelog

## [1.1.0] - 2024-01-15
### Added
- New deployApp function with rollback support
- Kubernetes deployment helper class
- Email template for notifications

### Changed
- buildApp now supports Gradle
- Improved error handling in runTests

### Fixed
- Fixed issue with notifyTeam channel selection

## [1.0.0] - 2024-01-01
### Added
- Initial release
- buildApp, runTests, deployApp, notifyTeam functions
- Builder, Deployer, Utils classes

LIBRARY MANAGEMENT PIPELINE:

// Jenkinsfile in library repository
pipeline {
    agent any
    
    stages {
        stage('Validate') {
            steps {
                script {
                    // Validate library structure
                    sh '''
                        [ -d "vars" ] || exit 1
                        [ -d "src" ] || exit 1
                        [ -f "README.md" ] || exit 1
                    '''
                }
            }
        }
        
        stage('Test') {
            steps {
                script {
                    // Run library tests
                    sh './test-library.sh'
                }
            }
        }
        
        stage('Create Release') {
            when {
                branch 'main'
            }
            steps {
                script {
                    def version = readFile('VERSION').trim()
                    
                    sh """
                        git tag -a v${version} -m "Release ${version}"
                        git push origin v${version}
                    """
                    
                    // Create GitHub release
                    sh """
                        gh release create v${version} \
                            --title "Release ${version}" \
                            --notes-file CHANGELOG.md
                    """
                }
            }
        }
    }
}

VALIDATION:
-----------
- Versioning strategy implemented
- Tags created correctly
- Changelog maintained
- Release process automated

PRACTICE SCENARIO:
------------------
Implement complete versioning strategy with semantic versioning, Git
tags, changelog, and automated releases.

================================================================================
                    EXERCISE 6: TEST SHARED LIBRARIES
================================================================================

OBJECTIVE: Implement testing for shared libraries

UNIT TESTING:

// test/com/example/UtilsTest.groovy
import com.example.Utils
import org.junit.Test
import static org.junit.Assert.*

class UtilsTest {
    @Test
    void testGetTimestamp() {
        def timestamp = Utils.getTimestamp()
        assertNotNull(timestamp)
        assertTrue(timestamp.matches(/\d{8}-\d{6}/))
    }
    
    @Test
    void testGetBranchEnvironment() {
        assertEquals('production', Utils.getBranchEnvironment('main'))
        assertEquals('development', Utils.getBranchEnvironment('develop'))
        assertEquals('staging', Utils.getBranchEnvironment('release/v1.0'))
        assertEquals('dev', Utils.getBranchEnvironment('feature/test'))
    }
    
    @Test
    void testIsProductionBranch() {
        assertTrue(Utils.isProductionBranch('main'))
        assertTrue(Utils.isProductionBranch('release/v1.0'))
        assertFalse(Utils.isProductionBranch('develop'))
        assertFalse(Utils.isProductionBranch('feature/test'))
    }
}

INTEGRATION TESTING:

// test/integration/BuildAppTest.groovy
import org.junit.Test

class BuildAppTest {
    @Test
    void testBuildMaven() {
        def script = new MockScript()
        def buildApp = new buildApp()
        
        buildApp.call(script, [buildTool: 'maven'])
        
        assertTrue(script.commands.contains('mvn clean package'))
    }
    
    @Test
    void testBuildGradle() {
        def script = new MockScript()
        def buildApp = new buildApp()
        
        buildApp.call(script, [buildTool: 'gradle'])
        
        assertTrue(script.commands.contains('./gradlew build'))
    }
}

TEST PIPELINE:

// test-pipeline/Jenkinsfile
@Library('shared-library@develop') _

pipeline {
    agent any
    
    stages {
        stage('Test buildApp') {
            steps {
                script {
                    try {
                        buildApp(buildTool: 'maven')
                        echo "✓ buildApp test passed"
                    } catch (Exception e) {
                        error "✗ buildApp test failed: ${e.message}"
                    }
                }
            }
        }
        
        stage('Test runTests') {
            steps {
                script {
                    try {
                        runTests(type: 'unit')
                        echo "✓ runTests test passed"
                    } catch (Exception e) {
                        error "✗ runTests test failed: ${e.message}"
                    }
                }
            }
        }
        
        stage('Test Utils') {
            steps {
                script {
                    try {
                        def timestamp = com.example.Utils.getTimestamp()
                        assert timestamp != null
                        echo "✓ Utils test passed"
                    } catch (Exception e) {
                        error "✗ Utils test failed: ${e.message}"
                    }
                }
            }
        }
    }
}

VALIDATION:
-----------
- Unit tests implemented
- Integration tests working
- Test pipeline created
- All tests passing

PRACTICE SCENARIO:
------------------
Implement comprehensive testing for shared library including unit tests,
integration tests, and test pipelines.

================================================================================
                    EXERCISE 7: DOCUMENT SHARED LIBRARIES
================================================================================

OBJECTIVE: Create comprehensive documentation

LIBRARY README:

# Jenkins Shared Library

Reusable Jenkins pipeline functions and utilities.

## Installation

Configure in Jenkins:
1. Manage Jenkins > Configure System
2. Global Pipeline Libraries
3. Add library: `shared-library`
4. Repository: https://github.com/user/jenkins-shared-library.git

## Usage

```groovy
@Library('shared-library') _

pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                buildApp(buildTool: 'maven')
            }
        }
    }
}
```

## Functions

### buildApp

Builds application using specified build tool.

**Parameters:**
- `buildTool` (String): Build tool to use (maven, gradle, npm)
- `skipTests` (Boolean): Skip tests during build (default: false)

**Example:**
```groovy
buildApp(buildTool: 'maven', skipTests: false)
```

### runTests

Runs tests of specified type.

**Parameters:**
- `type` (String): Test type (unit, integration, e2e)
- `coverage` (Boolean): Generate coverage report (default: false)

**Example:**
```groovy
runTests(type: 'unit', coverage: true)
```

### deployApp

Deploys application to specified environment.

**Parameters:**
- `environment` (String): Target environment
- `version` (String): Version to deploy
- `replicas` (Integer): Number of replicas (default: 3)

**Example:**
```groovy
deployApp('staging', version: '1.0.0', replicas: 5)
```

### notifyTeam

Sends notification to team.

**Parameters:**
- `status` (String): Build status
- `channel` (String): Slack channel (default: #jenkins)
- `mentions` (List): Users to mention

**Example:**
```groovy
notifyTeam('SUCCESS', channel: '#dev', mentions: ['@user1', '@user2'])
```

## Classes

### com.example.Utils

Utility functions.

**Methods:**
- `getTimestamp()`: Returns current timestamp
- `getBranchEnvironment(String branch)`: Returns environment for branch
- `isProductionBranch(String branch)`: Checks if production branch

**Example:**
```groovy
import com.example.Utils

def timestamp = Utils.getTimestamp()
def env = Utils.getBranchEnvironment('main')
```

## Versioning

This library follows semantic versioning.

- v1.0.0: Initial release
- v1.1.0: Added Kubernetes support
- v1.2.0: Added notification improvements

## Contributing

1. Fork the repository
2. Create feature branch
3. Make changes
4. Add tests
5. Submit pull request

## License

MIT License

FUNCTION DOCUMENTATION:

// vars/buildApp.groovy
/**
 * Builds application using specified build tool.
 *
 * @param config Configuration map
 * @param config.buildTool Build tool to use (maven, gradle, npm)
 * @param config.skipTests Skip tests during build (default: false)
 *
 * @example
 * buildApp(buildTool: 'maven', skipTests: false)
 *
 * @example
 * buildApp(buildTool: 'gradle')
 */
def call(Map config = [:]) {
    // Implementation
}

VALIDATION:
-----------
- README complete
- Functions documented
- Examples provided
- Contributing guide included

PRACTICE SCENARIO:
------------------
Create comprehensive documentation for shared library including README,
function documentation, examples, and contributing guidelines.

================================================================================
                    EXERCISE 8: LIBRARY SECURITY
================================================================================

OBJECTIVE: Implement security best practices

SECURITY CONSIDERATIONS:
------------------------
1. ACCESS CONTROL:
   - Repository permissions
   - Branch protection
   - Required reviews
   - Signed commits

2. CODE REVIEW:
   - All changes reviewed
   - Security review for sensitive code
   - Automated security scanning
   - Approval requirements

3. SECRETS MANAGEMENT:
   - No hardcoded secrets
   - Use Jenkins credentials
   - Secure parameter passing
   - Audit secret access

4. INPUT VALIDATION:
   - Validate all inputs
   - Sanitize user input
   - Prevent injection attacks
   - Type checking

SECURE LIBRARY CODE:

// vars/secureDeployApp.groovy
def call(String environment, Map config = [:]) {
    // Validate environment
    def allowedEnvironments = ['dev', 'staging', 'production']
    if (!allowedEnvironments.contains(environment)) {
        error "Invalid environment: ${environment}"
    }
    
    // Validate version format
    def version = config.version
    if (!version || !version.matches(/^\d+\.\d+\.\d+$/)) {
        error "Invalid version format: ${version}"
    }
    
    // Use credentials securely
    withCredentials([
        string(credentialsId: "${environment}-api-key", variable: 'API_KEY')
    ]) {
        // Never log secrets
        sh """
            # Deploy without exposing secrets
            kubectl set image deployment/myapp myapp=myapp:${version}
        """
    }
}

// src/com/example/SecureUtils.groovy
package com.example

class SecureUtils implements Serializable {
    static String sanitizeInput(String input) {
        // Remove dangerous characters
        return input.replaceAll('[;&|`$()]', '')
    }
    
    static boolean isValidVersion(String version) {
        return version.matches(/^\d+\.\d+\.\d+$/)
    }
    
    static boolean isValidEnvironment(String env) {
        def allowed = ['dev', 'staging', 'production']
        return allowed.contains(env)
    }
}

SECURITY SCANNING:

// .github/workflows/security-scan.yml
name: Security Scan

on: [push, pull_request]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Run Snyk
        run: |
          npm install -g snyk
          snyk test
      
      - name: Run CodeQL
        uses: github/codeql-action/analyze@v2

VALIDATION:
-----------
- Access control configured
- Code review required
- Secrets managed securely
- Input validation implemented

PRACTICE SCENARIO:
------------------
Implement comprehensive security for shared library including access
control, code review, secrets management, and input validation.

================================================================================
                    EXERCISE 9: LIBRARY BEST PRACTICES
================================================================================

OBJECTIVE: Implement shared library best practices

BEST PRACTICES CHECKLIST:
-------------------------

1. CODE ORGANIZATION:
   [ ] Clear directory structure
   [ ] Logical file naming
   [ ] Consistent conventions
   [ ] Modular design

2. DOCUMENTATION:
   [ ] Comprehensive README
   [ ] Function documentation
   [ ] Usage examples
   [ ] Changelog maintained

3. TESTING:
   [ ] Unit tests
   [ ] Integration tests
   [ ] Test coverage > 80%
   [ ] Automated testing

4. VERSIONING:
   [ ] Semantic versioning
   [ ] Git tags
   [ ] Release notes
   [ ] Backward compatibility

5. SECURITY:
   [ ] Access control
   [ ] Code review
   [ ] Security scanning
   [ ] Input validation

6. PERFORMANCE:
   [ ] Efficient code
   [ ] Minimal dependencies
   [ ] Caching where appropriate
   [ ] Resource cleanup

7. MAINTAINABILITY:
   [ ] Clean code
   [ ] DRY principle
   [ ] SOLID principles
   [ ] Regular updates

EXAMPLE BEST PRACTICE IMPLEMENTATION:

// vars/standardPipeline.groovy
/**
 * Standard pipeline template following best practices.
 *
 * @param config Pipeline configuration
 * @param config.buildTool Build tool (required)
 * @param config.testTypes List of test types to run
 * @param config.deployEnvironments List of environments to deploy
 *
 * @example
 * standardPipeline(
 *     buildTool: 'maven',
 *     testTypes: ['unit', 'integration'],
 *     deployEnvironments: ['staging', 'production']
 * )
 */
def call(Map config) {
    // Validate required parameters
    if (!config.buildTool) {
        error "buildTool is required"
    }
    
    pipeline {
        agent any
        
        options {
            buildDiscarder(logRotator(numToKeepStr: '10'))
            disableConcurrentBuilds()
            timeout(time: 1, unit: 'HOURS')
            timestamps()
        }
        
        stages {
            stage('Initialize') {
                steps {
                    script {
                        echo "Starting ${env.JOB_NAME} #${env.BUILD_NUMBER}"
                        validateConfiguration(config)
                    }
                }
            }
            
            stage('Build') {
                steps {
                    buildApp(buildTool: config.buildTool)
                }
            }
            
            stage('Test') {
                steps {
                    script {
                        config.testTypes?.each { testType ->
                            runTests(type: testType, coverage: true)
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
                steps {
                    script {
                        config.deployEnvironments?.each { env ->
                            deployApp(env, version: env.BUILD_NUMBER)
                        }
                    }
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
}

VALIDATION:
-----------
- Best practices documented
- Checklist completed
- Standards enforced
- Team trained

PRACTICE SCENARIO:
------------------
Review shared library against best practices checklist. Identify gaps
and implement improvements. Document standards for team.

================================================================================
                    EXERCISE 10: DISTRIBUTE AND MAINTAIN LIBRARIES
================================================================================

OBJECTIVE: Distribute and maintain shared libraries across teams

DISTRIBUTION STRATEGY:
----------------------
1. CENTRAL REPOSITORY:
   - Single source of truth
   - Version controlled
   - Access controlled
   - Well documented

2. MULTIPLE LIBRARIES:
   - Common library: Shared across all teams
   - Team-specific libraries: Team customizations
   - Project-specific libraries: Project needs

3. LIBRARY HIERARCHY:

@Library('common-library') _
@Library('team-library') _
@Library('project-library') _

pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                // Use functions from any library
                commonBuild()
                teamSpecificTest()
                projectDeploy()
            }
        }
    }
}

MAINTENANCE STRATEGY:
---------------------
1. REGULAR UPDATES:
   - Security patches
   - Bug fixes
   - New features
   - Dependency updates

2. DEPRECATION POLICY:
   - Announce deprecation
   - Provide migration path
   - Support period
   - Remove after period

3. SUPPORT PROCESS:
   - Issue tracking
   - Feature requests
   - Bug reports
   - Documentation updates

LIBRARY GOVERNANCE:

# Library Governance

## Ownership
- Library Team: Maintains common library
- Team Leads: Approve team-specific changes
- Security Team: Reviews security changes

## Change Process
1. Create feature branch
2. Implement changes
3. Add tests
4. Update documentation
5. Submit pull request
6. Code review
7. Merge to develop
8. Release to main

## Release Schedule
- Patch releases: As needed
- Minor releases: Monthly
- Major releases: Quarterly

## Support
- Current version: Full support
- Previous version: Security fixes only
- Older versions: No support

VALIDATION:
-----------
- Distribution strategy defined
- Maintenance process documented
- Governance established
- Support process in place

PRACTICE SCENARIO:
------------------
Implement complete distribution and maintenance strategy for shared
libraries including governance, release process, and support.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Understand shared library concepts
[ ] Create shared library structure
[ ] Implement reusable pipeline steps
[ ] Configure library in Jenkins
[ ] Use library in pipelines
[ ] Version and manage libraries
[ ] Test shared libraries
[ ] Document library functions
[ ] Implement security practices
[ ] Distribute and maintain libraries

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Shared Libraries: https://www.jenkins.io/doc/book/pipeline/shared-libraries/
- Extending with Shared Libraries: https://www.jenkins.io/doc/book/pipeline/shared-libraries/

Best Practices:
- Library Structure: https://www.jenkins.io/doc/book/pipeline/shared-libraries/#directory-structure
- Testing Libraries: https://github.com/jenkinsci/JenkinsPipelineUnit

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
19-Blue-Green-Deployments/README.txt

This will cover implementing blue-green deployment strategies for
zero-downtime deployments.

================================================================================
