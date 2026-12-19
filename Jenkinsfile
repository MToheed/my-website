pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building my website'
                echo "Build Number: ${env.BUILD_NUMBER}"
            }
        }

        stage('Test') {
            steps {
                echo 'Testing my website'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying my website'
            }
        }
    }
}
