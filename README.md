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

## Latest list — 2026-12-16 05:21 UTC

New packages created between 2026-12-16 04:21 UTC and 2026-12-16 05:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T05-21-50-721929Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 04:43:59 | [Mehedi.EventBus.InMemory](https://www.nuget.org/packages/Mehedi.EventBus.InMemory) | 2.0.0 | Md Mehedi Hasan | In-process transport for Mehedi.EventBus.Abstractions: publish integration even… |
| 2026-12-16 05:01:56 | [EInvoice.Diagnostics](https://www.nuget.org/packages/EInvoice.Diagnostics) | 0.1.0 | jochenschultz | Turn invoice validation reports into practical English and German guidance. Rea… |
| 2026-12-16 05:09:39 | [Findx.Playwright](https://www.nuget.org/packages/Findx.Playwright) | 11.1.2026.1217 | Findx | 基于 Playwright 的 HTML 转 PDF 组件：单例浏览器、隔离 BrowserContext、并发与超时可控、输出原子写入，用于替换 Findx… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
