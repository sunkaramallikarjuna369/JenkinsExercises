================================================================================
                        08 - PLUGINS MANAGEMENT
================================================================================

OVERVIEW:
---------
This module covers managing Jenkins plugins, which extend Jenkins functionality.
Learn to install, update, configure, and troubleshoot plugins for enterprise
Jenkins deployments.

LEARNING OBJECTIVES:
--------------------
- Install and update plugins
- Manage plugin dependencies
- Configure essential plugins
- Troubleshoot plugin issues
- Implement plugin best practices
- Use Plugin Manager effectively
- Handle plugin compatibility
- Create plugin installation strategies

PREREQUISITES:
--------------
- Completed Module 07: Testing Integration
- Admin access to Jenkins
- Understanding of Jenkins architecture

================================================================================
                    EXERCISE 1: PLUGIN MANAGER BASICS
================================================================================

OBJECTIVE: Master the Jenkins Plugin Manager interface

STEPS:
------
1. Access Plugin Manager:
   - Click "Manage Jenkins"
   - Click "Manage Plugins"
   - Observe four tabs: Updates, Available, Installed, Advanced

2. Explore Installed Plugins:
   - Click "Installed" tab
   - Review currently installed plugins
   - Note version numbers
   - Check "Enabled" status
   - Identify core vs optional plugins

3. Search for Plugins:
   - Click "Available" tab
   - Use search box to find plugins
   - Search: "Git"
   - Review search results
   - Read plugin descriptions

4. View Plugin Details:
   - Click on any plugin name
   - Opens plugin page on plugins.jenkins.io
   - Review:
     * Description
     * Version history
     * Dependencies
     * Documentation
     * Known issues

5. Check for Updates:
   - Click "Updates" tab
   - View plugins with available updates
   - Note current vs available versions
   - Review changelogs

VALIDATION:
-----------
- Can navigate Plugin Manager
- Understand plugin information
- Can search for plugins
- Know where to find documentation

PRACTICE SCENARIO:
------------------
Create a document listing all currently installed plugins, their versions,
and purposes. Identify which are essential for your use case.

================================================================================
                    EXERCISE 2: INSTALLING PLUGINS
================================================================================

OBJECTIVE: Install plugins using various methods

METHOD 1: Install via Plugin Manager
--------------------------------------
1. Navigate to Manage Plugins > Available
2. Search for "Blue Ocean"
3. Check the checkbox next to "Blue Ocean"
4. Click "Install without restart"
5. Wait for installation to complete
6. Verify installation in Installed tab

METHOD 2: Install with Restart
-------------------------------
1. Search for "Pipeline: Stage View"
2. Check the checkbox
3. Click "Download now and install after restart"
4. Check "Restart Jenkins when installation is complete"
5. Wait for Jenkins to restart
6. Login and verify installation

METHOD 3: Manual Plugin Upload
-------------------------------
1. Download plugin .hpi file from plugins.jenkins.io
2. Go to Manage Plugins > Advanced
3. Find "Upload Plugin" section
4. Click "Choose File"
5. Select downloaded .hpi file
6. Click "Upload"
7. Restart Jenkins if required

METHOD 4: CLI Installation
---------------------------
1. Download jenkins-cli.jar
2. Run command:
   java -jar jenkins-cli.jar -s http://localhost:8080/ install-plugin <plugin-name>
3. Restart Jenkins:
   java -jar jenkins-cli.jar -s http://localhost:8080/ safe-restart

VALIDATION:
-----------
- Can install plugins via UI
- Can upload plugin files
- Can use CLI for installation
- Understand when restart needed

PRACTICE SCENARIO:
------------------
Install these essential plugins: Pipeline, Git, GitHub, Docker, Kubernetes,
Email Extension. Document the installation process and any dependencies.

================================================================================
                    EXERCISE 3: ESSENTIAL PLUGINS FOR ENTERPRISE
================================================================================

OBJECTIVE: Install and configure essential enterprise plugins

CATEGORY 1: Source Control
---------------------------
- Git plugin
- GitHub plugin
- GitLab plugin
- Bitbucket plugin

