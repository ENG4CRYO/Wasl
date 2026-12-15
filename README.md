# Wasl

A production-grade .NET 10 ride-hailing backend built with Clean Architecture, CQRS (MediatR), PostgreSQL, Redis GEO dispatch, Hangfire background scheduling, and real-time SignalR tracking.

![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7%20GEO%20%26%20Locks-DC382D?style=flat-square&logo=redis&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-Real--Time-0078D4?style=flat-square)
![Hangfire](https://img.shields.io/badge/Hangfire-Background%20Jobs-0A66C2?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![xUnit](https://img.shields.io/badge/Tests-xUnit%20%26%20NetArchTest-228B22?style=flat-square)

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Configuration](#configuration)
  - [Running Locally](#running-locally)
  - [Database Migrations](#database-migrations)
  - [Docker Compose](#docker-compose)
- [API Documentation & Endpoints](#api-documentation--endpoints)
  - [Authentication](#authentication)
  - [Profile](#profile)
  - [Driver Profile & KYC](#driver-profile--kyc)
  - [Rides & State Recovery](#rides--state-recovery)
  - [Tracking & SignalR Hub](#tracking--signalr-hub)
  - [Payments & Wallet](#payments--wallet)
  - [Driver Earnings](#driver-earnings)
  - [Admin Operations](#admin-operations)
  - [System & Built-In Web Portals](#system--built-in-web-portals)
- [Testing](#testing)
- [CI/CD](#cicd)
- [Author](#author)

---

## Overview

**Wasl** is a modular, real-time ride-hailing platform API supporting three roles: **Rider**, **Driver**, and **Admin**. It combines **Clean Architecture** with **CQRS (MediatR)** and enforces architectural boundaries automatically with **NetArchTest**.

The platform handles the complete ride lifecycle—from stateless 3-step OTP onboarding and driver KYC verification to Haversine fare estimation, expanding-radius geospatial dispatching via Redis GEO and Hangfire, race-condition-free ride acceptance with distributed Redis locks, real-time GPS streaming and state recovery over SignalR, and multi-method financial settlement (Cash, Wallet, and invisible single-use Card tokenization).

---

## Key Features

- **Stateless 3-Step OTP Onboarding & Password Recovery**: Separate Rider and Driver registration flows (`initiate-registration` → `verify-otp` → `complete-registration`) plus 3-step password reset backed by Redis OTP caching and asynchronous MailKit email delivery via `System.Threading.Channels` (`EmailBackgroundSender`). Includes a configurable `Testing` OTP bypass mode for test domains.
- **JWT Authentication & Refresh Token Rotation**: Short-lived JWT access tokens (`ClockSkew = TimeSpan.Zero`) with refresh token rotation, revocation, and SignalR query-string token support (`?access_token=...` on `/hubs`).
- **Driver KYC Uploads & Admin Review**: Drivers upload vehicle and license images plus a selfie via `multipart/form-data`. Admins review pending applications (`Pending`, `UnderReview`, `Approved`, `Rejected`), trigger real-time `ProfileReviewed` SignalR notifications, manage driver status, inspect clients, and top up user wallets.
- **Haversine Fare Estimation**: Calculates straight-line distance via the Haversine formula and computes fares using configurable `RidePricingSettings` (base fare, per-km rate, per-minute rate, average city speed, minimum fare, company commission rate, and price rounding increment).
- **Expanding-Radius Geospatial Dispatch & Distributed Locks**:
  - `RideDispatchService` queries online drivers in Redis (`Tracking:ActiveDrivers` GEO index), excludes already-notified drivers (`ride:{rideId}:excluded`), pushes `ReceiveRideRequest` events via SignalR, and schedules expanding-radius Hangfire jobs (+2 km every 60 seconds up to 10 km; auto-cancels pending rides after 5 minutes).
  - `AcceptRideCommandHandler` acquires a distributed Redis lock (`RideLock:{rideId}` with `When.NotExists`, 5-minute TTL) to prevent concurrent driver acceptance race conditions.
- **Ride State Machine & REST/SignalR State Recovery**:
  - Enforced lifecycle: `Pending` → `Accepted` → `Arrived` → `InProgress` → `Completed` (or `Cancelled`).
  - Authoritative state recovery via REST (`GET /api/v1/Rides/active`, `GET /api/v1/Rides/{id}`) and automatic SignalR `RideStatusSync` push on `OnConnectedAsync` / `ReconnectToRide` in `TrackingHub` (`/hubs/tracking`).
- **Digital Wallet & Invisible Single-Use Card Tokenization**:
  - Supports `Cash (1)`, `Card (2)`, and `Wallet (3)` payment methods with atomic `WalletTransaction` ledger entries and commission deduction.
  - `MockPaymentGatewayService` issues single-use GUIDv7 payment tokens (`POST /api/v1/Payments/tokenize`) so drivers never handle raw card details, with a fallback endpoint (`POST /api/v1/Rides/{id}/change-payment`) if a card/wallet charge fails at completion.
- **Driver Earnings & Online Session Tracking**: Aggregates completed rides, net earnings, and online minutes (`DriverOnlineLog`) synchronized periodically from Redis by `DriverSessionSyncHostedService`.
- **Bilingual Localization (`en` / `ar`)**: Request localization supporting English (default) and Arabic via `.resx` resource files (`SharedResource.en.resx`, `SharedResource.ar.resx`).
- **Built-In Web Portals**: Ready-to-use static web portals served directly from `wwwroot`:
  - **Admin Dashboard** at `/admin/index.html` (driver KYC review, user/driver management, wallet top-up).
  - **Driver Radar Portal** at `/driver/index.html` (SignalR connection, virtual GPS joystick, incoming ride dispatch & trip controls).
- **Production Hardening & Observability**: IP-based fixed-window rate limiting (`IpLimiter`: 20 req / 10s), security headers (`NetEscapades.AspNetCore.SecurityHeaders`), Brotli/Gzip response compression, Serilog console + rolling daily file logging, global exception middleware, and JSON health checks (`/health`).

---

## Architecture

```mermaid
flowchart LR
    subgraph Clients["Clients & Built-In Portals"]
        RiderApp["Rider Client"]
        DriverApp["Driver Client / Driver Portal"]
        AdminUI["Admin Portal (/admin/index.html)"]
    end

    subgraph API["Wasl.API (.NET 10)"]
        Controllers["Versioned REST Controllers (/api/v1)"]
        Hub["SignalR TrackingHub (/hubs/tracking)"]
        Middleware["Rate Limiter, Localization, Global Error, Security Headers"]
        Scalar["Scalar OpenAPI (/scalar/v1) & /health"]
    end

    subgraph App["Wasl.Application (CQRS)"]
        MediatR["MediatR Commands & Queries + FluentValidation"]
        Services["RideFareCalculator, OtpService, WalletService"]
    end

    subgraph Core["Wasl.Core (Domain)"]
        Entities["Entities & Enums (Ride, DriverProfile, WalletTransaction)"]
    end

    subgraph Infra["Wasl.Infrastructure"]
        EFCore["EF Core (AppDbContext)"]
        RedisSvc["RedisCacheService (GEO, Locks, OTP Cache)"]
        Dispatch["RideDispatchService & Hangfire Jobs"]
        BgJobs["EmailBackgroundSender & DriverSessionSyncHostedService"]
        Payment["MockPaymentGatewayService"]
    end

    subgraph Data["External Infrastructure"]
        PG[("PostgreSQL 16 (App Data + Hangfire)")]
        Redis[("Redis 7 (GEO Index, Locks, Sessions)")]
        SMTP["SMTP Server (MailKit)"]
    end

    RiderApp --> Middleware
    DriverApp --> Middleware
    AdminUI --> Middleware
    DriverApp <--> Hub
    RiderApp <--> Hub

    Middleware --> Controllers
    Controllers --> MediatR
    MediatR --> Services
    MediatR --> Core
    MediatR --> Infra
    Hub --> RedisSvc
    Hub --> EFCore

    EFCore --> PG
    Dispatch --> PG
    Dispatch --> Redis
    Dispatch --> Hub
    RedisSvc --> Redis
    BgJobs --> SMTP
    BgJobs --> PG
```

---

## Tech Stack

| Category | Technology |
| :--- | :--- |
| **Runtime & Framework** | .NET 10 (`net10.0`), ASP.NET Core Web API |
| **Architecture & Patterns** | Clean Architecture, CQRS (`MediatR` 14), Repository / DbContext Abstraction |
| **Database & ORM** | PostgreSQL 16, Entity Framework Core 10 (`Npgsql.EntityFrameworkCore.PostgreSQL`), ASP.NET Core Identity |
| **Caching, GEO & Locks** | Redis 7 (`StackExchange.Redis`) |
| **Real-Time Communication** | ASP.NET Core SignalR (`/hubs/tracking`) |
| **Background Processing** | Hangfire (`Hangfire.AspNetCore`, `Hangfire.PostgreSql`), `BackgroundService` + `System.Threading.Channels` |
| **Validation & Mapping** | `FluentValidation`, `SharpGrip.FluentValidation.AutoValidation.Mvc`, `AutoMapper` 15 |
| **API Docs & Versioning** | `Microsoft.AspNetCore.OpenApi`, `Scalar.AspNetCore`, `Asp.Versioning.Mvc` |
| **Email** | `MailKit` (SMTP with StartTLS + HTML OTP templates) |
| **Logging & Security** | `Serilog` (Console + rolling File), JWT Bearer Auth, `NetEscapades.AspNetCore.SecurityHeaders`, ASP.NET Core Rate Limiting |
| **Testing** | `xUnit`, `Moq`, `FluentAssertions`, `NetArchTest.Rules`, `EF Core InMemory`, `coverlet` |
| **Containerization & CI/CD** | Docker, Docker Compose, GitHub Actions |

---

## Project Structure

```text
Wasl/
├── .github/workflows/
│   └── deploy.yml                   # Docker Hub build/push + SSH Docker Compose deployment
├── Dockerfile                       # Multi-stage .NET 10 SDK build -> ASP.NET 10 runtime
├── docker-compose.yml               # wasl-api, redis:7-alpine, postgres:16-alpine
├── Directory.Build.props            # Shared build constants
├── Wasl.slnx                        # .NET solution file
├── Wasl.Core/                       # Domain layer (zero external layer dependencies)
│   ├── Constants/                   # Role constants (Admin, Driver, Rider)
│   ├── Entities/                    # ApplicationUser, DriverProfile, Ride, RideReview, WalletTransaction, DriverOnlineLog, RefreshToken
│   └── Enums/                       # RideStatus, PaymentMethod, DriverApprovalStatus, TransactionType
├── Wasl.Application/                # Application layer (CQRS, DTOs, Validators, Services)
│   ├── Common/                      # ApiResponse<T>, PagedList<T>, ValidationBehavior, RidePricingSettings, MoneyHelper
│   ├── Dtos/                        # Admin, Auth, Profile, Rides, Wallet DTOs
│   ├── Features/                    # MediatR Commands & Queries (Admin, Auth, DriverEarnings, DriverProfiles, Payments, Profile, Rides, Tracking, Wallet)
│   ├── Interfaces/                  # Abstractions for DbContext, Redis, Dispatch, Payment, Email, Files
│   └── Services/                    # RideFareCalculator, OtpService, WalletService, CurrentUserService
├── Wasl.Infrastructure/             # Infrastructure layer
│   ├── BackgroundJobs/              # EmailBackgroundSender, DriverSessionSyncHostedService
│   ├── Configurations/              # EF Core Fluent API entity configurations
│   ├── Data/                        # AppDbContext, RoleConfiguration, AdminSeeder
│   ├── Migrations/                  # EF Core PostgreSQL migrations
│   ├── Services/                    # RedisCacheService, RideDispatchService, MockPaymentGatewayService, ActiveRideReader, DriverSessionCacheService, EmailService, LocalFileService, TemplateService
│   └── Templates/                   # OtpEmail.html
├── Wasl.API/                        # Presentation / Web API layer
│   ├── Controllers/V1/              # 9 versioned REST controllers (/api/v1/...)
│   ├── Extensions/                  # OpenAPI, Versioning, CORS, RateLimiter, HealthChecks, Compression, Serilog, SecurityHeaders
│   ├── Hubs/                        # TrackingHub (/hubs/tracking) & CustomUserIdProvider
│   ├── Middlewares/                 # GlobalErrorHandlerMiddleware
│   ├── Resources/                   # SharedResource.en.resx & SharedResource.ar.resx
│   ├── Services/                    # DriverNotificationService (SignalR broadcaster)
│   ├── wwwroot/                     # Built-in Admin (/admin) and Driver (/driver) web portals + uploaded driver documents
│   └── Program.cs                   # Pipeline, DI, auto-migration, AdminSeeder, Scalar, Hangfire, SignalR
└── Wasl.UnitTests/                  # Automated tests
    ├── ArchitectureTests/           # NetArchTest layer & naming convention rules
    ├── TestHelpers/                 # TestDataFactory
    └── UnitTests/                   # Handler & service unit tests (Auth, Rides, Profile, Wallet, DriverEarnings, RideFareCalculator)
```

---

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [PostgreSQL 16](https://www.postgresql.org/)
- [Redis 7](https://redis.io/)
- *(Optional)* [Docker & Docker Compose](https://www.docker.com/)

### Configuration

Configure `Wasl.API/appsettings.json` (or use `dotnet user-secrets` / environment variables) before running. Never commit real credentials to source control.

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=wasl_db;Username=wasl_user;Password=YOUR_DB_PASSWORD",
    "Redis": "YOUR_REDIS_CONNECTION"
  },
  "JWT": {
    "Key": "YOUR_SUPER_SECRET_JWT_KEY_AT_LEAST_32_CHARS",
    "Issuer": "WaslAPI",
    "Audience": "WaslClients",
    "AccessTokenValidityInMinutes": 30,
    "RefreshTokenValidityInDays": 7
  },
  "AllowedOrigins": [
    "http://localhost:3000",
    "http://localhost:4200"
  ],
  "MailSettings": {
    "EmailFrom": "noreply@yourdomain.com",
    "DisplayName": "Wasl System",
    "SmtpHost": "smtp.gmail.com",
    "SmtpPort": 587,
    "SmtpUser": "YOUR_SMTP_USER",
    "SmtpPass": "YOUR_SMTP_PASSWORD"
  },
  "Testing": {
    "BypassOtp": true,
    "BypassDomain": "@test.com",
    "FixedOtpCode": "000000"
  },
  "DomainUrl": "https://localhost:7231",
  "RidePricingSettings": {
    "BaseFare": 1000,
    "PerKmRate": 250,
    "PerMinuteRate": 50,
    "MinimumFare": 2000,
    "AverageCitySpeedKmh": 40.0,
    "CompanyCommissionRate": 0.10,
    "PriceRoundingIncrement": 250
  },
  "DefaultAdmin": {
    "Email": "admin@wasl.com",
    "Password": "YOUR_ADMIN_PASSWORD"
  }
}
```

### Running Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ENG4CRYO/Wasl.git
   cd Wasl
   ```

2. **Start PostgreSQL and Redis** (locally or via Docker).

3. **Restore and run the API:**
   ```bash
   dotnet restore Wasl.slnx
   dotnet run --project Wasl.API/Wasl.API.csproj
   ```

4. **Explore the API and portals:**
   - Scalar API Reference: `https://localhost:7231/scalar/v1` (or your configured host/port)
   - Health Check: `/health`
   - Hangfire Dashboard *(Development only)*: `/hangfire`
   - Admin Portal: `/admin/index.html`
   - Driver Portal: `/driver/index.html`

### Database Migrations

`Program.cs` automatically applies pending EF Core migrations (`context.Database.Migrate()`) and seeds the default Admin account (`AdminSeeder.SeedAdminAsync`) on startup.

To create or apply migrations manually using the EF Core CLI:

```bash
dotnet ef database update --project Wasl.Infrastructure --startup-project Wasl.API
```

### Docker Compose

The included `docker-compose.yml` provisions `wasl-api` (host port `5040` → container `8080`), `redis:7-alpine` (`6379`), and `postgres:16-alpine` (`5432`).

Create a `.env` file in the repository root with placeholder-replaced values:

```env
DOCKER_USERNAME=YOUR_DOCKER_USERNAME
DB_CONNECTION_STRING=Host=postgres;Port=5432;Database=wasl_db;Username=wasl_user;Password=YOUR_DB_PASSWORD
POSTGRES_PASSWORD=YOUR_DB_PASSWORD
JWT_SECRET_KEY=YOUR_SUPER_SECRET_JWT_KEY_AT_LEAST_32_CHARS
DOMAIN_URL=http://localhost:5040
```

Then start the stack:

```bash
docker compose up -d
```

The API will be available at `http://localhost:5040` (Scalar docs at `http://localhost:5040/scalar/v1`).

---

## API Documentation & Endpoints

All REST endpoints are versioned under `/api/v1/...` and return a standardized `ApiResponse<T>` envelope. Interactive OpenAPI documentation is served via **Scalar** at `/scalar/v1`.

### Authentication

Base route: `/api/v1/Auth`

| Method | Route | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/Auth/rider/initiate-registration` | Public | Step 1: Send 6-digit OTP to rider email and return session token |
| `POST` | `/api/v1/Auth/rider/verify-otp` | Public | Step 2: Verify rider OTP and return registration token |
| `POST` | `/api/v1/Auth/rider/complete-registration` | Public | Step 3: Create rider account and issue JWT + refresh token |
| `POST` | `/api/v1/Auth/driver/initiate-registration` | Public | Step 1: Send 6-digit OTP to driver email and return session token |
| `POST` | `/api/v1/Auth/driver/verify-otp` | Public | Step 2: Verify driver OTP and return registration token |
| `POST` | `/api/v1/Auth/driver/complete-registration` | Public | Step 3: Create driver account and issue JWT + refresh token |
| `POST` | `/api/v1/Auth/login` | Public | Authenticate user and issue JWT + refresh token |
| `POST` | `/api/v1/Auth/refresh-token` | Public | Rotate refresh token and issue a new JWT |
| `POST` | `/api/v1/Auth/revoke-token` | Public | Revoke an active refresh token (logout session) |
| `POST` | `/api/v1/Auth/forgot-password` | Public | Step 1: Send password-reset OTP and return reset token |
| `POST` | `/api/v1/Auth/verify-reset-otp` | Public | Step 2: Verify password-reset OTP |
| `POST` | `/api/v1/Auth/reset-password` | Public | Step 3: Set a new password using validated reset token |

### Profile

Base route: `/api/v1/profile`

| Method | Route | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/profile/driver` | `Driver` | Get authenticated driver profile |
| `PUT` | `/api/v1/profile/driver` | `Driver` | Update authenticated driver profile |
| `GET` | `/api/v1/profile/rider` | `Rider` | Get authenticated rider profile |
| `PUT` | `/api/v1/profile/rider` | `Rider` | Update authenticated rider profile |
| `PUT` | `/api/v1/profile/rider/photo` | `Rider` | Upload/update rider profile photo (`multipart/form-data`) |

### Driver Profile & KYC

Base route: `/api/v1/driver-profile`

| Method | Route | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/driver-profile/submit` | `Driver` | Submit vehicle info & KYC documents (`VehicleImage`, `LicenseFrontImage`, `LicenseBackImage`, `SelfieImage`) via `multipart/form-data` |
| `GET` | `/api/v1/driver-profile/status` | `Driver` | Get driver approval status (`1=Pending`, `2=UnderReview`, `3=Approved`, `4=Rejected`) |

### Rides & State Recovery

Base route: `/api/v1/Rides`

| Method | Route | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/Rides/estimate` | `Rider` | Estimate fare & Haversine distance (`pickupLat`, `pickupLng`, `dropoffLat`, `dropoffLng`) |
| `POST` | `/api/v1/Rides/request` | `Rider` | Create a ride request (`Cash=1`, `Card=2`, `Wallet=3`) and trigger geospatial dispatch |
| `POST` | `/api/v1/Rides/{id}/accept` | `Driver` | Accept a pending ride (protected by Redis distributed lock) |
| `POST` | `/api/v1/Rides/{id}/arrive` | `Driver` | Transition ride from `Accepted` to `Arrived` |
| `POST` | `/api/v1/Rides/{id}/start` | `Driver` | Transition ride from `Arrived` to `InProgress` |
| `POST` | `/api/v1/Rides/{id}/complete` | `Driver` | Complete ride and settle payment (Cash/Card/Wallet) |
| `POST` | `/api/v1/Rides/{id}/change-payment` | `Driver` | Switch payment method on an in-progress ride (e.g., fallback to Cash) |
| `POST` | `/api/v1/Rides/{id}/rider-cancel` | `Rider` | Cancel ride by rider |
| `POST` | `/api/v1/Rides/{id}/driver-cancel` | `Driver` | Cancel ride by assigned driver |
| `POST` | `/api/v1/Rides/{id}/review` | `Rider` | Submit rating (1–5) and optional comment for a completed ride |
| `GET` | `/api/v1/Rides/history` | `Rider`, `Driver` | Paginated history of completed/cancelled rides |
| `GET` | `/api/v1/Rides/active` | `Rider`, `Driver` | State-recovery snapshot of the caller's active ride (or `null`) |
| `GET` | `/api/v1/Rides/{id}` | `Rider`, `Driver` | State-recovery snapshot of a specific ride with live driver coordinates (participants only) |

### Tracking & SignalR Hub

| Method / Protocol | Route | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/Tracking/location` | `Driver` | Update driver GPS in Redis GEO index and broadcast to active ride group |
| `WebSocket / SignalR` | `/hubs/tracking` | `Driver`, `Rider` | Real-time tracking, dispatch, and ride state sync hub (JWT via `?access_token=...`) |

**SignalR Hub Methods (Client → Server):**
- `UpdateLocation(latitude, longitude, rideId?)` — Updates approved driver coordinates in Redis GEO and broadcasts `ReceiveDriverLocation` to `Ride_{rideId}`.
- `TrackRide(rideId)` — Joins the `Ride_{rideId}` group.
- `ReconnectToRide(rideId)` — Validates ride participation, rejoins `Ride_{rideId}`, and pushes `RideStatusSync`.

**SignalR Events (Server → Client):**
`ReceiveRideRequest`, `HideRideRequest`, `RideAccepted`, `DriverArrived`, `RideStarted`, `RideCompleted`, `RideCancelled`, `ReceiveDriverLocation`, `DriverDisconnected`, `RideStatusSync`, `ProfileReviewed`.

### Payments & Wallet

| Method | Route | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/Payments/tokenize` | `Rider` | Tokenize card into a single-use GUID payment token (`4242` succeeds, `5555` insufficient funds, `1111` expired) |
| `GET` | `/api/v1/wallet/driver/balance` | `Driver` | Get authenticated driver's wallet balance |
| `GET` | `/api/v1/wallet/rider/balance` | `Rider` | Get authenticated rider's wallet balance |

### Driver Earnings

| Method | Route | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/DriverEarnings/overview` | `Driver` | Get completed rides count, net earnings, online minutes, and cash-out eligibility (`startDate`, `endDate`) |

### Admin Operations

Base route: `/api/v1/Admin` (All endpoints require `Admin` role)

| Method | Route | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/Admin/pending-drivers` | `Admin` | Paginated list of drivers pending KYC approval |
| `GET` | `/api/v1/Admin/pending-drivers/{driverId}` | `Admin` | Full KYC details and document URLs for a pending driver |
| `POST` | `/api/v1/Admin/review-driver` | `Admin` | Approve or reject a pending driver profile |
| `GET` | `/api/v1/Admin/all-drivers` | `Admin` | Paginated, searchable, status-filterable list of all drivers |
| `GET` | `/api/v1/Admin/clients` | `Admin` | Paginated, searchable list of all riders |
| `POST` | `/api/v1/Admin/top-up-wallet` | `Admin` | Credit funds to a rider or driver wallet |
| `PUT` | `/api/v1/Admin/change-driver-status` | `Admin` | Update a driver's approval/account status |

### System & Built-In Web Portals

| Endpoint | Description |
| :--- | :--- |
| `/scalar/v1` | Interactive Scalar OpenAPI documentation (Moon theme) |
| `/openapi/v1.json` | Raw OpenAPI v1 specification |
| `/health` | JSON health check (`Server` + `AppDbContext` PostgreSQL check) |
| `/hangfire` | Hangfire background jobs dashboard *(Development environment only)* |
| `/admin/index.html` | Built-in Arabic/RTL Admin dashboard |
| `/driver/index.html` | Built-in bilingual (`ar`/`en`) Driver Radar & simulation portal |

---

## Testing

The `Wasl.UnitTests` project uses **xUnit**, **Moq**, **FluentAssertions**, **EF Core InMemory**, and **NetArchTest.Rules** to cover:

- **Architecture Tests (`ArchitectureTests.cs`)**: Enforces Clean Architecture layer dependencies (`Wasl.Core` has zero dependencies on outer layers, `Wasl.Application` does not depend on Infrastructure/API, `Wasl.Infrastructure` does not depend on API, Controllers do not depend on Infrastructure) and CQRS naming conventions (`*Command`, `*Query`, `*Handler`).
- **Unit Tests**: Covers Auth handlers (Rider/Driver 3-step registration, Login, Refresh/Revoke, Forgot/Reset Password), Ride lifecycle handlers (Request, Estimate, Accept, Arrive, Start, Complete, Cancel by Rider/Driver, History, Review), Profile updates, Wallet balance, Driver Earnings overview, and `RideFareCalculator`.

Run all tests with:

```bash
dotnet test Wasl.slnx
```

---

## CI/CD

The GitHub Actions workflow (`.github/workflows/deploy.yml`) triggers on every push to `main` or `master`:

1. Logs into Docker Hub and builds/pushes `Dockerfile` as `${DOCKER_USERNAME}/wasl-api:latest`.
2. Connects to the target server over SSH (`appleboy/ssh-action`), runs `docker-compose pull`, restarts the stack (`docker-compose down && docker-compose up -d`) in `/opt/wasl`, and prunes unused images.

**Required GitHub Repository Secrets:**
- `DOCKER_USERNAME`, `DOCKER_PASSWORD`
- `SERVER_HOST`, `SERVER_USERNAME`, `SERVER_SSH_KEY`

---

## Author

**Mustafa Aqeel** - [@ENG4CRYO](https://github.com/ENG4CRYO)
