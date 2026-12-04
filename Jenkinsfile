pipeline{
    agent {label 'jen-flow'}

    environment {
        IMAGE = 'sruthidoc07/flask-k8s-cicd'
        TAG= ''
    }

    stages{
        stage('tag'){
            steps{
                bat 'git rev-parse HEAD > tag.txt'
                script{
                    env.TAG = readfile("tag.txt").trim()
                    if (!env.TAG){
                        error 'TAG is empty, stopping'
                    }
                }
                echo "Image tag: ${env.TAG}"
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
                 bat 'kubectl rollout status deployment/flask-app --timeout=300s'
            }
        }
    }

    post{
        success{echo 'piepeline runs sucessfully'}
        failure{echo'pipeline failed,check the console'}
        always{echo 'pipeline is complete'}
    }
}