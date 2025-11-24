================================================================================
                        03 - FREESTYLE JOBS
================================================================================

OVERVIEW:
---------
Freestyle jobs are the most flexible and straightforward job type in Jenkins.
This module covers creating, configuring, and managing freestyle jobs for
various automation tasks.

LEARNING OBJECTIVES:
--------------------
- Create and configure freestyle jobs
- Understand build triggers and scheduling
- Configure build parameters
- Implement post-build actions
- Manage build artifacts
- Configure build environment

PREREQUISITES:
--------------
- Completed Module 02: Jenkins Basics
- Understanding of Jenkins UI navigation
- Basic knowledge of build processes

================================================================================
                    EXERCISE 1: CREATE YOUR FIRST FREESTYLE JOB
================================================================================

OBJECTIVE: Create a simple freestyle job

STEPS:
------
1. Create New Job:
   - Click "New Item" from dashboard
   - Enter name: "HelloWorld-Job"
   - Select "Freestyle project"
   - Click "OK"

2. Configure General Settings:
   - Description: "My first Jenkins freestyle job"
   - Check "Discard old builds"
   - Strategy: Log Rotation
   - Max # of builds to keep: 10

3. Add Build Step:
   - Scroll to "Build" section
   - Click "Add build step"
   - Select "Execute Windows batch command"
   - Enter command:
     echo Hello from Jenkins!
     echo Build Number: %BUILD_NUMBER%
     echo Job Name: %JOB_NAME%
     date /t
     time /t

4. Save and Build:
   - Click "Save"
   - Click "Build Now"
   - Wait for build to complete
   - Build should appear in Build History

5. View Build Results:
   - Click on build #1
   - Click "Console Output"
   - Review the output
   - Verify your echo statements appear

VALIDATION:
-----------
- Job created successfully
- Build executes without errors
- Console output shows expected messages
- Build marked as successful (blue ball)

PRACTICE SCENARIO:
------------------
Create a job that displays system information using Windows commands:
systeminfo, hostname, ipconfig. Name it "System-Info-Job".

================================================================================
                    EXERCISE 2: BUILD TRIGGERS
================================================================================

OBJECTIVE: Configure different build trigger mechanisms

STEPS:
------
1. Manual Trigger (Default):
   - Already used in Exercise 1
   - User clicks "Build Now"
   - Immediate execution

2. Schedule Builds (Cron):
   - Open HelloWorld-Job configuration
   - In "Build Triggers" section
   - Check "Build periodically"
   - Schedule: H/15 * * * *
     (Runs every 15 minutes)
   - Click "?" for syntax help
   - Save configuration

3. Poll SCM Trigger:
   - Create new job: "SCM-Poll-Job"
   - In "Build Triggers"
   - Check "Poll SCM"
   - Schedule: H/5 * * * *
     (Checks SCM every 5 minutes)
   - Note: Requires SCM configuration
   - Save

4. Trigger Builds Remotely:
   - Open job configuration
   - Check "Trigger builds remotely"
   - Authentication Token: mytoken123
   - Save
   - Trigger URL format:
     http://localhost:8080/job/HelloWorld-Job/build?token=mytoken123

5. Build After Other Projects:
   - Create new job: "Downstream-Job"
   - In "Build Triggers"
   - Check "Build after other projects are built"
   - Projects to watch: HelloWorld-Job
   - Trigger: "Trigger only if build is stable"
   - Save

CRON SYNTAX REFERENCE:
----------------------
Format: MINUTE HOUR DOM MONTH DOW
- H/15 * * * * = Every 15 minutes
- 0 9 * * * = Daily at 9 AM
- 0 9 * * 1-5 = Weekdays at 9 AM
- H 0 * * 0 = Weekly on Sunday at midnight
- 0 0 1 * * = Monthly on 1st at midnight

VALIDATION:
-----------
- Scheduled build executes automatically
- Remote trigger works with token
- Downstream job triggers after upstream
- All trigger types understood

PRACTICE SCENARIO:
------------------
Create a job that runs every weekday at 8 AM, 12 PM, and 5 PM. Document
the cron expression used and explain each field.

================================================================================
                    EXERCISE 3: PARAMETERIZED BUILDS
================================================================================

OBJECTIVE: Create jobs that accept parameters

STEPS:
------
1. Enable Parameters:
   - Create new job: "Parameterized-Job"
   - Check "This project is parameterized"
   - Click "Add Parameter"

