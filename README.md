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

## Latest list — 2026-11-28 22:20 UTC

New packages created between 2026-11-28 21:20 UTC and 2026-11-28 22:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-28T22-20-49-043413Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-28 21:32:08 | [Dotnetstore.IntegrationFlow.MassTransit](https://www.nuget.org/packages/Dotnetstore.IntegrationFlow.MassTransit) | 0.3.0 | hasse29 | MassTransit v8 adapter for Dotnetstore.IntegrationFlow: observes published, con… |
| 2026-11-28 21:48:55 | [Hi3Helper.Plugin.Core](https://www.nuget.org/packages/Hi3Helper.Plugin.Core) | 0.1.7 | neon-nyan | API contracts, COM interop and utilities for Collapse Launcher plugins. |
| 2026-11-28 21:55:44 | [AndanteTribe.DiscordClient](https://www.nuget.org/packages/AndanteTribe.DiscordClient) | 0.1.0 | AndanteTribe | Discord API client for .NET. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
