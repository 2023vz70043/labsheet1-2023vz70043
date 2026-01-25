pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh '''
                python3 -m venv venv
                source venv/bin/activate
                pip install pytest
                pytest
                '''
            }
        }

        stage('Package') {
            steps {
                sh '''
                source venv/bin/activate
                pip install wheel
                python3 setup.py bdist_wheel
                '''
            }
        }
    }
}

