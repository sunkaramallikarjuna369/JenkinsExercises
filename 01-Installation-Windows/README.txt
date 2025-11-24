================================================================================
                    01 - JENKINS INSTALLATION ON WINDOWS
================================================================================

OVERVIEW:
---------
This module covers the complete installation and initial setup of Jenkins on
Windows operating systems. You'll learn system requirements, installation
methods, initial configuration, and troubleshooting.

LEARNING OBJECTIVES:
--------------------
- Understand Jenkins system requirements
- Install Jenkins on Windows using multiple methods
- Configure Jenkins initial setup
- Verify successful installation
- Troubleshoot common installation issues

PREREQUISITES:
--------------
- Windows 10 or Windows Server 2016+ (64-bit)
- Administrator access to the Windows machine
- Internet connection for downloading Jenkins
- Basic understanding of Windows command line

================================================================================
                              EXERCISE 1: SYSTEM PREPARATION
================================================================================

OBJECTIVE: Prepare your Windows system for Jenkins installation

STEPS:
------
1. Check System Requirements:
   - Open Command Prompt as Administrator
   - Run: systeminfo
   - Verify: Windows 10/11 or Server 2016+, 64-bit, minimum 4GB RAM

2. Install Java Development Kit (JDK):
   - Download JDK 11 or JDK 17 from:
     https://adoptium.net/ or https://www.oracle.com/java/technologies/downloads/
   - Run the installer and follow the wizard
   - Choose installation directory (e.g., C:\Program Files\Java\jdk-17)
   - Complete installation

3. Set JAVA_HOME Environment Variable:
   - Open System Properties > Advanced > Environment Variables
   - Under System Variables, click "New"
   - Variable name: JAVA_HOME
   - Variable value: C:\Program Files\Java\jdk-17 (your JDK path)
   - Click OK

4. Update PATH Variable:
   - In System Variables, find "Path" and click "Edit"
   - Click "New" and add: %JAVA_HOME%\bin
   - Click OK on all dialogs

5. Verify Java Installation:
   - Open new Command Prompt
   - Run: java -version
   - Run: javac -version
   - Verify both commands show Java version

VALIDATION:
-----------
- Java version command shows JDK 11 or 17
- JAVA_HOME is correctly set
- No error messages when running java commands

PRACTICE SCENARIO:
------------------
Document the exact Java version installed and the complete JAVA_HOME path.
Create a text file named "system-info.txt" with this information.

================================================================================
                    EXERCISE 2: JENKINS INSTALLATION (WAR FILE)
================================================================================

OBJECTIVE: Install Jenkins using the WAR file method

STEPS:
------
1. Download Jenkins WAR File:
   - Visit: https://www.jenkins.io/download/
   - Download the latest LTS WAR file (jenkins.war)
   - Save to: C:\Jenkins\jenkins.war

2. Create Jenkins Directory Structure:
   - Open Command Prompt as Administrator
   - Run: mkdir C:\Jenkins
   - Run: mkdir C:\Jenkins\jenkins_home

3. Set JENKINS_HOME Environment Variable:
   - Open System Properties > Advanced > Environment Variables
   - Under System Variables, click "New"
   - Variable name: JENKINS_HOME
   - Variable value: C:\Jenkins\jenkins_home
   - Click OK

4. Start Jenkins:
   - Open Command Prompt as Administrator
   - Navigate to Jenkins directory: cd C:\Jenkins
   - Run: java -jar jenkins.war --httpPort=8080
   - Wait for "Jenkins is fully up and running" message

5. Access Jenkins Web Interface:
   - Open browser and navigate to: http://localhost:8080
   - You should see the "Unlock Jenkins" page

VALIDATION:
-----------
- Jenkins starts without errors
- Web interface is accessible at http://localhost:8080
- "Unlock Jenkins" page is displayed

PRACTICE SCENARIO:
------------------
Start Jenkins on a different port (8081) and document the command used.
Take a screenshot of the Jenkins startup console output.

================================================================================
                EXERCISE 3: JENKINS INSTALLATION (WINDOWS INSTALLER)
================================================================================

OBJECTIVE: Install Jenkins using the native Windows installer

