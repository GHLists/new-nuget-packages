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

## Latest list — 2026-12-06 09:20 UTC

New packages created between 2026-12-06 08:21 UTC and 2026-12-06 09:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T09-20-49-443469Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 08:39:13 | [MazeFile.MF2](https://www.nuget.org/packages/MazeFile.MF2) | 2.0.1 | MobtaSF | Authenticated MF2 V2 file and text encryption for Unity game data and lightweig… |
| 2026-12-06 08:44:27 | [Mailcatchr.Sdk](https://www.nuget.org/packages/Mailcatchr.Sdk) | 1.0.0 | mailcatchr | Official .NET client for the mailcatchr v1 API. |
| 2026-12-06 09:05:10 | [LingFan.Media.Maui](https://www.nuget.org/packages/LingFan.Media.Maui) | 0.2.1 | MoFeng-02 | Package Description |
| 2026-12-06 09:07:54 | [AutoSerial](https://www.nuget.org/packages/AutoSerial) | 0.2.2 | ramasuke | C++20 serialization. Mark a type with AUTO_SERIAL and auto_serial_gen lists its… |
| 2026-12-06 09:10:56 | [Cratis.Showrunner.Stagedoor](https://www.nuget.org/packages/Cratis.Showrunner.Stagedoor) | 3.1.0 | Cratis | Stagedoor, the trust authority of everything Cratis Direct operates: enrollment… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
