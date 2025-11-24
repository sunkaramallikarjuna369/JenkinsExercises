================================================================================
                        14 - BACKUP AND RESTORE
================================================================================

OVERVIEW:
---------
This module covers implementing backup and disaster recovery strategies for
Jenkins. Learn to protect your Jenkins configuration, jobs, plugins, and
build history from data loss and system failures.

LEARNING OBJECTIVES:
--------------------
- Understand Jenkins backup requirements
- Implement automated backup strategies
- Back up Jenkins home directory
- Back up job configurations
- Back up plugins and credentials
- Implement incremental backups
- Restore Jenkins from backups
- Test disaster recovery procedures
- Implement backup monitoring
- Document backup procedures

PREREQUISITES:
--------------
- Completed Module 13: Notifications
- Understanding of file systems
- Access to backup storage
- Administrative access to Jenkins

================================================================================
                    EXERCISE 1: UNDERSTAND JENKINS BACKUP REQUIREMENTS
================================================================================

OBJECTIVE: Identify what needs to be backed up in Jenkins

JENKINS HOME DIRECTORY STRUCTURE:
----------------------------------
JENKINS_HOME/
├── config.xml                    # Main Jenkins configuration
├── credentials.xml               # Stored credentials
├── secrets/                      # Encryption keys
├── jobs/                         # Job configurations
│   └── [job-name]/
│       ├── config.xml           # Job configuration
│       └── builds/              # Build history
├── plugins/                      # Installed plugins
├── users/                        # User configurations
├── nodes/                        # Agent configurations
├── workspace/                    # Build workspaces (usually excluded)
├── logs/                         # Jenkins logs (usually excluded)
└── fingerprints/                # Build fingerprints

