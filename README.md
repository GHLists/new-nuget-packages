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

## Latest list — 2026-12-24 02:19 UTC

New packages created between 2026-12-24 01:21 UTC and 2026-12-24 02:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T02-19-49-544839Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 01:41:31 | [ThomasFreudenberg.PsuCtl](https://www.nuget.org/packages/ThomasFreudenberg.PsuCtl) | 0.1.0 | Thomas Freudenberg | Control a Kiprim DC310S bench power supply over USB serial. Set the voltage and… |
| 2026-12-24 02:09:11 | [AioMcp.Plugins.ProjectManagement](https://www.nuget.org/packages/AioMcp.Plugins.ProjectManagement) | 1.0.0 | aio-plugins | AIO MCP plugin for general-purpose project management and AI work tracking: pro… |
| 2026-12-24 02:12:11 | [AioMcp.Plugins.ProjectManagement.Sdk](https://www.nuget.org/packages/AioMcp.Plugins.ProjectManagement.Sdk) | 1.0.0 | aio-plugins | Reusable, storage-agnostic project management SDK: domain models, contracts, va… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
