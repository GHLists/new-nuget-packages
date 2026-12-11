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

## Latest list — 2026-12-11 01:18 UTC

New packages created between 2026-12-11 00:20 UTC and 2026-12-11 01:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T01-18-53-94453Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 00:39:15 | [Dekaf.Mirroring](https://www.nuget.org/packages/Dekaf.Mirroring) | 1.34.0 | Dekaf Contributors | MirrorMaker 2 utilities for the Dekaf Kafka client - translate consumer offsets… |
| 2026-12-11 00:39:28 | [Dekaf.SchemaRegistry.ProtobufNet](https://www.nuget.org/packages/Dekaf.SchemaRegistry.ProtobufNet) | 1.34.0 | Dekaf Contributors | Schema Registry serialization for protobuf-net contract types with the Dekaf Ka… |
| 2026-12-11 00:41:09 | [flcdrg.Aspire.Hosting.Azure.Storage.Commands.StorageExplorer](https://www.nuget.org/packages/flcdrg.Aspire.Hosting.Azure.Storage.Commands.StorageExplorer) | 1.0.4 | David Gardiner | Aspire commands to open Azure Storage resources in Azure Storage Explorer. |
| 2026-12-11 00:53:50 | [OASSO.MessageSender](https://www.nuget.org/packages/OASSO.MessageSender) | 1.0.0 | TobiichiOrigami | 一个轻量级的 .NET Standard 2.0 消息推送客户端，内部使用 Newtonsoft.Json 序列化。 |
| 2026-12-11 00:55:00 | [YScriptEngine.Graph](https://www.nuget.org/packages/YScriptEngine.Graph) | 1.0.0-alpha | Yes | Visual node-graph-to-C# transpilation support for YScriptEngine. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
