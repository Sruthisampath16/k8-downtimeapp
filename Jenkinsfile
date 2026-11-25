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
                echo 'creating python virtual environment'
                sh 'python3 -m venv .venv'

                echo 'Installing dependencies'
                sh '.venv/bin/python -m pip install -r app/requirements.txt'
            }
        }
        stage('test'){
            steps{
                echo 'testing app'
                sh '.venv/bin/python -m pytest app/test_app.py'
            }
        }
    }
    post{
        success{echo 'runs sucessfully'}
        failure{echo'check the output its failed'}
        always{echo'pipeline is complete'}
    }
}