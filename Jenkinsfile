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
                        aws sts get-caller-identity
                    '''
                }
            }
        }
    }
}
