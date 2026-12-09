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

## Latest list — 2026-12-09 12:21 UTC

New packages created between 2026-12-09 11:22 UTC and 2026-12-09 12:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T12-21-52-295084Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 11:28:22 | [Anonymization.Net](https://www.nuget.org/packages/Anonymization.Net) | 0.1.0 | Israel Iyonsi | Zero-dependency, composable anonymization core for .NET: null, redact, mask, ke… |
| 2026-12-09 11:29:42 | [SubjectRights.Net](https://www.nuget.org/packages/SubjectRights.Net) | 0.1.0 | Israel Iyonsi | Entity Framework Core data subject rights for .NET: declare personal data acros… |
| 2026-12-09 11:29:42 | [SubjectRights.Net.AuditChain](https://www.nuget.org/packages/SubjectRights.Net.AuditChain) | 0.1.0 | Israel Iyonsi | Optional adapter that records SubjectRights.Net erasure receipts into an AuditC… |
| 2026-12-09 11:29:58 | [Retention.Net](https://www.nuget.org/packages/Retention.Net) | 0.1.0 | Israel Iyonsi | Declarative EF Core data retention sweep for .NET: delete-on-expiry or anonymiz… |
| 2026-12-09 11:29:59 | [Retention.Net.AuditChain](https://www.nuget.org/packages/Retention.Net.AuditChain) | 0.1.0 | Israel Iyonsi | Optional adapter that records Retention.Net sweep receipts into an AuditChain.N… |
| 2026-12-09 11:29:59 | [Retention.Net.Hosting](https://www.nuget.org/packages/Retention.Net.Hosting) | 0.1.0 | Israel Iyonsi | Optional hosted scheduler that runs the Retention.Net sweep on a drift-free Per… |
| 2026-12-09 11:33:24 | [UnionResult](https://www.nuget.org/packages/UnionResult) | 1.0.0 | UnionResult | Package Description |
| 2026-12-09 11:36:59 | [ArcSharp.Analyzers](https://www.nuget.org/packages/ArcSharp.Analyzers) | 0.1.0-dev | ArcSharp contributors | Roslyn diagnostics for ArcSharp's supported C# subset and possible strong refer… |
| 2026-12-09 11:37:19 | [Pycom.Observability](https://www.nuget.org/packages/Pycom.Observability) | 1.0.0 | Pycom | Thin OpenTelemetry conventions wrapper for Pycom services: correlation, Serilog… |
| 2026-12-09 11:38:46 | [Tamp.Observer.Connector.Blazor](https://www.nuget.org/packages/Tamp.Observer.Connector.Blazor) | 0.3.0-alpha | Scott Singleton | tamp-observer connector for Blazor (Interactive Server and WebAssembly): sessio… |
| 2026-12-09 11:40:34 | [Ellisys.Analysis.Automation](https://www.nuget.org/packages/Ellisys.Analysis.Automation) | 0.2.0 | Ellisys | Idiomatic C# client for the Ellisys analyzer Remote Control automation API. |
| 2026-12-09 11:52:22 | [Blasphemous1.ModTest.Templates](https://www.nuget.org/packages/Blasphemous1.ModTest.Templates) | 0.1.0 | EltonZhang777 | Standalone dotnet template for a Blasphemous 1 verification Mod. |
| 2026-12-09 12:04:03 | [gzVideoPlayer](https://www.nuget.org/packages/gzVideoPlayer) | 2.12.353.1 | GizmoSDK team (gizmosdk@saabg… | Native GizmoSDK plugin that plays video and audio files and network streams as… |
| 2026-12-09 12:06:07 | [17TRACK](https://www.nuget.org/packages/17TRACK) | 2.4.0 | 17TRACK | Official 17TRACK API SDK covering Tracking API v2.4 (3,645+ carriers) and Air C… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
