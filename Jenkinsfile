properties([disableConcurrentBuilds()])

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
        sh '''
            docker compose ps
            curl --fail --retry 10 --retry-connrefused --retry-all-errors --max-time 10 \
                --retry-delay 2 -sS -o /dev/null \
                http://172.16.0.10:8082/
        '''
    }

    stage('Deploy Production') {
        withCredentials([sshUserPrivateKey(
            credentialsId: 'jenkins-deploy-ssh',
            keyFileVariable: 'SSH_KEY',
            usernameVariable: 'SSH_USER'
        )]) {
            sh '''#!/bin/bash
                set -euo pipefail

                SSH_OPTIONS=(-i "$SSH_KEY"
                    -o BatchMode=yes
                    -o StrictHostKeyChecking=yes
                    -o UserKnownHostsFile=/opt/jenkins/known_hosts)

                TARGET="$SSH_USER@192.0.2.10"

                docker tag dotnetpipeline-todoapp dotnet-demo-app:production

                docker save dotnet-demo-app:production | \
                    ssh "${SSH_OPTIONS[@]}" "$TARGET" "docker load"

                scp "${SSH_OPTIONS[@]}" docker-compose.production.yml \
                    "$TARGET:/opt/todoapp/"

                ssh "${SSH_OPTIONS[@]}" "$TARGET" '
                    set -e
                    cd /opt/todoapp

                    docker compose -f docker-compose.production.yml up -d --force-recreate todoapp1

                    curl --fail --retry 15 --retry-connrefused --retry-all-errors --max-time 10 \
                        --retry-delay 2 -sS -o /dev/null \
                        http://127.0.0.1:8081/

                    echo "TodoApp 1 initialized successfully"

                    docker compose -f docker-compose.production.yml up -d --force-recreate todoapp2 todoapp3
                '
            '''
        }
    }

    stage('Verify Production') {
        withCredentials([sshUserPrivateKey(
            credentialsId: 'jenkins-deploy-ssh',
            keyFileVariable: 'SSH_KEY',
            usernameVariable: 'SSH_USER'
        )]) {
            sh '''
                ssh -i "$SSH_KEY" \
                    -o BatchMode=yes \
                    -o StrictHostKeyChecking=yes \
                    -o UserKnownHostsFile=/opt/jenkins/known_hosts \
                    "$SSH_USER@192.0.2.10" '
                        set -e
                        cd /opt/todoapp

                        docker compose -f docker-compose.production.yml ps

                        for port in 8081 8082 8083; do
                            curl --fail --retry 15 --retry-connrefused --retry-all-errors --max-time 10 \
                                --retry-delay 2 -sS -o /dev/null \
                                http://127.0.0.1:$port/

                            echo "Backend $port: HTTP verification successful"
                        done
                    '
            '''
        }
    }
}
