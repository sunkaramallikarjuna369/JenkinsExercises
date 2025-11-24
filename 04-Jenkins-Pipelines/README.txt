================================================================================
                        04 - JENKINS PIPELINES
================================================================================

OVERVIEW:
---------
Jenkins Pipeline is a suite of plugins that supports implementing and integrating
continuous delivery pipelines into Jenkins. This module covers both Declarative
and Scripted Pipeline syntax, enabling you to define your build process as code.

LEARNING OBJECTIVES:
--------------------
- Understand Pipeline as Code concept
- Create Declarative Pipelines
- Write Scripted Pipelines
- Use Jenkinsfile in source control
- Implement pipeline stages and steps
- Handle pipeline errors and notifications
- Use pipeline libraries and shared code

PREREQUISITES:
--------------
- Completed Module 03: Freestyle Jobs
- Understanding of basic programming concepts
- Familiarity with Groovy syntax (helpful but not required)

================================================================================
                    EXERCISE 1: YOUR FIRST DECLARATIVE PIPELINE
================================================================================

OBJECTIVE: Create a basic declarative pipeline

STEPS:
------
1. Create Pipeline Job:
   - Click "New Item"
   - Name: "First-Pipeline"
   - Select "Pipeline"
   - Click "OK"

2. Write Pipeline Script:
   - Scroll to "Pipeline" section
   - Definition: "Pipeline script"
   - Enter the following:

pipeline {
    agent any
    
    stages {
        stage('Hello') {
            steps {
                echo 'Hello World from Pipeline!'
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Job Name: ${env.JOB_NAME}"
            }
        }
    }
}

3. Save and Build:
   - Click "Save"
   - Click "Build Now"
   - Observe the Stage View
   - Click on build number
   - View "Console Output"

4. Understand Pipeline Structure:
   - pipeline {} - Root block
   - agent any - Run on any available agent
   - stages {} - Container for all stages
   - stage('name') {} - Named stage
   - steps {} - Actual build steps

VALIDATION:
-----------
- Pipeline executes successfully
- Stage view shows "Hello" stage
- Console output shows echo statements
- Build marked as successful

PRACTICE SCENARIO:
------------------
Create a pipeline with three stages: "Preparation", "Build", and "Cleanup".
Each stage should echo its purpose and current timestamp.

================================================================================
                    EXERCISE 2: MULTI-STAGE DECLARATIVE PIPELINE
================================================================================

OBJECTIVE: Create a pipeline with multiple stages

PIPELINE SCRIPT:
----------------
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                echo 'Repository: example-repo'
            }
        }
        
        stage('Build') {
            steps {
                echo 'Building application...'
                bat 'echo Compiling source files'
                bat 'timeout /t 2 /nobreak'
                echo 'Build complete'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running tests...'
                bat 'echo Executing unit tests'
                bat 'timeout /t 2 /nobreak'
                echo 'All tests passed'
            }
        }
        
        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                bat 'echo Deploying to server'
                echo 'Deployment complete'
            }
        }
    }
}

STEPS:
------
1. Create new pipeline job: "Multi-Stage-Pipeline"
2. Enter the above script
3. Save and build
4. Observe stage progression in Stage View
5. Note timing for each stage
6. Review complete console output

VALIDATION:
-----------
- All four stages execute in order
- Stage View shows all stages
- Each stage completes successfully
- Total build time displayed

PRACTICE SCENARIO:
------------------
Add a "Package" stage between "Test" and "Deploy" that creates
a deployment package. Include appropriate echo statements and commands.

================================================================================
                    EXERCISE 3: PIPELINE WITH ENVIRONMENT VARIABLES
================================================================================

OBJECTIVE: Use environment variables in pipelines

