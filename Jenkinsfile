pipeline{
    agent any
    
    stages{
          stage("checkout SCM"){
           checkout scm
           echo "Code checked out successfully"
        }
        stage("Install Tools"){
            sh "sudo apt update"
            sh "sudo apt install nodejs npm nginx -y"
            echo "Nodejs, npm and nginx installed successfully"
        }
          stage('Install Dependencies'){
            sh "npm install"
            echo "Dependencies installed successfully"
        }
          stage("Build"){
            sh "npm run build"
            echo "Build completed successfully"
        }
          stage("Deploy"){
            sh "sudo cp -r dist/* /var/www/html/"
            sh "sudo systemctl restart nginx"
            echo "Deployment completed successfully"
        }
    }
}