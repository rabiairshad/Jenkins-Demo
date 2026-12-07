pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo "Pulling latest code for ${params.ENVIRONMENT}..."
            }
        }
        stage('Build') {
            steps {
                echo "Building index.html for ${params.ENVIRONMENT}..."
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploying application to ${params.ENVIRONMENT}..."
            }
        }
    }
    post {
        always {
            echo 'Pipeline execution finished. Cleaning up workspace...'
        }
        success {
            echo 'POST-BUILD NOTIFICATION: Build succeeded! Sending success alert.'
        }
        failure {
            echo 'POST-BUILD NOTIFICATION: Build failed! Alerting team.'
        }
    }
}