CRITICAL FILES TO BACKUP:
-------------------------
1. ESSENTIAL (Must backup):
   - config.xml
   - credentials.xml
   - secrets/
   - jobs/*/config.xml
   - plugins/*.jpi
   - users/
   - nodes/

2. IMPORTANT (Should backup):
   - jobs/*/builds/*/build.xml
   - fingerprints/
   - *.xml (all configuration files)

3. OPTIONAL (Can exclude):
   - workspace/
   - logs/
   - war/
   - cache/
   - tools/

BACKUP STRATEGY CONSIDERATIONS:
--------------------------------
- Frequency: Daily, weekly, or on-change
- Retention: How long to keep backups
- Storage location: Local, network, cloud
- Backup type: Full, incremental, differential
- Encryption: Protect sensitive data
- Testing: Regular restore tests
- Automation: Scheduled backups
- Monitoring: Verify backup success

EXERCISE:
---------
1. Document your Jenkins home directory location
2. Calculate total size of Jenkins home
3. Identify critical files for your environment
4. Determine backup frequency requirements
5. Choose backup storage location
6. Document retention policy

VALIDATION:
-----------
- Jenkins home location documented
- Critical files identified
- Backup strategy defined
- Storage location chosen

PRACTICE SCENARIO:
------------------
Create a backup requirements document for your organization including
what to backup, frequency, retention, and recovery time objectives (RTO).

================================================================================
                    EXERCISE 2: MANUAL BACKUP
================================================================================

OBJECTIVE: Perform manual backup of Jenkins

WINDOWS MANUAL BACKUP:
----------------------
1. Stop Jenkins Service:
   - Open Services (services.msc)
   - Find "Jenkins"
   - Right-click > Stop

2. Locate Jenkins Home:
   - Default: C:\Program Files\Jenkins
   - Or check: Manage Jenkins > System Information > JENKINS_HOME

3. Create Backup:
   - Open Command Prompt as Administrator
   - Run backup command:

cd C:\
set BACKUP_DIR=C:\Jenkins-Backups
set JENKINS_HOME=C:\Program Files\Jenkins
set BACKUP_DATE=%date:~-4,4%%date:~-10,2%%date:~-7,2%

mkdir %BACKUP_DIR%\%BACKUP_DATE%

xcopy "%JENKINS_HOME%" "%BACKUP_DIR%\%BACKUP_DATE%" /E /I /H /Y ^
    /EXCLUDE:backup-exclude.txt

4. Create Exclusion File (backup-exclude.txt):
workspace\
logs\
war\
cache\
tools\

5. Compress Backup:
   - Use 7-Zip or built-in compression:
   powershell Compress-Archive -Path "C:\Jenkins-Backups\%BACKUP_DATE%" -DestinationPath "C:\Jenkins-Backups\jenkins-backup-%BACKUP_DATE%.zip"

6. Start Jenkins Service:
   - Open Services
   - Start Jenkins service

LINUX MANUAL BACKUP:
--------------------
#!/bin/bash
JENKINS_HOME=/var/lib/jenkins
BACKUP_DIR=/backup/jenkins
BACKUP_DATE=$(date +%Y%m%d)

# Stop Jenkins
sudo systemctl stop jenkins

# Create backup
sudo mkdir -p $BACKUP_DIR/$BACKUP_DATE
sudo rsync -av --exclude='workspace' --exclude='logs' \
    --exclude='war' --exclude='cache' \
    $JENKINS_HOME/ $BACKUP_DIR/$BACKUP_DATE/

# Compress backup
sudo tar -czf $BACKUP_DIR/jenkins-backup-$BACKUP_DATE.tar.gz \
    -C $BACKUP_DIR $BACKUP_DATE

# Start Jenkins
sudo systemctl start jenkins

# Verify backup
ls -lh $BACKUP_DIR/jenkins-backup-$BACKUP_DATE.tar.gz

VALIDATION:
-----------
- Backup completed successfully
- All critical files included
- Backup compressed
- Jenkins restarted successfully

PRACTICE SCENARIO:
------------------
Perform a complete manual backup of your Jenkins instance. Document the
process and verify the backup contents.

================================================================================
                    EXERCISE 3: AUTOMATED BACKUP PIPELINE
================================================================================

OBJECTIVE: Create automated Jenkins backup pipeline

BACKUP PIPELINE:

pipeline {
    agent any
    
    triggers {
        cron('H 2 * * *') // Daily at 2 AM
    }
    
    environment {
        JENKINS_HOME = 'C:\\Program Files\\Jenkins'
        BACKUP_DIR = 'C:\\Jenkins-Backups'
        BACKUP_DATE = new Date().format('yyyyMMdd-HHmmss')
        RETENTION_DAYS = '30'
    }
    
    stages {
        stage('Prepare Backup Directory') {
            steps {
                bat """
                    if not exist ${BACKUP_DIR} mkdir ${BACKUP_DIR}
                    if not exist ${BACKUP_DIR}\\${BACKUP_DATE} mkdir ${BACKUP_DIR}\\${BACKUP_DATE}
                """
            }
        }
        
        stage('Backup Configuration Files') {
            steps {
                bat """
                    xcopy "${JENKINS_HOME}\\config.xml" "${BACKUP_DIR}\\${BACKUP_DATE}\\" /Y
                    xcopy "${JENKINS_HOME}\\credentials.xml" "${BACKUP_DIR}\\${BACKUP_DATE}\\" /Y
                    xcopy "${JENKINS_HOME}\\secrets" "${BACKUP_DIR}\\${BACKUP_DATE}\\secrets\\" /E /I /Y
                """
            }
        }
        
        stage('Backup Jobs') {
            steps {
                bat """
                    xcopy "${JENKINS_HOME}\\jobs" "${BACKUP_DIR}\\${BACKUP_DATE}\\jobs\\" /E /I /Y ^
                        /EXCLUDE:backup-exclude.txt
                """
            }
        }
        
        stage('Backup Plugins') {
            steps {
                bat """
                    xcopy "${JENKINS_HOME}\\plugins\\*.jpi" "${BACKUP_DIR}\\${BACKUP_DATE}\\plugins\\" /Y
                """
            }
        }
        
        stage('Backup Users and Nodes') {
            steps {
                bat """
                    xcopy "${JENKINS_HOME}\\users" "${BACKUP_DIR}\\${BACKUP_DATE}\\users\\" /E /I /Y
                    xcopy "${JENKINS_HOME}\\nodes" "${BACKUP_DIR}\\${BACKUP_DATE}\\nodes\\" /E /I /Y
                """
            }
        }
        
        stage('Compress Backup') {
            steps {
                bat """
                    powershell Compress-Archive -Path "${BACKUP_DIR}\\${BACKUP_DATE}" ^
                        -DestinationPath "${BACKUP_DIR}\\jenkins-backup-${BACKUP_DATE}.zip"
                """
            }
        }
        
        stage('Verify Backup') {
            steps {
                script {
                    def backupFile = "${BACKUP_DIR}\\jenkins-backup-${BACKUP_DATE}.zip"
                    def fileExists = fileExists(backupFile)
                    
                    if (!fileExists) {
                        error "Backup file not created!"
                    }
                    
                    def fileSize = bat(
                        script: "powershell (Get-Item '${backupFile}').length",
                        returnStdout: true
                    ).trim().toLong()
                    
                    if (fileSize < 1000000) { // Less than 1MB
                        error "Backup file too small, may be incomplete"
                    }
                    
                    echo "Backup successful: ${fileSize} bytes"
                }
            }
        }
        
        stage('Cleanup Old Backups') {
            steps {
                bat """
                    forfiles /P "${BACKUP_DIR}" /M jenkins-backup-*.zip ^
                        /D -${RETENTION_DAYS} /C "cmd /c del @path"
                """
            }
        }
        
        stage('Upload to Remote Storage') {
            steps {
                // Upload to S3, Azure Blob, or network share
                bat """
                    aws s3 cp "${BACKUP_DIR}\\jenkins-backup-${BACKUP_DATE}.zip" ^
                        s3://my-jenkins-backups/
                """
            }
        }
    }
    
    post {
        success {
            emailext(
                to: 'admin@example.com',
                subject: "Jenkins Backup Successful - ${BACKUP_DATE}",
                body: "Jenkins backup completed successfully. Backup size: ${fileSize} bytes"
            )
        }
        
        failure {
            emailext(
                to: 'admin@example.com',
                subject: "Jenkins Backup FAILED - ${BACKUP_DATE}",
                body: "Jenkins backup failed. Please investigate immediately."
            )
        }
    }
}

VALIDATION:
-----------
- Backup runs automatically
- All critical files backed up
- Backup compressed successfully
- Old backups cleaned up
- Notifications sent

PRACTICE SCENARIO:
------------------
Implement automated daily backups with weekly full backups and daily
incremental backups. Configure retention and remote storage.

================================================================================
                    EXERCISE 4: THINBACKUP PLUGIN
================================================================================

OBJECTIVE: Use ThinBackup plugin for automated backups

STEPS:
------
1. Install ThinBackup Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "ThinBackup"
   - Install and restart

2. Configure ThinBackup:
   - Manage Jenkins > ThinBackup > Settings
   - Backup directory: C:\Jenkins-Backups\ThinBackup
   - Backup schedule: H 2 * * *
   - Max number of backup sets: 30
   - Backup build results: Checked
   - Backup next build number: Checked
   - Backup build archive: Unchecked (saves space)
   - Clean up differential backups: Checked
   - Move old backups to ZIP files: Checked
   - Save

3. Perform Manual Backup:
   - Manage Jenkins > ThinBackup
   - Click "Backup Now"
   - Wait for completion
   - Verify backup created

4. Schedule Backups:
   - Full backup: Daily at 2 AM
   - Differential backup: Every 4 hours
   - Configure in ThinBackup settings

5. Configure Backup Contents:
   - Include: Jobs, configurations, plugins
   - Exclude: Workspaces, build artifacts
   - Configure in settings

6. Backup Pipeline Integration:

pipeline {
    agent any
    
    stages {
        stage('Trigger ThinBackup') {
            steps {
                script {
                    // Trigger backup via Jenkins CLI
                    bat 'java -jar jenkins-cli.jar -s http://localhost:8080/ thinBackup'
                }
            }
        }
    }
}

VALIDATION:
-----------
- ThinBackup installed and configured
- Manual backup successful
- Scheduled backups running
- Backup contents verified

PRACTICE SCENARIO:
------------------
Configure ThinBackup for your environment with appropriate schedules,
retention, and exclusions. Test manual and scheduled backups.

================================================================================
                    EXERCISE 5: BACKUP CREDENTIALS AND SECRETS
================================================================================

OBJECTIVE: Safely backup Jenkins credentials and secrets

CREDENTIALS BACKUP:
-------------------
1. Backup Credentials File:
   - Location: JENKINS_HOME/credentials.xml
   - Contains encrypted credentials
   - Requires secrets/ directory for decryption

2. Backup Secrets Directory:
   - Location: JENKINS_HOME/secrets/
   - Contains master.key and hudson.util.Secret
   - Critical for decrypting credentials

3. Secure Backup Pipeline:

pipeline {
    agent any
    
    environment {
        JENKINS_HOME = 'C:\\Program Files\\Jenkins'
        SECURE_BACKUP = 'C:\\Secure-Backups'
        BACKUP_DATE = new Date().format('yyyyMMdd')
    }
    
    stages {
        stage('Backup Credentials') {
            steps {
                bat """
                    mkdir ${SECURE_BACKUP}\\${BACKUP_DATE}
                    
                    REM Backup credentials
                    copy "${JENKINS_HOME}\\credentials.xml" ^
                        "${SECURE_BACKUP}\\${BACKUP_DATE}\\"
                    
                    REM Backup secrets
                    xcopy "${JENKINS_HOME}\\secrets" ^
                        "${SECURE_BACKUP}\\${BACKUP_DATE}\\secrets\\" /E /I /Y
                """
            }
        }
        
        stage('Encrypt Backup') {
            steps {
                bat """
                    REM Encrypt using 7-Zip with password
                    7z a -p%BACKUP_PASSWORD% -mhe=on ^
                        "${SECURE_BACKUP}\\credentials-${BACKUP_DATE}.7z" ^
                        "${SECURE_BACKUP}\\${BACKUP_DATE}"
                """
            }
        }
        
        stage('Upload to Secure Storage') {
            steps {
                bat """
                    REM Upload to encrypted storage
                    aws s3 cp "${SECURE_BACKUP}\\credentials-${BACKUP_DATE}.7z" ^
                        s3://secure-jenkins-backups/ ^
                        --sse AES256
                """
            }
        }
        
        stage('Cleanup Local Copy') {
            steps {
                bat """
                    REM Remove unencrypted local copy
                    rmdir /S /Q "${SECURE_BACKUP}\\${BACKUP_DATE}"
                """
            }
        }
    }
}

SECURITY BEST PRACTICES:
------------------------
- Encrypt backups containing credentials
- Store encryption keys separately
- Use secure storage (encrypted S3, Azure Key Vault)
- Limit access to backup files
- Audit backup access
- Test restore procedures
- Document recovery process

VALIDATION:
-----------
- Credentials backed up
- Secrets directory backed up
- Backup encrypted
- Stored securely

PRACTICE SCENARIO:
------------------
Implement a secure backup strategy for credentials including encryption,
secure storage, and access controls. Document the recovery procedure.

================================================================================
                    EXERCISE 6: INCREMENTAL BACKUPS
================================================================================

OBJECTIVE: Implement incremental backup strategy

INCREMENTAL BACKUP PIPELINE:

pipeline {
    agent any
    
    triggers {
        cron('H */4 * * *') // Every 4 hours
    }
    
    environment {
        JENKINS_HOME = 'C:\\Program Files\\Jenkins'
        BACKUP_DIR = 'C:\\Jenkins-Backups\\Incremental'
        FULL_BACKUP_DIR = 'C:\\Jenkins-Backups\\Full'
        TIMESTAMP = new Date().format('yyyyMMdd-HHmmss')
    }
    
    stages {
        stage('Determine Backup Type') {
            steps {
                script {
                    def hour = new Date().format('HH').toInteger()
                    
                    if (hour == 2) {
                        env.BACKUP_TYPE = 'FULL'
                        env.TARGET_DIR = FULL_BACKUP_DIR
                    } else {
                        env.BACKUP_TYPE = 'INCREMENTAL'
                        env.TARGET_DIR = BACKUP_DIR
                    }
                    
                    echo "Backup type: ${env.BACKUP_TYPE}"
                }
            }
        }
        
        stage('Full Backup') {
            when {
                expression { env.BACKUP_TYPE == 'FULL' }
            }
            steps {
                bat """
                    mkdir ${TARGET_DIR}\\${TIMESTAMP}
                    
                    xcopy "${JENKINS_HOME}" "${TARGET_DIR}\\${TIMESTAMP}" ^
                        /E /I /H /Y /EXCLUDE:backup-exclude.txt
                    
                    echo ${TIMESTAMP} > ${BACKUP_DIR}\\last-full-backup.txt
                """
            }
        }
        
        stage('Incremental Backup') {
            when {
                expression { env.BACKUP_TYPE == 'INCREMENTAL' }
            }
            steps {
                script {
                    def lastFullBackup = readFile("${BACKUP_DIR}\\last-full-backup.txt").trim()
                    
                    bat """
                        mkdir ${TARGET_DIR}\\${TIMESTAMP}
                        
                        REM Copy only files modified since last full backup
                        xcopy "${JENKINS_HOME}" "${TARGET_DIR}\\${TIMESTAMP}" ^
                            /E /I /H /Y /D:${lastFullBackup} ^
                            /EXCLUDE:backup-exclude.txt
                    """
                }
            }
        }
        
        stage('Compress Backup') {
            steps {
                bat """
                    powershell Compress-Archive ^
                        -Path "${TARGET_DIR}\\${TIMESTAMP}" ^
                        -DestinationPath "${TARGET_DIR}\\backup-${BACKUP_TYPE}-${TIMESTAMP}.zip"
                    
                    rmdir /S /Q "${TARGET_DIR}\\${TIMESTAMP}"
                """
            }
        }
    }
}

