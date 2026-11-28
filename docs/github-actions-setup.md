# Simple GitHub Actions Setup for AWS Lambda Deploy

This document explains how to configure automatic application deployment to AWS Lambda using GitHub Actions (simplified version for test environment).

## GitHub Secrets Configuration

Go to your repository settings on GitHub: `Settings > Secrets and variables > Actions`

### Required Secrets

Configure these secrets (all of the ones referenced by `.github/workflows/ci-cd.yml`):

#### AWS Credentials
- `AWS_ACCESS_KEY_ID`: AWS access key
- `AWS_SECRET_ACCESS_KEY`: AWS secret key
- `LAMBDA_EXECUTION_ROLE_ARN`: Lambda execution role ARN (used only when the function is created)

#### Networking (VPC)
- `LAMBDA_SUBNET_IDS`: subnet IDs for the function VPC configuration
- `LAMBDA_SECURITY_GROUP_ID`: security group ID for the function VPC configuration

#### Application Secrets
- `MYSQL_CONNECTION_STRING`: MySQL connection string
- `JWT_SECRET_KEY`: JWT secret key

## How It Works

### Trigger
- Build and test run on every push and pull request to `main`
- Deploy and release run **only** when the workflow is started manually (`workflow_dispatch`: Actions tab > CI/CD Pipeline > Run workflow)

### Process
1. Checkout code
2. Setup .NET 8
3. Install AWS Lambda Tools
4. Configure AWS credentials
5. Restore dependencies
6. Build and package application
7. Create or update the Lambda function with `--timeout 30 --memory-size 256`, the VPC configuration and the environment variables (`MYSQL_CONNECTION_STRING`, `JWT_SECRET_KEY`, `PROMOTIONAL_AMOUNT=80`)
8. Create a GitHub release

### Function Name
- Function will be created with name: `ArithmeticCalculatorUserApi`

## Quick AWS IAM Role Setup

Run this command to create the necessary role (replace `123456789012` with your Account ID):

```bash
# 1. Create trust-policy.json file
echo '{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}' > trust-policy.json

# 2. Create the role
aws iam create-role \
  --role-name ArithmeticCalculatorUserLambdaRole \
  --assume-role-policy-document file://trust-policy.json

# 3. Attach basic policy
aws iam attach-role-policy \
  --role-name ArithmeticCalculatorUserLambdaRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

# 4. Use this ARN in LAMBDA_EXECUTION_ROLE_ARN secret:
# arn:aws:iam::123456789012:role/ArithmeticCalculatorUserLambdaRole
```

## Example Secret Values

```
AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
LAMBDA_EXECUTION_ROLE_ARN=arn:aws:iam::123456789012:role/ArithmeticCalculatorUserLambdaRole
LAMBDA_SUBNET_IDS=subnet-0123456789abcdef0,subnet-0fedcba9876543210
LAMBDA_SECURITY_GROUP_ID=sg-0123456789abcdef0
MYSQL_CONNECTION_STRING=Server=localhost;Database=calculator;User=root;Password=password;
JWT_SECRET_KEY=my-super-secure-jwt-secret-key
```

## How to Deploy

1. Configure the 7 secrets on GitHub
2. Run the `CI/CD Pipeline` workflow manually from the Actions tab
3. Watch the deployment in repository `Actions`
4. The `ArithmeticCalculatorUserApi` function will be created/updated on AWS

## Troubleshooting

### Common Errors

1. **Role not found**: Check if the role ARN is correct in the secret
2. **Function timeout**: Deployed function is configured for 30 seconds (and 256 MB of memory) by the workflow
3. **Database connection error**: Check the connection string in the secret
4. **JWT error**: Check if the JWT key is configured properly

### Useful Commands

```bash
# Check if function was created
aws lambda get-function --function-name ArithmeticCalculatorUserApi

# View function logs
aws logs describe-log-groups --log-group-name-prefix /aws/lambda/ArithmeticCalculatorUserApi

# Build the deployment package locally
cd src/ArithmeticCalculatorUserApi.Presentation
dotnet lambda package --configuration Release
```

Done! Your application is now configured for manually triggered deployment to AWS Lambda.
