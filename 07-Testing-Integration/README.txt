================================================================================
                        07 - TESTING INTEGRATION
================================================================================

OVERVIEW:
---------
This module covers integrating various testing frameworks and tools with Jenkins.
Learn to automate unit tests, integration tests, code coverage, and test reporting
for comprehensive quality assurance in your CI/CD pipeline.

LEARNING OBJECTIVES:
--------------------
- Integrate JUnit for Java testing
- Configure test result publishing
- Implement code coverage reporting
- Integrate Selenium for UI testing
- Set up API testing with REST Assured
- Configure test failure handling
- Implement test parallelization
- Generate test trend reports

PREREQUISITES:
--------------
- Completed Module 06: Build Tools Integration
- Understanding of testing concepts
- Familiarity with at least one testing framework

================================================================================
                    EXERCISE 1: JUNIT INTEGRATION
================================================================================

OBJECTIVE: Integrate JUnit tests with Jenkins

STEPS:
------
1. Create Sample Java Project with Tests:
   - Create directory: C:\Jenkins\junit-project
   - Create pom.xml with JUnit dependency:

<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>junit-demo</artifactId>
    <version>1.0-SNAPSHOT</version>
    
    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
    </properties>
    
    <dependencies>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.13.2</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>

2. Create Test Class:
   - Create: src/test/java/com/example/CalculatorTest.java

package com.example;
import org.junit.Test;
import static org.junit.Assert.*;

public class CalculatorTest {
    @Test
    public void testAddition() {
        assertEquals(4, 2 + 2);
    }
    
    @Test
    public void testSubtraction() {
        assertEquals(0, 2 - 2);
    }
}

3. Create Jenkins Pipeline:

pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git url: 'file:///C:/Jenkins/junit-project'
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
    }
    
    post {
        always {
            junit '**/target/surefire-reports/*.xml'
        }
    }
}

4. Build and View Results:
   - Create pipeline: "JUnit-Integration"
   - Save and build
   - Click on build number
   - Click "Test Result"
   - View test summary and details

VALIDATION:
-----------
- Tests execute successfully
- Test results published
- Test trend graph appears
- Can view individual test details

PRACTICE SCENARIO:
------------------
Create a comprehensive test suite with 20+ tests including passing and
failing tests. Configure Jenkins to track test trends over time.

================================================================================
                    EXERCISE 2: CODE COVERAGE WITH JACOCO
================================================================================

OBJECTIVE: Implement code coverage reporting

STEPS:
------
1. Add JaCoCo to pom.xml:

<build>
    <plugins>
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <version>0.8.10</version>
            <executions>
                <execution>
                    <goals>
                        <goal>prepare-agent</goal>
                    </goals>
                </execution>
                <execution>
                    <id>report</id>
                    <phase>test</phase>
                    <goals>
                        <goal>report</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>

2. Install JaCoCo Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "JaCoCo plugin"
   - Install and restart

3. Create Pipeline with Coverage:

pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    stages {
        stage('Build and Test') {
            steps {
                bat 'mvn clean test'
            }
        }
    }
    
    post {
        always {
            junit '**/target/surefire-reports/*.xml'
            jacoco(
                execPattern: '**/target/jacoco.exec',
                classPattern: '**/target/classes',
                sourcePattern: '**/src/main/java'
            )
        }
    }
}

4. View Coverage Report:
   - Build pipeline
   - Click on build
   - Click "Coverage Report"
   - View line, branch, and method coverage
   - Drill down to class level

5. Set Coverage Thresholds:

jacoco(
    execPattern: '**/target/jacoco.exec',
    classPattern: '**/target/classes',
    sourcePattern: '**/src/main/java',
    minimumLineCoverage: '80',
    minimumBranchCoverage: '70',
    maximumLineCoverage: '90',
    changeBuildStatus: true
)

VALIDATION:
-----------
- Coverage reports generated
- Coverage metrics displayed
- Thresholds enforced
- Build fails if coverage too low

