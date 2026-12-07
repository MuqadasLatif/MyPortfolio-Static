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
                sh 'MSYS_NO_PATHCONV=1 robocopy $WORKSPACE C:/inetpub/MyPortfolio-Static /MIR /XD .git || [ $? -lt 8 ]'
            }
        }
    }
}
