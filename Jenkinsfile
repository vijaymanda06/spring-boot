pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'spring-boot-app'
        DOCKER_TAG = "${env.BUILD_NUMBER}"
        SONAR_PROJECT_KEY = 'spring-boot-app'
        HELM_RELEASE_NAME = 'spring-boot-app'
        HELM_CHART_PATH = './helm'
        TEST_NAMESPACE = 'test'
        PROD_NAMESPACE = 'prod'
        ARGOCD_SERVER = 'argocd-server.argocd.svc'
    }

    tools {
        maven 'Maven'
        jdk 'JDK17'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh "mvn sonar:sonar \
                        -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                        -Dsonar.java.binaries=target/classes"
                }
                timeout(time: 2, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        stage('Deploy to Test') {
            steps {
                script {
                    // Deploy using Helm
                    sh """
                        helm upgrade --install ${HELM_RELEASE_NAME} ${HELM_CHART_PATH} \
                            --namespace ${TEST_NAMESPACE} \
                            --set image.tag=${DOCKER_TAG} \
                            --create-namespace \
                            --wait
                    """
                }
            }
        }

        stage('User Acceptance Tests') {
            steps {
                // Run Selenium tests
                sh 'mvn verify -Pintegration-tests'
            }
        }

        stage('Deploy to Production') {
            steps {
                script {
                    // Update ArgoCD application
                    withCredentials([string(credentialsId: 'argocd-token', variable: 'ARGOCD_TOKEN')]) {
                        sh """
                            argocd app set ${HELM_RELEASE_NAME}-prod \
                                --helm-set image.tag=${DOCKER_TAG} \
                                --auth-token ${ARGOCD_TOKEN} \
                                --server ${ARGOCD_SERVER}
                            
                            argocd app sync ${HELM_RELEASE_NAME}-prod \
                                --auth-token ${ARGOCD_TOKEN} \
                                --server ${ARGOCD_SERVER}
                        """
                    }
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}