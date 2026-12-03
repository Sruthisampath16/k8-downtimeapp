pipeline{
    agent {label 'jen-flow'}

    environment {
        IMAGE = 'sruthidoc07/flask-k8s-cicd'
    }

    stages{
            stage('checkout'){
            steps{
                script{
                    def scmVars = checkout scm
                    env.Tag = scmVars.GIT_COMMIT
                    
                    if (!env.TAG){
                        echo."Image tag is {env.TAG}"
                        bat 'if "%TAG%==" exit 1'
                    }
                }
            }
        }
        stage('wait for image'){
            steps {
                retry(10){
                    script{
                        def rc = bat(returnStatus: true,
                            script: '@curl.exe -sf https://hub.docker.com/v2/repositories/%IMAGE%/tags/%TAG% > NUL')
                        if (rc!=0) {
                            sleep 30
                            error 'image not on docker hub'
                        }
                    }    
                }
            }
        }

        stage('deploy'){
            steps{
                 bat 'kubectl get nodes'
                 bat 'kubectl set image deployment/flask-app flask-app=%IMAGE%:%$TAG%'
                 bat 'kubectl rollout status deployment/flask-app --timeout=180s'
            }
        }
    }

    post{
        success{echo 'piepeline runs sucessfully'}
        failure{echo'pipeline failed,check the console'}
        always{echo 'pipeline is complete'}
    }
}