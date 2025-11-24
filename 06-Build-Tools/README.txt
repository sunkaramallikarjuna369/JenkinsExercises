================================================================================
                        06 - BUILD TOOLS INTEGRATION
================================================================================

OVERVIEW:
---------
This module covers integrating Jenkins with popular build tools including
Maven, Gradle, npm, and MSBuild. Learn to automate compilation, dependency
management, and packaging for various technology stacks.

LEARNING OBJECTIVES:
--------------------
- Configure Maven in Jenkins
- Build Java projects with Maven
- Integrate Gradle builds
- Build Node.js projects with npm
- Use MSBuild for .NET projects
- Manage build tool versions
- Cache dependencies for faster builds
- Publish build artifacts

PREREQUISITES:
--------------
- Completed Module 05: Source Control Integration
- Understanding of build processes
- Familiarity with at least one build tool

================================================================================
                    EXERCISE 1: MAVEN INTEGRATION
================================================================================

OBJECTIVE: Configure and use Maven in Jenkins

STEPS:
------
1. Install Maven Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "Maven Integration plugin"
   - Install and restart if needed

2. Configure Maven in Global Tool Configuration:
   - Manage Jenkins > Global Tool Configuration
   - Find "Maven" section
   - Click "Add Maven"
   - Name: Maven-3.9
   - Check "Install automatically"
   - Version: 3.9.x (latest)
   - Click "Save"

3. Create Sample Maven Project:
   - Create directory: C:\Jenkins\maven-project
   - Create pom.xml:

<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    
    <groupId>com.example</groupId>
    <artifactId>sample-app</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>
    
    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
    </properties>
</project>

4. Create Maven Pipeline:

pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git url: 'file:///C:/Jenkins/maven-project'
            }
        }
        
        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }
        
        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }
        
        stage('Package') {
            steps {
                bat 'mvn package'
            }
        }
    }
    
    post {
        success {
            archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
        }
    }
}

5. Build and Verify:
   - Create pipeline job: "Maven-Build"
   - Enter pipeline script
   - Save and build
   - Verify Maven downloads and builds

VALIDATION:
-----------
- Maven installed automatically
- Build executes successfully
- Artifacts created in target directory
- JAR file archived

PRACTICE SCENARIO:
------------------
Create a multi-module Maven project with parent and child modules.
Configure Jenkins to build all modules and archive artifacts from each.

================================================================================
                    EXERCISE 2: GRADLE INTEGRATION
================================================================================

OBJECTIVE: Build projects using Gradle

STEPS:
------
1. Install Gradle Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "Gradle Plugin"
   - Install and restart

2. Configure Gradle:
   - Manage Jenkins > Global Tool Configuration
   - Find "Gradle" section
   - Add Gradle
   - Name: Gradle-8.0
   - Install automatically: Checked
   - Version: 8.0 or latest
   - Save

3. Create Sample Gradle Project:
   - Create directory: C:\Jenkins\gradle-project
   - Create build.gradle:

plugins {
    id 'java'
    id 'application'
}

group = 'com.example'
version = '1.0-SNAPSHOT'

repositories {
    mavenCentral()
}

dependencies {
    testImplementation 'junit:junit:4.13.2'
}

application {
    mainClass = 'com.example.Main'
}

4. Create Gradle Pipeline:

pipeline {
    agent any
    
    tools {
        gradle 'Gradle-8.0'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git url: 'file:///C:/Jenkins/gradle-project'
            }
        }
        
        stage('Build') {
            steps {
                bat 'gradle clean build'
            }
        }
        
        stage('Test') {
            steps {
                bat 'gradle test'
            }
        }
        
        stage('Assemble') {
            steps {
                bat 'gradle assemble'
            }
        }
    }
    
    post {
        always {
            junit '**/build/test-results/test/*.xml'
        }
        success {
            archiveArtifacts artifacts: 'build/libs/*.jar'
        }
    }
}

5. Build Project:
   - Create pipeline: "Gradle-Build"
   - Enter script
   - Save and build
   - Verify Gradle wrapper downloads and builds

GRADLE COMMON TASKS:
--------------------
- gradle clean: Clean build directory
- gradle build: Compile, test, and package
- gradle test: Run tests
- gradle assemble: Build without tests
- gradle jar: Create JAR file
- gradle dependencies: Show dependencies

