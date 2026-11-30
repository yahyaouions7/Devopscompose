pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Docker check') {
            steps { sh 'docker --version' }
        }
        stage('Build') {
            steps { sh 'docker compose build' }
        }
    }
}
