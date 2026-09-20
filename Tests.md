# Authentication Tests — `ApiKeyAuthenticationHandler`

> Unit coverage for the `ApiKey` scheme (`X-API-KEY`). Source: `RestFullApiKeyTests/Security/ApiKeyAuthenticationHandlerTests.cs`.

# Authentication
# Authentication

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