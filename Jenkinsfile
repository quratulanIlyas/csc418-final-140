pipeline {
    agent any

    environment {
        APP_NAME = 'shopcalc-140'
        IMAGE    = "shopcalc-140:${BUILD_NUMBER}"
        REG_NO   = 'SP23-BSE-140'
        APP_PORT = '8140'
    }

    options {
        skipDefaultCheckout()
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { sh 'mvn -B clean compile' }
        }
        stage('Test') {
            steps { sh 'mvn -B test' }
            post {
                always { junit 'target/surefire-reports/*.xml' }
            }
        }
        stage('Package') {
            steps {
                sh 'mvn -B -DskipTests package'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }
        stage('Docker Build') {
            steps { sh 'docker build -t $IMAGE .' }
        }
        stage('Approve Deploy') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: "Approve deploy of ${IMAGE} to port ${APP_PORT}?", ok: 'Deploy'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f $APP_NAME || true
                    docker run -d --name $APP_NAME -p ${APP_PORT}:8080 \
                      -e REG_NO=$REG_NO $IMAGE
                '''
            }
        }
        stage('Smoke Test') {
            steps {
                sh '''
                    sleep 5
                    curl -fsS http://localhost:${APP_PORT}/score?x=5 | grep -x 45
                    curl -fsS http://localhost:${APP_PORT}/score?x=0 | grep -x 10
                '''
            }
        }
    }

    post {
        success { echo "SUCCESS: ${IMAGE} deployed on port ${APP_PORT}" }
        failure { echo 'FAILED: check the red stage log' }
        always  { sh 'docker image prune -f || true' }
    }
}
