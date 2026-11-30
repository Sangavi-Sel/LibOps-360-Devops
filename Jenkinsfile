
pipeline {
    agent { label 'built-in' }

    options {
        skipDefaultCheckout(true)
    }

    environment {
        IMAGE = "sangavi17/libraryimage"
        TAG = "v${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t ${IMAGE}:${TAG} .'
            }
        }

        stage('Push Image') {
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
                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKER_PASSWORD" | docker login \
                            -u "$DOCKER_USERNAME" --password-stdin

                        docker push ${IMAGE}:${TAG}

                        docker logout
                    '''

pipeline {
    agent { label 'built-in' }

    options {
        skipDefaultCheckout(true)
    }

    environment {
        IMAGE = "sangavi17/libraryimage"
        TAG = "v${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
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
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x

                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKER_PASSWORD" | docker login \
                            -u "$DOCKER_USERNAME" \
                            --password-stdin

                        docker push ${IMAGE}:${TAG}

                        docker logout
                    '''
                }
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

        stage('Configure HPA') {
            steps {
                sh '''
                    kubectl apply -f k8s/hpa.yaml
                    kubectl get hpa
                '''
            }
        }

        stage('Rollout Status') {
            steps {
                sh '''
                    kubectl rollout status \
                        deployment/library-deployment \
                        --timeout=5m
                '''
            }
        }

        stage('Verification') {
            steps {
                sh '''
                    kubectl get nodes
                    kubectl get deployments
                    kubectl get pods -o wide
                    kubectl get svc
                    kubectl get ingress

                    echo "Waiting for HPA metrics..."

                    kubectl wait \
                        --for=condition=ScalingActive \
                        hpa/library-hpa \
                        --timeout=120s

                    echo "Waiting for application pod metrics..."

                    for i in $(seq 1 12); do
                        if kubectl top pods -l app=library; then
                            kubectl get hpa
                            exit 0
                        fi

                        sleep 10
                    done

                    echo "ERROR: Pod metrics are unavailable"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo "Deployment successful: ${IMAGE}:${TAG}"
            echo "HPA autoscaling configured successfully"
            echo "LibOps-360 CI/CD Pipeline completed successfully"
        }

        failure {
            echo "Deployment failed or verification failed."
            echo "Check Jenkins console output."
        }
    }
}
