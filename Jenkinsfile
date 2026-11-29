
pipeline {
    agent { label 'built-in' }

    options {
        skipDefaultCheckout(true)
    }

    environment {
        IMAGE = "sangavi17/libraryimage"
        TAG = "v${BUILD_NUMBER}"
        DOCKER_CONFIG = "${WORKSPACE}/.docker-auth"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x
                        mkdir -p "$DOCKER_CONFIG"
                        chmod 700 "$DOCKER_CONFIG"

                        echo "$DOCKER_PASSWORD" | docker login \
                            -u "$DOCKER_USERNAME" \
                            --password-stdin
                    '''
                }
            }
        }

        stage('Build Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE}:${TAG} .
                '''
            }
        }

        stage('Push Image') {
            steps {
                sh '''
                    docker push ${IMAGE}:${TAG}
                '''
            }
        }

        stage('Verify Secret') {
            steps {
                sh '''
                    kubectl get secret library-secret
                '''
            }
        }

        stage('Deploy Kubernetes') {
            steps {
                sh '''
                    kubectl apply -f k8s/configmap.yaml
                    kubectl apply -f k8s/service.yaml
                    kubectl apply -f k8s/ingress.yaml
                '''
            }
        }

        stage('Update Image') {
            steps {
                sh '''
                    kubectl set image --local \
                        -f k8s/deployment.yaml \
                        library-container=${IMAGE}:${TAG} \
                        -o yaml | kubectl apply -f -
                '''
            }
        }

        stage('Rollout Status') {
            steps {
                sh '''
                    kubectl rollout status deployment/library-deployment \
                        --timeout=5m
                '''
            }
        }

        stage('Verification') {
            steps {
                sh '''
                    kubectl get deployments
                    kubectl get pods -o wide
                    kubectl get svc
                    kubectl get ingress
                '''
            }
        }
    }

    post {
        success {
            echo "Deployment successful: ${IMAGE}:${TAG}"
        }

        failure {
            echo "Deployment failed"
        }

        always {
            sh '''
                docker logout || true
                rm -rf "$DOCKER_CONFIG"
            '''
        }
    }
}
