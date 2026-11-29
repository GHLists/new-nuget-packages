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

## Latest list — 2026-11-29 17:20 UTC

New packages created between 2026-11-29 16:20 UTC and 2026-11-29 17:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T17-20-48-482458Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 16:33:58 | [bottlenoselabs.SDL.Native](https://www.nuget.org/packages/bottlenoselabs.SDL.Native) | 2026.11.29-rc | bottlenoselabs | The native SDL library for Windows, macOS and Linux (x64 and Arm64). Built from… |
| 2026-11-29 16:35:45 | [Wafish.Plugin.Media](https://www.nuget.org/packages/Wafish.Plugin.Media) | 1.2.1-pre | Wafish Team | Wafish.Plugin.Media read-only media delivery for Wafish. |
| 2026-11-29 16:36:09 | [Wafish.Plugin.Media.AzureBlob](https://www.nuget.org/packages/Wafish.Plugin.Media.AzureBlob) | 1.2.1-pre | Wafish Team | Wafish.Plugin.Media.AzureBlob read-only media delivery for Wafish. |
| 2026-11-29 16:36:12 | [Wafish.Plugin.Media.S3](https://www.nuget.org/packages/Wafish.Plugin.Media.S3) | 1.2.1-pre | Wafish Team | Wafish.Plugin.Media.S3 read-only media delivery for Wafish. |
| 2026-11-29 16:37:42 | [Sunmeat.Pulse](https://www.nuget.org/packages/Sunmeat.Pulse) | 1.0.0 | Олександр Загоруйко | Feel the heartbeat of your application. Structured .NET logging for terminals,… |
| 2026-11-29 16:38:05 | [ParquetNeo.OpenTelemetry](https://www.nuget.org/packages/ParquetNeo.OpenTelemetry) | 0.3.0 | Luigi Grilli | Adds the traces and the metrics of ParquetNeo to an OpenTelemetry setup with on… |
| 2026-11-29 16:41:33 | [Oxidized](https://www.nuget.org/packages/Oxidized) | 1.0.1 | Brad Westness | Metapackage bundling all Oxidized runtime libraries, source generators, and Ros… |
| 2026-11-29 16:41:33 | [Oxidized.Core](https://www.nuget.org/packages/Oxidized.Core) | 1.0.1 | Brad Westness | Shared attribute contracts for the Oxidized suite ([MustUse], [DiscriminatedUni… |
| 2026-11-29 16:41:34 | [Oxidized.Guard](https://www.nuget.org/packages/Oxidized.Guard) | 1.0.1 | Brad Westness | Zero-allocation stack-allocated RAII scope guards for .NET (Rust drop/defer pat… |
| 2026-11-29 16:41:35 | [Oxidized.Results](https://www.nuget.org/packages/Oxidized.Results) | 1.0.1 | Brad Westness | Allocation-free Result<T, TError> and Option<T> structs inspired by Rust. |
| 2026-11-29 16:45:26 | [Year2OOP.Library](https://www.nuget.org/packages/Year2OOP.Library) | 1.0.0 | Year2OOP.Library | Package Description |
| 2026-11-29 16:48:06 | [OpenReceive](https://www.nuget.org/packages/OpenReceive) | 0.6.5 | OpenReceive | Receive Lightning payments into your own wallet with a receive-only NWC code, a… |
| 2026-11-29 16:48:11 | [OpenReceive.AspNetCore](https://www.nuget.org/packages/OpenReceive.AspNetCore) | 0.6.5 | OpenReceive | Accept Bitcoin over Lightning in an ASP.NET Core app, paid straight into your o… |
| 2026-11-29 16:50:06 | [Oxidized.Annotations](https://www.nuget.org/packages/Oxidized.Annotations) | 1.0.1 | Brad Westness | Roslyn diagnostic analyzer enforcing [MustUse] on methods, constructors, and ty… |
| 2026-11-29 16:50:24 | [Oxidized.Unions](https://www.nuget.org/packages/Oxidized.Unions) | 1.0.1 | Brad Westness | Roslyn incremental source generator for zero-boxing discriminated unions with e… |
| 2026-11-29 16:53:08 | [SpawnDev.Swarm](https://www.nuget.org/packages/SpawnDev.Swarm) | 0.1.0 | LostBeard | Membership, identity, authority and transport for a swarm of trusted devices on… |
| 2026-11-29 16:58:46 | [Oxidized.Ownership](https://www.nuget.org/packages/Oxidized.Ownership) | 1.0.1 | Brad Westness | Flow-sensitive Roslyn analyzer enforcing Rust-style affine move semantics ([Con… |
| 2026-11-29 16:58:47 | [Oxidized.States](https://www.nuget.org/packages/Oxidized.States) | 1.0.1 | Brad Westness | Roslyn diagnostic analyzer enforcing linear typestate protocols ([Typestate] an… |
| 2026-11-29 16:58:54 | [SonnetDB.Abp.EntityFrameworkCore](https://www.nuget.org/packages/SonnetDB.Abp.EntityFrameworkCore) | 0.1.0 | maikebing | SonnetDB 的 ABP Entity Framework Core 集成，提供模块声明、Provider 配置与工作单元连接复用。 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
