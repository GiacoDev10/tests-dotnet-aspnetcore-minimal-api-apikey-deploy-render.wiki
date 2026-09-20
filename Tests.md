# Authentication Tests — `ApiKeyAuthenticationHandler`

> Unit coverage for the `ApiKey` scheme (`X-API-KEY`). Source: `RestFullApiKeyTests/Security/ApiKeyAuthenticationHandlerTests.cs`.

## 1. Strategy

* **Type:** pure unit tests, no `WebApplicationFactory` or network.
* **Framework:** xUnit.v3 + Moq + `Microsoft.NET.Test.Sdk`.
* **SUT:** `RestFullApiKey/Security/ApiKeyAuthenticationHandler.cs:17-50` (post-refactor, `SecretKey` lives in `ApiKeyAuthenticationOptions.SecretKey`).
* **Technique:**
  1. Real `ApiKeyAuthenticationOptions { SecretKey = ... }` is created (not mocked).
  2. Only `IOptionsMonitor<ApiKeyAuthenticationOptions>` is mocked (`Get()` + `CurrentValue`).
  3. Logger: `NullLoggerFactory.Instance`, encoder: `UrlEncoder.Default`.
  4. Context: `new DefaultHttpContext()`, optional `X-API-KEY` header.
  5. Calls `InitializeAsync(scheme, context)` + `AuthenticateAsync()` (public method delegating to the protected `HandleAuthenticateAsync()`).

Shared helper (`CreateHandler()` lines 91-99):

```csharp
var optionsMonitorMock = new Mock<IOptionsMonitor<ApiKeyAuthenticationOptions>>();
optionsMonitorMock.Setup(m => m.Get(It.IsAny<string>())).Returns(apiOptions);
return new ApiKeyAuthenticationHandler(optionsMonitorMock.Object, NullLoggerFactory.Instance, UrlEncoder.Default);
````

## 2. Matriz de tests (4 casos / 5 ejecuciones)

| # | Test | Tipo | Setup | Assert |
|---|------|------|-------|--------|
| 1 | `HandleAuthenticateAsync_Fail_WhenSecretKeyIsEmptyOrNotProvided` | `Theory` `""`, `null` | `SecretKey = ""/null`, sin header | `!Succeeded`, `Failure.Message == "API key is not configured on the server."` |
| 2 | `HandleAuthenticateAsync_NoResult_NoHeaderProvided` | `Fact` | `SecretKey = "test-secret-key"`, sin header | `!Succeeded`, `Failure == null`, `None == true` → resulta en 401 por `Authorize` |
| 3 | `HandleAuthenticateAsync_Fail_InvalidApiKey` | `Fact` | `SecretKey = "test-secret-key"`, header `"invalid-api"` | `!Succeeded`, `Failure.Message == "Invalid API key."` (cubre longitud distinta + `FixedTimeEquals`) |
| 4 | `HandleAuthenticateAsync_Success_WhenKeyMatches` | `Fact` | `SecretKey = "test-secret-key"`, header igual | `Succeeded`, `Principal.Identity.Name == "static-client"` |

## 3. Mapeo a ramas del Handler

| Rama en `HandleAuthenticateAsync()` | Test que la cubre |
|-------------------------------------|--------------------|
| `string.IsNullOrEmpty(secretKey)` | #1 (x2) |
| `!TryGetValue(ApiKeyHeaderName)` | #2 |
| `FixedTimeEquals == false` / longitud distinta | #3 |
| `Success(ticket)` + claims `static-client` / `client_id` | #4 |

Cobertura: 100% de ramas del método.

## 4. Cómo ejecutar

```bash
dotnet test
dotnet test --filter "FullyQualifiedName~ApiKeyAuthenticationHandlerTests"
dotnet test --collect:"XPlat Code Coverage"
```