
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"

        PATH = "/Users/diganthk/.docker/bin:/Applications/Docker.app/Contents/Resources/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"

        PYTHON = "/Library/Frameworks/Python.framework/Versions/3.14/bin/python3"

        DOCKER = "/Users/diganthk/.docker/bin/docker"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                sh "${PYTHON} app.py"
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                sh "${DOCKER} build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                sh "${DOCKER} push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
            echo "Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        }

        failure {
            echo "Pipeline failed! Check Console Output."
        }
    }
}
