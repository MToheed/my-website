pipeline {
    agent any
    
    parameters {
        string(
            name: 'APP_NAME',
            defaultValue: 'my-website',
            description: 'Enter application name'
        )
        
        choice(
            name: 'DEPLOY_ENV',
            choices: ['development', 'staging', 'production'],
            description: 'Select deployment environment'
        )
        
        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run application tests'
        ) 
         
        password(
            name: 'APP_PASSWORD',
            defaultValue: '',
            description: 'Application password'
        )
    }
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

                catchError(buildResult: 'SUCCESS',
                           stageResult: 'FAILURE'
                ) {
                    error 'Testing an error'
                }
 
                echo 'Test stage continued'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying my website'
            }
        }
    }

    post {

        always {
            echo 'Pipeline execution finished'
        }

        success {
            echo 'Pipeline completed successfully'
        }
 
        failure {
            echo 'Pipeline failed'
        }
     
        cleanup {
            echo 'Pipeline cleanup completed'
        }

    }
}