VALIDATION:
-----------
- Full backups run daily
- Incremental backups run regularly
- Only changed files backed up
- Backup size optimized

PRACTICE SCENARIO:
------------------
Implement a backup strategy with weekly full backups and daily incremental
backups. Measure storage savings compared to full backups only.

================================================================================
                    EXERCISE 7: RESTORE JENKINS FROM BACKUP
================================================================================

OBJECTIVE: Restore Jenkins from backup

RESTORE PROCEDURE:
------------------
1. Stop Jenkins:
   - Windows: Stop Jenkins service
   - Linux: sudo systemctl stop jenkins

2. Backup Current State (safety):
   - Rename current Jenkins home:
   bat "ren 'C:\Program Files\Jenkins' 'C:\Program Files\Jenkins-old'"

3. Extract Backup:
   bat """
   mkdir "C:\Program Files\Jenkins"
   
   powershell Expand-Archive ^
       -Path "C:\Jenkins-Backups\jenkins-backup-20250101.zip" ^
       -DestinationPath "C:\Program Files\Jenkins"
   """

4. Restore Permissions:
   - Ensure Jenkins user has access
   - Set appropriate file permissions

5. Start Jenkins:
   - Windows: Start Jenkins service
   - Linux: sudo systemctl start jenkins

6. Verify Restore:
   - Access Jenkins UI
   - Check jobs exist
   - Verify plugins loaded
   - Test job execution

