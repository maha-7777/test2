pipeline {
    agent any
    options { skipDefaultCheckout() }
    stages {
        stage('Checkout Source Code') {
            steps {
                echo 'Pulling code from Git repository...'
                checkout scm
            }
        }
        stage('Build & Execute Script') {
            steps {
                echo 'Running first.py...'
                bat 'python first.py'
            }
        }
        stage('Code Stability Check') {
            steps {
                echo 'Verifying pipeline execution...'
                bat 'python -m py_compile first.py'
            }
        }
    }
    post {
        success {
            echo 'SUCCESS: CI pipeline completed successfully!'
        }
        failure {
            echo 'FAILURE: Pipeline failed. Check build logs.'
        }
    }
}