PRACTICE SCENARIO:
------------------
Set up coverage requirements for a project: 80% line coverage, 70% branch
coverage. Configure Jenkins to fail builds that don't meet requirements.

================================================================================
                    EXERCISE 3: INTEGRATION TESTING
================================================================================

OBJECTIVE: Implement integration tests in pipeline

STEPS:
------
1. Create Integration Test Structure:
   - Create: src/test/java/com/example/integration/
   - Separate unit tests from integration tests

2. Configure Maven for Integration Tests:

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-failsafe-plugin</artifactId>
            <version>3.0.0</version>
            <executions>
                <execution>
                    <goals>
                        <goal>integration-test</goal>
                        <goal>verify</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>

3. Create Integration Test Pipeline:

pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    stages {
        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }
        
        stage('Unit Tests') {
            steps {
                bat 'mvn test'
            }
        }
        
        stage('Package') {
            steps {
                bat 'mvn package -DskipTests'
            }
        }
        
        stage('Integration Tests') {
            steps {
                bat 'mvn verify -DskipUnitTests'
            }
        }
    }
    
    post {
        always {
            junit '**/target/surefire-reports/*.xml'
            junit '**/target/failsafe-reports/*.xml'
        }
    }
}

4. Separate Test Execution:
   - Unit tests run quickly
   - Integration tests run after packaging
   - Both results published separately

VALIDATION:
-----------
- Unit and integration tests separate
- Both test types execute
- Results published independently
- Can distinguish test types in reports

PRACTICE SCENARIO:
------------------
Create a microservice with unit tests for business logic and integration
tests for API endpoints. Configure Jenkins to run both test suites.

================================================================================
                    EXERCISE 4: SELENIUM UI TESTING
================================================================================

OBJECTIVE: Integrate Selenium tests for UI automation

STEPS:
------
1. Add Selenium Dependencies:

<dependencies>
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>4.15.0</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>4.13.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>

2. Create Selenium Test:

package com.example;
import org.junit.Test;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;

public class UITest {
    @Test
    public void testHomePage() {
        ChromeOptions options = new ChromeOptions();
        options.addArguments("--headless");
        WebDriver driver = new ChromeDriver(options);
        
        driver.get("http://localhost:8080");
        String title = driver.getTitle();
        driver.quit();
        
        assertTrue(title.contains("Home"));
    }
}

3. Configure ChromeDriver:
   - Download ChromeDriver
   - Place in: C:\Jenkins\drivers\chromedriver.exe
   - Set system property in pipeline

4. Create Selenium Pipeline:

pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    environment {
        CHROME_DRIVER = 'C:\\Jenkins\\drivers\\chromedriver.exe'
    }
    
    stages {
        stage('Start Application') {
            steps {
                bat 'start /B java -jar target/app.jar'
                bat 'timeout /t 10 /nobreak'
            }
        }
        
        stage('UI Tests') {
            steps {
                bat "mvn test -Dwebdriver.chrome.driver=${CHROME_DRIVER}"
            }
        }
    }
    
    post {
        always {
            bat 'taskkill /F /IM java.exe || exit 0'
            junit '**/target/surefire-reports/*.xml'
        }
    }
}

VALIDATION:
-----------
- Selenium tests execute
- Headless browser works
- Application starts/stops correctly
- Test results published

PRACTICE SCENARIO:
------------------
Create a complete UI test suite testing login, navigation, forms, and
workflows. Configure Jenkins to run tests against deployed application.

================================================================================
                    EXERCISE 5: API TESTING WITH REST ASSURED
================================================================================

OBJECTIVE: Implement API testing in pipeline

STEPS:
------
1. Add REST Assured Dependency:

<dependency>
    <groupId>io.rest-assured</groupId>
    <artifactId>rest-assured</artifactId>
    <version>5.3.2</version>
    <scope>test</scope>
</dependency>

2. Create API Test:

package com.example;
import org.junit.Test;
import static io.restassured.RestAssured.*;
import static org.hamcrest.Matchers.*;