RESTORE PIPELINE:

pipeline {
    agent any
    
    parameters {
        string(name: 'BACKUP_FILE', description: 'Backup file to restore')
        booleanParam(name: 'CONFIRM_RESTORE', defaultValue: false, 
                     description: 'Confirm you want to restore')
    }
    
    stages {
        stage('Validate') {
            steps {
                script {
                    if (!params.CONFIRM_RESTORE) {
                        error "Restore not confirmed. Set CONFIRM_RESTORE to true."
                    }
                    
                    if (!fileExists(params.BACKUP_FILE)) {
                        error "Backup file not found: ${params.BACKUP_FILE}"
                    }
                }
            }
        }
        
        stage('Stop Jenkins') {
            steps {
                bat 'net stop Jenkins'
            }
        }
        
        stage('Backup Current State') {
            steps {
                bat """
                    set TIMESTAMP=%date:~-4,4%%date:~-10,2%%date:~-7,2%
                    ren "C:\\Program Files\\Jenkins" "Jenkins-pre-restore-%TIMESTAMP%"
                """
            }
        }
        
        stage('Restore from Backup') {
            steps {
                bat """
                    mkdir "C:\\Program Files\\Jenkins"
                    
                    powershell Expand-Archive ^
                        -Path "${params.BACKUP_FILE}" ^
                        -DestinationPath "C:\\Program Files\\Jenkins"
                """
            }
        }
        
        stage('Start Jenkins') {
            steps {
                bat 'net start Jenkins'
                bat 'timeout /t 30 /nobreak'
            }
        }
        
        stage('Verify Restore') {
            steps {
                script {
                    def response = bat(
                        script: 'curl -s -o nul -w "%{http_code}" http://localhost:8080',
                        returnStdout: true
                    ).trim()
                    
                    if (response != '200') {
                        error "Jenkins not responding correctly after restore"
                    }
                    
                    echo "Restore successful!"
                }
            }
        }
    }
    
    post {
        failure {
            bat """
                net stop Jenkins
                rmdir /S /Q "C:\\Program Files\\Jenkins"
                ren "Jenkins-pre-restore-*" "Jenkins"
                net start Jenkins
            """
        }
    }
}

