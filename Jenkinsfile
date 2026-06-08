pipeline {
    agent any

    options {
        timeout(time: 1, unit: 'HOURS')
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    parameters {
        string(name: 'GRADLE_BUILD_ARGS', defaultValue: 'build', description: 'Gradle build arguments')
        string(name: 'SONARQUBE_HOST', defaultValue: 'https://sonarqube.example.com', description: 'SonarQube server URL')
        string(name: 'NEXUS_URL', defaultValue: 'https://nexus.example.com', description: 'Nexus repository URL')
        string(name: 'ANSIBLE_PLAYBOOK', defaultValue: 'deploy.yml', description: 'Ansible playbook file')
        string(name: 'ANSIBLE_INVENTORY', defaultValue: 'inventory/hosts.ini', description: 'Ansible inventory file')
    }

    environment {
        // Application settings
        APP_NAME = 'gradle-app'
        APP_VERSION = "${BUILD_NUMBER}"
        
        // Gradle settings
        GRADLE_USER_HOME = "${WORKSPACE}/.gradle"
        
        // Nexus settings
        NEXUS_REPO = 'releases'
        NEXUS_GROUP_ID = 'com.example'
        NEXUS_ARTIFACT_ID = 'gradle-app'
        
        // Credentials
        SONARQUBE_TOKEN = credentials('sonarqube-token')
        NEXUS_CREDENTIALS = credentials('nexus-credentials')
        ANSIBLE_VAULT_PASSWORD = credentials('ansible-vault-password')
        EMAIL_RECIPIENTS = 'devops-team@example.com'
    }

    stages {
        stage('Git Checkout') {
            steps {
                echo "=============== Stage 1: Git Checkout ==============="
                script {
                    try {
                        checkout scm
                        
                        // Get Git commit information
                        env.GIT_COMMIT_SHORT = sh(
                            script: "git rev-parse --short HEAD",
                            returnStdout: true
                        ).trim()
                        
                        env.GIT_COMMIT_MSG = sh(
                            script: "git log -1 --pretty=%B",
                            returnStdout: true
                        ).trim()
                        
                        env.GIT_AUTHOR = sh(
                            script: "git log -1 --pretty=%an",
                            returnStdout: true
                        ).trim()
                        
                        echo "✓ Git Checkout Successful"
                        echo "  Commit: ${GIT_COMMIT_SHORT}"
                        echo "  Author: ${GIT_AUTHOR}"
                        echo "  Message: ${GIT_COMMIT_MSG}"
                    } catch (Exception e) {
                        echo "✗ Git Checkout Failed"
                        error("Git checkout failed: ${e.message}")
                    }
                }
            }
        }

        stage('Gradle Build') {
            steps {
                echo "=============== Stage 2: Gradle Build ==============="
                script {
                    try {
                        sh '''
                            echo "Starting Gradle build..."
                            chmod +x gradlew
                            
                            ./gradlew ${GRADLE_BUILD_ARGS} \
                                -x test \
                                --info \
                                --stacktrace \
                                --build-cache
                            
                            echo "✓ Gradle Build Successful"
                            
                            # Display build artifacts
                            echo ""
                            echo "Build Artifacts:"
                            find build/libs -name "*.jar" -o -name "*.war" 2>/dev/null || true
                        '''
                    } catch (Exception e) {
                        echo "✗ Gradle Build Failed"
                        error("Build failed: ${e.message}")
                    }
                }
            }
        }

        stage('SonarQube Scan') {
            steps {
                echo "=============== Stage 3: SonarQube Scan ==============="
                script {
                    try {
                        sh '''
                            echo "Running SonarQube analysis..."
                            
                            # Run unit tests first to generate coverage
                            ./gradlew test jacocoTestReport --info || true
                            
                            # Run SonarQube scan
                            ./gradlew sonarqube \
                                -Dsonar.projectKey=${APP_NAME} \
                                -Dsonar.projectName=${APP_NAME} \
                                -Dsonar.projectVersion=${APP_VERSION} \
                                -Dsonar.host.url=${SONARQUBE_HOST} \
                                -Dsonar.login=${SONARQUBE_TOKEN} \
                                -Dsonar.java.binaries=build/classes \
                                -Dsonar.sources=src/main \
                                -Dsonar.tests=src/test \
                                -Dsonar.java.coverage.reportPaths=build/reports/jacoco/test/jacocoTestReport.xml \
                                --info
                            
                            echo "✓ SonarQube Scan Completed"
                            echo "  Dashboard: ${SONARQUBE_HOST}/dashboard?id=${APP_NAME}"
                        '''
                    } catch (Exception e) {
                        echo "⚠ SonarQube Scan Warning: ${e.message}"
                        // Continue execution even if SonarQube fails
                    }
                }
            }
        }

        stage('Nexus Upload') {
            steps {
                echo "=============== Stage 4: Nexus Upload ==============="
                script {
                    try {
                        sh '''
                            echo "Uploading artifacts to Nexus..."
                            
                            # Publish to Nexus using Gradle
                            ./gradlew publish \
                                -Dnexus.url=${NEXUS_URL} \
                                -Dnexus.username=${NEXUS_CREDENTIALS_USR} \
                                -Dnexus.password=${NEXUS_CREDENTIALS_PSW} \
                                --info
                            
                            echo "✓ Nexus Upload Successful"
                            echo "  Repository: ${NEXUS_URL}/repository/${NEXUS_REPO}/${NEXUS_GROUP_ID}/${NEXUS_ARTIFACT_ID}/${APP_VERSION}"
                        '''
                    } catch (Exception e) {
                        echo "✗ Nexus Upload Failed"
                        error("Nexus upload failed: ${e.message}")
                    }
                }
            }
        }

        stage('Run Ansible Playbook') {
            steps {
                echo "=============== Stage 5: Run Ansible Playbook ==============="
                script {
                    try {
                        sh '''
                            echo "Running Ansible playbook..."
                            
                            # Check if Ansible is installed
                            if ! command -v ansible-playbook &> /dev/null; then
                                echo "Installing Ansible..."
                                pip install ansible
                            fi
                            
                            # Set Ansible vault password from Jenkins credentials
                            export ANSIBLE_VAULT_PASSWORD_FILE="/tmp/.vault_pass"
                            echo "${ANSIBLE_VAULT_PASSWORD}" > ${ANSIBLE_VAULT_PASSWORD_FILE}
                            chmod 600 ${ANSIBLE_VAULT_PASSWORD_FILE}
                            
                            # Run the playbook
                            ansible-playbook \
                                -i ${ANSIBLE_INVENTORY} \
                                ${ANSIBLE_PLAYBOOK} \
                                -e "app_name=${APP_NAME}" \
                                -e "app_version=${APP_VERSION}" \
                                -e "git_commit=${GIT_COMMIT_SHORT}" \
                                -v
                            
                            # Clean up vault password file
                            rm -f ${ANSIBLE_VAULT_PASSWORD_FILE}
                            
                            echo "✓ Ansible Playbook Executed Successfully"
                        '''
                    } catch (Exception e) {
                        echo "✗ Ansible Playbook Execution Failed"
                        error("Ansible playbook failed: ${e.message}")
                    }
                }
            }
        }
    }

    post {
        always {
            echo "=============== Cleanup ==============="
            script {
                sh '''
                    # Remove sensitive files
                    rm -f /tmp/.vault_pass
                    
                    # Clean up gradle cache if needed
                    # ./gradlew clean
                    
                    echo "Cleanup completed"
                '''
            }
        }

        success {
            echo "=============== Pipeline Successful ==============="
            script {
                emailext(
                    subject: "✅ Jenkins Pipeline Success: ${JOB_NAME} - Build #${BUILD_NUMBER}",
                    body: '''<html><head><style>body{font-family:Arial;background-color:#f5f5f5}.container{background-color:white;padding:20px;border-radius:5px}.header{background-color:#4CAF50;color:white;padding:15px;border-radius:5px}.section{margin:15px 0;padding:10px;background-color:#f9f9f9;border-left:4px solid #4CAF50}.label{font-weight:bold;color:#333}.value{color:#666}table{width:100%;border-collapse:collapse;margin:10px 0}th,td{border:1px solid #ddd;padding:10px;text-align:left}th{background-color:#f5f5f5}</style></head><body><div class="container"><div class="header"><h2>✅ Pipeline Execution Successful</h2></div><div class="section"><h3>Build Details</h3><table><tr><th>Property</th><th>Value</th></tr><tr><td><span class="label">Job Name</span></td><td>${JOB_NAME}</td></tr><tr><td><span class="label">Build Number</span></td><td>${BUILD_NUMBER}</td></tr><tr><td><span class="label">Status</span></td><td style="color:#4CAF50;font-weight:bold">SUCCESS</td></tr><tr><td><span class="label">Duration</span></td><td>${BUILD_DURATION}</td></tr></table></div><div class="section"><h3>Stages Executed</h3><ul><li>✓ Git Checkout</li><li>✓ Gradle Build</li><li>✓ SonarQube Scan</li><li>✓ Nexus Upload</li><li>✓ Run Ansible Playbook</li></ul></div><div class="section"><h3>Links</h3><ul><li><a href="${BUILD_URL}">View Full Build Details</a></li><li><a href="${BUILD_URL}console">View Console Output</a></li></ul></div></div></body></html>''',
                    mimeType: 'text/html',
                    to: "${EMAIL_RECIPIENTS}",
                    recipientProviders: [
                        developers(),
                        requestor()
                    ]
                )
            }
        }

        failure {
            echo "=============== Pipeline Failed - Sending Error Notification ==============="
            script {
                emailext(
                    subject: "❌ Jenkins Pipeline Failed: ${JOB_NAME} - Build #${BUILD_NUMBER}",
                    body: '''<html><head><style>body{font-family:Arial;background-color:#f5f5f5}.container{background-color:white;padding:20px;border-radius:5px}.header{background-color:#f44336;color:white;padding:15px;border-radius:5px}.section{margin:15px 0;padding:10px;background-color:#fff3cd;border-left:4px solid #f44336}.error-section{background-color:#ffebee}.label{font-weight:bold;color:#333}.value{color:#666}.link{color:#1976d2;text-decoration:none}.action-items{background-color:#e3f2fd;padding:15px;border-radius:5px;border-left:4px solid #2196F3}table{width:100%;border-collapse:collapse;margin:10px 0}th,td{border:1px solid #ddd;padding:10px;text-align:left}th{background-color:#f5f5f5}</style></head><body><div class="container"><div class="header"><h2>❌ Pipeline Execution Failed</h2></div><div class="section"><h3>Build Details</h3><table><tr><th>Property</th><th>Value</th></tr><tr><td><span class="label">Job Name</span></td><td>${JOB_NAME}</td></tr><tr><td><span class="label">Build Number</span></td><td>${BUILD_NUMBER}</td></tr><tr><td><span class="label">Status</span></td><td style="color:#f44336;font-weight:bold">FAILED</td></tr><tr><td><span class="label">Duration</span></td><td>${BUILD_DURATION}</td></tr></table></div><div class="action-items"><h3>🔧 Troubleshooting Steps</h3><ol><li><strong>Review Console Output:</strong> Check detailed error messages in the build logs</li><li><strong>Check Failed Stage:</strong> Identify which stage caused the failure</li><li><strong>Verify Credentials:</strong> Ensure all credentials are properly configured</li><li><strong>Review Code Changes:</strong> Check recent commits for breaking changes</li><li><strong>Fix Issues:</strong> Address the root cause of the failure</li><li><strong>Rebuild:</strong> Trigger a new build once issues are resolved</li></ol></div><div class="section"><h3>Quick Links</h3><ul><li><a class="link" href="${BUILD_URL}console">View Console Output</a></li><li><a class="link" href="${BUILD_URL}">View Full Build Details</a></li><li><a class="link" href="${BUILD_URL}changes">View Changes</a></li></ul></div></div></body></html>''',
                    mimeType: 'text/html',
                    to: "${EMAIL_RECIPIENTS}",
                    recipientProviders: [
                        developers(),
                        requestor()
                    ]
                )
            }
        }

        cleanup {
            deleteDir()
        }
    }
}
