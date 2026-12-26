pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'fatimawaseemdevops/web-server'
        KUBE_CONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                script {
                    env.COMMITTER_EMAIL = sh(
                        script: "git log -1 --format='%ce'",
                        returnStdout: true
                    ).trim()

                    echo "Committer email detected: ${env.COMMITTER_EMAIL}"
                }
            }
        }

        stage('Update Alert Recipient') {
            steps {
                sh '''
                    sudo /usr/local/bin/update-alert-recipient.sh "$COMMITTER_EMAIL"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t ${DOCKER_IMAGE}:${BUILD_NUMBER} \
                    -t ${DOCKER_IMAGE}:latest .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker push ${DOCKER_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl --kubeconfig=${KUBE_CONFIG} \
                    set image deployment/web-server \
                    web=${DOCKER_IMAGE}:${BUILD_NUMBER}

                    kubectl --kubeconfig=${KUBE_CONFIG} \
                    rollout status deployment/web-server \
                    --timeout=180s
                '''
            }
        }

    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check the console output.'
        }
    }
}
