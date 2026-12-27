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

## Latest list — 2026-12-27 23:20 UTC

New packages created between 2026-12-27 22:19 UTC and 2026-12-27 23:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T23-20-03-617129Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 22:24:28 | [Pageside.V8](https://www.nuget.org/packages/Pageside.V8) | 0.1.0 | staffannyren | Pages in React and SolidJS for ASP.NET Core. They are rendered on the server wi… |
| 2026-12-27 22:24:29 | [Pageside.Csjsx.Headless](https://www.nuget.org/packages/Pageside.Csjsx.Headless) | 0.1.0 | staffannyren | Menus, dialogs, lists and other components without a look of their own, for pag… |
| 2026-12-27 22:24:29 | [Pageside.Build](https://www.nuget.org/packages/Pageside.Build) | 0.1.0 | staffannyren | Builds pages in React and SolidJS without Node. It is a part of Pageside.V8, wh… |
| 2026-12-27 22:24:30 | [Pageside.AspNetCore](https://www.nuget.org/packages/Pageside.AspNetCore) | 0.1.0 | staffannyren | Pages in React, SolidJS or C# with JSX for ASP.NET Core. An endpoint returns a… |
| 2026-12-27 22:24:30 | [Pageside.Csjsx](https://www.nuget.org/packages/Pageside.Csjsx) | 0.1.0 | staffannyren | Pages in C# with JSX for ASP.NET Core. They are rendered on the server and run… |
| 2026-12-27 22:24:31 | [Pageside.Tool](https://www.nuget.org/packages/Pageside.Tool) | 0.1.0 | staffannyren | Adds and removes npm packages in apps with Pageside, without Node: dotnet pages… |
| 2026-12-27 22:25:30 | [MasonLab.OpenApi.Enums](https://www.nuget.org/packages/MasonLab.OpenApi.Enums) | 0.1.0 | MasonLab | Better enum schemas for Microsoft.AspNetCore.OpenApi: options.AddEnumSchemas()… |
| 2026-12-27 22:25:47 | [MasonLab.Lookups.AspNetCore](https://www.nuget.org/packages/MasonLab.Lookups.AspNetCore) | 0.1.0 | MasonLab | Minimal API endpoints for MasonLab.Lookups: GET /lookups and /lookups/{keys} wi… |
| 2026-12-27 22:25:47 | [MasonLab.Lookups](https://www.nuget.org/packages/MasonLab.Lookups) | 0.1.0 | MasonLab | One catalogue for every dropdown, filter and badge: lookup sets from enums and… |
| 2026-12-27 22:39:31 | [OSK.Petra.Godot.Abilities](https://www.nuget.org/packages/OSK.Petra.Godot.Abilities) | 0.1.0 | BlankDev117 | Provides Godot resources for configuring abilities, effects, cooldowns, lifetim… |
| 2026-12-27 22:44:28 | [Dvali.Orm.SqlServer.Api](https://www.nuget.org/packages/Dvali.Orm.SqlServer.Api) | 1.0.1 | Daviti Dvali | Ready-made ASP.NET Core CRUD controllers for Dvali.Orm with SQL Server. |
| 2026-12-27 22:46:17 | [Dvali.Orm.PostgreSql.Api](https://www.nuget.org/packages/Dvali.Orm.PostgreSql.Api) | 1.0.1 | Daviti Dvali | Ready-made ASP.NET Core CRUD controllers for Dvali.Orm with PostgreSQL. |
| 2026-12-27 22:47:50 | [PiperLang.Templates](https://www.nuget.org/packages/PiperLang.Templates) | 0.7.0 | Mark Timmings | Project templates for Piper: a console app and a web API, for dotnet new and Vi… |
| 2026-12-27 23:02:09 | [Wormhole.NET](https://www.nuget.org/packages/Wormhole.NET) | 1.0.0-nightly-02 | Kotz | Unofficial client for wormhole.app, the end-to-end encrypted file sharing servi… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
