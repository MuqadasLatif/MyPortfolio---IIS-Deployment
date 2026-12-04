pipeline {
    agent any

    stages {
        stage('Checkout') {                         //Optional
            steps {
                checkout scm          
            }
        }
     
        stage('Deploy') {
            steps {
                sh 'C:\\ProgramData\\Jenkins\\.jenkins\\workspace\\Static-Website-Windows-Server\\* /c/inetpub/MyPortfolio/'
            }
        }
    }
}