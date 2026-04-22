pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/satyamedicharla-28/kong-config.git'
            }
        }

        stage('Validate Kong Config') {
            steps {
                sh 'deck validate -s kong.yml'
            }
        }

        stage('Deploy to Kong') {
            steps {
                sh '''
                deck sync \
                  --kong-addr http://13.233.21.77:8001 \
                  -s kong.yml
                '''
            }
        }
    }
}

