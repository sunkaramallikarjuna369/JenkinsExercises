================================================================================
                        10 - DISTRIBUTED BUILDS
================================================================================

OVERVIEW:
---------
This module covers setting up Jenkins master-agent (formerly master-slave)
architecture for distributed builds. Learn to scale Jenkins horizontally,
distribute workload, and build on multiple platforms simultaneously.

LEARNING OBJECTIVES:
--------------------
- Understand master-agent architecture
- Configure Jenkins agents (nodes)
- Set up agents on different platforms
- Implement agent labels and restrictions
- Configure cloud-based agents
- Manage agent capacity and load
- Implement agent security
- Monitor agent health
- Optimize distributed builds
- Troubleshoot agent issues

PREREQUISITES:
--------------
- Completed Module 09: Security and Authentication
- Multiple machines or VMs available (or Docker)
- Network connectivity between master and agents
- Understanding of distributed systems

================================================================================
                    EXERCISE 1: MASTER-AGENT ARCHITECTURE
================================================================================

OBJECTIVE: Understand Jenkins distributed build architecture

ARCHITECTURE COMPONENTS:
------------------------

1. JENKINS MASTER (CONTROLLER):
   - Central coordination point
   - Schedules builds on agents
   - Monitors agent status
   - Stores build results
   - Serves web interface
   - Manages configuration

2. JENKINS AGENTS (NODES):
   - Execute builds
   - Report status to master
   - Provide build environment
   - Can be permanent or ephemeral
   - Can run different OS/platforms

3. COMMUNICATION:
   - Master initiates connection to agents
   - Or agents connect to master (JNLP)
   - Encrypted communication
   - Bidirectional data transfer

BENEFITS OF DISTRIBUTED BUILDS:
--------------------------------
- Horizontal scalability
- Platform diversity (Windows, Linux, Mac)
- Workload distribution
- Isolated build environments
- Resource optimization
- Parallel execution
- Reduced master load

AGENT TYPES:
------------
- Permanent agents: Always available
- Cloud agents: Provisioned on demand
- Docker agents: Container-based
- Kubernetes agents: Pod-based

EXERCISE:
---------
1. Draw architecture diagram showing:
   - Jenkins master
   - Multiple agents (different platforms)
   - Communication channels
   - Build distribution

2. Document use cases for distributed builds:
   - Multi-platform builds
   - Load distribution
   - Specialized environments
   - Scalability requirements

VALIDATION:
-----------
- Architecture understood
- Benefits documented
- Use cases identified
- Diagram created

PRACTICE SCENARIO:
------------------
Design a distributed Jenkins architecture for a company building applications
for Windows, Linux, and Mac. Include agent specifications and distribution
strategy.

================================================================================
                    EXERCISE 2: CONFIGURE PERMANENT AGENT (WINDOWS)
================================================================================

OBJECTIVE: Set up a permanent Windows agent

STEPS:
------
1. Prepare Agent Machine:
   - Windows 10/11 or Server
   - Java 11 or 17 installed
   - Network access to Jenkins master
   - Create directory: C:\Jenkins\agent

2. Create Agent in Jenkins:
   - Manage Jenkins > Manage Nodes and Clouds
   - Click "New Node"
   - Node name: windows-agent-01
   - Type: Permanent Agent
   - Click "OK"

3. Configure Agent:
   - Description: Windows build agent
   - # of executors: 2
   - Remote root directory: C:\Jenkins\agent
   - Labels: windows windows10 msbuild
   - Usage: Use this node as much as possible
   - Launch method: Launch agent by connecting it to the master
   - Availability: Keep this agent online as much as possible
   - Save

4. Launch Agent:
   - Click on agent name
   - Click "Launch"
   - Download agent.jar
   - On agent machine, run:
     java -jar agent.jar -jnlpUrl http://jenkins-master:8080/computer/windows-agent-01/slave-agent.jnlp -secret <secret-key> -workDir "C:\Jenkins\agent"

5. Install as Windows Service:
   - Download winsw.exe (Windows Service Wrapper)
   - Create jenkins-agent.xml:

<service>
  <id>jenkins-agent</id>
  <name>Jenkins Agent</name>
  <description>Jenkins Build Agent</description>
  <executable>java</executable>
  <arguments>-jar agent.jar -jnlpUrl http://jenkins-master:8080/computer/windows-agent-01/slave-agent.jnlp -secret SECRET -workDir "C:\Jenkins\agent"</arguments>
  <logmode>rotate</logmode>
