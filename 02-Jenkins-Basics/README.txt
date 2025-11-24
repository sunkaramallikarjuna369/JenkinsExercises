================================================================================
                        02 - JENKINS BASICS
================================================================================

OVERVIEW:
---------
This module covers fundamental Jenkins concepts including UI navigation,
architecture understanding, dashboard customization, and basic configuration.
Master these basics before moving to advanced topics.

LEARNING OBJECTIVES:
--------------------
- Navigate the Jenkins user interface effectively
- Understand Jenkins architecture and components
- Customize the Jenkins dashboard
- Configure basic Jenkins settings
- Manage Jenkins system information
- Understand Jenkins terminology

PREREQUISITES:
--------------
- Completed Module 01: Installation on Windows
- Jenkins running and accessible
- Admin access to Jenkins instance

================================================================================
                    EXERCISE 1: JENKINS UI NAVIGATION
================================================================================

OBJECTIVE: Master the Jenkins user interface and navigation

STEPS:
------
1. Explore the Dashboard:
   - Login to Jenkins: http://localhost:8080
   - Observe the main dashboard layout
   - Identify: Header, Sidebar, Main Content Area
   - Note the "New Item" link in sidebar

2. Navigate the Sidebar Menu:
   - Click "New Item" - for creating jobs
   - Click "People" - view all users
   - Click "Build History" - see all builds
   - Click "Manage Jenkins" - system configuration
   - Click "My Views" - customize your view

3. Explore Manage Jenkins:
   - Click "Manage Jenkins"
   - Review all available options:
     * Configure System
     * Global Tool Configuration
     * Manage Plugins
     * Manage Nodes and Clouds
     * Configure Global Security
     * Manage Credentials
     * System Information
     * System Log
   - Don't make changes yet, just explore

4. Check System Information:
   - In Manage Jenkins, click "System Information"
   - Review:
     * Jenkins version
     * Java version
     * Operating system details
     * Environment variables
     * System properties
   - Document key information

5. View Build Queue and Executors:
   - On dashboard, find "Build Queue" (left sidebar)
   - Find "Build Executor Status"
   - Note number of executors available
   - Understand what executors do

VALIDATION:
-----------
- Can navigate to all main sections
- Understand purpose of each menu item
- System information accessible
- Dashboard layout understood

PRACTICE SCENARIO:
------------------
Create a navigation map document showing all main menu items and their
purposes. Include screenshots of each major section.

================================================================================
                    EXERCISE 2: UNDERSTANDING JENKINS ARCHITECTURE
================================================================================

OBJECTIVE: Learn Jenkins architecture and core components

CONCEPTS TO UNDERSTAND:
-----------------------

1. Jenkins Master (Controller):
   - Central coordination point
   - Schedules builds
   - Monitors agents
   - Records and presents build results
   - Handles HTTP requests

2. Jenkins Agents (Slaves):
   - Execute builds dispatched by master
   - Can run on different operating systems
   - Provide scalability
   - Isolate build environments

3. Jobs/Projects:
   - Runnable tasks configured in Jenkins
   - Types: Freestyle, Pipeline, Multi-branch, etc.
   - Contain build steps and configurations

4. Builds:
   - Single execution of a job
   - Has a unique build number
   - Produces artifacts and logs
   - Can succeed or fail

5. Workspace:
   - Directory where builds execute
   - Contains source code and build artifacts
   - Unique per job per agent

6. Plugins:
   - Extend Jenkins functionality
   - Add new features and integrations
   - Can be installed/updated/removed

EXERCISE STEPS:
---------------
1. Identify Your Architecture:
   - Navigate to "Manage Jenkins" > "Manage Nodes and Clouds"
   - Click on "Built-In Node"
   - Review node information
   - Note: This is your master node

2. Understand JENKINS_HOME:
   - Navigate to "Manage Jenkins" > "System Information"
   - Find "JENKINS_HOME" variable
   - Open Windows Explorer to that location
   - Explore the directory structure:
     * jobs/ - contains all job configurations
     * workspace/ - build workspaces
     * plugins/ - installed plugins
     * users/ - user configurations
     * secrets/ - security keys

3. Document Architecture:
   - Create a diagram showing:
     * Jenkins Master
     * Current number of executors
     * JENKINS_HOME location
     * Key directories

VALIDATION:
-----------
- Understand master-agent architecture
- Can locate JENKINS_HOME directory
- Understand purpose of each component
- Architecture diagram created

