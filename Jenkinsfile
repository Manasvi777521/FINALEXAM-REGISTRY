pipeline{
  agent any
  environment{
    REGISTRY="localhost:5000"
    IMAGE_NAME="student-demo-app"
  }
  stages{
    stage('1.checkout'){
      steps{
        checkout scm
      }
    }
    stage('2. application build'){
      steps{
        echo "Verifyiong python syntax.."
        bat ' "C:\\Users\\manasvi\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m py_compile app.py'
      }
    }
    stage('3.build and tagged image'){
      steps{
        echo "Building image tagged with build...."
        bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
      }
    }
    stage('4. push image'){
      steps{
        echo "pushing to registry..."
        bat "docker push  ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        bat "docker push  ${REGISTRY}/${IMAGE_NAME}:latest"
      }
    }
  }
  post{
    success{
      echo "pipeline successfully!image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} added to local registry"
    }
  }
}
