================================================================================
                    05 - SOURCE CONTROL INTEGRATION
================================================================================

OVERVIEW:
---------
This module covers integrating Jenkins with source control management systems
including Git, GitHub, GitLab, and Bitbucket. Learn to automate builds based
on code changes, implement webhooks, and manage branch strategies.

LEARNING OBJECTIVES:
--------------------
- Integrate Jenkins with Git repositories
- Configure GitHub/GitLab webhooks
- Implement automated builds on code changes
- Manage credentials securely
- Work with multiple branches
- Implement pull request validation
- Use Git commands in pipelines

PREREQUISITES:
--------------
- Completed Module 04: Jenkins Pipelines
- Git installed on Jenkins server
- GitHub/GitLab account (for webhook exercises)
- Basic Git knowledge

================================================================================
                    EXERCISE 1: GIT INTEGRATION BASICS
================================================================================

OBJECTIVE: Configure Jenkins to work with Git repositories

STEPS:
------
1. Install Git Plugin:
   - Manage Jenkins > Manage Plugins
   - Search for "Git plugin"
   - Install if not already installed
   - Restart Jenkins if required

2. Configure Git in Global Tool Configuration:
   - Manage Jenkins > Global Tool Configuration
   - Find "Git" section
   - Name: Default
   - Path to Git executable: git (or C:\Program Files\Git\bin\git.exe)
   - Click "Save"

3. Create Local Git Repository:
   - Create directory: C:\Jenkins\test-repo
   - Open Command Prompt in that directory
   - Run:
     git init
     echo # Test Repository > README.md
     git add README.md
     git commit -m "Initial commit"

4. Create Jenkins Job with Git:
   - Create new Freestyle job: "Git-Integration-Test"
   - In Source Code Management section
   - Select "Git"
   - Repository URL: C:\Jenkins\test-repo
   - Branch Specifier: */master or */main
   - Save

5. Build and Verify:
   - Click "Build Now"
   - After build, click "Workspace"
   - Verify README.md is present
   - Check Console Output for Git operations

VALIDATION:
-----------
- Git plugin installed and configured
- Repository cloned successfully
- Workspace contains repository files
- Build completes without errors

PRACTICE SCENARIO:
------------------
Create a Git repository with multiple files and folders. Configure a Jenkins
job to clone it and list all files in the workspace.

================================================================================
                    EXERCISE 2: GITHUB INTEGRATION
================================================================================

OBJECTIVE: Integrate Jenkins with GitHub repositories

STEPS:
------
1. Install GitHub Plugin:
   - Manage Jenkins > Manage Plugins
   - Install "GitHub plugin"
   - Restart if needed

2. Create GitHub Personal Access Token:
   - Login to GitHub
   - Settings > Developer settings > Personal access tokens
   - Generate new token (classic)
   - Scopes: repo, admin:repo_hook
   - Copy token (save it securely)

3. Add GitHub Credentials in Jenkins:
   - Manage Jenkins > Manage Credentials
   - Click "(global)" domain
   - Click "Add Credentials"
   - Kind: Username with password
   - Username: your-github-username
   - Password: your-personal-access-token
   - ID: github-credentials
   - Description: GitHub Access Token
   - Click "OK"

4. Create Job with GitHub Repository:
   - Create new Pipeline: "GitHub-Integration"
   - In Pipeline section, select "Pipeline script from SCM"
   - SCM: Git
   - Repository URL: https://github.com/username/repository.git
   - Credentials: Select github-credentials
   - Branch: */main
   - Script Path: Jenkinsfile
   - Save

5. Create Jenkinsfile in Repository:
   - In your GitHub repository, create Jenkinsfile:

pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Code checked out from GitHub'
                bat 'git log -1'
            }
        }
        stage('Build') {
            steps {
                echo 'Building from GitHub repository'
            }
        }
    }
}

