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

## Latest list — 2026-12-14 07:18 UTC

New packages created between 2026-12-14 06:20 UTC and 2026-12-14 07:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T07-18-56-071917Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 06:21:29 | [DocuNet.Core](https://www.nuget.org/packages/DocuNet.Core) | 0.1.0 | dom | Core types for DocuNet: RasterImage, multi-page Document and an explicit, Nativ… |
| 2026-12-14 06:21:30 | [DocuNet.Pdf](https://www.nuget.org/packages/DocuNet.Pdf) | 0.1.0 | dom | Pure managed, Native AOT-compatible PDF parser, writer, lossless merger, image… |
| 2026-12-14 06:21:30 | [DocuNet.Imaging](https://www.nuget.org/packages/DocuNet.Imaging) | 0.1.0 | dom | Pure managed, Native AOT-compatible PNG, JPEG, multi-page TIFF (incl. CCITT Gro… |
| 2026-12-14 06:29:11 | [Azure.ResourceManager.AppNetwork](https://www.nuget.org/packages/Azure.ResourceManager.AppNetwork) | 1.0.0 | Microsoft | Microsoft Azure management client SDK for Azure resource provider Microsoft.App… |
| 2026-12-14 06:47:09 | [Hubbity](https://www.nuget.org/packages/Hubbity) | 1.0.0 | Maanfee Team (MF) | A SignalR-like real-time communication library built on top of Maanfee.WebSocke… |
| 2026-12-14 06:48:39 | [NoMagicStrings.EntityTypeConfigurations.Generators](https://www.nuget.org/packages/NoMagicStrings.EntityTypeConfigurations.Generators) | 1.1.0.2 | NoMagicStrings.EntityTypeConf… | Package Description |
| 2026-12-14 06:51:12 | [dotnet-console](https://www.nuget.org/packages/dotnet-console) | 0.2.0 | Sumra Yasmin | A Rails-console-style REPL for .NET apps: boots your app and gives you a C# pro… |
| 2026-12-14 07:06:26 | [SunLog.Sdk](https://www.nuget.org/packages/SunLog.Sdk) | 1.1.0 | SunLog Contributors | High-performance, zero-dependency .NET client SDK for SunLog error tracking and… |
| 2026-12-14 07:06:27 | [SunLog.Sdk.AspNetCore](https://www.nuget.org/packages/SunLog.Sdk.AspNetCore) | 1.1.0 | SunLog Contributors | One-line ASP.NET Core integration for SunLog (exception capture, ILogger sink,… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
