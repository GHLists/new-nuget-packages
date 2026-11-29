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

## Latest list — 2026-11-29 01:21 UTC

New packages created between 2026-11-29 00:20 UTC and 2026-11-29 01:21 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T01-21-37-669437Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 00:39:08 | [Nacha.Net](https://www.nuget.org/packages/Nacha.Net) | 0.1.0 | Israel Iyonsi | NACHA ACH file parser and writer for .NET. Parses fixed-width 94-character file… |
| 2026-11-29 00:39:12 | [DoubleEntry](https://www.nuget.org/packages/DoubleEntry) | 0.1.0 | Israel Iyonsi | Double-entry bookkeeping and ledger primitives for .NET. A pure in-memory core… |
| 2026-11-29 00:39:25 | [Chargebacks.Net](https://www.nuget.org/packages/Chargebacks.Net) | 0.1.0 | Israel Iyonsi | Card chargeback and dispute toolkit for .NET. A deterministic deadline calculat… |
| 2026-11-29 00:47:11 | [Octopus.IntegrationTesting.SqlServer](https://www.nuget.org/packages/Octopus.IntegrationTesting.SqlServer) | 0.0.10 | Octopus Deploy | Fast, isolated SQL Server databases for integration tests: a pool of databases… |
| 2026-11-29 00:53:59 | [Dotnetstore.IntegrationFlow.Wolverine](https://www.nuget.org/packages/Dotnetstore.IntegrationFlow.Wolverine) | 0.6.0 | hasse29 | Wolverine adapter for Dotnetstore.IntegrationFlow: observes sent, handled and f… |
| 2026-11-29 01:01:54 | [DDaarcon.EnumClasses](https://www.nuget.org/packages/DDaarcon.EnumClasses) | 0.1.4 | DDaarcon | Source-generated enum-class types for C#. |
| 2026-11-29 01:04:15 | [Kuestenlogik.Bowire.Desktop](https://www.nuget.org/packages/Kuestenlogik.Bowire.Desktop) | 2.11.0 | Kuestenlogik | Bowire desktop handle (#687): a tray item that shows the running workbench, ope… |
| 2026-11-29 01:04:18 | [Kuestenlogik.Bowire.Scripting](https://www.nuget.org/packages/Kuestenlogik.Bowire.Scripting) | 2.11.0 | Kuestenlogik | Runs Bowire's pre-request and post-response scripts outside the browser (bowire… |
| 2026-11-29 01:04:23 | [Kuestenlogik.Bowire.ManualEntry](https://www.nuget.org/packages/Kuestenlogik.Bowire.ManualEntry) | 2.11.0 | Kuestenlogik | Bowire manual entry — the hand-entry forms the protocol plugins describe, serve… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
