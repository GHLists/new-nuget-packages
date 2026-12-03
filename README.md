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

## Latest list — 2026-12-03 10:21 UTC

New packages created between 2026-12-03 09:22 UTC and 2026-12-03 10:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T10-21-04-592622Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 09:22:58 | [QQBot.Official.Net](https://www.nuget.org/packages/QQBot.Official.Net) | 1.0.0 | QQBot.Official.Net contributo… | 面向腾讯 QQ 官方机器人平台的社区 .NET SDK。支持 HTTP API 与 WebSocket 网关，通过 .NET 事件或 IObservable… |
| 2026-12-03 09:25:13 | [SimdSkia.Avalonia.ManagedCanvas](https://www.nuget.org/packages/SimdSkia.Avalonia.ManagedCanvas) | 0.1.16 | hnlyf168 | Managed canvas leases for Avalonia custom draw operations built with SimdSkia.C… |
| 2026-12-03 09:25:19 | [SimdSkia.Avalonia.Svg](https://www.nuget.org/packages/SimdSkia.Avalonia.Svg) | 0.1.16 | hnlyf168 | Optional SVG document images for SimdSkia and Avalonia 12.2 or later. |
| 2026-12-03 09:29:35 | [AmberIndex.Reflection](https://www.nuget.org/packages/AmberIndex.Reflection) | 0.2.0 | Jeremy Swartwood | Optional reflection-based object-to-token conversion and token-to-class mapping… |
| 2026-12-03 09:29:36 | [AmberIndex.Cli](https://www.nuget.org/packages/AmberIndex.Cli) | 0.2.0 | Jeremy Swartwood | The amberindex command-line tool: checks, lists, queries, diffs and edits DTCG… |
| 2026-12-03 09:29:36 | [AmberIndex.Generators](https://www.nuget.org/packages/AmberIndex.Generators) | 0.2.0 | Jeremy Swartwood | Source generators for AmberIndex: typed accessors (GameTokens.Enemy.Speed) over… |
| 2026-12-03 09:29:37 | [AmberIndex](https://www.nuget.org/packages/AmberIndex) | 0.2.0 | Jeremy Swartwood | Reads, resolves, writes and hot-reloads DTCG design token files (Format Module… |
| 2026-12-03 09:44:26 | [FusionModules.Tool](https://www.nuget.org/packages/FusionModules.Tool) | 0.4.2 | Stanislav Vyshchepan | dotnet modules inventory: services, deployment (Aspire, docker-compose), projec… |
| 2026-12-03 10:10:32 | [Isoplane.AspNetCore](https://www.nuget.org/packages/Isoplane.AspNetCore) | 0.1.0 | Isoplane.AspNetCore | ASP.NET hosting over Isoplane request dispatch, without a guest listener. |
| 2026-12-03 10:10:34 | [Isoplane.AspNetCore.DataProtection.EntityFrameworkCore](https://www.nuget.org/packages/Isoplane.AspNetCore.DataProtection.EntityFrameworkCore) | 0.1.0 | Isoplane.AspNetCore.DataProte… | Keeps ASP.NET Core Data Protection keys in an Entity Framework Core database fr… |
| 2026-12-03 10:10:42 | [Isoplane.Native](https://www.nuget.org/packages/Isoplane.Native) | 0.1.0 | NativePackages | Isoplane local application development using the shared WASM runtime. |
| 2026-12-03 10:10:45 | [Isoplane.OpenTelemetry](https://www.nuget.org/packages/Isoplane.OpenTelemetry) | 0.1.0 | Isoplane.OpenTelemetry | Sends an Isoplane application's OpenTelemetry traces to an OTLP endpoint after… |
| 2026-12-03 10:11:00 | [Isoplane.Sdk](https://www.nuget.org/packages/Isoplane.Sdk) | 0.1.0 | Isoplane.Sdk | Isoplane guest ABI, request bindings and cooperative runtime. |
| 2026-12-03 10:11:01 | [Isoplane.Templates](https://www.nuget.org/packages/Isoplane.Templates) | 0.1.0 | Isoplane.Templates | Isoplane .NET application templates. |
| 2026-12-03 10:11:02 | [Isoplane.Testing](https://www.nuget.org/packages/Isoplane.Testing) | 0.1.0 | Isoplane.Testing | Integration-test ownership of real Isoplane CLI development sessions. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
