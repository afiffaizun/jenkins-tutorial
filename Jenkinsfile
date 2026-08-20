pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t my-go-app .'
            }
        }
        stage('Run') {
            steps {
                sh 'docker run my-go-app'
            }
        }
    }
}
