# Arithmetic Calculator User API

[![CI](https://github.com/luangrezende/arithmetic-calculator-user-api/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/luangrezende/arithmetic-calculator-user-api/actions/workflows/ci-cd.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

.NET 8 AWS Lambda that handles sign-up, JWT login with refresh tokens, the user profile and the account balance of the Arithmetic Calculator.

Part of the Arithmetic Calculator system: [UI](https://github.com/luangrezende/arithmetic-calculator-ui) (React) · **User API** (this repo) · [Operation API](https://github.com/luangrezende/arithmetic-calculator-operation-api) (the calculations, which call this API to debit the balance).

```mermaid
flowchart LR
    UI[UI] -->|HTTPS| GW[API Gateway]
    GW --> L[User API Lambda]
    OP[Operation API Lambda] -->|invoke: profile, debit| L
    L --> DB[(MySQL)]
```

## What it does

- Registers users (password hashed with BCrypt) and creates a bank account funded with `PROMOTIONAL_AMOUNT`.
- Logs in with username and password and returns a JWT access token (900 s) plus a refresh token (2 h).
- Refreshes tokens (the old refresh token is invalidated) and revokes one on logout.
- Returns the user profile with its accounts and balances.
- Adds credit (1 to 500 per request) or debits the balance of an account owned by the caller.

## Quick start

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0). The repository has no local HTTP host: the function receives an `APIGatewayProxyRequest`, so the way to run it locally is the unit tests.

```bash
git clone https://github.com/luangrezende/arithmetic-calculator-user-api.git
cd arithmetic-calculator-user-api
dotnet restore
dotnet test
```

## API

An optional `/api` or `/{stage}/api` prefix is stripped before matching (`/dev/api/auth/login` equals `/auth/login`). Routes are in `src/ArithmeticCalculatorUserApi.Presentation/Handlers/UserHandler.cs`. Protected routes expect `Authorization: Bearer <access token>`.

| Method and path | Auth | Purpose |
|---|---|---|
| `GET /user/health` | no | Health check |
| `POST /auth/register` | no | Create a user and its account (201; 409 if the username exists) |
| `POST /auth/login` | no | Returns `token`, `refreshToken`, `expiration` |
| `POST /auth/refresh` | refresh token in body | Rotates the refresh token and issues a new access token |
| `POST /auth/logout` | refresh token in body | Revokes the refresh token |
| `GET /user/profile` | yes | Username, name, status and accounts |
| `POST /user/account/balance` | yes | Add credit |
| `PUT /user/account/balance` | yes | Debit |

## Configuration

Read at runtime from environment variables:

| Variable | Used for |
|---|---|
| `MYSQL_CONNECTION_STRING` | MySQL connection (required) |
| `JWT_SECRET_KEY` | Signing and validating access tokens (required) |
| `PROMOTIONAL_AMOUNT` | Initial balance of a new account (required; the deploy workflow sets `80`) |

The repository has no migrations or SQL scripts, so the schema must exist already. Tables used by the repositories in `Infrastructure/Persistence`: `calc_user`, `user_status`, `bank_account`, `balance_record`, `refresh_tokens`.

## Project structure

```
src/
├── ArithmeticCalculatorUserApi.Domain/          entities and enums
├── ArithmeticCalculatorUserApi.Application/     services, DTOs, request and response models
├── ArithmeticCalculatorUserApi.Infrastructure/  MySQL repositories, JWT, BCrypt
└── ArithmeticCalculatorUserApi.Presentation/    Lambda entry point and handlers
tests/                                           xUnit tests (Domain, Infrastructure)
```

## What it does not do

- Logging in does not revoke earlier sessions: only the refresh token sent to logout (or rotated by refresh) is revoked.
- No password reset and no migrations.
- No tests for the handlers, the security service or the refresh token repository (`tests/README.md`).

## Development

```bash
dotnet build
dotnet test
```

The manual deploy uses [Amazon.Lambda.Tools](https://github.com/aws/aws-extensions-for-dotnet-cli#aws-lambda-amazonlambdatools) with the defaults in `src/ArithmeticCalculatorUserApi.Presentation/aws-lambda-tools-defaults.json`:

```bash
dotnet tool install -g Amazon.Lambda.Tools
cd src/ArithmeticCalculatorUserApi.Presentation
dotnet lambda deploy-function ArithmeticCalculatorUserApi
```

CI (`.github/workflows/ci-cd.yml`) builds and tests on every push and pull request to `main`. Deploy and release run only on manual `workflow_dispatch`, with timeout 30 s and 256 MB memory; required secrets and setup are in [docs/github-actions-setup.md](docs/github-actions-setup.md).

## License

MIT, see [LICENSE](LICENSE).
