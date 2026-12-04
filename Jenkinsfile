pipeline{
    agent {label 'jen-flow'}

    environment {
        IMAGE = 'sruthidoc07/flask-k8s-cicd'
    }

    stages{
        stage('deploy'){
            steps{
                sleep 180
                 bat 'kubectl rollout restart deployment/flask-app'
                 bat 'kubectl rollout status deployment/flask-app --timeout=300s'
            }
        }
    }

    post{
        success{echo 'Yes! piepeline runs sucessfully'}
        failure{echo'pipeline failed,check the console'}
        always{echo 'pipeline is complete'}
    }
}