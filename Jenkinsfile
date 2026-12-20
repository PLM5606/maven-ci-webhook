pipeline{
    agent any
    stages{
        stage('checkout source code'){
            steps{
                echo 'Pulling code from git...'
                checkout scm
            }
        }
        stage('Build and Execute'){
            steps{
                echo 'Building & Executing'
                bat 'python "C:\Users\lucky\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Python 3.13" test.py'
            }
        }
        stage('Code Stability Check'){
            echo 'Checking code stability'
            bat 'echo "CI/CD Pipeline running successfully"'
        }
    }
}
post{
    success{
        echo 'SUCCESS!CI/CD Pipeline Successful'
    }
    failure{
        echo 'FAILURE!CI Pipeline failed Check build logs'
    }
}