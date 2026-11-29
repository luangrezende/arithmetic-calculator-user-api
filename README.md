# Arithmetic Calculator User API

![Build Status](https://img.shields.io/github/actions/workflow/status/luangrezende/arithmetic-calculator-user-api/ci-cd.yml?branch=main&style=flat-square&logo=github)
![Version](https://img.shields.io/github/v/release/luangrezende/arithmetic-calculator-user-api?style=flat-square&logo=github)
![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square&logo=dotnet)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

A microservice responsible for user management, authentication, and account operations within the Arithmetic Calculator ecosystem. Built on AWS Lambda with .NET 8.

Part of the Arithmetic Calculator system: [UI](https://github.com/luangrezende/arithmetic-calculator-ui) (React) · **User API** (sign-up, JWT login, accounts, this repo) · [Operation API](https://github.com/luangrezende/arithmetic-calculator-operation-api) (the calculations).

## Features

- **User Management**: Registration, authentication, and profile management
- **Account Management**: Create accounts and manage balances
- **Security**: JWT-based authentication with refresh token support
- **Serverless Architecture**: Deployed as AWS Lambda functions

## Architecture

This project follows Clean Architecture principles with a clear separation of concerns:

```
├── Domain         - Core business logic and entities
├── Application    - Use cases, DTOs and service interfaces
├── Infrastructure - External concerns (persistence, security)
└── Presentation   - API endpoints and request handling
```

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) (configured)
- [AWS Lambda Tools for .NET](https://github.com/aws/aws-extensions-for-dotnet-cli#aws-lambda-amazonlambdatools)
  ```bash
  dotnet tool install -g Amazon.Lambda.Tools
  ```
- A MySQL database (see [Database Schema](#database-schema))

## Getting Started

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/luangrezende/arithmetic-calculator-user-api.git
   cd arithmetic-calculator-user-api
   ```

2. **Set up environment variables**
   ```bash
   # Windows (PowerShell)
   $env:JWT_SECRET_KEY="your-secret-key"
   $env:MYSQL_CONNECTION_STRING="Server=localhost;Database=calculator;User=root;Password=password;"
   $env:PROMOTIONAL_AMOUNT="10"

   # Linux/macOS
   export JWT_SECRET_KEY="your-secret-key"
   export MYSQL_CONNECTION_STRING="Server=localhost;Database=calculator;User=root;Password=password;"
   export PROMOTIONAL_AMOUNT="10"
   ```

3. **Restore, build and test**
   ```bash
   dotnet restore
   dotnet build
   dotnet test
   ```

The API is an AWS Lambda behind API Gateway (`Function.FunctionHandler` receives an `APIGatewayProxyRequest`). The repository does not include a local HTTP host, so there is no local server to start; exercise the logic through the unit tests or by invoking the deployed function.

## Deployment to AWS Lambda

### Manual Deployment

1. **Package the application**
   ```bash
   cd src/ArithmeticCalculatorUserApi.Presentation
   dotnet lambda package --configuration Release
   ```

2. **Deploy to AWS Lambda**
   ```bash
   dotnet lambda deploy-function ArithmeticCalculatorUserApi
   ```

### Automated Deployment with GitHub Actions

This project includes a CI/CD pipeline using GitHub Actions. To set up:

1. Add the following secrets to your GitHub repository:
   - `AWS_ACCESS_KEY_ID`
   - `AWS_SECRET_ACCESS_KEY`
   - `LAMBDA_EXECUTION_ROLE_ARN` (only used when the function is created)
   - `LAMBDA_SUBNET_IDS`
   - `LAMBDA_SECURITY_GROUP_ID`
   - `MYSQL_CONNECTION_STRING`
   - `JWT_SECRET_KEY`

   The workflow (`.github/workflows/ci-cd.yml`) builds and tests on every push and pull request to `main`. The deploy and release job runs **only** through manual `workflow_dispatch`. It applies `--timeout 30 --memory-size 256`, the VPC configuration from the two `LAMBDA_*` secrets and sets `PROMOTIONAL_AMOUNT=80`.

2. See [GitHub Actions Setup](docs/github-actions-setup.md) for detailed configuration.

## API Endpoints

Routes are matched after normalization: an optional `/api` or `/{stage}/api` prefix is stripped (for example `/dev/api/auth/login` and `/auth/login` are equivalent). See `Presentation/Handlers/UserHandler.cs` and `BaseHandler.cs`.

### Health Check

- **GET /user/health** - Health check endpoint for monitoring

### Authentication

- **POST /auth/register** - Register new user
- **POST /auth/login** - User login
- **POST /auth/refresh** - Refresh authentication token
- **POST /auth/logout** - Logout (revoke refresh token)

### User Profile

- **GET /user/profile** - Get authenticated user profile

### Account Management

- **POST /user/account/balance** - Add funds to account
- **PUT /user/account/balance** - Debit funds from account

## Database Schema

The repository has no migrations or SQL scripts; the MySQL schema must be created separately. The tables below are the ones used by the repositories in `Infrastructure/Persistence` (column types are not defined in this repository):

- `calc_user`: `id`, `username`, `password` (hashed), `name`, `user_status_id` (new users are inserted with status `1`)
- `user_status`: `id`, `description` (joined to `calc_user` to read the user status)
- `bank_account`: `id`, `user_id`, `balance`, `currency`, `created_at`, `updated_at`
- `balance_record`: `id`, `account_id`, `amount`, `type` (`credit` is written on balance additions)
- `refresh_tokens`: `token`, `user_id`, `expires_at`, `created_at`, `is_revoked`, `revoked_at`

## Known Limitations and Roadmap

- **Session control is not implemented** (issue #1): logging in does not revoke the user's previous sessions or refresh tokens. Only the token presented on logout is revoked.

## Testing

Run the test suite with:
```bash
dotnet test
```

The solution contains two xUnit test projects: `ArithmeticCalculatorUserApi.Domain.Tests` (DTO and service tests) and `ArithmeticCalculatorUserApi.Infrastructure.Tests` (repository tests). See [tests/README.md](tests/README.md).

## Configuration

The defaults used by `dotnet lambda` (manual deployment) are in `src/ArithmeticCalculatorUserApi.Presentation/aws-lambda-tools-defaults.json`. The automated deploy workflow applies its own settings instead (timeout 30, memory 256):
```json
{
  "profile": "default",
  "region": "us-east-1",
  "configuration": "Release",
  "framework": "net8.0",
  "function-runtime": "dotnet8",
  "function-memory-size": 1024,
  "function-timeout": 60,
  "function-handler": "ArithmeticCalculatorUserApi.Presentation::ArithmeticCalculatorUserApi.Presentation.Function::FunctionHandler",
  "function-name": "ArithmeticCalculatorUserApi",
  "function-description": "Lambda function for Arithmetic Calculator User API",
  "package-type": "Zip"
}
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgements

- [AWS Lambda](https://aws.amazon.com/lambda/)
- [.NET Core](https://dotnet.microsoft.com/)
- [AWS Serverless Application Model](https://aws.amazon.com/serverless/sam/)
