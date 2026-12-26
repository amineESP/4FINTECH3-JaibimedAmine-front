pipeline {
  agent any
  environment {
    IMAGE_FRONT = "aminejaibi/jaibimedamine-4fintech3-dev-ops-front:${BUILD_NUMBER}"
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Image Docker') {
      steps { sh 'docker build -t "$IMAGE_FRONT" .' }
    }
    stage('Push Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub',
            usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
          sh 'docker push "$IMAGE_FRONT"'
        }
      }
    }
    stage('Deploiement Kubernetes') {
      steps {
        sh 'sed "s|IMAGE_FRONT|$IMAGE_FRONT|" k8s/front.yaml | kubectl apply -f -'
        sh 'kubectl rollout status deployment/frontend --timeout=300s'
      }
    }
  }
  post {
    always { sh 'docker logout' }
  }
}
