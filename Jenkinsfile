pipeline {
    agent any

    stages {
        stage('checkout') {
            steps {
                checkout scm
            }
        }
        stage('build') {
            steps {
                bat 'mvn cleam build'
            }
        }
        stage('test') {
            steps {
                bat 'mvn test'
            }
        }
        stage('package') {
            steps {
                bat 'mvn package'
            }
        }
        stage('docker build') {
            steps {
                bat 'docker build -t mycicd .'
            }
        }     
        stage('docker deploy') {
            steps {
                bat 'docker rm -f mycicdapp || exit \b 0'
                bat 'docker run --name mycicdapp mycicd'
            }
        }   
    }
}