VALIDATION:
-----------
- Gradle configured correctly
- Build executes successfully
- Tests run and results published
- Artifacts archived

PRACTICE SCENARIO:
------------------
Create a Gradle multi-project build with subprojects. Configure Jenkins
to build specific subprojects based on parameters.

================================================================================
                    EXERCISE 3: NPM AND NODE.JS INTEGRATION
================================================================================

OBJECTIVE: Build Node.js projects with npm

STEPS:
------
1. Install NodeJS Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "NodeJS Plugin"
   - Install and restart

2. Configure Node.js:
   - Manage Jenkins > Global Tool Configuration
   - Find "NodeJS" section
   - Add NodeJS
   - Name: NodeJS-18
   - Install automatically: Checked
   - Version: NodeJS 18.x
   - Global npm packages: (leave empty for now)
   - Save

3. Create Sample Node.js Project:
   - Create directory: C:\Jenkins\nodejs-project
   - Create package.json:

{
  "name": "sample-app",
  "version": "1.0.0",
  "description": "Sample Node.js application",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "test": "echo \"Running tests...\" && exit 0",
    "build": "echo \"Building application...\" && exit 0"
  },
  "dependencies": {
    "express": "^4.18.0"
  },
  "devDependencies": {
    "jest": "^29.0.0"
  }
}

4. Create Node.js Pipeline:

pipeline {
    agent any
    
    tools {
        nodejs 'NodeJS-18'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git url: 'file:///C:/Jenkins/nodejs-project'
            }
        }
        
        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }
        
        stage('Lint') {
            steps {
                bat 'npm run lint || echo "Linting skipped"'
            }
        }
        
        stage('Test') {
            steps {
                bat 'npm test'
            }
        }
        
        stage('Build') {
            steps {
                bat 'npm run build'
            }
        }
    }
    
    post {
        always {
            cleanWs()
        }
    }
}

5. Build Project:
   - Create pipeline: "NodeJS-Build"
   - Enter script
   - Save and build
   - Verify npm installs dependencies

NPM COMMON COMMANDS:
--------------------
- npm install: Install dependencies
- npm test: Run tests
- npm run build: Run build script
- npm run lint: Run linter
- npm audit: Check for vulnerabilities
- npm ci: Clean install (for CI/CD)

VALIDATION:
-----------
- Node.js installed correctly
- npm commands execute successfully
- Dependencies installed
- Build completes successfully

PRACTICE SCENARIO:
------------------
Create a React or Angular application. Configure Jenkins to install
dependencies, run linting, execute tests, and build production bundle.

================================================================================
                    EXERCISE 4: MSBUILD FOR .NET PROJECTS
================================================================================

OBJECTIVE: Build .NET projects using MSBuild

STEPS:
------
1. Install MSBuild Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "MSBuild Plugin"
   - Install and restart

2. Configure MSBuild:
   - Manage Jenkins > Global Tool Configuration
   - Find "MSBuild" section
   - Add MSBuild
   - Name: MSBuild-17
   - Path to MSBuild: C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe
   - (Adjust path based on your Visual Studio installation)
   - Save

3. Create Sample .NET Project:
   - Create directory: C:\Jenkins\dotnet-project
   - Create simple .csproj file or use existing project

4. Create MSBuild Pipeline:

pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                git url: 'file:///C:/Jenkins/dotnet-project'
            }
        }
        
        stage('Restore') {
            steps {
                bat 'nuget restore MyProject.sln'
            }
        }
        
        stage('Build') {
            steps {
                bat '"C:\\Program Files\\Microsoft Visual Studio\\2022\\Community\\MSBuild\\Current\\Bin\\MSBuild.exe" MyProject.sln /p:Configuration=Release /p:Platform="Any CPU"'
            }
        }
        
        stage('Test') {
            steps {
                bat 'vstest.console.exe **\\bin\\Release\\*Tests.dll'
            }
        }
    }
    
    post {
        success {
            archiveArtifacts artifacts: '**/bin/Release/*.dll', fingerprint: true
        }
    }
}

MSBUILD COMMON OPTIONS:
-----------------------
- /p:Configuration=Release: Build configuration
- /p:Platform="Any CPU": Target platform
- /t:Clean: Clean build
- /t:Rebuild: Clean and build
- /m: Multi-processor build
- /v:detailed: Verbose output

VALIDATION:
-----------
- MSBuild configured correctly
- NuGet restores packages
- Build completes successfully
- Assemblies created

