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
                bat '"C:\\Users\\lucky\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" test.py'
            }
        }
        stage('Code Stability Check'){
            steps{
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
}
