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

## Latest list — 2026-12-17 06:19 UTC

New packages created between 2026-12-17 05:21 UTC and 2026-12-17 06:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T06-19-13-953507Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 05:33:16 | [PulseTrade.BuildInfo](https://www.nuget.org/packages/PulseTrade.BuildInfo) | 0.1.1 | PulseTrade.BuildInfo | Package Description |
| 2026-12-17 05:37:19 | [IPC.Plc.Runtime](https://www.nuget.org/packages/IPC.Plc.Runtime) | 1.0.0 | IPC | PLC communication contracts, built-in drivers, polling and recovery engine. |
| 2026-12-17 05:50:28 | [IPC.Plc.Drivers](https://www.nuget.org/packages/IPC.Plc.Drivers) | 1.0.0 | IPC | PLC, industrial network, equipment and telemetry drivers for IPC.Plc.Core. |
| 2026-12-17 05:53:44 | [AlihAksaraJawa.Nama](https://www.nuget.org/packages/AlihAksaraJawa.Nama) | 1.0.0 | Alih Aksara Jawa | Ubah nama Latin menjadi Aksara Jawa menurut bunyinya, dengan opsi murda dan swa… |
| 2026-12-17 05:55:49 | [Valgridhq.Valgrid](https://www.nuget.org/packages/Valgridhq.Valgrid) | 0.1.0 | Valgrid | A Pulumi package for managing Valgrid internal DNS: namespaces, zones, records,… |
| 2026-12-17 05:59:46 | [IPC.Plc.Core](https://www.nuget.org/packages/IPC.Plc.Core) | 1.0.0 | IPC | IPC.Plc.Core 工业设备自动采集 SDK，支持 .NET 8 和 .NET 10。 |
| 2026-12-17 06:05:11 | [LightWord](https://www.nuget.org/packages/LightWord) | 1.0.0 | Ily Yin | 零依赖的轻量 Word (.docx) 读写库，纯 BCL 实现 OOXML 打包与解析，无需安装 Microsoft Office。 |
| 2026-12-17 06:06:46 | [WFValidators](https://www.nuget.org/packages/WFValidators) | 1.8.0 | Kalidash Palaniappan | WinForms validation controls modeled after ASP.NET validators (RequiredFieldVal… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
