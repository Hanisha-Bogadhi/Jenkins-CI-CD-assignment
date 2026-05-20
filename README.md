# CI/CD Deployment Assignment

## Project Overview

This project demonstrates deployment of a Flask backend and an Express frontend on a single AWS EC2 instance with a CI/CD pipeline using Jenkins.

Whenever code is pushed to GitHub, Jenkins automatically pulls the latest code and deploys the applications.

---

# Technologies Used

- AWS EC2 (Ubuntu)
- Python & Flask
- Node.js & Express.js
- Jenkins
- Git & GitHub
- PM2 Process Manager

---

# Architecture

```text
Developer Pushes Code → GitHub Repository
                               │
                               ▼
                        GitHub Webhook
                               │
                               ▼
                           Jenkins
                               │
                ┌──────────────┴──────────────┐
                ▼                             ▼
        Flask Backend                 Express Frontend
           Port 5000                     Port 3000
                │                             │
                └────────── EC2 ──────────────┘

```

---

# Part 1: Flask and Express Deployment

## EC2 Setup

### Launch EC2 Instance

- Ubuntu 26.04
- t3.micro

### Configure Security Group

Open the following inbound ports:

| Port | Purpose |
|------|----------|
| 22   | SSH |
| 3000 | Express Frontend |
| 5000 | Flask Backend |
| 8080 | Jenkins |

---

# Install Required Packages

## Update System

```bash
sudo apt update && sudo apt upgrade -y
```

---

## Install Python

```bash
sudo apt install python3 python3-pip python3-venv -y
```

---

## Install Node.js

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install nodejs -y
```

---

## Install Git

```bash
sudo apt install git -y
```

---

## Install PM2

```bash
sudo npm install -g pm2
```

---

# Clone Repository

```bash
git clone https://github.com/Hanisha-Bogadhi/Jenkins-CI-CD-assignment.git
```

```bash
cd Jenkins-CI-CD-assignment
```

---

# Flask Backend Deployment

```bash
cd backend
```

## Create Virtual Environment

```bash
python3 -m venv myenv
```

## Activate Virtual Environment

```bash
source myenv/bin/activate
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Start Flask Application

```bash
pm2 start app.py --interpreter python3 --name flask-backend
```

---

# Express Frontend Deployment

```bash
cd ../frontend
```

## Install Dependencies

```bash
npm install
```

## Start Express Application

```bash
pm2 start server.js --name express-frontend
```

---

# Save PM2 Processes

```bash
pm2 save
```

Enable startup:

```bash
pm2 startup
```

Run the generated command and again execute:

```bash
pm2 save
```

---

# Access Applications

## Flask Backend

```text
http://16.112.12.50:5000
```

## Express Frontend

```text
http://16.112.12.50:3000
```

---

# Part 2: Jenkins CI/CD Pipeline

# Jenkins Installation

## Install Java

```bash
sudo apt install openjdk-17-jdk -y
```

---

## Install Jenkins

```bash
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
/usr/share/keyrings/jenkins-keyring.asc > /dev/null
```

```bash
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
/etc/apt/sources.list.d/jenkins.list > /dev/null
```

```bash
sudo apt update
sudo apt install jenkins -y
```

---

# Start Jenkins

```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

---

# Get Jenkins Initial Password

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

---

# Jenkins Plugins Installed

- Git Plugin
- GitHub Plugin
- Pipeline Plugin
- NodeJS Plugin

---

# Configure Jenkins Pipeline

## Create Pipeline Job

- New Item → Pipeline

---

## Enable Build Trigger

Enable:

```text
GitHub hook trigger for GITScm polling
```

---

# Jenkins Pipeline Script

```groovy
pipeline {
    agent any

    tools {
        nodejs 'nodejs'
    }

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/Hanisha-Bogadhi/Jenkins-CI-CD-assignment.git'
            }
        }

        stage('Install Backend Dependencies') {
            steps {
                dir('backend') {
                    sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install -r requirements.txt
                    '''
                }
            }
        }

        stage('Install Frontend Dependencies') {
            steps {
                dir('frontend') {
                    sh 'npm install'
                }
            }
        }

        stage('Deploy Backend') {
            steps {
                dir('backend') {
                    sh '''
                    pm2 restart flask-backend || pm2 start app.py --name flask-backend --interpreter python3
                    '''
                }
            }
        }

        stage('Deploy Frontend') {
            steps {
                dir('frontend') {
                    sh '''
                    pm2 restart express-frontend || pm2 start server.js --name express-frontend
                    '''
                }
            }
        }
    }
}
```

---

# GitHub Credentials Setup

Go to:

```text
Manage Jenkins → Credentials
```

Add:
- GitHub Username
- GitHub Personal Access Token (PAT)

Credential ID:

```text
github-creds
```

---

# GitHub Webhook Configuration

Go to:

```text
GitHub Repository → Settings → Webhooks
```

## Payload URL

```text
http://16.112.12.50:8080/github-webhook/
```

## Content Type

```text
application/json
```

## Event

```text
Just the push event
```

---

# CI/CD Workflow

1. Developer pushes code to GitHub
2. GitHub webhook triggers Jenkins
3. Jenkins pulls latest code
4. PM2 restarts Flask backend
5. PM2 restarts Express frontend
6. Updated application is deployed automatically

---

# Test CI/CD Pipeline

```bash
git add .
git commit -m "Testing automatic CI/CD pipeline"
git push origin main
```

Jenkins automatically triggers and deploys the latest changes.

---

# Screenshots Included

- EC2 Instance Running
- Flask Application Running
- Express Application Running
- Response application success
- Jenkins Dashboard
- Successful Jenkins Build
- Jenkins Console Output
- GitHub Webhook (200 OK)
- Testing automatic CICD pipeline
- Jenkins Console Output
- Triggers in Jenkins
- Jenkins running
- pm2 list
- backend before automatic trigger
- Security Group inbound rules

---

# Repository Link

```text
https://github.com/Hanisha-Bogadhi/Jenkins-CI-CD-assignment
```

---