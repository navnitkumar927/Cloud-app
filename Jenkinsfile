pipeline {
    agent any

    stages {
        stage('Debug AWS') {
            steps {
                sh '''
                    aws --version
                    echo "Testing AWS CLI..."
                    aws sts get-caller-identity || true
                '''
            }
        }
    }
}
