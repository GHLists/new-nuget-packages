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

## Latest list — 2026-12-18 15:21 UTC

New packages created between 2026-12-18 14:19 UTC and 2026-12-18 15:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T15-21-10-059807Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 14:23:06 | [HotSearch.BigQuery](https://www.nuget.org/packages/HotSearch.BigQuery) | 0.2.0 | Lumbridge | Turns plain English or a FHIR search query into one BigQuery SQL statement for… |
| 2026-12-18 14:26:47 | [ProfSend](https://www.nuget.org/packages/ProfSend) | 0.1.0 | ProfSend | Typed .NET 8 and .NET 10 client for submitting merchant emails through the Prof… |
| 2026-12-18 14:29:15 | [Ekom.Payments.Teya.Hosted.Checkout](https://www.nuget.org/packages/Ekom.Payments.Teya.Hosted.Checkout) | 1.1.1 | Vettvangur | Ekom Payments Teya Hosted Checkout - Vettvangur E-Commerce solution |
| 2026-12-18 14:35:58 | [OpenTypeSharp](https://www.nuget.org/packages/OpenTypeSharp) | 1.0.0 | OpenTypeSharp | Package Description |
| 2026-12-18 14:36:06 | [KUKA.Logging](https://www.nuget.org/packages/KUKA.Logging) | 3.4.2 | KUKA Deutschland GmbH | KUKA.Logging provides a common logging abstraction and adapters for multiple lo… |
| 2026-12-18 14:41:31 | [Nucleo.Mediator.Behaviors](https://www.nuget.org/packages/Nucleo.Mediator.Behaviors) | 2.0.0 | RafaelCss | Ready-made pipeline behaviors for Nucleo.Mediator: request logging with timing… |
| 2026-12-18 14:41:31 | [Nucleo.Mediator.FluentValidation](https://www.nuget.org/packages/Nucleo.Mediator.FluentValidation) | 2.0.0 | RafaelCss | FluentValidation pipeline behavior for Nucleo.Mediator: runs every IValidator o… |
| 2026-12-18 14:45:58 | [Meziantou.Framework.Temporal](https://www.nuget.org/packages/Meziantou.Framework.Temporal) | 1.0.0 | meziantou | The date and time types of the JavaScript Temporal API for .NET: Instant, Zoned… |
| 2026-12-18 14:59:33 | [Soenneker.WebPush.Util](https://www.nuget.org/packages/Soenneker.WebPush.Util) | 11.0.1 | Jake Soenneker | A .NET utility for sending encrypted Web Push notifications with VAPID authenti… |
| 2026-12-18 15:00:26 | [KornSW.AbstractFileSystem.FtpConnector](https://www.nuget.org/packages/KornSW.AbstractFileSystem.FtpConnector) | 2.4.0 | KornSW | AFS connectors for FTP, FTPS (explicit/implicit) and SFTP servers. |
| 2026-12-18 15:00:27 | [KornSW.AbstractFileSystem.GitConnector](https://www.nuget.org/packages/KornSW.AbstractFileSystem.GitConnector) | 2.2.0 | KornSW | AFS connector for Git repositories (any Git smart HTTP server like GitHub, Azur… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
