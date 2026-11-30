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

## Latest list — 2026-11-30 03:19 UTC

New packages created between 2026-11-30 02:20 UTC and 2026-11-30 03:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T03-19-33-882406Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 02:24:12 | [Alternet.UI.Controls](https://www.nuget.org/packages/Alternet.UI.Controls) | 1.2.3 | AlterNET Software | AlterNET UI Controls: XControls for multi-platform use. |
| 2026-11-30 02:39:42 | [Av.Design](https://www.nuget.org/packages/Av.Design) | 0.5.0 | Av.Design | Av Avalonia 组件库单包分发：39 个组件程序集 + 内置默认主题，一行 AvDesignHost.Configure() 全库可用。目标框架 ne… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
