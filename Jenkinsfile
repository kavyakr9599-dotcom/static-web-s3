pipeline {
    agent any

    tools {
        nodejs 'NodeJS-18'
    }

    environment {
        AWS_REGION = 'us-east-1'
        S3_BUCKET = 'static-website-bucket-29'
    }

    stages {

        stage('Checkout') {
            steps {
             git branch: 'main',
             url: 'https://github.com/kavyakr9599-dotcom/static-web-s3.git'

            }
        }

        stage('Build') {
            steps {
                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('Deploy') {
            steps {

                withAWS(credentials: 'aws-creds',
                        region: "${AWS_REGION}") {

                    sh """
                        aws configure set aws_access_key_id \$AWS_ACCESS_KEY_ID
                        aws configure set aws_secret_access_key \$AWS_SECRET_ACCESS_KEY
                        aws configure set region \$AWS_REGION

                        aws s3 sync dist/ s3://\$S3_BUCKET/ --delete
                    """
                }
            }
        }
    }

    post {

        success {
            echo 'Website deployed successfully'
        }

        failure {
            echo 'Deployment failed'
        }
    }
}