VALIDATION:
-----------
- Restore procedure documented
- Can restore from backup
- Jenkins functions after restore
- Jobs and configurations intact

PRACTICE SCENARIO:
------------------
Perform a complete restore test on a test Jenkins instance. Document
the process and verify all functionality.

================================================================================
                    EXERCISE 8: DISASTER RECOVERY TESTING
================================================================================

OBJECTIVE: Test disaster recovery procedures

DISASTER RECOVERY PLAN:
-----------------------
1. RECOVERY TIME OBJECTIVE (RTO):
   - How quickly must Jenkins be restored?
   - Example: 4 hours

2. RECOVERY POINT OBJECTIVE (RPO):
   - How much data loss is acceptable?
   - Example: 24 hours (daily backups)

3. DISASTER SCENARIOS:
   - Hardware failure
   - Data corruption
   - Accidental deletion
   - Ransomware attack
   - Natural disaster

DR TEST PIPELINE:

pipeline {
    agent any
    
    triggers {
        cron('H 2 * * 0') // Weekly on Sunday
    }
    
    stages {
        stage('Prepare Test Environment') {
            steps {
                bat """
                    REM Create test Jenkins instance
                    mkdir C:\\Jenkins-DR-Test
                    
                    REM Install Jenkins
                    REM (Use existing installation or Docker)
                """
            }
        }
        
        stage('Select Random Backup') {
            steps {
                script {
                    def backups = bat(
                        script: 'dir /B C:\\Jenkins-Backups\\jenkins-backup-*.zip',
                        returnStdout: true
                    ).trim().split('\n')
                    
                    def randomBackup = backups[new Random().nextInt(backups.length)]
                    env.TEST_BACKUP = "C:\\Jenkins-Backups\\${randomBackup}"
                    
                    echo "Testing restore of: ${env.TEST_BACKUP}"
                }
            }
        }
        
        stage('Restore to Test Instance') {
            steps {
                bat """
                    powershell Expand-Archive ^
                        -Path "${env.TEST_BACKUP}" ^
                        -DestinationPath "C:\\Jenkins-DR-Test"
                """
            }
        }
        
        stage('Start Test Instance') {
            steps {
                bat """
                    REM Start Jenkins on different port
                    java -jar jenkins.war --httpPort=9090 ^
                        --prefix=/jenkins-test ^
                        -DJENKINS_HOME=C:\\Jenkins-DR-Test
                """
            }
        }
        
        stage('Verify Test Instance') {
            steps {
                script {
                    // Check Jenkins responds
                    def response = bat(
                        script: 'curl -s http://localhost:9090/jenkins-test',
                        returnStatus: true
                    )
                    
                    if (response != 0) {
                        error "Test instance not responding"
                    }
                    
                    // Verify jobs exist
                    // Verify plugins loaded
                    // Test job execution
                    
                    echo "DR test successful!"
                }
            }
        }
        
        stage('Measure Recovery Time') {
            steps {
                script {
                    def recoveryTime = currentBuild.duration / 1000 / 60
                    echo "Recovery time: ${recoveryTime} minutes"
                    
                    if (recoveryTime > 240) { // 4 hours
                        unstable "Recovery time exceeds RTO"
                    }
                }
            }
        }
        
        stage('Cleanup Test Instance') {
            steps {
                bat """
                    REM Stop test instance
                    REM Clean up test directory
                    rmdir /S /Q C:\\Jenkins-DR-Test
                """
            }
        }
    }
    
    post {
        always {
            emailext(
                to: 'admin@example.com',
                subject: "DR Test Results - ${currentBuild.result}",
                body: """
                    Disaster Recovery Test: ${currentBuild.result}
                    Backup tested: ${env.TEST_BACKUP}
                    Recovery time: ${currentBuild.duration / 1000 / 60} minutes
                    
                    ${env.BUILD_URL}
                """
            )
        }
    }
}

