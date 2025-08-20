pipeline {
  agent any

  environment {
    // change these two:
    DOCKERHUB_REPO = 'YOUR_DOCKERHUB_USERNAME/YOUR_REPO_NAME'
    // Auto-increment: uses Jenkins build number (safe and simple)
    VERSION = "0.1.${env.BUILD_NUMBER}"
    IMAGE = "${DOCKERHUB_REPO}:${VERSION}"
  }

  options { timestamps(); disableConcurrentBuilds() }

  // So GitHub webhook can trigger it
  triggers { githubPush() }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Build image') {
      steps {
        sh '''
          docker version
          docker build -t ${IMAGE} .
          docker tag ${IMAGE} ${DOCKERHUB_REPO}:latest
        '''
      }
    }

    stage('Push to Docker Hub') {
      steps {
        withCredentials([usernamePassword(
          credentialsId: 'dockerhub',      // create this in Jenkins (see below)
          usernameVariable: 'DH_USER',
          passwordVariable: 'DH_PASS'
        )]) {
          sh '''
            echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
            docker push ${IMAGE}
            docker push ${DOCKERHUB_REPO}:latest
            docker logout || true
          '''
        }
      }
    }

    // OPTIONAL: create a Git tag like v0.1.123 and push it.
    // Beware this can trigger another build. Enable only if you want Git tags.
    // stage('Tag repo (optional)') {
    //   when { expression { return env.BRANCH_NAME ==~ /.*main|master.*/ } }
    //   steps {
    //     withCredentials([usernamePassword(credentialsId: 'github', usernameVariable: 'GH_USER', passwordVariable: 'GH_TOKEN')]) {
    //       sh '''
    //         git config user.email "ci@jenkins"
    //         git config user.name "Jenkins CI"
    //         git tag -a v${VERSION} -m "Release v${VERSION}" || true
    //         git push https://${GH_USER}:${GH_TOKEN}@github.com/OWNER/REPO.git --tags
    //       '''
    //     }
    //   }
    // }

  }

  post {
    success {
      echo "Pushed tags: ${IMAGE} and ${DOCKERHUB_REPO}:latest"
    }
    always {
      sh 'docker image prune -f || true'
    }
  }
}