2. Add String Parameter:
   - Select "String Parameter"
   - Name: ENVIRONMENT
   - Default Value: development
   - Description: Target environment for deployment
   - Click "Add Parameter"

3. Add Choice Parameter:
   - Select "Choice Parameter"
   - Name: BUILD_TYPE
   - Choices (one per line):
     debug
     release
   - Description: Build configuration type

4. Add Boolean Parameter:
   - Select "Boolean Parameter"
   - Name: RUN_TESTS
   - Default: Checked
   - Description: Execute test suite

5. Use Parameters in Build:
   - Add build step: "Execute Windows batch command"
   - Command:
     echo Environment: %ENVIRONMENT%
     echo Build Type: %BUILD_TYPE%
     echo Run Tests: %RUN_TESTS%
     if "%RUN_TESTS%"=="true" (
       echo Running tests...
     ) else (
       echo Skipping tests
     )

6. Build with Parameters:
   - Save job
   - Click "Build with Parameters"
   - Enter/select parameter values
   - Click "Build"
   - Review console output

VALIDATION:
-----------
- Parameters appear in build dialog
- Parameter values used in build
- Different parameter combinations work
- Console shows correct parameter values

PRACTICE SCENARIO:
------------------
Create a deployment job with parameters: SERVER_NAME, PORT, APP_VERSION,
and BACKUP_BEFORE_DEPLOY. Implement logic to use these parameters.

================================================================================
                    EXERCISE 4: BUILD ENVIRONMENT CONFIGURATION
================================================================================

OBJECTIVE: Configure build environment settings

STEPS:
------
1. Delete Workspace Before Build:
   - Open job configuration
   - In "Build Environment" section
   - Check "Delete workspace before build starts"
   - Ensures clean build environment
   - Save

2. Add Timestamps:
   - Check "Add timestamps to the Console Output"
   - Requires "Timestamper" plugin
   - If not installed: Manage Jenkins > Manage Plugins
   - Save and run build
   - Verify timestamps in console output

3. Set Environment Variables:
   - Check "Inject environment variables"
   - Properties Content:
     APP_NAME=MyApplication
     APP_VERSION=1.0.0
     BUILD_ENV=production
   - Save

4. Use Environment Variables:
   - In build step, add:
     echo Application: %APP_NAME%
     echo Version: %APP_VERSION%
     echo Environment: %BUILD_ENV%
   - Save and build
   - Verify variables in output

5. Timeout Configuration:
   - Check "Abort the build if it's stuck"
   - Timeout strategy: "Absolute"
   - Timeout: 10 minutes
   - Save

VALIDATION:
-----------
- Workspace deleted before builds
- Timestamps appear in console
- Environment variables accessible
- Timeout prevents hung builds

PRACTICE SCENARIO:
------------------
Configure a job with custom environment variables for database connection:
DB_HOST, DB_PORT, DB_NAME. Use these in a build script.

================================================================================
                    EXERCISE 5: POST-BUILD ACTIONS
================================================================================

OBJECTIVE: Configure actions after build completion

STEPS:
------
1. Archive Artifacts:
   - Create new job: "Artifact-Job"
   - Add build step to create files:
     echo Build output > output.txt
     echo Build date: %DATE% >> output.txt
     mkdir artifacts
     copy output.txt artifacts\
   - In "Post-build Actions"
   - Click "Add post-build action"
   - Select "Archive the artifacts"
   - Files to archive: artifacts/*.txt
   - Save and build

2. Email Notification:
   - In "Post-build Actions"
   - Add "E-mail Notification"
   - Recipients: your-email@example.com
   - Check "Send e-mail for every unstable build"
   - Save
   - Note: Requires SMTP configuration

3. Build Other Projects:
   - In "Post-build Actions"
   - Add "Build other projects"
   - Projects to build: Downstream-Job
   - Trigger: "Trigger only if build is stable"
   - Save

4. Publish JUnit Test Results:
   - Add "Publish JUnit test result report"
   - Test report XMLs: **/test-results/*.xml
   - Note: Requires actual test results
   - Save

5. Set Build Description:
   - Add "Set build description"
   - Description: Build completed for ${ENV}
   - Save

VALIDATION:
-----------
- Artifacts archived successfully
- Can download artifacts from build page
- Email notifications sent (if configured)
- Downstream jobs triggered
- Build description set

PRACTICE SCENARIO:
------------------
Create a job that builds a project, archives build artifacts, runs tests,
publishes results, and triggers deployment job if tests pass.

================================================================================
                    EXERCISE 6: SOURCE CODE MANAGEMENT
================================================================================

OBJECTIVE: Integrate source control with freestyle jobs

STEPS:
------
1. Configure Git Repository:
   - Create new job: "Git-Integration-Job"
   - In "Source Code Management" section
   - Select "Git"
   - Repository URL: https://github.com/example/repo.git
   - Credentials: Add if private repo
   - Branch: */main

