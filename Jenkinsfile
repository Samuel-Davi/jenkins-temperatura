pipeline {
    agent any
    options { timestamps() }
    environment {
        BUILD_COMPOSE = 'docker/build/docker-compose.yml'
        TEST_COMPOSE  = 'docker/test/docker-compose.yml'
    }
    stages {
        stage('Build (container)') {
            steps {
                sh '''
                    export HOST_UID=$(id -u) HOST_GID=$(id -g)
                    docker compose -f "$BUILD_COMPOSE" up --exit-code-from build
                '''
            }
            post { always { sh 'docker compose -f "$BUILD_COMPOSE" down' } }
        }
        stage('Testes (container)') {
            steps {
                sh '''
                    export HOST_UID=$(id -u) HOST_GID=$(id -g)
                    docker compose -f "$TEST_COMPOSE" up --exit-code-from test
                '''
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                    sh 'docker compose -f "$TEST_COMPOSE" down'
                }
            }
        }
    }
}
