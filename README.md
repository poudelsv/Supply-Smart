# SupplySmart

Inventory management and forecasting for clinics. SupplySmart tracks stock across storage locations, records every inventory movement, and forecasts which supplies will run short so managers know what to reorder and when.

**[Live demo](https://supplysmart-dev.blackgrass-3604f914.eastus2.azurecontainerapps.io)**. The demo runs on Azure Container Apps and can take about 30 seconds to wake up on the first visit.

## Features

| Page | What it does |
| --- | --- |
| Dashboard | Shows consumption trends, expiration risk, upcoming procedure demand warnings, and recent activity. |
| Storage | Browses the storage hierarchy and the contents of each container. |
| Catalog | Maintains supply items with a compliance audit trail. |
| Forecast | Projects inventory over a chosen horizon from current stock and usage, flags items at risk of shortage, and recommends order quantities. |
| Reports | Shows high-turnover consumption, inventory health and expiration, and a compliance and activity ledger. |
| Settings | Manages the subscription tier and invites users by email. |

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS, TanStack Query, React Router |
| Backend | C#, ASP.NET Core (.NET 10) minimal API endpoints, JWT authentication |
| Data | Entity Framework Core, SQL Server |
| Delivery | Docker (multi-stage build), GitHub Actions, Azure Container Registry, Azure Container Apps |
| API testing | Postman |

## Project structure

```
SupplySmart.Host/          ASP.NET Core host: startup, configuration, and the served React build
SupplySmart.Endpoints/     REST API endpoint definitions and route mapping
SupplySmart.Domain/        Business services, including ForecastService
SupplySmart.Integrations/  EF Core DbContext, models, migrations, and repositories
web/                       React and TypeScript single-page app
.github/workflows/         Build and deploy pipelines for dev, test, and prod
```

## My contribution: inventory forecasting

I built the forecasting feature across the full stack ([commit 0e26aa2](https://github.com/poudelsv/Supply-Smart/commit/0e26aa2)):

- **Forecast service (C#).** `ForecastService` projects each item's stock over a configurable horizon from current quantity and usage history, flags items at risk of shortage, and calculates suggested order quantities.
- **REST API.** Added forecast endpoints in `SupplySmart.Endpoints` and tested them with Postman.
- **Data model.** Added an `InventoryTransaction` entity and an EF Core migration that records item, SKU, organization, event type, and timestamp, so forecasts use item-level usage history.
- **Frontend.** Built the React and TypeScript Forecast page, its API client, and typed DTOs.

## Run locally

Requirements: .NET 10 SDK, Node.js 22, and SQL Server or SQL Server LocalDB.

```sh
# API (uses the connection string in SupplySmart.Host/appsettings.json)
dotnet ef database update --project SupplySmart.Integrations --startup-project SupplySmart.Host
dotnet run --project SupplySmart.Host

# Frontend, in a second terminal
cd web
npm install
npm run dev
```

To run everything in one container instead:

```sh
docker build -t supplysmart .
```

## Credits

SupplySmart was built by [Saurav Poudel](https://github.com/poudelsv) and [Nate Osterfeld](https://github.com/nate-osterfeld). This repository mirrors the shared codebase at [nate-osterfeld/Supply-Smart](https://github.com/nate-osterfeld/Supply-Smart). The forecasting feature above is my contribution; Nate built much of the remaining platform.
