pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Jenkins pipeline started!'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Flask application...'
                sh 'ls -la'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Flask application...'
                sh 'python3 --version'
            }
        }

        stage('Finish') {
            steps {
                echo 'Jenkins pipeline completed successfully!'
            }
        }
    }
}
