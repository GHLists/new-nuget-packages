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

## Latest list — 2026-12-26 11:21 UTC

New packages created between 2026-12-26 10:21 UTC and 2026-12-26 11:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T11-21-46-815225Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 10:45:24 | [DmytroKrasnikov.MiniRpgEngine](https://www.nuget.org/packages/DmytroKrasnikov.MiniRpgEngine) | 1.0.0 | Dmytro Krasnikov | Легка бібліотека на C# для кидків RPG-кубиків (2d6+3, 1d20) та покрокової симул… |
| 2026-12-26 10:47:37 | [DylansTechStack.Pro.Realtime.Tenancy](https://www.nuget.org/packages/DylansTechStack.Pro.Realtime.Tenancy) | 0.81.0 | Dylan Snel | Reads the tenant of the caller of nodeChanges and changes from Tenancy, and rea… |
| 2026-12-26 10:47:41 | [DylansTechStack.Pro.Realtime.HotChocolate](https://www.nuget.org/packages/DylansTechStack.Pro.Realtime.HotChocolate) | 0.81.0 | Dylan Snel | The GraphQL part of Realtime: the subscription nodeChanges and the field change… |
| 2026-12-26 10:47:50 | [Muta.OpenApi](https://www.nuget.org/packages/Muta.OpenApi) | 1.0.0 | JialiZhou | Companion OpenAPI transformers for Microsoft.AspNetCore.OpenApi (.NET 9 / .NET… |
| 2026-12-26 10:47:53 | [Muta.OpenApiUI](https://www.nuget.org/packages/Muta.OpenApiUI) | 1.0.0 | JialiZhou | Modern, Apifox-inspired OpenAPI 3.0/3.1 UI and interactive API debugger for ASP… |
| 2026-12-26 10:52:42 | [lispish.abstractions](https://www.nuget.org/packages/lispish.abstractions) | 0.4.0 | Alex Henderson | What a .NET library references to extend Lispish: the values, errors, native fo… |
| 2026-12-26 11:05:15 | [Packata.LinkML](https://www.nuget.org/packages/Packata.LinkML) | 1.69.0 | Cédric L. Charlier | Native LinkML schema models and YAML/JSON serialization. |
| 2026-12-26 11:06:32 | [R0Browser](https://www.nuget.org/packages/R0Browser) | 0.3.2 | r0ysue | Local R0Browser profiles with Playwright for .NET and Windows CLI integration. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
