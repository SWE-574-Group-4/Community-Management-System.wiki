## Jenkins Pipelines

### Backend CI/CD Pipeline;

```pipeline {
    agent any
    environment {
        PATH = "$PATH:/usr/bin"
    }
    stages {
        stage('Pull code from GitHub') {
            steps {
                git branch: 'dev', credentialsId: '***', url: 'git@github.com:SWE-574-Group-4/Community-Management-System.git'
            }
        }
        stage('backend-image-build') {
            steps {
                sh '''
                pwd
                cd server/
                docker build -t backend-repo .
                '''
            }
        }
        stage('login-push-ecr') {
            steps {
                sh '''
                aws ecr get-login-password --region eu-west-1 | docker login --username AWS --password-stdin 110269354609.dkr.ecr.eu-west-1.amazonaws.com
                docker tag backend-repo:latest 110269354609.dkr.ecr.eu-west-1.amazonaws.com/backend-repo:latest
                docker push 110269354609.dkr.ecr.eu-west-1.amazonaws.com/backend-repo:latest
                '''
            }
        }
        stage('deploy-app-to-appserver') {
            steps {
                script {
                    // SSH into the application server and pull the latest backend Docker image
                    withCredentials([sshUserPrivateKey(credentialsId: '***', keyFileVariable: 'SSH_KEY')]) {
                        sh """
                        ssh -o StrictHostKeyChecking=no -i /var/lib/jenkins/.ssh/id_rsa ubuntu@54.171.199.115 '
                        docker logout public.ecr.aws &&
                        docker stop my-backend-container || true &&
                        docker rm my-backend-container || true &&
                        docker system prune -a -y
                        sleep 5
                        aws ecr get-login-password --region eu-west-1 | docker login --username AWS --password-stdin 110269354609.dkr.ecr.eu-west-1.amazonaws.com &&
                        docker pull 110269354609.dkr.ecr.eu-west-1.amazonaws.com/backend-repo:latest &&
                        docker run -d -p 8000:8000 --name my-backend-container --network my-app-network 110269354609.dkr.ecr.eu-west-1.amazonaws.com/backend-repo:latest
                        '
                        """
                    }
                }
            }
        }
    }
}
```
### Frontend CI/CD Pipeline

```pipeline {
    agent any
    environment {
        PATH = "$PATH:/usr/bin"
    }
    stages {
        stage('Pull code from GitHub') {
            steps {
                git branch: 'dev', credentialsId: '***', url: 'git@github.com:SWE-574-Group-4/Community-Management-System.git'
            }
        }
        stage('frontend-image-build') {
            steps {
                sh '''
                pwd
                cd client/
                docker build -t frontend-repo .
                '''
            }
        }
        stage('login-push-ecr') {
            steps {
                sh '''
                aws ecr get-login-password --region eu-west-1 | docker login --username AWS --password-stdin 110269354609.dkr.ecr.eu-west-1.amazonaws.com
                docker tag frontend-repo:latest 110269354609.dkr.ecr.eu-west-1.amazonaws.com/frontend-repo:latest
                docker push 110269354609.dkr.ecr.eu-west-1.amazonaws.com/frontend-repo:latest
                '''
            }
        }
        stage('deploy-app-to-appserver') {
            steps {
                script {
                    // SSH into the application server and pull the latest backend Docker image
                    withCredentials([sshUserPrivateKey(credentialsId: '***', keyFileVariable: 'SSH_KEY')]) {
                        sh """
                        ssh -o StrictHostKeyChecking=no -i /var/lib/jenkins/.ssh/id_rsa ubuntu@54.171.199.115 '
                        docker logout public.ecr.aws &&
                        docker stop my-frontend-container || true &&
                        sleep 5
                        docker rm my-frontend-container || true &&
                        docker system prune -a -y
                        aws ecr get-login-password --region eu-west-1 | docker login --username AWS --password-stdin 110269354609.dkr.ecr.eu-west-1.amazonaws.com &&
                        docker pull 110269354609.dkr.ecr.eu-west-1.amazonaws.com/frontend-repo:latest &&
                        docker run -d -p 5173:5173 --name my-frontend-container --network my-app-network 110269354609.dkr.ecr.eu-west-1.amazonaws.com/frontend-repo:latest
                        '
                        """
                    }
                }
            }
        }
    }
}
```