
pipeline {
    agent any

    stages {

        stage('Checkout SCM') {
            steps {
                checkout scm
                echo 'Code checked out successfully'
            }
        }

        stage('Install Tools') {
            steps {
                sh 'sudo apt-get update'
                sh 'sudo apt-get install -y nodejs npm'
                echo 'Tools installed successfully'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'cd React-Jenkins-App'
                sh 'npm install'
                echo 'Dependencies installed successfully'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
                echo 'Build completed successfully'
            }
        }

        stage('Deploy') {
            steps {
                sh 'sudo cp -r dist/* /var/www/html/'
                sh 'sudo systemctl restart nginx'
                echo 'Deployment completed successfully'
            }
        }
    }
}
