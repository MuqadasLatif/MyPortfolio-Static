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
                sh 'MSYS_NO_PATHCONV=1 robocopy C:/Windows/system32/config/systemprofile/AppData/Local/Jenkins/.jenkins/workspace/MyPortfolio-Static/* C:/inetpub/MyPortfolio-Static/ /MIR; [ $? -lt 8 ]'
            }
        }
    }
}
