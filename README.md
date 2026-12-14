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

## Latest list — 2026-12-14 00:21 UTC

New packages created between 2026-12-13 23:19 UTC and 2026-12-14 00:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T00-21-41-924196Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 23:28:19 | [DocSight](https://www.nuget.org/packages/DocSight) | 0.1.0 | Magnus Samuelsen | Streaming Word (.docx, .docm, .dotx) to Markdown converter for .NET 10. Zero de… |
| 2026-12-13 23:40:50 | [mutato.win-x64](https://www.nuget.org/packages/mutato.win-x64) | 0.9.5 | Stuart Lang | Mutation testing for .NET: seeds small deliberate bugs (mutants) into your C# a… |
| 2026-12-13 23:40:59 | [mutato.win-arm64](https://www.nuget.org/packages/mutato.win-arm64) | 0.9.5 | Stuart Lang | Mutation testing for .NET: seeds small deliberate bugs (mutants) into your C# a… |
| 2026-12-13 23:41:08 | [mutato.linux-x64](https://www.nuget.org/packages/mutato.linux-x64) | 0.9.5 | Stuart Lang | Mutation testing for .NET: seeds small deliberate bugs (mutants) into your C# a… |
| 2026-12-13 23:41:18 | [mutato.linux-arm64](https://www.nuget.org/packages/mutato.linux-arm64) | 0.9.5 | Stuart Lang | Mutation testing for .NET: seeds small deliberate bugs (mutants) into your C# a… |
| 2026-12-13 23:41:27 | [mutato.osx-x64](https://www.nuget.org/packages/mutato.osx-x64) | 0.9.5 | Stuart Lang | Mutation testing for .NET: seeds small deliberate bugs (mutants) into your C# a… |
| 2026-12-13 23:41:36 | [mutato.osx-arm64](https://www.nuget.org/packages/mutato.osx-arm64) | 0.9.5 | Stuart Lang | Mutation testing for .NET: seeds small deliberate bugs (mutants) into your C# a… |
| 2026-12-13 23:41:44 | [mutato](https://www.nuget.org/packages/mutato) | 0.9.5 | Stuart Lang | Mutation testing for .NET: seeds small deliberate bugs (mutants) into your C# a… |
| 2026-12-13 23:58:32 | [ManagedMpd](https://www.nuget.org/packages/ManagedMpd) | 1.0.0 | Tiglate Pileser III | Zero-dependency managed .NET client, real-time idle watcher, and lossless mpd.c… |
| 2026-12-14 00:00:37 | [Rhinox.SqlServer](https://www.nuget.org/packages/Rhinox.SqlServer) | 0.0.43-alpha | Rodrigo Vidal | SQL Server provider and source generator for Rhinox. |
| 2026-12-14 00:11:32 | [CoAgentLib.Agent](https://www.nuget.org/packages/CoAgentLib.Agent) | 0.0.0.3 | Okan Topçu | Base agent, plan contracts, and World Model for CoAgentLib. |
| 2026-12-14 00:11:56 | [CoAgentLib.Solver](https://www.nuget.org/packages/CoAgentLib.Solver) | 0.0.0.3 | Okan Topçu | CoLib constraint solver for the CoAgentLib coherence evaluators. |
| 2026-12-14 00:12:07 | [CoAgentLib.CoMeta.Models](https://www.nuget.org/packages/CoAgentLib.CoMeta.Models) | 0.0.0.3 | Okan Topçu | CoMeta network models and serialization support for CoAgentLib. |
| 2026-12-14 00:12:12 | [CoAgentLib.DeCo](https://www.nuget.org/packages/CoAgentLib.DeCo) | 0.0.0.3 | Okan Topçu | Deliberative coherence for CoMeta models using the CoAgentLib solver. |
| 2026-12-14 00:12:44 | [CoAgentLib.Cognition](https://www.nuget.org/packages/CoAgentLib.Cognition) | 0.0.0.3 | Okan Topçu | Compose all seven coherence types, revise models, replay decisions and learn fr… |
| 2026-12-14 00:12:49 | [CoAgentLib](https://www.nuget.org/packages/CoAgentLib) | 0.0.0.3 | Okan Topçu | Develop cognitive agents with seven types of coherence, model composition, plan… |
| 2026-12-14 00:12:52 | [RZ.Foundation.Blazor.Auth.Auth0](https://www.nuget.org/packages/RZ.Foundation.Blazor.Auth.Auth0) | 0.6.0 | RZ.Foundation.Blazor.Auth.Aut… | Package Description |
| 2026-12-14 00:13:11 | [CoAgentLib.HLA](https://www.nuget.org/packages/CoAgentLib.HLA) | 0.0.0.3 | Okan Topçu | Optional HLA adapter and FIPA ACL conversations for CoAgentLib using Fora RTI. |
| 2026-12-14 00:13:16 | [CoAgentLib.CBML](https://www.nuget.org/packages/CoAgentLib.CBML) | 0.0.0.3 | Okan Topçu | Import C-BML Light orders as CoMeta decision models. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
