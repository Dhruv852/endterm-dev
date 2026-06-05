pipeline{
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the Docker image...'
                sh 'docker build -t my-python-app .'
            }
        }
        stage('Run') {
            steps {
                echo 'Running the Docker container...'
                sh 'docker run --rm my-python-app'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                echo 'Tests passed successfully!' // Replace with actual test commands
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                echo 'Deployed successfully!' // Replace with actual deployment commands
            }
        }
    }
}