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

## Latest list — 2026-12-24 10:22 UTC

New packages created between 2026-12-24 09:21 UTC and 2026-12-24 10:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T10-22-19-275537Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 09:23:52 | [AlibabaCloud.SDK.Qwen2BScan20261109](https://www.nuget.org/packages/AlibabaCloud.SDK.Qwen2BScan20261109) | 1.0.0 | Alibaba Cloud | Alibaba Cloud Qwen2BScan (20261109) SDK Library for .NET |
| 2026-12-24 09:29:28 | [Vintasoft.Barcode.Avalonia](https://www.nuget.org/packages/Vintasoft.Barcode.Avalonia) | 16.2.0.1 | VintaSoft LLC | A bridge between Vintasoft.Barcode.dll assembly and Avalonia library. |
| 2026-12-24 09:34:43 | [StoreBilling.Paddle](https://www.nuget.org/packages/StoreBilling.Paddle) | 1.2.0 | StoreBilling contributors | Paddle Billing support: webhook signature verification (more in later releases). |
| 2026-12-24 09:38:15 | [Muonroi.Pdf.Governance](https://www.nuget.org/packages/Muonroi.Pdf.Governance) | 3.1.0 | Le Anh Phi | Zero-dependency pure-managed CSS policy enforcement and HTML/CSS parsing engine… |
| 2026-12-24 09:46:16 | [Knowit.CdnSupport.Optimizely](https://www.nuget.org/packages/Knowit.CdnSupport.Optimizely) | 2.0.0-beta01 | Knowit | Rewrites media URLs in EPiServer CMS. URLs are made unique and cacheable for 1… |
| 2026-12-24 09:49:00 | [Gyscence.Tools.Plugins](https://www.nuget.org/packages/Gyscence.Tools.Plugins) | 1.0.0 | Gyscence | The plugins of Gyscence apps: finds the classes that implement a contract in Pl… |
| 2026-12-24 09:50:28 | [dotnet-piping-server.win-x64](https://www.nuget.org/packages/dotnet-piping-server.win-x64) | 1.0.0 | juner | Self-host command for PipingServer.NET: streaming data transfer over HTTP/HTTPS… |
| 2026-12-24 09:50:29 | [dotnet-piping-server.linux-x64](https://www.nuget.org/packages/dotnet-piping-server.linux-x64) | 1.0.0 | juner | Self-host command for PipingServer.NET: streaming data transfer over HTTP/HTTPS… |
| 2026-12-24 09:50:30 | [dotnet-piping-server.osx-x64](https://www.nuget.org/packages/dotnet-piping-server.osx-x64) | 1.0.0 | juner | Self-host command for PipingServer.NET: streaming data transfer over HTTP/HTTPS… |
| 2026-12-24 09:50:31 | [dotnet-piping-server.osx-arm64](https://www.nuget.org/packages/dotnet-piping-server.osx-arm64) | 1.0.0 | juner | Self-host command for PipingServer.NET: streaming data transfer over HTTP/HTTPS… |
| 2026-12-24 09:50:31 | [dotnet-piping-server.any](https://www.nuget.org/packages/dotnet-piping-server.any) | 1.0.0 | juner | Self-host command for PipingServer.NET: streaming data transfer over HTTP/HTTPS… |
| 2026-12-24 09:50:32 | [dotnet-piping-server](https://www.nuget.org/packages/dotnet-piping-server) | 1.0.0 | juner | Self-host command for PipingServer.NET: streaming data transfer over HTTP/HTTPS… |
| 2026-12-24 09:50:32 | [PipingServer.AspNetCore](https://www.nuget.org/packages/PipingServer.AspNetCore) | 1.0.0 | juner | Streaming data transfer over HTTP/HTTPS for ASP.NET Core: a .NET implementation… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
