# Tests for Arithmetic Calculator User API

## Test Structure

- **Domain tests**: `tests/ArithmeticCalculatorUserApi.Domain.Tests/`
  - `DTOs/`: `BankAccountDTOTests`, `RefreshTokenDTOTests`, `UserDTOTests`
  - `Services/`: `BankAccountServiceTests`, `RefreshTokenServiceTests`, `TokenGeneratorServiceTests`, `UserServiceTests`
- **Infrastructure tests**: `tests/ArithmeticCalculatorUserApi.Infrastructure.Tests/`
  - `Repositories/`: `SimpleBankAccountRepositoryTests`, `UserRepositoryTests`

There are currently no tests for the Presentation layer (handlers), the security service or the refresh token repository.

## Tools

- xUnit (test framework)
- Moq (mocking)
- coverlet.collector (coverage)
- .NET 8

## Running Tests

```bash
# Run all tests
dotnet test

# Run a single project
dotnet test tests/ArithmeticCalculatorUserApi.Domain.Tests/
dotnet test tests/ArithmeticCalculatorUserApi.Infrastructure.Tests/

# Collect coverage
dotnet test --collect:"XPlat Code Coverage"
```

The CI workflow sets `PROMOTIONAL_AMOUNT`, `JWT_SECRET_KEY` and `MYSQL_CONNECTION_STRING` with dummy values before running `dotnet test`; set them the same way if a test needs them locally.

## Test Naming Convention

```
MethodName_Condition_ExpectedResult
```
