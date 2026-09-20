# RestFullMinimalApi-ApiKey — Wiki

> Training project for a Minimal API in ASP.NET Core (.NET 10) with API Key authentication, OpenAPI + Scalar documentation, and containerized deployment on Render.com.

## 1. Goal

Sandbox project to practice:

- Minimal API in ASP.NET Core
- Documentation with OpenAPI + Scalar UI
- Custom API Key authentication (`X-API-KEY`)
- Secure secret management (`SecretKey` via configuration / environment variables)
- Docker-based deployment on Render.com

## 2. Tech Stack

| Layer | Technology / Version |
|------|----------------------|
| Runtime | .NET 10.0 (`Microsoft.NET.Sdk.Web`) |
| API | ASP.NET Core Minimal API + `Microsoft.AspNetCore.OpenApi` 10.0.12 |
| Docs UI | `Scalar.AspNetCore` 2.17.6 |
| Auth | Custom `AuthenticationHandler<ApiKeyAuthenticationOptions>` |
| Tests | xUnit.v3 4.0.1 + `Microsoft.NET.Test.Sdk` 18.10.1 + Moq 4.20.72 + coverlet 10.0.1 |
| Deploy | Multi-stage Docker (`aspnet:10.0` / `sdk:10.0`), Render.com |
| Config | `IConfiguration`, User Secrets (`455a8352-...`), Env Vars |

## 3. Repo Structure

```text
RestFullMinimalApi-ApiKey/
├── RestFullApiKey/                 # Main API
│   ├── Program.cs                  # Bootstrap, DI, endpoints
│   ├── Options/ApiKeyAuthenticationOptions.cs
│   ├── Security/ApiKeyAuthenticationHandler.cs
│   ├── appsettings.json / appsettings.Development.json
│   ├── Properties/launchSettings.json
│   ├── RestFullApiKey.http         # Manual tests (localhost:5023)
│   ├── Dockerfile + .dockerignore
│   └── RestFullApiKey.csproj
├── RestFullApiKeyTests/            # Tests (xUnit)
│   ├── ExampleTest.cs
│   └── RestFullApiKeyTests.csproj
├── RestFullApiKey.slnx
└── Readme.md
```

## 4. Architecture / How It Works

### 4.1 `Program.cs:5-34`

1. Reads `SecretKey` from `builder.Configuration["SecretKey"]`.
2. Registers `AddOpenApi()`, `AddAuthentication("ApiKey").AddScheme<ApiKey...>()`, `AddAuthorization()`.
3. Only in `Development`: `MapOpenApi()` + `MapScalarApiReference()`.
4. `UseHttpsRedirection()`.
5. Endpoints:
   - `GET /` → public
   - `GET /secure` → `RequireAuthorization()`

### 4.2 API Key Auth

**`Options/ApiKeyAuthenticationOptions.cs`:**

```csharp
DefaultScheme = "ApiKey";
ApiKeyHeaderName = "X-API-KEY";
```

**`Security/ApiKeyAuthenticationHandler.cs:22-52`:**

1. If `SecretKey` is not configured → `Fail("API key is not configured...")`.
2. If `X-API-KEY` header is missing → `NoResult()` (results in 401 via `[Authorize]`).
3. Comparison with `CryptographicOperations.FixedTimeEquals` (timing-attack safe).
4. If OK → `ClaimsPrincipal` with `static-client` + `AuthenticationTicket`.

### 4.3 Configuration

`SecretKey` is **not** in `appsettings.json`. It is injected via:

- User Secrets locally
- `SecretKey` environment variable in Docker / Render.com

> Intentional pattern: do not hardcode secrets or expose them in the image.

## 5. Endpoints

| Method | Route | Auth | Description |
|--------|------|------|-------------|
| GET | `/` | No | Health / hello world |
| GET | `/secure` | Yes (`X-API-KEY`) | Auth test, echoes `SecretKey` |
| GET | `/openapi/v1.json` | No (Dev only) | OpenAPI spec |
| GET | `/scalar/v1` | No (Dev only) | Scalar UI |

Example:

```http
GET http://localhost:5023/secure
X-API-KEY: your-secret-key
```

## 6. Run Locally

```bash
# API
dotnet run --project RestFullApiKey

# Tests
dotnet test

# Docker
docker build -f RestFullApiKey/Dockerfile -t restfullapikey .
docker run -p 8080:8080 -e SecretKey="***" restfullapikey
```

Docker ports: `8080, 8081`. Manual testing with `RestFullApiKey.http` or Scalar at `https://localhost:xxxx/scalar/v1`.

## 7. Render.com Deployment

1. Connect the repo or push the Docker image.
2. Set Env Vars: `SecretKey=***`, `ASPNETCORE_URLS=http://+:8080`.
3. Deploy and validate with `/` and `/secure` + `X-API-KEY` header.
4. Note: OpenAPI/Scalar are only mapped in `Development` — to validate in the cloud you need to enable them or use another tool.

## 8. Tests

`RestFullApiKeyTests/ExampleTest.cs` — placeholder only (`2+2==4`). Pending: handler tests (valid/invalid/missing key, constant-time comparison) and `/secure` integration tests.

## 9. Security and Current Limitations

- ✅ No secrets in code, constant-time comparison, native Auth scheme.
- ⚠️ `/secure` returns the `SecretKey` in the response (only acceptable for training).
- ⚠️ No enforced HTTPS in container, no rate-limit, no key rotation, single static client.
- ⚠️ Docs disabled outside Dev.
