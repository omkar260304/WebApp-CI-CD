pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Web Application'
            }
        }

        stage('Test') {
            steps {
                bat 'if exist index.html (echo HTML file found) else (echo HTML file not found & exit /b 1)'
            }
        }

        stage('Deploy') {
            steps {
                sh 'cp index.html /var/www/html/'
            }
        }

        stage('Verify') {
            steps {
                sh 'curl -f http://localhost/'
            }
        }
    }
}
