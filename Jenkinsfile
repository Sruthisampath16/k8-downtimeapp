pipeline{
    agent any
    parameters{
        booleanParam(name:'DEPLOY', defaultValue: false, description: 'only when eks cluster exists')
    }
    environment {

        CLUSTER = 'flask-k8s'
        REGION = 'ap-south-1'
        DEPLOYMENT = 'flask-app'

        IMAGE = 'sruthidoc07/flask-k8s-cicd'
    }

    stages{
        stage('check tools'){
            steps{
                sh 'docker --version'
                sh 'kubectl version --client'
                sh 'aws --version'
                sh 'aws sts get-caller-identity'
            }
        }
        stage('connect to cluster'){
            when { expression {params.DEPLOY} }
            steps{
                sh 'aw eks update-kubeconfig --name $CLUSTER --region $REGION'
                sh 'kubectl get nodes'
            }
        }
        stage('Approve'){
            when { expression {params.DEPLOY}}
            steps{
                input message: 'Deploy cluster?'
            }
        }
        stage('deploy'){
            when { expression {params.DEPLOY}}
            steps{
                 sh 'kubectl apply -f k8s/'
                 sh 'kubectl rollout restart deployment/$DEPLOYMENT'
                 sh 'kubectl rollout status deployment/$DEPLOYMENT --timeout=120s'
            }
        }
        stage('verify'){
            when { expression {params.DEPLOY}}
            steps{
                sh 'kubectl get pods'
                sh 'kubectl get svc'
            }
        }

    }

    post{
        success{echo 'Yes! piepeline runs sucessfully'}
        failure{echo'pipeline failed,check the console'}
    }
}