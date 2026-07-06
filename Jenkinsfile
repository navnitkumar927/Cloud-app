pipeline {
    agent any

    stages {
        stage('Test AWS Credentials') {
            steps {
                withCredentials([
                    [$class: 'AmazonWebServicesCredentialsBinding',
                     credentialsId: 'aws-cred']
                ]) {
                    sh '''
                        echo "Testing AWS credentials from Jenkins..."
                        aws sts get-caller-identity
                    '''
                }
            }
        }
    }
}
