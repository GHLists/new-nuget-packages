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

## Latest list — 2026-12-14 09:20 UTC

New packages created between 2026-12-14 08:21 UTC and 2026-12-14 09:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T09-20-09-613866Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 08:35:56 | [Sevencat.SharpBoot.Host](https://www.nuget.org/packages/Sevencat.SharpBoot.Host) | 0.2.0 | sevencat | SharpBoot 的宿主集成包：Generic Host / ASP.NET Core 的 IServiceProviderFactory 桥接，以及 Mi… |
| 2026-12-14 08:38:26 | [Hawkynt.NativeForms.Designer](https://www.nuget.org/packages/Hawkynt.NativeForms.Designer) | 1.0.0.24 | Hawkynt | The NativeForms Designer: a standalone, cross-platform visual designer for Nati… |
| 2026-12-14 08:38:27 | [Hawkynt.NativeForms.Flags](https://www.nuget.org/packages/Hawkynt.NativeForms.Flags) | 1.0.0.1 | Hawkynt | Country and region flags for NativeForms as pre-rendered PNG images at 16, 24 a… |
| 2026-12-14 08:38:29 | [Hawkynt.NativeForms.Templates](https://www.nuget.org/packages/Hawkynt.NativeForms.Templates) | 1.0.0.3 | Hawkynt | dotnet new templates for NativeForms: nativeforms-form creates MyForm.cs and My… |
| 2026-12-14 08:41:14 | [GoesSoftware.VsCli](https://www.nuget.org/packages/GoesSoftware.VsCli) | 2.8.4 | vitoxie | Quaff / GoBridge 空间资产管理 CLI 工具（Agents / Skills / MCP / Space Tools / Space Serv… |
| 2026-12-14 08:43:59 | [Robbiblubber.Data](https://www.nuget.org/packages/Robbiblubber.Data) | 3.1.0 | Alexander Lang | The library provides support extensions for ADO.NET. |
| 2026-12-14 08:45:03 | [LegoBluetooth.Common](https://www.nuget.org/packages/LegoBluetooth.Common) | 1.0.0 | Laurent Ellerbach | LEGO Bluetooth Low Energy protocol messages, devices, and hub implementations f… |
| 2026-12-14 09:05:02 | [UE.Toolkit.DenshattackProtoTypes](https://www.nuget.org/packages/UE.Toolkit.DenshattackProtoTypes) | 1.0.2 | Rirurin | UE Toolkit generated classes and structs for Denshattack! (UE 5.6) |
| 2026-12-14 09:05:03 | [UE.Toolkit.IOStoreTest51Types](https://www.nuget.org/packages/UE.Toolkit.IOStoreTest51Types) | 1.0.2 | Rirurin | UE Toolkit generated classes and structs for Third Person Sample (UE 5.1) |
| 2026-12-14 09:05:05 | [UE.Toolkit.IrisTypes](https://www.nuget.org/packages/UE.Toolkit.IrisTypes) | 1.0.2 | Rirurin | UE Toolkit generated classes and structs for Life is Strange: Reunion (UE 5.5) |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
