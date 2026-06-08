# Jenkins Pipeline Setup Guide

Complete instructions for setting up the Jenkins pipeline for Gradle application deployment.

## Step 1: Install Required Jenkins Plugins

1. Go to **Manage Jenkins** → **Manage Plugins**
2. Install the following plugins:
   - Pipeline
   - Git
   - Email Extension
   - JaCoCo
   - SonarQube Scanner for Jenkins
   - Gradle
   - AnsiColor (optional)

```bash
jenkins-cli install-plugin pipeline git email-ext jacoco sonarqube-generic-coverage gradle
```

## Step 2: Create Jenkins Credentials

### 2.1 SonarQube Token

1. Go to **Manage Jenkins** → **Manage Credentials** → **Global credentials**
2. Click **Add Credentials**
3. Configure:
   - Kind: **Secret text**
   - Secret: `<your-sonarqube-token>`
   - ID: `sonarqube-token`

### 2.2 Nexus Credentials

1. Add Credentials
2. Configure:
   - Kind: **Username with password**
   - Username: `nexus-user`
   - Password: `nexus-password`
   - ID: `nexus-credentials`

### 2.3 Ansible Vault Password

1. Add Credentials
2. Configure:
   - Kind: **Secret text**
   - Secret: `your-ansible-vault-password`
   - ID: `ansible-vault-password`

## Step 3: Configure Jenkins Email Settings

1. Go to **Manage Jenkins** → **Configure System**
2. Find **Email Notification** section
3. Configure:
   - SMTP server: `smtp.gmail.com`
   - SMTP port: `587`
   - Username: `your-email@gmail.com`
   - Password: `your-app-password`
   - Use TLS: ✓

## Step 4: Configure SonarQube Integration

1. Go to **Manage Jenkins** → **Configure System**
2. Find **SonarQube servers** section
3. Click **Add SonarQube**
4. Configure:
   - Name: `SonarQube`
   - Server URL: `https://sonarqube.example.com`
   - Server authentication token: Select `sonarqube-token`

## Step 5: Install Ansible on Jenkins Agent

```bash
# SSH to Jenkins server
ssh jenkins-server

# Install Ansible
sudo apt-get update
sudo apt-get install -y ansible

# Or using pip
pip install ansible

# Verify installation
ansible --version
```

## Step 6: Configure Ansible SSH Keys

```bash
# Generate SSH key for Jenkins user
sudo su - jenkins
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""

# Copy public key to target servers
ssh-copy-id -i ~/.ssh/id_rsa.pub deploy@app01.example.com
ssh-copy-id -i ~/.ssh/id_rsa.pub deploy@app02.example.com

# Test connectivity
ansible -i inventory/hosts.ini all -m ping
```

## Step 7: Create Jenkins Pipeline Job

1. Go to Jenkins Dashboard
2. Click **New Item**
3. Enter job name: `gradle-app`
4. Select **Pipeline**
5. Click **OK**
6. Configure:
   - **Build Triggers**: Enable **GitHub hook trigger**
   - **Pipeline**:
     - Definition: **Pipeline script from SCM**
     - SCM: **Git**
     - Repository URL: `https://github.com/pushpa7093/devops-demo.git`
     - Branch: `*/main`
     - Script Path: `Jenkinsfile`
7. Click **Save**

## Step 8: Configure Git Webhook

1. Go to repository **Settings** → **Webhooks**
2. Click **Add webhook**
3. Configure:
   - Payload URL: `http://jenkins.example.com:8080/github-webhook/`
   - Content type: `application/json`
   - Events: `Just the push event`
   - Active: ✓

## Step 9: Test Pipeline

```bash
# Manual test build
curl -X POST http://localhost:8080/job/gradle-app/build \
  -H "Authorization: Bearer YOUR_API_TOKEN"
```

## Step 10: Verification Checklist

- [ ] All Jenkins plugins installed
- [ ] Credentials created
- [ ] Email configuration working
- [ ] SonarQube connected
- [ ] Ansible installed and configured
- [ ] SSH keys configured
- [ ] Git webhook configured
- [ ] Test pipeline successful
- [ ] Email notification working

---

**Setup Complete!** Your Jenkins pipeline is ready for use.
