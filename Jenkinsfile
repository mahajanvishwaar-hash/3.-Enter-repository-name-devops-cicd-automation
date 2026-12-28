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

        stage('Deploy with Ansible') {
            steps {
                sh '''
                    sudo -n /usr/bin/ansible-playbook \
                    -i ansible/inventory/hosts \
                    ansible/playbooks/deploy.yml
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    curl --fail http://127.0.0.1/health
                '''
            }
        }
    }
}
