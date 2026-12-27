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

## Latest list — 2026-12-27 11:22 UTC

New packages created between 2026-12-27 10:20 UTC and 2026-12-27 11:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T11-22-48-550677Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 10:24:50 | [RedCrab.Transport.Kafka.Aws](https://www.nuget.org/packages/RedCrab.Transport.Kafka.Aws) | 6.1.0 | Nicola Boffoli | RedCrab.Transport.Kafka.Aws – AWS MSK IAM authentication for the RedCrab Kafka… |
| 2026-12-27 10:30:43 | [Bread.Mvc.Generator](https://www.nuget.org/packages/Bread.Mvc.Generator) | 1.0.0 | fuxiaokun | Source generator for Bread.Mvc that emits ModelProperty descriptors for Model c… |
| 2026-12-27 10:36:15 | [Reicon.Blazor](https://www.nuget.org/packages/Reicon.Blazor) | 1.0.0 | Dev Chauhan | Official Reicon Razor component library for Blazor (Web App, Server, and WebAss… |
| 2026-12-27 10:49:01 | [SharePoint.ListContext.Tool](https://www.nuget.org/packages/SharePoint.ListContext.Tool) | 0.1.0 | Jeppe Mastrup Spanggaard | Scaffolds the Entities and the List Context of SharePoint.ListContext from exis… |
| 2026-12-27 10:49:01 | [SharePoint.ListContext](https://www.nuget.org/packages/SharePoint.ListContext) | 0.1.0 | Jeppe Mastrup Spanggaard | Entity Framework-style LINQ querying and saving of SharePoint list items, built… |
| 2026-12-27 10:49:02 | [SharePoint.ListContext.Scaffolding](https://www.nuget.org/packages/SharePoint.ListContext.Scaffolding) | 0.1.0 | Jeppe Mastrup Spanggaard | Scaffolds the Entities and the List Context of SharePoint.ListContext from exis… |
| 2026-12-27 10:50:16 | [BlackShield.Security.Sdk](https://www.nuget.org/packages/BlackShield.Security.Sdk) | 0.4.0 | BlackShield Security | Official zero-dependency .NET 8 SDK and MCP adapter for the BlackShield autonom… |
| 2026-12-27 10:50:33 | [Graphene.TeamToDo.Core](https://www.nuget.org/packages/Graphene.TeamToDo.Core) | 1.0.7 | TeamToDo.Core | Team To Do core: domain, protocol and services of the Team To Do collaborative… |
| 2026-12-27 10:55:26 | [Graphene.PhoneMissionTool](https://www.nuget.org/packages/Graphene.PhoneMissionTool) | 1.26.12.27 | PhoneMissionTool | PhoneMission agent tool: list, create and start PhoneMission missions, read fin… |
| 2026-12-27 11:05:00 | [EasyPeppol](https://www.nuget.org/packages/EasyPeppol) | 1.6.0 | Dashweb B.V. | Send invoices and credit notes through Peppol from .NET, with or without UBL, f… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
