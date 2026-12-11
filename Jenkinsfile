pipeline {
    agent any

    environment {
        DOCKER_USER = 'ujwal710'
        IMAGE_NAME = 'jenkins-k8s-demo'
    }

    stages {
        stage('Build Docker Image') {
            steps {
                bat '''
                    wsl -d Ubuntu -- docker build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .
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
                        echo %DOCKER_TOKEN%| wsl -d Ubuntu -- docker login -u "%DOCKER_USERNAME%" --password-stdin
                        if errorlevel 1 exit /b 1

                        wsl -d Ubuntu -- docker push %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat '''
                    wsl -d Ubuntu -- kubectl set image deployment/jenkins-demo nginx=%DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                    if errorlevel 1 exit /b 1

                    wsl -d Ubuntu -- kubectl rollout status deployment/jenkins-demo --timeout=180s
                '''
            }
        }
    }

    post {
        always {
            bat 'wsl -d Ubuntu -- docker logout || exit /b 0'
        }
    }
}
