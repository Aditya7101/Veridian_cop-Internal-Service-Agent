
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Check Docker') {
            steps {
                bat 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t veridian-internal-service-agent:%BUILD_NUMBER% .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                bat 'docker image inspect veridian-internal-service-agent:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo 'Veridian pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the build console output.'
        }
    }
}
