# Fresh Start Bank API

ASP.NET Core 10 Web API for the Fresh Start Bank portfolio project.

The initial project includes controllers, OpenAPI support, and a Linux Dockerfile. PostgreSQL access and authentication have not been implemented yet.

## Run locally

Open `Fresh Start Bank API.slnx` in Visual Studio and select the `https` launch profile, or run:

```powershell
dotnet run --launch-profile https
```

- Sample endpoint: `https://localhost:7002/weatherforecast`
- OpenAPI document (Development): `https://localhost:7002/openapi/v1.json`

Use .NET User Secrets for local credentials and environment variables in hosted environments. Do not commit passwords or database connection strings.

## Build

```powershell
dotnet build
```
