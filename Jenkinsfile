// Pipeline CI/CD FutureKawa — version WINDOWS sans Docker (Test + Qualité).
// Prérequis : Python 3.12 installé et dans le PATH de l'agent Jenkins.
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 20, unit: 'MINUTES')
    }

    environment {
        COUNTRY_DIR = 'backend\\backend-country'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                bat 'git log -1 --oneline || ver>nul'
            }
        }

        stage('Setup Python') {
            steps {
                dir("${COUNTRY_DIR}") {
                    bat '''
                        python -m venv .venv
                        call .venv\\Scripts\\activate.bat
                        python -m pip install --upgrade pip
                        pip install -r requirements.txt -r requirements-dev.txt
                    '''
                }
            }
        }

        stage('Test') {
            steps {
                dir("${COUNTRY_DIR}") {
                    bat '''
                        call .venv\\Scripts\\activate.bat
                        pytest
                    '''
                }
            }
        }

        stage('Qualité') {
            steps {
                dir("${COUNTRY_DIR}") {
                    bat '''
                        call .venv\\Scripts\\activate.bat
                        ruff check .
                    '''
                }
            }
        }
    }

    post {
        always {
            junit testResults: "${COUNTRY_DIR}\\reports\\junit.xml", allowEmptyResults: true
            archiveArtifacts artifacts: "${COUNTRY_DIR}\\reports\\*.xml", allowEmptyArchive: true
        }
        success {
            echo '✅ Pipeline réussie : tests et qualité OK.'
        }
        failure {
            echo '❌ Pipeline en échec : consultez le stage fautif et le rapport de tests.'
        }
    }
}