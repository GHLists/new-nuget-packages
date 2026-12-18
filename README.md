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

## Latest list — 2026-12-18 16:21 UTC

New packages created between 2026-12-18 15:21 UTC and 2026-12-18 16:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T16-21-46-364199Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 15:45:16 | [D365KnowledgeBase.Reports](https://www.nuget.org/packages/D365KnowledgeBase.Reports) | 1.0.0 | D365KnowledgeBase.Reports | Dynamics 365 Finance and Operations SSRS reports: the report definition (RDL) s… |
| 2026-12-18 15:47:30 | [IsomerAce](https://www.nuget.org/packages/IsomerAce) | 0.1.7 | Customation AS | Compiled mappers: database rows to objects, objects to objects, and object mapp… |
| 2026-12-18 15:51:35 | [Tubatools.MoreCard](https://www.nuget.org/packages/Tubatools.MoreCard) | 1.0.17 | luolan | 图吧工具箱 CE 原生卡片：天气、正在播放、电子木鱼、倒计日、倒计时、待办，以及图片、视频和桌面小猫。 |
| 2026-12-18 16:06:25 | [LogTide.SDK.OpenTelemetry](https://www.nuget.org/packages/LogTide.SDK.OpenTelemetry) | 0.10.0 | LogTide | OpenTelemetry tracing preset for LogTide: one call configures the official Open… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
