## Render.com Deployment

### Select Service Type

- Select the `Web Services` option

### Configure the Repository

- Recommendation: Use a Git Provider to manage Render's access to our repositories

- If the repository is public: Public Git Repository

### Configuration

#### Options

- Source Code: leave as default
- Name: leave as default
- Project (Optional): Separation by project is recommended
- Language (runtime environment): Docker
- Branch: main
- Region: recommended near to you
- Root Directory: RestFullApiKey

#### Environment Variables

- SecretKey: `your secret`
- Turnstile__SecretKey: `your secret`
- ASPNETCORE_URLS: `http://+:${PORT}`

#### Render flow
user IP → Cloudflare → Render proxy → my container

#### Notes
- OpenAPI/Scalar are only mapped in `Development` — to validate in the cloud you need to enable them or use another tool.
- Deploy and validate with `/`, `/secure` + `X-API-KEY` header and `/userip` + `X-API-KEY` header.