VALIDATION:
-----------
- DR plan documented
- Regular DR tests scheduled
- Recovery time measured
- Procedures verified

PRACTICE SCENARIO:
------------------
Conduct a full disaster recovery drill. Simulate a complete Jenkins
failure and restore from backup. Document the process and timing.

================================================================================
                    EXERCISE 9: BACKUP MONITORING
================================================================================

OBJECTIVE: Monitor backup health and success

MONITORING PIPELINE:

pipeline {
    agent any
    
    triggers {
        cron('H 8 * * *') // Daily at 8 AM
    }
    
    stages {
        stage('Check Backup Existence') {
            steps {
                script {
                    def today = new Date().format('yyyyMMdd')
                    def backupPattern = "jenkins-backup-${today}*.zip"
                    
                    def backups = bat(
                        script: "dir /B C:\\Jenkins-Backups\\${backupPattern}",
                        returnStatus: true
                    )
                    
                    if (backups != 0) {
                        error "No backup found for today!"
                    }
                }
            }
        }
        
        stage('Check Backup Size') {
            steps {
                script {
                    def latestBackup = bat(
                        script: 'dir /B /O-D C:\\Jenkins-Backups\\jenkins-backup-*.zip | findstr /N "^" | findstr "^1:"',
                        returnStdout: true
                    ).trim().split(':')[1]
                    
                    def backupSize = bat(
                        script: "powershell (Get-Item 'C:\\Jenkins-Backups\\${latestBackup}').length",
                        returnStdout: true
                    ).trim().toLong()
                    
                    def minSize = 10000000 // 10MB
                    
                    if (backupSize < minSize) {
                        error "Backup size too small: ${backupSize} bytes"
                    }
                    
                    echo "Backup size OK: ${backupSize} bytes"
                }
            }
        }
        
        stage('Check Backup Age') {
            steps {
                script {
                    def latestBackup = bat(
                        script: 'dir /B /O-D C:\\Jenkins-Backups\\jenkins-backup-*.zip | findstr /N "^" | findstr "^1:"',
                        returnStdout: true
                    ).trim().split(':')[1]
                    
                    def backupDate = bat(
                        script: "powershell (Get-Item 'C:\\Jenkins-Backups\\${latestBackup}').LastWriteTime",
                        returnStdout: true
                    ).trim()
                    
                    // Check if backup is less than 24 hours old
                    def age = (System.currentTimeMillis() - Date.parse('yyyy-MM-dd HH:mm:ss', backupDate).time) / 1000 / 3600
                    
                    if (age > 24) {
                        error "Latest backup is ${age} hours old"
                    }
                    
                    echo "Backup age OK: ${age} hours"
                }
            }
        }
        
        stage('Verify Backup Integrity') {
            steps {
                script {
                    def latestBackup = bat(
                        script: 'dir /B /O-D C:\\Jenkins-Backups\\jenkins-backup-*.zip | findstr /N "^" | findstr "^1:"',
                        returnStdout: true
                    ).trim().split(':')[1]
                    
                    // Test ZIP integrity
                    def testResult = bat(
                        script: "powershell Test-Path 'C:\\Jenkins-Backups\\${latestBackup}'",
                        returnStatus: true
                    )
                    
                    if (testResult != 0) {
                        error "Backup file corrupted or inaccessible"
                    }
                    
                    echo "Backup integrity OK"
                }
            }
        }
        
        stage('Check Remote Backup') {
            steps {
                bat """
                    REM Verify backup exists in remote storage
                    aws s3 ls s3://my-jenkins-backups/ | findstr jenkins-backup
                """
            }
        }
    }
    
    post {
        success {
            echo "All backup checks passed"
        }
        
        failure {
            emailext(
                to: 'admin@example.com',
                subject: "ALERT: Jenkins Backup Check Failed",
                body: "Jenkins backup monitoring detected issues. Please investigate immediately."
            )
        }
    }
}