CATEGORY 2: Build Tools
------------------------
- Maven Integration plugin
- Gradle plugin
- NodeJS plugin
- MSBuild plugin

CATEGORY 3: Pipeline
--------------------
- Pipeline plugin
- Pipeline: Stage View
- Blue Ocean
- Pipeline: Multibranch

CATEGORY 4: Testing
-------------------
- JUnit plugin
- JaCoCo plugin
- Performance plugin
- HTML Publisher plugin

CATEGORY 5: Deployment
----------------------
- Deploy to container plugin
- SSH plugin
- Publish Over SSH
- Kubernetes plugin
- Docker plugin

CATEGORY 6: Notifications
--------------------------
- Email Extension plugin
- Slack Notification plugin
- Microsoft Teams Notification

CATEGORY 7: Security
--------------------
- Role-based Authorization Strategy
- LDAP plugin
- Active Directory plugin
- OWASP Dependency-Check plugin

CATEGORY 8: Monitoring
----------------------
- Monitoring plugin
- Disk Usage plugin
- Build Monitor View
- Dashboard View

CATEGORY 9: Utilities
---------------------
- Workspace Cleanup plugin
- Timestamper plugin
- Build Timeout plugin
- Credentials Binding plugin

INSTALLATION EXERCISE:
----------------------
1. Create installation checklist
2. Install plugins by category
3. Verify each installation
4. Document configuration requirements
5. Test basic functionality

VALIDATION:
-----------
- All essential plugins installed
- No dependency conflicts
- All plugins enabled
- Basic functionality verified

PRACTICE SCENARIO:
------------------
Design a plugin installation strategy for a new enterprise Jenkins instance.
Document which plugins to install, in what order, and why.

================================================================================
                    EXERCISE 4: PLUGIN DEPENDENCIES
================================================================================

OBJECTIVE: Understand and manage plugin dependencies

STEPS:
------
1. View Plugin Dependencies:
   - Go to Manage Plugins > Installed
   - Click on any plugin
   - Scroll to "Dependencies" section
   - Note required plugins

2. Install Plugin with Dependencies:
   - Try to install "Blue Ocean"
   - Jenkins automatically identifies dependencies
   - Review dependency list
   - Install all dependencies together

3. Check Dependency Tree:
   - Install "Plugin Usage" plugin
   - Go to Manage Jenkins > Plugin Usage
   - View which plugins depend on others
   - Identify core dependencies

4. Handle Missing Dependencies:
   - If plugin shows warning icon
   - Click on plugin name
   - Review missing dependencies
   - Install missing dependencies
   - Restart if needed

5. Resolve Dependency Conflicts:
   - If two plugins require different versions
   - Check compatibility matrix
   - Update plugins to compatible versions
   - Test functionality after resolution

COMMON DEPENDENCY ISSUES:
-------------------------
- Missing required plugins
- Version incompatibilities
- Circular dependencies
- Outdated dependencies

VALIDATION:
-----------
- Understand dependency relationships
- Can identify missing dependencies
- Can resolve conflicts
- All plugins functioning correctly

PRACTICE SCENARIO:
------------------
Create a dependency map for your Jenkins instance showing which plugins
depend on others. Identify critical plugins that many others depend on.

================================================================================
                    EXERCISE 5: UPDATING PLUGINS
================================================================================

OBJECTIVE: Safely update Jenkins plugins

STEPS:
------
1. Check for Updates:
   - Go to Manage Plugins > Updates
   - Review available updates
   - Read changelogs for each update
   - Identify security updates (marked with warning)

2. Backup Before Update:
   - Stop Jenkins service
   - Backup JENKINS_HOME/plugins directory
   - Backup Jenkins configuration
   - Document current plugin versions

3. Update Single Plugin:
   - Select one plugin to update
   - Check "Restart Jenkins when installation is complete"
   - Click "Download now and install after restart"
   - Wait for restart
   - Verify plugin functionality

4. Bulk Update Plugins:
   - Select multiple plugins
   - Click "Download now and install after restart"
   - Restart Jenkins
   - Test all updated functionality

