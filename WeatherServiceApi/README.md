# Weather Service API

A production-ready ASP.NET Core 10 REST API that provides real-time weather data, historical snapshots, 5-day forecasts, air quality information, weather alert subscriptions, and CSV exports — backed by SQLite and the [OpenWeatherMap API](https://openweathermap.org/api).

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Security](#security)
- [Testing](#testing)
- [CI/CD & Azure Deployment](#cicd--azure-deployment)
- [Insights & Assumptions](#insights--assumptions)

---

## Features

| Area | Detail |
|---|---|
| **Weather data** | Current weather by city name or GPS coordinates, 5-day forecast, air quality index (AQI 1–5) |
| **Persistence** | Automatic snapshot capture on every current-weather request; queryable historical archive |
| **Alert subscriptions** | 5 alert types: Temperature Threshold, Wind Alert, Storm Warning, Heat Wave, Air Quality Alert |
| **CSV export** | Export historical snapshots for any city + date range as a downloadable `.csv` file |
| **Background polling** | Configurable background service captures snapshots for all cities with active subscriptions |
| **Resilience** | Polly standard resilience pipeline on the OpenWeatherMap HTTP client (retry, circuit breaker, timeout) |
| **Rate limiting** | Sliding-window 100 requests/min per client IP |
| **Security** | API key authentication, constant-time comparison, security headers, CSP, HSTS |
| **Observability** | Health check endpoint, structured logging, EF Core query logging |
| **API docs** | Swagger UI at `/swagger`, Scalar UI at `/scalar/v1`, native OpenAPI JSON at `/openapi/v1.json` |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    ASP.NET Core Pipeline                    │
│  SecurityHeadersMiddleware → ApiKeyMiddleware → Controllers │
└───────────────┬───────────────────────┬─────────────────────┘
                │                       │
     ┌──────────▼──────────┐   ┌────────▼────────────┐
     │   WeatherController │   │   AlertsController  │
     │  /api/weather/*     │   │  /api/alerts/*      │
     └──────────┬──────────┘   └────────┬────────────┘
                │                       │
     ┌──────────▼──────────┐   ┌────────▼────────────┐
     │  IWeatherService    │   │  IAlertRepository   │
     │  OpenWeatherMapSvc  │   │  AlertRepository    │
     └──────────┬──────────┘   └────────┬────────────┘
                │                       │
     ┌──────────▼──────────┐   ┌────────▼────────────┐
     │  IWeatherRepository │   │   WeatherDbContext   │
     │  WeatherRepository  │   │   SQLite via EF Core │
     └──────────┬──────────┘   └─────────────────────┘
                │
     ┌──────────▼──────────────────┐
     │  WeatherSnapshotBackground  │
     │  Service (30 min polling)   │
     └─────────────────────────────┘
```

### Project structure

```
WeatherServiceApi/
├── Controllers/
│   ├── WeatherController.cs       # Weather + snapshot + export endpoints
│   └── AlertsController.cs        # Alert subscription CRUD
├── Data/
│   └── WeatherDbContext.cs        # EF Core context (SQLite)
├── Migrations/                    # EF Core migrations
├── Middleware/
│   ├── ApiKeyMiddleware.cs        # X-API-Key header authentication
│   └── SecurityHeadersMiddleware.cs
├── Models/
│   ├── Entities/                  # WeatherSnapshot, AlertSubscription
│   ├── DTOs/                      # Request/response DTOs, CSV record
│   └── Enums/                     # AlertType, ThresholdDirection
├── Repositories/                  # IWeatherRepository, IAlertRepository
├── Services/
│   ├── OpenWeatherMapService.cs   # OpenWeatherMap HTTP client
│   ├── AlertEvaluationService.cs  # Threshold evaluation logic
│   └── Background/                # WeatherSnapshotBackgroundService
├── wwwroot/
│   └── swagger-auth-helper.js     # Injects API key field into Swagger UI
├── appsettings.json
├── appsettings.Production.json
├── Dockerfile                     # Multi-stage build (SDK → aspnet:10.0)
└── Program.cs

WeatherServiceApi.Tests/
├── Infrastructure/
│   └── WeatherApiFactory.cs       # WebApplicationFactory with InMemory DB
├── Unit/
│   └── AlertEvaluationServiceTests.cs
└── Integration/
    ├── WeatherControllerTests.cs
    ├── AlertsControllerTests.cs
    ├── ApiKeyMiddlewareTests.cs
    └── SecurityHeadersTests.cs
```

---

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- A free [OpenWeatherMap API key](https://home.openweathermap.org/users/sign_up)

### Run locally

```bash
git clone https://github.com/<your-username>/WeatherServiceApi.git
cd WeatherServiceApi/WeatherServiceApi

# Set your API key (avoids editing committed files)
dotnet user-secrets set "OpenWeatherMap:ApiKey" "<your-owm-key>"
dotnet user-secrets set "Security:ApiKey" "<choose-a-strong-key>"

dotnet run
```

The API is now available at **http://localhost:5054**.

| URL | Description |
|---|---|
| http://localhost:5054/swagger | Swagger UI |
| http://localhost:5054/scalar/v1 | Scalar API explorer |
| http://localhost:5054/health | Health check (no auth required) |
| http://localhost:5054/openapi/v1.json | Raw OpenAPI document |

> **Tip:** On first run, EF Core automatically creates and migrates the SQLite database (`weather.db`).

---

## Configuration

All sensitive values should be supplied via **environment variables** or **user secrets** — never committed to source control.

| Key | Description | Default |
|---|---|---|
| `OpenWeatherMap:ApiKey` | OpenWeatherMap API key | *(required)* |
| `Security:ApiKey` | API key clients must send in `X-API-Key` header | *(required)* |
| `ConnectionStrings:DefaultConnection` | SQLite connection string | `Data Source=weather.db` |
| `BackgroundService:SnapshotIntervalMinutes` | Background polling interval | `30` |
| `Cors:AllowedOrigins` | CORS allowed origins (JSON array) | `["http://localhost:3000"]` |

Environment variable mapping (ASP.NET Core convention — double underscore = colon):
```bash
export OpenWeatherMap__ApiKey="your-key"
export Security__ApiKey="your-strong-secret"
```

---

## API Reference

All endpoints (except `/health` and the documentation UIs) require:
```
X-API-Key: <your-configured-key>
```

### Weather endpoints — `GET /api/weather/...`

| Method | Path | Description |
|---|---|---|
| GET | `/current?city={city}` | Current weather by city name |
| GET | `/current/coordinates?lat={lat}&lon={lon}` | Current weather by GPS coordinates |
| GET | `/forecast?city={city}&days={1-5}` | 5-day / 3-hour forecast |
| GET | `/airquality?city={city}` | Air Quality Index (1=Good … 5=Very Poor) |
| GET | `/historical?city={city}&from={ISO8601}&to={ISO8601}` | Persisted historical snapshots |
| GET | `/snapshots?city={city}&limit={n}` | Latest N snapshots for a city |
| GET | `/cities` | All cities with stored snapshots |
| POST | `/snapshot?city={city}` | Manually capture and persist a snapshot |
| GET | `/export/csv?city={city}&from={ISO8601}&to={ISO8601}` | Download snapshots as CSV |

### Alert endpoints — `/api/alerts/subscriptions`

| Method | Path | Description |
|---|---|---|
| POST | `/subscriptions` | Create an alert subscription |
| GET | `/subscriptions` | List all subscriptions |
| GET | `/subscriptions/{id}` | Get subscription by ID |
| PATCH | `/subscriptions/{id}/deactivate` | Pause alerts |
| PATCH | `/subscriptions/{id}/activate` | Resume alerts |
| DELETE | `/subscriptions/{id}` | Remove subscription |

#### Alert subscription payload

```json
{
  "city": "London",
  "email": "user@example.com",
  "alertType": "TemperatureThreshold",
  "temperatureThreshold": 38.0,
  "direction": "Above"
}
```

**Alert types and required fields:**

| AlertType | Required extra fields |
|---|---|
| `TemperatureThreshold` | `temperatureThreshold`, `direction` (`Above`/`Below`) |
| `WindAlert` | `windSpeedThreshold` (m/s) |
| `StormWarning` | *(none — triggers on storm/thunder descriptions)* |
| `HeatWave` | *(none — triggers at ≥ 35 °C)* |
| `AirQualityAlert` | `aqiThreshold` (1–5) |

### Example: curl

```bash
# Health (no auth)
curl http://localhost:5054/health

# Current weather
curl -H "X-API-Key: your-key" \
  "http://localhost:5054/api/weather/current?city=London"

# Create alert
curl -X POST -H "X-API-Key: your-key" -H "Content-Type: application/json" \
  -d '{"city":"London","email":"me@example.com","alertType":"HeatWave"}' \
  http://localhost:5054/api/alerts/subscriptions

# Export CSV
curl -H "X-API-Key: your-key" \
  "http://localhost:5054/api/weather/export/csv?city=London&from=2026-01-01&to=2026-05-01" \
  -o london-weather.csv
```

---

## Security

| Control | Implementation |
|---|---|
| **Authentication** | `X-API-Key` header validated on every request (except `/health`, `/swagger`, `/scalar`, `/openapi`) |
| **Timing attack prevention** | Constant-time string comparison for API key validation |
| **Content Security Policy** | `default-src 'none'` on API routes; relaxed only for documentation UI paths |
| **Security headers** | HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy |
| **Server banner removal** | `Server`, `X-Powered-By`, `X-AspNet-Version` headers stripped |
| **Rate limiting** | Sliding window — 100 requests/min per client IP |
| **Input validation** | Model validation attributes on all DTOs; city normalised to uppercase |
| **Non-root container** | Docker image runs as dedicated `appuser` (non-privileged) |
| **Secret management** | All keys via environment variables / Azure App Settings — never committed |

---

## Testing

```bash
cd WeatherServiceApi.Tests
dotnet test
```

**46 tests** across 4 suites:

| Suite | Count | Coverage |
|---|---|---|
| `AlertEvaluationServiceTests` | 13 | All 5 alert types, edge cases, exception resilience |
| `WeatherControllerTests` | 10 | Historical queries, snapshots, CSV export, validation |
| `AlertsControllerTests` | 16 | Full CRUD, field validation per alert type, email masking |
| `ApiKeyMiddlewareTests` | 4 | Missing key, wrong key, correct key, exempt paths |
| `SecurityHeadersTests` | 7 | All security headers present and correctly valued |

Integration tests use `WebApplicationFactory<Program>` with an **EF Core InMemory database** injected via configuration — no real SQLite or external HTTP calls are made. The `WeatherApiFactory` injects `UseInMemoryDatabase=true` so EF Core's internal service provider never encounters a provider conflict.

Run with coverage:
```bash
dotnet test --collect:"XPlat Code Coverage" --results-directory ./coverage
```

---

## CI/CD & Azure Deployment

The pipeline in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) has three jobs:

```
push to main
    │
    ├─ build-and-test   (all branches + PRs)
    │       dotnet build + dotnet test (46 tests + coverage)
    │
    ├─ build-and-push   (main only, after tests pass)
    │       docker build → push :sha-<short> + :latest to Azure Container Registry
    │
    └─ deploy           (main only, requires "production" environment approval)
            Inject secrets as App Service settings
            azure/webapps-deploy pulls :latest from ACR
            GET /health must return 200 or pipeline fails
```

### Required GitHub secrets

| Secret | Value |
|---|---|
| `AZURE_CREDENTIALS` | JSON from `az ad sp create-for-rbac --sdk-auth` |
| `ACR_LOGIN_SERVER` | `<registry>.azurecr.io` |
| `ACR_USERNAME` | ACR admin username |
| `ACR_PASSWORD` | ACR admin password |
| `AZURE_WEBAPP_NAME` | Azure App Service name |
| `AZURE_RESOURCE_GROUP` | Resource group name |
| `SECURITY_API_KEY` | Strong production API key |
| `OPENWEATHERMAP_API_KEY` | OpenWeatherMap API key |

### One-time Azure provisioning

```bash
az group create --name rg-weatherapi --location eastus
az acr create --name myweatheracr --resource-group rg-weatherapi --sku Basic --admin-enabled true
az appservice plan create --name asp-weatherapi --resource-group rg-weatherapi --is-linux --sku B1
az webapp create --name my-weather-api --resource-group rg-weatherapi \
  --plan asp-weatherapi --deployment-container-image-name mcr.microsoft.com/dotnet/aspnet:10.0
az webapp config appsettings set --name my-weather-api --resource-group rg-weatherapi \
  --settings WEBSITES_ENABLE_APP_SERVICE_STORAGE=true
```

The SQLite database file is written to `/home/data/weather.db` inside the container. Azure App Service maps `/home` to persistent storage, so data survives container restarts.

---

## Insights & Assumptions

### Design decisions

**SQLite over a server database** — SQLite is ideal for a self-contained weather-snapshot store: zero infrastructure overhead, ACID-compliant, file-portable, and fast for the time-series access pattern (indexed on `City + ObservedAt`). For a multi-instance production deployment, swap to PostgreSQL or Azure SQL by changing the EF Core provider and connection string.

**Fire-and-forget snapshot persistence** — Current-weather requests return immediately; the database write happens on a background thread. This keeps p99 latency low for the caller. If the write fails it is logged but does not fail the HTTP response. A production enhancement would push the write onto a durable queue (e.g. Azure Service Bus).

**Alert evaluation is synchronous** — Alerts are checked when a snapshot is captured (background service or manual POST). A more scalable design would decouple evaluation onto a message bus so large numbers of subscriptions don't block the snapshot pipeline.

**Email notifications are logged, not sent** — The `AlertEvaluationService` logs trigger events rather than sending real emails. A production implementation would integrate with SendGrid, Azure Communication Services, or a similar provider behind an `INotificationService` abstraction.

**API key in header, not JWT** — An `X-API-Key` scheme is simple and sufficient for a service-to-service or demo context. For user-facing production use, replace with OAuth 2.0 / Azure AD authentication.

### Assumptions

- Temperatures are in **Celsius** (OpenWeatherMap `units=metric`).
- The OpenWeatherMap free tier is used (60 calls/min limit); the Polly resilience pipeline handles transient 429/5xx errors.
- Cities are normalised to **uppercase** at the storage layer so `london`, `London`, and `LONDON` all refer to the same city.
- AQI values 1–5 map to OpenWeatherMap's European AQI standard (1 = Good, 5 = Very Poor).
- A Heat Wave is defined as temperature ≥ 35 °C, consistent with the World Meteorological Organization guideline.

### Recommendations for production

1. **Replace SQLite with a server database** (PostgreSQL / Azure SQL) for multi-instance or high-write scenarios.
2. **Add OpenTelemetry** (`AddOpenTelemetry()`) with Azure Monitor or Grafana for distributed tracing and metrics.
3. **Move alert evaluation to a queue** — decouple from the HTTP path using Azure Service Bus or RabbitMQ.
4. **Implement real email/SMS notifications** via SendGrid or Azure Communication Services.
5. **Add response caching** — current weather changes at most every 10 minutes; a short cache reduces OWM quota usage significantly.
6. **Rotate the API key** without downtime by supporting multiple valid keys and rolling key rotation via Azure Key Vault.
7. **Use managed identity** on Azure App Service to authenticate to ACR and Key Vault without storing credentials as secrets.
