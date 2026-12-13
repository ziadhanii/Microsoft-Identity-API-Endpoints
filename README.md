# Microsoft Identity API Endpoints

A small ASP.NET Core (.NET 9) API that uses the built-in Identity API endpoints, so registration, login, token refresh and account management come from the framework instead of hand-written controllers.

## What it does

`AddIdentityApiEndpoints<IdentityUser>()` plus `MapIdentityApi<IdentityUser>()` expose the standard endpoints:

- `POST /register` — create a user
- `POST /login` — returns an access token and a refresh token
- `POST /refresh` — exchange a refresh token for a new access token
- `/manage/info` — read and update the current user's profile
- `/manage/2fa`, `/forgotPassword`, `/resetPassword`, `/confirmEmail`, `/resendConfirmationEmail`

Users and tokens are stored through EF Core with SQL Server. The OpenAPI document is served at `/openapi/v1.json` and Swagger UI is mounted at the site root.

## Stack

- ASP.NET Core 9 minimal API
- ASP.NET Core Identity (`IdentityUser`) with EF Core stores
- Entity Framework Core 9 + SQL Server (initial migration included)
- Microsoft.AspNetCore.OpenApi with Swashbuckle Swagger UI

## Run it

1. Install the .NET 9 SDK and a SQL Server instance.
2. Update `ConnectionStrings:DefaultConnection` in `appsettings.json` if you are not using the local default instance.
3. Apply the migration:

   ```bash
   dotnet ef database update
   ```

4. Start the API:

   ```bash
   dotnet run
   ```

Swagger UI opens at the printed URL and lists the endpoints above.
