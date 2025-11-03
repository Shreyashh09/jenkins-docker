pipeline {
    agent any

    environment {
        IMAGE_NAME = "jenkins-docker-demo"
        CONTAINER_NAME = "jenkins-demo-container"
    }

    stages {
        stage('Clone Repository') {
            steps {
                echo 'Cloning source code...'
                // if using GitHub, you can add: git 'https://github.com/your/repo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t ${IMAGE_NAME} .'
            }
        }

        stage('Run Container') {
            steps {
                echo 'Running Docker container...'
                // Stop any old container first (ignore errors)
                sh 'docker rm -f ${CONTAINER_NAME} || true'
                // Run new container
                sh 'docker run -d -p 5000:5000 --name ${CONTAINER_NAME} ${IMAGE_NAME}'
            }
        }

        stage('Verify') {
            steps {
                echo 'Verifying running container...'
                sh 'docker ps | grep ${CONTAINER_NAME}'
            }
        }
    }

    post {
        always {
            echo 'Cleaning up...'
        }
    }
}