5. Rollback if Needed:
   - Stop Jenkins
   - Restore plugins from backup
   - Restart Jenkins
   - Verify functionality restored

UPDATE BEST PRACTICES:
----------------------
- Always backup before updates
- Read changelogs
- Update in non-production first
- Test after updates
- Update security patches immediately
- Schedule regular update windows
- Keep Jenkins core updated

VALIDATION:
-----------
- Can check for updates
- Backup process documented
- Can update plugins safely
- Can rollback if needed

PRACTICE SCENARIO:
------------------
Create an update schedule for your Jenkins instance. Define when to update
(weekly, monthly), what to update first (security vs features), and testing
procedures.

================================================================================
                    EXERCISE 6: PLUGIN CONFIGURATION
================================================================================

OBJECTIVE: Configure installed plugins properly

EXAMPLE 1: Email Extension Plugin
----------------------------------
1. Install "Email Extension Plugin"
2. Go to Manage Jenkins > Configure System
3. Find "Extended E-mail Notification" section
4. Configure:
   - SMTP server: smtp.gmail.com
   - SMTP Port: 587
   - Use SSL: Checked
   - Credentials: Add Gmail credentials
   - Default Recipients: team@example.com
   - Default Subject: $PROJECT_NAME - Build # $BUILD_NUMBER - $BUILD_STATUS
5. Test configuration
6. Save

EXAMPLE 2: Slack Notification
------------------------------
1. Install "Slack Notification Plugin"
2. Create Slack App and get webhook URL
3. Go to Manage Jenkins > Configure System
4. Find "Slack" section
5. Configure:
   - Workspace: your-workspace
   - Credential: Add Slack token
   - Default channel: #jenkins
   - Custom message: Enabled
6. Test connection
7. Save

EXAMPLE 3: Docker Plugin
-------------------------
1. Install "Docker plugin"
2. Go to Manage Jenkins > Configure System
3. Find "Docker" section
4. Add Docker Cloud:
   - Name: docker
   - Docker Host URI: tcp://localhost:2375
   - Enabled: Checked
5. Test connection
6. Configure Docker Agent templates
7. Save

CONFIGURATION CHECKLIST:
-------------------------
[ ] SMTP for email notifications
[ ] Slack/Teams for chat notifications
[ ] Git credentials
[ ] Docker configuration
[ ] Kubernetes configuration
[ ] Artifact repository settings
[ ] Security settings
[ ] Backup settings

VALIDATION:
-----------
- All plugins configured correctly
- Test configurations successful
- Credentials stored securely
- Settings documented

PRACTICE SCENARIO:
------------------
Configure all notification plugins (Email, Slack, Teams) and create a test
pipeline that sends notifications through all channels.

================================================================================
                    EXERCISE 7: TROUBLESHOOTING PLUGINS
================================================================================

OBJECTIVE: Diagnose and fix plugin issues

COMMON ISSUES AND SOLUTIONS:
----------------------------

ISSUE 1: Plugin Won't Install
------------------------------
Symptoms: Installation fails or hangs
Solutions:
- Check internet connectivity
- Configure proxy if behind firewall
- Check disk space
- Review Jenkins logs
- Try manual .hpi upload
- Check plugin compatibility

ISSUE 2: Plugin Causes Jenkins to Fail
---------------------------------------
Symptoms: Jenkins won't start after plugin install
Solutions:
- Start Jenkins in safe mode:
  java -jar jenkins.war --httpPort=8080 -Dhudson.Main.development=true
- Disable problematic plugin:
  Rename plugin file: plugin.jpi to plugin.jpi.disabled
- Restart Jenkins
- Check logs for errors
- Update or remove plugin

ISSUE 3: Plugin Functionality Not Working
------------------------------------------
Symptoms: Plugin installed but features not available
Solutions:
- Verify plugin enabled
- Check dependencies installed
- Review plugin configuration
- Check permissions
- Restart Jenkins
- Review plugin documentation

