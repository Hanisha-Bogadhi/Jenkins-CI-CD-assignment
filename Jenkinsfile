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
