================================================================================
                    09 - SECURITY AND AUTHENTICATION
================================================================================

OVERVIEW:
---------
This module covers implementing security, authentication, authorization, and
access control in Jenkins. Learn to secure your Jenkins instance for enterprise
environments with proper user management and permissions.

LEARNING OBJECTIVES:
--------------------
- Configure authentication strategies
- Implement authorization and access control
- Manage user accounts and groups
- Configure LDAP/Active Directory integration
- Implement role-based access control (RBAC)
- Secure Jenkins with HTTPS
- Manage credentials securely
- Implement security best practices
- Configure audit logging
- Handle security vulnerabilities

PREREQUISITES:
--------------
- Completed Module 08: Plugins Management
- Admin access to Jenkins
- Understanding of security concepts
- Basic knowledge of LDAP (for integration exercises)

================================================================================
                    EXERCISE 1: ENABLE SECURITY
================================================================================

OBJECTIVE: Enable and configure basic Jenkins security

STEPS:
------
1. Access Security Configuration:
   - Click "Manage Jenkins"
   - Click "Configure Global Security"
   - Review current security settings

2. Enable Security:
   - Check "Enable security" (if not already enabled)
   - This activates authentication and authorization

3. Configure Security Realm (Authentication):
   - Select "Jenkins' own user database"
   - Check "Allow users to sign up"
   - This allows Jenkins to manage its own users

4. Configure Authorization:
   - Select "Logged-in users can do anything"
   - This gives all authenticated users full access
   - Note: This is for learning; not recommended for production

5. Save and Test:
   - Click "Save"
   - Logout and login again
   - Verify security is active

SECURITY REALMS (AUTHENTICATION OPTIONS):
-----------------------------------------
- Jenkins' own user database
- LDAP
- Active Directory
- Unix user/group database
- Delegate to servlet container

AUTHORIZATION STRATEGIES:
-------------------------
- Anyone can do anything (no security)
- Legacy mode (deprecated)
- Logged-in users can do anything
- Matrix-based security
- Project-based Matrix Authorization
- Role-Based Strategy

VALIDATION:
-----------
- Security enabled successfully
- Can login with credentials
- Unauthorized users cannot access
- Settings saved correctly

PRACTICE SCENARIO:
------------------
Document the security configuration for your Jenkins instance. Explain
why you chose specific authentication and authorization strategies.

================================================================================
                    EXERCISE 2: USER MANAGEMENT
================================================================================

OBJECTIVE: Create and manage Jenkins users

STEPS:
------
1. Create Users:
   - Go to "Manage Jenkins" > "Manage Users"
   - Click "Create User"
   - Create users:
     * Username: developer1, Password: Dev@123, Full name: Developer One
     * Username: tester1, Password: Test@123, Full name: Tester One
     * Username: deployer1, Password: Deploy@123, Full name: Deployer One
   - Click "Create User" for each

2. Modify User Settings:
   - Click on a username
   - Click "Configure"
   - Update:
     * Description
     * Email address
     * API Token (generate if needed)
   - Save

3. Delete User:
   - In "Manage Users"
   - Click red X next to user
   - Confirm deletion
   - User removed from system

4. Disable User Signup:
   - Go to "Configure Global Security"
   - Uncheck "Allow users to sign up"
   - Save
   - New users can only be created by admins

5. Password Policy:
   - Consider implementing password requirements
   - Document password policy
   - Communicate to users
   - Regular password rotation

USER MANAGEMENT BEST PRACTICES:
--------------------------------
- Use strong passwords
- Disable unused accounts
- Regular access reviews
- Principle of least privilege
- Document user roles
- Audit user activities
- Implement password policies

VALIDATION:
-----------
- Multiple users created
- Can login as different users
- User settings configurable
- Signup disabled for security

PRACTICE SCENARIO:
------------------
Create a user management policy including account creation process,
password requirements, access review schedule, and deactivation procedures.

================================================================================
                    EXERCISE 3: MATRIX-BASED SECURITY
================================================================================

OBJECTIVE: Implement fine-grained access control

STEPS:
------
1. Enable Matrix-Based Security:
   - Go to "Configure Global Security"
   - Authorization: Select "Matrix-based security"
   - Matrix table appears

