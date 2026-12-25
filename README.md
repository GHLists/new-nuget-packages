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

## Latest list — 2026-12-25 10:19 UTC

New packages created between 2026-12-25 09:19 UTC and 2026-12-25 10:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T10-19-52-539165Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 09:22:08 | [HtmlForgeX.Configuration](https://www.nuget.org/packages/HtmlForgeX.Configuration) | 3.13.0 | Przemyslaw Klys | Safe editing of a service's JSON settings file: described settings, review befo… |
| 2026-12-25 09:22:22 | [HtmlForgeX.Mermaid](https://www.nuget.org/packages/HtmlForgeX.Mermaid) | 3.13.0 | Przemyslaw Klys | Mermaid diagrams as HtmlForgeX content: flowcharts, sequence, class, state, ER,… |
| 2026-12-25 09:23:03 | [TickerAll](https://www.nuget.org/packages/TickerAll) | 0.19.0 | TickerAll | Official .NET SDK for TickerAll: the hosted MetaTrader (MT4 and MT5) REST + Web… |
| 2026-12-25 09:32:19 | [MultiRegex](https://www.nuget.org/packages/MultiRegex) | 1.0.2 | Vitaly Yakovlev (optinsoft) | Thread-safe multi-pattern regex matching based on Vectorscan. |
| 2026-12-25 09:35:17 | [Endatix.Contracts](https://www.nuget.org/packages/Endatix.Contracts) | 1.0.0 | Endatix Team | Contracts for integrating with Endatix: the bodies of the events it sends throu… |
| 2026-12-25 09:44:00 | [PatrikVolka.OrchardCore.GoogleConsent2](https://www.nuget.org/packages/PatrikVolka.OrchardCore.GoogleConsent2) | 3.0.1.2 | Patrik Volka | Cookie consent banner and Google Consent Mode v2 for Orchard Core. Runs Google… |
| 2026-12-25 09:47:11 | [MailerMine](https://www.nuget.org/packages/MailerMine) | 1.3.0 | MailerMine | Official .NET SDK for the MailerMine email API: transactional email, contacts,… |
| 2026-12-25 09:57:48 | [Angelves.Mongo.SimpleORM](https://www.nuget.org/packages/Angelves.Mongo.SimpleORM) | 0.1.0 | Angelves | A simple ORM with LINQ, Include and change tracking, in the style of Entity Fra… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
