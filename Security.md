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
```html
<details>
 <summary>Tests</summary>
* RestFullApiKeyTests/Security/ApiKeyAuthenticationHandlerTests.cs: empty/null secret → Fail, no header → None, wrong key → Fail, correct key → Success + Name=static-client.
</details>
```

### Tests
* RestFullApiKeyTests/Security/ApiKeyAuthenticationHandlerTests.cs: empty/null secret → Fail, no header → None, wrong key → Fail, correct key → Success + Name=static-client.
* RestFullApiKeyTests/Endpoints/DataEndpointsTests.cs:16-36: injects SecretKey=test-secret-key via AddInMemoryCollection + Configure<ApiKeyAuthenticationOptions>, 200 with key, 400 on {message:null}/{}/{message:""}.

### Limitations (ApiKey only)
* GET /secure echoes SecretKey (Program.cs:54) — training only.
* Single static key, single static-client identity — no rotation, no scopes, no per-client keys.

***
## CORS