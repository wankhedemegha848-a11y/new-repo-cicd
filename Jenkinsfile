pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'YOUR_DOCKERHUB_USERNAME'
        IMAGE_BACKEND = "${DOCKERHUB_USER}/zay-backend"
        IMAGE_FRONTEND = "${DOCKERHUB_USER}/zay-frontend"
        K8S_NAMESPACE = 'zay-ecommerce'
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker build -t $IMAGE_BACKEND:$BUILD_NUMBER ./backend'
                sh 'docker build -t $IMAGE_FRONTEND:$BUILD_NUMBER ./frontend'
            }
        }

        stage('Push Images') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                      echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                      docker push "$IMAGE_BACKEND:$BUILD_NUMBER"
                      docker push "$IMAGE_FRONTEND:$BUILD_NUMBER"
                      docker tag "$IMAGE_BACKEND:$BUILD_NUMBER" "$IMAGE_BACKEND:latest"
                      docker tag "$IMAGE_FRONTEND:$BUILD_NUMBER" "$IMAGE_FRONTEND:latest"
                      docker push "$IMAGE_BACKEND:latest"
                      docker push "$IMAGE_FRONTEND:latest"
                      docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG_FILE')]) {
                    sh '''
                      export KUBECONFIG="$KUBECONFIG_FILE"
                      kubectl apply -f k8s/namespace.yaml
                      kubectl apply -f k8s/secret.yaml
                      kubectl apply -f k8s/mysql.yaml
                      kubectl apply -f k8s/backend.yaml
                      kubectl apply -f k8s/frontend.yaml
                      kubectl set image deployment/zay-backend backend="$IMAGE_BACKEND:$BUILD_NUMBER" -n "$K8S_NAMESPACE"
                      kubectl set image deployment/zay-frontend frontend="$IMAGE_FRONTEND:$BUILD_NUMBER" -n "$K8S_NAMESPACE"
                      kubectl rollout status deployment/zay-backend -n "$K8S_NAMESPACE" --timeout=180s
                      kubectl rollout status deployment/zay-frontend -n "$K8S_NAMESPACE" --timeout=180s
                    '''
                }
            }
        }
    }

    post {
        success { echo 'Zay E-Commerce deployment completed successfully.' }
        failure { echo 'Pipeline failed. Check the stage logs above.' }
    }
}
