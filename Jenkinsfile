pipeline {
    agent any
    tools {
        nodejs 'NodeJS'
    }
    environment {
        APP_ENV = "production"
        BACKEND_URL = "http://localhost:5000/submit"
        PORT = "3000"
        PM2_HOME = "/home/ubuntu/.pm2"
    }
    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/Zashohub/Zaher-Express-CICD.git'
            }
        }
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }
        stage('Test Express Application') {
            steps {
                sh 'node --check server.js && echo "Express syntax check passed!"'
            }
        }
        stage('Deploy with PM2') {
            steps {
                sh '''
                cd /home/ubuntu/apps/Zaher-Express-CICD
                git pull origin main
                npm install
                BACKEND_URL="http://localhost:5000/submit" pm2 restart express-frontend --update-env || BACKEND_URL="http://localhost:5000/submit" pm2 start server.js --name express-frontend
                pm2 save
                '''
            }
        }
    }
}
