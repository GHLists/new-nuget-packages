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

## Latest list — 2026-11-29 07:19 UTC

New packages created between 2026-11-29 06:19 UTC and 2026-11-29 07:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T07-19-38-848752Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 06:20:32 | [DotBlaze.UI](https://www.nuget.org/packages/DotBlaze.UI) | 1.4.0 | Moh Ali | Optional UI component catalog for DotBlaze: install assets and copy editable Bl… |
| 2026-11-29 06:20:37 | [DotBlaze.Icon](https://www.nuget.org/packages/DotBlaze.Icon) | 1.4.0 | Moh Ali | Inline SVG components for DotBlaze with bundled Heroicons, Lucide, and Feather… |
| 2026-11-29 06:21:13 | [RDCore.UnitTesting.Protocol](https://www.nuget.org/packages/RDCore.UnitTesting.Protocol) | 0.1.0-alpha | 9562-7303 Québec inc. | The names and records of RDCore.UnitTesting's test protocol: its annotations, i… |
| 2026-11-29 06:24:26 | [OpenConnect.Storage.Minio](https://www.nuget.org/packages/OpenConnect.Storage.Minio) | 1.2.3 | OpenConnect.Storage.Minio | Package Description |
| 2026-11-29 06:24:29 | [OpenConnect.Documents](https://www.nuget.org/packages/OpenConnect.Documents) | 1.2.3 | OpenConnect.Documents | Package Description |
| 2026-11-29 06:24:34 | [OpenConnect.Analytics](https://www.nuget.org/packages/OpenConnect.Analytics) | 1.2.3 | OpenConnect.Analytics | Package Description |
| 2026-11-29 06:24:36 | [OpenConnect.Knowledge](https://www.nuget.org/packages/OpenConnect.Knowledge) | 1.2.3 | OpenConnect.Knowledge | Package Description |
| 2026-11-29 06:24:37 | [OpenConnect.IMessaging](https://www.nuget.org/packages/OpenConnect.IMessaging) | 1.2.3 | OpenConnect.IMessaging | Package Description |
| 2026-11-29 06:33:34 | [GitWorktreeMonitor](https://www.nuget.org/packages/GitWorktreeMonitor) | 0.1.0 | coldhighsun | A local web dashboard that shows what AI agents are doing across several git wo… |
| 2026-11-29 07:05:23 | [HagiCode.ModScanner.Host](https://www.nuget.org/packages/HagiCode.ModScanner.Host) | 0.1.0 | HagiCode | Windows-only host for the HagiCode Mod Scanner. It runs the Scanner under a res… |
| 2026-11-29 07:06:04 | [HagiCode.ModScanner](https://www.nuget.org/packages/HagiCode.ModScanner) | 0.1.0 | HagiCode | Offline static scanner for Unity mods. It reports which capabilities the manage… |
| 2026-11-29 07:12:48 | [FluentTypedSql.Schema](https://www.nuget.org/packages/FluentTypedSql.Schema) | 0.2.0 | marafiq | The fluent-typed-sql-schema tool: reads a SQL Server catalog and writes the Flu… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