public class APITest {
    @Test
    public void testGetEndpoint() {
        given()
            .baseUri("http://localhost:8080")
        .when()
            .get("/api/users")
        .then()
            .statusCode(200)
            .body("size()", greaterThan(0));
    }
    
    @Test
    public void testPostEndpoint() {
        given()
            .baseUri("http://localhost:8080")
            .contentType("application/json")
            .body("{\"name\":\"Test User\"}")
        .when()
            .post("/api/users")
        .then()
            .statusCode(201);
    }
}

3. Create API Testing Pipeline:

pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    stages {
        stage('Build API') {
            steps {
                bat 'mvn clean package -DskipTests'
            }
        }
        
        stage('Start API Server') {
            steps {
                bat 'start /B java -jar target/api.jar'
                bat 'timeout /t 15 /nobreak'
            }
        }
        
        stage('API Tests') {
            steps {
                bat 'mvn test -Dtest=APITest'
            }
        }
    }
    
    post {
        always {
            bat 'taskkill /F /IM java.exe || exit 0'
            junit '**/target/surefire-reports/*.xml'
        }
    }
}

VALIDATION:
-----------
- API tests execute successfully
- Server starts and stops correctly
- All endpoints tested
- Results published

PRACTICE SCENARIO:
------------------
Create comprehensive API test suite covering CRUD operations, error
handling, authentication, and edge cases. Integrate with Jenkins.

================================================================================
                    EXERCISE 6: TEST FAILURE HANDLING
================================================================================

OBJECTIVE: Handle test failures appropriately

PIPELINE SCRIPT:
----------------
pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    stages {
        stage('Test') {
            steps {
                script {
                    try {
                        bat 'mvn test'
                    } catch (Exception e) {
                        currentBuild.result = 'UNSTABLE'
                        echo "Tests failed but continuing pipeline"
                    }
                }
            }
        }
        
        stage('Analyze Failures') {
            when {
                expression { currentBuild.result == 'UNSTABLE' }
            }
            steps {
                echo 'Analyzing test failures...'
                bat 'type target\\surefire-reports\\*.txt'
            }
        }
        
        stage('Deploy') {
            when {
                expression { currentBuild.result != 'UNSTABLE' }
            }
            steps {
                echo 'Deploying application...'
            }
        }
    }
    
    post {
        unstable {
            emailext(
                subject: "Unstable: ${env.JOB_NAME} - ${env.BUILD_NUMBER}",
                body: "Tests failed. Check ${env.BUILD_URL}",
                to: "team@example.com"
            )
        }
        failure {
            emailext(
                subject: "Failed: ${env.JOB_NAME} - ${env.BUILD_NUMBER}",
                body: "Build failed. Check ${env.BUILD_URL}",
                to: "team@example.com"
            )
        }
    }
}

FAILURE HANDLING STRATEGIES:
-----------------------------
- Mark build as UNSTABLE for test failures
- Continue pipeline for non-critical failures
- Stop pipeline for critical failures
- Send notifications on failures
- Collect failure diagnostics
- Retry flaky tests

VALIDATION:
-----------
- Test failures handled correctly
- Build marked appropriately
- Notifications sent
- Pipeline behavior correct

PRACTICE SCENARIO:
------------------
Implement a strategy where unit test failures mark build as unstable but
continue, while integration test failures stop the pipeline immediately.

================================================================================
                    EXERCISE 7: PARALLEL TEST EXECUTION
================================================================================

OBJECTIVE: Execute tests in parallel for faster feedback

PIPELINE SCRIPT:
----------------
pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    stages {
        stage('Build') {
            steps {
                bat 'mvn clean compile test-compile'
            }
        }
        
        stage('Parallel Tests') {
            parallel {
                stage('Unit Tests - Module A') {
                    steps {
                        bat 'mvn test -Dtest=com.example.moduleA.*Test'
                    }
                }
                
                stage('Unit Tests - Module B') {
                    steps {
                        bat 'mvn test -Dtest=com.example.moduleB.*Test'
                    }
                }
                
                stage('Integration Tests') {
                    steps {
                        bat 'mvn verify -DskipUnitTests'
                    }
                }
                
                stage('UI Tests') {
                    steps {
                        bat 'mvn test -Dtest=*UITest'
                    }
                }
            }
        }
    }
    
    post {
        always {
            junit '**/target/surefire-reports/*.xml'
            junit '**/target/failsafe-reports/*.xml'
        }
    }
}

