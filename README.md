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

## Latest list — 2026-12-19 01:21 UTC

New packages created between 2026-12-19 00:19 UTC and 2026-12-19 01:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T01-21-45-045087Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 00:40:44 | [Meziantou.Framework.WebPlatform.SystemCodecs](https://www.nuget.org/packages/Meziantou.Framework.WebPlatform.SystemCodecs) | 1.0.0 | meziantou | Decodes the audio and the video of Meziantou.Framework.WebPlatform (WebCodecs,… |
| 2026-12-19 00:50:53 | [MacExcelReader.Tool](https://www.nuget.org/packages/MacExcelReader.Tool) | 2.0.1 | Hugh Bellamy | The macexcel command, which converts Microsoft Excel 1.x for Macintosh workshee… |
| 2026-12-19 01:05:05 | [Sendified](https://www.nuget.org/packages/Sendified) | 1.0.0 | Ingreio | Sendified email, push, message history, and webhook verification SDK. |
| 2026-12-19 01:14:48 | [DylansTechStack.Pro.Storage.EntityFramework](https://www.nuget.org/packages/DylansTechStack.Pro.Storage.EntityFramework) | 0.32.0 | Dylan Snel | Stores Storage with Entity Framework Core: the table StoredFiles with its index… |
| 2026-12-19 01:14:50 | [DylansTechStack.Pro.Storage](https://www.nuget.org/packages/DylansTechStack.Pro.Storage) | 0.32.0 | Dylan Snel | Stored files with a kind, a category, a size and a target: uploads through sign… |
| 2026-12-19 01:14:52 | [DylansTechStack.Pro.Storage.Tenancy](https://www.nuget.org/packages/DylansTechStack.Pro.Storage.Tenancy) | 0.32.0 | Dylan Snel | Connects Storage to Tenancy: every new stored file gets the current tenant in i… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