2. Configure Repository Browser:
   - Repository browser: (auto)
   - URL: Repository URL
   - Save

3. Configure Checkout Options:
   - Click "Advanced" under Git
   - Check "Clean before checkout"
   - Check "Clean after checkout"
   - Timeout: 10 minutes
   - Save

4. Use Workspace Files:
   - Add build step:
     dir
     echo Listing workspace contents
     if exist README.md (
       type README.md
     )
   - Save and build

5. View Workspace:
   - After build, click "Workspace"
   - Browse checked out files
   - Verify repository contents

VALIDATION:
-----------
- Repository cloned successfully
- Workspace contains source files
- Build can access repository files
- Clean checkout working

PRACTICE SCENARIO:
------------------
Configure a job to checkout code from a Git repository, build it using
appropriate build tool, and archive the compiled artifacts.

================================================================================
                    EXERCISE 7: BUILD STEPS SEQUENCING
================================================================================

OBJECTIVE: Create complex build sequences

STEPS:
------
1. Create Multi-Step Job:
   - Create new job: "Multi-Step-Build"
   - Add multiple build steps in sequence

2. Step 1 - Environment Check:
   - Add build step: Execute Windows batch command
   - Command:
     echo === Environment Check ===
     java -version
     echo JAVA_HOME: %JAVA_HOME%

3. Step 2 - Prepare Workspace:
   - Add build step: Execute Windows batch command
   - Command:
     echo === Preparing Workspace ===
     mkdir build
     mkdir dist
     echo Workspace prepared

4. Step 3 - Compile (Simulated):
   - Add build step: Execute Windows batch command
   - Command:
     echo === Compiling ===
     echo Compiling source files...
     timeout /t 3 /nobreak
     echo Compilation complete

5. Step 4 - Test (Simulated):
   - Add build step: Execute Windows batch command
   - Command:
     echo === Running Tests ===
     echo Running unit tests...
     timeout /t 2 /nobreak
     echo All tests passed

6. Step 5 - Package:
   - Add build step: Execute Windows batch command
   - Command:
     echo === Packaging ===
     echo Creating distribution package...
     echo Build %BUILD_NUMBER% > dist\version.txt
     echo Package created

7. Save and Build:
   - Save configuration
   - Build the job
   - Review console output
   - Verify all steps execute in order

VALIDATION:
-----------
- All build steps execute sequentially
- Each step completes successfully
- Console output shows clear progression
- Build fails if any step fails

PRACTICE SCENARIO:
------------------
Create a job with steps: checkout code, install dependencies, compile,
run tests, generate documentation, package, and archive artifacts.

================================================================================
                    EXERCISE 8: CONDITIONAL BUILD STEPS
================================================================================

OBJECTIVE: Implement conditional logic in builds

STEPS:
------
1. Install Conditional BuildStep Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "Conditional BuildStep"
   - Install and restart if needed

2. Create Conditional Job:
   - Create new job: "Conditional-Build"
   - Make it parameterized
   - Add String parameter: DEPLOY_ENV
   - Default: development

3. Add Conditional Step:
   - Add build step: "Conditional step (single)"
   - Run?: "String match"
   - Expression: ${DEPLOY_ENV}
   - Label: production
   - Build Step: Execute Windows batch command
   - Command:
     echo Deploying to PRODUCTION
     echo Extra validation required

4. Add Alternative Step:
   - Add another conditional step
   - Run?: "String match"
   - Expression: ${DEPLOY_ENV}
   - Label: development
   - Build Step: Execute Windows batch command
   - Command:
     echo Deploying to DEVELOPMENT
     echo Skipping extra validation

5. Test Conditions:
   - Save job
   - Build with DEPLOY_ENV=production
   - Build with DEPLOY_ENV=development
   - Verify different steps execute

VALIDATION:
-----------
- Conditional plugin installed
- Conditions evaluate correctly
- Different steps execute based on parameters
- Logic works as expected

