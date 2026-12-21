pipeline {
    agent any

    environment {
        PATH = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
    }

    stages {

        stage('1.checkout') {
            steps {
                checkout scm
            }
        }

        stage('2. application build') {
            steps {
                echo 'Verifying Python syntax...'

                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m py_compile app.py'
            }
        }

        stage('3.build and tagged image') {
            steps {
                echo 'Building Docker image...'

                bat '''
                    where docker
                    docker --version
                    docker build -t localhost:5000/student-demo-app:%BUILD_NUMBER% -t localhost:5000/student-demo-app:latest .
                '''
            }
        }

        stage('4. push image') {
            steps {
                echo 'Pushing Docker image...'

                bat '''
                    docker push localhost:5000/student-demo-app:%BUILD_NUMBER%
                    docker push localhost:5000/student-demo-app:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
