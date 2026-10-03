## 5. Endpoints
| Method | Route | Auth | RateLimit | Description |
|--------|------|------|-----------|-------------|
| GET | `/` | No | No | Health / hello world → `Hello world!` |
| GET | `/secure` | Yes (`X-API-KEY`) | No | Auth test, echoes `SecretKey` |
| POST | `/data` | Yes (`X-API-KEY`) | Yes (`post-limit`) | Echoes validated `DataDto`; 400 on invalid body, 429 on limit |
| GET | `/openapi/v1.json` | No (Dev only) | No | OpenAPI spec via `MapOpenApi()` |
| GET | `/scalar/v1` | No (Dev only) | No | Scalar UI via `MapScalarApiReference()` |

Auth: 
* header `X-API-KEY: <SecretKey>` (`Options/ApiKeyAuthenticationOptions.cs:8`). 
* Missing → 401 (NoResult), 
* wrong → 401 `Invalid API key`, 
* unconfigured server key → 401 `API key is not configured...`. 
* Policy `post-limit` (`Security/RateLimitingExtensions.cs:14`): 
* fixed-window per IP, 
* defaults `10 req / 60s` (`appsettings.json:12-16`), 
* 429 returns `application/problem+json` + `Retry-After` header (exposed via CORS in `Program.cs:21`).

Example — secure:

```http
GET http://localhost:5023/secure
X-API-KEY: your-secret-key
```

Example — data success (200 echoes DTO):

```http
POST http://localhost:5023/data
X-API-KEY: your-secret-key
Content-Type: application/json

{ "message": "Hi!" }
```

Example — data invalid (400, needs AddValidation()):

```http
POST http://localhost:5023/data
X-API-KEY: your-secret-key
Content-Type: application/json

{ "message": "" }
```