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
        
        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                }    
            }
        }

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
        
        stage('Docker Check') {
            steps {
                sh 'docker ps'
            } 
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t my-website .'
	    }
        }
 
        stage('Docker Push') {
            steps {
                sh 'docker tag my-website:latest toheedwajid/my-website:v${BUILD_NUMBER}'
                sh 'docker push toheedwajid/my-website:v${BUILD_NUMBER}'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing my website'
            }
        }

        stage('Approval') {
            steps {
                input message: 'Approve deployment?', ok: 'Deploy'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f my-website-deploy || true
                    docker run -d --name my-website-deploy -p 8083:80 my-website:latest
                '''
            }

            post {
                failure {
                    echo 'Deployment failed. Rolling back...'
                    sh '''
                        docker rm -f my-website-deploy || true
                        docker run -d --name my-website-deploy -p 8083:80 my-website:v$((BUILD_NUMBER - 1))    
                    '''
                }
                
                success {
                    echo 'Deployment successful'
                }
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
