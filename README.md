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

## Latest list — 2026-12-14 20:22 UTC

New packages created between 2026-12-14 19:21 UTC and 2026-12-14 20:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T20-22-09-306716Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 19:33:16 | [MinRef](https://www.nuget.org/packages/MinRef) | 0.1.0 | Tosox | Generate minimal, compilable reference assemblies for exactly the API surface y… |
| 2026-12-14 19:35:18 | [Bit.Bmail](https://www.nuget.org/packages/Bit.Bmail) | 11.2.0-pre-01 | bit platform | Checks an email address before an app takes it for an account: whether it belon… |
| 2026-12-14 19:54:15 | [Respect.CommandLine.Abstractions](https://www.nuget.org/packages/Respect.CommandLine.Abstractions) | 0.1.0 | Respect | Serializable command model and contracts for Respect.CommandLine applications a… |
| 2026-12-14 19:54:16 | [Respect.CommandLine](https://www.nuget.org/packages/Respect.CommandLine) | 0.1.0 | Respect | Declarative .NET CLI framework with POSIX/GNU parsing, typed binding, help, com… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
