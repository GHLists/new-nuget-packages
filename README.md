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

## Latest list — 2026-12-04 21:19 UTC

New packages created between 2026-12-04 20:19 UTC and 2026-12-04 21:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T21-19-01-325203Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 20:24:52 | [Benday.Presentation.Core](https://www.nuget.org/packages/Benday.Presentation.Core) | 3.0.0 | benday | The UI-framework-neutral core of the Benday.Presentation MVVM toolkit: ViewMode… |
| 2026-12-04 20:24:53 | [Benday.Presentation.Wpf](https://www.nuget.org/packages/Benday.Presentation.Wpf) | 3.0.0 | benday | MVVM toolkit for WPF: TextboxField, TextEditorField, ComboboxField, ListboxFiel… |
| 2026-12-04 20:27:15 | [ConsoleMonster.Commands](https://www.nuget.org/packages/ConsoleMonster.Commands) | 3.2.0 | Przemyslaw Klys | Command-line parsing for ConsoleMonster tools: commands, typed options and argu… |
| 2026-12-04 20:29:51 | [DeviceDescriptor.CanOpen](https://www.nuget.org/packages/DeviceDescriptor.CanOpen) | 4.6.0 | DeviceDescriptor.CanOpen | CANopen Electronic Data Sheet (EDS / DCF, CiA 306) descriptor for OneDevice. |
| 2026-12-04 20:39:58 | [MWTech.Dotnet.DataImportExport](https://www.nuget.org/packages/MWTech.Dotnet.DataImportExport) | 0.1.0 | MWTech | Bounded typed CSV and XLSX import/export, row validation and safe literal sprea… |
| 2026-12-04 20:40:05 | [OneDevice.Master.CanOpen](https://www.nuget.org/packages/OneDevice.Master.CanOpen) | 3.2.0 | OneDevice.Master.CanOpen | CANopen master for OneDevice: SDO, NMT, heartbeat, EMCY and TPDOs over an Ixxat… |
| 2026-12-04 20:40:19 | [Labelwright](https://www.nuget.org/packages/Labelwright) | 1.0.0 | Labelwright | Zero-dependency ZPL to PNG renderer. |
| 2026-12-04 20:40:20 | [Labelwright.Cli](https://www.nuget.org/packages/Labelwright.Cli) | 1.0.0 | Labelwright.Cli | Command line ZPL to PNG renderer built on Labelwright. |
| 2026-12-04 20:41:50 | [MWTech.Dotnet.FileStorage](https://www.nuget.org/packages/MWTech.Dotnet.FileStorage) | 0.1.0 | MWTech | Provider-neutral streaming file contract with an operator-owned local filesyste… |
| 2026-12-04 20:42:25 | [MWTech.Dotnet.Idempotency](https://www.nuget.org/packages/MWTech.Dotnet.Idempotency) | 0.1.0 | MWTech | Bounded atomic process-local request claims and response snapshots; not distrib… |
| 2026-12-04 20:43:33 | [MWTech.Dotnet.FileStorage.AzureBlob](https://www.nuget.org/packages/MWTech.Dotnet.FileStorage.AzureBlob) | 0.1.0 | MWTech | Optional streaming Azure Blob FileStorage provider with explicit client ownersh… |
| 2026-12-04 20:44:02 | [MWTech.Dotnet.Idempotency.EntityFrameworkCore](https://www.nuget.org/packages/MWTech.Dotnet.Idempotency.EntityFrameworkCore) | 0.1.0 | MWTech | Optional SQL Server EF Core idempotency claims with caller-owned transactions,… |
| 2026-12-04 20:50:06 | [ServerSMTP](https://www.nuget.org/packages/ServerSMTP) | 0.1.0 | THINK AI SRL | Official .NET 8+ SDK for ServerSMTP.ro (Transactional Email, Batch, Scheduled &… |
| 2026-12-04 21:04:38 | [nNIS](https://www.nuget.org/packages/nNIS) | 0.1.0 | Sebastiano Pallaro | .NET 6/8/10 and .NET Framework 4.6.2/4.7.2 library that reads the NIS (Numero I… |
| 2026-12-04 21:05:39 | [Devolutions.Pinget.Publisher](https://www.nuget.org/packages/Devolutions.Pinget.Publisher) | 0.15.0 | Devolutions | Native WinGet v2 preindexed source publisher for Pinget. |
| 2026-12-04 21:08:05 | [Relate.Net](https://www.nuget.org/packages/Relate.Net) | 1.5.0 | Peter Villadsen | .NET client for Relate, the embedded property-graph database, over its typed C… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