2. Configure Admin Permissions:
   - Add user: admin
   - Check ALL permissions for admin
   - Ensure "Administer" is checked

3. Configure Developer Permissions:
   - Add user: developer1
   - Grant permissions:
     * Overall: Read
     * Job: Build, Cancel, Read, Workspace
     * View: Read
     * SCM: Tag
   - Save

4. Configure Tester Permissions:
   - Add user: tester1
   - Grant permissions:
     * Overall: Read
     * Job: Read, Workspace
     * View: Read
   - Save

5. Configure Deployer Permissions:
   - Add user: deployer1
   - Grant permissions:
     * Overall: Read
     * Job: Build, Cancel, Configure, Read, Workspace
     * View: Read
   - Save

6. Test Permissions:
   - Login as each user
   - Verify they can only perform allowed actions
   - Verify restrictions work

PERMISSION CATEGORIES:
----------------------
Overall:
- Administer: Full system admin
- Read: View Jenkins
- RunScripts: Execute Groovy scripts

Credentials:
- Create, Delete, ManageDomains, Update, View

Job:
- Build, Cancel, Configure, Create, Delete, Discover, Move, Read, Workspace

View:
- Configure, Create, Delete, Read

VALIDATION:
-----------
- Matrix security configured
- Different users have different permissions
- Restrictions enforced
- Admin retains full access

PRACTICE SCENARIO:
------------------
Design a permission matrix for a team with: admins, developers, testers,
and viewers. Document what each role can and cannot do.

================================================================================
                    EXERCISE 4: PROJECT-BASED MATRIX AUTHORIZATION
================================================================================

OBJECTIVE: Implement per-project access control

STEPS:
------
1. Enable Project-Based Security:
   - Go to "Configure Global Security"
   - Authorization: "Project-based Matrix Authorization Strategy"
   - Configure global defaults
   - Save

2. Create Test Projects:
   - Create job: "Project-A"
   - Create job: "Project-B"
   - Create job: "Shared-Project"

3. Configure Project-A Permissions:
   - Open "Project-A" configuration
   - Check "Enable project-based security"
   - Add user: developer1
   - Grant: Build, Read, Workspace
   - Save

4. Configure Project-B Permissions:
   - Open "Project-B" configuration
   - Enable project-based security
   - Add user: tester1
   - Grant: Read, Workspace
   - Save

5. Configure Shared Project:
   - Open "Shared-Project" configuration
   - Enable project-based security
   - Add multiple users with different permissions
   - Save

6. Test Access:
   - Login as developer1
   - Verify can access Project-A but not Project-B
   - Login as tester1
   - Verify can access Project-B but not Project-A

VALIDATION:
-----------
- Project-based security working
- Users can only access authorized projects
- Different permissions per project
- Shared projects accessible to multiple users

PRACTICE SCENARIO:
------------------
Design a project structure with different teams (Frontend, Backend, DevOps)
where each team has access only to their projects plus shared projects.

================================================================================
                    EXERCISE 5: ROLE-BASED ACCESS CONTROL (RBAC)
================================================================================

OBJECTIVE: Implement role-based security strategy

STEPS:
------
1. Install Role Strategy Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "Role-based Authorization Strategy"
   - Install and restart

2. Enable Role-Based Strategy:
   - Configure Global Security
   - Authorization: "Role-Based Strategy"
   - Save

3. Manage Roles:
   - Manage Jenkins > Manage and Assign Roles
   - Click "Manage Roles"

4. Create Global Roles:
   - Add role: "admin"
     * Permissions: ALL
   - Add role: "developer"
     * Permissions: Overall Read, Job Build/Read/Workspace
   - Add role: "viewer"
     * Permissions: Overall Read, Job Read
   - Save

5. Create Project Roles:
   - Add role: "project-admin"
     * Pattern: .*
     * Permissions: Job ALL
   - Add role: "project-developer"
     * Pattern: dev-.*
     * Permissions: Job Build/Read/Workspace
   - Add role: "project-tester"
     * Pattern: test-.*
     * Permissions: Job Read/Workspace
   - Save

6. Assign Roles:
   - Click "Assign Roles"
   - Global roles:
     * admin: admin
     * developer: developer1, developer2
     * viewer: tester1
   - Project roles:
     * project-developer: developer1 (for dev-.* jobs)
     * project-tester: tester1 (for test-.* jobs)
   - Save

