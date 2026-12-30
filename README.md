# E-Commerce Web API

RESTful e-commerce backend built with ASP.NET Core 8 following Clean Architecture.

## Features

- Products with brand/type filtering, search, sorting and pagination
- Shopping basket stored in Redis, and response caching for the product list
- Registration, login and user address with ASP.NET Core Identity and JWT
- Orders and delivery methods
- Stripe payment intents and webhook handling

## Tech Stack

ASP.NET Core 8, Entity Framework Core, SQL Server, Redis, AutoMapper, Stripe, Swagger

## Project Structure

| Project | Responsibility |
|---|---|
| `E_Commerce.Domain` | Entities and repository contracts |
| `E_Commerce.Application` | Services, DTOs, specifications, mapping profiles |
| `E_Commerce.Infrastructure` | EF Core, Identity, Redis, Stripe |
| `E_Commerce.API` | Controllers and configuration |

## Getting Started

Requirements: .NET 8 SDK, SQL Server, Redis, and a Stripe test account.

1. Check the connection strings in `E_Commerce.API/appsettings.json`.
2. Set the secrets:

```bash
cd E_Commerce.API
dotnet user-secrets set "JWT:SecretKey" "<random string, 32+ characters>"
dotnet user-secrets set "Stripe:SecretKey" "<your Stripe test key>"
dotnet user-secrets set "Stripe:WebHookSecret" "<your webhook signing secret>"
```

3. Run the API (migrations are applied on startup):

```bash
dotnet run --launch-profile https
```

4. Open `https://localhost:7111/swagger`.

To receive Stripe events locally:

```bash
stripe listen --forward-to https://localhost:7111/api/Payments/webhook
```
