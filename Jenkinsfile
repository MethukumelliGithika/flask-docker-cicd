pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checkout completed!'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Flask Docker image...'
                sh 'docker build -t jenkins-flask-app:${BUILD_NUMBER} .'
            }
        }

        stage('Test Docker Image') {
            steps {
                echo 'Testing Flask application inside Docker...'
                sh 'docker run --rm --entrypoint python jenkins-flask-app:${BUILD_NUMBER} -c "import flask; print(\'Flask application test successful!\')"'
            }
        }

        stage('Finish') {
            steps {
                echo 'Jenkins Docker pipeline completed!'
            }
        }
    }
}