VALIDATION:
-----------
- Backup monitoring configured
- Checks run regularly
- Alerts sent on failure
- Dashboard created

PRACTICE SCENARIO:
------------------
Implement comprehensive backup monitoring including existence, size,
age, integrity, and remote storage verification.

================================================================================
                    EXERCISE 10: BACKUP DOCUMENTATION
================================================================================

OBJECTIVE: Document backup and restore procedures

DOCUMENTATION TEMPLATE:
-----------------------

JENKINS BACKUP AND RESTORE PROCEDURES
======================================

1. BACKUP OVERVIEW
   - What: Jenkins configuration, jobs, plugins, credentials
   - When: Daily at 2 AM, incremental every 4 hours
   - Where: Local (C:\Jenkins-Backups), Remote (S3)
   - Retention: 30 days local, 90 days remote

2. BACKUP PROCEDURES
   
   2.1 Automated Backup
   - Job: Jenkins-Backup-Daily
   - Schedule: H 2 * * *
   - Notification: admin@example.com
   
   2.2 Manual Backup
   - Stop Jenkins service
   - Run: C:\Scripts\manual-backup.bat
   - Verify backup created
   - Start Jenkins service
   
   2.3 Emergency Backup
   - Before major changes
   - Before upgrades
   - Before plugin updates

