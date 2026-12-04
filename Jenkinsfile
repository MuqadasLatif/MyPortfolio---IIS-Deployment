pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Deploy') {
            steps {
                bat '''
                echo Deploying from %WORKSPACE%
                xcopy /E /I /Y "%WORKSPACE%\\*" "C:\\inetpub\\MyPortfolio\\"
                '''
            }
        }
    }
}