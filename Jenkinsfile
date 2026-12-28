pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting project source code from GitHub'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/python -m pip install -r requirements.txt
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                    .venv/bin/python -m unittest discover -s tests -v
                '''
            }
        }
    }
}
