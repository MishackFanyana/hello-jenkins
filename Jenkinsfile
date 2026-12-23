pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building V3'
                sh 'date'
                sh 'whoami'
                sh 'pwd'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing V3'
                sh 'ls -la'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying V3'
            }
        }
    }
}
