pipeline {
    agent any
    environment {
        APP_PROJECT = "CI/CD Pipeline Assessment Project - Zaher Khan"
        FRONTEND_PORT = "3000"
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
        stage('Deploy with PM2') {
            steps {
                withCredentials([string(credentialsId: 'APP_SECRET_TOKEN', variable: 'SECRET_KEY')]) {
                    sh '''
                    echo "Deploying: $APP_PROJECT"
                    sudo -u ubuntu bash -c "cd /home/ubuntu/apps/Zaher-Express-CICD && git fetch origin main && git reset --hard origin/main && npm install && BACKEND_URL='http://localhost:5000/submit' pm2 restart express-frontend --update-env && pm2 save"
                    '''
                }
            }
        }
        stage('Automated Smoke Test') {
            steps {
                sh '''
                sleep 3
                curl -f -s -o /dev/null -w "HTTP %{http_code}\n" http://localhost:3000 | grep -q "200" && echo "Smoke Test PASSED: Express Frontend HTTP 200 OK!"
                '''
            }
        }
    }
}
