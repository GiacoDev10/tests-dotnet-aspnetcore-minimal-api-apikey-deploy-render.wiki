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
│   │   └── DataDto.cs                  # Record + [Required] Message, TurnstileToken
│   ├── 📂 Endpoints/
│   │   └── DataEndpoints.cs            # MapDataEndpoints() -> POST /data (Auth + RateLimit + Turnstile)
│   ├── 📂 Options/
│   │   ├── ApiKeyAuthenticationOptions.cs # DefaultScheme, X-API-KEY, SecretKey
│   │   ├── RateLimitingOptions.cs         # Section RateLimiting: PermitLimit, WindowSeconds, QueueLimit
│   │   └── TurnstileOptions.cs            # Section Turnstile: SecretKey
│   ├── 📂 Security/
│   │   ├── ApiKeyAuthenticationHandler.cs      # FixedTimeEquals, Claims static-client
│   │   ├── ApiKeyAuthenticationExtensions.cs   # AddApiKeySecurity(IConfiguration)
│   │   ├── RateLimitingExtensions.cs           # AddPostRateLimiting + AddRenderForwardedHeaders
│   │   ├── TurnstileExtensions.cs              # AddTurnstileSecurity(IConfiguration) + ValidateOnStart
│   │   ├── TurnstileService.cs                 # HttpClient -> siteverify, ValidateTokenAsync(token, remoteip)
│   │   └── TurnstileResponse.cs                # success, challenge_ts, hostname, error-codes, action, cdata
│   ├── 📂 Properties/
│   │   └── launchSettings.json         # http/https/Docker profiles
│   ├── Program.cs                      # Builder: CORS GET+POST, Validation, OpenApi+Scalar, Auth, RateLimiter, Turnstile + HttpClient(10s), Endpoints /, /secure, /data
│   ├── appsettings.json                # Cors:AllowedOrigins, RateLimiting, Turnstile
│   ├── appsettings.Development.json    # Cors localhost + RateLimiting + Turnstile
│   ├── Dockerfile                      # build/publish/final dotnet 10.0
│   ├── .dockerignore
│   ├── RestFullApiKey.csproj           # Microsoft.AspNetCore.OpenApi, Scalar.AspNetCore 2.17.11
│   ├── RestFullApiKey.csproj.user
│   └── RestFullApiKey.http             # Test GET /
├── 📂 RestFullApiKeyTests/             # xunit.v3 + Moq + Mvc.Testing
│   ├── 📂 Data/
│   │   └── DataDtoValidationTests.cs
│   ├── 📂 Endpoints/
│   │   └── DataEndpointsTests.cs       # POST /data 200 / 400
│   ├── 📂 Security/
│   │   ├── ApiKeyAuthenticationHandlerTests.cs
│   │   ├── CorsConfigurationTests.cs
│   │   ├── PostRateLimitTests.cs       # POST /data 2x200 + 3rd 429 + Retry-After (NEW)
│   │   └── TurnstileServiceTests.cs    # Mock HttpMessageHandler: success/fail/invalid-json/throw + remoteip
│   └── RestFullApiKeyTests.csproj
├── RestFullApiKey.slnx                 # Solution (2 projects)
├── .gitignore / .gitattributes
└── Readme.md
```

## 4. Architecture / How It Works

`Program.cs:1-62`

1. Reads `SecretKey` from `builder.Configuration["SecretKey"]` (User Secrets locally, Env Var on Docker/Render) — `Program.cs:8`.
2. Reads `Cors:AllowedOrigins` array — `Program.cs:9`.
3. Registers CORS policy `_myAllowSpecificOrigins`: `WithOrigins(allowedOrigins)`, `WithMethods(GET,POST)`, `AllowAnyHeader()`, `WithExposedHeaders(Retry-After)`.
4. Registers `AddValidation()`, `AddOpenApi()`.
5. Registers auth via extension: `AddApiKeySecurity(builder.Configuration)` — `Program.cs:27`.
6. Registers `AddRenderForwardedHeaders()` + `AddPostRateLimiting(builder.Configuration)` — `Program.cs:28-29`.
7. Registers `AddTurnstileSecurity(builder.Configuration)` + `AddHttpClient<TurnstileService>(Timeout 10s)` — `Program.cs:30-31`.
8. Only in `Development`: `MapOpenApi()` + `MapScalarApiReference()`.
9. Only in `Production`: `UseHsts()`.
10. Pipeline order: `UseForwardedHeaders()` (first) → `UseHttpsRedirection()` → `UseCors()` → `UseRateLimiter()` → `UseAuthentication()` → `UseAuthorization()`.
11. Endpoints:
    - `GET /` → public, `Hello world!`
    - `GET /secure` → `RequireAuthorization()`, `Hello secure world! {secretKey}`
    - `POST /data` → via `MapDataEndpoints()`, `RequireAuthorization()` + `RequireRateLimiting(post-limit)` → `HandlerData(dto, TurnstileService, HttpContext)`:
      - Resolves `remoteip`: `CF-Connecting-IP` → `X-Forwarded-For` → `RemoteIpAddress`, `500` if missing.
      - Calls `TurnstileService.ValidateTokenAsync(dto.TurnstileToken, remoteip)` (`POST siteverify`).
      - `400 + TurnstileResponse` if `!Success`, `200 + TurnstileResponse` if valid.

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
- ✅ No secrets in code: `SecretKey` only via User Secrets locally / env var on Docker/Render, `ValidateOnStart()` fails fast if missing or short (`>=32` ApiKey, `>=20` Turnstile) (`Security/ApiKeyAuthenticationExtensions.cs:12-15`, `Security/TurnstileExtensions.cs:9-12`).
- ✅ Constant-time comparison with `CryptographicOperations.FixedTimeEquals` + length check (`Security/ApiKeyAuthenticationHandler.cs:35-36`), native `AuthenticationHandler` scheme `ApiKey`, `X-API-KEY` header + `SecretKey` (`Options/ApiKeyAuthenticationOptions.cs:7-9`).
- ✅ Hardened pipeline: `UseForwardedHeaders()` first + `ForwardLimit=1` with cleared `KnownProxies/Networks` for Render (`Security/RateLimitingExtensions.cs:90-106`), `UseHttpsRedirection()` always, `UseHsts()` in Production (`Program.cs:41-44`), CORS allowlist + `WithMethods(GET,POST)` + exposed `Retry-After` (`Program.cs:13-23`), `AddValidation()` → 400 on bad `DataDto` (`Message` + `TurnstileToken` required).
- ✅ Partial rate-limit: policy `post-limit` only on `POST /data` (`Endpoints/DataEndpoints.cs:11-13`), fixed-window per IP, 429 as `application/problem+json` + `Retry-After` (`Security/RateLimitingExtensions.cs:51-80`).
- ✅ Bot protection on `POST /data`: `TurnstileService.ValidateTokenAsync()` → `POST https://challenges.cloudflare.com/turnstile/v0/siteverify` with `HttpClient Timeout 10s` (`Program.cs:31`), fail-closed (`deserialization-error` / `internal-error` → `400`), IP exclusively from `Connection.RemoteIpAddress`, `500` if null (fail-closed, no header fallback) (`Endpoints/DataEndpoints.cs:19-24`, `Security/TurnstileService.cs:13-44`).
- ✅ IP spoofing eliminated (prod): `Endpoints/DataEndpoints.cs` uses exclusively `Connection.RemoteIpAddress` (sanitized by `UseForwardedHeaders()` + `ForwardLimit=1`). No header fallback. `500` if null (fail-closed).
- ✅ TLS at Render edge (accepted): proxy terminates HTTPS, container on internal HTTP on `$PORT` (`ASPNETCORE_URLS=http://+:8080`). `UseForwardedHeaders()` first restores `Scheme/IP`. `8081` not used on Render. `Force HTTPS` in dashboard.
- ✅ Secrets ≥32 chars (`ApiKey`) with `ValidateOnStart()` fail-fast, only via Env Vars. Turnstile via `Turnstile__SecretKey`.
- ⚠️ `/secure` returns the `SecretKey` in the response (`Program.cs:56`) — only acceptable for training, remove before production.
- ⚠️ Single static key, single `static-client` identity (`Security/ApiKeyAuthenticationHandler.cs:41-44`): no key rotation, no scopes, no per-client limits; rate-limit partitions by IP, not by key.
- ⚠️ Silent failures: `TurnstileService.cs:37-44` catches generic `Exception` with no logging — `internal-error` hides network/timeout causes; no `ValidateTokenAsync` cancellation token.
- ⚠️ Uneven coverage: `GET /` and `GET /secure` have no rate-limit; `QueueLimit=0` means no burst queue; CORS only allows `GET,POST`.
- ⚠️ Docs disabled outside Dev (`Program.cs:35-39`): no `/openapi` / `/scalar` in Production for debugging.