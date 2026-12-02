node {
    stage('Checkout') {
        checkout scm
    }

    stage('Build') {
        sh 'docker compose build'
    }

    stage('Test') {
        try {
            sh '''
                docker compose -p todo-test-${BUILD_NUMBER} \
                    -f docker-compose.test.yml up \
                    --build \
                    --abort-on-container-exit \
                    --exit-code-from tests
            '''
        } finally {
            sh '''
                docker compose -p todo-test-${BUILD_NUMBER} \
                    -f docker-compose.test.yml down \
                    --volumes --remove-orphans
            '''
        }
    }

    stage('Deploy Staging') {
        sh 'docker compose up -d'
    }

    stage('Verify Staging') {
        sh 'docker compose ps'
    }
}