PARALLEL TESTING BENEFITS:
---------------------------
- Faster test execution
- Earlier feedback
- Better resource utilization
- Reduced build time
- Improved developer productivity

VALIDATION:
-----------
- Tests execute in parallel
- Total time reduced
- All results collected
- No test conflicts

PRACTICE SCENARIO:
------------------
Configure a large test suite to run in parallel across multiple test
categories. Measure time improvement compared to sequential execution.

================================================================================
                    EXERCISE 8: TEST TREND REPORTING
================================================================================

OBJECTIVE: Generate and track test trends over time

STEPS:
------
1. Install Test Results Analyzer Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "Test Results Analyzer"
   - Install and restart

2. Configure Test Publishing:

pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    stages {
        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }
    }
    
    post {
        always {
            junit testResults: '**/target/surefire-reports/*.xml',
                  allowEmptyResults: false,
                  healthScaleFactor: 1.0
        }
    }
}

3. View Test Trends:
   - Build job multiple times
   - On job page, view "Test Result Trend" graph
   - Click "Test Result" for detailed history
   - Analyze trends over time

4. Create Test Report Dashboard:
   - Install "Dashboard View" plugin
   - Create new view: "Test Dashboard"
   - Add "Test Statistics Chart"
   - Add "Test Trend Chart"
   - Configure to show multiple jobs

METRICS TO TRACK:
-----------------
- Total tests
- Pass rate
- Failure rate
- Test duration
- New failures
- Fixed tests
- Flaky tests

VALIDATION:
-----------
- Trend graphs display correctly
- Historical data tracked
- Can identify patterns
- Dashboard shows all jobs

PRACTICE SCENARIO:
------------------
Set up a test dashboard tracking multiple projects. Identify trends,
flaky tests, and areas needing attention.

================================================================================
                    EXERCISE 9: PERFORMANCE TESTING
================================================================================

OBJECTIVE: Integrate performance testing with Jenkins

STEPS:
------
1. Add JMeter Maven Plugin:

<plugin>
    <groupId>com.lazerycode.jmeter</groupId>
    <artifactId>jmeter-maven-plugin</artifactId>
    <version>3.7.0</version>
    <executions>
        <execution>
            <id>performance-test</id>
            <goals>
                <goal>jmeter</goal>
            </goals>
        </execution>
    </executions>
</plugin>

2. Install Performance Plugin:
   - Manage Jenkins > Manage Plugins
   - Search: "Performance Plugin"
   - Install and restart

3. Create Performance Test Pipeline:

pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    stages {
        stage('Start Application') {
            steps {
                bat 'start /B java -jar target/app.jar'
                bat 'timeout /t 10 /nobreak'
            }
        }
        
        stage('Performance Tests') {
            steps {
                bat 'mvn jmeter:jmeter'
            }
        }
    }
    
    post {
        always {
            bat 'taskkill /F /IM java.exe || exit 0'
            perfReport sourceDataFiles: '**/target/jmeter/results/*.jtl',
                       errorFailedThreshold: 5,
                       errorUnstableThreshold: 2
        }
    }
}

4. Set Performance Thresholds:
   - Configure acceptable response times
   - Set error rate thresholds
   - Define throughput requirements
   - Mark build unstable if thresholds exceeded

VALIDATION:
-----------
- Performance tests execute
- Results published
- Thresholds enforced
- Trends tracked over time

PRACTICE SCENARIO:
------------------
Create performance tests for critical API endpoints. Set thresholds for
response time and error rate. Configure Jenkins to fail builds exceeding limits.

================================================================================
                    EXERCISE 10: COMPREHENSIVE TEST STRATEGY
================================================================================

