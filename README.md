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

## Latest list — 2026-12-02 20:23 UTC

New packages created between 2026-12-02 19:20 UTC and 2026-12-02 20:23 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T20-23-02-771221Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 19:20:34 | [Coworkee.Developer](https://www.nuget.org/packages/Coworkee.Developer) | 0.1.20 | fgilde | SDK downloads of the developer portal: TypeScript, C#, Python and Go clients ge… |
| 2026-12-02 19:24:01 | [RecursiveAI.OneContact.Models.Tier1](https://www.nuget.org/packages/RecursiveAI.OneContact.Models.Tier1) | 1.1.0 | Recursive AI, LLC | Trained models for RecursiveAI.OneContact that read what its rules leave open i… |
| 2026-12-02 19:24:03 | [RecursiveAI.OneContact.Models](https://www.nuget.org/packages/RecursiveAI.OneContact.Models) | 1.1.0 | Recursive AI, LLC | Trained models for RecursiveAI.OneContact that read what its rules leave open i… |
| 2026-12-02 19:26:54 | [EcoSQL.Connect.NET10](https://www.nuget.org/packages/EcoSQL.Connect.NET10) | 2.0.0 | Sleddie | Package Description |
| 2026-12-02 19:32:02 | [Squiddy](https://www.nuget.org/packages/Squiddy) | 0.9.0 | Squiddy | Remote configuration and app gate from Squiddy for .NET on Windows, Linux, macO… |
| 2026-12-02 19:38:57 | [Queuey.Client](https://www.nuget.org/packages/Queuey.Client) | 1.0.0 | Queuey | Official .NET SDK for Queuey — decorate, sync, publish. A tiny, dependency-ligh… |
| 2026-12-02 19:38:59 | [Queuey.Server.Hosting](https://www.nuget.org/packages/Queuey.Server.Hosting) | 1.0.0 | Queuey | Runs a self-hosted Queuey on this machine for local development: QueueyServer.E… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
