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

## Latest list — 2026-12-05 03:21 UTC

New packages created between 2026-12-05 02:18 UTC and 2026-12-05 03:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T03-21-28-83339Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 02:31:57 | [AESCryptoManager](https://www.nuget.org/packages/AESCryptoManager) | 1.0.0 | Jose Luis Guerra Infante | AES-256-GCM encryption for bytes, text, typed values, streams and files, for mo… |
| 2026-12-05 02:47:00 | [Ltdev.Fluent](https://www.nuget.org/packages/Ltdev.Fluent) | 1.0.0 | Ltdev | A source code generator for fluent APIs |
| 2026-12-05 02:49:38 | [DevEnv.CommandLib.Core](https://www.nuget.org/packages/DevEnv.CommandLib.Core) | 0.1.0 | Dineshbabu Sengottian \| dines… | Platform-independent .NET Standard library for defining, executing, and composi… |
| 2026-12-05 02:55:18 | [Xinghe.Ops.Sdk](https://www.nuget.org/packages/Xinghe.Ops.Sdk) | 0.1.0 | Xinghe | .NET 运维 SDK（面向 Xinghe.Utility 宿主），提供公网零机密 OPS2 双向全加密运维通道（/api/Ops/*）。 |
| 2026-12-05 03:02:01 | [Novolis.Audio.Voice.EdgeTts.Manuscript](https://www.nuget.org/packages/Novolis.Audio.Voice.EdgeTts.Manuscript) | 2027.0.1.111 | Novolis | Edge TTS adapter for the manuscript audiobook synthesizer. |
| 2026-12-05 03:02:33 | [Ppid.Sdk](https://www.nuget.org/packages/Ppid.Sdk) | 0.1.0 | Ppid.Sdk | SDK da API da PPID para back-ends: troca a chave de API por token, repete com s… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