PRACTICE SCENARIO:
------------------
Write a one-page explanation of Jenkins architecture as if explaining to
a new team member. Include when you would add agents.

================================================================================
                    EXERCISE 3: DASHBOARD CUSTOMIZATION
================================================================================

OBJECTIVE: Customize Jenkins dashboard for better productivity

STEPS:
------
1. Create a New View:
   - On dashboard, click "New View" (or "+" tab)
   - Name: "My Projects"
   - Select "List View"
   - Click "OK"

2. Configure the View:
   - In "Job Filters" section:
     * Check "Recurse in subfolders"
   - In "Columns" section, add:
     * Status
     * Weather
     * Name
     * Last Success
     * Last Failure
     * Last Duration
     * Build Button
   - Click "OK"

3. Create Additional Views:
   - Create "Failed Builds" view
   - Select "List View"
   - In Job Filters:
     * Status Filter: Failed
   - Add relevant columns
   - Click "OK"

4. Set Default View:
   - Click on your preferred view
   - Note the view is now active
   - To make it default for all users:
     * Manage Jenkins > Configure System
     * Find "Default View"
     * Select your view
     * Save

5. Customize Dashboard Appearance:
   - Install "Dashboard View" plugin (if not installed)
   - Create a new view with type "Dashboard"
   - Add portlets:
     * Build Statistics
     * Test Statistics
     * Latest Builds
   - Arrange portlets as desired

VALIDATION:
-----------
- Multiple views created successfully
- Views show correct filtered jobs
- Dashboard customized to preferences
- Default view set

PRACTICE SCENARIO:
------------------
Create a view structure for a team with multiple projects: Development,
Testing, and Production views. Document the filtering criteria for each.

================================================================================
                    EXERCISE 4: JENKINS TERMINOLOGY
================================================================================

OBJECTIVE: Master Jenkins-specific terminology

KEY TERMS TO LEARN:
-------------------

1. Job/Project:
   - A configured task that Jenkins can execute
   - Example: Build a Java application

