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
                xcopy /E /I /Y "C:\Windows\system32\config\systemprofile\AppData\Local\Jenkins\.jenkins\workspace\MyPortfolio" "C:\\inetpub\\MyPortfolio\\"
                '''
            }
        }
    }
}