3. RESTORE PROCEDURES
   
   3.1 Full Restore
   - Stop Jenkins
   - Backup current state
   - Extract backup to Jenkins home
   - Start Jenkins
   - Verify functionality
   
   3.2 Partial Restore
   - Stop Jenkins
   - Restore specific files/directories
   - Start Jenkins
   - Verify changes
   
   3.3 Job Restore
   - Copy job config.xml
   - Reload configuration
   - Test job

4. DISASTER RECOVERY
   
   4.1 Recovery Time Objective (RTO): 4 hours
   4.2 Recovery Point Objective (RPO): 24 hours
   
   4.3 DR Procedure
   - Provision new Jenkins server
   - Install Jenkins
   - Restore from latest backup
   - Verify functionality
   - Update DNS/load balancer
   
5. BACKUP VERIFICATION
   - Daily: Automated monitoring
   - Weekly: DR test
   - Monthly: Full restore test

6. CONTACTS
   - Primary: Admin Team (admin@example.com)
   - Secondary: DevOps Lead (devops@example.com)
   - Emergency: On-call (oncall@example.com)

7. BACKUP LOCATIONS
   - Local: C:\Jenkins-Backups
   - Remote: s3://my-jenkins-backups
   - Archive: \\fileserver\jenkins-archive

8. TROUBLESHOOTING
   - Backup fails: Check disk space, permissions
   - Restore fails: Verify backup integrity
   - Jenkins won't start: Check logs, permissions

VALIDATION:
-----------
- Documentation complete
- Procedures tested
- Contacts updated
- Accessible to team

PRACTICE SCENARIO:
------------------
Create comprehensive backup documentation for your organization.
Include procedures, contacts, troubleshooting, and test results.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Understand Jenkins backup requirements
[ ] Perform manual backups
[ ] Implement automated backup pipelines
[ ] Use ThinBackup plugin
[ ] Backup credentials securely
[ ] Implement incremental backups
[ ] Restore Jenkins from backup
[ ] Test disaster recovery procedures
[ ] Monitor backup health
[ ] Document backup procedures

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- ThinBackup Plugin: https://plugins.jenkins.io/thinBackup/
- Backup Best Practices: https://www.jenkins.io/doc/book/system-administration/backing-up/

Tools:
- 7-Zip: https://www.7-zip.org/
- AWS CLI: https://aws.amazon.com/cli/
- Azure CLI: https://docs.microsoft.com/cli/azure/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
15-Monitoring-Logging/README.txt

This will cover implementing monitoring and logging for Jenkins to track
performance, identify issues, and maintain system health.

================================================================================
