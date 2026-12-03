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
                sh 'cp -f index.html style.css /c/inetpub/MyPortfolio/'
            }
        }
    }
}