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

## Latest list — 2026-12-17 03:19 UTC

New packages created between 2026-12-17 02:19 UTC and 2026-12-17 03:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T03-19-57-055901Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 02:25:09 | [Universal.GenerativeAI.Decisions](https://www.nuget.org/packages/Universal.GenerativeAI.Decisions) | 1.0.0 | Andrew Ong | Portable schema-defined decision tasks, probability distributions, and intercha… |
| 2026-12-17 02:25:20 | [Universal.GenerativeAI.Decisions.Cloudflare](https://www.nuget.org/packages/Universal.GenerativeAI.Decisions.Cloudflare) | 1.0.0 | Andrew Ong | Cloudflare Workers AI decision models through the portable Universal.Generative… |
| 2026-12-17 02:25:31 | [Universal.GenerativeAI.Decisions.Google.Gemini](https://www.nuget.org/packages/Universal.GenerativeAI.Decisions.Google.Gemini) | 1.0.0 | Andrew Ong | Google Gemini decision models through the portable Universal.GenerativeAI.Decis… |
| 2026-12-17 02:25:41 | [Universal.GenerativeAI.Decisions.Inference](https://www.nuget.org/packages/Universal.GenerativeAI.Decisions.Inference) | 1.0.0 | Andrew Ong | Local native inference through the portable Universal.GenerativeAI.Decisions co… |
| 2026-12-17 02:25:53 | [Universal.GenerativeAI.Decisions.Microsoft.Foundry](https://www.nuget.org/packages/Universal.GenerativeAI.Decisions.Microsoft.Foundry) | 1.0.0 | Andrew Ong | Microsoft Foundry decision models through the portable Universal.GenerativeAI.D… |
| 2026-12-17 02:26:03 | [Universal.GenerativeAI.Decisions.OpenAI](https://www.nuget.org/packages/Universal.GenerativeAI.Decisions.OpenAI) | 1.0.0 | Andrew Ong | OpenAI Decisions through the portable Universal.GenerativeAI.Decisions contract. |
| 2026-12-17 02:44:34 | [Immutive.ValueCollections](https://www.nuget.org/packages/Immutive.ValueCollections) | 1.0.1 | Immutive | Immutable collections with explicit structural value equality. |
| 2026-12-17 02:51:45 | [Patterns.Databases.Generators.Entities](https://www.nuget.org/packages/Patterns.Databases.Generators.Entities) | 0.1.2542.5145 | Matthew Hancock | What an [Entity] means to the Patterns source generators, so every generator th… |
| 2026-12-17 02:51:53 | [Patterns.Repositories.Abstractions](https://www.nuget.org/packages/Patterns.Repositories.Abstractions) | 0.1.2542.5148 | Matthew Hancock | The repository contracts: IReadRepository and IWriteRepository, write results a… |
| 2026-12-17 02:52:05 | [Patterns.Databases.Abstractions](https://www.nuget.org/packages/Patterns.Databases.Abstractions) | 0.1.2542.5153 | Matthew Hancock | The store-neutral database contracts every Patterns provider implements and eve… |
| 2026-12-17 02:53:06 | [Patterns.Databases.Sql](https://www.nuget.org/packages/Patterns.Databases.Sql) | 0.1.2542.5179 | Matthew Hancock | The dialect-neutral relational provider for Patterns: entity stores over System… |
| 2026-12-17 02:53:24 | [Patterns.Repositories](https://www.nuget.org/packages/Patterns.Repositories) | 0.1.2542.5191 | Matthew Hancock | The store-independent repository: it reads, applies an input, runs handlers, wo… |
| 2026-12-17 02:54:01 | [Patterns.Databases.Generators](https://www.nuget.org/packages/Patterns.Databases.Generators) | 0.1.2542.5210 | Matthew Hancock | The entity-level Patterns source generator: for each [Entity] record its field… |
| 2026-12-17 02:55:18 | [Patterns.Databases.Postgres](https://www.nuget.org/packages/Patterns.Databases.Postgres) | 0.1.2542.5250 | Matthew Hancock | The PostgreSQL provider for Patterns, over Npgsql. |
| 2026-12-17 02:55:22 | [Patterns.Databases.Cosmos](https://www.nuget.org/packages/Patterns.Databases.Cosmos) | 0.1.2542.5250 | Matthew Hancock | The Azure Cosmos DB provider for Patterns. |
| 2026-12-17 02:55:23 | [Patterns.Databases.InMemory](https://www.nuget.org/packages/Patterns.Databases.InMemory) | 0.1.2542.5253 | Matthew Hancock | An in-memory Patterns database: the reference implementation of the provider co… |
| 2026-12-17 02:55:52 | [Patterns.Repositories.Generators](https://www.nuget.org/packages/Patterns.Repositories.Generators) | 0.1.2542.5266 | Matthew Hancock | The repository-level Patterns source generator and analyzer: for each [Reposito… |
| 2026-12-17 02:56:24 | [AutomationCore.FormulaRule](https://www.nuget.org/packages/AutomationCore.FormulaRule) | 1.0.0 | dbs | Minimal formula rule parser: input x, output y (double) |
| 2026-12-17 03:04:18 | [Universal.TypeSafe.Client](https://www.nuget.org/packages/Universal.TypeSafe.Client) | 1.0.0 | Andrew Ong | Typed client for TypeSafe's System One inference and model discovery APIs. |
| 2026-12-17 03:10:39 | [AwAUI.Generators](https://www.nuget.org/packages/AwAUI.Generators) | 0.2.22 | AwAUI | Roslyn source generators and analyzers for AwAUI C# components (PropsEqual/Adop… |
| 2026-12-17 03:12:29 | [BagusErp.Testing](https://www.nuget.org/packages/BagusErp.Testing) | 0.3.0 | Gravicode Studios | Runs Bagus ERP in a test with a throwaway SQLite database, to test plugins with… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
