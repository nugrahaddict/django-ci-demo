pipeline {

    agent any

    stages {

        stage('Clone Repo') {
            steps {
                git 'https://github.com/nugrahaddict/django-ci-demo.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'pip install -r requirements.txt'
            }
        }

        stage('SonarQube Scan') {
            steps {
                sh 'sonar-scanner'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t django-demo .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker stop django-demo || true
                docker rm django-demo || true
                docker run -d -p 8000:8000 --name django-demo django-demo
                '''
            }
        }

    }
}