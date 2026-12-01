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

## Latest list — 2026-12-01 19:21 UTC

New packages created between 2026-12-01 18:22 UTC and 2026-12-01 19:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T19-21-14-033342Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 18:22:34 | [LibMagic.Managed.Database](https://www.nuget.org/packages/LibMagic.Managed.Database) | 1.0.0 | SeNS | Embedded compiled upstream magic database for LibMagic.Managed. |
| 2026-12-01 18:22:37 | [LibMagic.Managed](https://www.nuget.org/packages/LibMagic.Managed) | 1.0.0 | SeNS | Fully managed C# port of libmagic (file type identification engine and magic(5)… |
| 2026-12-01 18:39:44 | [Ranvier.View.Preview](https://www.nuget.org/packages/Ranvier.View.Preview) | 0.1.0 | shayanhabibi | The live component preview of Ranvier.View: the pipe protocol, the knob model a… |
| 2026-12-01 18:39:47 | [Ranvier.View.Preview.Traced](https://www.nuget.org/packages/Ranvier.View.Preview.Traced) | 0.1.0 | shayanhabibi | The traced build of Ranvier.View.Preview, the live component preview of Ranvier… |
| 2026-12-01 18:40:11 | [Keboo.127Cache](https://www.nuget.org/packages/Keboo.127Cache) | 0.0.1 | Keboo | A local NuGet feed for packages produced by GitHub Actions pull request builds. |
| 2026-12-01 18:45:40 | [EcoSQL.Request.NET10](https://www.nuget.org/packages/EcoSQL.Request.NET10) | 2.0.0 | Sleddie | Package Description |
| 2026-12-01 18:50:15 | [HijriCalendar](https://www.nuget.org/packages/HijriCalendar) | 1.0.0 | ahmadnedal | A cross-platform Hijri and Gregorian calendar conversion library for .NET and J… |
| 2026-12-01 18:51:05 | [AIKernel.Hosting.DenseModels](https://www.nuget.org/packages/AIKernel.Hosting.DenseModels) | 0.3.1 | Takuya Sogawa | Configuration binding, startup admission and Hosting registration for AIKernel… |
| 2026-12-01 19:07:01 | [Foxpaws](https://www.nuget.org/packages/Foxpaws) | 4.0.1 | The Ameed | Package Description |
| 2026-12-01 19:14:07 | [DotSwift](https://www.nuget.org/packages/DotSwift) | 0.1.0 | Brandon Wong | Automatic C ABI, XCFramework, and idiomatic Swift package generator for .NET Na… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
