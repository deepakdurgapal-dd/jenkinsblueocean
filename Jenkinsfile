pipeline {
  agent any
  stages {
    stage('build') {
      steps {
        sh '''pwd
date'''
      }
    }

    stage('test') {
      parallel {
        stage('test') {
          steps {
            echo 'test step'
          }
        }

        stage('test1') {
          steps {
            echo 'testpar'
          }
        }

      }
    }

    stage('deploy') {
      steps {
        echo 'deploy stage'
        sh 'sleep 13'
      }
    }

  }
}