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

## Latest list — 2026-12-28 00:21 UTC

New packages created between 2026-12-27 23:20 UTC and 2026-12-28 00:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T00-21-38-545311Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 23:20:22 | [BFC.WebSerial](https://www.nuget.org/packages/BFC.WebSerial) | 0.1.0 | Bruno F. Cruz | Serial port access for Blazor WebAssembly apps through the browser Web Serial A… |
| 2026-12-27 23:20:22 | [BFC.WebUsb](https://www.nuget.org/packages/BFC.WebUsb) | 0.1.0 | Bruno F. Cruz | USB device access for Blazor WebAssembly apps through the browser WebUSB API. |
| 2026-12-27 23:32:07 | [PowerTraces.Database](https://www.nuget.org/packages/PowerTraces.Database) | 4.6.0 | PowerTraces contributors | Traces an app's database calls with their parameters: AddPowerTraces().AddDatab… |
| 2026-12-27 23:41:17 | [DotNetCloud.Modules.Sdk](https://www.nuget.org/packages/DotNetCloud.Modules.Sdk) | 0.8.8 | DotNetCloud Contributors | The whole DotNetCloud module contract in one package: manifest v2 model and loa… |
| 2026-12-27 23:48:05 | [rapidapi_TextTranslation](https://www.nuget.org/packages/rapidapi_TextTranslation) | 1.0.0 | Jonathan Mousley | Shared utilities for .NET applications. |
| 2026-12-28 00:12:30 | [BlazorQueries](https://www.nuget.org/packages/BlazorQueries) | 1.0.0 | Boakade | Typed queries, shared caching and mutations for Blazor WebAssembly and Interact… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
