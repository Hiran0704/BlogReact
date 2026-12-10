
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
                    echo "Docker and AWS CLI are available."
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
    }

    post {
        success {
            echo 'SUCCESS: Checkout, source verification, Docker builds, Trivy scans, SonarQube Quality Gate and ECR pushes completed.'
        }

        failure {
            echo 'FAILURE: Pipeline stopped. Check the failed stage and console output.'
        }

        always {
            echo 'BlogReact CI/CD pipeline execution finished.'
        }
    }
}
