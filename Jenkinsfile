pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_NAME = 'petclinic'
        CONTAINER_NAME = 'petclinic-app'
        APP_PORT = '8081'
    }

    stages {
        stage('Build et tests') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw -B clean verify'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Image Docker') {
            steps {
                sh 'docker build -t "$IMAGE_NAME:$BUILD_NUMBER" .'
            }
        }

        stage('Deploiement') {
            steps {
                sh 'docker rm -f "$CONTAINER_NAME" || true'
                sh 'docker run -d --name "$CONTAINER_NAME" -p "$APP_PORT:8080" "$IMAGE_NAME:$BUILD_NUMBER"'
            }
        }

        stage('Verification') {
            steps {
                sh 'curl -sf --retry 20 --retry-delay 3 --retry-all-errors "host.docker.internal:$APP_PORT/" > /dev/null'
                echo "Application disponible sur le port ${env.APP_PORT}"
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'target/*.jar'
        }
        failure {
            echo 'Le pipeline a echoue'
        }
    }
}
