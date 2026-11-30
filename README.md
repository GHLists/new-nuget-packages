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

## Latest list — 2026-11-30 23:19 UTC

New packages created between 2026-11-30 22:20 UTC and 2026-11-30 23:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T23-19-48-468027Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 22:32:39 | [Supertext.Kentico.Xperience.Translation](https://www.nuget.org/packages/Supertext.Kentico.Xperience.Translation) | 1.0.0 | Supertext AG | Translate Xperience by Kentico content items and web pages into other languages… |
| 2026-11-30 22:58:32 | [Waring.Maui.Carbon.Drive](https://www.nuget.org/packages/Waring.Maui.Carbon.Drive) | 0.5.0 | Joshua Waring | Drive mode for .NET MAUI apps built with Waring.Maui.Carbon: a script or an AI… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
