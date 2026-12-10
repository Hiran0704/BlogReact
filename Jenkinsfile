
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        FRONTEND_IMAGE = 'blogreact-frontend'
        BACKEND_IMAGE  = 'blogreact-backend'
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
                    echo "Docker is available to Jenkins."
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
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                                -Dsonar.projectKey=BlogReact \
                                -Dsonar.projectName=BlogReact \
                                -Dsonar.sources=frontend,backend \
                                -Dsonar.exclusions=**/node_modules/**,**/dist/**,**/coverage/** \
                                -Dsonar.projectVersion=${BUILD_NUMBER}
                        """
                    }
                }
            }
        }

        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Checkout, source verification, Docker builds, Trivy scans, SonarQube analysis and Quality Gate completed.'
        }

        failure {
            echo 'FAILURE: Pipeline stopped. Check the failed stage and console output.'
        }

        always {
            echo 'BlogReact CI/CD pipeline execution finished.'
        }
    }
}
