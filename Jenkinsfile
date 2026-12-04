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
                sh 'cp -r C:/Windows/system32/config/systemprofile/AppData/Local/Jenkins/.jenkins/workspace/MyPortfolio-deploy/* C:/inetpub/MyPortfolio/'
            }
        }
    }
}
