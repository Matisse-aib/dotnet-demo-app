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
        sh 'docker compose ps'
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

                ssh "${SSH_OPTIONS[@]}" "$TARGET" \
                    "cd /opt/todoapp && docker compose -f docker-compose.production.yml up -d"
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
                    "$SSH_USER@192.0.2.10" \
                    "cd /opt/todoapp && docker compose -f docker-compose.production.yml ps"
            '''
        }
    }
}