pipeline {
    agent any
    environment {
        DOCKER_IMAGE = 'my-java' // Docker image name
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Swatiambule9518/jenkins_assignment.git'
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    if (fileExists('Dockerfile')) {
                        sh "docker build -t ${env.DOCKER_IMAGE} ."
                    } else {
                        error "Dockerfile not found in the workspace."
                    }
                }
            }
        }

        stage('Docker Run (Optional)') {
            steps {
                sh "docker run --rm ${env.DOCKER_IMAGE}"
            }
        }
    }

    post {
        success {
            echo 'Java Application Docker Image Built Successfully'
        }
        failure {
            echo 'Docker Build or Run Failed'
        }
    }
}
