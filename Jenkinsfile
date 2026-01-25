pipeline {
    agent any

    tools {
        jdk 'jdk17'
        maven 'maven3'
    }

    environment {
        DOCKER_REGISTRY = 'docker.io'
        IMAGE_NAME = 'ahsan98/ekart'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/ahsan598/ekart-springboot-automation.git'
            }
        }
        stage('Code Compile') {
            steps {
                sh "mvn clean compile"
            }
        }
        stage('Unit Tests') {
            steps {
                sh "mvn test -DskipTests=true"
            }
        }
        stage('Sonarqube') {
            steps {
                withSonarQubeEnv('sonar-server'){
                    sh ''' $SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=Shopping-Cart \
                    -Dsonar.java.binaries=. \
                    -Dsonar.projectKey=Shopping-Cart '''
                }
            }
        }
        stage('OWASP Dependency Check') {
            steps {
                dependencyCheck additionalArguments: '--scan ./', odcInstallation: 'DC'
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }
        stage('Build Artifact') {
            steps {
                sh "mvn package -DskipTests=true"
            }
        }
        stage('Nexus Upload') {
            steps {
                withMaven(globalMavenSettingsConfig: 'global-maven', traceability: true)  {
                    sh "mvn deploy -DskipTests=true"
                }
            }
        }
        stage('Docker Build & Tag') {
            steps {
                script {
                    sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -f docker/Dockerfile ."
                    sh "docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest"
                }
            }
        }
        stage('Trivy Scan') {
            steps {
                script {
                    sh "trivy image --format table -o trivy-image-report.html ${IMAGE_NAME}:${BUILD_NUMBER}"
                }
            }
        }
        stage('Push to Registry') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'docker-cred', url: "https://${DOCKER_REGISTRY}") {
                        sh "docker push ${IMAGE_NAME}:latest"
                    }
                }
            }
        }
        stage('Deploy To Kind') {
            steps {
               sh '''
                    kubectl config use-context dev-cluster
                    kubectl apply -f manifest/deployment-service.yaml -n dev
                  '''
            }
        }
        stage('Verify the Deployment') {
            steps {
               sh '''
                    kubectl get pods -n dev
                    kubectl get svc -n dev
                  '''
            }
        }
    }
    post {
        always {
            cleanWs()
        }
    }
}
