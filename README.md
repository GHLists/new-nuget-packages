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

## Latest list — 2026-12-14 22:21 UTC

New packages created between 2026-12-14 21:22 UTC and 2026-12-14 22:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T22-21-00-757768Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 21:38:03 | [SI.Rosetta.Policies.HostBuilder](https://www.nuget.org/packages/SI.Rosetta.Policies.HostBuilder) | 1.41.0 | SI.Rosetta.Policies.HostBuild… | Package Description |
| 2026-12-14 21:38:06 | [SI.Rosetta.Policies.KurrentDB](https://www.nuget.org/packages/SI.Rosetta.Policies.KurrentDB) | 1.41.0 | SI.Rosetta.Policies.KurrentDB | Package Description |
| 2026-12-14 21:38:10 | [SI.Rosetta.Policies.TestKit](https://www.nuget.org/packages/SI.Rosetta.Policies.TestKit) | 1.41.0 | SI.Informational.Systems | Test Kit for SI.Rosetta Policies |
| 2026-12-14 21:38:15 | [SI.Rosetta.Policies](https://www.nuget.org/packages/SI.Rosetta.Policies) | 1.41.0 | SI.Rosetta.Policies | Package Description |
| 2026-12-14 21:55:57 | [ManagedCode.FreeHand](https://www.nuget.org/packages/ManagedCode.FreeHand) | 0.0.1 | ManagedCode | Run-scoped context, usage, recovery and tool discovery for Microsoft.Extensions… |
| 2026-12-14 21:55:57 | [ManagedCode.FreeHand.Providers](https://www.nuget.org/packages/ManagedCode.FreeHand.Providers) | 0.0.1 | ManagedCode | Native OpenAI and Anthropic prompt caching and request error handling for FreeH… |
| 2026-12-14 21:55:57 | [ManagedCode.FreeHand.AgentFramework](https://www.nuget.org/packages/ManagedCode.FreeHand.AgentFramework) | 0.0.1 | ManagedCode | Planning, bounded todo loops and OpenTelemetry for Microsoft Agent Framework. |
| 2026-12-14 22:01:09 | [Cirreum.Runtime.Console](https://www.nuget.org/packages/Cirreum.Runtime.Console) | 1.0.0 | Cirreum Contributors | The Cirreum Runtime for console applications: headless programs such as job hos… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
