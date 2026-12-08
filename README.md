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

## Latest list — 2026-12-08 14:21 UTC

New packages created between 2026-12-08 13:18 UTC and 2026-12-08 14:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T14-21-01-146659Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 13:32:32 | [Industream.MaterialCatalog.Client](https://www.nuget.org/packages/Industream.MaterialCatalog.Client) | 1.0.1 | Sullivan Vanet | Client library for the Industream MaterialCatalog API. |
| 2026-12-08 13:34:09 | [EasyHosting.Cli](https://www.nuget.org/packages/EasyHosting.Cli) | 0.1.1 | eh | Command-line client for EasyHosting. |
| 2026-12-08 13:35:01 | [Moberg.Warp.Bridge.Aws](https://www.nuget.org/packages/Moberg.Warp.Bridge.Aws) | 9.0.0 | Moberg | Amazon SQS / SNS bridge for Warp: sends mapped jobs to SQS queues and SNS topic… |
| 2026-12-08 13:35:47 | [DHI.MikeCore.Linux.ubuntu24](https://www.nuget.org/packages/DHI.MikeCore.Linux.ubuntu24) | 25.0.3 | DHI | MIKE Core native Linux libraries for Ubuntu 24.04. This package is build for Ub… |
| 2026-12-08 13:41:43 | [Arkki.Pdf.Signing](https://www.nuget.org/packages/Arkki.Pdf.Signing) | 1.0.0 | Arkki contributors | PAdES digital signatures for Arkki.Pdf: sign (B-B, B-T with an RFC 3161 timesta… |
| 2026-12-08 13:41:43 | [Arkki.Pdf](https://www.nuget.org/packages/Arkki.Pdf) | 1.0.0 | Arkki contributors | PDF for .NET in pure managed code with no dependencies: a paginating layout eng… |
| 2026-12-08 13:51:34 | [MetaFrm.Core.net11.0](https://www.nuget.org/packages/MetaFrm.Core.net11.0) | 11.0.0 | dsun | Meta Framework Core (Multi platform & Meta management) |
| 2026-12-08 13:54:16 | [Snowcloak.CommonSpec](https://www.nuget.org/packages/Snowcloak.CommonSpec) | 1.0.1.2 | Eauldane | CommonSync contracts and codecs for Snowcloak providers. |
| 2026-12-08 13:57:12 | [RuntimeLens.Integrations.EntityFrameworkCore](https://www.nuget.org/packages/RuntimeLens.Integrations.EntityFrameworkCore) | 2.0.0 | Ramazan Erbasaran | Optional Entity Framework Core instrumentation for RuntimeLens providing SQL co… |
| 2026-12-08 13:57:17 | [RuntimeLens.Integrations.Redis](https://www.nuget.org/packages/RuntimeLens.Integrations.Redis) | 2.0.0 | Ramazan Erbasaran | Optional StackExchange.Redis instrumentation for RuntimeLens capturing command… |
| 2026-12-08 13:57:21 | [RuntimeLens.OpenTelemetry](https://www.nuget.org/packages/RuntimeLens.OpenTelemetry) | 2.0.0 | Ramazan Erbasaran | Optional OpenTelemetry interoperability package for RuntimeLens supporting Acti… |
| 2026-12-08 13:57:26 | [RuntimeLens.Storage.SQLite](https://www.nuget.org/packages/RuntimeLens.Storage.SQLite) | 2.0.0 | Ramazan Erbasaran | High-volume embedded SQLite storage provider for RuntimeLens featuring daily ti… |
| 2026-12-08 13:59:55 | [Fable.WebWorker.CompilerPlugins](https://www.nuget.org/packages/Fable.WebWorker.CompilerPlugins) | 0.0.1 | Caroline Ott | Fable compiler plugin that gives web workers a stable URL without string paths |
| 2026-12-08 13:59:56 | [Fable.WebWorker](https://www.nuget.org/packages/Fable.WebWorker) | 0.0.1 | Caroline Ott | Runtime for Fable web workers that need no string paths |
| 2026-12-08 13:59:57 | [Feliz.UseWebWorker](https://www.nuget.org/packages/Feliz.UseWebWorker) | 0.0.1 | Caroline Ott | React hook for Fable.WebWorker, for use with Feliz |
| 2026-12-08 14:03:57 | [O24Platform](https://www.nuget.org/packages/O24Platform) | 2.5.68 | Linh Nguyen | Nền tảng thư viện dùng chung cho các dự án O24. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