PIPELINE SCRIPT:
----------------
pipeline {
    agent any
    
    environment {
        APP_NAME = 'MyApplication'
        APP_VERSION = '1.0.0'
        BUILD_ENV = 'production'
        DEPLOY_SERVER = 'prod-server-01'
    }
    
    stages {
        stage('Display Environment') {
            steps {
                echo "Application: ${APP_NAME}"
                echo "Version: ${APP_VERSION}"
                echo "Environment: ${BUILD_ENV}"
                echo "Deploy Server: ${DEPLOY_SERVER}"
                echo "Jenkins Home: ${env.JENKINS_HOME}"
                echo "Workspace: ${env.WORKSPACE}"
            }
        }
        
        stage('Build') {
            steps {
                echo "Building ${APP_NAME} version ${APP_VERSION}"
                bat "echo Building for ${BUILD_ENV}"
            }
        }
        
        stage('Deploy') {
            steps {
                echo "Deploying to ${DEPLOY_SERVER}"
                bat "echo Deployment target: ${DEPLOY_SERVER}"
            }
        }
    }
}

STEPS:
------
1. Create pipeline: "Environment-Pipeline"
2. Enter the script above
3. Save and build
4. Review environment variable usage
5. Note both custom and Jenkins built-in variables

COMMON JENKINS ENVIRONMENT VARIABLES:
--------------------------------------
- BUILD_NUMBER - Current build number
- BUILD_ID - Current build ID
- JOB_NAME - Name of the job
- BUILD_TAG - String of jenkins-${JOB_NAME}-${BUILD_NUMBER}
- EXECUTOR_NUMBER - Executor number
- WORKSPACE - Workspace directory path
- JENKINS_HOME - Jenkins home directory
- JENKINS_URL - Jenkins URL

VALIDATION:
-----------
- Environment variables defined correctly
- Variables accessible in all stages
- Both custom and built-in variables work
- Console shows correct values

PRACTICE SCENARIO:
------------------
Create a pipeline with environment variables for database configuration:
DB_HOST, DB_PORT, DB_NAME. Use these in a "Database Setup" stage.

================================================================================
                    EXERCISE 4: PARAMETERIZED PIPELINE
================================================================================

OBJECTIVE: Create pipelines that accept parameters

PIPELINE SCRIPT:
----------------
pipeline {
    agent any
    
    parameters {
        string(name: 'ENVIRONMENT', defaultValue: 'development', 
               description: 'Target environment')
        choice(name: 'BUILD_TYPE', choices: ['debug', 'release'], 
               description: 'Build configuration')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, 
                     description: 'Execute test suite')
        text(name: 'DEPLOY_NOTES', defaultValue: '', 
             description: 'Deployment notes')
    }
    
    stages {
        stage('Display Parameters') {
            steps {
                echo "Environment: ${params.ENVIRONMENT}"
                echo "Build Type: ${params.BUILD_TYPE}"
                echo "Run Tests: ${params.RUN_TESTS}"
                echo "Deploy Notes: ${params.DEPLOY_NOTES}"
            }
        }
        
        stage('Build') {
            steps {
                echo "Building ${params.BUILD_TYPE} configuration"
                bat "echo Build type: ${params.BUILD_TYPE}"
            }
        }
        
        stage('Test') {
            when {
                expression { params.RUN_TESTS == true }
            }
            steps {
                echo 'Running tests...'
                bat 'echo Executing test suite'
            }
        }
        
        stage('Deploy') {
            steps {
                echo "Deploying to ${params.ENVIRONMENT}"
                bat "echo Target: ${params.ENVIRONMENT}"
            }
        }
    }
}

STEPS:
------
1. Create pipeline: "Parameterized-Pipeline"
2. Enter the script
3. Save
4. First build will not show parameters (known behavior)
5. After first build, click "Build with Parameters"
6. Enter parameter values and build
7. Observe conditional stage execution

VALIDATION:
-----------
- Parameters appear in build dialog
- Parameter values used throughout pipeline
- Conditional stage works correctly
- Different parameter combinations tested

PRACTICE SCENARIO:
------------------
Create a deployment pipeline with parameters: TARGET_SERVER, APP_VERSION,
BACKUP_ENABLED, and ROLLBACK_ON_FAILURE. Implement logic for each.

