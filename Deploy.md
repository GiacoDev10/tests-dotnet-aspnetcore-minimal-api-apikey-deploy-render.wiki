## 7. Render.com Deployment (Pending verify process)

1. Connect the repo or push the Docker image.
2. Set Env Vars: `SecretKey=***`, `ASPNETCORE_URLS=http://+:8080`.
3. Deploy and validate with `/` and `/secure` + `X-API-KEY` header.
4. Note: OpenAPI/Scalar are only mapped in `Development` — to validate in the cloud you need to enable them or use another tool.
