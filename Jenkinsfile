pipeline{
    agent {label 'jen-flow'}

    environment {
        IMAGE = 'sruthidoc07/flask-k8s-cicd'
    }

    stages{
        
        stage('wait github'){
            steps {
                echo 'time to build and push'
                sleep time: 2, unit: 'MINUTES'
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