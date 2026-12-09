pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/inchara-hub20/Student-Result-CI.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:/Users/incha/AppData/Local/Programs/Python/Python313/python.exe" -m pip install --user pytest'
            }
        }

        stage('Unit Testing') {
            steps {
               bat '"C:/Users/incha/AppData/Local/Programs/Python/Python313/python.exe" -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'All unit tests passed successfully!'
        }

        failure {
            echo 'Unit testing failed. Please fix the errors.'
        }
    }
}
