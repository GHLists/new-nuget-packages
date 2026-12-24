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

## Latest list — 2026-12-24 12:19 UTC

New packages created between 2026-12-24 11:19 UTC and 2026-12-24 12:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T12-19-52-200394Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 11:52:03 | [Morion.SqlClient](https://www.nuget.org/packages/Morion.SqlClient) | 1.0.0 | .NET Foundation,Morion | Pure Managed SNI, zero-reflection, NativeAOT-compatible ADO.NET provider for SQ… |
| 2026-12-24 11:54:34 | [TencentCloudSDKIntlEN.Cngw](https://www.nuget.org/packages/TencentCloudSDKIntlEN.Cngw) | 3.0.1451 | Tencent Cloud API Team | Tencent Cloud API 3.0 SDK for .NET |
| 2026-12-24 12:04:12 | [Messaia.Net.Data.PostgreSql](https://www.nuget.org/packages/Messaia.Net.Data.PostgreSql) | 11.0.0-beta03 | Fouad Messaia | PostgreSQL data access utilities |
| 2026-12-24 12:05:27 | [Cloudmob.ZitadelConfiguration](https://www.nuget.org/packages/Cloudmob.ZitadelConfiguration) | 1.0.0 | Cloudmob | Configuracao e utilitarios de integracao com o ZITADEL para .NET: opcoes de con… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
