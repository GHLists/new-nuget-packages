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

## Latest list — 2026-12-27 15:21 UTC

New packages created between 2026-12-27 14:20 UTC and 2026-12-27 15:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T15-21-40-563918Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 14:34:27 | [Mistruna.Core.Messaging.Outbox](https://www.nuget.org/packages/Mistruna.Core.Messaging.Outbox) | 5.1.0 | Mistruna | Transactional outbox and inbox for integration events over PostgreSQL and Rabbi… |
| 2026-12-27 14:35:46 | [Gears.Cli](https://www.nuget.org/packages/Gears.Cli) | 0.1.1 | Jacob Dahlke | The gears CLI: clone a Gears project, pull the Studio's changes, check and push… |
| 2026-12-27 14:37:16 | [Gears.Templates](https://www.nuget.org/packages/Gears.Templates) | 0.1.1 | Jacob Dahlke | dotnet new templates for Gears: gears-solution (a model library, API host and W… |
| 2026-12-27 14:40:26 | [LexQ](https://www.nuget.org/packages/LexQ) | 0.1.0 | LexQ | The .NET client for the LexQ execution API. |
| 2026-12-27 14:57:18 | [NGB.Platform.OpenTelemetry](https://www.nuget.org/packages/NGB.Platform.OpenTelemetry) | 3.6.0 | NGB Platform | Optional OpenTelemetry integration for NGB host applications. |
| 2026-12-27 15:04:40 | [StanzaSharp.Embeddings](https://www.nuget.org/packages/StanzaSharp.Embeddings) | 1.18.0 | Jakob Boman | Local sentence embeddings for .NET with no native library: sentence-transformer… |
| 2026-12-27 15:04:57 | [EricksonLopez.SqlBuilder.Dapper](https://www.nuget.org/packages/EricksonLopez.SqlBuilder.Dapper) | 3.0.0 | Erickson Lopez | Seamless integration with Dapper and OpenTelemetry for EricksonLopez.SqlBuilder. |
| 2026-12-27 15:04:59 | [EricksonLopez.SqlBuilder.Pagination](https://www.nuget.org/packages/EricksonLopez.SqlBuilder.Pagination) | 3.0.0 | Erickson Lopez | Pagination integration for EricksonLopez.SqlBuilder. Provides offset and keyset… |
| 2026-12-27 15:05:44 | [stashcc](https://www.nuget.org/packages/stashcc) | 1.0.0 | elkhaff | C# client for stash.cc.cd — free anonymous file sharing up to 50 MB with expiry… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
