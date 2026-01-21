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
            echo 'testing'
          }
        }

        stage('error') {
          steps {
            echo 'we doing test by test'
          }
        }

      }
    }

    stage('deploy') {
      parallel {
        stage('deploy') {
          steps {
            echo 'Deploy this'
          }
        }

        stage('error') {
          steps {
            sleep 30
          }
        }

      }
    }

  }
}