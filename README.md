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

## Latest list — 2026-12-08 21:21 UTC

New packages created between 2026-12-08 20:22 UTC and 2026-12-08 21:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T21-21-25-856664Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 20:22:51 | [OtioSharp.Native.linux-arm64](https://www.nuget.org/packages/OtioSharp.Native.linux-arm64) | 0.1.0 | OtioSharp contributors | Native OpenTimelineIO library for OtioSharp on linux-arm64. Install the OtioSha… |
| 2026-12-08 20:22:52 | [OtioSharp.Native.linux-musl-x64](https://www.nuget.org/packages/OtioSharp.Native.linux-musl-x64) | 0.1.0 | OtioSharp contributors | Native OpenTimelineIO library for OtioSharp on linux-musl-x64. Install the Otio… |
| 2026-12-08 20:22:54 | [OtioSharp.Native.linux-x64](https://www.nuget.org/packages/OtioSharp.Native.linux-x64) | 0.1.0 | OtioSharp contributors | Native OpenTimelineIO library for OtioSharp on linux-x64. Install the OtioSharp… |
| 2026-12-08 20:22:57 | [OtioSharp.Native.osx-arm64](https://www.nuget.org/packages/OtioSharp.Native.osx-arm64) | 0.1.0 | OtioSharp contributors | Native OpenTimelineIO library for OtioSharp on osx-arm64. Install the OtioSharp… |
| 2026-12-08 20:22:58 | [OtioSharp.Native.win-x64](https://www.nuget.org/packages/OtioSharp.Native.win-x64) | 0.1.0 | OtioSharp contributors | Native OpenTimelineIO library for OtioSharp on win-x64. Install the OtioSharp p… |
| 2026-12-08 20:22:59 | [OtioSharp](https://www.nuget.org/packages/OtioSharp) | 0.1.0 | OtioSharp contributors | Unofficial .NET bindings for OpenTimelineIO: read, build and write OTIO timelin… |
| 2026-12-08 20:23:00 | [OtioSharp.Adapters.Cmx3600](https://www.nuget.org/packages/OtioSharp.Adapters.Cmx3600) | 0.1.0 | OtioSharp contributors | CMX 3600 EDL adapter for OtioSharp: a C# port of the OpenTimelineIO cmx_3600 ad… |
| 2026-12-08 20:23:02 | [OtioSharp.Adapters.Fcpx](https://www.nuget.org/packages/OtioSharp.Adapters.Fcpx) | 0.1.0 | OtioSharp contributors | Final Cut Pro X (FCPXML) adapter for OtioSharp: a C# port of the OpenTimelineIO… |
| 2026-12-08 20:23:03 | [OtioSharp.Bundles](https://www.nuget.org/packages/OtioSharp.Bundles) | 0.1.0 | OtioSharp contributors | OTIOZ and OTIOD file bundle adapters for OtioSharp: a C# port of the OpenTimeli… |
| 2026-12-08 20:24:21 | [CodaQue.Dbms.ProviderManager](https://www.nuget.org/packages/CodaQue.Dbms.ProviderManager) | 1.0.1 | Sleddie | Package Description |
| 2026-12-08 20:46:12 | [MarbleStudio.Hosting](https://www.nuget.org/packages/MarbleStudio.Hosting) | 0.1.0 | etienneamiche | Socle des backends .NET de l'écosystème services : logs JSON, OpenTelemetry, Pr… |
| 2026-12-08 20:47:52 | [Atya.Messaging.Outbox.PostgreSql](https://www.nuget.org/packages/Atya.Messaging.Outbox.PostgreSql) | 1.0.0 | Arsen Asulyan | PostgreSQL store for the Atya transactional outbox over ADO.NET DbDataSource, w… |
| 2026-12-08 20:48:00 | [Atya.Application.Idempotency.PostgreSql](https://www.nuget.org/packages/Atya.Application.Idempotency.PostgreSql) | 1.0.0 | Arsen Asulyan | PostgreSQL store for Atya idempotency keys over ADO.NET DbDataSource, with no O… |
| 2026-12-08 20:58:24 | [Agentics.Extensions.Aspire.AI](https://www.nuget.org/packages/Agentics.Extensions.Aspire.AI) | 0.3.0 | Poul Kjeldager Sørensen | Aspire hosting for an AI platform that speaks the open ai-platform/1 protocol:… |
| 2026-12-08 20:58:29 | [Agentics.Extensions.Aspire.Foundry](https://www.nuget.org/packages/Agentics.Extensions.Aspire.Foundry) | 0.3.0 | Poul Kjeldager Sørensen | Aspire hosting and emulator for Azure AI Foundry / Azure OpenAI: OpenAI-compati… |
| 2026-12-08 20:58:31 | [Agentics.Extensions.Aspire.Git](https://www.nuget.org/packages/Agentics.Extensions.Aspire.Git) | 0.3.0 | Poul Kjeldager Sørensen | Aspire hosting for a git host: AddGitHost(...).GitHub(owner) or .AzureDevOps(or… |
| 2026-12-08 21:10:43 | [Temporalio.Extensions.Aws.SecretsManager](https://www.nuget.org/packages/Temporalio.Extensions.Aws.SecretsManager) | 1.23.0 | Temporal | Experimental AWS Secrets Manager client config extension for the Temporal .NET… |
| 2026-12-08 21:13:14 | [WizardsDynamicMenu](https://www.nuget.org/packages/WizardsDynamicMenu) | 1.0.1 | Matt Heidenreich | Programmatic UI menu generation library for Godot 4.x. Create complex, nested m… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