STEPS:
------
1. Download Jenkins Windows Installer:
   - Visit: https://www.jenkins.io/download/
   - Download the Windows installer (.msi file)
   - Save to your Downloads folder

2. Run the Installer:
   - Double-click the downloaded .msi file
   - Click "Next" on the welcome screen
   - Accept the license agreement

3. Choose Installation Directory:
   - Default: C:\Program Files\Jenkins
   - Or choose custom location
   - Click "Next"

4. Configure Service:
   - Service Name: Jenkins
   - Port: 8080 (or custom port if 8080 is in use)
   - Select "Run service as Local System"
   - Click "Next"

5. Complete Installation:
   - Click "Install"
   - Wait for installation to complete
   - Click "Finish"

6. Verify Service:
   - Open Services (services.msc)
   - Find "Jenkins" service
   - Verify Status is "Running"

7. Access Jenkins:
   - Open browser: http://localhost:8080
   - Unlock Jenkins page should appear

VALIDATION:
-----------
- Jenkins service is running in Windows Services
- Web interface accessible at configured port
- No error messages in Event Viewer

PRACTICE SCENARIO:
------------------
Install Jenkins on port 9090 instead of 8080. Document why you might choose
a different port in an enterprise environment.

================================================================================
                        EXERCISE 4: INITIAL JENKINS SETUP
================================================================================

OBJECTIVE: Complete the initial Jenkins configuration wizard

STEPS:
------
1. Unlock Jenkins:
   - Locate the initial admin password file:
     * WAR method: C:\Jenkins\jenkins_home\secrets\initialAdminPassword
     * Installer method: C:\Program Files\Jenkins\secrets\initialAdminPassword
   - Open the file with Notepad
   - Copy the password
   - Paste into the "Administrator password" field
   - Click "Continue"

2. Customize Jenkins - Install Plugins:
   - Choose "Install suggested plugins"
   - Wait for plugin installation to complete
   - Note: This installs essential plugins for most use cases

3. Create First Admin User:
   - Username: admin (or your preferred username)
   - Password: Create a strong password
   - Full name: Your name
   - Email: Your email address
   - Click "Save and Continue"

4. Instance Configuration:
   - Jenkins URL: http://localhost:8080/ (or your custom URL)
   - Click "Save and Finish"

5. Start Using Jenkins:
   - Click "Start using Jenkins"
   - You should see the Jenkins dashboard

VALIDATION:
-----------
- Successfully logged in with admin credentials
- Jenkins dashboard is displayed
- All suggested plugins installed successfully

PRACTICE SCENARIO:
------------------
Create a second admin user account with different credentials.
Document the steps to create additional users.

================================================================================
                    EXERCISE 5: JENKINS AS WINDOWS SERVICE
================================================================================

OBJECTIVE: Configure Jenkins to run as a Windows service

STEPS:
------
1. Install Jenkins Service (if using WAR file):
   - Download jenkins-service.exe from Jenkins website
   - Place in C:\Jenkins directory
   - Open Command Prompt as Administrator
   - Navigate to: cd C:\Jenkins
   - Run: jenkins-service.exe install
   - Service name: Jenkins

2. Configure Service Properties:
   - Open Services (Win + R, type services.msc)
   - Find "Jenkins" service
   - Right-click > Properties
   - Startup type: Automatic
   - Click "Apply"

3. Configure Service Recovery:
   - In Properties dialog, go to "Recovery" tab
   - First failure: Restart the Service
   - Second failure: Restart the Service
   - Subsequent failures: Restart the Service
   - Reset fail count after: 1 days
   - Click "Apply"

4. Start the Service:
   - Click "Start" button
   - Verify Status changes to "Running"
   - Click "OK"

5. Test Service Restart:
   - Restart your computer
   - After reboot, open Services
   - Verify Jenkins service started automatically
   - Access http://localhost:8080 to confirm

VALIDATION:
-----------
- Jenkins service starts automatically on system boot
- Service recovery is configured
- Jenkins accessible after system restart

PRACTICE SCENARIO:
------------------
Configure the Jenkins service to run under a specific user account instead
of Local System. Document security implications of this choice.

