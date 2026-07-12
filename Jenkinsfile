pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git 'https://github.com/Badshah-Jan/Notes-Api/.git'
            }
        }

        stage('Build') {
            steps {
                sh 'echo Building Application...'
            }
        }

    }
}