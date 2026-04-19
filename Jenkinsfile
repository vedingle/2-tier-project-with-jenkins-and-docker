pipeline{
    stages{
        stage('github clone'){
            steps{
                sh 'mkdir 2 tier application'
                sh 'github clone '
                sh 'cd '
            }
        }
        stage('docker file'){
            steps{
                sh 'docker build -t machine .'
                    }
                                    }
        stage('docker compose'){
            steps{
                sh 'docker compose up'
            }
            steps{
                sh 'docker ps'
            }
        }
    }
}