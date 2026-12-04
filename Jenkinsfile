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
                xcopy /E /I /Y C:\Windows\system32\config\systemprofile\AppData\Local\Jenkins\.jenkins\MyPortfolio\* C:\\inetpub\\MyPortfolio\\
'''
            }
        }
    }
}