PRACTICE SCENARIO:
------------------
Create a .NET solution with multiple projects. Configure Jenkins to
restore packages, build all projects, run unit tests, and create NuGet packages.

================================================================================
                    EXERCISE 5: DEPENDENCY CACHING
================================================================================

OBJECTIVE: Implement dependency caching for faster builds

STEPS:
------
1. Maven Dependency Caching:

pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    stages {
        stage('Cache Dependencies') {
            steps {
                script {
                    def m2Cache = 'C:\\Jenkins\\.m2\\repository'
                    bat "if not exist \"${m2Cache}\" mkdir \"${m2Cache}\""
                    env.MAVEN_OPTS = "-Dmaven.repo.local=${m2Cache}"
                }
            }
        }
        
        stage('Build') {
            steps {
                bat 'mvn clean package -Dmaven.repo.local=C:\\Jenkins\\.m2\\repository'
            }
        }
    }
}

2. npm Dependency Caching:

pipeline {
    agent any
    
    tools {
        nodejs 'NodeJS-18'
    }
    
    stages {
        stage('Cache npm') {
            steps {
                script {
                    def npmCache = 'C:\\Jenkins\\.npm-cache'
                    bat "if not exist \"${npmCache}\" mkdir \"${npmCache}\""
                    bat "npm config set cache ${npmCache}"
                }
            }
        }
        
        stage('Install') {
            steps {
                bat 'npm ci --cache C:\\Jenkins\\.npm-cache'
            }
        }
    }
}

3. Gradle Dependency Caching:

pipeline {
    agent any
    
    tools {
        gradle 'Gradle-8.0'
    }
    
    environment {
        GRADLE_USER_HOME = 'C:\\Jenkins\\.gradle'
    }
    
    stages {
        stage('Build') {
            steps {
                bat 'gradle build --build-cache'
            }
        }
    }
}

CACHING BENEFITS:
-----------------
- Faster build times
- Reduced network usage
- More reliable builds
- Lower dependency on external repositories

VALIDATION:
-----------
- Cache directories created
- Dependencies cached correctly
- Subsequent builds faster
- Cache reused across builds

PRACTICE SCENARIO:
------------------
Implement a caching strategy for a large project with many dependencies.
Measure build time improvement with and without caching.

================================================================================
                    EXERCISE 6: MULTI-TOOL BUILD PIPELINE
================================================================================

OBJECTIVE: Build projects using multiple build tools

PIPELINE SCRIPT:
----------------
pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
        nodejs 'NodeJS-18'
        gradle 'Gradle-8.0'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/user/multi-tool-project.git'
            }
        }
        
        stage('Build Backend (Maven)') {
            steps {
                dir('backend') {
                    bat 'mvn clean package'
                }
            }
        }
        
        stage('Build Frontend (npm)') {
            steps {
                dir('frontend') {
                    bat 'npm install'
                    bat 'npm run build'
                }
            }
        }
        
        stage('Build Services (Gradle)') {
            steps {
                dir('services') {
                    bat 'gradle build'
                }
            }
        }
        
        stage('Package Application') {
            steps {
                bat 'echo Packaging complete application'
                bat 'mkdir dist'
                bat 'xcopy backend\\target\\*.jar dist\\'
                bat 'xcopy frontend\\build\\* dist\\frontend\\ /E /I'
                bat 'xcopy services\\build\\libs\\*.jar dist\\services\\'
            }
        }
    }
    
    post {
        success {
            archiveArtifacts artifacts: 'dist/**/*', fingerprint: true
        }
    }
}

STEPS:
------
1. Create multi-tool project structure
2. Configure all required tools in Jenkins
3. Create pipeline with multiple tool stages
4. Build and verify all components
5. Package complete application

VALIDATION:
-----------
- All build tools work together
- Each component builds successfully
- Complete application packaged
- Artifacts archived correctly

PRACTICE SCENARIO:
------------------
Create a microservices application with Java backend, React frontend,
and Python services. Configure Jenkins to build all components.

================================================================================
                    EXERCISE 7: BUILD TOOL VERSION MANAGEMENT
================================================================================

OBJECTIVE: Manage multiple versions of build tools

STEPS:
------
1. Configure Multiple Maven Versions:
   - Global Tool Configuration
   - Add Maven-3.8
   - Add Maven-3.9
   - Save

