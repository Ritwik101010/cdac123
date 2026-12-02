
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/Ritwik101010/cdac123.git'
            }
        }

        stage('Build') {
            steps {
                sh 'python3 --version'
                sh 'python3 hello.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing successful'
            }
        }
    }
}

