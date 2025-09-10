pipeline {
    agent none

    stages {
        stage('Checkout') {
            agent any
            steps {
                checkout scm
                bat 'cd && dir'
            }
        }

        stage('Install') {
            agent any
            steps {
                bat 'npm install'
            }
        }

        stage('Test') {
            agent any
            steps {
                bat 'npm test'
            }
        }

        stage('Build') {
            agent any
            steps {
                bat 'npm run build'
                archiveArtifacts artifacts: '*.html', fingerprint: true
            }
        }
    }
}
