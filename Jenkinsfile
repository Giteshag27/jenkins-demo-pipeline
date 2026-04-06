pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Cloning repository...'
                git branch: 'main', url: 'https://github.com/Giteshag27/jenkins-demo-pipeline.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Simulating build...'
                sh 'echo Building project...'
            }
        }

        stage('Test') {
            steps {
                echo 'Simulating tests...'
                sh 'echo Running tests...'
            }
        }

        stage('Package') {
            steps {
                echo 'Simulating packaging...'
                sh 'echo Packaging project...'
            }
        }
    }
}