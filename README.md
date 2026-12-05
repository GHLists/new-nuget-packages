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

## Latest list — 2026-12-05 06:21 UTC

New packages created between 2026-12-05 05:20 UTC and 2026-12-05 06:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T06-21-41-321244Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 05:23:17 | [Trackberry](https://www.nuget.org/packages/Trackberry) | 0.1.0 | Trackberry | Official .NET client for the Trackberry API: shipments, tracking, documents, pa… |
| 2026-12-05 05:26:16 | [ReflexMap](https://www.nuget.org/packages/ReflexMap) | 0.1.0 | ReflexMap Contributors | Advanced dynamic object-to-struct, map-to-object, and model-to-DTO mapper for .… |
| 2026-12-05 05:27:50 | [Meadowlark.Foundation.Architecture.Xunit](https://www.nuget.org/packages/Meadowlark.Foundation.Architecture.Xunit) | 0.1.0 | Meadowlark Software | xUnit v3 assertions for Meadowlark.Foundation.Architecture checks. |
| 2026-12-05 05:31:16 | [Attritect.Abstractions](https://www.nuget.org/packages/Attritect.Abstractions) | 0.2.0 | Attritect contributors | Attributes, page schema and extension points for Attritect. Has no dependencies… |
| 2026-12-05 05:34:07 | [FclEx.Configuration.Json](https://www.nuget.org/packages/FclEx.Configuration.Json) | 2.5.1 | huoshan12345 | JSON configuration builder extensions for Microsoft.Extensions.Configuration.Js… |
| 2026-12-05 05:35:06 | [FclEx.Configuration](https://www.nuget.org/packages/FclEx.Configuration) | 2.5.1 | huoshan12345 | Configuration builder extensions for Microsoft.Extensions.Configuration, includ… |
| 2026-12-05 05:36:16 | [Attritect.Contracts](https://www.nuget.org/packages/Attritect.Contracts) | 0.2.0 | Attritect contributors | Entity contracts for Attritect: soft delete and audit fields. No dependencies,… |
| 2026-12-05 05:37:20 | [Meadowlark.Foundation.Templates](https://www.nuget.org/packages/Meadowlark.Foundation.Templates) | 0.1.0 | Meadowlark Software | dotnet new templates for Meadowlark services: a whole repository, an API on Pos… |
| 2026-12-05 05:38:50 | [Attritect.Core](https://www.nuget.org/packages/Attritect.Core) | 0.2.0 | Attritect contributors | Core engine for Attritect: metadata, a query engine that translates to SQL, map… |
| 2026-12-05 05:39:38 | [Attritect.EntityFrameworkCore](https://www.nuget.org/packages/Attritect.EntityFrameworkCore) | 0.2.0 | Attritect contributors | Entity Framework Core 10 store for Attritect: queries, persistence, unique chec… |
| 2026-12-05 05:40:46 | [Attritect.AspNetCore](https://www.nuget.org/packages/Attritect.AspNetCore) | 0.2.0 | Attritect contributors | ASP.NET Core integration for Attritect: generic CRUD controllers, routing, auth… |
| 2026-12-05 05:41:32 | [Attritect.Permissions](https://www.nuget.org/packages/Attritect.Permissions) | 0.2.0 | Attritect contributors | Database roles and permissions for Attritect: role, role-permission and user-ro… |
| 2026-12-05 05:42:19 | [Attritect.Templates](https://www.nuget.org/packages/Attritect.Templates) | 0.2.0 | Attritect contributors | dotnet new templates for Attritect, the architecture engine for attribute-drive… |
| 2026-12-05 05:52:03 | [Polhem.AI.Apple](https://www.nuget.org/packages/Polhem.AI.Apple) | 0.1.0 | Polhem contributors | A Microsoft.Extensions.AI IChatClient for Apple's on-device Foundation Models (… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
