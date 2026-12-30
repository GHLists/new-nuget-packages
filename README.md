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

## Latest list — 2026-12-30 00:19 UTC

New packages created between 2026-12-29 23:19 UTC and 2026-12-30 00:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T00-19-42-301892Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 23:42:32 | [RResults.Extensions.AspNetCore](https://www.nuget.org/packages/RResults.Extensions.AspNetCore) | 2.0.0 | SarcasticMoose | ASP.NET Core integration for RResults: turn Result<T, TError> and Option<T> int… |
| 2026-12-29 23:43:19 | [LYSoft.Libs.Desktop.CPC3.WinUI](https://www.nuget.org/packages/LYSoft.Libs.Desktop.CPC3.WinUI) | 11.1.4 | LYSoft | 适用于 WinUI 3 的 CPC3 账户、权限、会话、设备、审计及策略管理页面。 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
