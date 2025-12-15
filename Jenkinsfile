pipeline {

  agent { label 'docker' }
 
  environment {
    DOCKERHUB_USER = 'ssuhasna'
    DOCKERHUB_REPO = 'flask-jinja-app'
    IMAGE = "${DOCKERHUB_USER}/${DOCKERHUB_REPO}"
    REGISTRY_CREDENTIALS = 'dockerhub-creds'
    K8S_NAMESPACE = 'flask-app'
    DEPLOYMENT = 'flask-jinja-app'
  }
  
  options {
    timestamps()
    ansiColor('xterm')
  }

  stages {
    stage ('Checkout') {
      steps {
        checkout scm
      }
    } 
  }
