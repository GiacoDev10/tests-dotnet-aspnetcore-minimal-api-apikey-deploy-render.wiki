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

<html>
<body>
<!--StartFragment--><h2 style="box-sizing: border-box; border: 0px solid; margin: 24px 0px 10px; padding: 0px; font-size: 15px; font-weight: 600; color: rgb(250, 250, 250); line-height: 22.5px; -webkit-font-smoothing: antialiased; text-rendering: geometricprecision;">2. Test Matrix (4 cases / 5 runs)</h2><div data-markdown-block="" data-markdown-key="cl-992:prt_0bf0e9f26001YTYWkTmy12D9E1:3:full" data-markdown-hash="184t0ke" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; unicode-bidi: plaintext; -webkit-font-smoothing: antialiased; text-rendering: geometricprecision; color: rgb(250, 250, 250); font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 440; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(22, 22, 22); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: contents;">
# | Test | Type | Setup | Assert
-- | -- | -- | -- | --
1 | HandleAuthenticateAsync_Fail_WhenSecretKeyIsEmptyOrNotProvided | Theory "", null | SecretKey = ""/null, no header | !Succeeded, Failure.Message == "API key is not configured on the server."
2 | HandleAuthenticateAsync_NoResult_NoHeaderProvided | Fact | SecretKey = "test-secret-key", no header | !Succeeded, Failure == null, None == true → results in 401 via Authorize
3 | HandleAuthenticateAsync_Fail_InvalidApiKey | Fact | SecretKey = "test-secret-key", header "invalid-api" | !Succeeded, Failure.Message == "Invalid API key." (covers different length + FixedTimeEquals)
4 | HandleAuthenticateAsync_Success_WhenKeyMatches | Fact | SecretKey = "test-secret-key", matching header | Succeeded, Principal.Identity.Name == "static-client"

</div><!--EndFragment-->
</body>
</html>


