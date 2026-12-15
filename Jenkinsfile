pipeline {
  agent any
  triggers {
    githubPush()
  }
  stages {
    stage ('hello') {
      steps {
        echo 'webhook is working ! this is feature branch'
      }
    }
  }
}
