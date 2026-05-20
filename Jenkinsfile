pipeline {

    agent any

    environment {

        IMAGE_NAME = "banking-app"

        IMAGE_TAG = "v1"
    }

    stages {

        stage('Clone Repository') {

            steps {

                git 'https://github.com/shinushiju/simple-devops-project.git'
            }
        }

        stage('Build Docker Image') {

            steps {

                sh '''
                docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ./app
                '''
            }
        }

        stage('Deploy to Kubernetes') {

            steps {

                sh '''
                kubectl apply -f kubernetes/
                '''
            }
        }

        stage('Verify Deployment') {

            steps {

                sh '''
                kubectl get pods
                kubectl get svc
                '''
            }
        }
    }
}
