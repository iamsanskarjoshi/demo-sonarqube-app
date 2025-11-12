pipeline {
  agent any

  environment {
    // SONAR_TOKEN should be added in Jenkins as a Secret text credential with ID 'sonar-token'
    SONAR_HOST_URL = 'http://sonarqube:9000'
    SONAR_TOKEN_CREDENTIAL_ID = 'sonar-token'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Install') {
      steps {
        sh 'npm ci'
      }
    }

    stage('Test') {
      steps {
        sh 'npm test'
      }
      post {
        always {
          junit allowEmptyResults: true, testResults: 'test-results.xml'
        }
      }
    }

    stage('SonarQube Analysis') {
      steps {
        withCredentials([string(credentialsId: env.SONAR_TOKEN_CREDENTIAL_ID, variable: 'SONAR_TOKEN')]) {
          // Use SonarScanner Docker image to run analysis so Jenkins doesn't need scanner installed globally
          sh "docker run --rm -e SONAR_HOST_URL=${env.SONAR_HOST_URL} -e SONAR_LOGIN=${SONAR_TOKEN} -v \"${WORKSPACE}:/usr/src\" -w /usr/src sonarsource/sonar-scanner-cli"
        }
      }
    }
  }

  post {
    always {
      archiveArtifacts artifacts: 'coverage/**', allowEmptyArchive: true
    }
  }
}
