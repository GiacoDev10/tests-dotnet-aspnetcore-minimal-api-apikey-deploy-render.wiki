Resource: <br>
[Work with environment variables](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-10.0&tabs=windows%2Cpowershell#work-with-environment-variables)
[User secrets with Visual Studio](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-10.0&tabs=windows%2Cpowershell#manage-user-secrets-with-visual-studio)

***
Generate test secret key (256 bits):
```
openssl rand -base64 32
```
Add prefix to your secret like: ``sk_live_, sk_test_, pk_live_`` identifies the key type at a glance. sk_ for secret keys, pk_ for publishable keys, _live for production, _test for sandbox. 

Secret key will looks like "sk_test_1df7Y8Mpz8EkBGRzel4ss+m/qexIg6hrCS6pVr9ZvLk="