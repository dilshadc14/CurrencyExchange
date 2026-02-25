# AGENTS.md

## Cursor Cloud specific instructions

### Overview
This is a **Currency Converter API** built with ASP.NET Core 8 (C#/.NET 8). It provides JWT-authenticated REST endpoints for currency exchange rates, conversion, and historical data via the external [Frankfurter API](https://api.frankfurter.app/).

### Prerequisites
- .NET 8 SDK (installed at `/usr/share/dotnet`; added to `PATH` and `DOTNET_ROOT` in `~/.bashrc`)

### Key commands
| Task | Command | Working directory |
|---|---|---|
| Restore packages | `dotnet restore` | `/workspace` |
| Build | `dotnet build` | `/workspace` |
| Run (dev, HTTP) | `dotnet run --launch-profile http` | `/workspace/CurrencyExchange` |
| Swagger UI | `http://localhost:5134/swagger` | — |

### API endpoints
See `README.md` for full docs. Summary:
- `POST /api/auth/login` — get JWT token (hardcoded creds: `admin`/`admin123`, `User`/`User123`)
- `GET /api/v1/ExchangeRates/latest?baseCurrency=EUR` — latest rates
- `POST /api/v1/ExchangeRates/convert` — convert between currencies
- `GET /api/v1/ExchangeRates/historical` — historical rates with pagination

### Non-obvious gotchas
- **No database**: The app uses only `IMemoryCache`. Despite `Microsoft.EntityFrameworkCore` being referenced in the `.csproj`, it is not wired up anywhere.
- **No test projects**: The solution has no test projects despite the README mentioning 90%+ coverage as a goal.
- **External dependency**: All exchange rate data comes from `https://api.frankfurter.app/`. Internet access is required at runtime.
- **Seq/OTLP optional**: Serilog is configured to send logs to Seq (`http://localhost:5341`) but the app runs fine without it — logs go to console regardless. OpenTelemetry traces also go to console only.
- **Build warnings**: The build produces ~50 CS8618/CS8600/CS8603 nullable reference warnings. These are pre-existing and do not affect functionality.
- **Historical endpoint path**: The endpoint is `/api/v1/ExchangeRates/historical` (not `/history`).
- **HTTP profile port**: Dev server listens on `http://localhost:5134` when using the `http` launch profile.
