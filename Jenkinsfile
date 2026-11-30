
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'devops-capstone-project'
        APP_SERVER = '172.31.7.65'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Test Application') {
            steps {
                echo 'Installing packages and running tests'

                sh '''
                    docker run --rm \
                    -v "$WORKSPACE:/app" \
                    -w /app python:3.12-slim \
                    sh -c "pip install -r requirements.txt && pytest"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'

                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Uploading image to Docker Hub'

                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        printf '%s' "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin

                        docker tag $DOCKER_IMAGE \
                        $DOCKER_USER/$DOCKER_IMAGE:latest

                        docker push $DOCKER_USER/$DOCKER_IMAGE:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to App Server') {
            steps {
                echo 'Deploying application to App EC2'

                sshagent(credentials: ['app-server-ssh']) {
                    withCredentials([usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )]) {
                        sh '''
                            ssh -o StrictHostKeyChecking=yes ubuntu@$APP_SERVER "
                                set -e
                                sudo docker pull $DOCKER_USER/$DOCKER_IMAGE:latest
                                sudo docker rm -f capstone-app || true
                                sudo docker run -d \
                                    --name capstone-app \
                                    --restart unless-stopped \
                                    -p 80:5000 \
                                    $DOCKER_USER/$DOCKER_IMAGE:latest
                            "
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
