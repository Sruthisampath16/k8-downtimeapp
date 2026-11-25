pipeline{
    agent any 

    stages{
        stage('checkout'){
            steps{
                echo 'checking out scource code'
            }
        }
        stage('build'){
            steps{
                echo 'Installing dependency'
                sh 'python3 -m pip install -r requirements.txt'
            }
        }
        stage('test'){
            steps{
                echo 'testing app'
                sh 'python3 -m pytest test_app.py'
            }
        }
    }
    post{
        success{echo 'runs sucessfully'}
        failure{echo'check the output its failed'}
        always{echo'pipeline is complete'}
    }
}