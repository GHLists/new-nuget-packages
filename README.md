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

## Latest list — 2026-12-29 08:21 UTC

New packages created between 2026-12-29 07:20 UTC and 2026-12-29 08:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T08-21-53-873627Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 07:24:52 | [YaAdmin.Template](https://www.nuget.org/packages/YaAdmin.Template) | 1.1.1 | YaAdmin | 基于 ASP.NET Core 10 + Clean Architecture + Vue3 的企业级后端管理系统模板，含 JWT 认证、用户/角色/权限/字… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
