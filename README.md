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

## Latest list — 2027-01-01 10:20 UTC

New packages created between 2027-01-01 09:21 UTC and 2027-01-01 10:20 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T10-20-38-554736Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 09:36:22 | [Vanraso.Client](https://www.nuget.org/packages/Vanraso.Client) | 0.8.0 | Vanraso | Core transport for shipping logs and product-analytics events to a Vanraso serv… |
| 2027-01-01 09:36:46 | [Vanraso.Extensions.Logging](https://www.nuget.org/packages/Vanraso.Extensions.Logging) | 0.8.0 | Vanraso | Microsoft.Extensions.Logging provider for Vanraso. Add with builder.Logging.Add… |
| 2027-01-01 09:37:21 | [Vanraso.Serilog](https://www.nuget.org/packages/Vanraso.Serilog) | 0.8.0 | Vanraso | Serilog sink for Vanraso. Add with .WriteTo.Vanraso(endpoint, apiKey) — structu… |
| 2027-01-01 09:37:39 | [Vanraso.Metrics.AspNetCore](https://www.nuget.org/packages/Vanraso.Metrics.AspNetCore) | 0.8.0 | Vanraso | Request metrics (APM) for ASP.NET Core apps on Vanraso: middleware that times e… |
| 2027-01-01 09:38:06 | [Vanraso.BotProtection.AspNetCore](https://www.nuget.org/packages/Vanraso.BotProtection.AspNetCore) | 1.1.0 | Vanraso | Server-side Bot Protection for ASP.NET Core on Vanraso: middleware that enforce… |
| 2027-01-01 09:51:25 | [Bellus.HybridCache](https://www.nuget.org/packages/Bellus.HybridCache) | 1.0.34 | Sanjar Rahmatov | Enterprise-grade distributed Redis caching library for microservices. Features… |
| 2027-01-01 09:51:43 | [Bellus.HybridCache.MediatR](https://www.nuget.org/packages/Bellus.HybridCache.MediatR) | 1.0.34 | Sanjar Rahmatov | MediatR pipeline behaviors for Bellus.HybridCache. Provides automatic conventio… |
| 2027-01-01 09:55:19 | [DiscordPresenceSharp](https://www.nuget.org/packages/DiscordPresenceSharp) | 0.2.1 | DiscordPresenceSharp | Async Discord Rich Presence over local IPC for .NET 10 and .NET 11. |
| 2027-01-01 09:59:16 | [Spring.Scheduling.Quartz4](https://www.nuget.org/packages/Spring.Scheduling.Quartz4) | 4.0.0 | SpringSource | Spring.NET Integration with the Quartz Scheduling Library 4.x |
| 2027-01-01 10:01:09 | [NativeOIDC](https://www.nuget.org/packages/NativeOIDC) | 1.2.0 | ProjectFlora | Windows .NET wrapper and native runtime library for NativeOIDC, a Rust OAuth 2.… |
| 2027-01-01 10:08:37 | [Qinayiaz.HexaGen.Runtime](https://www.nuget.org/packages/Qinayiaz.HexaGen.Runtime) | 1.0.0 | HexaGen.Runtime | Package Description |
| 2027-01-01 10:09:10 | [Qrace.Tuner](https://www.nuget.org/packages/Qrace.Tuner) | 2027.1.0 | Chalmers Next Labs AB | Superconducting qubits tuned up through qrace-control, node by node. |
| 2027-01-01 10:09:10 | [Qrace.Control](https://www.nuget.org/packages/Qrace.Control) | 2027.1.0 | Chalmers Next Labs AB | OpenQASM 3 programs compiled for Qblox clusters, and run on them. |
| 2027-01-01 10:09:11 | [Qrace](https://www.nuget.org/packages/Qrace) | 2027.1.0 | Chalmers Next Labs AB | Quantum circuits as OpenQASM 3 programs: built, drawn, simulated and run on bac… |
| 2027-01-01 10:12:55 | [AquaModelLibrary.Helpers](https://www.nuget.org/packages/AquaModelLibrary.Helpers) | 1.0.0 | AquaModelLibrary.Helpers | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