PRACTICE SCENARIO:
------------------
Create a job that runs different test suites based on BUILD_TYPE parameter:
smoke tests for quick builds, full tests for release builds.

================================================================================
                    EXERCISE 9: BUILD FAILURE HANDLING
================================================================================

OBJECTIVE: Handle and recover from build failures

STEPS:
------
1. Create Failing Job:
   - Create new job: "Failure-Handling"
   - Add build step:
     echo Starting build...
     echo This will fail
     exit 1

2. Observe Failure:
   - Save and build
   - Build should fail (red ball)
   - Review console output
   - Note failure indication

3. Add Error Handling:
   - Modify build step:
     echo Starting build...
     call :risky_operation
     if errorlevel 1 (
       echo Build failed, attempting recovery...
       call :recovery
     )
     exit /b 0
     
     :risky_operation
     echo Executing risky operation
     exit /b 1
     
     :recovery
     echo Performing recovery steps
     echo Recovery complete
     exit /b 0

4. Configure Post-Build Actions:
   - Add "Editable Email Notification"
   - Trigger: Failure - Any
   - Recipients: team@example.com
   - Subject: Build Failed: $PROJECT_NAME - #$BUILD_NUMBER
   - Content: Check console output at $BUILD_URL

5. Add Build Retry:
   - Install "Naginator" plugin
   - In Post-build Actions
   - Add "Retry build after failure"
   - Maximum # of successive failed builds: 3
   - Save

VALIDATION:
-----------
- Failure detected correctly
- Error handling executes
- Notifications sent on failure
- Retry mechanism works

PRACTICE SCENARIO:
------------------
Create a job that handles network failures gracefully, retries operations,
and sends detailed failure reports to the team.

================================================================================
                    EXERCISE 10: WORKSPACE MANAGEMENT
================================================================================

OBJECTIVE: Manage build workspaces effectively

STEPS:
------
1. Understand Workspace Location:
   - Open any job
   - Click "Workspace"
   - Note the path (usually: JENKINS_HOME/workspace/JobName)
   - Browse workspace contents

2. Custom Workspace:
   - Create new job: "Custom-Workspace"
   - In "Advanced Project Options"
   - Check "Use custom workspace"
   - Directory: C:\Jenkins\custom-workspace\my-project
   - Save

3. Workspace Cleanup:
   - Install "Workspace Cleanup" plugin
   - In "Build Environment"
   - Check "Delete workspace before build starts"
   - Patterns to delete: **/*
   - In "Post-build Actions"
   - Add "Delete workspace when build is done"
   - Save

4. Workspace Sharing:
   - Create job: "Workspace-Producer"
   - Build creates files in workspace
   - Create job: "Workspace-Consumer"
   - Configure to use same custom workspace
   - Access files created by producer

5. Workspace Backup:
   - Add build step to backup workspace:
     set BACKUP_DIR=C:\Jenkins\workspace-backups\%JOB_NAME%\%BUILD_NUMBER%
     mkdir "%BACKUP_DIR%"
     xcopy /E /I /Y * "%BACKUP_DIR%"
   - Save and build

VALIDATION:
-----------
- Workspace location understood
- Custom workspace configured
- Cleanup working correctly
- Workspace sharing functional
- Backup created successfully

PRACTICE SCENARIO:
------------------
Design a workspace strategy for a team with multiple related jobs that
need to share artifacts and maintain clean build environments.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Create and configure freestyle jobs
[ ] Implement all types of build triggers
[ ] Create parameterized builds
[ ] Configure build environment settings
[ ] Implement post-build actions
[ ] Integrate source control management
[ ] Create multi-step build sequences
[ ] Implement conditional build logic
[ ] Handle build failures gracefully
[ ] Manage workspaces effectively

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Freestyle Projects: https://www.jenkins.io/doc/book/pipeline/getting-started/
- Build Triggers: https://www.jenkins.io/doc/book/pipeline/syntax/#triggers
- Post-build Actions: https://www.jenkins.io/doc/book/pipeline/syntax/#post

Plugins:
- Conditional BuildStep: https://plugins.jenkins.io/conditional-buildstep/
- Workspace Cleanup: https://plugins.jenkins.io/ws-cleanup/
- Naginator: https://plugins.jenkins.io/naginator/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
04-Jenkins-Pipelines/README.txt

This will introduce Jenkins Pipeline as Code, a more powerful and flexible
approach to defining build processes.

================================================================================
