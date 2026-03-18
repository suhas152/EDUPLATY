pipeline {
    agent any

    environment {
        DOCKERHUB_CREDS = credentials('dockerhub-credentials')
        DOCKERHUB_USER  = "${DOCKERHUB_CREDS_USR}"
        BACKEND_IMAGE   = "${DOCKERHUB_CREDS_USR}/eduplaty-backend"
        FRONTEND_IMAGE  = "${DOCKERHUB_CREDS_USR}/eduplaty-frontend"
        KUBECONFIG_CRED = credentials('kubeconfig')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        // ── BACKEND ──────────────────────────────────────────────
        stage('Build Backend') {
            steps {
                dir('EDUPLATY') {
                    sh 'mvn clean package -DskipTests -B'
                }
            }
        }

        stage('Test Backend') {
            steps {
                dir('EDUPLATY') {
                    sh 'mvn test -B'
                }
            }
            post {
                always {
                    junit 'EDUPLATY/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Docker Build & Push Backend') {
            steps {
                dir('EDUPLATY') {
                    sh """
                        docker build -t ${BACKEND_IMAGE}:${BUILD_NUMBER} -t ${BACKEND_IMAGE}:latest .
                        echo ${DOCKERHUB_CREDS_PSW} | docker login -u ${DOCKERHUB_CREDS_USR} --password-stdin
                        docker push ${BACKEND_IMAGE}:${BUILD_NUMBER}
                        docker push ${BACKEND_IMAGE}:latest
                    """
                }
            }
        }

        // ── FRONTEND ─────────────────────────────────────────────
        stage('Build Frontend') {
            steps {
                dir('EDU-FRONTEND') {
                    sh 'npm ci && npm run build'
                }
            }
        }

        stage('Docker Build & Push Frontend') {
            steps {
                dir('EDU-FRONTEND') {
                    sh """
                        docker build -t ${FRONTEND_IMAGE}:${BUILD_NUMBER} -t ${FRONTEND_IMAGE}:latest .
                        docker push ${FRONTEND_IMAGE}:${BUILD_NUMBER}
                        docker push ${FRONTEND_IMAGE}:latest
                    """
                }
            }
        }

        // ── DEPLOY TO KUBERNETES ──────────────────────────────────
        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        kubectl apply -f k8s/namespace.yaml
                        kubectl apply -f k8s/mysql/
                        kubectl apply -f k8s/backend/
                        kubectl apply -f k8s/frontend/

                        # Update images to the exact build number (forces rolling update)
                        kubectl set image deployment/eduplaty-backend \
                            eduplaty-backend=${BACKEND_IMAGE}:${BUILD_NUMBER} \
                            -n eduplaty

                        kubectl set image deployment/eduplaty-frontend \
                            eduplaty-frontend=${FRONTEND_IMAGE}:${BUILD_NUMBER} \
                            -n eduplaty

                        # Wait for rollout
                        kubectl rollout status deployment/eduplaty-backend -n eduplaty --timeout=120s
                        kubectl rollout status deployment/eduplaty-frontend -n eduplaty --timeout=120s
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Deployment successful — build #${BUILD_NUMBER}"
        }
        failure {
            echo "Pipeline failed — check logs above"
        }
        always {
            sh 'docker logout || true'
        }
    }
}
