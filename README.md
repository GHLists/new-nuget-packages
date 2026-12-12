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

## Latest list — 2026-12-12 09:19 UTC

New packages created between 2026-12-12 08:18 UTC and 2026-12-12 09:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T09-19-40-252362Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 08:38:26 | [Guiro.Xunit](https://www.nuget.org/packages/Guiro.Xunit) | 0.1.0 | insigmo | xUnit v3 fixtures for Guiro: a guiro server per test class or collection, an ap… |
| 2026-12-12 08:38:27 | [Guiro](https://www.nuget.org/packages/Guiro) | 0.1.0 | insigmo | Client for guiro, a tool that reads and drives any desktop GUI. Write UI tests… |
| 2026-12-12 08:53:53 | [BiliLite.Danmaku](https://www.nuget.org/packages/BiliLite.Danmaku) | 0.1.0 | xiaoyaocz,cotaku,muyan | 一个 NuGet 包同时提供两个弹幕库的 UWP 与 WinUI3 程序集，使用方按工程目标框架自动选取。 UWP（uap10.0） NSDanmaku.dl… |
| 2026-12-12 08:56:20 | [Agentics.Extensions.Aspire.Fabric](https://www.nuget.org/packages/Agentics.Extensions.Aspire.Fabric) | 0.3.1 | Poul Kjeldager Sørensen | Aspire hosting for Microsoft Fabric and Power BI semantic models: AddFabric(...… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