7. Test Role-Based Access:
   - Create jobs: dev-app, test-app, prod-app
   - Login as developer1
   - Verify access to dev-app only
   - Login as tester1
   - Verify access to test-app only

ROLE DESIGN PATTERNS:
---------------------
- Admin: Full system access
- Developer: Build and read jobs
- Tester: Read and test jobs
- Deployer: Deploy to environments
- Viewer: Read-only access
- Project-specific roles

VALIDATION:
-----------
- RBAC plugin installed
- Roles defined correctly
- Users assigned to roles
- Access control working as expected

PRACTICE SCENARIO:
------------------
Design a complete RBAC strategy for an organization with multiple teams
and projects. Define roles, permissions, and assignment rules.

================================================================================
                    EXERCISE 6: LDAP INTEGRATION
================================================================================

OBJECTIVE: Integrate Jenkins with LDAP for authentication

STEPS:
------
1. Install LDAP Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "LDAP Plugin"
   - Install and restart

2. Configure LDAP:
   - Configure Global Security
   - Security Realm: "LDAP"
   - Server: ldap://ldap.example.com:389
   - Root DN: dc=example,dc=com
   - User search base: ou=users
   - User search filter: uid={0}
   - Group search base: ou=groups
   - Group search filter: (member={0})

3. Advanced LDAP Configuration:
   - Manager DN: cn=admin,dc=example,dc=com
   - Manager Password: admin-password
   - Display Name LDAP attribute: displayName
   - Email Address LDAP attribute: mail

4. Test LDAP Connection:
   - Click "Test LDAP settings"
   - Enter test username
   - Verify connection successful
   - Save

5. Configure Group-Based Authorization:
   - Authorization: Matrix-based security
   - Add LDAP groups:
     * cn=jenkins-admins,ou=groups,dc=example,dc=com: Full access
     * cn=developers,ou=groups,dc=example,dc=com: Developer access
     * cn=viewers,ou=groups,dc=example,dc=com: Read-only
   - Save

6. Test LDAP Authentication:
   - Logout
   - Login with LDAP credentials
   - Verify authentication works
   - Verify group-based permissions

LDAP CONFIGURATION PARAMETERS:
-------------------------------
- Server: LDAP server URL
- Root DN: Base DN for searches
- User search base: Where to find users
- User search filter: How to match users
- Group search base: Where to find groups
- Group membership: How to determine membership

VALIDATION:
-----------
- LDAP integration configured
- Can authenticate with LDAP credentials
- Group memberships recognized
- Permissions based on LDAP groups

PRACTICE SCENARIO:
------------------
Set up LDAP integration for your organization. Document the LDAP structure,
search filters, and group mappings to Jenkins permissions.

================================================================================
                    EXERCISE 7: ACTIVE DIRECTORY INTEGRATION
================================================================================

OBJECTIVE: Integrate Jenkins with Active Directory

STEPS:
------
1. Install Active Directory Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "Active Directory plugin"
   - Install and restart

2. Configure Active Directory:
   - Configure Global Security
   - Security Realm: "Active Directory"
   - Domain: example.com
   - Domain Controller: dc.example.com:3268
   - Site: (optional)
   - Bind DN: (optional, for service account)
   - Bind Password: (optional)

3. Advanced AD Configuration:
   - Check "Allow users to sign up"
   - TLS Configuration: (if using LDAPS)
   - Cache configuration: 15 minutes
   - Start TLS: (if required)

4. Test AD Connection:
   - Click "Test Domain"
   - Enter AD username and password
   - Verify connection successful
   - Save

5. Configure AD Group Permissions:
   - Authorization: Matrix-based security
   - Add AD groups:
     * DOMAIN\Jenkins-Admins: Full access
     * DOMAIN\Developers: Developer access
     * DOMAIN\QA-Team: Tester access
   - Save

6. Test AD Authentication:
   - Logout
   - Login with AD credentials (username@domain.com)
   - Verify authentication works
   - Verify group-based permissions

ACTIVE DIRECTORY BEST PRACTICES:
---------------------------------
- Use service account for binding
- Configure TLS for security
- Cache AD lookups for performance
- Use security groups for permissions
- Document AD group mappings
- Regular AD sync testing

