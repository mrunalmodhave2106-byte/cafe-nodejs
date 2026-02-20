pipeline {
    agent any

    tools {
        nodejs "nodejs"
    }

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/mrunalmodhave2106-byte/cafe-nodejs.git'
            }
        }

        stage('Install') {
            steps {
                sh 'npm install'
            }
        }

        stage('Stop Old App') {
            steps {
                sh 'pkill node || true'
            }
        }

        stage('Start App') {
            steps {
                sh 'nohup node app.js &'
            }
        }
    }
}
