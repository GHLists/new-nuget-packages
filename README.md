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

## Latest list — 2026-12-16 19:19 UTC

New packages created between 2026-12-16 18:21 UTC and 2026-12-16 19:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T19-19-52-045865Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 18:23:04 | [RemiCrawford.GameTools](https://www.nuget.org/packages/RemiCrawford.GameTools) | 1.0.0 | RemiCrawford | Game utilities for instructional use. |
| 2026-12-16 18:23:32 | [Toolbox.Rendering](https://www.nuget.org/packages/Toolbox.Rendering) | 1.0.0 | Switch Toolbox 2 | Rendering backend used for Switch Toolbox 2 and Layout Studio. |
| 2026-12-16 18:23:40 | [Toolbox.Rendering.Veldrid](https://www.nuget.org/packages/Toolbox.Rendering.Veldrid) | 1.0.0 | Switch Toolbox 2 | Veldrid backend for Toolbox.Rendering, used for Switch Toolbox 2 and Layout Stu… |
| 2026-12-16 18:23:58 | [CommonSSL](https://www.nuget.org/packages/CommonSSL) | 0.0.3 | QudsLab | CommonSSL (Common Standard Security Library): standard post-quantum TLS 1.3 and… |
| 2026-12-16 18:23:58 | [TinySSL](https://www.nuget.org/packages/TinySSL) | 0.0.3 | QudsLab | TinySSL (Tiny Super Secure Layer): small post-quantum TLS 1.3 and crypto librar… |
| 2026-12-16 18:27:38 | [PaymentProviders.Api.Wise](https://www.nuget.org/packages/PaymentProviders.Api.Wise) | 1.0.0 | Roman Lytvyn | .NET client for the Wise Platform API |
| 2026-12-16 18:41:27 | [WarHub.ArmouryModel.Source.Yaml](https://www.nuget.org/packages/WarHub.ArmouryModel.Source.Yaml) | 0.15.0 | Amadeusz Sadowski | YAML reading for BattleScribe-schema wargame data (WarHub ArmouryModel). |
| 2026-12-16 18:44:29 | [Masasamjant.Framework.Plugins.Abstractions](https://www.nuget.org/packages/Masasamjant.Framework.Plugins.Abstractions) | 1.0.0 | Masasamjant.Framework.Plugins… | Provides plugin abstractions and interfaces. |
| 2026-12-16 18:47:05 | [Masasamjant.Framework.Plugins.Core](https://www.nuget.org/packages/Masasamjant.Framework.Plugins.Core) | 1.0.0 | Masasamjant.Framework.Plugins… | Provides plugin core implementations. |
| 2026-12-16 18:48:40 | [Masasamjant.Framework.Plugins.Runtime](https://www.nuget.org/packages/Masasamjant.Framework.Plugins.Runtime) | 1.0.0 | Masasamjant.Framework.Plugins… | Provides plugin runtime implementations. |
| 2026-12-16 18:51:53 | [NoahTristanBalili.GameTools](https://www.nuget.org/packages/NoahTristanBalili.GameTools) | 1.0.0 | NoahTristanBalili | Game utilities for instructional use. |
| 2026-12-16 19:05:29 | [Fizzy.GameTools](https://www.nuget.org/packages/Fizzy.GameTools) | 1.0.0 | Fizzy | Game ultilities for instructional use. |
| 2026-12-16 19:07:47 | [Elastic.Ingest.ElasticAgent](https://www.nuget.org/packages/Elastic.Ingest.ElasticAgent) | 1.2.0 | Elastic and contributors | A buffered channel that sends events to the HTTP endpoint input of Elastic Agen… |
| 2026-12-16 19:07:49 | [Elastic.Channels.DiskSpooling](https://www.nuget.org/packages/Elastic.Channels.DiskSpooling) | 1.2.0 | Elastic and contributors | A durable disk spool for Elastic.Channels: batches are written to disk before t… |
| 2026-12-16 19:13:57 | [Microsoft.iOS.Runtime.iossimulator-arm64.net10.0_27.3](https://www.nuget.org/packages/Microsoft.iOS.Runtime.iossimulator-arm64.net10.0_27.3) | 27.3.10074 | Microsoft | Microsoft iOS runtime pack for iossimulator-arm64. Please do not reference dire… |
| 2026-12-16 19:13:59 | [Microsoft.iOS.Runtime.iossimulator-arm64.net10.0_27.3.Msi.arm64](https://www.nuget.org/packages/Microsoft.iOS.Runtime.iossimulator-arm64.net10.0_27.3.Msi.arm64) | 27.3.10074 | Microsoft | Microsoft iOS runtime pack for iossimulator-arm64. Please do not reference dire… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