VALIDATION:
-----------
- AD integration configured
- Can authenticate with AD credentials
- AD groups recognized
- Permissions based on AD groups

PRACTICE SCENARIO:
------------------
Design an AD integration strategy including service account setup, group
structure, permission mappings, and troubleshooting procedures.

================================================================================
                    EXERCISE 8: CREDENTIALS MANAGEMENT
================================================================================

OBJECTIVE: Securely manage credentials in Jenkins

STEPS:
------
1. Access Credentials:
   - Manage Jenkins > Manage Credentials
   - Click "(global)" domain
   - View existing credentials

2. Add Username/Password Credential:
   - Click "Add Credentials"
   - Kind: Username with password
   - Scope: Global
   - Username: git-user
   - Password: git-password
   - ID: git-credentials
   - Description: Git repository access
   - Click "OK"

3. Add SSH Key Credential:
   - Add Credentials
   - Kind: SSH Username with private key
   - Username: jenkins
   - Private Key: Enter directly (paste key)
   - Passphrase: (if key is encrypted)
   - ID: ssh-key
   - Description: SSH access to servers
   - OK

4. Add Secret Text:
   - Add Credentials
   - Kind: Secret text
   - Secret: api-token-value
   - ID: api-token
   - Description: API authentication token
   - OK

5. Add Secret File:
   - Add Credentials
   - Kind: Secret file
   - File: Upload certificate or key file
   - ID: ssl-cert
   - Description: SSL certificate
   - OK

6. Use Credentials in Pipeline:

pipeline {
    agent any
    
    environment {
        GIT_CREDS = credentials('git-credentials')
        API_TOKEN = credentials('api-token')
    }
    
    stages {
        stage('Use Credentials') {
            steps {
                bat "echo Username: %GIT_CREDS_USR%"
                bat "echo Using API token for authentication"
                // Password available as GIT_CREDS_PSW
                // Never echo passwords!
            }
        }
    }
}

7. Credential Domains:
   - Create domain for specific scope
   - Add domain: "Production"
   - Specifications: Hostname = prod.example.com
   - Add credentials to domain
   - Credentials only available in that domain

CREDENTIAL TYPES:
-----------------
- Username with password
- SSH Username with private key
- Secret text
- Secret file
- Certificate
- Docker server credentials
- Kubernetes service account

CREDENTIAL BEST PRACTICES:
---------------------------
- Use credential IDs, not inline secrets
- Limit credential scope
- Regular credential rotation
- Audit credential usage
- Never log credentials
- Use domains for isolation
- Document credential purposes

VALIDATION:
-----------
- Multiple credential types created
- Can use credentials in pipelines
- Credentials not exposed in logs
- Domains configured correctly

PRACTICE SCENARIO:
------------------
Create a credential management strategy including types of credentials,
rotation schedule, access control, and audit procedures.

================================================================================
                    EXERCISE 9: HTTPS CONFIGURATION
================================================================================

OBJECTIVE: Secure Jenkins with HTTPS

STEPS:
------
1. Generate SSL Certificate:
   - For testing, create self-signed certificate:
     keytool -genkey -keyalg RSA -alias jenkins -keystore jenkins.jks -storepass password -keysize 2048
   - Answer certificate questions
   - Certificate saved to jenkins.jks

2. Configure Jenkins for HTTPS:
   - Stop Jenkins service
   - Edit jenkins.xml (for Windows service)
   - Or modify startup command:
     java -jar jenkins.war --httpPort=-1 --httpsPort=8443 --httpsKeyStore=C:\Jenkins\jenkins.jks --httpsKeyStorePassword=password

3. Start Jenkins with HTTPS:
   - Start Jenkins service
   - Access: https://localhost:8443
   - Accept self-signed certificate warning (for testing)

4. Configure Jenkins URL:
   - Manage Jenkins > Configure System
   - Jenkins URL: https://localhost:8443/
   - Save

5. Force HTTPS Redirect:
   - Install "Reverse Proxy Auth Plugin"
   - Configure to redirect HTTP to HTTPS
   - Test that HTTP redirects to HTTPS