</service>

   - Install service:
     winsw.exe install jenkins-agent.xml
   - Start service:
     net start jenkins-agent

6. Verify Agent:
   - In Jenkins, agent should show as online
   - Check agent log for connection success
   - Agent ready to accept builds

VALIDATION:
-----------
- Agent appears online in Jenkins
- Agent log shows successful connection
- Service starts automatically
- Agent has correct labels

PRACTICE SCENARIO:
------------------
Set up three Windows agents with different configurations: one for .NET
builds, one for Node.js, and one for general purpose. Configure appropriate
labels and tools.

================================================================================
                    EXERCISE 3: CONFIGURE PERMANENT AGENT (LINUX)
================================================================================

OBJECTIVE: Set up a permanent Linux agent

STEPS:
------
1. Prepare Linux Agent:
   - Ubuntu 20.04+ or similar
   - Install Java:
     sudo apt update
     sudo apt install openjdk-11-jre
   - Create Jenkins user:
     sudo useradd -m -d /home/jenkins jenkins
   - Create agent directory:
     sudo mkdir -p /home/jenkins/agent
     sudo chown jenkins:jenkins /home/jenkins/agent

2. Create Agent in Jenkins:
   - Manage Nodes and Clouds > New Node
   - Name: linux-agent-01
   - Type: Permanent Agent
   - Configure:
     * # of executors: 4
     * Remote root: /home/jenkins/agent
     * Labels: linux ubuntu docker maven
     * Launch method: Launch agent via SSH
     * Host: linux-agent-ip
     * Credentials: Add SSH credentials
     * Host Key Verification Strategy: Known hosts file
   - Save

3. Configure SSH Access:
   - On master, generate SSH key:
     ssh-keygen -t rsa -b 4096
   - Copy public key to agent:
     ssh-copy-id jenkins@linux-agent-ip
   - Test SSH connection:
     ssh jenkins@linux-agent-ip

4. Add SSH Credentials to Jenkins:
   - Manage Jenkins > Manage Credentials
   - Add Credentials
   - Kind: SSH Username with private key
   - Username: jenkins
   - Private Key: Enter directly (paste private key)
   - ID: linux-agent-ssh
   - Save

5. Launch Agent:
   - Go to agent page
   - Click "Launch agent"
   - Agent should connect via SSH
   - Verify agent online

6. Install Build Tools on Agent:
   - SSH to agent
   - Install required tools:
     sudo apt install maven gradle docker.io
     sudo usermod -aG docker jenkins
   - Verify installations

VALIDATION:
-----------
- Agent connects via SSH
- Agent shows online
- Build tools installed
- Can execute builds

PRACTICE SCENARIO:
------------------
Set up a Linux agent pool with different capabilities: Docker builds,
Maven builds, and Python builds. Configure labels appropriately.

================================================================================
                    EXERCISE 4: AGENT LABELS AND RESTRICTIONS
================================================================================

OBJECTIVE: Use labels to control build distribution

STEPS:
------
1. Configure Agent Labels:
   - windows-agent-01: windows msbuild dotnet
   - linux-agent-01: linux docker maven gradle
   - linux-agent-02: linux python nodejs
   - mac-agent-01: mac xcode ios

2. Create Label-Specific Jobs:
   - Job 1: Windows Build
     * Restrict where this project can run
     * Label Expression: windows && msbuild
   - Job 2: Docker Build
     * Label Expression: docker
   - Job 3: iOS Build
     * Label Expression: mac && xcode

3. Use Labels in Pipeline:

pipeline {
    agent {
        label 'linux && docker'
    }
    stages {
        stage('Build') {
            steps {
                sh 'docker build -t myapp .'
            }
        }
    }
}

4. Multiple Agents in Pipeline:

pipeline {
    agent none
    stages {
        stage('Build on Windows') {
            agent {
                label 'windows'
            }
            steps {
                bat 'msbuild project.sln'
            }
        }
        stage('Build on Linux') {
            agent {
                label 'linux'
            }
            steps {
                sh 'mvn clean package'
            }
        }
    }
}

5. Label Expressions:
   - Single label: linux
   - AND: linux && docker
   - OR: windows || linux
   - NOT: linux && !docker
   - Parentheses: (windows || linux) && docker

6. Node Usage Strategy:
   - "Use this node as much as possible": Default
   - "Only build jobs with label expressions matching this node": Restricted

VALIDATION:
-----------
- Labels configured correctly
- Jobs run on correct agents
- Label expressions work
- Multi-agent pipelines function

