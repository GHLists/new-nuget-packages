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

## Latest list — 2026-12-15 06:19 UTC

New packages created between 2026-12-15 05:21 UTC and 2026-12-15 06:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T06-19-43-732857Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 05:43:44 | [Patina.Runtime.Native](https://www.nuget.org/packages/Patina.Runtime.Native) | 2.0.0 | Tom Laird-McConnell | Native-memory allocators checked by the Patina ownership analyzer: NativeBuffer… |
| 2026-12-15 05:54:35 | [Metigator.NumberSystem.HH](https://www.nuget.org/packages/Metigator.NumberSystem.HH) | 1.0.0 | Hamdy Hegazy | A package to Convert from number system to any other number system |
| 2026-12-15 05:58:35 | [MasonLab.CommandLine](https://www.nuget.org/packages/MasonLab.CommandLine) | 0.1.0 | MasonLab | Small helpers for System.CommandLine 3: fluent With/Does to build commands in o… |
| 2026-12-15 05:59:29 | [Linthing.Led.Core](https://www.nuget.org/packages/Linthing.Led.Core) | 0.0.2026.1215 | Linthing.Net | LED 车道显示屏统一接入库：一套 ILedDevice 接口覆盖 DtLed（485 通用协议 V2.8）、HmLed（红门 V2.2）、FkLed（显示语… |
| 2026-12-15 05:59:58 | [api-version-platform](https://www.nuget.org/packages/api-version-platform) | 1.0.2 | mohammad-wq | Version your API documentation from one Markdown file, publish it to the cloud:… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