================================================================================
                    EXERCISE 6: FIREWALL CONFIGURATION
================================================================================

OBJECTIVE: Configure Windows Firewall to allow Jenkins access

STEPS:
------
1. Open Windows Firewall:
   - Open Control Panel
   - Navigate to: System and Security > Windows Defender Firewall
   - Click "Advanced settings"

2. Create Inbound Rule:
   - Click "Inbound Rules" in left panel
   - Click "New Rule" in right panel
   - Rule Type: Port
   - Click "Next"

3. Configure Port:
   - Protocol: TCP
   - Specific local ports: 8080 (or your Jenkins port)
   - Click "Next"

4. Configure Action:
   - Select "Allow the connection"
   - Click "Next"

5. Configure Profile:
   - Check: Domain, Private, Public (as needed)
   - Click "Next"

6. Name the Rule:
   - Name: Jenkins Server
   - Description: Allow inbound connections to Jenkins
   - Click "Finish"

7. Test Remote Access:
   - From another computer on network
   - Access: http://[your-ip]:8080
   - Verify Jenkins page loads

VALIDATION:
-----------
- Firewall rule created successfully
- Jenkins accessible from other network computers
- No connection timeout errors

PRACTICE SCENARIO:
------------------
Create a firewall rule that only allows Jenkins access from specific IP
addresses. Document the security benefits of this approach.

================================================================================
                    EXERCISE 7: JENKINS CONFIGURATION
================================================================================

OBJECTIVE: Configure essential Jenkins settings

STEPS:
------
1. Configure System Settings:
   - Click "Manage Jenkins" from dashboard
   - Click "Configure System"
   - Set "# of executors": 2 (or based on CPU cores)
   - Set "Jenkins URL": http://localhost:8080/
   - Click "Save"

2. Configure Global Tool Configuration:
   - Click "Manage Jenkins"
   - Click "Global Tool Configuration"
   - Add JDK:
     * Name: JDK-17
     * JAVA_HOME: C:\Program Files\Java\jdk-17
     * Uncheck "Install automatically"
   - Click "Save"

3. Configure Security:
   - Click "Manage Jenkins"
   - Click "Configure Global Security"
   - Enable "Jenkins' own user database"
   - Check "Allow users to sign up"
   - Authorization: "Logged-in users can do anything"
   - Click "Save"

4. Set Up Email Notifications (Optional):
   - In "Configure System"
   - Find "E-mail Notification" section
   - SMTP server: smtp.gmail.com (or your SMTP server)
   - Configure authentication if required
   - Test configuration by sending test email
   - Click "Save"

VALIDATION:
-----------
- System settings saved successfully
- JDK configured and recognized
- Security settings applied
- Test email sent successfully (if configured)

PRACTICE SCENARIO:
------------------
Configure Jenkins to use a different number of executors based on your
system's CPU cores. Document the formula for determining optimal executors.

================================================================================
                    EXERCISE 8: BACKUP INITIAL CONFIGURATION
================================================================================

OBJECTIVE: Create a backup of your Jenkins installation

STEPS:
------
1. Stop Jenkins Service:
   - Open Services (services.msc)
   - Find "Jenkins" service
   - Right-click > Stop
   - Wait for service to stop

2. Backup JENKINS_HOME:
   - Navigate to: C:\Jenkins\jenkins_home (or your JENKINS_HOME)
   - Copy the entire folder
   - Paste to backup location: C:\Jenkins_Backup\jenkins_home_initial
   - Verify all files copied successfully

3. Document Configuration:
   - Create a file: jenkins-config-notes.txt
   - Document:
     * Jenkins version
     * Java version
     * Installation directory
     * JENKINS_HOME location
     * Port number
     * Installed plugins list

4. Restart Jenkins:
   - Open Services
   - Right-click Jenkins service > Start
   - Verify Jenkins starts successfully
   - Access web interface to confirm

VALIDATION:
-----------
- Backup folder created successfully
- All configuration files backed up
- Jenkins restarts without issues
- Configuration notes documented

PRACTICE SCENARIO:
------------------
Create a PowerShell script that automates the Jenkins backup process.
Schedule it to run weekly using Windows Task Scheduler.

