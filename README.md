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

## Latest list — 2026-12-29 11:20 UTC

New packages created between 2026-12-29 10:18 UTC and 2026-12-29 11:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T11-20-08-201623Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 10:27:56 | [In.Infrastructure.Cqrs](https://www.nuget.org/packages/In.Infrastructure.Cqrs) | 1.1.0 | In.Cqrs | Package Description |
| 2026-12-29 10:27:57 | [In.Infrastructure.Cqrs.Simple](https://www.nuget.org/packages/In.Infrastructure.Cqrs.Simple) | 1.1.0 | In.Cqrs.Simple | Package Description |
| 2026-12-29 10:28:01 | [In.Infrastructure.Cqrs.Nats.Queries](https://www.nuget.org/packages/In.Infrastructure.Cqrs.Nats.Queries) | 1.1.0 | In.Cqrs.Nats.Queries | Package Description |
| 2026-12-29 10:36:11 | [Gyscence.SimpleChat.Plugins.Contracts](https://www.nuget.org/packages/Gyscence.SimpleChat.Plugins.Contracts) | 1.0.0 | Gyscence | The contracts for plugins of SimpleChat, chat rooms on the local network: a plu… |
| 2026-12-29 10:40:04 | [DomainDetective.CLI](https://www.nuget.org/packages/DomainDetective.CLI) | 1.0.1 | Przemyslaw Klys | Check the DNS, email, web and certificate security of a domain from the command… |
| 2026-12-29 10:41:46 | [SkyCD.Diagnostics.SystemMetrics](https://www.nuget.org/packages/SkyCD.Diagnostics.SystemMetrics) | 1.0.1 | SkyCD | Cross-platform system CPU, memory, and machine information for .NET. |
| 2026-12-29 10:44:04 | [Enchart.Harmony.Analyzers](https://www.nuget.org/packages/Enchart.Harmony.Analyzers) | 1.0.0 | enchart | Roslyn analyzers, code fixes, refactorings, target string completions, and stat… |
| 2026-12-29 10:51:19 | [G4.Xpath.Uia](https://www.nuget.org/packages/G4.Xpath.Uia) | 2026.12.29.14 | G4™ API Community | Query live Windows UI Automation trees with XPath 3.1. Find native UIA elements… |
| 2026-12-29 10:51:20 | [G4.Xpath.Sap](https://www.nuget.org/packages/G4.Xpath.Sap) | 2026.12.29.14 | G4™ API Community | XPath 3.1 for SAP GUI for Windows. Finds SAP GUI Scripting objects through a sm… |
| 2026-12-29 10:57:52 | [Stravaig.MonotonicClock.DependencyInjection](https://www.nuget.org/packages/Stravaig.MonotonicClock.DependencyInjection) | 1.0.0 | Colin Angus Mackay | Dependency injection extensions for registering the Stravaig monotonic clock as… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
