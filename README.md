# New NuGet packages

Hourly lists of packages newly created on
[nuget.org](https://www.nuget.org/), built from the [v3 catalog](
https://api.nuget.org/v3/catalog0/index.json) of every package operation
nuget.org publishes. Each package touched in the window is checked against
its registration index, whose earliest `published` timestamp decides whether
the package was created inside the window.
A GitHub Actions workflow runs every hour, fetches the packages created since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-nuget-packages-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-03 19:19 UTC

New packages created between 2026-12-03 18:19 UTC and 2026-12-03 19:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T19-19-17-581652Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 18:20:11 | [RapidLab.Messaging.Library](https://www.nuget.org/packages/RapidLab.Messaging.Library) | 1.0.0 | Intutes Lab | Library for Email. |
| 2026-12-03 18:21:16 | [Mocha.Mediator.OpenTelemetry](https://www.nuget.org/packages/Mocha.Mediator.OpenTelemetry) | 16.8.0 | ChilliCream authors and contr… | Package Description |
| 2026-12-03 18:21:18 | [Mocha.OpenTelemetry](https://www.nuget.org/packages/Mocha.OpenTelemetry) | 16.8.0 | ChilliCream authors and contr… | Package Description |
| 2026-12-03 18:33:44 | [Arcanic.Endpoints.Security](https://www.nuget.org/packages/Arcanic.Endpoints.Security) | 0.4.0 | Intello Solutions | Security for Arcanic.Endpoints: call AddRateLimiting() on the endpoints builder… |
| 2026-12-03 18:33:45 | [Arcanic.Endpoints.Health](https://www.nuget.org/packages/Arcanic.Endpoints.Health) | 0.4.0 | Intello Solutions | Health endpoints for Arcanic.Endpoints: call AddHealthEndpoints() on the endpoi… |
| 2026-12-03 18:35:17 | [Keryx](https://www.nuget.org/packages/Keryx) | 0.1.1 | David Driscoll,Rocket Surgeon… | A source-generated mediator: handlers are plain private static methods, and a R… |
| 2026-12-03 18:40:31 | [Akaule.NimBus.Adapter.Mcp](https://www.nuget.org/packages/Akaule.NimBus.Adapter.Mcp) | 5.8.0 | NimBus | A read-only MCP server an adapter host adds next to its handlers (Spec 051 §7):… |
| 2026-12-03 18:44:38 | [TurkiyeCitiesPackage.Geolocation](https://www.nuget.org/packages/TurkiyeCitiesPackage.Geolocation) | 1.0.0 | Ahmet | Koordinatlardan Türkiye il/ilçe/mahalle çözümleyen ASP.NET Core kütüphanesi. Tu… |
| 2026-12-03 18:44:41 | [BlitzSliceForge.Cli](https://www.nuget.org/packages/BlitzSliceForge.Cli) | 0.1.0 | Alex Blasco | Fast .NET scaffolder for Blazor + CQRS + Vertical Slice Architecture solutions |
| 2026-12-03 18:50:02 | [PaymentProviders.Api.Stripe](https://www.nuget.org/packages/PaymentProviders.Api.Stripe) | 1.0.0 | Roman Lytvyn | Typed .NET client for the Stripe API, both /v1 and /v2: payments, checkout, cus… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
