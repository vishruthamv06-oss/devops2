
pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven3'
    }

    environment {
        IMAGE_NAME = 'vish2006/dockerhub-java-app'
        IMAGE_TAG = 'latest'
        DOCKER_CLI = 'C:/Users/vishr/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'mvn -B clean package'
            }
        }

        stage('Docker Build') {
            steps {
                bat '"%DOCKER_CLI%" build -t %IMAGE_NAME%:%IMAGE_TAG% .'
            }
        }

        stage('Docker Hub Login and Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        echo %DOCKER_TOKEN% | "%DOCKER_CLI%" login -u %DOCKER_USER% --password-stdin
                        if errorlevel 1 exit /b 1

                        "%DOCKER_CLI%" push %IMAGE_NAME%:%IMAGE_TAG%
                        if errorlevel 1 exit /b 1

                        "%DOCKER_CLI%" logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Application built and Docker image pushed successfully.'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
        always {
            echo 'Pipeline execution finished.'
        }
    }
}
