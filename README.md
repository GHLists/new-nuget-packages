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

## Latest list — 2026-12-27 13:22 UTC

New packages created between 2026-12-27 12:21 UTC and 2026-12-27 13:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T13-22-53-959584Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 12:22:09 | [ExcelForge](https://www.nuget.org/packages/ExcelForge) | 4.0.0 | ExcelForge | Read and write XLSX and XLSM workbooks in .NET. |
| 2026-12-27 12:22:55 | [AbdallahAlhasan.BulkViewColumnEditor](https://www.nuget.org/packages/AbdallahAlhasan.BulkViewColumnEditor) | 1.0.0 | Abdallah Alhasan | Apply reusable ordered column templates to multiple Dynamics 365 views, with pr… |
| 2026-12-27 12:28:05 | [Arc56.Generated.PrathamKalburgi.AlgoPay-Oracle](https://www.nuget.org/packages/Arc56.Generated.PrathamKalburgi.AlgoPay-Oracle) | 1.0.1.2026122712 | PrathamKalburgi | Generated ARC-56 Algorand smart-contract clients for PrathamKalburgi/AlgoPay-Or… |
| 2026-12-27 12:33:06 | [RoccoZero.Hexa.NET.ImGui](https://www.nuget.org/packages/RoccoZero.Hexa.NET.ImGui) | 1.93.1 | RoccoZero, Juna Meinhold | Dear ImGui Docking bindings with Win32, Direct3D 11 and Vulkan for Windows x64.… |
| 2026-12-27 12:39:41 | [nugetsecprobe-20261227-a1](https://www.nuget.org/packages/nugetsecprobe-20261227-a1) | 1.0.0 | Security Research | NuGet repository signature layout probe. Harmless package; not for production u… |
| 2026-12-27 12:41:01 | [Du.Abp.HangFire.AspNetCore](https://www.nuget.org/packages/Du.Abp.HangFire.AspNetCore) | 0.2.0 | Volosoft / dusdong | Abp.HangFire.AspNetCore |
| 2026-12-27 12:44:14 | [Ahmed.Ledgers](https://www.nuget.org/packages/Ahmed.Ledgers) | 0.4.0 | Wajeeh Ahmed | Double-entry accounting for Entity Framework Core. Inspired by the MIT-licensed… |
| 2026-12-27 12:45:44 | [Gears.Connectors.S3](https://www.nuget.org/packages/Gears.Connectors.S3) | 0.1.1 | Jacob Dahlke | The Gears S3 connector: S3-compatible buckets as connected storage, with their… |
| 2026-12-27 12:47:01 | [Gears.Connectors.Sftp](https://www.nuget.org/packages/Gears.Connectors.Sftp) | 0.1.1 | Jacob Dahlke | The Gears SFTP connector: folders on SSH servers as connected storage, signed i… |
| 2026-12-27 12:48:43 | [Gears.Connectors.OpenSearch](https://www.nuget.org/packages/Gears.Connectors.OpenSearch) | 0.1.1 | Jacob Dahlke | The Gears OpenSearch connector: an OpenSearch cluster as an environment's searc… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
