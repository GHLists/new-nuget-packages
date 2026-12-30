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

## Latest list — 2026-12-30 23:22 UTC

New packages created between 2026-12-30 22:20 UTC and 2026-12-30 23:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T23-22-06-44397Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 22:21:13 | [MintPlayer.Polyglot.Sdk](https://www.nuget.org/packages/MintPlayer.Polyglot.Sdk) | 0.13.0 | MintPlayer | An MSBuild SDK for C# projects with .pg (Polyglot) sources: Microsoft.NET.Sdk p… |
| 2026-12-30 22:21:13 | [MintPlayer.Polyglot.Std](https://www.nuget.org/packages/MintPlayer.Polyglot.Std) | 0.13.0 | MintPlayer | The standard library types that Polyglot (.pg) libraries share in C#. Reference… |
| 2026-12-30 22:22:51 | [net3000.almotawif.client](https://www.nuget.org/packages/net3000.almotawif.client) | 1.0.0 | Net3000.ca | Typed client for the Almotawif travel (mt) routes on api.net3000.ca. One method… |
| 2026-12-30 22:24:36 | [Nox.Avalonia.Timeline](https://www.nuget.org/packages/Nox.Avalonia.Timeline) | 2.2.0 | Ricardo Dalarme | Track timeline control in the Nox theme: clips on tracks, zoom, scrubbing, tran… |
| 2026-12-30 22:30:46 | [Kern.Storage](https://www.nuget.org/packages/Kern.Storage) | 0.0.2 | Kern Contributors | Multi-node object and file storage abstraction (IKernStorage) with S3-compatibl… |
| 2026-12-30 22:30:47 | [Kern.Mail](https://www.nuget.org/packages/Kern.Mail) | 0.0.2 | Kern Contributors | Multi-node transactional email with Razor/Blazor SSR templates, queued dispatch… |
| 2026-12-30 22:30:48 | [Kern.Admin](https://www.nuget.org/packages/Kern.Admin) | 0.0.2 | Kern Contributors | Fail-closed operational dashboard package for Kern monoliths: routes, health, d… |
| 2026-12-30 22:30:49 | [Kern.Redis](https://www.nuget.org/packages/Kern.Redis) | 0.0.2 | Kern Contributors | Optional Redis backplane drivers for Kern Realtime (Pub/Sub), Cache (HybridCach… |
| 2026-12-30 22:48:50 | [Doconut.NET6.Forms](https://www.nuget.org/packages/Doconut.NET6.Forms) | 26.12.0 | Smallize | PDF forms plugin for Doconut.NET6 (reads, fills and flattens AcroForm and XFA f… |
| 2026-12-30 22:49:03 | [Doconut.NET8.Forms](https://www.nuget.org/packages/Doconut.NET8.Forms) | 26.12.0 | Smallize | PDF forms plugin for Doconut.NET8 (reads, fills and flattens AcroForm and XFA f… |
| 2026-12-30 22:49:16 | [Doconut.NETFramework.Forms](https://www.nuget.org/packages/Doconut.NETFramework.Forms) | 26.12.0 | Smallize | PDF forms plugin for Doconut.NETFramework (reads, fills and flattens AcroForm a… |
| 2026-12-30 22:49:29 | [Doconut.NETStandard.Forms](https://www.nuget.org/packages/Doconut.NETStandard.Forms) | 26.12.0 | Smallize | PDF forms plugin for Doconut.NETStandard (reads, fills and flattens AcroForm an… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