================================================================================
                    EXERCISE 5: PIPELINE WITH POST ACTIONS
================================================================================

OBJECTIVE: Implement post-build actions in pipelines

PIPELINE SCRIPT:
----------------
pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo 'Building application...'
                bat 'echo Build in progress'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running tests...'
                bat 'echo Tests running'
            }
        }
    }
    
    post {
        always {
            echo 'This runs regardless of build result'
            bat 'echo Cleaning up temporary files'
        }
        
        success {
            echo 'Build succeeded!'
            bat 'echo Sending success notification'
        }
        
        failure {
            echo 'Build failed!'
            bat 'echo Sending failure notification'
        }
        
        unstable {
            echo 'Build is unstable'
        }
        
        changed {
            echo 'Build result changed from previous build'
        }
    }
}

POST BLOCK CONDITIONS:
----------------------
- always: Run regardless of result
- success: Run only if successful
- failure: Run only if failed
- unstable: Run if unstable
- changed: Run if result different from previous
- fixed: Run if previous failed, current succeeded
- regression: Run if previous succeeded, current failed

STEPS:
------
1. Create pipeline: "Post-Actions-Pipeline"
2. Enter the script
3. Build successfully
4. Modify to cause failure (add: error 'Intentional failure')
5. Build again and observe different post actions
6. Fix and build again to see 'changed' action

VALIDATION:
-----------
- Post actions execute correctly
- Different conditions trigger appropriately
- Always block runs every time
- Success/failure blocks conditional

PRACTICE SCENARIO:
------------------
Create a pipeline that archives artifacts on success, sends email on failure,
and cleans workspace always. Implement using post blocks.

================================================================================
                    EXERCISE 6: SCRIPTED PIPELINE BASICS
================================================================================

OBJECTIVE: Learn scripted pipeline syntax

PIPELINE SCRIPT:
----------------
node {
    stage('Checkout') {
        echo 'Checking out code...'
        echo "Running on node: ${env.NODE_NAME}"
    }
    
    stage('Build') {
        echo 'Building application...'
        bat 'echo Compiling source'
        
        def buildNumber = env.BUILD_NUMBER
        def jobName = env.JOB_NAME
        echo "Building ${jobName} #${buildNumber}"
    }
    
    stage('Test') {
        echo 'Running tests...'
        
        try {
            bat 'echo Running unit tests'
            bat 'echo All tests passed'
        } catch (Exception e) {
            echo "Tests failed: ${e.message}"
            throw e
        }
    }
    
    stage('Deploy') {
        echo 'Deploying application...'
        
        if (env.BRANCH_NAME == 'main') {
            echo 'Deploying to production'
        } else {
            echo 'Deploying to staging'
        }
    }
}

KEY DIFFERENCES FROM DECLARATIVE:
----------------------------------
- Uses node {} instead of pipeline {}
- More flexible, imperative style
- Direct Groovy code execution
- No required structure
- More control, more complexity

STEPS:
------
1. Create pipeline: "Scripted-Pipeline"
2. Enter the script
3. Save and build
4. Compare with declarative pipeline
5. Note the flexibility of scripted syntax

VALIDATION:
-----------
- Scripted pipeline executes successfully
- Stages appear in stage view
- Groovy code executes correctly
- Try-catch error handling works

PRACTICE SCENARIO:
------------------
Convert one of your declarative pipelines to scripted syntax.
Document the differences and when you'd choose each approach.

================================================================================
                    EXERCISE 7: JENKINSFILE IN SOURCE CONTROL
================================================================================

OBJECTIVE: Store pipeline definition in source control

STEPS:
------
1. Create Jenkinsfile:
   - Create a new directory: C:\Jenkins\sample-project
   - Create file: Jenkinsfile (no extension)
   - Content:

pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Code checked out from SCM'
                bat 'dir'
            }
        }
        
        stage('Build') {
            steps {
                echo 'Building from Jenkinsfile'
                bat 'echo This pipeline is defined in source control'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running tests'
                bat 'echo Tests executed'
            }
        }
    }
}

