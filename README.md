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

## Latest list — 2026-12-15 10:20 UTC

New packages created between 2026-12-15 09:20 UTC and 2026-12-15 10:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T10-20-43-575075Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 09:21:22 | [SchwiftyNET](https://www.nuget.org/packages/SchwiftyNET) | 2026.11.4 | SchwiftyNET | SchwiftyNet is a .NET port of schwifty, the Python library for IBANs (ISO 13616… |
| 2026-12-15 09:21:45 | [SilverBullet.Extras](https://www.nuget.org/packages/SilverBullet.Extras) | 1.0.0 | SilverBullet Team contributors | Utility extensions for JSON, streams, concurrency, bit operations and Persian a… |
| 2026-12-15 09:30:31 | [MahApps.Metro.Templates](https://www.nuget.org/packages/MahApps.Metro.Templates) | 3.0.0 | Jan Karger, Bastian Schmidt,… | Templates for MahApps.Metro: a WPF application whose window is a MetroWindow, i… |
| 2026-12-15 09:35:17 | [Pantheon.ErrorReporting](https://www.nuget.org/packages/Pantheon.ErrorReporting) | 1.0.7 | itzmerobby | Provider-neutral error reporting abstractions for Pantheon applications. |
| 2026-12-15 09:35:20 | [Pantheon.ErrorReporting.Sentry](https://www.nuget.org/packages/Pantheon.ErrorReporting.Sentry) | 1.0.7 | itzmerobby | Sentry error-reporting module for Pantheon applications. |
| 2026-12-15 09:48:02 | [NoesisVision.TechToolkit](https://www.nuget.org/packages/NoesisVision.TechToolkit) | 0.1.0 | NoesisVision | Implementation patterns that Noesis skills write .NET code with: the use case o… |
| 2026-12-15 09:55:10 | [LuminKcp.Core](https://www.nuget.org/packages/LuminKcp.Core) | 2.0.0 | TheLight233 | Transport-independent KCP protocol with indexed windows and pooled datagram sto… |
| 2026-12-15 09:55:34 | [LuminKcp](https://www.nuget.org/packages/LuminKcp) | 2.0.0 | TheLight233 | Event-driven UDP client, server and sessions for LuminKcp. |
| 2026-12-15 09:55:56 | [Evently.Kafka](https://www.nuget.org/packages/Evently.Kafka) | 0.0.8-beta | Evently.Kafka | Evently for kafka |
| 2026-12-15 09:55:57 | [Evently.Core](https://www.nuget.org/packages/Evently.Core) | 0.0.4-beta | Evently.Core | Evently Core |
| 2026-12-15 09:57:52 | [JustyBase.DriverIpc](https://www.nuget.org/packages/JustyBase.DriverIpc) | 0.9.0 | Krzysztof Dusko | Out-of-process database driver hosting for NativeAOT hosts: a length-framed JSO… |
| 2026-12-15 09:57:56 | [JustyBase.Mcp](https://www.nuget.org/packages/JustyBase.Mcp) | 0.9.0 | Krzysztof Dusko | Read-only MCP (Model Context Protocol) server tools over JustyBase hosts: conne… |
| 2026-12-15 09:57:58 | [JustyBase.MsSql](https://www.nuget.org/packages/JustyBase.MsSql) | 0.9.0 | Krzysztof Dusko | UI-agnostic SQL Server metadata, parser schema, and DDL integration components. |
| 2026-12-15 09:58:00 | [JustyBase.MySql](https://www.nuget.org/packages/JustyBase.MySql) | 0.9.0 | Krzysztof Dusko | UI-agnostic MySQL metadata, parser schema, and DDL integration components. |
| 2026-12-15 09:58:06 | [JustyBase.Oracle](https://www.nuget.org/packages/JustyBase.Oracle) | 0.9.0 | Krzysztof Dusko | UI-agnostic Oracle metadata, parser schema, and DDL integration components. |
| 2026-12-15 09:58:08 | [JustyBase.Postgres](https://www.nuget.org/packages/JustyBase.Postgres) | 0.9.0 | Krzysztof Dusko | UI-agnostic PostgreSQL metadata, parser schema, and DDL integration components. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
