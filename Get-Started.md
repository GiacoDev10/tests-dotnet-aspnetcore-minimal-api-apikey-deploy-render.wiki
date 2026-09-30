## Dependencies
- ```Microsoft.AspNetCore.OpenApi```
- ```Scaler.AspNetCore```
- ```xUnit.v3```
- ```Moq```
- ```Validation```

Install the dependencies using NuGet Package Manager or .NET CLI.
```
dotnet add package Microsoft.AspNetCore.OpenApi
dotnet add package Scaler.AspNetCore
dotnet add package xunit.v3 --version 4.0.1
dotnet add package Moq --version 4.20.72
dotnet add package Microsoft.Extensions.Validation --version 10.0.12
```

OpenApi .NET setup:
- https://learn.microsoft.com/es-es/aspnet/core/fundamentals/openapi/aspnetcore-openapi?view=aspnetcore-10.0&tabs=visual-studio%2Cvisual-studio-code
- https://localhost:{PORT}/openapi/v1.json

Scalar .NET setup:
- https://scalar.com/products/api-references/integrations/aspnetcore/integration#basic-setup

## Api Key
***
Generate test secret key (256 bits):
```
openssl rand -base64 32
```
Add prefix to your secret like: ``sk_live_, sk_test_, pk_live_`` identifies the key type at a glance. sk_ for secret keys, pk_ for publishable keys, _live for production, _test for sandbox. 

Secret key will looks like "sk_test_1df7Y8Mpz8EkBGRzel4ss+m/qexIg6hrCS6pVr9ZvLk="