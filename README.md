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

## Latest list — 2026-12-04 08:19 UTC

New packages created between 2026-12-04 07:19 UTC and 2026-12-04 08:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T08-19-09-698743Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 07:26:12 | [ND.FW.QueueManagement.Core](https://www.nuget.org/packages/ND.FW.QueueManagement.Core) | 2.0.1 | Novacis Digital | Provider-agnostic message publish/consume abstraction for Novacis Digital servi… |
| 2026-12-04 07:33:30 | [Strictly.CQRS.FluentValidation](https://www.nuget.org/packages/Strictly.CQRS.FluentValidation) | 0.1.0-preview | tinhn90 | FluentValidation pipeline behavior for Strictly.CQRS: validates every command a… |
| 2026-12-04 07:33:33 | [Strictly.CQRS.Abstractions](https://www.nuget.org/packages/Strictly.CQRS.Abstractions) | 0.1.0-preview | tinhn90 | Contracts for Strictly.CQRS: commands, queries, handlers, notifications and pip… |
| 2026-12-04 07:33:37 | [Strictly.CQRS](https://www.nuget.org/packages/Strictly.CQRS) | 0.1.0-preview | tinhn90 | A small, fast CQRS mediator for .NET with a MediatR-like API: commands, queries… |
| 2026-12-04 07:35:20 | [StoreBilling.GooglePlay](https://www.nuget.org/packages/StoreBilling.GooglePlay) | 0.1.0 | StoreBilling contributors | Google Play support: subscriptionsv2, one-time purchases and Real-time Develope… |
| 2026-12-04 07:35:21 | [StoreBilling](https://www.nuget.org/packages/StoreBilling) | 0.1.0 | StoreBilling contributors | Store-neutral subscription model and abstractions. |
| 2026-12-04 07:35:22 | [StoreBilling.AppStore](https://www.nuget.org/packages/StoreBilling.AppStore) | 0.1.0 | StoreBilling contributors | App Store support: signed data verification, App Store Server API, Server Notif… |
| 2026-12-04 07:41:33 | [MonixOne.FFlag](https://www.nuget.org/packages/MonixOne.FFlag) | 0.1.0 | MonixOne | Deliver validated remote configuration to ASP.NET Core and .NET Worker services… |
| 2026-12-04 07:42:11 | [AnimeJaNaiSharp.HDV3Compact](https://www.nuget.org/packages/AnimeJaNaiSharp.HDV3Compact) | 2.0.1 | sdcb | Embedded 2x_AnimeJaNai_HD_V3_Compact.onnx (2.4 MB) for AnimeJaNaiSharp.Core: HD… |
| 2026-12-04 07:42:22 | [AnimeJaNaiSharp.HDV3Sharp1Compact](https://www.nuget.org/packages/AnimeJaNaiSharp.HDV3Sharp1Compact) | 2.0.1 | sdcb | Embedded 2x_AnimeJaNai_HD_V3Sharp1_Compact.onnx (2.4 MB) for AnimeJaNaiSharp.Co… |
| 2026-12-04 07:42:30 | [AnimeJaNaiSharp.Core](https://www.nuget.org/packages/AnimeJaNaiSharp.Core) | 2.0.1 | sdcb | Package Description |
| 2026-12-04 07:42:39 | [AnimeJaNaiSharp.HDV3Sharp1UltraCompact](https://www.nuget.org/packages/AnimeJaNaiSharp.HDV3Sharp1UltraCompact) | 2.0.1 | sdcb | Embedded 2x_AnimeJaNai_HD_V3Sharp1_UltraCompact.onnx (1.2 MB) for AnimeJaNaiSha… |
| 2026-12-04 07:42:47 | [AnimeJaNaiSharp.HDV3UltraCompact](https://www.nuget.org/packages/AnimeJaNaiSharp.HDV3UltraCompact) | 2.0.1 | sdcb | Embedded 2x_AnimeJaNai_HD_V3_UltraCompact.onnx (1.2 MB) for AnimeJaNaiSharp.Cor… |
| 2026-12-04 07:42:51 | [AnimeJaNaiSharp.SDV1Beta34Compact](https://www.nuget.org/packages/AnimeJaNaiSharp.SDV1Beta34Compact) | 2.0.1 | sdcb | Embedded 2x_AnimeJaNai_SD_V1beta34_Compact.onnx (2.4 MB) for AnimeJaNaiSharp.Co… |
| 2026-12-04 07:42:52 | [AnimeJaNaiSharp.HDV3Sharp1SuperUltraCompact](https://www.nuget.org/packages/AnimeJaNaiSharp.HDV3Sharp1SuperUltraCompact) | 2.0.1 | sdcb | Embedded 2x_AnimeJaNai_HD_V3Sharp1_SuperUltraCompact.onnx (185 KB) for AnimeJaN… |
| 2026-12-04 07:42:53 | [AnimeJaNaiSharp.HDV3SuperUltraCompact](https://www.nuget.org/packages/AnimeJaNaiSharp.HDV3SuperUltraCompact) | 2.0.1 | sdcb | Embedded 2x_AnimeJaNai_HD_V3_SuperUltraCompact.onnx (185 KB) for AnimeJaNaiShar… |
| 2026-12-04 07:57:04 | [FastCs](https://www.nuget.org/packages/FastCs) | 1.0.0 | TurtleBoiLoni | Shorter types and helper functions to help u speedrun like a C#-Demon |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
