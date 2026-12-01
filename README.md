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

## Latest list — 2026-12-01 11:22 UTC

New packages created between 2026-12-01 10:20 UTC and 2026-12-01 11:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T11-22-24-447499Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 10:32:23 | [Vord.AspNetCore.Mcp](https://www.nuget.org/packages/Vord.AspNetCore.Mcp) | 1.0.0 | Vord | Accept Vord agent tokens at your ASP.NET Core MCP server: AddVordMcpAuthenticat… |
| 2026-12-01 10:32:27 | [Vord.Sdk](https://www.nuget.org/packages/Vord.Sdk) | 1.0.0 | Vord | Relying-party .NET SDK for the Vord service: OIDC authentication wiring, JWT-be… |
| 2026-12-01 10:32:30 | [Vord.AspNetCore.Authorization](https://www.nuget.org/packages/Vord.AspNetCore.Authorization) | 1.0.0 | Vord | Permission-based authorization for ASP.NET Core apps secured by Vord: the [Requ… |
| 2026-12-01 11:12:40 | [NovoDwarf.Utilities](https://www.nuget.org/packages/NovoDwarf.Utilities) | 1.0.0 | NovoDwarf | Reusable helpers for disposable resources and collections. |
| 2026-12-01 11:12:54 | [NovoDwarf.FS](https://www.nuget.org/packages/NovoDwarf.FS) | 2.0.0 | NovoDwarf | Interfaces and local implementations for file system operations. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