ISSUE 4: Plugin Conflicts
--------------------------
Symptoms: Multiple plugins interfering
Solutions:
- Identify conflicting plugins
- Check compatibility matrix
- Update to compatible versions
- Disable one plugin temporarily
- Contact plugin maintainers

ISSUE 5: Performance Issues
----------------------------
Symptoms: Jenkins slow after plugin install
Solutions:
- Identify resource-heavy plugins
- Check plugin logs
- Disable unnecessary plugins
- Increase Java heap size
- Monitor system resources

TROUBLESHOOTING STEPS:
----------------------
1. Check Jenkins system log
2. Review plugin-specific logs
3. Test in safe mode
4. Disable recently installed plugins
5. Check plugin compatibility
6. Review plugin documentation
7. Search Jenkins JIRA for known issues
8. Ask community for help

VALIDATION:
-----------
- Can diagnose plugin issues
- Know troubleshooting steps
- Can start Jenkins in safe mode
- Can disable problematic plugins

PRACTICE SCENARIO:
------------------
Intentionally install an incompatible plugin, document the symptoms,
troubleshoot the issue, and resolve it. Create a troubleshooting guide.

================================================================================
                    EXERCISE 8: PLUGIN SECURITY
================================================================================

OBJECTIVE: Manage plugin security and vulnerabilities

STEPS:
------
1. Check Plugin Security Warnings:
   - Go to Manage Jenkins
   - Look for security warnings banner
   - Click "Manage" to see details
   - Review affected plugins

2. Install Security Advisory Plugins:
   - Plugins with security fixes marked
   - Update immediately
   - Review security advisory details
   - Test after update

3. Use OWASP Dependency Check:
   - Install "OWASP Dependency-Check Plugin"
   - Configure in job
   - Run dependency scan
   - Review vulnerability report

4. Review Plugin Permissions:
   - Check what permissions plugins request
   - Review plugin source code if possible
   - Use only trusted plugins
   - Verify plugin maintainer

5. Implement Plugin Approval Process:
   - Create plugin whitelist
   - Require approval for new plugins
   - Document security review process
   - Regular security audits

SECURITY BEST PRACTICES:
------------------------
- Keep plugins updated
- Remove unused plugins
- Use plugins from trusted sources
- Review security advisories regularly
- Implement least privilege
- Monitor plugin activity
- Regular security scans
- Document installed plugins

VALIDATION:
-----------
- Security warnings addressed
- Vulnerable plugins updated
- Security scan configured
- Approval process documented

PRACTICE SCENARIO:
------------------
Create a plugin security policy for your organization. Define approval
process, security requirements, and update procedures.

================================================================================
                    EXERCISE 9: PLUGIN MANAGEMENT AUTOMATION
================================================================================

OBJECTIVE: Automate plugin management tasks

METHOD 1: Plugin Installation Script
-------------------------------------
Create install-plugins.txt:

git:latest
github:latest
pipeline-stage-view:latest
docker-plugin:latest
kubernetes:latest
email-ext:latest
slack:latest

Install via CLI:
java -jar jenkins-cli.jar -s http://localhost:8080/ install-plugin $(cat install-plugins.txt)

METHOD 2: Groovy Script for Plugin Management
----------------------------------------------
Create manage-plugins.groovy:

import jenkins.model.Jenkins

def instance = Jenkins.getInstance()
def pm = instance.getPluginManager()
def uc = instance.getUpdateCenter()

// List all plugins
println "Installed Plugins:"
pm.getPlugins().each { plugin ->
    println "${plugin.getShortName()}: ${plugin.getVersion()}"
}

// Check for updates
println "\nPlugins with updates:"
uc.getSiteList().each { site ->
    site.getAvailables().each { plugin ->
        if (pm.getPlugin(plugin.name)) {
            println "${plugin.name}: ${plugin.version}"
        }
    }
}

METHOD 3: Configuration as Code
--------------------------------
Install "Configuration as Code Plugin"

Create jenkins.yaml:

jenkins:
  systemMessage: "Jenkins configured automatically"

unclassified:
  location:
    url: "http://localhost:8080/"

