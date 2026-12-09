
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        FRONTEND_IMAGE = 'blogreact-frontend'
        BACKEND_IMAGE = 'blogreact-backend'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Hiran0704/BlogReact.git'
            }
        }

        stage('Verify Source') {
            steps {
                sh '''
                    test -f frontend/package.json
                    test -f backend/package.json
                    test -f database/init.sql
                    echo "Source verification successful."
                '''
            }
        }

        stage('Check Docker Environment') {
            steps {
                sh '''
                    docker --version
                    docker info
                    echo "Docker is available to Jenkins."
                '''
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    echo "Building frontend image..."
                    docker build -t ${FRONTEND_IMAGE}:${BUILD_NUMBER} ./frontend

                    echo "Building backend image..."
                    docker build -t ${BACKEND_IMAGE}:${BUILD_NUMBER} ./backend

                    echo "Verifying Docker images..."
                    docker images | grep blogreact

                    echo "Both Docker images built successfully."
                '''
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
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
    }

    post {
        success {
            echo 'Jenkins CI, Docker builds and Trivy scans completed successfully.'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}

                    
                
