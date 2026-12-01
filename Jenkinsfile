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
                bat 'python -m venv .venv'

                echo 'Installing dependencies'
                bat '.venv\\Scripts\\python.exe -m pip install -r app\\requirements.txt'
            }
        }
        stage('test'){
            steps{
                echo 'testing app'
                bat '.venv/bin/python -m pytest app/test_app.py'
            }
        }
    }
    post{
        success{echo 'runs sucessfully'}
        failure{echo'check the output its failed'}
        always{echo'pipeline is complete'}
    }
}