OBJECTIVE: Implement complete testing strategy

PIPELINE SCRIPT:
----------------
pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
    }
    
    parameters {
        choice(name: 'TEST_SUITE', 
               choices: ['all', 'unit', 'integration', 'ui', 'api', 'performance'],
               description: 'Test suite to run')
    }
    
    stages {
        stage('Build') {
            steps {
                bat 'mvn clean compile test-compile'
            }
        }
        
        stage('Unit Tests') {
            when {
                expression { params.TEST_SUITE in ['all', 'unit'] }
            }
            steps {
                bat 'mvn test'
            }
        }
        
        stage('Code Coverage') {
            when {
                expression { params.TEST_SUITE in ['all', 'unit'] }
            }
            steps {
                bat 'mvn jacoco:report'
            }
        }
        
        stage('Integration Tests') {
            when {
                expression { params.TEST_SUITE in ['all', 'integration'] }
            }
            steps {
                bat 'mvn verify -DskipUnitTests'
            }
        }
        
        stage('UI Tests') {
            when {
                expression { params.TEST_SUITE in ['all', 'ui'] }
            }
            steps {
                bat 'mvn test -Dtest=*UITest'
            }
        }
        
        stage('API Tests') {
            when {
                expression { params.TEST_SUITE in ['all', 'api'] }
            }
            steps {
                bat 'mvn test -Dtest=*APITest'
            }
        }
        
        stage('Performance Tests') {
            when {
                expression { params.TEST_SUITE in ['all', 'performance'] }
            }
            steps {
                bat 'mvn jmeter:jmeter'
            }
        }
    }
    
    post {
        always {
            junit '**/target/surefire-reports/*.xml'
            junit '**/target/failsafe-reports/*.xml'
            jacoco execPattern: '**/target/jacoco.exec'
            perfReport '**/target/jmeter/results/*.jtl'
        }
        success {
            echo 'All tests passed!'
        }
        unstable {
            echo 'Some tests failed or thresholds not met'
        }
        failure {
            echo 'Build failed'
        }
    }
}

COMPREHENSIVE TESTING CHECKLIST:
---------------------------------
[ ] Unit tests for all business logic
[ ] Integration tests for component interaction
[ ] API tests for all endpoints
[ ] UI tests for critical user flows
[ ] Performance tests for key scenarios
[ ] Code coverage meets thresholds
[ ] Test results published and tracked
[ ] Failures handled appropriately
[ ] Notifications configured
[ ] Test trends monitored

VALIDATION:
-----------
- All test types integrated
- Can run selectively or all together
- Results published comprehensively
- Strategy documented

PRACTICE SCENARIO:
------------------
Implement a complete testing strategy for an enterprise application
including all test types, quality gates, and reporting. Document the
strategy and configure Jenkins accordingly.

================================================================================
                            FINAL VALIDATION CHECKLIST
================================================================================

Before moving to the next module, ensure you can:

[ ] Integrate JUnit tests with Jenkins
[ ] Implement code coverage reporting
[ ] Configure integration testing
[ ] Set up Selenium UI testing
[ ] Implement API testing
[ ] Handle test failures appropriately
[ ] Execute tests in parallel
[ ] Generate test trend reports
[ ] Integrate performance testing
[ ] Implement comprehensive test strategy

================================================================================
                            ADDITIONAL RESOURCES
================================================================================

Official Documentation:
- JUnit Plugin: https://plugins.jenkins.io/junit/
- JaCoCo Plugin: https://plugins.jenkins.io/jacoco/
- Performance Plugin: https://plugins.jenkins.io/performance/

Testing Frameworks:
- JUnit: https://junit.org/
- Selenium: https://www.selenium.dev/
- REST Assured: https://rest-assured.io/
- JMeter: https://jmeter.apache.org/

================================================================================
                            NEXT STEPS
================================================================================

Once you've completed all exercises and validations, proceed to:
08-Plugins-Management/README.txt

This will cover managing Jenkins plugins, installing essential plugins,
and configuring plugin-based functionality.

================================================================================