tool:
  git:
    installations:
      - name: "Default"
        home: "git"

Apply configuration:
java -jar jenkins-cli.jar -s http://localhost:8080/ reload-jcasc-configuration

METHOD 4: Docker-based Plugin Management
-----------------------------------------
Create Dockerfile:

FROM jenkins/jenkins:lts
USER root
RUN jenkins-plugin-cli --plugins \
    git \
    github \
    pipeline-stage-view \
    docker-plugin \
    kubernetes
USER jenkins

VALIDATION:
-----------
- Can install plugins via script
- Groovy scripts work correctly
- Configuration as Code functional
- Docker image builds successfully

PRACTICE SCENARIO:
------------------
Create a complete automation solution for plugin management including
installation, updates, and configuration. Test in Docker environment.

================================================================================
                    EXERCISE 10: PLUGIN BEST PRACTICES
================================================================================

OBJECTIVE: Implement enterprise plugin management best practices

BEST PRACTICES CHECKLIST:
--------------------------

1. PLANNING:
   [ ] Document required plugins
   [ ] Create plugin categories
   [ ] Define approval process
   [ ] Plan installation order

2. INSTALLATION:
   [ ] Install in test environment first
   [ ] Verify dependencies
   [ ] Test functionality
   [ ] Document configuration
   [ ] Backup before production install

3. CONFIGURATION:
   [ ] Follow security best practices
   [ ] Use credentials plugin for secrets
   [ ] Document all settings
   [ ] Test configurations
   [ ] Version control configs

4. MAINTENANCE:
   [ ] Regular update schedule
   [ ] Monitor security advisories
   [ ] Remove unused plugins
   [ ] Review plugin usage
   [ ] Keep documentation updated

5. MONITORING:
   [ ] Track plugin performance
   [ ] Monitor for errors
   [ ] Review logs regularly
   [ ] Check compatibility
   [ ] Measure impact on builds

6. SECURITY:
   [ ] Security scan plugins
   [ ] Update vulnerable plugins immediately
   [ ] Use trusted sources only
   [ ] Review permissions
   [ ] Audit plugin access

7. DOCUMENTATION:
   [ ] Maintain plugin inventory
   [ ] Document configurations
   [ ] Create troubleshooting guides
   [ ] Keep runbooks updated
   [ ] Share knowledge with team

8. DISASTER RECOVERY:
   [ ] Backup plugin directory
   [ ] Document plugin versions
   [ ] Test restoration process
   [ ] Keep offline copies
   [ ] Version control configs

IMPLEMENTATION EXERCISE:
------------------------
1. Create plugin management policy
2. Document all installed plugins
3. Set up update schedule
4. Implement monitoring
5. Create backup strategy
6. Train team on procedures

VALIDATION:
-----------
- Policy document created
- All practices implemented
- Team trained
- Procedures documented

PRACTICE SCENARIO:
------------------
You're setting up Jenkins for a new enterprise project. Create a complete
plugin management strategy including selection, installation, configuration,
maintenance, and disaster recovery procedures.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Navigate Plugin Manager effectively
[ ] Install plugins using multiple methods
[ ] Configure essential enterprise plugins
[ ] Manage plugin dependencies
[ ] Update plugins safely
[ ] Configure plugins properly
[ ] Troubleshoot plugin issues
[ ] Implement plugin security practices
[ ] Automate plugin management
[ ] Apply plugin best practices

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Plugin Index: https://plugins.jenkins.io/
- Plugin Tutorial: https://www.jenkins.io/doc/developer/tutorial/
- Managing Plugins: https://www.jenkins.io/doc/book/managing/plugins/

Security:
- Security Advisories: https://www.jenkins.io/security/advisories/
- Security Best Practices: https://www.jenkins.io/doc/book/security/

Community:
- Plugin Development: https://www.jenkins.io/doc/developer/
- Jenkins JIRA: https://issues.jenkins.io/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
09-Security-Authentication/README.txt

This will cover implementing security, authentication, authorization, and
access control in Jenkins for enterprise environments.

================================================================================
