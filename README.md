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

## Latest list — 2026-12-01 18:22 UTC

New packages created between 2026-12-01 17:20 UTC and 2026-12-01 18:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T18-22-13-880672Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 17:21:26 | [ARX.AIRO.SDK.AdaptiveService](https://www.nuget.org/packages/ARX.AIRO.SDK.AdaptiveService) | 1.0.1 | X-Rising Lab Technologies OPC | The AIRO contract for records and Mekanisms: IArxAdaptiveService, the Mekanism… |
| 2026-12-01 17:21:33 | [ARX.AIRO.SDK.Pulsar](https://www.nuget.org/packages/ARX.AIRO.SDK.Pulsar) | 1.0.1 | X-Rising Lab Technologies OPC | The AIRO Pulsar document (version 2): the definition model, its hand-written re… |
| 2026-12-01 17:21:38 | [ARX.AIRO.SDK.Identity](https://www.nuget.org/packages/ARX.AIRO.SDK.Identity) | 1.0.1 | X-Rising Lab Technologies OPC | AIRO sign-in tokens: the claim names, the caller's identity, access levels, and… |
| 2026-12-01 17:21:42 | [ARX.AIRO.SDK.Identity.AspNetCore](https://www.nuget.org/packages/ARX.AIRO.SDK.Identity.AspNetCore) | 1.0.1 | X-Rising Lab Technologies OPC | AIRO sign-in for ASP.NET Core services: the bearer-token scheme, the settings,… |
| 2026-12-01 17:21:47 | [ARX.AIRO.SDK.AdaptiveService.Client](https://www.nuget.org/packages/ARX.AIRO.SDK.AdaptiveService.Client) | 1.0.1 | X-Rising Lab Technologies OPC | The remote AIRO client: IArxAdaptiveService and IArxQueue over the Adaptive ser… |
| 2026-12-01 17:21:51 | [ARX.AIRO.SDK](https://www.nuget.org/packages/ARX.AIRO.SDK) | 1.0.1 | X-Rising Lab Technologies OPC | AIRO's .NET SDK in one install: the Mekanism and record contract, the remote cl… |
| 2026-12-01 17:24:38 | [Asteroid.GodotTestSdk](https://www.nuget.org/packages/Asteroid.GodotTestSdk) | 0.1.2 | Asteroid.GodotTestSdk | MSBuild SDK for Godot test libraries loaded by a Godot host. |
| 2026-12-01 17:45:52 | [NuvTools.Data.EntityFrameworkCore.Sqlite](https://www.nuget.org/packages/NuvTools.Data.EntityFrameworkCore.Sqlite) | 11.0.0 | Nuv Tools | SQLite integration for NuvTools.Data.EntityFrameworkCore with simplified DbCont… |
| 2026-12-01 17:50:00 | [DominiqueBoerner.Meerkat.Templates](https://www.nuget.org/packages/DominiqueBoerner.Meerkat.Templates) | 1.17.0 | Dominique Börner | A template for "dotnet new" that creates a widget for Meerkat as a plugin: dotn… |
| 2026-12-01 18:05:23 | [Doconut.NET8.Engines.Ocr](https://www.nuget.org/packages/Doconut.NET8.Engines.Ocr) | 26.11.0 | Smallize | OCR engine for Doconut .NET 8. With a licence that includes Search, it makes sc… |
| 2026-12-01 18:05:45 | [Doconut.NET6.Engines.Ocr](https://www.nuget.org/packages/Doconut.NET6.Engines.Ocr) | 26.11.0 | Smallize | OCR engine for Doconut .NET 6. With a licence that includes Search, it makes sc… |
| 2026-12-01 18:06:12 | [Doconut.NETStandard.Engines.Ocr](https://www.nuget.org/packages/Doconut.NETStandard.Engines.Ocr) | 26.11.0 | Smallize | OCR engine for Doconut .NET Standard 2.1. With a licence that includes Search,… |
| 2026-12-01 18:06:59 | [Doconut.NETFramework.Engines.Ocr](https://www.nuget.org/packages/Doconut.NETFramework.Engines.Ocr) | 26.11.0 | Smallize | OCR engine for Doconut .NET Framework 4.7.2 (64-bit). With a licence that inclu… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
