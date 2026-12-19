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

## Latest list — 2026-12-19 02:23 UTC

New packages created between 2026-12-19 01:21 UTC and 2026-12-19 02:23 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T02-23-28-18904Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 01:24:40 | [Beskar.Audit.Sinks](https://www.nuget.org/packages/Beskar.Audit.Sinks) | 11.0.0 | Marvin Drude | High-performance built-in audit sinks, sharded buffering, sampling, deduplicati… |
| 2026-12-19 01:24:40 | [Beskar.Audit.Contracts](https://www.nuget.org/packages/Beskar.Audit.Contracts) | 11.0.0 | Marvin Drude | Core contracts, attributes, models, and abstractions for the Beskar.Audit frame… |
| 2026-12-19 01:24:41 | [Beskar.Audit.PostgreSql](https://www.nuget.org/packages/Beskar.Audit.PostgreSql) | 11.0.0 | Marvin Drude | Native high-throughput PostgreSQL audit sink (binary COPY) and query store adap… |
| 2026-12-19 01:24:42 | [Beskar.Audit.Mqtt](https://www.nuget.org/packages/Beskar.Audit.Mqtt) | 11.0.0 | Marvin Drude | NativeAOT-compatible MQTT transport adapter for Beskar.Audit enabling publishin… |
| 2026-12-19 01:24:43 | [Beskar.Audit](https://www.nuget.org/packages/Beskar.Audit) | 11.0.0 | Marvin Drude | High-performance, zero-reflection, source-generated enterprise audit framework… |
| 2026-12-19 01:24:44 | [Beskar.Audit.EntityFrameworkCore](https://www.nuget.org/packages/Beskar.Audit.EntityFrameworkCore) | 11.0.0 | Marvin Drude | Entity Framework Core storage adapter, batch fast-path writer, and query store… |
| 2026-12-19 01:53:25 | [Tellurian.Trains.Models.Diagrams](https://www.nuget.org/packages/Tellurian.Trains.Models.Diagrams) | 1.9.0 | Stefan Fjällemark | Draws the topology of a model railway layout: the interface for diagram styles,… |
| 2026-12-19 02:02:43 | [SharpNinja.Avalonia.RemoteControl.Client](https://www.nuget.org/packages/SharpNinja.Avalonia.RemoteControl.Client) | 0.8.1 | Sharp Ninja | Typed gRPC and bridge client for Avalonia Remote Control. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
