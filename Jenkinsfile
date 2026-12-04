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
                 bat '''
                xcopy /E /I /Y  C:\\inetpub\\MyPortfolio\\
            }
        }
    }
}
