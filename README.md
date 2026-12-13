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

## Latest list — 2026-12-13 16:21 UTC

New packages created between 2026-12-13 15:19 UTC and 2026-12-13 16:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T16-21-06-69938Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 15:40:06 | [Sigill.Sdk.McpServer](https://www.nuget.org/packages/Sigill.Sdk.McpServer) | 0.19.0 | Sigill | The Sigill SDK's policy guard (Agent Policy Control Set v2) inside an MCP serve… |
| 2026-12-13 15:48:19 | [Fuaran.MVU.Remote](https://www.nuget.org/packages/Fuaran.MVU.Remote) | 0.4.0 | Andrew J. Willshire | Fuaran.MVU.Remote: a Fuaran.MVU runtime run on a server for a view shown elsewh… |
| 2026-12-13 15:50:12 | [Didyk.Gleb.TradeMath.20261125](https://www.nuget.org/packages/Didyk.Gleb.TradeMath.20261125) | 1.0.0 | Дидык Глеб Николаевич | Расчёт оптовых и розничных продаж и скидок |
| 2026-12-13 15:50:47 | [eeCLOUD.Telemetry](https://www.nuget.org/packages/eeCLOUD.Telemetry) | 1.1.0 | Petruzzellis Giovanni | Optional singleton telemetry service for eeCLOUD. Configure OTLP metrics and tr… |
| 2026-12-13 16:03:52 | [DotNetProve.any](https://www.nuget.org/packages/DotNetProve.any) | 0.1.0 | Onur Gumus | Proves properties and Code Contracts-style Requires/Ensures of C# and F# assemb… |
| 2026-12-13 16:03:54 | [DotNetProve.linux-arm64](https://www.nuget.org/packages/DotNetProve.linux-arm64) | 0.1.0 | Onur Gumus | Proves properties and Code Contracts-style Requires/Ensures of C# and F# assemb… |
| 2026-12-13 16:03:56 | [DotNetProve.linux-x64](https://www.nuget.org/packages/DotNetProve.linux-x64) | 0.1.0 | Onur Gumus | Proves properties and Code Contracts-style Requires/Ensures of C# and F# assemb… |
| 2026-12-13 16:03:58 | [DotNetProve.osx-arm64](https://www.nuget.org/packages/DotNetProve.osx-arm64) | 0.1.0 | Onur Gumus | Proves properties and Code Contracts-style Requires/Ensures of C# and F# assemb… |
| 2026-12-13 16:04:00 | [DotNetProve.osx-x64](https://www.nuget.org/packages/DotNetProve.osx-x64) | 0.1.0 | Onur Gumus | Proves properties and Code Contracts-style Requires/Ensures of C# and F# assemb… |
| 2026-12-13 16:04:02 | [DotNetProve.win-arm64](https://www.nuget.org/packages/DotNetProve.win-arm64) | 0.1.0 | Onur Gumus | Proves properties and Code Contracts-style Requires/Ensures of C# and F# assemb… |
| 2026-12-13 16:04:04 | [DotNetProve.win-x64](https://www.nuget.org/packages/DotNetProve.win-x64) | 0.1.0 | Onur Gumus | Proves properties and Code Contracts-style Requires/Ensures of C# and F# assemb… |
| 2026-12-13 16:13:53 | [Censic.Crucible.PlaybookKits](https://www.nuget.org/packages/Censic.Crucible.PlaybookKits) | 1.1.65 | Censic, Inc. | Reusable deterministic Playbook Kits for Conductor PlaybookEntity execution con… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
