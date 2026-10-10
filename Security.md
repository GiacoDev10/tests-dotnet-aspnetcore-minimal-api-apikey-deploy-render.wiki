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

## Rate Limits (POST)

### Files
- `Options/RateLimitingOptions.cs:3-9` — `SectionName = "RateLimiting"`, defaults `PermitLimit = 10`, `WindowSeconds = 60`, `QueueLimit = 0`.
- `Security/RateLimitingExtensions.cs:16-76` — `AddPostRateLimiting(IConfiguration)`:

```csharp
services.AddOptions<RateLimitingOptions>()
  .Bind(configuration.GetSection(RateLimitingOptions.SectionName))
  .Validate(o => o.PermitLimit > 0, "PermitLimit must be greater than 0.")
  .Validate(o => o.WindowSeconds > 0, "WindowSeconds must be greater than 0.")
  .Validate(o => o.QueueLimit >= 0, "QueueLimit must be a non-negative integer.")
  .ValidateOnStart();
```

- `Security/RateLimitingExtensions.cs:14` — `PostPolicyName = "post-limit"`, applied via `.RequireRateLimiting(PostPolicyName)`.
- `Endpoints/DataEndpoints.cs:11-13` — only `POST /data` is limited:
```csharp
app.MapPost("/data", HandlerData)
  .RequireRateLimiting(RateLimitingExtensions.PostPolicyName)
  .RequireAuthorization();
```

- Wiring `Program.cs:29,48` — `AddPostRateLimiting(builder.Configuration)`, `app.UseRateLimiter()` (after `UseCors`, before `UseAuthentication`).
- Config `appsettings.json:12-16` and `appsettings.Development.json:11-15` — `{ "PermitLimit": 10, "WindowSeconds": 60, "QueueLimit": 0 }`.

### Behavior
- `FixedWindowRateLimiter` partitioned per client IP: `RateLimitPartition.GetFixedWindowLimiter($"ip-{clientIp}")` (`Security/RateLimitingExtensions.cs:38-47`).
- Client IP comes from `HttpContext.Connection.RemoteIpAddress`, which is correct behind Render only because `UseForwardedHeaders()` runs first (`Program.cs:45` + `AddRenderForwardedHeaders()`).
- `RejectionStatusCode = 429` with custom `OnRejected` (`Security/RateLimitingExtensions.cs:50-72`):
  - Status `429`, content type `application/problem+json`.
  - `Retry-After` header in seconds (from `MetadataName.RetryAfter`, fallback to `WindowSeconds`).
  - Body: `ProblemDetails { Status=429, Title="Too Many Requests", Detail="<PermitLimit> requests per <WindowSeconds>s.", Type="https://developer.mozilla.org/.../429", Instance=<request path> }`.
- `Retry-After` is readable from browsers because CORS exposes it (`Program.cs:21` `WithExposedHeaders("Retry-After")`).

| Case | Result |
|------|--------|
| `POST /data` within `10 req / 60s` per IP, valid `X-API-KEY` + valid JSON | `200` echoes `DataDto` |
| `POST /data` over limit | `429` + `Retry-After` + `application/problem+json` |
| `GET /`, `GET /secure` | No limit (unlimited) |

### Tests
- `RestFullApiKeyTests/Endpoints/DataEndpointsTests.cs:39-46` — success `200` path.
- `RestFullApiKeyTests/Security/PostRateLimitTests.cs:51-79` — too many requests `429` path.

### Limitations (RateLimit only)
- Only `POST /data` is covered; `GET /` and `GET /secure` are unlimited.
- Partition key is IP, not API key — one shared key behind one NAT/CGNAT counts as one bucket.
- `QueueLimit = 0` — no burst queue; excess is rejected immediately.
- Fixed window (not sliding/token bucket) — allows `2x` burst at window edges.
- `ForwardLimit = 1` dependency — spoofed `X-Forwarded-For` from direct (non-Render) access would poison IP detection if the proxy is bypassed.

## Cloudflare Turnstile

Flow:
```mermaid
sequenceDiagram
    autonumber
    actor User as Usuario
    participant Angular as App Angular (Frontend)
    participant Cloudflare as Cloudflare Turnstile
    participant API as Tu API (Backend)

    User->>Angular: Carga la página o interactúa con el formulario
    Angular->>Cloudflare: Renderiza el widget y ejecuta pruebas invisibles
    Cloudflare-->>Angular: Devuelve el token de validación
    Angular->>API: Envía datos del formulario + token de Turnstile
    Note over API,Cloudflare: Verificación del lado del servidor
    API->>Cloudflare: POST /v0/siteverify (secret key + token)
    Cloudflare-->>API: Respuesta JSON (success: true / false)
    alt Success = true
        API->>Angular: Procesa y acepta la petición / formulario
        Angular->>User: Muestra mensaje de éxito
    else Success = false
        API->>Angular: Rechaza la petición (Error de validación)
        Angular->>User: Muestra mensaje de error
    end
```