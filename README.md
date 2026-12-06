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

## Latest list — 2026-12-06 16:20 UTC

New packages created between 2026-12-06 15:20 UTC and 2026-12-06 16:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T16-20-01-711035Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 15:28:28 | [MeshTopologyToolkit.Blend](https://www.nuget.org/packages/MeshTopologyToolkit.Blend) | 0.0.101 | MeshTopologyToolkit contribut… | Reader of Blender (.blend) files for MeshTopologyToolkit. |
| 2026-12-06 15:30:25 | [SQLite3.NativeAssets](https://www.nuget.org/packages/SQLite3.NativeAssets) | 3.54.1 | DexterWoo | Cross-platform native SQLite 3.54.1 binaries (e_sqlite3) for .NET, compatible w… |
| 2026-12-06 15:39:46 | [Redu.Sandbox.Sdk](https://www.nuget.org/packages/Redu.Sandbox.Sdk) | 0.1.1 | REDU CLOUD LTD | A .NET client for the redu.cloud sandbox API: isolated machines started from a… |
| 2026-12-06 15:40:40 | [AdaskoTheBeAsT.YaraX.Client.Grpc](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Client.Grpc) | 1.1.0 | AdaskoTheBeAsT | Typed gRPC client for AdaskoTheBeAsT.YaraX.WebApi with client-streaming scans,… |
| 2026-12-06 15:40:45 | [AdaskoTheBeAsT.YaraX.Interop.Core](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Interop.Core) | 1.1.0 | AdaskoTheBeAsT | Managed .NET native interop wrapper (MIT, without bundled native binaries) for… |
| 2026-12-06 15:40:48 | [AdaskoTheBeAsT.YaraX.Storage.Abstractions](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Storage.Abstractions) | 1.1.0 | AdaskoTheBeAsT | Cloud-agnostic payload store abstractions, server-allowlisted store resolution,… |
| 2026-12-06 15:40:50 | [AdaskoTheBeAsT.YaraX.Storage.Aws](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Storage.Aws) | 1.1.0 | AdaskoTheBeAsT | Amazon S3 payload store, Amazon SQS scan job source, S3 Event Notification adap… |
| 2026-12-06 15:40:51 | [AdaskoTheBeAsT.YaraX.Storage.Azure](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Storage.Azure) | 1.1.0 | AdaskoTheBeAsT | Azure Blob Storage payload store, Service Bus and Storage Queue scan job source… |
| 2026-12-06 15:40:53 | [AdaskoTheBeAsT.YaraX.Storage.FileSystem](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Storage.FileSystem) | 1.1.0 | AdaskoTheBeAsT | Mounted local and network filesystem payload store for AdaskoTheBeAsT.YaraX wit… |
| 2026-12-06 15:40:54 | [AdaskoTheBeAsT.YaraX.Storage.GoogleCloud](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Storage.GoogleCloud) | 1.1.0 | AdaskoTheBeAsT | Google Cloud Storage payload store, Cloud Pub/Sub scan job source, GCS OBJECT_F… |
| 2026-12-06 15:40:56 | [AdaskoTheBeAsT.YaraX.Verdict.Webhook](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Verdict.Webhook) | 1.1.0 | AdaskoTheBeAsT | Optional server-allowlisted HTTPS webhook verdict sink with SSRF IP validation,… |
| 2026-12-06 15:46:34 | [Ruth.JYC.WebShell.Razor](https://www.nuget.org/packages/Ruth.JYC.WebShell.Razor) | 2026.12.6 | ruthlessafei | Ruth 管理端 Web 模板壳：布局、认证、深浅主题、通用页，可被任意 Blazor Server 宿主引用。 |
| 2026-12-06 15:57:14 | [ImgCs.Imaging](https://www.nuget.org/packages/ImgCs.Imaging) | 0.1.0 | SuperLee | ImgCs 的图像处理层：像素布局、重采样、滤镜、几何变换与量化。 |
| 2026-12-06 16:02:42 | [CsvToParquet](https://www.nuget.org/packages/CsvToParquet) | 0.1.0 | MaxRecursion | Converts CSV and JSON to ZSTD-compressed Parquet with native C and Rust engines… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
