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

## Latest list — 2026-12-17 05:21 UTC

New packages created between 2026-12-17 04:21 UTC and 2026-12-17 05:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T05-21-08-785013Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 04:38:04 | [Syncnet.FlatBuffers](https://www.nuget.org/packages/Syncnet.FlatBuffers) | 26.12.11 | Google LLC | A cross-platform memory efficient serialization library |
| 2026-12-17 04:50:16 | [Cratis.Templates.TypeScript](https://www.nuget.org/packages/Cratis.Templates.TypeScript) | 1.10.0 | Cratis | A template for creating TypeScript web applications with Cratis Arc and Chronic… |
| 2026-12-17 04:53:04 | [Klyt.Rangers.Domain](https://www.nuget.org/packages/Klyt.Rangers.Domain) | 10.1.6 | Pertamina.Rangers.Domain | Package Description |
| 2026-12-17 04:53:16 | [Klyt.Rangers.Shared](https://www.nuget.org/packages/Klyt.Rangers.Shared) | 10.1.6 | Pertamina.Rangers.Shared | Package Description |
| 2026-12-17 04:53:31 | [Klyt.Rangers.Api.Client](https://www.nuget.org/packages/Klyt.Rangers.Api.Client) | 10.1.6 | Pertamina.Rangers.Api.Client | Package Description |
| 2026-12-17 05:11:16 | [Djie.ClickCaptcha](https://www.nuget.org/packages/Djie.ClickCaptcha) | 1.0.0 | Djie | 文字点选验证码公共模块：汉字图片生成、目标字命中区域存储、按顺序+位置的校验（2 分钟过期、一次性消费）。 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
