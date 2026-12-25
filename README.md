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

## Latest list — 2026-12-25 12:19 UTC

New packages created between 2026-12-25 11:20 UTC and 2026-12-25 12:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T12-19-24-443428Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 11:29:50 | [Suprsonic.YoutubeDownloader](https://www.nuget.org/packages/Suprsonic.YoutubeDownloader) | 0.1.0 | Suprsonic | Download YouTube videos as one MP4 with picture and sound, up to 1080p, or as M… |
| 2026-12-25 11:34:24 | [DemoExam.AutoBackend](https://www.nuget.org/packages/DemoExam.AutoBackend) | 1.0.1 | DemoExam.AutoBackend.Cli | Package Description |
| 2026-12-25 12:11:00 | [GCR.Components](https://www.nuget.org/packages/GCR.Components) | 1.0.0 | GCR | GCR 通用后台组件库：基于 gcr.css 设计体系的 Blazor 组件集合 |
| 2026-12-25 12:11:19 | [Vera20k.Sdk](https://www.nuget.org/packages/Vera20k.Sdk) | 0.1.0 | YuriPlanet | C# API and NetWasm build integration for VERA20K rules, UI and bot modules. |
| 2026-12-25 12:11:35 | [Vera20k.Templates](https://www.nuget.org/packages/Vera20k.Templates) | 0.1.0 | YuriPlanet | Creates VERA20K C# Mods (rules.wasm and ui.wasm) and independent bots (bot.wasm… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
