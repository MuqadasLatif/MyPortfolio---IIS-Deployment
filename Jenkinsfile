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
                bat 'xcopy "C:\\Windows\\system32\\config\\systemprofile\\AppData\\Local\\Jenkins\\.jenkins\\workspace\\MyPortfolio-deploy" "C:\\inetpub\\MyPortfolio-deploy\\" /E /I /Y'
            }
        }
    }
}
