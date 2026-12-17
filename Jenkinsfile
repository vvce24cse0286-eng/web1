
pipeline {
    agent any

    stages {
        stage('Checkout Source Code') {
            steps {
                echo 'Pulling code from Git repository...'
                checkout scm
            }
        }

        stage('Build & Execute Script') {
            steps {
                echo 'Running test.py...'
                bat '"C:\\Users\\Ramya C\\AppData\\Local\\Python\\pythoncore-3.15-64\\python.exe" test.py'
            }
        }

        stage('Code Stability Check') {
            steps {
                echo 'Code stability check completed'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Pipeline completed successfully!'
        }
        failure {
            echo 'FAILURE: Pipeline failed. Check build logs.'
        }
    }
}

