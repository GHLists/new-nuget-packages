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

## Latest list — 2026-12-09 20:21 UTC

New packages created between 2026-12-09 19:20 UTC and 2026-12-09 20:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T20-21-35-790497Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 19:31:26 | [IsamsBatchApi.Core.PWSH](https://www.nuget.org/packages/IsamsBatchApi.Core.PWSH) | 0.0.5 | Craig Chamberlain | Package Description |
| 2026-12-09 19:32:15 | [Meadowlark.Foundation.AppHost.Azure](https://www.nuget.org/packages/Meadowlark.Foundation.AppHost.Azure) | 0.1.0 | Meadowlark Software | What a Meadowlark service's Aspire app host adds when it publishes to Azure Con… |
| 2026-12-09 19:32:16 | [Meadowlark.Foundation.DataProtection.Azure](https://www.nuget.org/packages/Meadowlark.Foundation.DataProtection.Azure) | 0.1.0 | Meadowlark Software | The AzureKeyVault way of encrypting the data protection keys of Meadowlark.Foun… |
| 2026-12-09 19:49:48 | [SptIl2CppDoctor.Analyzers](https://www.nuget.org/packages/SptIl2CppDoctor.Analyzers) | 0.1.0-preview | TerribleTurtle | Zero-false-positive read-only Roslyn analyzers (SPTIL001-SPTIL017) and diagnost… |
| 2026-12-09 19:49:49 | [SptIl2CppDoctor.Cli](https://www.nuget.org/packages/SptIl2CppDoctor.Cli) | 0.1.0-preview | TerribleTurtle | Read-only .NET 10 CLI porting doctor for SPT 4.1 to 5.0 (SPTushonka / EscapeFro… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
