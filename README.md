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

## Latest list — 2026-12-28 14:18 UTC

New packages created between 2026-12-28 13:19 UTC and 2026-12-28 14:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T14-18-55-17869Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 13:21:41 | [WebSpark.TailwindThemes](https://www.nuget.org/packages/WebSpark.TailwindThemes) | 5.5.0 | Mark Hazleton,Make Bold Solut… | Ready-made Tailwind CSS themes for ASP.NET Core. Your site serves each theme as… |
| 2026-12-28 13:23:06 | [nanoFramework.Iot.Device.Ens160](https://www.nuget.org/packages/nanoFramework.Iot.Device.Ens160) | 1.0.1 | nanoframework | This package includes the .NET IoT Core binding Iot.Device.Ens160 for .NET nano… |
| 2026-12-28 13:24:33 | [BlitzPdf](https://www.nuget.org/packages/BlitzPdf) | 0.1.0-beta | BlitzPdf contributors | Fast, fully managed PDF generation for .NET: fluent C# API or XML templates, ta… |
| 2026-12-28 13:34:31 | [Interactions](https://www.nuget.org/packages/Interactions) | 1.0.0 | dducode | Connect .NET modules with strongly typed queries, commands, and events. Registe… |
| 2026-12-28 13:42:27 | [Vtesr](https://www.nuget.org/packages/Vtesr) | 0.0.1 | YourName | Empty sample package with te |
| 2026-12-28 13:52:52 | [Novolis.Raylib.Scene](https://www.nuget.org/packages/Novolis.Raylib.Scene) | 2027.0.1.125 | Novolis | CAD-agnostic GPU scene renderer for Raylib: meshes, materials, lights, camera m… |
| 2026-12-28 13:53:14 | [Waland](https://www.nuget.org/packages/Waland) | 0.3.0 | Waland | Official .NET SDK for the Waland WhatsApp API |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
