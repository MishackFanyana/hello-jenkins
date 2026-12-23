pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building V4'
                bat 'dotnet --version'
                bat 'docker --version'
                bat 'kubectl version --client'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing V4'
                bat 'dir'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying V4'
            }
        }
    }
}
