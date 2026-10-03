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
├── 📂 RestFullApiKey/                  # Main Project (Minimal API, net10.0)
│   ├── 📂 Data/
│   │   └── DataDto.cs                  # Record + [Required] Message
│   ├── 📂 Endpoints/
│   │   └── DataEndpoints.cs            # MapDataEndpoints() -> POST /data
│   ├── 📂 Options/
│   │   ├── ApiKeyAuthenticationOptions.cs # DefaultScheme, X-API-KEY, SecretKey
│   │   └── RateLimitingOptions.cs         # Section RateLimiting: PermitLimit, WindowSeconds, QueueLimit
│   ├── 📂 Security/
│   │   ├── ApiKeyAuthenticationHandler.cs      # FixedTimeEquals, Claims static-client
│   │   ├── ApiKeyAuthenticationExtensions.cs   # AddApiKeySecurity(IConfiguration)
│   │   └── RateLimitingExtensions.cs           # AddPostRateLimiting + AddRenderForwardedHeaders
│   ├── 📂 Properties/
│   │   └── launchSettings.json         # http/https/Docker profiles
│   ├── Program.cs                      # Builder: CORS, Validation, OpenApi+Scalar, Auth, RateLimiter, Endpoints /, /secure, /data
│   ├── appsettings.json                # Cors:AllowedOrigins, RateLimiting
│   ├── appsettings.Development.json    # Cors localhost + RateLimiting
│   ├── Dockerfile                      # build/publish/final dotnet 10.0
│   ├── .dockerignore
│   ├── RestFullApiKey.csproj           # Microsoft.AspNetCore.OpenApi, Scalar.AspNetCore
│   ├── RestFullApiKey.csproj.user
│   └── RestFullApiKey.http             # Test GET /
├── 📂 RestFullApiKeyTests/             # xunit.v3 + Moq + Mvc.Testing
│   ├── 📂 Data/
│   │   └── DataDtoValidationTests.cs
│   ├── 📂 Endpoints/
│   │   └── DataEndpointsTests.cs       # POST /data 200 / 400
│   ├── 📂 Security/
│   │   ├── ApiKeyAuthenticationHandlerTests.cs
│   │   └── CorsConfigurationTests.cs
│   └── RestFullApiKeyTests.csproj
├── RestFullApiKey.slnx                 # Solution (2 projects)
├── .gitignore / .gitattributes
└── Readme.md
```

## 4. Architecture / How It Works

`Program.cs:5-31`

1. Reads `SecretKey` from `builder.Configuration["SecretKey"]` (User Secrets locally, Env Var on Docker/Render) — `Program.cs:8`.
2. Reads `Cors:AllowedOrigins` array — `Program.cs:9`.
3. Registers CORS policy `_myAllowSpecificOrigins`: `WithOrigins(allowedOrigins)`, `WithMethods(GET,POST)`, `AllowAnyHeader()`, `WithExposedHeaders(Retry-After)`.
4. Registers `AddValidation()`, `AddOpenApi()`.
5. Registers auth via extension: `AddApiKeySecurity(builder.Configuration)` — `Program.cs:27`.
6. Registers `AddRenderForwardedHeaders()` + `AddPostRateLimiting(builder.Configuration)` — `Program.cs:28-29`.
7. Only in `Development`: `MapOpenApi()` + `MapScalarApiReference()`.
8. Only in `Production`: `UseHsts()`.
9. Pipeline order: `UseForwardedHeaders()` (first) → `UseHttpsRedirection()` → `UseCors()` → `UseRateLimiter()` → `UseAuthentication()` → `UseAuthorization()`.
10. Endpoints:
   - `GET /` → public, `Hello world!`
   - `GET /secure` → `RequireAuthorization()`, `Hello secure world! {secretKey}`
   - `POST /data` → via `MapDataEndpoints()`, `RequireAuthorization()` + `RequireRateLimiting(post-limit)`

No `AddAuthentication` / `AddScheme` inline — delegated to `Security/ApiKeyAuthenticationExtensions.cs:7-23`.

## 5. Run Locally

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

## 6. Security and Current Limitations

- ✅ No secrets in code, constant-time comparison, native Auth scheme.
- ⚠️ `/secure` returns the `SecretKey` in the response (only acceptable for training).
- ⚠️ No enforced HTTPS in container, no rate-limit, no key rotation, single static client.
- ⚠️ Docs disabled outside Dev.