6. Commit and Push:
   - Commit Jenkinsfile to repository
   - Push to GitHub
   - Build Jenkins job
   - Verify it pulls from GitHub

VALIDATION:
-----------
- GitHub credentials configured
- Repository cloned from GitHub
- Jenkinsfile executed successfully
- Git log shows commit information

PRACTICE SCENARIO:
------------------
Fork a public GitHub repository, add a Jenkinsfile, and configure Jenkins
to build it automatically.

================================================================================
                    EXERCISE 3: WEBHOOK CONFIGURATION
================================================================================

OBJECTIVE: Configure GitHub webhooks for automatic builds

STEPS:
------
1. Configure Jenkins for Webhooks:
   - Ensure Jenkins is accessible from internet
   - Note your Jenkins URL: http://your-server:8080
   - If local, use ngrok or similar for testing:
     ngrok http 8080

2. Configure Job for GitHub Hook Trigger:
   - Open your GitHub-Integration job
   - In "Build Triggers" section
   - Check "GitHub hook trigger for GITScm polling"
   - Save

3. Configure GitHub Webhook:
   - Go to your GitHub repository
   - Settings > Webhooks > Add webhook
   - Payload URL: http://your-jenkins-url/github-webhook/
   - Content type: application/json
   - Which events: Just the push event
   - Active: Checked
   - Click "Add webhook"

4. Test Webhook:
   - Make a change to your repository
   - Commit and push to GitHub
   - GitHub will send webhook to Jenkins
   - Jenkins should automatically start a build
   - Check Recent Deliveries in GitHub webhook settings

5. Verify Automatic Build:
   - In Jenkins, check Build History
   - Build should appear automatically
   - Console Output should show "Started by GitHub push"

WEBHOOK PAYLOAD URL FORMAT:
---------------------------
- GitHub: http://jenkins-url/github-webhook/
- GitLab: http://jenkins-url/project/job-name
- Bitbucket: http://jenkins-url/bitbucket-hook/

VALIDATION:
-----------
- Webhook configured in GitHub
- Jenkins receives webhook notifications
- Builds trigger automatically on push
- Recent Deliveries show successful webhooks

PRACTICE SCENARIO:
------------------
Set up webhooks for multiple repositories pointing to different Jenkins jobs.
Test that each repository triggers only its corresponding job.

================================================================================
                    EXERCISE 4: BRANCH STRATEGIES
================================================================================

OBJECTIVE: Implement branch-based build strategies

STEPS:
------
1. Create Multiple Branches:
   - In your Git repository, create branches:
     git checkout -b development
     echo "Dev changes" >> dev.txt
     git add dev.txt
     git commit -m "Development changes"
     git checkout -b feature/new-feature
     echo "Feature work" >> feature.txt
     git add feature.txt
     git commit -m "Feature implementation"

2. Configure Job for Specific Branch:
   - Create job: "Development-Build"
   - Configure Git SCM
   - Branch Specifier: */development
   - Save and build
   - Verify it builds development branch

