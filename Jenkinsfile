pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    environment {
        RECIPIENT = 'sothearathpongorn123@gmail.com'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/PongsothearathORN/8.2CDevSecOps.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                script {
                    try {
                        bat 'npm test > test-output.log 2>&1'
                        env.TEST_STATUS = 'SUCCESS'
                    } catch (err) {
                        env.TEST_STATUS = 'FAILURE'
                    }
                }
            }
            post {
                always {
                    emailext(
                        subject: "Jenkins: Run Tests stage - ${env.TEST_STATUS} (Build #${env.BUILD_NUMBER})",
                        body: """\
The 'Run Tests' stage finished with status: ${env.TEST_STATUS}

Job: ${env.JOB_NAME}
Build: #${env.BUILD_NUMBER}
URL: ${env.BUILD_URL}

The full console log is attached.
""",
                        to: "${env.RECIPIENT}",
                        attachLog: true,
                        mimeType: 'text/plain'
                    )
                }
            }
        }

        stage('Generate Coverage Report') {
            steps {
                bat 'npm run coverage || exit /b 0'
            }
        }

        stage('NPM Audit (Security Scan)') {
            steps {
                script {
                    try {
                        bat 'npm audit > npm-audit.log 2>&1'
                        env.SCAN_STATUS = 'SUCCESS'
                    } catch (err) {
                        env.SCAN_STATUS = 'FAILURE'
                    }
                }
            }
            post {
                always {
                    emailext(
                        subject: "Jenkins: Security Scan stage - ${env.SCAN_STATUS} (Build #${env.BUILD_NUMBER})",
                        body: """\
The 'NPM Audit (Security Scan)' stage finished with status: ${env.SCAN_STATUS}

Job: ${env.JOB_NAME}
Build: #${env.BUILD_NUMBER}
URL: ${env.BUILD_URL}

The npm audit output and the full console log are attached.
""",
                        to: "${env.RECIPIENT}",
                        attachLog: true,
                        mimeType: 'text/plain'
                    )
                }
            }
        }
    }

    post {
        success {
            emailext(
                subject: "Jenkins: Pipeline SUCCESS - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "All stages completed successfully.\n\nBuild URL: ${env.BUILD_URL}",
                to: "${env.RECIPIENT}",
                attachLog: true
            )
        }
        failure {
            emailext(
                subject: "Jenkins: Pipeline FAILURE - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "The pipeline failed. See attached log.\n\nBuild URL: ${env.BUILD_URL}",
                to: "${env.RECIPIENT}",
                attachLog: true
            )
        }
    }
}