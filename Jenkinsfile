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
                bat '"C:\\Users\\Ramya C\\AppData\\Local\\Python\\pythoncore-3.15-3\\python.exe"test.py'
            }
        }

       stage('Build & Execute Script') {
    steps {
        echo 'Running test.py...'
        bat '"C:\\Users\\Ramya C\\AppData\\Local\\Python\\pythoncore-3.15-64\\python.exe" test.py'
    }
}

    post {
        success {
            echo 'SUCCESS: CI Pipeline completed successfully!'
        }
        failure {
            echo 'FAILURE: Pipeline failed. Check build logs.'
        }
    }
}
