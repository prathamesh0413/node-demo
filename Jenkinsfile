pipeline {
  agent none

  stages {
    stage('Checkout') {
      agent any
      steps {
        checkout scm
        sh 'pwd && ls -la'
      }
    }

    stage('Install') {
      agent { docker { image 'node:18-alpine' } }
      steps {
        sh 'npm install'
      }
    }

    stage('Test') {
      agent { docker { image 'node:18-alpine' } }
      steps {
        sh 'npm test'
      }
    }

    stage('Build') {
      agent { docker { image 'node:18-alpine' } }
      steps {
        sh 'npm run build'
        archiveArtifacts artifacts: '*.html', fingerprint: true
      }
    }
  }
}
