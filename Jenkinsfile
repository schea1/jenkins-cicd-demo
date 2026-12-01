pipeline {
    agent any
    environment {
        WEBEX_TOKEN = credentials('webex-bot-token')
        WEBEX_ROOM_ID = 'Y2lzY29zcGFyazovL3VybjpURUFNOnVzLXdlc3QtMl9yL1JPT00vNjBhMzE5MzAtZWRhZS0xMWYxLTg5NTgtNTczMGE4NjAwMzJi'
    }
    stages {
        stage('Build & Test') {
            steps {
                sh 'python3 -m unittest discover -v'
            }
        }
    }
    post {
        success {
            sh '''
                curl -X POST https://webexapis.com/v1/messages \\
                  -H "Authorization: Bearer ${WEBEX_TOKEN}" \\
                  -H "Content-Type: application/json" \\
                  -d "{\\"roomId\\": \\"${WEBEX_ROOM_ID}\\", \\"text\\": \\"✅ Build #${BUILD_NUMBER} SUCCEEDED for ${JOB_NAME}\\"}"
            '''
        }
        failure {
            sh '''
                curl -X POST https://webexapis.com/v1/messages \\
                  -H "Authorization: Bearer ${WEBEX_TOKEN}" \\
                  -H "Content-Type: application/json" \\
                  -d "{\\"roomId\\": \\"${WEBEX_ROOM_ID}\\", \\"text\\": \\"❌ Build #${BUILD_NUMBER} FAILED for ${JOB_NAME}\\"}"
            '''
        }
    }
}
