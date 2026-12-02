pipeline{
    agent any 
    environment {
        IMAGE = 'sruthidoc07/flask-k8s-sever'
        TAG = "${env.GIT_COMMIT}"
    }

    stages{
        stage('wait for image'){
            steps {
                retry(20){
                    sh 'curl -sf https://hub.docker.com/v2/repositories/$IMAGE/tags/$TAG > /dev/null || (sleep 30; exit 1)'
                }
            }
        }
        stage('deploy'){
            steps{
                sh '''
                 kubectl get nodes
                 kubectl set image deployment/flask-app flask-app=%IMAGE%:%TAG%
                 kubectl rollout status deployment/flask-app --timeout=180s
                 '''
            }
        }
    }

    post{
        success{echo 'piepeline runs sucessfully'}
        failure{echo'pipeline failed,check the console'}
        always{bat 'pipeline is complete'}
    }
}