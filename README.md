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

## Latest list — 2026-12-28 23:19 UTC

New packages created between 2026-12-28 22:19 UTC and 2026-12-28 23:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T23-19-22-581434Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 22:30:01 | [UE4SS.NET](https://www.nuget.org/packages/UE4SS.NET) | 0.4.0 | DasDarki | C# mods for Unreal Engine games, running on CoreCLR inside UE4SS. |
| 2026-12-28 22:34:32 | [NetPowerON.Network.MultiBus](https://www.nuget.org/packages/NetPowerON.Network.MultiBus) | 0.0.0.9 | Darren King | Package Description |
| 2026-12-28 22:34:33 | [NetPowerON.Network.MultiBus.Abstractions](https://www.nuget.org/packages/NetPowerON.Network.MultiBus.Abstractions) | 0.0.0.9 | Darren King | Package Description |
| 2026-12-28 22:34:33 | [NetPowerON.Network.MultiBus.Transport](https://www.nuget.org/packages/NetPowerON.Network.MultiBus.Transport) | 0.0.0.9 | Darren King | Package Description |
| 2026-12-28 22:34:33 | [NetPowerON.Network.MultiBus.Transport.Broadcast](https://www.nuget.org/packages/NetPowerON.Network.MultiBus.Transport.Broadcast) | 0.0.0.9 | Darren King | Package Description |
| 2026-12-28 22:39:23 | [Mailboat](https://www.nuget.org/packages/Mailboat) | 0.1.0 | rkingon | Emails as Razor components, checked by the build. Email-safe primitives, templa… |
| 2026-12-28 22:39:58 | [InZoi.NET](https://www.nuget.org/packages/InZoi.NET) | 0.1.0 | DasDarki | An unofficial C# API for inZOI mods, built on UE4SS.NET. |
| 2026-12-28 22:42:47 | [DataverseSolutionAtlas.XrmToolBox](https://www.nuget.org/packages/DataverseSolutionAtlas.XrmToolBox) | 1.4.1 | Chamara Iresh | Inspect any Dynamics 365 / Power Platform solution directly from your connected… |
| 2026-12-28 22:44:32 | [Mistruna.Core.Logging](https://www.nuget.org/packages/Mistruna.Core.Logging) | 5.3.0 | Mistruna | One set-up of logs for every service: Serilog, request logging, correlation ids… |
| 2026-12-28 23:00:32 | [DomainDetective](https://www.nuget.org/packages/DomainDetective) | 1.0.0 | Przemyslaw Klys | Domain, DNS, email, web, and certificate security analysis toolkit for .NET. |
| 2026-12-28 23:00:34 | [DomainDetective.CtSql](https://www.nuget.org/packages/DomainDetective.CtSql) | 1.0.0 | Przemyslaw Klys | Optional crt.sh PostgreSQL provider for DomainDetective certificate transparenc… |
| 2026-12-28 23:00:34 | [DomainDetective.Visual](https://www.nuget.org/packages/DomainDetective.Visual) | 1.0.0 | Przemyslaw Klys | Optional browser capture and visual fingerprinting components for DomainDetecti… |
| 2026-12-28 23:00:34 | [DomainDetective.Pgp](https://www.nuget.org/packages/DomainDetective.Pgp) | 1.0.0 | Przemyslaw Klys | Optional PGP signature verification components for DomainDetective. |
| 2026-12-28 23:00:35 | [DomainDetective.Reports](https://www.nuget.org/packages/DomainDetective.Reports) | 1.0.0 | Przemyslaw Klys | Shared reporting abstractions and dispatch for DomainDetective outputs. |
| 2026-12-28 23:00:36 | [DomainDetective.Reports.Office](https://www.nuget.org/packages/DomainDetective.Reports.Office) | 1.0.0 | Przemyslaw Klys | Word and Excel reporting components for DomainDetective. |
| 2026-12-28 23:00:36 | [DomainDetective.Reports.Markdown](https://www.nuget.org/packages/DomainDetective.Reports.Markdown) | 1.0.0 | Przemyslaw Klys | Markdown and MarkdownHtml reporting components for DomainDetective. |
| 2026-12-28 23:00:36 | [DomainDetective.Reports.Html](https://www.nuget.org/packages/DomainDetective.Reports.Html) | 1.0.0 | Przemyslaw Klys | HTML reporting components for DomainDetective. |
| 2026-12-28 23:00:37 | [DomainDetective.Reports.Console](https://www.nuget.org/packages/DomainDetective.Reports.Console) | 1.0.0 | Przemyslaw Klys | Terminal reporting components for DomainDetective. |
| 2026-12-28 23:01:16 | [Mailboat.Cli](https://www.nuget.org/packages/Mailboat.Cli) | 0.1.0 | rkingon | Emails as Razor components, checked by the build. The dotnet mailboat tool: pre… |
| 2026-12-28 23:01:17 | [Mailboat.Testing](https://www.nuget.org/packages/Mailboat.Testing) | 0.1.0 | rkingon | Emails as Razor components, checked by the build. Every template's samples as t… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
