pipeline {
    agent any

    tools {
        maven 'Maven_3_8_4'
    }

    stages {
        stage('Gitleaks - Secret Scan') {
            steps {
                sh 'gitleaks git --redact --exit-code 1 .'
            }
        }
    } // closes stages
} // closes pipeline