================================================================================
                    EXERCISE 9: TROUBLESHOOTING COMMON ISSUES
================================================================================

OBJECTIVE: Learn to diagnose and fix common installation issues

COMMON ISSUES AND SOLUTIONS:
----------------------------

ISSUE 1: Jenkins Won't Start
- Check Java installation: java -version
- Verify JAVA_HOME is set correctly
- Check if port 8080 is already in use: netstat -ano | findstr :8080
- Review Jenkins logs: C:\Jenkins\jenkins_home\logs\jenkins.log
- Try starting with different port: java -jar jenkins.war --httpPort=8081

ISSUE 2: Cannot Access Jenkins Web Interface
- Verify Jenkins service is running (services.msc)
- Check firewall settings
- Try accessing: http://127.0.0.1:8080
- Clear browser cache
- Check Jenkins logs for errors

ISSUE 3: Initial Admin Password Not Found
- Check file location: C:\Jenkins\jenkins_home\secrets\initialAdminPassword
- If missing, check Jenkins console output during first startup
- Password is displayed in console logs
- Check: C:\Jenkins\jenkins_home\logs\jenkins.log

ISSUE 4: Plugin Installation Fails
- Check internet connectivity
- Configure proxy if behind corporate firewall
- Manually download plugins from: https://plugins.jenkins.io/
- Place in: C:\Jenkins\jenkins_home\plugins\
- Restart Jenkins

ISSUE 5: Out of Memory Errors
- Increase Java heap size
- Modify service or startup command:
  java -Xmx2048m -jar jenkins.war
- For Windows service, edit jenkins.xml and modify memory settings

PRACTICE EXERCISE:
------------------
Intentionally stop the Jenkins service and document all steps to diagnose
and resolve the issue. Create a troubleshooting checklist.

================================================================================
                    EXERCISE 10: JENKINS UPGRADE PREPARATION
================================================================================

OBJECTIVE: Prepare for future Jenkins upgrades

STEPS:
------
1. Check Current Version:
   - Login to Jenkins
   - Click "Manage Jenkins"
   - Note the current Jenkins version displayed

2. Review Upgrade Notes:
   - Visit: https://www.jenkins.io/doc/upgrade-guide/
   - Read upgrade notes for your version
   - Note any breaking changes

3. Create Upgrade Checklist:
   - Document current version
   - List all installed plugins
   - Note custom configurations
   - Identify critical jobs

4. Test Backup Restoration:
   - Stop Jenkins service
   - Rename current JENKINS_HOME
   - Copy backup to JENKINS_HOME location
   - Start Jenkins
   - Verify everything works
   - Stop Jenkins
   - Restore original JENKINS_HOME
   - Start Jenkins

5. Document Rollback Procedure:
   - Create step-by-step rollback instructions
   - Include backup locations
   - Note configuration file locations
   - Document service restart commands

VALIDATION:
-----------
- Current version documented
- Backup restoration tested successfully
- Rollback procedure documented
- Upgrade checklist created

PRACTICE SCENARIO:
------------------
Create a detailed upgrade plan document that includes pre-upgrade checks,
upgrade steps, validation steps, and rollback procedures.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Install Jenkins on Windows using WAR file method
[ ] Install Jenkins using Windows installer
[ ] Configure Jenkins as a Windows service
[ ] Access Jenkins web interface
[ ] Complete initial setup wizard
[ ] Configure basic system settings
[ ] Configure Windows Firewall for Jenkins
[ ] Create and restore Jenkins backups
[ ] Troubleshoot common installation issues
[ ] Prepare for Jenkins upgrades

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Jenkins Installation Guide: https://www.jenkins.io/doc/book/installing/
- Windows Installation: https://www.jenkins.io/doc/book/installing/windows/
- System Requirements: https://www.jenkins.io/doc/book/scaling/hardware-recommendations/

Troubleshooting:
- Jenkins Issue Tracker: https://issues.jenkins.io/
- Community Forums: https://community.jenkins.io/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
02-Jenkins-Basics/README.txt

This will cover Jenkins UI navigation, architecture, and basic configuration.

================================================================================
