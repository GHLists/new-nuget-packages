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

## Latest list — 2026-12-07 23:20 UTC

New packages created between 2026-12-07 22:20 UTC and 2026-12-07 23:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T23-20-27-416626Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 22:23:53 | [Ekom.Payments.Teya](https://www.nuget.org/packages/Ekom.Payments.Teya) | 1.1.3 | Vettvangur | Ekom Payments Teya - Vettvangur E-Commerce solution |
| 2026-12-07 22:23:57 | [Ekom.Payments.Rapyd](https://www.nuget.org/packages/Ekom.Payments.Rapyd) | 1.1.3 | Vettvangur | Ekom Payments Rapyd - Vettvangur E-Commerce solution |
| 2026-12-07 22:37:40 | [SharpColorgram](https://www.nuget.org/packages/SharpColorgram) | 1.0.0 | Colorgram contributors | Extract dominant color palettes from RGB pixels, PNG, and JPEG images. |
| 2026-12-07 22:48:12 | [AF.Umbraco.Cloudflare.R2.Media.Storage](https://www.nuget.org/packages/AF.Umbraco.Cloudflare.R2.Media.Storage) | 1.0.0 | Adriano Fabri | Cloudflare R2 media storage provider for Umbraco 15/16/17/18 (.NET 9/10; Umbrac… |
| 2026-12-07 22:54:34 | [CerbiStream.SqlServer](https://www.nuget.org/packages/CerbiStream.SqlServer) | 3.0.0 | Thomas Nelson,Cerbi | SQL Server / Azure SQL database log destination for CerbiStream. |
| 2026-12-07 22:54:35 | [CerbiStream.All](https://www.nuget.org/packages/CerbiStream.All) | 3.0.0 | Thomas Nelson,Cerbi | Metapackage that references CerbiStream core plus every official destination ad… |
| 2026-12-07 22:59:20 | [Appsectarium.linux-x64](https://www.nuget.org/packages/Appsectarium.linux-x64) | 1.0.0 | dotnetarium | Scan source code and keep the evidence behind application security reviews. |
| 2026-12-07 23:01:22 | [PocketCsvReader.Extractors](https://www.nuget.org/packages/PocketCsvReader.Extractors) | 2.107.0 | Cédric L. Charlier | Composable binary payload extractors for PocketCsvReader and standalone streams. |
| 2026-12-07 23:06:15 | [Appsectarium.win-x64](https://www.nuget.org/packages/Appsectarium.win-x64) | 1.0.0 | dotnetarium | Scan source code and keep the evidence behind application security reviews. |
| 2026-12-07 23:06:29 | [SignetSentry.Client](https://www.nuget.org/packages/SignetSentry.Client) | 1.4.0 | Signet | The .NET server SDK for the Signet fraud and identity API: device assessments,… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
