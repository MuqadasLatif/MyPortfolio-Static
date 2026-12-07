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
                sh 'MSYS_NO_PATHCONV=1 robocopy C:/Windows/system32/config/systemprofile/AppData/Local/Jenkins/.jenkins/workspace/MyPortfolio-deploy/* C:/inetpub/MyPortfolio/ /MIR; [ $? -lt 8 ]'
            }
        }
    }
}