2. Build:
   - A single execution of a job
   - Has a unique number (e.g., #42)

3. Workspace:
   - Directory where job executes
   - Contains source code and artifacts

4. Artifact:
   - File produced by a build
   - Examples: JAR, WAR, ZIP files

5. Executor:
   - Slot for running builds
   - Number determines concurrent builds

6. Node:
   - Machine that can execute builds
   - Master node or agent node

7. Agent/Slave:
   - Remote machine that executes builds
   - Controlled by master

8. Pipeline:
   - Suite of plugins for continuous delivery
   - Defines build process as code

9. Stage:
   - Logical division in a pipeline
   - Examples: Build, Test, Deploy

10. Upstream/Downstream:
    - Upstream: Job that triggers another
    - Downstream: Job triggered by another

11. SCM (Source Control Management):
    - Version control system integration
    - Examples: Git, SVN

12. Trigger:
    - Condition that starts a build
    - Examples: SCM change, schedule, manual

EXERCISE:
---------
1. Create a Terminology Reference:
   - Create a document with all terms
   - Add your own definitions
   - Include examples from your Jenkins instance

2. Identify Terms in Jenkins:
   - Navigate through Jenkins UI
   - Find where each term appears
   - Take screenshots showing terms in context

VALIDATION:
-----------
- All terms understood
- Can identify terms in Jenkins UI
- Reference document created

PRACTICE SCENARIO:
------------------
Explain to a colleague the difference between a Job, Build, and Workspace
using real examples from Jenkins.

================================================================================
                    EXERCISE 5: CONFIGURE SYSTEM SETTINGS
================================================================================

OBJECTIVE: Configure essential Jenkins system settings

STEPS:
------
1. Access System Configuration:
   - Click "Manage Jenkins"
   - Click "Configure System"

2. Configure Basic Settings:
   - System Message:
     * Add: "Welcome to Jenkins - Development Environment"
     * This appears on the dashboard
   - # of executors:
     * Set to: 2 (or number of CPU cores)
     * Determines concurrent builds
   - Quiet period:
     * Set to: 5 seconds
     * Delay before build starts
   - SCM checkout retry count:
     * Set to: 3
     * Retries on checkout failure

3. Configure Jenkins Location:
   - Jenkins URL: http://localhost:8080/
   - System Admin e-mail address: admin@example.com
   - This is used for email notifications

4. Configure Usage Statistics:
   - Decide whether to send anonymous usage statistics
   - Check or uncheck based on preference

5. Save Configuration:
   - Scroll to bottom
   - Click "Save"
   - Verify settings saved successfully

VALIDATION:
-----------
- System message appears on dashboard
- Executor count updated
- Jenkins URL configured
- All settings saved

PRACTICE SCENARIO:
------------------
Configure Jenkins for a high-load environment with 8 CPU cores. Document
your executor configuration and reasoning.

================================================================================
                    EXERCISE 6: USER MANAGEMENT BASICS
================================================================================

OBJECTIVE: Understand and manage Jenkins users

STEPS:
------
1. View Existing Users:
   - Click "Manage Jenkins"
   - Click "Manage Users"
   - Review list of current users
   - Note the admin user

2. Create a New User:
   - Click "Create User"
   - Username: developer1
   - Password: Create a strong password
   - Full name: Developer One
   - E-mail: developer1@example.com
   - Click "Create User"

3. View User Details:
   - Click on "developer1"
   - Review user's page
   - Note: Builds, Configure, Delete options

4. Configure User Settings:
   - Login as developer1 (use incognito/private window)
   - Click on username (top right)
   - Click "Configure"
   - Update:
     * Description
     * Email notification preferences
   - Click "Save"

5. Test User Permissions:
   - As developer1, try to access "Manage Jenkins"
   - Note what you can and cannot do
   - Logout and login back as admin

VALIDATION:
-----------
- New user created successfully
- Can login with new user credentials
- User settings configurable
- Understand basic permissions

PRACTICE SCENARIO:
------------------
Create three users: developer, tester, and deployer. Document what
permissions each role should have in an enterprise environment.

================================================================================
                    EXERCISE 7: JENKINS LOGS AND MONITORING
================================================================================

OBJECTIVE: Learn to access and interpret Jenkins logs

STEPS:
------
1. Access System Log:
   - Click "Manage Jenkins"
   - Click "System Log"
   - Click "All Jenkins Logs"
   - Review recent log entries
   - Understand log levels: SEVERE, WARNING, INFO

2. Create Custom Log Recorder:
   - In System Log, click "Add new log recorder"
   - Name: "Security Logs"
   - Click "OK"
   - Add logger:
     * Logger: hudson.security
     * Log level: ALL
   - Click "Save"

3. View Log Files:
   - Navigate to JENKINS_HOME directory
   - Open: logs/jenkins.log
   - Review log format and content
   - Note timestamps and log levels

4. Monitor Build Logs:
   - Create a simple test job (we'll learn this in next module)
   - Run the job
   - Click on build number
   - Click "Console Output"
   - Review build log

5. Configure Log Rotation:
   - Manage Jenkins > System Information
   - Note log file location
   - Create a plan for log rotation
   - Document log retention policy

VALIDATION:
-----------
- Can access system logs
- Custom log recorder created
- Understand log levels
- Can locate log files

PRACTICE SCENARIO:
------------------
Create a monitoring checklist for daily Jenkins health checks. Include
which logs to review and what to look for.

================================================================================
                    EXERCISE 8: JENKINS SCRIPT CONSOLE
================================================================================

OBJECTIVE: Learn to use Jenkins Script Console for administration

STEPS:
------
1. Access Script Console:
   - Click "Manage Jenkins"
   - Click "Script Console"
   - Read the warning message
   - Understand this runs Groovy scripts

2. Run Basic Information Scripts:
   - Get Jenkins Version:
     println(Jenkins.instance.getVersion())
   - Click "Run"
   - View output

3. List All Jobs:
   - Enter script:
     Jenkins.instance.getAllItems(Job.class).each {
       println(it.fullName)
     }
   - Click "Run"
   - View list of jobs (may be empty if no jobs yet)

4. Get System Properties:
   - Enter script:
     System.getProperties().each { key, value ->
       println("${key} = ${value}")
     }
   - Click "Run"
   - Review system properties

5. Safety Reminder:
   - Document: Never run unknown scripts
   - Script console has full system access
   - Always test in development first
   - Keep a backup before running scripts

VALIDATION:
-----------
- Can access script console
- Successfully ran basic scripts
- Understand security implications
- Documented safety practices

PRACTICE SCENARIO:
------------------
Research and document 5 useful Groovy scripts for Jenkins administration.
Include what each script does and when to use it.

================================================================================
                    EXERCISE 9: JENKINS CLI BASICS
================================================================================

OBJECTIVE: Learn to use Jenkins Command Line Interface

STEPS:
------
1. Download Jenkins CLI:
   - Navigate to: http://localhost:8080/cli
   - Download jenkins-cli.jar
   - Save to: C:\Jenkins\jenkins-cli.jar

2. Test CLI Connection:
   - Open Command Prompt
   - Navigate to: cd C:\Jenkins
   - Run: java -jar jenkins-cli.jar -s http://localhost:8080/ help
   - View available commands

3. Authenticate CLI:
   - In Jenkins web UI, click your username
   - Click "Configure"
   - Click "Add new Token"
   - Generate token and copy it
   - Use token for authentication:
     java -jar jenkins-cli.jar -s http://localhost:8080/ -auth username:token help

4. Run Basic CLI Commands:
   - List jobs:
     java -jar jenkins-cli.jar -s http://localhost:8080/ -auth username:token list-jobs
   - Get version:
     java -jar jenkins-cli.jar -s http://localhost:8080/ -auth username:token version
   - Who am I:
     java -jar jenkins-cli.jar -s http://localhost:8080/ -auth username:token who-am-i

5. Create CLI Alias (Optional):
   - Create batch file: jenkins-cli.bat
   - Content:
     @echo off
     java -jar C:\Jenkins\jenkins-cli.jar -s http://localhost:8080/ -auth username:token %*
   - Save in PATH directory
   - Test: jenkins-cli version

VALIDATION:
-----------
- CLI jar downloaded successfully
- Can connect to Jenkins via CLI
- Authentication working
- Basic commands executed

PRACTICE SCENARIO:
------------------
Create a batch script that uses Jenkins CLI to get system status and
email it to administrators. Document the commands used.

================================================================================
                    EXERCISE 10: JENKINS BEST PRACTICES
================================================================================

OBJECTIVE: Learn Jenkins best practices for enterprise use

BEST PRACTICES TO IMPLEMENT:
-----------------------------

1. Regular Backups:
   - Schedule weekly JENKINS_HOME backups
   - Test backup restoration quarterly
   - Store backups off-site
   - Document backup procedures

2. Security:
   - Use strong passwords
   - Enable HTTPS (covered in security module)
   - Limit admin access
   - Regular security audits
   - Keep Jenkins updated

3. Resource Management:
   - Configure appropriate executor count
   - Monitor disk space
   - Clean old builds regularly
   - Use build discarders

4. Organization:
   - Use folders for job organization
   - Consistent naming conventions
   - Document job purposes
   - Use views effectively

5. Monitoring:
   - Review logs regularly
   - Monitor build trends
   - Track plugin updates
   - Watch for security advisories

6. Documentation:
   - Document custom configurations
   - Maintain runbooks
   - Keep architecture diagrams updated
   - Document disaster recovery procedures

EXERCISE:
---------
1. Create a Best Practices Checklist:
   - List all practices relevant to your environment
   - Assign responsibility for each
   - Set review frequency
   - Document current compliance

2. Implement Quick Wins:
   - Add system message to dashboard
   - Create organized views
   - Set up basic monitoring
   - Document current configuration

VALIDATION:
-----------
- Best practices checklist created
- Quick wins implemented
- Documentation started
- Compliance tracked

PRACTICE SCENARIO:
------------------
You're setting up Jenkins for a new enterprise project. Create a
comprehensive setup checklist incorporating all best practices learned.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Navigate all sections of Jenkins UI confidently
[ ] Explain Jenkins architecture components
[ ] Customize dashboard with multiple views
[ ] Define all key Jenkins terminology
[ ] Configure basic system settings
[ ] Create and manage users
[ ] Access and interpret Jenkins logs
[ ] Use Jenkins Script Console safely
[ ] Execute basic Jenkins CLI commands
[ ] Apply Jenkins best practices

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Jenkins User Handbook: https://www.jenkins.io/doc/book/
- Jenkins Glossary: https://www.jenkins.io/doc/book/glossary/
- Jenkins CLI: https://www.jenkins.io/doc/book/managing/cli/

Community:
- Jenkins Community: https://community.jenkins.io/
- Jenkins Blog: https://www.jenkins.io/node/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
03-Freestyle-Jobs/README.txt

This will cover creating and configuring freestyle jobs, the foundation
of Jenkins automation.

================================================================================
