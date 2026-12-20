# Batter Life

A bakery storefront prototype in C# with ASP.NET Core MVC, Razor views, and SQL Server. It includes a seeded product catalog, reviews, a session-based shopping cart, and a contact form.

## Code

- [Controllers](BatterLife/Controllers/) handle catalog, cart, and form requests.
- [Services](BatterLife/Services/) and [repositories](BatterLife/Repositories/) handle application logic and persistence.
- [Database initializer](BatterLife/Utilities/DbInitializer.cs) seeds a fresh local database with sample products and categories.

## Run locally

Install the .NET 9 SDK and set up a local SQL Server database. Set `ConnectionStrings__BatterLifeDb` in your environment to your local SQL Server connection string. Then run from the repository root:

```bash
dotnet run --project BatterLife/BatterLife.csproj --launch-profile http
```

Open [http://localhost:5197](http://localhost:5197) and browse the catalog. The account screens are prototypes. The separate [BatterDays](BatterDays/) folder contains the React/Vite experiment.
