pipeline {
    agent any

    environment {
        DOCKER_USER = 'ujwal710'
        IMAGE_NAME = 'jenkins-k8s-demo'
        KUBECONFIG = 'C:/Users/ujwal/.kube/config'
    }

    stages {
        stage('Verify Environment') {
            steps {
                bat '''
                    whoami

                    where docker
                    if errorlevel 1 exit /b 1

                    docker --version
                    if errorlevel 1 exit /b 1

                    docker info
                    if errorlevel 1 exit /b 1

                    kubectl version --client
                    if errorlevel 1 exit /b 1

                    kubectl config current-context
                    if errorlevel 1 exit /b 1

                    kubectl get nodes
                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '''
                    docker build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .
                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        echo %DOCKER_TOKEN%| docker login -u "%DOCKER_USERNAME%" --password-stdin
                        if errorlevel 1 exit /b 1

                        docker push %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                        if errorlevel 1 exit /b 1
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat '''
                    kubectl apply -f k8s/deployment.yaml
                    if errorlevel 1 exit /b 1

                    kubectl apply -f k8s/service.yaml
                    if errorlevel 1 exit /b 1

                    kubectl set image deployment/jenkins-demo nginx=%DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                    if errorlevel 1 exit /b 1

                    kubectl rollout status deployment/jenkins-demo --timeout=180s
                    if errorlevel 1 exit /b 1

                    kubectl get pods
                    kubectl get services
                '''
            }
        }
    }

    post {
        always {
            bat(returnStatus: true, script: 'docker logout')
        }

        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
