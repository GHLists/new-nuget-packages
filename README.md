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

## Latest list — 2026-12-22 16:19 UTC

New packages created between 2026-12-22 15:21 UTC and 2026-12-22 16:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T16-19-58-959755Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 15:24:48 | [Dapplo.StripWolf.Ocr](https://www.nuget.org/packages/Dapplo.StripWolf.Ocr) | 1.0.0 | Dapplo | Text recognition for comic pages as StripWolf reads the ISBN on an imprint page… |
| 2026-12-22 15:30:53 | [DotnetPilot.Pro](https://www.nuget.org/packages/DotnetPilot.Pro) | 0.1.0 | Nick Zdanovych | Local EF Core query and dependency injection lifetime reviews for DotnetPilot P… |
| 2026-12-22 15:38:56 | [OpenUISharp.Avalonia.Shader](https://www.nuget.org/packages/OpenUISharp.Avalonia.Shader) | 0.2.0 | OpenUISharp Contributors | Optional native GPU SkSL fragment shader extension for OpenUISharp.Avalonia pro… |
| 2026-12-22 15:38:57 | [OpenUISharp.Avalonia.Media.LibVLC](https://www.nuget.org/packages/OpenUISharp.Avalonia.Media.LibVLC) | 0.2.0 | OpenUISharp Contributors | LibVLCSharp playback engine backend for OpenUISharp.Avalonia.Media with airspac… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