2. Initialize Git Repository:
   - Open Command Prompt in C:\Jenkins\sample-project
   - Run: git init
   - Run: git add Jenkinsfile
   - Run: git commit -m "Add Jenkinsfile"

3. Create Pipeline from SCM:
   - Create new pipeline: "Pipeline-From-SCM"
   - In Pipeline section:
     * Definition: "Pipeline script from SCM"
     * SCM: Git
     * Repository URL: C:\Jenkins\sample-project
     * Branch: */master or */main
     * Script Path: Jenkinsfile
   - Save

4. Build Pipeline:
   - Click "Build Now"
   - Pipeline reads Jenkinsfile from repository
   - Observe execution

BENEFITS OF JENKINSFILE IN SCM:
--------------------------------
- Version controlled pipeline
- Code review for pipeline changes
- Pipeline evolves with code
- Single source of truth
- Easier collaboration

VALIDATION:
-----------
- Jenkinsfile created correctly
- Pipeline reads from SCM
- Build executes successfully
- Changes to Jenkinsfile reflected in builds

PRACTICE SCENARIO:
------------------
Create a complete project with source code and Jenkinsfile. Implement
a full CI/CD pipeline that builds, tests, and deploys the application.

================================================================================
                    EXERCISE 8: PARALLEL STAGES
================================================================================

OBJECTIVE: Execute pipeline stages in parallel

PIPELINE SCRIPT:
----------------
pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo 'Building application...'
                bat 'timeout /t 2 /nobreak'
            }
        }
        
        stage('Parallel Tests') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        echo 'Running unit tests...'
                        bat 'timeout /t 3 /nobreak'
                        echo 'Unit tests complete'
                    }
                }
                
                stage('Integration Tests') {
                    steps {
                        echo 'Running integration tests...'
                        bat 'timeout /t 3 /nobreak'
                        echo 'Integration tests complete'
                    }
                }
                
                stage('Security Scan') {
                    steps {
                        echo 'Running security scan...'
                        bat 'timeout /t 3 /nobreak'
                        echo 'Security scan complete'
                    }
                }
            }
        }
        
        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                bat 'echo Deployment complete'
            }
        }
    }
}

STEPS:
------
1. Create pipeline: "Parallel-Pipeline"
2. Enter the script
3. Save and build
4. Observe parallel execution in Stage View
5. Note reduced total build time
6. Review console output showing parallel execution

VALIDATION:
-----------
- Parallel stages execute simultaneously
- Stage View shows parallel branches
- Total time less than sequential execution
- All parallel stages complete before next stage

PRACTICE SCENARIO:
------------------
Create a pipeline that builds for multiple platforms (Windows, Linux, Mac)
in parallel, then deploys to all environments simultaneously.

================================================================================
                    EXERCISE 9: PIPELINE WITH INPUT
================================================================================

OBJECTIVE: Add manual approval steps to pipelines

PIPELINE SCRIPT:
----------------
pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo 'Building application...'
                bat 'echo Build complete'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running tests...'
                bat 'echo Tests passed'
            }
        }
        
        stage('Approval') {
            steps {
                script {
                    def userInput = input(
                        id: 'userInput',
                        message: 'Deploy to production?',
                        parameters: [
                            choice(name: 'ENVIRONMENT', 
                                   choices: ['staging', 'production'],
                                   description: 'Target environment'),
                            string(name: 'DEPLOYER_NAME',
                                   defaultValue: '',
                                   description: 'Your name')
                        ]
                    )
                    echo "Approved by: ${userInput.DEPLOYER_NAME}"
                    echo "Target: ${userInput.ENVIRONMENT}"
                    env.DEPLOY_ENV = userInput.ENVIRONMENT
                }
            }
        }
        
        stage('Deploy') {
            steps {
                echo "Deploying to ${env.DEPLOY_ENV}..."
                bat "echo Deployment to ${env.DEPLOY_ENV} complete"
            }
        }
    }
}

