
pipeline {
    agent any

    environment {
        PATH = "/home/avhan/.nvm/versions/node/v23.6.0/bin:${env.PATH}"
    }

    
    stages {
        stage('Environment Check') {
            steps {
                echo 'Checking Node.js and npm versions...'
                sh 'node --version'
                sh 'npm --version'
            }
        }

        stage('Start') {
            steps {
                echo 'Hello from Jenkins!'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'
            }
        }

        stage('Finish') {
            steps {
                echo 'Webhook triggered this pipeline!'
            }
        }
    }
}
