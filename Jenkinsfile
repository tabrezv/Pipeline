pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Compiling project...'
                
            }
        }

        stage('Package') {
            steps {
                echo 'Creating JAR file...'
                
            }
        }
    }

    post {
        success {
            echo '✅ Build and Packaging Successful!'
        }
        failure {
            echo '❌ Pipeline Failed!'
        }
    }
}