2. Configure Multiple Node.js Versions:
   - Add NodeJS-16
   - Add NodeJS-18
   - Add NodeJS-20
   - Save

3. Version-Specific Pipeline:

pipeline {
    agent any
    
    parameters {
        choice(name: 'MAVEN_VERSION', 
               choices: ['Maven-3.8', 'Maven-3.9'],
               description: 'Maven version to use')
        choice(name: 'NODE_VERSION',
               choices: ['NodeJS-16', 'NodeJS-18', 'NodeJS-20'],
               description: 'Node.js version to use')
    }
    
    stages {
        stage('Build with Selected Versions') {
            steps {
                script {
                    def mavenTool = tool name: params.MAVEN_VERSION, type: 'maven'
                    def nodeTool = tool name: params.NODE_VERSION, type: 'nodejs'
                    
                    bat "\"${mavenTool}\\bin\\mvn\" --version"
                    bat "\"${nodeTool}\\node\" --version"
                }
            }
        }
    }
}

4. Matrix Build with Multiple Versions:

pipeline {
    agent any
    
    stages {
        stage('Test Multiple Versions') {
            matrix {
                axes {
                    axis {
                        name 'MAVEN_VERSION'
                        values 'Maven-3.8', 'Maven-3.9'
                    }
                }
                stages {
                    stage('Build') {
                        tools {
                            maven "${MAVEN_VERSION}"
                        }
                        steps {
                            bat 'mvn --version'
                            bat 'mvn clean test'
                        }
                    }
                }
            }
        }
    }
}

VALIDATION:
-----------
- Multiple versions configured
- Can select version via parameters
- Matrix builds test all versions
- Version-specific builds work

PRACTICE SCENARIO:
------------------
Configure Jenkins to test your application against multiple Java versions
(11, 17, 21) and multiple Node.js versions (16, 18, 20) in parallel.

================================================================================
                    EXERCISE 8: CUSTOM BUILD SCRIPTS
================================================================================

OBJECTIVE: Integrate custom build scripts with Jenkins

STEPS:
------
1. Create Custom Build Script (build.bat):

@echo off
echo ========================================
echo Custom Build Script
echo ========================================

echo Step 1: Cleaning...
if exist build rmdir /s /q build
mkdir build

echo Step 2: Compiling...
timeout /t 2 /nobreak > nul
echo Compilation complete

echo Step 3: Running tests...
timeout /t 2 /nobreak > nul
echo Tests passed

echo Step 4: Packaging...
echo Build output > build\application.txt
echo Packaging complete

echo ========================================
echo Build Successful!
echo ========================================
exit /b 0

2. Create Pipeline Using Custom Script:

pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                git url: 'file:///C:/Jenkins/custom-build-project'
            }
        }
        
        stage('Execute Custom Build') {
            steps {
                bat 'build.bat'
            }
        }
        
        stage('Verify Build') {
            steps {
                bat 'if exist build\\application.txt (echo Build verified) else (exit 1)'
            }
        }
    }
    
    post {
        success {
            archiveArtifacts artifacts: 'build/**/*'
        }
    }
}

3. Parameterized Custom Build:

@echo off
set BUILD_TYPE=%1
set VERSION=%2

echo Building %BUILD_TYPE% version %VERSION%

if "%BUILD_TYPE%"=="debug" (
    echo Debug build configuration
) else if "%BUILD_TYPE%"=="release" (
    echo Release build configuration
) else (
    echo Unknown build type
    exit /b 1
)

echo Build complete
exit /b 0

4. Call with Parameters:

pipeline {
    agent any
    
    parameters {
        choice(name: 'BUILD_TYPE', choices: ['debug', 'release'])
        string(name: 'VERSION', defaultValue: '1.0.0')
    }
    
    stages {
        stage('Build') {
            steps {
                bat "build.bat ${params.BUILD_TYPE} ${params.VERSION}"
            }
        }
    }
}

VALIDATION:
-----------
- Custom scripts execute successfully
- Parameters passed correctly
- Build artifacts created
- Error handling works

PRACTICE SCENARIO:
------------------
Create a comprehensive build script that handles compilation, testing,
code analysis, and packaging. Integrate with Jenkins and add error handling.

================================================================================
                    EXERCISE 9: BUILD ARTIFACT MANAGEMENT
================================================================================