3. Configure Job for Multiple Branches:
   - Create job: "Multi-Branch-Build"
   - Branch Specifier: */development */feature/*
   - This builds development and all feature branches
   - Save

4. Branch-Specific Pipeline:
   - Create pipeline with branch logic:

pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                script {
                    def branch = env.BRANCH_NAME ?: 'unknown'
                    echo "Building branch: ${branch}"
                    
                    if (branch == 'main' || branch == 'master') {
                        echo 'Production build'
                    } else if (branch == 'development') {
                        echo 'Development build'
                    } else if (branch.startsWith('feature/')) {
                        echo 'Feature branch build'
                    }
                }
            }
        }
    }
}

5. Test Different Branches:
   - Build from different branches
   - Verify branch-specific logic executes
   - Check console output for branch name

VALIDATION:
-----------
- Can build specific branches
- Multiple branch patterns work
- Branch-specific logic executes correctly
- Branch name accessible in pipeline

PRACTICE SCENARIO:
------------------
Implement a strategy where main branch deploys to production, development
to staging, and feature branches run tests only.

================================================================================
                    EXERCISE 5: PULL REQUEST VALIDATION
================================================================================

OBJECTIVE: Automatically validate pull requests

STEPS:
------
1. Install GitHub Pull Request Builder Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "GitHub Pull Request Builder"
   - Install and restart

2. Configure GitHub PR Builder:
   - Manage Jenkins > Configure System
   - Find "GitHub Pull Request Builder" section
   - GitHub Server API URL: https://api.github.com
   - Credentials: Select github-credentials
   - Auto-manage webhooks: Checked
   - Save

3. Create PR Validation Job:
   - Create new Freestyle job: "PR-Validation"
   - Source Code Management: Git
   - Repository URL: your-github-repo
   - Credentials: github-credentials
   - Refspec: +refs/pull/*:refs/remotes/origin/pr/*
   - Branch Specifier: ${sha1}
   - In Build Triggers:
     * Check "GitHub Pull Request Builder"
     * Admin list: your-github-username
   - Add build step to run tests
   - Save

4. Create Pull Request:
   - In your repository, create a new branch
   - Make changes and push
   - Create Pull Request on GitHub
   - Jenkins should automatically build PR

5. View PR Status:
   - In GitHub PR, check status checks
   - Jenkins build status should appear
   - Click "Details" to view Jenkins build
   - Merge only if build passes

VALIDATION:
-----------
- PR builder plugin configured
- PRs trigger automatic builds
- Build status reported to GitHub
- Can view build details from PR

PRACTICE SCENARIO:
------------------
Set up PR validation that runs linting, unit tests, and integration tests.
Configure branch protection to require passing builds before merge.

================================================================================
                    EXERCISE 6: GITLAB INTEGRATION
================================================================================

OBJECTIVE: Integrate Jenkins with GitLab

STEPS:
------
1. Install GitLab Plugin:
   - Manage Jenkins > Manage Plugins
   - Install "GitLab Plugin"
   - Restart Jenkins

2. Create GitLab Access Token:
   - Login to GitLab
   - User Settings > Access Tokens
   - Name: Jenkins Integration
   - Scopes: api, read_repository, write_repository
   - Create token and copy it

3. Configure GitLab Connection:
   - Manage Jenkins > Configure System
   - Find "GitLab" section
   - Connection name: GitLab
   - GitLab host URL: https://gitlab.com
   - Credentials: Add GitLab API token
   - Test Connection
   - Save

4. Create GitLab Pipeline Job:
   - Create new Pipeline: "GitLab-Pipeline"
   - In Build Triggers:
     * Check "Build when a change is pushed to GitLab"
     * Note the webhook URL
   - Pipeline script from SCM:
     * SCM: Git
     * Repository URL: your-gitlab-repo
     * Credentials: gitlab-credentials
   - Save

5. Configure GitLab Webhook:
   - In GitLab project: Settings > Webhooks
   - URL: Jenkins webhook URL
   - Trigger: Push events, Merge request events
   - Add webhook
   - Test webhook

VALIDATION:
-----------
- GitLab plugin configured
- Connection to GitLab successful
- Webhook triggers builds
- Build status reported to GitLab

PRACTICE SCENARIO:
------------------
Set up a GitLab CI/CD pipeline that uses Jenkins for builds while
maintaining GitLab for source control and merge requests.

================================================================================
                    EXERCISE 7: CREDENTIALS MANAGEMENT
================================================================================

OBJECTIVE: Securely manage Git credentials

STEPS:
------
1. Understand Credential Types:
   - Username with password
   - SSH Username with private key
   - Secret text (for tokens)
   - Secret file
   - Certificate

2. Create SSH Key Pair:
   - Open Command Prompt
   - Run: ssh-keygen -t rsa -b 4096 -C "jenkins@example.com"
   - Save to: C:\Jenkins\.ssh\id_rsa
   - Don't set passphrase (or remember it)

3. Add SSH Key to Git Provider:
   - Copy public key: type C:\Jenkins\.ssh\id_rsa.pub
   - GitHub: Settings > SSH and GPG keys > New SSH key
   - Paste public key
   - Save

4. Add SSH Credentials to Jenkins:
   - Manage Jenkins > Manage Credentials
   - Add Credentials
   - Kind: SSH Username with private key
   - ID: git-ssh-key
   - Username: git
   - Private Key: Enter directly
   - Paste contents of C:\Jenkins\.ssh\id_rsa
   - Save

5. Use SSH in Job:
   - Create job with Git SCM
   - Repository URL: git@github.com:username/repo.git
   - Credentials: Select git-ssh-key
   - Save and build

6. Use Credentials in Pipeline:

pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git credentialsId: 'git-ssh-key',
                    url: 'git@github.com:username/repo.git',
                    branch: 'main'
            }
        }
    }
}

VALIDATION:
-----------
- SSH credentials created
- SSH key added to Git provider
- Can clone using SSH
- Credentials work in pipeline

PRACTICE SCENARIO:
------------------
Set up different credentials for different repositories: SSH for internal
repos, tokens for external repos. Document security best practices.

================================================================================
                    EXERCISE 8: GIT OPERATIONS IN PIPELINE
================================================================================

OBJECTIVE: Perform Git operations within pipelines

PIPELINE SCRIPT:
----------------
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_COMMIT_MSG = bat(
                        script: 'git log -1 --pretty=%%B',
                        returnStdout: true
                    ).trim()
                    env.GIT_AUTHOR = bat(
                        script: 'git log -1 --pretty=%%an',
                        returnStdout: true
                    ).trim()
                }
                echo "Commit: ${env.GIT_COMMIT_MSG}"
                echo "Author: ${env.GIT_AUTHOR}"
            }
        }
        
        stage('Git Info') {
            steps {
                bat 'git branch'
                bat 'git log -5 --oneline'
                bat 'git status'
                bat 'git remote -v'
            }
        }
        
        stage('Tag Build') {
            steps {
                script {
                    def tag = "build-${env.BUILD_NUMBER}"
                    bat "git tag ${tag}"
                    echo "Created tag: ${tag}"
                }
            }
        }
    }
}

USEFUL GIT COMMANDS IN JENKINS:
--------------------------------
- git log -1 --pretty=%H : Get commit hash
- git log -1 --pretty=%an : Get author name
- git log -1 --pretty=%B : Get commit message
- git rev-parse --short HEAD : Get short commit hash
- git describe --tags : Get latest tag
- git diff HEAD^ HEAD : Show changes in last commit

STEPS:
------
1. Create pipeline: "Git-Operations"
2. Enter the script above
3. Save and build
4. Review console output
5. Experiment with different Git commands

VALIDATION:
-----------
- Git commands execute successfully
- Commit information extracted
- Tags created correctly
- Git info displayed in console

PRACTICE SCENARIO:
------------------
Create a pipeline that extracts commit info, checks for specific files
changed, and conditionally runs stages based on changed files.

================================================================================
                    EXERCISE 9: SUBMODULES AND SUBTREES
================================================================================

OBJECTIVE: Work with Git submodules and subtrees

STEPS:
------
1. Create Repository with Submodule:
   - Create main repository
   - Add submodule:
     git submodule add https://github.com/user/library.git libs/library
     git commit -m "Add submodule"

2. Configure Jenkins for Submodules:
   - Create job with Git SCM
   - Repository URL: main-repo-url
   - In Additional Behaviours:
     * Click "Add"
     * Select "Advanced sub-modules behaviours"
     * Check "Recursively update submodules"
     * Check "Update tracking submodules to tip of branch"
   - Save

3. Pipeline with Submodules:

pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],
                    extensions: [[
                        $class: 'SubmoduleOption',
                        recursiveSubmodules: true,
                        trackingSubmodules: true
                    ]],
                    userRemoteConfigs: [[
                        url: 'https://github.com/user/repo.git'
                    ]]
                ])
            }
        }
        stage('Verify Submodules') {
            steps {
                bat 'git submodule status'
                bat 'dir libs\\library'
            }
        }
    }
}

4. Test Submodule Checkout:
   - Build job
   - Verify submodule directory exists
   - Check submodule is at correct commit

VALIDATION:
-----------
- Submodules cloned correctly
- Recursive submodules work
- Submodule status shows correct commits
- Can access submodule files

PRACTICE SCENARIO:
------------------
Create a project with multiple submodules representing shared libraries.
Configure Jenkins to update all submodules and build the complete project.

================================================================================
                    EXERCISE 10: ADVANCED SCM FEATURES
================================================================================

OBJECTIVE: Implement advanced source control features

STEPS:
------
1. Sparse Checkout:
   - Configure to checkout only specific directories
   - In Git SCM Additional Behaviours:
     * Add "Sparse Checkout paths"
     * Path: src/main
   - Only specified paths checked out

2. Shallow Clone:
   - In Additional Behaviours:
     * Add "Advanced clone behaviours"
     * Check "Shallow clone"
     * Depth: 1
   - Faster checkout, less disk space

3. Clean Before Checkout:
   - In Additional Behaviours:
     * Add "Clean before checkout"
     * Delete untracked nested repositories: Checked
   - Ensures clean workspace

4. Polling Ignores Commits:
   - In Additional Behaviours:
     * Add "Polling ignores commits in certain paths"
     * Excluded Regions: docs/.*
   - Don't trigger builds for doc changes

5. Complete Advanced Pipeline:

pipeline {
    agent any
    
    options {
        skipDefaultCheckout()
    }
    
    stages {
        stage('Custom Checkout') {
            steps {
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],
                    extensions: [
                        [$class: 'CleanBeforeCheckout'],
                        [$class: 'CloneOption', 
                         depth: 1, 
                         shallow: true],
                        [$class: 'SparseCheckoutPaths',
                         sparseCheckoutPaths: [[path: 'src/']]]
                    ],
                    userRemoteConfigs: [[
                        url: 'https://github.com/user/repo.git',
                        credentialsId: 'github-credentials'
                    ]]
                ])
            }
        }
        
        stage('Build') {
            steps {
                echo 'Building with optimized checkout'
                bat 'dir src'
            }
        }
    }
}

VALIDATION:
-----------
- Sparse checkout works correctly
- Shallow clone reduces checkout time
- Clean checkout ensures consistency
- Polling ignores specified paths

PRACTICE SCENARIO:
------------------
Configure a large monorepo build that only checks out relevant directories,
uses shallow clones for speed, and ignores documentation changes.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Configure Git integration in Jenkins
[ ] Integrate with GitHub repositories
[ ] Set up webhooks for automatic builds
[ ] Implement branch-based strategies
[ ] Validate pull requests automatically
[ ] Integrate with GitLab
[ ] Manage credentials securely
[ ] Perform Git operations in pipelines
[ ] Work with submodules
[ ] Use advanced SCM features

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Git Plugin: https://plugins.jenkins.io/git/
- GitHub Plugin: https://plugins.jenkins.io/github/
- GitLab Plugin: https://plugins.jenkins.io/gitlab-plugin/
- Credentials Plugin: https://plugins.jenkins.io/credentials/

Git Resources:
- Git Documentation: https://git-scm.com/doc
- GitHub Webhooks: https://docs.github.com/webhooks
- GitLab CI/CD: https://docs.gitlab.com/ee/ci/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
06-Build-Tools/README.txt

This will cover integrating Jenkins with build tools like Maven, Gradle,
and npm for automated compilation and packaging.

================================================================================
