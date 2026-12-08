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

## Latest list — 2026-12-08 23:21 UTC

New packages created between 2026-12-08 22:22 UTC and 2026-12-08 23:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T23-21-08-678033Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 22:25:26 | [BimmerDock.Shared](https://www.nuget.org/packages/BimmerDock.Shared) | 0.2.0 | BimmerDock | What the BimmerDock apps (ESeries Link, ESeries Switch, ESeries Studio) share o… |
| 2026-12-08 22:30:42 | [Tedd.DNS.ZoneFiles](https://www.nuget.org/packages/Tedd.DNS.ZoneFiles) | 0.2.0 | Tedd Hansen | Reader for DNS zone files in the master file format of RFC 1035 as BIND reads i… |
| 2026-12-08 22:47:55 | [Spool.Client](https://www.nuget.org/packages/Spool.Client) | 1.0.0 | Spool contributors | Typed .NET client for the SPOOL persistent messaging broker. |
| 2026-12-08 22:50:55 | [NN.Eva.RL](https://www.nuget.org/packages/NN.Eva.RL) | 1.1.0 | Turchak Alexander | Reinforcement learning agent on the feed-forward network of NN.Eva: learning fr… |
| 2026-12-08 22:54:14 | [Lacre](https://www.nuget.org/packages/Lacre) | 0.1.0 | Gn0m0-dei | .NET port of the lacre v1 token format: signed or sealed, compact, URL-safe tok… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