OBJECTIVE: Manage and publish build artifacts

STEPS:
------
1. Archive Artifacts Pipeline:

pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    stages {
        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }
        
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true,
                                 onlyIfSuccessful: true
                
                archiveArtifacts artifacts: 'target/*.war',
                                 allowEmptyArchive: true
            }
        }
    }
}

2. Publish to Artifact Repository:

pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    stages {
        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }
        
        stage('Deploy to Nexus') {
            steps {
                bat 'mvn deploy -DskipTests'
            }
        }
    }
}

3. Copy Artifacts Between Jobs:

pipeline {
    agent any
    
    stages {
        stage('Copy Artifacts') {
            steps {
                copyArtifacts projectName: 'Upstream-Build',
                             filter: '**/*.jar',
                             target: 'libs/'
            }
        }
        
        stage('Use Artifacts') {
            steps {
                bat 'dir libs'
                bat 'echo Using artifacts from upstream build'
            }
        }
    }
}

ARTIFACT MANAGEMENT BEST PRACTICES:
------------------------------------
- Use fingerprinting for tracking
- Archive only necessary artifacts
- Set retention policies
- Use artifact repositories (Nexus, Artifactory)
- Version artifacts properly
- Clean old artifacts regularly

VALIDATION:
-----------
- Artifacts archived successfully
- Fingerprinting works
- Can copy artifacts between jobs
- Artifacts accessible for download

PRACTICE SCENARIO:
------------------
Set up a complete artifact management workflow: build artifacts, publish
to Nexus/Artifactory, version them, and implement retention policies.

================================================================================
                    EXERCISE 10: BUILD OPTIMIZATION
================================================================================

OBJECTIVE: Optimize build performance

STRATEGIES:
-----------

1. Parallel Builds:

pipeline {
    agent any
    
    stages {
        stage('Parallel Builds') {
            parallel {
                stage('Build Module A') {
                    steps {
                        bat 'mvn -pl module-a clean package'
                    }
                }
                stage('Build Module B') {
                    steps {
                        bat 'mvn -pl module-b clean package'
                    }
                }
                stage('Build Module C') {
                    steps {
                        bat 'mvn -pl module-c clean package'
                    }
                }
            }
        }
    }
}

2. Incremental Builds:

pipeline {
    agent any
    
    stages {
        stage('Incremental Build') {
            steps {
                bat 'mvn clean package -DskipTests=false -Dmaven.test.skip=false'
            }
        }
    }
}

3. Skip Unnecessary Steps:

pipeline {
    agent any
    
    parameters {
        booleanParam(name: 'SKIP_TESTS', defaultValue: false)
    }
    
    stages {
        stage('Build') {
            steps {
                script {
                    def skipTests = params.SKIP_TESTS ? '-DskipTests' : ''
                    bat "mvn clean package ${skipTests}"
                }
            }
        }
    }
}

OPTIMIZATION TECHNIQUES:
------------------------
- Use build caching
- Parallel execution
- Incremental builds
- Skip unnecessary steps
- Optimize dependencies
- Use faster build tools
- Distribute builds across agents

VALIDATION:
-----------
- Build time reduced
- Parallel builds work correctly
- Incremental builds functional
- Optimization measurable

PRACTICE SCENARIO:
------------------
Analyze a slow build, identify bottlenecks, and implement optimizations.
Document before/after build times and improvements made.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Configure and use Maven in Jenkins
[ ] Build projects with Gradle
[ ] Integrate npm for Node.js projects
[ ] Use MSBuild for .NET projects
[ ] Implement dependency caching
[ ] Build multi-tool projects
[ ] Manage build tool versions
[ ] Create custom build scripts
[ ] Manage and publish artifacts
[ ] Optimize build performance

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Maven Plugin: https://plugins.jenkins.io/maven-plugin/
- Gradle Plugin: https://plugins.jenkins.io/gradle/
- NodeJS Plugin: https://plugins.jenkins.io/nodejs/
- MSBuild Plugin: https://plugins.jenkins.io/msbuild/

Build Tools:
- Maven: https://maven.apache.org/
- Gradle: https://gradle.org/
- npm: https://www.npmjs.com/
- MSBuild: https://docs.microsoft.com/msbuild/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
07-Testing-Integration/README.txt

This will cover integrating various testing frameworks and tools with Jenkins
for automated testing in your CI/CD pipeline.

================================================================================
