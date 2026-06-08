# Jenkins Pipeline for Gradle Application with Ansible Deployment

A comprehensive CI/CD pipeline for building, testing, scanning, and deploying Gradle-based Java applications using Ansible.

## 📋 Pipeline Stages

### 1. **Git Checkout**
- Clones the repository
- Captures Git commit information (hash, author, message)
- Validates repository access

### 2. **Gradle Build**
- Compiles Java source code
- Resolves dependencies
- Runs Gradle tasks
- Caches build artifacts

### 3. **SonarQube Scan**
- Executes unit tests with JaCoCo coverage
- Performs static code analysis
- Generates code quality metrics
- Integrates coverage reports

### 4. **Nexus Upload**
- Publishes build artifacts (JAR/WAR)
- Uploads to Nexus repository
- Maintains artifact versioning
- Enables artifact retrieval

### 5. **Run Ansible Playbook**
- Executes deployment playbook
- Configures target servers
- Deploys application artifacts
- Performs health checks
- Validates deployment success

### 6. **Email Notification on Failure**
- Sends detailed error notifications
- Includes troubleshooting steps
- Provides quick links to logs
- Alerts DevOps team

## 🔧 Prerequisites

### Jenkins Requirements
- Jenkins 2.350+
- Plugins: Pipeline, Git, Email Extension, JaCoCo, SonarQube Scanner

### System Requirements
- Java 11 or higher
- Gradle 7.x or higher
- Ansible 2.9 or higher
- curl/wget for artifact downloads

### External Services
- SonarQube server
- Nexus repository manager
- Ansible control node
- Target deployment servers

## 🔐 Credentials Required

Create these Jenkins credentials:

| Credential ID | Type | Description |
|---|---|---|
| `sonarqube-token` | Secret text | SonarQube authentication token |
| `nexus-credentials` | Username/Password | Nexus repository credentials |
| `ansible-vault-password` | Secret text | Ansible vault password for encrypted variables |

## 📝 Configuration

### Update Jenkinsfile Variables

```groovy
environment {
    APP_NAME = 'gradle-app'
    SONARQUBE_HOST = 'https://sonarqube.example.com'
    NEXUS_URL = 'https://nexus.example.com'
    ANSIBLE_PLAYBOOK = 'deploy.yml'
    ANSIBLE_INVENTORY = 'inventory/hosts.ini'
    EMAIL_RECIPIENTS = 'devops-team@example.com'
}
```

### Update Ansible Inventory

Edit `inventory/hosts.ini`:

```ini
[app_servers]
app01.example.com
app02.example.com

[app_servers:vars]
ansible_user=deploy
java_home=/usr/lib/jvm/java-11
```

## 🚀 Usage

### Trigger Pipeline

#### Option 1: Manual Trigger
```bash
curl -X POST https://jenkins.example.com/job/gradle-app/build \
  -H "Authorization: Bearer YOUR_API_TOKEN"
```

#### Option 2: Git Webhook
Configure webhook in Git repository to auto-trigger on push

#### Option 3: Jenkins UI
Click "Build Now" button in Jenkins job

## 📊 Build Reports

- **Test Reports**: JUnit test results
- **Code Coverage**: JaCoCo coverage analysis
- **SonarQube Dashboard**: Code quality metrics
- **Nexus Repository**: Published artifacts
- **Deployment Logs**: Ansible execution details

## 🔒 Security Features

✅ Credentials stored securely in Jenkins vault
✅ Ansible vault support for encrypted inventory
✅ No hardcoded secrets in pipeline
✅ HTTPS communication
✅ Audit logging for all deployments

## 🐛 Troubleshooting

### Build Failures

1. **Gradle Build Failed**
   - Check Java version compatibility
   - Verify dependency repositories are accessible
   - Review build logs for specific errors

2. **SonarQube Scan Failed**
   - Verify SonarQube server is running
   - Check authentication token validity
   - Ensure project exists in SonarQube

3. **Nexus Upload Failed**
   - Verify Nexus credentials
   - Check repository permissions
   - Ensure artifact path is correct

4. **Ansible Deployment Failed**
   - Verify target host accessibility
   - Check Ansible inventory configuration
   - Validate SSH keys and credentials
   - Review ansible-playbook output logs

### Email Notifications Not Sent

- Verify Jenkins email configuration
- Check SMTP server connectivity
- Validate recipient email addresses
- Review Jenkins logs for errors

## 📚 File Structure

```
.
├── Jenkinsfile                 # Jenkins pipeline definition
├── deploy.yml                  # Ansible deployment playbook
├── inventory/
│   └── hosts.ini              # Ansible inventory
├── build.gradle               # Gradle build configuration
├── gradle.properties          # Gradle properties
├── README.md                  # This file
└── SETUP.md                   # Setup instructions
```

---

**Version**: 1.0.0  
**Last Updated**: 2024  
**Maintainer**: DevOps Team
