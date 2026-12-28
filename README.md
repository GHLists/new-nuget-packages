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

## Latest list — 2026-12-28 17:22 UTC

New packages created between 2026-12-28 16:21 UTC and 2026-12-28 17:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T17-22-08-428547Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 16:27:13 | [SafeWebCore.RequestBlocking.Redis](https://www.nuget.org/packages/SafeWebCore.RequestBlocking.Redis) | 1.0.0 | MPCoreDeveloper | Redis IIpBanStore for SafeWebCore.RequestBlocking. Shares bans and auto-ban cou… |
| 2026-12-28 16:27:28 | [CDS.ScriptChat.Avalonia](https://www.nuget.org/packages/CDS.ScriptChat.Avalonia) | 2.0.0 | Jon Shadforth | Avalonia script+chat panel for the CDS.ScriptChat library. Host-agnostic: the s… |
| 2026-12-28 16:29:06 | [Wivaryn.Tools.AppImage.linux-x64](https://www.nuget.org/packages/Wivaryn.Tools.AppImage.linux-x64) | 1.9.1 | Wivaryn | AppImage packaging tools for Wivaryn CLI on linux-x64. |
| 2026-12-28 16:29:34 | [Wivaryn.Tools.AppImage.linux-arm64](https://www.nuget.org/packages/Wivaryn.Tools.AppImage.linux-arm64) | 1.9.1 | Wivaryn | AppImage packaging tools for Wivaryn CLI on linux-arm64. |
| 2026-12-28 16:33:00 | [DoughnutsPublishing.H2DB](https://www.nuget.org/packages/DoughnutsPublishing.H2DB) | 2026.12.28.2 | S. Doug Hunt | Pure .NET client for H2 databases (2.0.202 and later). Speaks H2's own TCP prot… |
| 2026-12-28 16:33:03 | [DoughnutsPublishing.H2DB.Server.Runtime.win-x64](https://www.nuget.org/packages/DoughnutsPublishing.H2DB.Server.Runtime.win-x64) | 2026.12.28.2 | S. Doug Hunt | Trimmed Java 21 runtime (win-x64) for DoughnutsPublishing.H2DB.Server, so appli… |
| 2026-12-28 16:33:06 | [DoughnutsPublishing.H2DB.Server.Runtime.linux-x64](https://www.nuget.org/packages/DoughnutsPublishing.H2DB.Server.Runtime.linux-x64) | 2026.12.28.2 | S. Doug Hunt | Trimmed Java 21 runtime (linux-x64) for DoughnutsPublishing.H2DB.Server, so app… |
| 2026-12-28 16:33:07 | [DoughnutsPublishing.H2DB.Server](https://www.nuget.org/packages/DoughnutsPublishing.H2DB.Server) | 2026.12.28.2 | S. Doug Hunt | Opens local H2 database files from .NET by running the official H2 engine in a… |
| 2026-12-28 16:34:09 | [JaEntityName](https://www.nuget.org/packages/JaEntityName) | 0.7.0 | k14a | 日本の企業名・法人名を照合や名寄せのための比較用キーに正規化するライブラリ |
| 2026-12-28 16:34:10 | [JaEntityName.DictionaryTool](https://www.nuget.org/packages/JaEntityName.DictionaryTool) | 0.7.0 | k14a | JaEntityName のユーザー辞書と別名辞書（JSON）を CSV/TSV から作るコマンド |
| 2026-12-28 16:36:24 | [StarBridger.Contracts](https://www.nuget.org/packages/StarBridger.Contracts) | 1.0.0 | PANIGE,StarBridger contributo… | Shared versioned telemetry models and IPC contracts for StarBridger and its .NE… |
| 2026-12-28 16:36:25 | [StarBridger.SDK](https://www.nuget.org/packages/StarBridger.SDK) | 1.0.0 | PANIGE,StarBridger contributo… | A typed .NET SDK for accessing Star Citizen telemetry through the StarBridger H… |
| 2026-12-28 16:39:14 | [LexiSharp.StaticEmbeddings](https://www.nuget.org/packages/LexiSharp.StaticEmbeddings) | 1.7.0 | manu | Model2Vec static embeddings for LexiSharp in pure managed code: BCL tokenizers… |
| 2026-12-28 16:39:14 | [LexiSharp.VectorData](https://www.nuget.org/packages/LexiSharp.VectorData) | 1.7.0 | manu | Microsoft.Extensions.VectorData adapter for LexiSharp: VectorStore and VectorSt… |
| 2026-12-28 16:47:08 | [Pxoqxo.ConsolePlus](https://www.nuget.org/packages/Pxoqxo.ConsolePlus) | 1.0.0 | pxoqxo | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
