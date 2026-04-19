pipeline {
    agent any

    stages {
        stage('GitHub Clone') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/vedingle/2-tier-project-with-jenkins-and-docker.git'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t machine .'
            }
        }

        stage('Docker Compose') {
            steps {
                sh 'docker compose up -d'
                sh 'docker ps'
            }
        }
    }
}
