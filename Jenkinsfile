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
                sh 'cp -ru * /c/inetpub/MyPortfolio/'
            }
        }
    }
}