PRACTICE SCENARIO:
------------------
Design a labeling strategy for a complex environment with multiple platforms,
tools, and security zones. Document label naming conventions and usage.

================================================================================
                    EXERCISE 5: CLOUD AGENTS (DOCKER)
================================================================================

OBJECTIVE: Configure dynamic Docker-based agents

STEPS:
------
1. Install Docker Plugin:
   - Manage Jenkins > Manage Plugins
   - Install "Docker plugin"
   - Restart Jenkins

2. Configure Docker Cloud:
   - Manage Jenkins > Manage Nodes and Clouds
   - Configure Clouds > Add a new cloud > Docker
   - Name: docker-cloud
   - Docker Host URI: tcp://localhost:2375
   - (Or unix:///var/run/docker.sock on Linux)
   - Test Connection
   - Enabled: Checked

3. Create Docker Agent Template:
   - Add Docker Template
   - Labels: docker-agent
   - Docker Image: jenkins/inbound-agent:latest
   - Remote File System Root: /home/jenkins/agent
   - Usage: Use this node as much as possible
   - Connect method: Connect with JNLP
   - Save

4. Test Docker Agent:
   - Create pipeline:

pipeline {
    agent {
        label 'docker-agent'
    }
    stages {
        stage('Test') {
            steps {
                sh 'echo Running in Docker container'
                sh 'hostname'
                sh 'pwd'
            }
        }
    }
}

   - Build job
   - Verify container created and destroyed

5. Custom Docker Image:
   - Create Dockerfile:

FROM jenkins/inbound-agent:latest
USER root
RUN apt-get update && apt-get install -y maven nodejs npm
USER jenkins

   - Build image:
     docker build -t jenkins-agent-custom .
   - Update template to use custom image

6. Configure Container Settings:
   - CPU limits
   - Memory limits
   - Volume mounts
   - Environment variables
   - Network settings

VALIDATION:
-----------
- Docker cloud configured
- Agents provision on demand
- Containers created and destroyed
- Custom images work

PRACTICE SCENARIO:
------------------
Create multiple Docker agent templates for different build types: Java,
Node.js, Python, and .NET. Configure resource limits and test each.

================================================================================
                    EXERCISE 6: AGENT CAPACITY MANAGEMENT
================================================================================

OBJECTIVE: Manage agent capacity and load distribution

STEPS:
------
1. Configure Executor Count:
   - For each agent, set appropriate # of executors
   - General rule: # of CPU cores
   - Adjust based on workload type
   - Monitor and tune

2. Implement Load Balancing:
   - Use "Load Statistics" plugin
   - Manage Jenkins > Load Statistics
   - View executor utilization
   - Identify bottlenecks

3. Configure Fair Queue:
   - Install "Priority Sorter Plugin"
   - Manage Jenkins > Configure System
   - Enable priority sorting
   - Set job priorities
   - Configure fair queue strategy

4. Implement Build Throttling:
   - Install "Throttle Concurrent Builds Plugin"
   - In job configuration:
     * Throttle Concurrent Builds
     * Maximum Total Concurrent Builds: 5
     * Maximum Concurrent Builds Per Node: 2
   - Prevents resource exhaustion

5. Monitor Agent Performance:
   - Install "Monitoring Plugin"
   - View agent metrics:
     * CPU usage
     * Memory usage
     * Disk space
     * Network I/O
   - Set up alerts

6. Implement Agent Pools:
   - Group agents by capability
   - Create labels for pools:
     * build-pool: General builds
     * test-pool: Test execution
     * deploy-pool: Deployments
   - Distribute load across pools

CAPACITY PLANNING:
------------------
- Monitor build queue length
- Track average build time
- Measure agent utilization
- Identify peak usage times
- Plan for growth
- Add agents proactively

VALIDATION:
-----------
- Executor counts optimized
- Load balanced across agents
- Throttling prevents overload
- Monitoring in place

PRACTICE SCENARIO:
------------------
Analyze build patterns for a week. Determine optimal agent count and
executor configuration. Create capacity plan for next 6 months.

================================================================================
                    EXERCISE 7: AGENT SECURITY
================================================================================

OBJECTIVE: Implement security for distributed builds

STEPS:
------
1. Enable Agent-Master Security:
   - Manage Jenkins > Configure Global Security
   - Agents section:
     * TCP port for inbound agents: Fixed (50000)
     * Agent protocols: JNLP4 only
     * Disable deprecated protocols
   - Save

2. Configure Agent-Master Access Control:
   - Enable "Agent → Master Access Control"
   - Whitelist specific commands agents can execute
   - Restrict file access
   - Limit network access

3. Implement Agent Authentication:
   - Use SSH keys for SSH agents
   - Use secrets for JNLP agents
   - Rotate secrets regularly
   - Store secrets securely

4. Network Segmentation:
   - Place agents in separate network zone
   - Firewall rules:
     * Allow agent → master on port 50000
     * Allow master → agent on SSH port
     * Block agent → agent communication
   - Use VPN for remote agents

5. Agent Isolation:
   - Run agents as non-privileged users
   - Use containers for isolation
   - Implement resource limits
   - Separate workspaces

6. Audit Agent Activity:
   - Enable audit logging
   - Monitor agent connections
   - Track build execution
   - Alert on suspicious activity

SECURITY BEST PRACTICES:
-------------------------
- Principle of least privilege
- Regular security updates
- Encrypted communication
- Strong authentication
- Network segmentation
- Activity monitoring
- Incident response plan

VALIDATION:
-----------
- Agent-master security enabled
- Authentication configured
- Network segmented
- Audit logging active

PRACTICE SCENARIO:
------------------
Design a security architecture for distributed builds including network
topology, authentication, authorization, and monitoring.

================================================================================
                    EXERCISE 8: AGENT MONITORING AND HEALTH
================================================================================

OBJECTIVE: Monitor agent health and performance

STEPS:
------
1. Install Monitoring Plugins:
   - Monitoring Plugin
   - Disk Usage Plugin
   - Node and Label Parameter Plugin

2. Configure Agent Monitoring:
   - Manage Jenkins > Monitoring
   - Enable monitoring for:
     * CPU usage
     * Memory usage
     * Disk space
     * Network I/O
     * Build queue
   - Set thresholds

3. Create Health Check Job:

pipeline {
    agent none
    stages {
        stage('Check All Agents') {
            steps {
                script {
                    def nodes = Jenkins.instance.nodes
                    nodes.each { node ->
                        echo "Checking ${node.name}"
                        if (node.toComputer().isOffline()) {
                            echo "WARNING: ${node.name} is offline!"
                        } else {
                            echo "${node.name} is online"
                        }
                    }
                }
            }
        }
    }
}

4. Monitor Disk Space:
   - Configure disk space thresholds
   - Alert when space low
   - Automatic cleanup policies
   - Monitor workspace sizes

5. Track Agent Availability:
   - Create dashboard showing:
     * Online/offline status
     * Executor utilization
     * Build queue per agent
     * Recent failures
   - Update in real-time

6. Implement Alerting:
   - Email alerts for offline agents
   - Slack notifications for issues
   - PagerDuty for critical failures
   - Escalation procedures

MONITORING METRICS:
-------------------
- Agent uptime
- Build success rate per agent
- Average build time per agent
- Queue time
- Resource utilization
- Error rates
- Connection failures

VALIDATION:
-----------
- Monitoring configured
- Health checks running
- Alerts functional
- Dashboard created

PRACTICE SCENARIO:
------------------
Set up comprehensive monitoring for a distributed Jenkins environment.
Create dashboards, configure alerts, and document response procedures.

================================================================================
                    EXERCISE 9: TROUBLESHOOTING AGENTS
================================================================================

OBJECTIVE: Diagnose and fix common agent issues

COMMON ISSUES AND SOLUTIONS:
----------------------------

ISSUE 1: Agent Won't Connect
-----------------------------
Symptoms: Agent shows offline, connection fails
Diagnosis:
- Check network connectivity: ping jenkins-master
- Verify firewall rules
- Check agent logs
- Verify credentials
- Test SSH connection manually

Solutions:
- Fix network issues
- Update firewall rules
- Regenerate agent secret
- Fix SSH keys
- Restart agent service

ISSUE 2: Agent Disconnects Frequently
--------------------------------------
Symptoms: Agent connects then disconnects
Diagnosis:
- Check agent logs for errors
- Monitor network stability
- Check resource usage
- Review Jenkins master logs

Solutions:
- Increase connection timeout
- Fix network issues
- Add more resources
- Update Jenkins/agent
- Check for memory leaks

ISSUE 3: Builds Fail on Specific Agent
---------------------------------------
Symptoms: Builds succeed on some agents, fail on others
Diagnosis:
- Compare agent configurations
- Check installed tools
- Review environment variables
- Check file permissions
- Compare build logs

Solutions:
- Install missing tools
- Fix environment configuration
- Correct permissions
- Update agent configuration
- Standardize agent setup

ISSUE 4: Agent Performance Issues
----------------------------------
Symptoms: Builds slow on certain agents
Diagnosis:
- Monitor CPU/memory usage
- Check disk I/O
- Review concurrent builds
- Check network latency

Solutions:
- Add more resources
- Reduce executor count
- Optimize builds
- Fix disk issues
- Upgrade hardware

ISSUE 5: Agent Security Errors
-------------------------------
Symptoms: Permission denied, authentication failures
Diagnosis:
- Check agent-master security settings
- Review credentials
- Check file permissions
- Review security logs

Solutions:
- Update credentials
- Fix permissions
- Configure security correctly
- Update agent software

TROUBLESHOOTING CHECKLIST:
--------------------------
[ ] Check agent status in Jenkins UI
[ ] Review agent logs
[ ] Test network connectivity
[ ] Verify credentials
[ ] Check resource usage
[ ] Review Jenkins master logs
[ ] Test manually on agent
[ ] Compare with working agent
[ ] Check recent changes
[ ] Consult documentation

VALIDATION:
-----------
- Can diagnose agent issues
- Know troubleshooting steps
- Can resolve common problems
- Documentation created

PRACTICE SCENARIO:
------------------
Create a troubleshooting guide for your Jenkins environment. Include
common issues, diagnostic steps, solutions, and escalation procedures.

================================================================================
                    EXERCISE 10: OPTIMIZE DISTRIBUTED BUILDS
================================================================================

OBJECTIVE: Optimize performance of distributed builds

OPTIMIZATION STRATEGIES:
------------------------

1. WORKLOAD DISTRIBUTION:
   - Balance builds across agents
   - Use labels effectively
   - Implement fair queue
   - Avoid agent overload

2. AGENT CONFIGURATION:
   - Optimal executor count
   - Appropriate resource allocation
   - Fast disk I/O
   - Network optimization

3. BUILD OPTIMIZATION:
   - Parallel stages
   - Dependency caching
   - Incremental builds
   - Artifact reuse

4. NETWORK OPTIMIZATION:
   - Minimize data transfer
   - Use local artifact repositories
   - Compress artifacts
   - Optimize SCM checkouts

5. RESOURCE MANAGEMENT:
   - Right-size agents
   - Use cloud agents for bursts
   - Implement auto-scaling
   - Clean up workspaces

IMPLEMENTATION PIPELINE:

pipeline {
    agent none
    
    stages {
        stage('Parallel Builds') {
            parallel {
                stage('Build on Windows') {
                    agent { label 'windows' }
                    steps {
                        bat 'build.bat'
                    }
                }
                stage('Build on Linux') {
                    agent { label 'linux' }
                    steps {
                        sh './build.sh'
                    }
                }
                stage('Build on Mac') {
                    agent { label 'mac' }
                    steps {
                        sh './build.sh'
                    }
                }
            }
        }
        
        stage('Test') {
            agent { label 'test-pool' }
            steps {
                sh 'run-tests.sh'
            }
        }
    }
}

PERFORMANCE METRICS:
--------------------
- Total build time
- Queue time
- Agent utilization
- Network transfer time
- Artifact size
- Workspace size

VALIDATION:
-----------
- Optimizations implemented
- Performance improved
- Metrics tracked
- Documentation updated

PRACTICE SCENARIO:
------------------
Analyze a slow distributed build. Identify bottlenecks, implement
optimizations, and measure improvements. Document the process.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Understand master-agent architecture
[ ] Configure permanent Windows agents
[ ] Configure permanent Linux agents
[ ] Use labels and restrictions effectively
[ ] Set up cloud-based Docker agents
[ ] Manage agent capacity and load
[ ] Implement agent security
[ ] Monitor agent health
[ ] Troubleshoot agent issues
[ ] Optimize distributed builds

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- Distributed Builds: https://www.jenkins.io/doc/book/scaling/
- Managing Nodes: https://www.jenkins.io/doc/book/managing/nodes/
- Docker Agents: https://www.jenkins.io/doc/book/pipeline/docker/

Plugins:
- Docker Plugin: https://plugins.jenkins.io/docker-plugin/
- Kubernetes Plugin: https://plugins.jenkins.io/kubernetes/
- SSH Slaves Plugin: https://plugins.jenkins.io/ssh-slaves/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
11-Docker-Integration/README.txt

This will cover integrating Docker with Jenkins for containerized builds
and deployments.

================================================================================
