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

## Latest list — 2026-12-27 00:21 UTC

New packages created between 2026-12-26 23:19 UTC and 2026-12-27 00:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T00-21-33-517731Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 23:30:31 | [SourceConnector](https://www.nuget.org/packages/SourceConnector) | 0.1.0 | iyulab | What the SourceConnector packages share: sets, columns, conditions, complete re… |
| 2026-12-26 23:30:32 | [SourceConnector.OData](https://www.nuget.org/packages/SourceConnector.OData) | 0.1.0 | iyulab | Reads an OData 4 service through SourceConnector: whole sets that rows leaving… |
| 2026-12-26 23:37:26 | [ServiceBroker.Net.Aspire.Hosting](https://www.nuget.org/packages/ServiceBroker.Net.Aspire.Hosting) | 6.0.5 | ServiceBroker.NET Contributors | Official .NET Aspire hosting integration for ServiceBroker.NET: orchestrates SQ… |
| 2026-12-26 23:40:57 | [DylansTechStack.Pro.Audit.HotChocolate](https://www.nuget.org/packages/DylansTechStack.Pro.Audit.HotChocolate) | 0.88.0 | Dylan Snel | The descriptions of the fields of an audit entry in GraphQL, and its id as ID.… |
| 2026-12-26 23:48:47 | [D365KnowledgeBase.ERCore](https://www.nuget.org/packages/D365KnowledgeBase.ERCore) | 1.0.0 | D365KnowledgeBase.ERCore | How Dynamics 365 Finance and Operations Electronic Reporting treats the version… |
| 2026-12-26 23:52:52 | [NdyPush.Client](https://www.nuget.org/packages/NdyPush.Client) | 1.0.0 | NdyLAB | NdyPush çok kiracılı bildirim platformu için resmi .NET 8 sunucu istemci SDK'sı… |
| 2026-12-27 00:01:31 | [Wolfe.Toolbox.OpenApi](https://www.nuget.org/packages/Wolfe.Toolbox.OpenApi) | 0.3.0 | Tom Wolfe | Provides helpers for tweaking generated OpenAPI documents. |
| 2026-12-27 00:04:49 | [FGY.Kernel.AspNetCore](https://www.nuget.org/packages/FGY.Kernel.AspNetCore) | 2.1.0 | Fatih Göktuğ Yıldırım | ASP.NET Core integration package for FGY.Kernel providing IExceptionHandler map… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
