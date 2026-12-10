
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 25, unit: 'MINUTES')
    }

    environment {
        FRONTEND_IMAGE = 'blogreact-frontend'
        BACKEND_IMAGE  = 'blogreact-backend'

        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '058264317649'
        ECR_REGISTRY = '058264317649.dkr.ecr.ap-south-1.amazonaws.com'

        EKS_CLUSTER = 'blog-eks'
        K8S_NAMESPACE = 'default'
    }

    stages {

        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Hiran0704/BlogReact.git'
            }
        }

        stage('Verify Source') {
            steps {
                sh '''
                    set -e
                    test -f frontend/package.json
                    test -f frontend/Dockerfile
                    test -f backend/package.json
                    test -f backend/Dockerfile
                    test -f database/init.sql
                    echo "Source verification successful."
                '''
            }
        }

        stage('Check Docker Environment') {
            steps {
                sh '''
                    set -e
                    docker --version
                    docker info
                    aws --version
                    kubectl version --client
                    echo "Docker, AWS CLI and kubectl are available."
                '''
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    set -e

                    echo "Building frontend image..."
                    docker build --pull --no-cache \
                        -t ${FRONTEND_IMAGE}:${BUILD_NUMBER} ./frontend

                    echo "Building backend image..."
                    docker build --pull --no-cache \
                        -t ${BACKEND_IMAGE}:${BUILD_NUMBER} ./backend

                    echo "Verifying images..."
                    docker image inspect ${FRONTEND_IMAGE}:${BUILD_NUMBER}
                    docker image inspect ${BACKEND_IMAGE}:${BUILD_NUMBER}

                    echo "Both Docker images built successfully."
                '''
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    set -e

                    echo "Scanning backend image..."
                    /usr/local/bin/trivy --config "" image \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        ${BACKEND_IMAGE}:${BUILD_NUMBER}

                    echo "Scanning frontend image..."
                    /usr/local/bin/trivy --config "" image \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        ${FRONTEND_IMAGE}:${BUILD_NUMBER}

                    echo "Both Docker images passed Trivy scanning."
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        set -e
                        sonar-scanner \
                            -Dsonar.projectKey=BlogReact \
                            -Dsonar.projectName=BlogReact \
                            -Dsonar.sources=backend,frontend \
                            -Dsonar.sourceEncoding=UTF-8
                    '''
                }
            }
        }

        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Push Images to Amazon ECR') {
            steps {
                sh '''
                    set -e

                    echo "Authenticating with Amazon ECR..."

                    aws ecr get-login-password \
                        --region ${AWS_REGION} |
                        docker login \
                        --username AWS \
                        --password-stdin ${ECR_REGISTRY}

                    echo "Tagging frontend image..."
                    docker tag ${FRONTEND_IMAGE}:${BUILD_NUMBER} \
                        ${ECR_REGISTRY}/blog-frontend:${BUILD_NUMBER}

                    echo "Tagging backend image..."
                    docker tag ${BACKEND_IMAGE}:${BUILD_NUMBER} \
                        ${ECR_REGISTRY}/blog-backend:${BUILD_NUMBER}

                    echo "Pushing frontend image..."
                    docker push ${ECR_REGISTRY}/blog-frontend:${BUILD_NUMBER}

                    echo "Pushing backend image..."
                    docker push ${ECR_REGISTRY}/blog-backend:${BUILD_NUMBER}

                    echo "Both images pushed successfully to ECR."
                '''
            }
        }

        stage('Deploy to Amazon EKS') {
            steps {
                sh '''
                    set -e

                    echo "Configuring EKS access..."
                    aws eks update-kubeconfig \
                        --region ${AWS_REGION} \
                        --name ${EKS_CLUSTER}

                    echo "Verifying Kubernetes access..."
                    kubectl get nodes

                    echo "Configuring backend CORS..."
                    kubectl set env deployment/backend \
                        CORS_ORIGIN=http://ace3a044130d247e1907f9eb70e7c9fc-2115402894.ap-south-1.elb.amazonaws.com \
                         -n ${K8S_NAMESPACE}

                    echo "Deploying backend image..."
                    kubectl set image deployment/backend \
                        backend=${ECR_REGISTRY}/blog-backend:${BUILD_NUMBER} \
                        -n ${K8S_NAMESPACE}

                    echo "Deploying frontend image..."
                    kubectl set image deployment/frontend \
                        frontend=${ECR_REGISTRY}/blog-frontend:${BUILD_NUMBER} \
                        -n ${K8S_NAMESPACE}

                    echo "Waiting for backend rolling update..."
                    kubectl rollout status deployment/backend \
                        -n ${K8S_NAMESPACE} --timeout=180s

                    echo "Waiting for frontend rolling update..."
                    kubectl rollout status deployment/frontend \
                        -n ${K8S_NAMESPACE} --timeout=180s

                    echo "Checking application pods..."
                    kubectl get pods -n ${K8S_NAMESPACE}

                    echo "Verifying backend service endpoints..."
                    BACKEND_ENDPOINTS=$(kubectl get endpoints backend \
                        -n ${K8S_NAMESPACE} \
                        -o jsonpath='{.subsets[*].addresses[*].ip}')

                    if [ -z "$BACKEND_ENDPOINTS" ]; then
                        echo "ERROR: Backend has no ready service endpoints."
                        exit 1
                    fi

                    echo "Backend endpoints: $BACKEND_ENDPOINTS"

                    echo "Checking frontend LoadBalancer..."
                    FRONTEND_LB=$(kubectl get service frontend \
                        -n ${K8S_NAMESPACE} \
                        -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

                    if [ -z "$FRONTEND_LB" ]; then
                        echo "ERROR: Frontend LoadBalancer hostname unavailable."
                        exit 1
                    fi

                    echo "Frontend URL: http://${FRONTEND_LB}"

                    curl -fsS --retry 10 --retry-delay 5 \
                        --retry-connrefused \
                        "http://${FRONTEND_LB}" \
                        -o /dev/null

                    echo "Frontend HTTP health check successful."
                    echo "EKS deployment and validation completed."
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Build, Trivy, SonarQube Quality Gate, ECR push and EKS deployment completed.'
        }

        failure {
            echo 'FAILURE: Pipeline stopped. Check the failed stage and console output.'
        }

        always {
            echo 'BlogReact CI/CD pipeline execution finished.'
        }
    }
}
