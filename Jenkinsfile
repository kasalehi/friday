pipeline {
    agent any

    parameters {
        string(name: 'STACK_NAME',       defaultValue: 'friday-s3-stack',  description: 'CloudFormation stack name')
        string(name: 'BUCKET_NAME',      defaultValue: '',                  description: 'S3 bucket name (leave blank for auto-generated)')
        choice(name: 'ENVIRONMENT',      choices: ['dev', 'staging', 'prod'], description: 'Deployment environment')
        string(name: 'AWS_REGION',       defaultValue: 'us-east-1',         description: 'AWS region')
        string(name: 'AWS_CREDENTIALS',  defaultValue: 'aws-credentials',   description: 'Jenkins AWS credentials ID')
    }

    environment {
        TEMPLATE_FILE = 's3-bucket.yml'
    }

    stages {
        stage('Ensure AWS CLI') {
            steps {
                sh '''
                    if command -v aws > /dev/null 2>&1; then
                        echo "AWS CLI already installed: $(aws --version)"
                    else
                        echo "AWS CLI not found. Installing..."
                        curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o /tmp/awscliv2.zip
                        unzip -q /tmp/awscliv2.zip -d /tmp/awscli
                        sudo /tmp/awscli/aws/install
                        rm -rf /tmp/awscliv2.zip /tmp/awscli
                        echo "AWS CLI installed: $(aws --version)"
                    fi
                '''
            }
        }

        stage('Validate Template') {
            steps {
                withAWS(credentials: params.AWS_CREDENTIALS, region: params.AWS_REGION) {
                    sh """
                        aws cloudformation validate-template \
                            --template-body file://${TEMPLATE_FILE}
                    """
                }
            }
        }

        stage('Deploy Stack') {
            steps {
                withAWS(credentials: params.AWS_CREDENTIALS, region: params.AWS_REGION) {
                    script {
                        def bucketParam = params.BUCKET_NAME?.trim()
                            ? "ParameterKey=BucketName,ParameterValue=${params.BUCKET_NAME}"
                            : "ParameterKey=BucketName,UsePreviousValue=false"

                        sh """
                            aws cloudformation deploy \
                                --stack-name ${params.STACK_NAME} \
                                --template-file ${TEMPLATE_FILE} \
                                --parameter-overrides \
                                    ${bucketParam} \
                                    ParameterKey=Environment,ParameterValue=${params.ENVIRONMENT} \
                                --capabilities CAPABILITY_NAMED_IAM \
                                --region ${params.AWS_REGION} \
                                --no-fail-on-empty-changeset
                        """
                    }
                }
            }
        }

        stage('Print Outputs') {
            steps {
                withAWS(credentials: params.AWS_CREDENTIALS, region: params.AWS_REGION) {
                    sh """
                        aws cloudformation describe-stacks \
                            --stack-name ${params.STACK_NAME} \
                            --region ${params.AWS_REGION} \
                            --query 'Stacks[0].Outputs' \
                            --output table
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Stack '${params.STACK_NAME}' deployed successfully in ${params.AWS_REGION}."
        }
        failure {
            echo "Deployment failed. Check the CloudFormation events for details."
        }
    }
}