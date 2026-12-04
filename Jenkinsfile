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
<<<<<<< HEAD
                sh 'cp -r C:/Windows/system32/config/systemprofile/AppData/Local/Jenkins/.jenkins/workspace/MyPortfolio-deploy/* C:/inetpub/MyPortfolio/'
=======
                bat 'xcopy "C:\\Windows\\system32\\config\\systemprofile\\AppData\\Local\\Jenkins\\.jenkins\\workspace\\MyPortfolio-deploy" "C:\\inetpub\\MyPortfolio-deploy\\" /E /I /Y'
>>>>>>> ec95d9c544bd347beffcdaa3b38422f6728dbd93
            }
        }
    }
}
