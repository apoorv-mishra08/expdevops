pipeline {
  agent any
  stages {
    stage("Checkout") {
      steps { checkout scm }
    }
    stage("Build") {
      steps {
        sh "chmod +x build.sh && ./build.sh"
      }
    }
  }
  post {
    success { echo "Build OK" }
    failure { echo "Build failed" }
  }
}