STEPS:
------
1. Create pipeline: "Approval-Pipeline"
2. Enter the script
3. Save and build
4. Pipeline will pause at Approval stage
5. Click on the build
6. Provide input and click "Proceed"
7. Observe deployment with selected parameters

VALIDATION:
-----------
- Pipeline pauses for input
- Input dialog displays correctly
- User input captured and used
- Pipeline continues after approval

PRACTICE SCENARIO:
------------------
Create a deployment pipeline with multiple approval gates: QA approval
after testing, Manager approval before production, and post-deployment
verification.

================================================================================
                    EXERCISE 10: ADVANCED PIPELINE FEATURES
================================================================================

OBJECTIVE: Implement advanced pipeline capabilities

PIPELINE SCRIPT:
----------------
pipeline {
    agent any
    
    options {
        timeout(time: 1, unit: 'HOURS')
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
    }
    
    triggers {
        cron('H 2 * * *')
        pollSCM('H/15 * * * *')
    }
    
    environment {
        APP_NAME = 'AdvancedApp'
        VERSION = '2.0.0'
    }
    
    stages {
        stage('Preparation') {
            steps {
                echo "Preparing ${APP_NAME} v${VERSION}"
                script {
                    currentBuild.displayName = "#${BUILD_NUMBER}-${VERSION}"
                    currentBuild.description = "Build for ${APP_NAME}"
                }
            }
        }
        
        stage('Build') {
            steps {
                echo 'Building with advanced options...'
                retry(3) {
                    bat 'echo Attempting build'
                }
            }
        }
        
        stage('Test') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    echo 'Running tests with timeout...'
                    bat 'echo Tests complete'
                }
            }
        }
        
        stage('Archive') {
            steps {
                echo 'Archiving artifacts...'
                bat 'echo Build output > artifact.txt'
                archiveArtifacts artifacts: '*.txt', fingerprint: true
            }
        }
    }
    
    post {
        always {
            echo 'Cleaning up...'
            cleanWs()
        }
    }
}

ADVANCED FEATURES EXPLAINED:
-----------------------------
- options: Pipeline-level settings
- timeout: Maximum execution time
- timestamps: Add timestamps to console
- buildDiscarder: Automatic old build cleanup
- disableConcurrentBuilds: Prevent parallel runs
- triggers: Automatic build triggers
- retry: Retry failed steps
- timeout in steps: Step-level timeout
- archiveArtifacts: Save build outputs
- cleanWs: Clean workspace

STEPS:
------
1. Create pipeline: "Advanced-Pipeline"
2. Enter the script
3. Save and build
4. Observe advanced features in action
5. Check build display name and description
6. Verify artifacts archived
7. Confirm workspace cleaned

VALIDATION:
-----------
- All advanced features working
- Timeout prevents hung builds
- Retry mechanism functions
- Artifacts archived successfully
- Workspace cleaned after build

PRACTICE SCENARIO:
------------------
Create an enterprise-grade pipeline incorporating all advanced features:
timeouts, retries, artifact archiving, notifications, and comprehensive
error handling.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Create declarative pipelines
[ ] Write scripted pipelines
[ ] Use environment variables in pipelines
[ ] Create parameterized pipelines
[ ] Implement post-build actions
[ ] Store Jenkinsfile in source control
[ ] Execute parallel stages
[ ] Add manual approval steps
[ ] Use advanced pipeline features
[ ] Choose appropriate pipeline syntax for use case

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Pipeline Syntax: https://www.jenkins.io/doc/book/pipeline/syntax/
- Pipeline Steps Reference: https://www.jenkins.io/doc/pipeline/steps/
- Pipeline Examples: https://www.jenkins.io/doc/pipeline/examples/

Tools:
- Pipeline Syntax Generator: Available in Jenkins UI
- Declarative Directive Generator: In Pipeline configuration
- Snippet Generator: For generating step code

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
05-Source-Control-Integration/README.txt

This will cover integrating Jenkins with Git, GitHub, GitLab, and other
source control systems for automated CI/CD workflows.

================================================================================
