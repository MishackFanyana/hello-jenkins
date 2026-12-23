pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building V3'
                bat 'date /t'
                bat 'whoami'
                bat 'cd'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing V3'
                bat 'dir'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying V3'
            }
        }
    }
}