6. Production Certificate:
   - Obtain certificate from CA (Let's Encrypt, etc.)
   - Convert to JKS format if needed
   - Update Jenkins configuration
   - Restart Jenkins
   - Verify valid certificate

HTTPS BEST PRACTICES:
---------------------
- Use valid certificates in production
- Keep certificates up to date
- Use strong cipher suites
- Disable weak protocols (SSLv3, TLS 1.0)
- Implement HSTS headers
- Regular security audits

VALIDATION:
-----------
- HTTPS configured successfully
- Can access Jenkins via HTTPS
- HTTP redirects to HTTPS (if configured)
- Certificate valid (or self-signed accepted)

PRACTICE SCENARIO:
------------------
Configure Jenkins with a valid SSL certificate from Let's Encrypt. Document
the process including certificate generation, installation, and renewal.

================================================================================
                    EXERCISE 10: SECURITY BEST PRACTICES
================================================================================

OBJECTIVE: Implement comprehensive security measures

SECURITY CHECKLIST:
-------------------

1. AUTHENTICATION:
   [ ] Strong authentication enabled
   [ ] LDAP/AD integration configured
   [ ] User signup disabled
   [ ] Strong password policy enforced
   [ ] Multi-factor authentication considered

2. AUTHORIZATION:
   [ ] Principle of least privilege applied
   [ ] Role-based access control implemented
   [ ] Project-based permissions configured
   [ ] Regular access reviews scheduled
   [ ] Unused accounts disabled

3. NETWORK SECURITY:
   [ ] HTTPS enabled
   [ ] Firewall configured
   [ ] Access restricted to authorized IPs
   [ ] Reverse proxy configured (if applicable)
   [ ] Security headers configured

4. CREDENTIALS:
   [ ] All secrets in Credentials plugin
   [ ] No hardcoded credentials
   [ ] Regular credential rotation
   [ ] Credential access audited
   [ ] Unused credentials removed

5. PLUGINS:
   [ ] Only necessary plugins installed
   [ ] All plugins up to date
   [ ] Security advisories monitored
   [ ] Plugin sources verified
   [ ] Regular plugin audits

6. SYSTEM:
   [ ] Jenkins up to date
   [ ] Java up to date
   [ ] Operating system patched
   [ ] Antivirus configured
   [ ] Regular backups

7. MONITORING:
   [ ] Audit logging enabled
   [ ] Security events monitored
   [ ] Failed login attempts tracked
   [ ] Unusual activity detected
   [ ] Regular security reviews

8. SCRIPTS:
   [ ] Script approval configured
   [ ] Groovy sandbox enabled
   [ ] Script execution restricted
   [ ] Scripts reviewed before approval
   [ ] Script security audited

9. AGENTS:
   [ ] Agent-master security enabled
   [ ] Agents run as non-root
   [ ] Agent access controlled
   [ ] Agent communications encrypted
   [ ] Agent logs monitored

10. DOCUMENTATION:
    [ ] Security policy documented
    [ ] Incident response plan created
    [ ] Security contacts identified
    [ ] Procedures documented
    [ ] Team trained on security

IMPLEMENTATION EXERCISE:
------------------------
1. Review current security posture
2. Identify gaps
3. Prioritize improvements
4. Implement security measures
5. Document configurations
6. Train team
7. Schedule regular reviews

VALIDATION:
-----------
- All checklist items addressed
- Security policy documented
- Team trained
- Regular reviews scheduled

PRACTICE SCENARIO:
------------------
Conduct a security audit of your Jenkins instance. Document findings,
create remediation plan, implement improvements, and establish ongoing
security monitoring.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Enable and configure Jenkins security
[ ] Create and manage user accounts
[ ] Implement matrix-based security
[ ] Configure project-based authorization
[ ] Implement role-based access control
[ ] Integrate with LDAP/Active Directory
[ ] Manage credentials securely
[ ] Configure HTTPS
[ ] Implement security best practices
[ ] Conduct security audits

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Security: https://www.jenkins.io/doc/book/security/
- Managing Security: https://www.jenkins.io/doc/book/managing/security/
- Credentials Plugin: https://plugins.jenkins.io/credentials/

Security Resources:
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- CIS Benchmarks: https://www.cisecurity.org/benchmark/jenkins
- Security Advisories: https://www.jenkins.io/security/advisories/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
10-Distributed-Builds/README.txt

This will cover setting up Jenkins master-agent architecture for distributed
builds and scalable CI/CD infrastructure.

================================================================================
