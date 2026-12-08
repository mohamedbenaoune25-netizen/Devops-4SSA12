pipeline {
    agent any

    stages {
        stage('GIT') {
            steps {
                git branch: 'main', url: 'https://github.com/mohamedbenaoune25-netizen/Devops-4SSA12.git'
            }
        }

        stage('Build') {
            steps {
                dir('backend') {
                    sh 'mvn clean compile'
                }
            }
        }

        stage('Tests') {
            steps {
                dir('backend') {
                    sh 'mvn test'
                }
            }
        }

        stage('SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Création du livrable') {
            steps {
                dir('backend') {
                    sh 'mvn package -DskipTests'
                }
                archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
            }
        }

        stage('Création de l\'image Docker') {
            steps {
                dir('backend') {
                    sh 'docker build -t mohamed5012/studentmang-app:latest .'
                }
            }
        }

        stage('Push de l\'image sur Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push mohamed5012/studentmang-app:latest
                        docker logout
                    '''
                }
            }
        }
    }
}
