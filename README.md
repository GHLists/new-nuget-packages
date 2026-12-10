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

## Latest list — 2026-12-10 20:18 UTC

New packages created between 2026-12-10 19:21 UTC and 2026-12-10 20:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T20-18-57-652372Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 19:22:01 | [NT.Blazor.Contracts](https://www.nuget.org/packages/NT.Blazor.Contracts) | 1.0.0 | NT Technologies LLC | Source generator for Blazor apps: typed HttpClient clients, minimal API endpoin… |
| 2026-12-10 19:22:01 | [NT.Blazor.Contracts.Abstractions](https://www.nuget.org/packages/NT.Blazor.Contracts.Abstractions) | 1.0.0 | NT Technologies LLC | Attributes and runtime helpers for NT.Blazor.Contracts: route, versioning and a… |
| 2026-12-10 19:23:02 | [Occcy.Games.Logging](https://www.nuget.org/packages/Occcy.Games.Logging) | 1.0.0 | Björn Albowitz | A small, thread-safe file logger for game dev. |
| 2026-12-10 19:41:47 | [Poshteh.Identities.Contracts](https://www.nuget.org/packages/Poshteh.Identities.Contracts) | 10.1.0 | Poshteh | Public contracts of the Poshteh Identities module (users, roles, features, acce… |
| 2026-12-10 19:41:48 | [Poshteh.Identities](https://www.nuget.org/packages/Poshteh.Identities) | 10.1.0 | Poshteh | Poshteh Identities module: management of users, roles, features and accesses as… |
| 2026-12-10 19:49:36 | [DotNetAgentSurface.Cap.RabbitMq](https://www.nuget.org/packages/DotNetAgentSurface.Cap.RabbitMq) | 0.1.145-preview | dotnet-agent-surface contribu… | An optional AMQP-level broker probe (handshake, credentials and virtual host) f… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
