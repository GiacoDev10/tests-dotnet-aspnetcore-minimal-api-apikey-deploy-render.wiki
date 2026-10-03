## ApiKey

Header: `X-API-KEY` (`Options/ApiKeyAuthenticationOptions.cs:8`).
Scheme: `ApiKey` (`Options/ApiKeyAuthenticationOptions.cs:7`).

### Files
- `Options/ApiKeyAuthenticationOptions.cs:5-9` — `AuthenticationSchemeOptions` + `string? SecretKey`.
- `Security/ApiKeyAuthenticationExtensions.cs:7-23` — `AddApiKeySecurity(IConfiguration)`:
  binds `configuration["SecretKey"]` → `Options.SecretKey`,
  `Validate(!IsNullOrWhiteSpace)` + `ValidateOnStart()`,
  `AddAuthentication(scheme).AddScheme<ApiKeyAuthenticationOptions, ApiKeyAuthenticationHandler>()` + `AddAuthorization()`.
- `Security/ApiKeyAuthenticationHandler.cs:17-50` — `AuthenticationHandler<ApiKeyAuthenticationOptions>`:
  1. `Options.SecretKey` null/empty → `Fail("API key is not configured on the server.")`
  2. Header missing → `NoResult()` (→ 401 via `[Authorize]` / `RequireAuthorization()`)
  3. Compare with `Encoding.UTF8.GetBytes` + length check + `CryptographicOperations.FixedTimeEquals` (timing-attack safe)
  4. Mismatch → `Fail("Invalid API key.")`
  5. Match → `ClaimsPrincipal(Name=static-client, client_id=static-client)` + `AuthenticationTicket`
- Wiring `Program.cs:27,49-55`: `AddApiKeySecurity(builder.Configuration)`, `UseAuthentication()` → `UseAuthorization()`, protected: `GET /secure`, `POST /data`.

### Configuration
`SecretKey` is **not** in `appsettings.json`. Sources:
- Local: User Secrets (`RestFullApiKey.csproj:7` `UserSecretsId`)
- Docker / Render.com: env var `SecretKey`

Generate test secret key (256 bits):
```
openssl rand -base64 32
```
Add prefix to your secret like: ``sk_live_, sk_test_, pk_live_`` identifies the key type at a glance. sk_ for secret keys, pk_ for publishable keys, _live for production, _test for sandbox. 

Secret key will looks like "sk_test_1df7Y8Mpz8EkBGRzel4ss+m/qexIg6hrCS6pVr9ZvLk="

### Usage
```http
GET http://localhost:5023/secure
X-API-KEY: your-secret-key
```

### Tests
* RestFullApiKeyTests/Security/ApiKeyAuthenticationHandlerTests.cs: empty/null secret → Fail, no header → None, wrong key → Fail, correct key → Success + Name=static-client.
* RestFullApiKeyTests/Security/ApiKeyAuthenticationHandlerTests.cs: empty/null secret → Fail, no header → None, wrong key → Fail, correct key → Success + Name=static-client.
* RestFullApiKeyTests/Endpoints/DataEndpointsTests.cs:16-36: injects SecretKey=test-secret-key via AddInMemoryCollection + Configure<ApiKeyAuthenticationOptions>, 200 with key, 400 on {message:null}/{}/{message:""}.

### Limitations (ApiKey only)
* GET /secure echoes SecretKey (Program.cs:54) — training only.
* Single static key, single static-client identity — no rotation, no scopes, no per-client keys.

***
## CORS

### Files
- `Program.cs:9-23` — origins from config + `_myAllowSpecificOrigins` policy:
```csharp
var allowedOrigins = builder.Configuration.GetSection("Cors:AllowedOrigins").Get<string[]>() ?? [];
options.AddPolicy("_myAllowSpecificOrigins", policy => policy
  .WithOrigins(allowedOrigins)
  .WithMethods("GET", "POST")
  .AllowAnyHeader()
  .WithExposedHeaders("Retry-After"));
```
- `Program.cs:47` — `app.UseCors("_myAllowSpecificOrigins")` (after `UseHttpsRedirection`, before `UseRateLimiter`).
- `appsettings.json:9-11` — Prod: `["https://example.com"]`.
- `appsettings.Development.json:8-10` — Dev: `["http://localhost:5023","http://localhost:7000","http://localhost:4200","https://localhost:4200"]`.
- `RestFullApiKeyTests/Security/CorsConfigurationTests.cs:16-26` — note: the test **overrides** the policy via `ConfigureTestServices` with `WithOrigins(localhost:4200, example.com).WithMethods(GET).AllowAnyHeader()` (no `POST`, no `Retry-After`). It verifies the mechanism, not the exact `Program.cs` policy.

### Behavior
| Case | Result |
|------|--------|
| `Origin: https://example.com` (prod) / `localhost:*` (dev) + `GET` or `POST` | `200` + `Access-Control-Allow-Origin: <origin>` |
| `Origin: http://evil.com` | `200` without `Access-Control-Allow-Origin` (blocked by browser) |
| Preflight `OPTIONS` + `Access-Control-Request-Method: GET/POST` from allowed origin | `Access-Control-Allow-Origin` + `Access-Control-Allow-Methods` with the method |
| Preflight from denied origin | No `Access-Control-Allow-Origin` |

`Retry-After` is intentionally exposed (`WithExposedHeaders`) so browser clients can read the `POST /data` 429 backoff.

### Tests
- `CorsConfigurationTests.cs:29-42` — `GET` with allowed origin returns the header.
- `:45-55` — `GET` with `evil.com` returns no header.
- `:57-71` — allowed preflight returns `Allow-Origin` + `Allow-Methods`.
- `:73-84` — denied preflight returns no header.

### Limitations (CORS only)
- Fixed allowlist in `appsettings.*` — no regex or dynamic subdomains.
- Only `GET,POST` — adding `PUT/DELETE/PATCH` requires extending `WithMethods`.
- `AllowAnyHeader()` is permissive — in prod consider restricting to `X-API-KEY, Content-Type`.
- No `AllowCredentials()` — not needed (ApiKey goes in header, not cookies).
```