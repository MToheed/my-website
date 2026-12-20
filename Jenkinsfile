pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building my website'
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Job Name: ${env.JOB_NAME}"
                echo "Workspace: ${env.WORKSPACE}"
                echo "Build URL: ${env.BUILD_URL}"
                echo "Jenkins URL: ${env.JENKINS_URL}"
                echo "Build ID: ${env.BUILD_ID}"
                echo "Job Base Name: ${env.JOB_BASE_NAME}"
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
