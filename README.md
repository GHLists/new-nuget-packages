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

## Latest list — 2026-12-23 07:20 UTC

New packages created between 2026-12-23 06:19 UTC and 2026-12-23 07:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T07-20-21-43636Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-23 06:21:45 | [FonteDeLetra.NomesPersonalizados](https://www.nuget.org/packages/FonteDeLetra.NomesPersonalizados) | 1.0.0 | Fonte de Letra | Gerador em C#/.NET de nomes personalizados e nicks estilizados com fontes Unico… |
| 2026-12-23 06:30:30 | [chengelvin.MyRandomNumberGeneratorMcpServer](https://www.nuget.org/packages/chengelvin.MyRandomNumberGeneratorMcpServer) | 0.1.0-beta | MyLocalMcpServer | An MCP server using the MCP C# SDK. |
| 2026-12-23 06:30:35 | [chengelvin.MyRandomNumberGeneratorMcpServer.linux-arm64](https://www.nuget.org/packages/chengelvin.MyRandomNumberGeneratorMcpServer.linux-arm64) | 0.1.0-beta | MyLocalMcpServer | An MCP server using the MCP C# SDK. |
| 2026-12-23 06:30:38 | [chengelvin.MyRandomNumberGeneratorMcpServer.linux-musl-x64](https://www.nuget.org/packages/chengelvin.MyRandomNumberGeneratorMcpServer.linux-musl-x64) | 0.1.0-beta | MyLocalMcpServer | An MCP server using the MCP C# SDK. |
| 2026-12-23 06:30:42 | [chengelvin.MyRandomNumberGeneratorMcpServer.linux-x64](https://www.nuget.org/packages/chengelvin.MyRandomNumberGeneratorMcpServer.linux-x64) | 0.1.0-beta | MyLocalMcpServer | An MCP server using the MCP C# SDK. |
| 2026-12-23 06:30:44 | [chengelvin.MyRandomNumberGeneratorMcpServer.osx-arm64](https://www.nuget.org/packages/chengelvin.MyRandomNumberGeneratorMcpServer.osx-arm64) | 0.1.0-beta | MyLocalMcpServer | An MCP server using the MCP C# SDK. |
| 2026-12-23 06:30:48 | [chengelvin.MyRandomNumberGeneratorMcpServer.win-arm64](https://www.nuget.org/packages/chengelvin.MyRandomNumberGeneratorMcpServer.win-arm64) | 0.1.0-beta | MyLocalMcpServer | An MCP server using the MCP C# SDK. |
| 2026-12-23 06:30:51 | [chengelvin.MyRandomNumberGeneratorMcpServer.win-x64](https://www.nuget.org/packages/chengelvin.MyRandomNumberGeneratorMcpServer.win-x64) | 0.1.0-beta | MyLocalMcpServer | An MCP server using the MCP C# SDK. |
| 2026-12-23 06:31:26 | [HitsExportEngine](https://www.nuget.org/packages/HitsExportEngine) | 2.7.0 | HitsExportEngine contributors | Export CSV and database records to XLSX, CSV, JSON and tab-delimited text with… |
| 2026-12-23 06:43:53 | [Moutansos.Seaweedfs](https://www.nuget.org/packages/Moutansos.Seaweedfs) | 0.1.0 | moutansos | Manage buckets, users, inline policies, and access keys on an existing SeaweedF… |
| 2026-12-23 06:54:29 | [AdminKit.Quiz](https://www.nuget.org/packages/AdminKit.Quiz) | 1.1.0 | AdminKit contributors | Quizzes for AdminKit: ordered steps (info, single choice, multiple choice, slid… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
