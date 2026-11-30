pipeline {
    agent any
    environment {
        DOCKER_IMAGE = 'poddar122681/simple-docker-webapp:latest'
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Poddar122681/simple-docker-webapp.git'
            }
        }
        stage('Compile') {
            steps {
                sh 'mvn compile'
            }
        }
        stage('Build & Test') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'U', passwordVariable: 'P')]) {
                    sh 'echo $P | docker login -u $U --password-stdin'
                    sh 'docker push $DOCKER_IMAGE'
                }
            }
        }
        stage('Deploy Container') {
            steps {
                sh 'docker rm -f webapp || true'
                sh 'docker run -d -p 8080:8080 --name webapp $DOCKER_IMAGE'
            }
        }
        stage('Health Check') {
            steps {
                sh 'sleep 5'
                sh 'curl -f http://localhost:8080 || curl -f http://localhost:8080/index.html'
            }
        }
    }
    post {
        success {
            echo 'SUCCESS - ALL STAGES COMPLETED'
        }
        failure {
            echo 'BUILD FAILED'
        }
    }
}
