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


### Usage
```http
GET http://localhost:5023/secure
X-API-KEY: your-secret-key