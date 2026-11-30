
pipeline {
    agent any

    environment {
        PYTHON = 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe'
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Fetching source code from GitHub...'
                checkout scm
            }
        }

        stage('Environment Validation') {
            steps {
                bat '"%PYTHON%" --version'
            }
        }

        stage('Build and Syntax Check') {
            steps {
                bat '"%PYTHON%" -m py_compile first.py'
            }
        }

        stage('Automated Testing') {
            steps {
                bat '"%PYTHON%" -m unittest discover -v'
            }
        }

        stage('Application Execution') {
            steps {
                bat '"%PYTHON%" first.py'
            }
        }

        stage('Code Stability Check') {
            steps {
                echo 'All build and test stages completed successfully!'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: CI Pipeline completed successfully!'
        }

        failure {
            echo 'FAILURE: Pipeline failed. Check build logs.'
        }

        always {
            echo 'Jenkins CI execution completed.'
        }
    }
}
