pipeline {
    agent { label 'linux' }

    environment {
        APP_NAME    = 'jenkins-demo'
        BUILD_TAG   = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo "Branch: ${env.GIT_BRANCH}"
                echo "Commit: ${env.GIT_COMMIT}"
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'npm test'
                    }
                }
                stage('Lint') {
                    steps {
                        sh 'npm run lint'
                    }
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        echo "Running SonarQube analysis..."
                        # Для реального проєкту:
                        # npx sonar-scanner \
                        #   -Dsonar.projectKey=${APP_NAME} \
                        #   -Dsonar.sources=. \
                        #   -Dsonar.host.url=${SONAR_HOST_URL}
                    '''
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t ${APP_NAME}:${BUILD_TAG} .
                    docker images | grep ${APP_NAME}
                    echo "Image ${APP_NAME}:${BUILD_TAG} built successfully"
                '''
            }
        }

        stage('Deploy Staging') {
            steps {
                sh '''
                    # Зупинити попередній контейнер якщо є
                    docker rm -f ${APP_NAME}-staging 2>/dev/null || true
                    # Запустити новий
                    docker run -d --name ${APP_NAME}-staging \
                      -p 3001:3000 ${APP_NAME}:${BUILD_TAG}
                    echo "Deployed to staging on port 3001"
                '''
            }
        }

        stage('Deploy Production') {
            when { branch 'main' }
            input {
                message 'Deploy to production?'
                ok 'Deploy'
            }
            steps {
                sh '''
                    docker rm -f ${APP_NAME}-production 2>/dev/null || true
                    docker run -d --name ${APP_NAME}-production \
                      -p 3000:3000 ${APP_NAME}:${BUILD_TAG}
                    echo "Deployed to production on port 3000"
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline #${BUILD_NUMBER} completed successfully!"
        }
        failure {
            echo "❌ Pipeline #${BUILD_NUMBER} failed!"
        }
        always {
            echo "Build URL: ${BUILD_URL}"
            // Очищення workspace
            cleanWs()
        }
    }
}
