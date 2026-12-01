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

## Latest list — 2026-12-01 15:23 UTC

New packages created between 2026-12-01 14:21 UTC and 2026-12-01 15:23 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T15-23-20-355549Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 14:21:28 | [RedBird.Extensions.InlineC](https://www.nuget.org/packages/RedBird.Extensions.InlineC) | 1.6.0 | Viktor Legodzinski | Compile C source with TinyCC and call it from RedBird x86 and x64 inline hooks. |
| 2026-12-01 14:22:30 | [DocKiln](https://www.nuget.org/packages/DocKiln) | 0.1.0 | MORB | Fill Word (.docx) templates with data. Write {{Customer.Name}}, {{#each Items}}… |
| 2026-12-01 14:29:06 | [Marmotte.Devops.Mcp](https://www.nuget.org/packages/Marmotte.Devops.Mcp) | 0.1.9-beta | rflechner | MCP server for Marmotte.Devops. |
| 2026-12-01 14:34:43 | [SupportService.Integration](https://www.nuget.org/packages/SupportService.Integration) | 2.0.0 | Alex Cole | Package Description |
| 2026-12-01 14:35:27 | [SupportService.Integration.IGaming](https://www.nuget.org/packages/SupportService.Integration.IGaming) | 2.0.0 | Alex Cole | Package Description |
| 2026-12-01 14:35:43 | [Albatross.EFCore.Admin](https://www.nuget.org/packages/Albatross.EFCore.Admin) | 10.0.2 | Rushui Guan | Package Description |
| 2026-12-01 14:42:09 | [KeyShot.Optimizely.Cms12](https://www.nuget.org/packages/KeyShot.Optimizely.Cms12) | 5.1.0 | KeyShot | KeyShot DAM plugin for Optimizely CMS 12 on .NET 8, 9 and 10 |
| 2026-12-01 15:07:20 | [MonacoLabs.DragDrop](https://www.nuget.org/packages/MonacoLabs.DragDrop) | 0.7.0-preview1 | Stephen Monaco | MVVM-friendly drag and drop for Avalonia: attached drag and drop operations for… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
