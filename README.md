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

## Latest list — 2026-11-30 09:20 UTC

New packages created between 2026-11-30 08:20 UTC and 2026-11-30 09:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T09-20-25-362655Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 08:25:36 | [Intent.Modules.Metadata.ApiGateway](https://www.nuget.org/packages/Intent.Modules.Metadata.ApiGateway) | 1.0.0 | Intent Architect | Package for accessing the Api Gateway elements. |
| 2026-11-30 08:26:55 | [VpnHood.Manager.Console.Client](https://www.nuget.org/packages/VpnHood.Manager.Console.Client) | 5.0.0 | OmegaHood LLC | The client of VpnHood! MANAGER's console API: projects, servers and access keys. |
| 2026-11-30 08:40:38 | [Marmotte.Devops](https://www.nuget.org/packages/Marmotte.Devops) | 0.1.3-beta | rflechner | A minimalist C# DSL for scripting builds with .NET file-based apps. |
| 2026-11-30 08:40:39 | [Marmotte.Devops.Build](https://www.nuget.org/packages/Marmotte.Devops.Build) | 0.1.3-beta | rflechner | A minimalist C# DSL for scripting builds with .NET file-based apps. |
| 2026-11-30 08:40:39 | [Marmotte.Devops.Deploy](https://www.nuget.org/packages/Marmotte.Devops.Deploy) | 0.1.3-beta | rflechner | Package Description |
| 2026-11-30 08:41:45 | [JsonSchema.Net.hu-HU](https://www.nuget.org/packages/JsonSchema.Net.hu-HU) | 1.0.0 | Greg Dennis | JsonSchema.Net Locale Hungarian (hu-HU) |
| 2026-11-30 08:59:47 | [MusselGantt.Core](https://www.nuget.org/packages/MusselGantt.Core) | 1.0.0 | machi_pon | Model, calendars, scheduling, undo and JSON of MusselGantt, without UI |
| 2026-11-30 08:59:57 | [MusselGantt](https://www.nuget.org/packages/MusselGantt) | 1.0.0 | machi_pon | Gantt chart for Blazor with a task table and a timeline, edited by typing and d… |
| 2026-11-30 09:02:37 | [AIKernel.Providers.Svs](https://www.nuget.org/packages/AIKernel.Providers.Svs) | 0.3.0 | Takuya Sogawa | AIKernel 0.3.0 capability adapter for an externally provisioned score singing e… |
| 2026-11-30 09:05:44 | [AutoGrpc](https://www.nuget.org/packages/AutoGrpc) | 1.0.0 | AutoGrpc | AutoGrpc Core Abstractions - Mark your services with [GrpcService] and let the… |
| 2026-11-30 09:05:47 | [AutoGrpc.AspNetCore](https://www.nuget.org/packages/AutoGrpc.AspNetCore) | 1.0.0 | AutoGrpc | AutoGrpc ASP.NET Core server-side integration - AddAutoGrpc(), MapAutoGrpcServi… |
| 2026-11-30 09:05:50 | [AutoGrpc.Client](https://www.nuget.org/packages/AutoGrpc.Client) | 1.0.0 | AutoGrpc | AutoGrpc strong-typed gRPC client registration - AddAutoGrpcClient<T>(). |
| 2026-11-30 09:07:20 | [GroupDocs.Merger.Net48](https://www.nuget.org/packages/GroupDocs.Merger.Net48) | 26.11.0 | Aspose | Runtime assemblies for GroupDocs.Merger targeting .NET Framework 4.8. Install d… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
