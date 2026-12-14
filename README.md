# CreditWorks Vehicle Management

**Full-stack vehicle registry with configurable weight-based classification, Azure deployment, Salesforce integration, and GitHub Actions automation.**

[![CreditWorks CI](https://github.com/Gimsara97/vehicle-management-system/actions/workflows/ci.yml/badge.svg)](https://github.com/Gimsara97/vehicle-management-system/actions/workflows/ci.yml)
[![Azure API deployment](https://github.com/Gimsara97/vehicle-management-system/actions/workflows/deploy-api.yml/badge.svg)](https://github.com/Gimsara97/vehicle-management-system/actions/workflows/deploy-api.yml)
[![Azure Static Web Apps](https://github.com/Gimsara97/vehicle-management-system/actions/workflows/azure-static-web-apps-lemon-bush-02b44a600.yml/badge.svg)](https://github.com/Gimsara97/vehicle-management-system/actions/workflows/azure-static-web-apps-lemon-bush-02b44a600.yml)
[![Salesforce sync](https://github.com/Gimsara97/vehicle-management-system/actions/workflows/salesforce-sync.yml/badge.svg)](https://github.com/Gimsara97/vehicle-management-system/actions/workflows/salesforce-sync.yml)
![.NET 10](https://img.shields.io/badge/API-.NET%2010-512BD4?logo=dotnet)
![.NET 11](https://img.shields.io/badge/Middleware-.NET%2011-512BD4?logo=dotnet)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-CC2927?logo=microsoftsqlserver)
![Salesforce](https://img.shields.io/badge/Integration-Salesforce-00A1E0?logo=salesforce)
[![Licence: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **Status — Portfolio-ready MVP.** The React frontend and ASP.NET Core API have been deployed to Azure, and a manually triggered GitHub Actions job has successfully completed a Salesforce vehicle synchronisation. **This is not a production-hardened multi-user system.** The deployed API is deliberately read-only; automated scheduled synchronisation has **not** been enabled.

## Live demo

| Resource | Link | Notes |
| --- | --- | --- |
| React web application | [Open frontend](https://lemon-bush-02b44a600.4.azurestaticapps.net/) | Azure Static Web Apps; production API writes are blocked. |
| REST API | [GET /api/vehicles](https://creditworks-api-dev-g6gpc5d9c3egbtba.eastasia-01.azurewebsites.net/api/vehicles) | Azure App Service; read operations exposed. |
| Repository | [Source code](https://github.com/Gimsara97/vehicle-management-system) | Current repository name (formerly `creditworks-vehicle-management`). |
| CI/CD | [GitHub Actions](https://github.com/Gimsara97/vehicle-management-system/actions) | Build/test, deployments and on-demand Salesforce sync. |

**Availability:** Public demo endpoints depend on the availability of the underlying Azure student/free resources and their quotas; uptime is not guaranteed.

### Screenshots

> **Screenshot placeholders — images not committed in this documentation.** Add actual application screenshots and replace these placeholders when available. Do not use screenshots containing credentials, tokens or private records.

| Vehicles | Category configuration | Salesforce dashboard |
| --- | --- | --- |
| _Add `docs/images/vehicles.png`_ | _Add `docs/images/categories.png`_ | _Add `docs/images/salesforce-dashboard.png`_ |

## Contents

- [Overview and objectives](#overview-and-objectives)
- [Capabilities](#capabilities)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Components and design principles](#components-and-design-principles)
- [Data model and classification](#data-model-and-classification)
- [Repository layout](#repository-layout)
- [Local development](#local-development)
- [Configuration](#configuration)
- [REST API](#rest-api)
- [Salesforce integration](#salesforce-integration)
- [Security](#security)
- [Testing](#testing)
- [CI/CD and deployment](#cicd-and-deployment)
- [Engineering decisions and troubleshooting](#engineering-decisions-and-troubleshooting)
- [Limitations and roadmap](#limitations-and-roadmap)
- [Contributing and licence](#contributing-and-licence)

## Overview and objectives

CreditWorks Vehicle Management is a portfolio implementation of an end-to-end vehicle registry. Its original application requirement was to register vehicles, display and sort records, maintain an editable set of vehicle weight categories, and determine each vehicle's category based on the **current** category configuration. The project was extended to demonstrate cloud hosting, CI/CD and integration with Salesforce CRM.

The engineering goals were to:

1. Separate HTTP presentation, domain rules and persistence concerns in an appropriately sized .NET solution.
2. Keep vehicle classification deterministic when administrators change category boundaries.
3. Validate complete category configurations, not only individual categories, and commit multi-record edits atomically.
4. Expose explicit JSON contracts consumed by a type-safe React frontend.
5. Demonstrate secure configuration handling and repeatable build/deployment workflows.
6. Synchronise vehicle records with Salesforce without duplicating records on every run.

This is an intentionally **pragmatic layered architecture**, not a microservices platform or a full implementation of every Clean Architecture pattern. Controllers use EF Core's `ApplicationDbContext` directly while reusable business rules live in `CreditWorks.Core`.

## Capabilities

| Area | Implemented functionality |
| --- | --- |
| Vehicle registry | Create vehicles; list vehicles and retrieve by ID; return manufacturer and resolved category. |
| Sorting | `ownerName`, `manufacturer`, `year`, `weight`; ascending/descending. |
| Manufacturer catalogue | Read seeded manufacturers; selection in the vehicle form. |
| Category administration | List, read, create, update, delete and replace the complete category configuration. |
| Category validation | Continuous, non-overlapping weight intervals; initial boundary at 0; final interval without upper bound. |
| Dynamic categorisation | Resolve category when reading vehicles rather than persisting a `CategoryId`. |
| Salesforce middleware | OAuth 2.0 client credentials; REST upsert by external ID; per-vehicle result logging. |
| Execution modes | One-shot `--sync-once`, continuous background `Worker`, and a targeted Salesforce test command. |
| Salesforce UI source | Apex controller and Lightning Web Component (LWC) dashboard with refresh and Change Data Capture subscription logic. Deployment/activation of this dashboard has **not** been independently verified. |
| DevOps | GitHub CI, Azure API deployment, Azure Static Web Apps deployment and manually dispatched Salesforce sync. |

## Technology stack

| Layer | Technologies verified in the repository |
| --- | --- |
| API | C#, ASP.NET Core Web API **.NET 10**, controllers, OpenAPI/Swashbuckle |
| Domain | `CreditWorks.Core` entities, request/response DTOs, validators and category services |
| Persistence | Entity Framework Core **10.0.12**, SQL Server provider, SQL Server, code-first migrations |
| Frontend | React **19**, TypeScript **6**, Vite **8**, native `fetch`, CSS |
| Integration worker | .NET Worker SDK **11.0**, `Microsoft.Extensions.Hosting` **11.0.0**, typed `HttpClient` |
| Salesforce | REST API **v66.0** for middleware, custom `Vehiclee__c` object, OAuth 2.0, Apex, Lightning Web Components; Salesforce DX project source API version **68.0** |
| Tests | xUnit, `Microsoft.AspNetCore.Mvc.Testing`, `WebApplicationFactory`, coverlet; scaffolded Salesforce LWC Jest test |
| Automation | GitHub Actions, `actions/setup-dotnet`, Azure OIDC login, Azure Web Apps deploy, Azure Static Web Apps deploy |
| Cloud | Azure App Service, Azure SQL Database, Azure Static Web Apps |

Version numbers describe package/project configuration inspected for this README, not promises of compatibility with future releases.

## Architecture

### High-level deployment architecture

```mermaid
flowchart TB
    U[Browser] -->|HTTPS| FE[React + TypeScript SPA<br/>Azure Static Web Apps]
    FE -->|JSON / REST| API[ASP.NET Core API<br/>Azure App Service]
    API -->|EF Core / TDS| DB[(Azure SQL Database)]
    GH[GitHub Actions<br/>Manual dispatch] -->|Run once| MW[.NET 11 Middleware]
    MW -->|GET /api/vehicles| API
    MW -->|OAuth client credentials| AUTH[Salesforce OAuth]
    MW -->|PATCH upsert by external ID| SF[(Salesforce Vehiclee__c)]
    SF --> APEX[Apex controller]
    APEX --> LWC[LWC dashboard source]
```

The frontend and worker both consume the **same** API representation; the worker does not connect directly to SQL Server. Salesforce is downstream of the CreditWorks API, not an alternate database for the web application.

### Backend component dependencies

```mermaid
flowchart LR
    UI[React pages] --> HTTP[Frontend API modules]
    HTTP --> CTRL[API controllers]
    CTRL --> CORE[Domain validators +<br/>CategoryResolver]
    CTRL --> EF[ApplicationDbContext]
    EF --> CFG[EF Core entity configurations]
    CFG --> SQL[(SQL Server)]
    SYNC[VehicleSyncService] --> CLIENT[CreditWorksApiClient]
    SYNC --> UPSERT[SalesforceVehicleService]
    UPSERT --> OAUTH[SalesforceAuthService]
```

### Typical vehicle creation

```mermaid
sequenceDiagram
    actor User
    participant Web as React frontend
    participant API as VehiclesController
    participant Domain as Validators / Resolver
    participant DB as SQL Server
    User->>Web: Submit vehicle form
    Web->>API: POST /api/vehicles
    API->>Domain: Validate request
    API->>DB: Verify manufacturer, load categories
    API->>Domain: Resolve weight category
    API->>DB: Insert vehicle
    DB-->>API: Vehicle ID
    API-->>Web: 201 Created + VehicleResponse
    Web-->>User: Show result
```

### Component responsibilities

| Component | Responsibility | Design note |
| --- | --- | --- |
| `CreditWorks.Api` | Routing, request orchestration, DI, CORS, API documentation, production write restriction. | Controllers depend directly on `ApplicationDbContext`; no repository abstraction is introduced. |
| `CreditWorks.Core` | Entities, DTOs, input validation, category-resolution and configuration rules. | Business logic can be unit-tested without HTTP/SQL Server. |
| `CreditWorks.Infrastructure` | EF Core `DbContext`, relationship mapping, constraints, indexes, migrations and seed data. | SQL Server is the persistence authority. |
| `frontend` | Vehicle/category pages, reusable components, API client, view state and input feedback. | Uses React local state rather than Redux or a client-side router. |
| `CreditWorks.Middleware` | Reads vehicles from the API; authenticates to Salesforce; maps and upserts records. | Worker mode is separate from one-shot GitHub Actions mode. |
| `dashboard-salesforce` | Salesforce DX Apex/LWC dashboard source and test scaffold. | Its production deployment and Change Data Capture configuration need separate verification. |

## Components and design principles

- **Separation of concerns:** domain rules reside in `Core`; SQL-specific mapping resides in `Infrastructure`; controllers and React pages coordinate application entry points.
- **Dependency injection:** ASP.NET Core registers `ApplicationDbContext` and domain services as scoped; the worker uses typed `HttpClient` instances and creates a DI scope for each sync cycle.
- **Single-responsibility-oriented services:** `CategoryResolver`, `CategoryConfigurationValidator`, `SalesforceAuthService`, `SalesforceVehicleService` and `VehicleSyncService` each have a focused responsibility. This is a design property, not a claim of comprehensive SOLID compliance.
- **Explicit contracts:** `CreateVehicleRequest`, `VehicleResponse`, `CategoryResponse` and TypeScript types distinguish transport data from EF entities.
- **Read query efficiency:** API queries use `AsNoTracking()` for read-only EF operations; vehicle listing loads manufacturers and the category configuration for resolution.
- **Reliability:** the middleware catches/logs per-record failures, completes its batch, then throws if failures occurred; the one-shot process returns an unsuccessful status on exceptions.
- **Idempotent destination addressing:** Salesforce upsert uses the immutable CreditWorks vehicle ID as an external key, allowing repeated syncs to update the same Salesforce record. This does **not** implement conflict reconciliation or deletion propagation.

## Data model and classification

### Entity relationship diagram

```mermaid
erDiagram
    MANUFACTURERS ||--o{ VEHICLES : produces
    MANUFACTURERS {
        int Id PK
        string Name UK
    }
    VEHICLES {
        int Id PK
        string OwnerName
        int ManufacturerId FK
        int YearOfManufacture
        decimal WeightKg
        datetime CreatedAtUtc
    }
    VEHICLE_CATEGORIES {
        int Id PK
        string Name UK
        decimal MinWeightKg
        decimal MaxWeightKg_nullable
        string IconKey
    }
```

**Important:** `VehicleCategories` has **no database foreign key** to `Vehicles`. Categories are calculated dynamically from `WeightKg` and the current category rules.

Key schema rules verified in EF Core configuration:

| Field / rule | Configuration |
| --- | --- |
| `Vehicles.OwnerName` | Required; maximum 150 characters |
| `Vehicles.WeightKg` | `decimal(10,2)`, greater than zero |
| `Vehicles.ManufacturerId` | Required FK; `DeleteBehavior.Restrict` |
| `Manufacturers.Name` | Required; unique; maximum 100 characters |
| `VehicleCategories.Name` | Required; unique; maximum 100 characters |
| `VehicleCategories.IconKey` | Required; maximum 50 characters |
| Category weights | `decimal(10,2)`; non-negative lower bound; upper bound null or greater than lower bound |

### Classification semantics

Ranges are **minimum inclusive / maximum exclusive**:

```text
Light:  [0, 500)
Medium: [500, 2500)
Heavy:  [2500, +infinity)
```

A vehicle weighing `500 kg` is **Medium**, and a vehicle weighing `2500 kg` is **Heavy**. `CategoryResolver` matches exactly one range or raises an error if the configuration cannot classify the weight.

`CategoryConfigurationValidator` requires at least one category, a first lower boundary of `0`, no gaps or overlaps, and an open-ended final range. The complete replacement endpoint verifies names and IDs, then uses an EF Core database transaction to apply additions, updates and removals together.

**Why derive categories?** Changing a boundary automatically reclassifies existing records on the next read without a bulk database update. The trade-off is that historical classifications are not preserved, and every vehicle response depends on a valid current category configuration.

### Migrations and seed data

The repository contains `src/CreditWorks.Infrastructure/Data/Migrations/20260926222622_InitialCreate.cs` and its model snapshot. The initial migration seeds:

- Manufacturers: Mazda, Mercedes, Honda, Ferrari, Toyota.
- Categories: Light (`0–500`), Medium (`500–2500`), Heavy (`2500+`) with icon keys.

No vehicle records are part of the seed data.

## Repository layout

```text
vehicle-management-system/
├── .github/workflows/
│   ├── ci.yml
│   ├── deploy-api.yml
│   ├── azure-static-web-apps-lemon-bush-02b44a600.yml
│   └── salesforce-sync.yml
├── src/
│   ├── CreditWorks.Api/
│   │   ├── Controllers/
│   │   ├── Program.cs
│   │   └── appsettings.json
│   ├── CreditWorks.Core/
│   │   ├── DTOs/
│   │   ├── Entities/
│   │   ├── Services/
│   │   └── Validation/
│   ├── CreditWorks.Infrastructure/
│   │   └── Data/
│   │       ├── ApplicationDbContext.cs
│   │       ├── Configurations/
│   │       └── Migrations/
│   └── CreditWorks.Middleware/
│       ├── Models/
│       ├── Services/
│       ├── Workers/
│       └── Program.cs
├── tests/
│   ├── CreditWorks.UnitTests/
│   └── CreditWorks.IntegrationTests/
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── styles/
│   │   └── types/
│   └── package.json
├── dashboard-salesforce/
│   ├── force-app/main/default/classes/
│   ├── force-app/main/default/lwc/
│   ├── sfdx-project.json
│   └── package.json
├── CreditWorks.VehicleManagement.slnx
├── LICENSE
└── README.md
```

## Local development

### Prerequisites

- Git.
- **.NET 10 SDK** for the backend/test projects; **.NET 11 SDK** for the middleware and whole-solution build. Check installed SDKs with `dotnet --list-sdks`.
- **SQL Server Express/Developer or LocalDB** and permission to create a local database. The committed API settings default to a Windows `SQLEXPRESS` instance; replace this locally if necessary.
- Node.js **22** and npm for the React build (matching the CI workflow).
- Optional: `dotnet-ef` CLI tool matching EF Core 10, Salesforce developer org and Salesforce CLI for integration/dashboard work.

### 1. Clone

```bash
git clone https://github.com/Gimsara97/vehicle-management-system.git
cd vehicle-management-system
```

### 2. Configure SQL Server (without committing credentials)

The API reads `ConnectionStrings:DefaultConnection`. Example for a local Windows LocalDB installation (PowerShell):

```powershell
cd src/CreditWorks.Api
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=(localdb)\MSSQLLocalDB;Database=CreditWorksVehicleManagement;Trusted_Connection=True;TrustServerCertificate=True"
cd ../..
```

For SQL Server Express, use your actual instance name. For remote SQL Server, supply a securely stored connection string; do **not** commit passwords or connection strings to source control. `TrustServerCertificate=True` in the local example is a development convenience, not a recommended production security setting.

### 3. Restore, build and apply migrations

```bash
dotnet restore CreditWorks.VehicleManagement.slnx
dotnet build CreditWorks.VehicleManagement.slnx --configuration Release
```

Install/update `dotnet-ef` (once per workstation) and apply the checked-in migration:

```bash
dotnet tool install --global dotnet-ef --version 10.0.12
dotnet ef database update --project src/CreditWorks.Infrastructure --startup-project src/CreditWorks.Api
```

If `dotnet-ef` is already installed, update it to a compatible EF Core 10 version instead. The migration creates tables, indexes, constraints and seed records.

### 4. Start the API

```bash
dotnet run --project src/CreditWorks.Api
```

The local launch settings define the listening URLs; use the URL printed in the terminal. When running with `ASPNETCORE_ENVIRONMENT=Development`, Swagger UI and OpenAPI are available through the configured development endpoints (typically `/swagger` and `/openapi/v1.json`).

### 5. Start the frontend

```bash
cd frontend
npm ci
```

Create `frontend/.env.local` (do not commit it):

```dotenv
VITE_API_BASE_URL=http://localhost:5146
```

**Adjust the value to the API origin printed at startup**; omit the trailing slash because `httpClient.ts` concatenates it with paths beginning with `/api/`. The API's CORS policy allows `http://localhost:5173`.

```bash
npm run dev
```

Open the localhost URL printed by Vite. Locally, the `Development` environment permits vehicle creation and category changes; the deployed production API rejects writes.

### 6. Optional Salesforce middleware

Set Salesforce client credentials as **.NET User Secrets** for the worker, and override the API URL when not using the default localhost port:

```powershell
cd src/CreditWorks.Middleware
dotnet user-secrets set "Salesforce:ClientId" "<YOUR_SALESFORCE_CLIENT_ID>"
dotnet user-secrets set "Salesforce:ClientSecret" "<YOUR_SALESFORCE_CLIENT_SECRET>"
cd ../..
$env:CreditWorksApi__BaseUrl = "http://localhost:5146/"
dotnet run --project src/CreditWorks.Middleware -- --sync-once
```

The org's `Salesforce:LoginUrl` and `Salesforce:ApiVersion` are read from middleware configuration; replace the example org URL with your own Salesforce org when configuring another installation. Use the org's appropriate Connected App / External Client App with OAuth client-credentials permissions and a designated run-as user.

**One-shot vs continuous mode:** `--sync-once` performs one batch and exits. Running without a mode starts `Worker`, which immediately synchronises and then repeats at `Synchronization:IntervalSeconds` (default `60`). Do not use continuous mode in a short-lived GitHub Actions job. The `--test-salesforce-vehicle` command targets vehicle ID `1` and is a development diagnostic, not an automated integration test.

## Configuration

Configuration follows ASP.NET Core/.NET conventions: `appsettings.json`, environment-specific settings, environment variables using `__` as nested-key separators, and local .NET User Secrets.

| Setting | Consumed by | Purpose | Handling |
| --- | --- | --- | --- |
| `ConnectionStrings__DefaultConnection` | API | SQL Server connection | Secret/app-service configuration; never commit credentials |
| `VITE_API_BASE_URL` | Frontend build | API origin | Public build-time value; **not secret** |
| `CreditWorksApi__BaseUrl` | Middleware | CreditWorks API origin | Configured in GitHub Actions for cloud run |
| `Salesforce__LoginUrl` | Middleware | Salesforce org OAuth origin | Non-secret configuration; use correct org |
| `Salesforce__ApiVersion` | Middleware | REST version (currently `v66.0`) | Non-secret configuration |
| `Salesforce__ClientId` | Middleware | OAuth client ID | User Secrets / `SALESFORCE_CLIENT_ID` GitHub Secret |
| `Salesforce__ClientSecret` | Middleware | OAuth client secret | User Secrets / `SALESFORCE_CLIENT_SECRET` GitHub Secret |
| `Synchronization__IntervalSeconds` | Continuous worker | Repeat interval (default 60 s) | Not used to schedule GitHub Actions |
| `DOTNET_ENVIRONMENT` | Middleware | Selects .NET environment | Workflow currently sets `Development` to use available configuration |

GitHub Actions also uses `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` for Azure OIDC login, and the Azure Static Web Apps deployment-token secret. These should remain in GitHub repository secrets, not in README examples with real values.

## REST API

### Endpoint inventory

Routes below were checked against the controller source. The published production API allows **GET only**; POST, PUT, PATCH and DELETE return `403` outside Development. Use a local Development instance to test writes.

| Method | Endpoint | Behaviour |
| --- | --- | --- |
| `GET` | `/api/vehicles` | List vehicles; sorting via `sortBy` / `sortDirection` |
| `GET` | `/api/vehicles/{id}` | Retrieve a vehicle by integer ID |
| `POST` | `/api/vehicles` | Validate and create a vehicle; `201 Created` |
| `GET` | `/api/manufacturers` | List seeded manufacturers alphabetically |
| `GET` | `/api/categories` | List weight categories |
| `GET` | `/api/categories/{id}` | Read a category |
| `POST` | `/api/categories` | Create a category while preserving valid configuration |
| `PUT` | `/api/categories/{id}` | Update a category while preserving valid configuration |
| `DELETE` | `/api/categories/{id}` | Delete only when configuration remains valid; `204 No Content` |
| `PUT` | `/api/categories/configuration` | Atomically replace the complete category configuration |

The current backend does **not** implement `PUT`/`DELETE /api/vehicles`, manufacturer creation or user management. React currently uses vehicle list/create and full category-configuration operations.

**Sorting:** `sortBy=ownerName|manufacturer|year|weight` and `sortDirection=asc|desc` (defaults: `ownerName`, `asc`). An unknown field falls back to owner-name sorting.

### Example: create a vehicle (Development environment)

```http
POST /api/vehicles
Content-Type: application/json

{
  "ownerName": "Example Owner",
  "manufacturerId": 1,
  "yearOfManufacture": 2022,
  "weightKg": 1850.50
}
```

Example **response shape** (illustrative values, not a live fixture):

```json
{
  "id": 1,
  "ownerName": "Example Owner",
  "manufacturer": { "id": 1, "name": "Mazda" },
  "yearOfManufacture": 2022,
  "weightKg": 1850.50,
  "category": {
    "id": 2,
    "name": "Medium",
    "minWeightKg": 500,
    "maxWeightKg": 2500,
    "iconKey": "airport_shuttle"
  }
}
```

Validation includes nonempty owner (max 150 characters), valid manufacturer, year from 1886 through current year plus one, positive weight and at most two decimal places. API responses may include `errors`, `error`, or a problem-details response depending on the failure path.

### Example: replace all category boundaries (Development environment)

```http
PUT /api/categories/configuration
Content-Type: application/json

[
  {"id": 1, "name": "Light", "minWeightKg": 0, "maxWeightKg": 500, "iconKey": "directions_car"},
  {"id": 2, "name": "Medium", "minWeightKg": 500, "maxWeightKg": 2000, "iconKey": "airport_shuttle"},
  {"id": 3, "name": "Heavy", "minWeightKg": 2000, "maxWeightKg": null, "iconKey": "local_shipping"}
]
```

An existing vehicle weighing `2200 kg` changes from Medium to Heavy **without changing its stored vehicle row**. The request describes the whole desired category configuration: existing IDs update, new items without IDs are inserted, and omitted existing IDs are removed. The implementation wraps database writes in a transaction.

## Salesforce integration

The middleware retrieves the complete vehicle collection using the CreditWorks API and upserts each record into Salesforce's custom `Vehiclee__c` object. The object name has **two `e` characters** in `Vehiclee` and must match your Salesforce metadata.

### Authentication flow

```mermaid
sequenceDiagram
    participant Job as .NET middleware
    participant OAuth as Salesforce OAuth endpoint
    participant CRM as Salesforce REST API
    Job->>OAuth: POST /services/oauth2/token\ngrant_type=client_credentials
    Note over Job,OAuth: Client ID and secret supplied at runtime
    OAuth-->>Job: Bearer token + instance_url
    Job->>CRM: PATCH /services/data/v66.0/sobjects/Vehiclee__c/External_Vehicle_ID__c/{id}
    Note over Job,CRM: Authorization: Bearer token
    CRM-->>Job: 201 Created or 200/204 Success
```

`SalesforceAuthService` validates the OAuth response, bearer token type and HTTPS instance URL. The worker does not expose client credentials in checked-in code.

### Record mapping

| CreditWorks source | Salesforce field |
| --- | --- |
| Vehicle `Id` | URL external key `External_Vehicle_ID__c` |
| Derived `Vehicle-{Id}` | `Name` |
| `OwnerName` | `Owner_Name__c` |
| `Manufacturer.Name` | `Manufacturer__c` |
| `YearOfManufacture` | `Manufacture_Year__c` |
| `WeightKg` | `Weight__c` |
| `Category.Name` | `Category__c` |

`External_Vehicle_ID__c` was validated against the Salesforce describe endpoint as an **External ID** and **Unique** field. Using it in the PATCH URL makes repeated synchronisation of an existing CreditWorks ID address the same CRM record.

### One-shot data synchronisation

```mermaid
flowchart TD
    START([GitHub workflow_dispatch]) --> BUILD[Restore and build middleware]
    BUILD --> ONCE[Start DLL with --sync-once]
    ONCE --> GET[GET CreditWorks vehicles]
    GET --> LOOP{Vehicles remaining?}
    LOOP -->|Yes| TOKEN[Acquire Salesforce OAuth token]
    TOKEN --> PATCH[PATCH external-ID upsert]
    PATCH --> RESULT{Successful?}
    RESULT -->|Yes| COUNTOK[Increment success count]
    RESULT -->|No| COUNTFAIL[Log failure / increment failure count]
    COUNTOK --> LOOP
    COUNTFAIL --> LOOP
    LOOP -->|No| FAILED{Any failures?}
    FAILED -->|Yes| ERROR([Throw and fail job])
    FAILED -->|No| END([Exit successfully])
```

The source also contains a long-lived `BackgroundService` using `PeriodicTimer`, intended for suitable continuously running hosts or local operation. The **deployed automation** uses one-shot execution because long-running workers are inappropriate for short-lived CI runners.

### Salesforce dashboard source

`dashboard-salesforce` includes an Apex `CreditWorksVehicleController` (`with sharing`, `WITH USER_MODE`, max 200 records) and an LWC `creditWorksVehicleDashboard` that displays vehicle fields, refreshes Apex data and attempts to subscribe to `/data/Vehiclee__ChangeEvent` through `lightning/empApi`.

The dashboard code is present, but successful deployment, assignment to a Salesforce page, event enablement and permission configuration are **not demonstrated by the repository alone**. This is separate from the verified middleware-to-Salesforce sync.

## Security

### Implemented controls

- **Secrets outside source:** Salesforce OAuth values are supplied through .NET User Secrets or GitHub Actions Secrets; Azure deployment credentials are supplied as workflow secrets.
- **Azure OIDC:** API deployment requests an OpenID Connect token (`id-token: write`) and logs in via `azure/login`, rather than committing an Azure password.
- **Read-only published API:** non-Development requests using POST, PUT, PATCH or DELETE receive `403 Forbidden`; GET endpoints remain accessible.
- **CORS allow-list:** localhost Vite (`http://localhost:5173`) and the deployed Static Web Apps origin are explicitly permitted.
- **Input and persistence checks:** domain validation plus EF Core unique indexes, FK restrictions and weight constraints.
- **Salesforce access:** OAuth bearer-token API calls; Apex dashboard queries are declared `with sharing` and `WITH USER_MODE`.

### Boundaries and risks

**The API does not implement authentication or role-based authorisation for callers.** The production write restriction is a temporary control, not a replacement for JWT/session authentication and authorisation. CORS controls browser origins, not arbitrary HTTP clients. The production GET endpoints expose vehicle data, including owner names; do not use this demo to store private customer information.

Other areas to harden before genuine production use: HTTPS enforcement (`UseHttpsRedirection` is currently commented out), centralised exception handling, rate limiting, ownership-based access control, secret rotation, structured audit logs and verification of Salesforce permissions/event subscriptions. Test/local SQL connection settings are not production connection guidance.

## Testing

| Suite / verification | Coverage or observed outcome | CI status |
| --- | --- | --- |
| .NET unit tests | `CategoryResolver`, vehicle/category validators, full category-configuration validator; boundary and invalid-input cases | `ci.yml` and API deployment workflow run this project |
| .NET integration test | `CategoryConfigurationTests` creates a `2200 kg` vehicle and verifies Medium → Heavy classification after updating category thresholds | Source exists; **not currently executed by the CI workflows** |
| Frontend | `npm run build` executes `tsc -b` and `vite build`; `npm run lint` available separately | CI builds frontend; no frontend unit-test suite verified |
| Salesforce LWC | Jest configuration and a generated placeholder test | Not evidence of tested dashboard behaviour |
| Salesforce integration | User-observed successful OAuth and external-ID upserts; one-shot GitHub Actions run completed successfully | Manual cloud integration smoke test, **not an automated assertion suite** |

### Run tests locally

```bash
# Business-rule unit tests
dotnet test tests/CreditWorks.UnitTests/CreditWorks.UnitTests.csproj --configuration Release

# HTTP / EF Core integration test (requires Windows LocalDB as configured in its factory)
dotnet test tests/CreditWorks.IntegrationTests/CreditWorks.IntegrationTests.csproj --configuration Release

# Build and lint the React app
cd frontend
npm ci
npm run build
npm run lint
```

The integration-test factory points at `(localdb)\MSSQLLocalDB`, resets a dedicated test database using `EnsureDeletedAsync`/`EnsureCreatedAsync`, and runs in the `Testing` environment. Do not run against an important database. CI currently omits this test project and the Salesforce dashboard tests. **No code-coverage percentage is claimed.**

## CI/CD and deployment

### Pipeline design

```mermaid
flowchart LR
    PR[Pull request / push] --> CI[ci.yml<br/>.NET build/unit tests<br/>React build]
    MAIN[Push to main] --> APIGATE{src / tests / solution\nor workflow changed?}
    APIGATE -->|Yes| API[deploy-api.yml<br/>Build + unit tests]
    API --> ART[Upload API artifact]
    ART --> OIDC[Azure OIDC login]
    OIDC --> APP[Azure App Service]
    MAIN --> STATIC[Azure Static Web Apps<br/>Build/deploy frontend]
    MANUAL[Manual Run workflow] --> SF[salesforce-sync.yml<br/>.NET 11 build + sync once]
    SF --> CRM[Salesforce]
```

| Workflow | Trigger | Important behaviour |
| --- | --- | --- |
| [`ci.yml`](.github/workflows/ci.yml) | Push to `main`/`feature/**`; PR to `main` | Restores/builds `.slnx`, runs .NET **unit** tests; separate Node 22 React build. |
| [`deploy-api.yml`](.github/workflows/deploy-api.yml) | Push to `main` when `src/**`, `tests/**`, `.slnx` or workflow changes | Build/test/publish API; short-lived artifact; OIDC Azure login; deploy `creditworks-api-dev`. |
| [`azure-static-web-apps-lemon-bush-02b44a600.yml`](.github/workflows/azure-static-web-apps-lemon-bush-02b44a600.yml) | Push/PR lifecycle against `main` | Builds `frontend` to `dist`; injects `VITE_API_BASE_URL`; manages PR previews. |
| [`salesforce-sync.yml`](.github/workflows/salesforce-sync.yml) | **`workflow_dispatch` only** | Builds .NET 11 worker; runs compiled DLL with `--sync-once`; injects OAuth secrets; `timeout-minutes: 10`. |

**Operational verification:** The GitHub Actions Salesforce integration was initially stuck for several hours because the committed `Program.cs` lacked the `--sync-once` branch. The corrected implementation was merged and a subsequent manual run was reported successful. The job remains **manual**, not periodically scheduled. Workflow badges show GitHub's current reported status; they are not substitutes for integration-test coverage.

### Hosting details

| Service | Deployment |
| --- | --- |
| React | Azure Static Web Apps (free-tier project deployment) |
| ASP.NET Core API | Azure App Service (`creditworks-api-dev`) |
| Relational database | Azure SQL Database; EF Core migration-managed |
| Middleware | GitHub-hosted Actions runner **on manual dispatch**; not a continuously deployed service |
| Salesforce | Developer org; OAuth client credentials and custom object |

The project was deployed using Azure for Students/free-tier resources and no separate paid always-on middleware host. **Free usage is conditional on plan quotas, runner billing eligibility and subscription status**, and the user's student credit expiration can affect demo availability. Always check Azure cost/budget settings before repurposing this architecture.

## Engineering decisions and troubleshooting

| Decision / incident | Implementation and rationale | Trade-off / outcome |
| --- | --- | --- |
| Dynamic category mapping | Derive from current category table via `CategoryResolver`. | No stale stored category; historical classification not retained. |
| Replace full category configuration | Validate global invariants and write within a DB transaction. | Simpler consistent configuration, but callers must submit the entire desired set. |
| Layered monolith | Three .NET API/Core/Infrastructure projects, plus separate worker. | Clear responsibilities without unnecessary distributed-system overhead; controllers still use `DbContext` directly. |
| Salesforce upsert key | External ID from CreditWorks vehicle integer ID. | Repeatable updates; no deletes, conflict detection or source-version reconciliation. |
| Azure App Service cold start | Increased typed HTTP client timeout from 30 to **90 seconds** after an initial timeout. | More tolerance of cold starts; not a latency SLA or retry policy. |
| Continuous job in GitHub Actions | Added missing `--sync-once` branch; run compiled DLL explicitly; impose 10-minute timeout. | Stops runner-minute waste; on-demand sync does not provide near-real-time guarantees. |
| Protect demo writes | Return `403` for non-GET methods outside Development. | Protects data from casual public mutation, but also disables production UI write actions. |
| Hosting costs | Use existing Azure student/free allowances and GitHub Actions runner rather than another paid always-on host. | Resource quotas, cold starts and manual execution. |

## Limitations and roadmap

### Known limitations

- **Portfolio MVP, not production-ready:** API authentication, authorisation and per-user isolation are absent.
- **Published frontend is effectively read-only:** production API write methods return `403`; the UI may still render forms/actions that cannot persist changes in that environment.
- **Sync is not scheduled:** `salesforce-sync.yml` requires manual dispatch; Salesforce may not immediately reflect changes.
- **One-way synchronisation:** no Salesforce-to-CreditWorks writes, delete reconciliation, durable sync checkpoints, queues or incremental change tracking.
- **Current sync behaviour:** fetches all vehicles, authenticates per upsert, and makes individual PATCH calls; performance and API quota usage will grow with dataset size.
- **Testing gaps:** CI runs unit tests and frontend build but not SQL-backed integration tests, LWC behaviour tests or end-to-end cross-system automated tests.
- **Platform dependence:** the SQL-backed integration test assumes Windows LocalDB; the public Azure resources may cold-start or become unavailable due to limits.
- **Salesforce dashboard:** checked-in source is not proof of a deployed LWC, enabled Change Data Capture or configured Salesforce permissions.

### Proposed improvements (not implemented)

1. Add API JWT/OIDC authentication and role-based authorisation; enable safe production write operations.
2. Add an integration-test database strategy runnable on Linux CI, plus end-to-end frontend/API tests.
3. Schedule controlled one-shot Salesforce syncs after confirming Actions usage eligibility; add failure alerts and run history.
4. Introduce incremental sync, token caching, bounded retries with backoff, circuit breaking, and API-rate-limit handling.
5. Add reconciliation for deleted records and data drift, durable checkpoints and integration observability.
6. Verify/deploy the LWC dashboard and enable Change Data Capture only after Salesforce metadata and access controls are configured.
7. Add screenshots, API examples generated from OpenAPI, and structured monitoring dashboards.

## Contributing and licence

Contributions, bug reports and design discussions are welcome through [GitHub Issues](https://github.com/Gimsara97/vehicle-management-system/issues). For code changes, create a feature branch and submit a pull request with reproducible testing instructions. Keep secrets out of commits and avoid modifying public cloud resources without permission.

Distributed under the **MIT License**; see [LICENSE](LICENSE).

**Author:** [Gimsara Kulathunga](https://github.com/Gimsara97)  
**Repository:** [github.com/Gimsara97/vehicle-management-system](https://github.com/Gimsara97/vehicle-management-system)

---

*Documentation reflects repository source and implementation history reviewed on 14 December 2026. Cloud health, Salesforce dashboard deployment and third-party account settings were not independently audited. Where examples show response payloads or local connection strings, they are explicitly illustrative.*