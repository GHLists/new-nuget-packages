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

## Latest list — 2026-12-15 03:22 UTC

New packages created between 2026-12-15 02:20 UTC and 2026-12-15 03:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T03-22-43-021718Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 02:39:20 | [BizFlow.Abstractions](https://www.nuget.org/packages/BizFlow.Abstractions) | 1.0.3-beta | BizFlow.Abstractions | Task pipeline management system for .NET |
| 2026-12-15 02:39:35 | [BizFlow.Core](https://www.nuget.org/packages/BizFlow.Core) | 1.0.3-beta | Denis R. (RDA83) | Task pipeline management system for .NET |
| 2026-12-15 02:42:11 | [Altemiq.CommandLine.Interceptor.Generator](https://www.nuget.org/packages/Altemiq.CommandLine.Interceptor.Generator) | 3.0.2-beta | Ross King | Altemiq CommandLine assemblies. |
| 2026-12-15 02:42:25 | [oniprobe](https://www.nuget.org/packages/oniprobe) | 0.10.0 | ozy-the-sysadmin and contribu… | Test Oxygen Not Included mods inside the real game: isolated background game in… |
| 2026-12-15 02:48:15 | [GcdsWrapper.Blazor.Templates](https://www.nuget.org/packages/GcdsWrapper.Blazor.Templates) | 0.1.0 | Sean Stilwell | dotnet new templates for creating Blazor applications with GcdsWrapper.Blazor. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
