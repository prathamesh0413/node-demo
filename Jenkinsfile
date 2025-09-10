pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                bat 'cd && dir'
            }
        }

        stage('Install') {
            steps {
                bat 'npm install'
            }
        }

        stage('Test') {
            steps {
                bat 'npm test'
            }
        }

        stage('Build') {
            steps {
                bat 'npm run build'
                archiveArtifacts artifacts: '*.html', fingerprint: true
            }
        }
    }
}
