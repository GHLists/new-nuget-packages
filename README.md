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

## Latest list — 2026-12-25 21:22 UTC

New packages created between 2026-12-25 20:21 UTC and 2026-12-25 21:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T21-22-04-357027Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 20:29:21 | [Microfon.Papoi](https://www.nuget.org/packages/Microfon.Papoi) | 1.0.0 | Microfon.Papoi | Справочник команд, SQL-примеров и готовых решений для PostgreSQL, ASP.NET Core… |
| 2026-12-25 20:33:31 | [Mascaron.Maker](https://www.nuget.org/packages/Mascaron.Maker) | 0.1.0 | nullkelvin | Turn a portrait photo into an animated 3D face made of dots, for the Mascaron p… |
| 2026-12-25 20:33:32 | [Mascaron.Wpf](https://www.nuget.org/packages/Mascaron.Wpf) | 0.1.0 | nullkelvin | A WPF element that shows a living face made of dots. |
| 2026-12-25 20:33:33 | [Mascaron](https://www.nuget.org/packages/Mascaron) | 0.1.0 | nullkelvin | A living face made of dots for WPF, WinUI, MAUI, Avalonia, Unity or any pixel b… |
| 2026-12-25 20:43:31 | [Vestigium-CLI](https://www.nuget.org/packages/Vestigium-CLI) | 1.0.0 | Vestigium | Package Description |
| 2026-12-25 21:00:58 | [Sawabona.Sdk](https://www.nuget.org/packages/Sawabona.Sdk) | 0.1.0 | Kionowo | Client SDK for the Sawabona licensing engine: validate a licence over HTTPS, ve… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
