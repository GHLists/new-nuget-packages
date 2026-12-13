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

## Latest list — 2026-12-13 03:22 UTC

New packages created between 2026-12-13 02:18 UTC and 2026-12-13 03:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T03-22-14-511457Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 02:26:43 | [MetaFrm.Maui.Essentials.net11.0](https://www.nuget.org/packages/MetaFrm.Maui.Essentials.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-13 02:37:38 | [MetaFrm.Razor.Alert.Modal.net11.0](https://www.nuget.org/packages/MetaFrm.Razor.Alert.Modal.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-13 02:42:14 | [Gua.GameBuild](https://www.nuget.org/packages/Gua.GameBuild) | 1.5.4 | Gua contributors | Game-owned native integrity verification and automatic prebuilt mode selection… |
| 2026-12-13 02:42:57 | [MetaFrm.Razor.Alert.Toast.net11.0](https://www.nuget.org/packages/MetaFrm.Razor.Alert.Toast.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-13 02:53:08 | [MetaFrm.Razor.Browser.net11.0](https://www.nuget.org/packages/MetaFrm.Razor.Browser.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-13 02:59:07 | [Webority.Fonts](https://www.nuget.org/packages/Webority.Fonts) | 1.4.0 | Webority Technologies | The Webority Sans and Webority Serif font files for .NET, embedded and opened a… |
| 2026-12-13 03:13:31 | [ZeroCSharp.Compression](https://www.nuget.org/packages/ZeroCSharp.Compression) | 0.23.0 | Zero C# contributors | Streaming DEFLATE, gzip, zlib and ZIP archives for zero-mode programs. |
| 2026-12-13 03:15:42 | [Link.AutoUpdater.Server.Api](https://www.nuget.org/packages/Link.AutoUpdater.Server.Api) | 1.1.1-pre | Link | Link.AutoUpdater 的 WebAPI 分发与管理服务（EF Core + 文件型包存储），提供清单/文件下载与管理 CRUD/上传。 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
