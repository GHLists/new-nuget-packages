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

## Latest list — 2026-12-30 15:21 UTC

New packages created between 2026-12-30 14:21 UTC and 2026-12-30 15:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T15-21-44-705876Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 14:23:48 | [LiteVerify.Fixtures.Containers](https://www.nuget.org/packages/LiteVerify.Fixtures.Containers) | 0.2.0 | LiteNova Solutions | Reusable Docker and Testcontainers fixture foundation for LiteVerify: cached da… |
| 2026-12-30 14:23:51 | [LiteVerify.Fixtures.SqlServer](https://www.nuget.org/packages/LiteVerify.Fixtures.SqlServer) | 0.2.0 | LiteNova Solutions | SQL Server test fixture and database isolation for LiteVerify: shared container… |
| 2026-12-30 14:23:53 | [LiteVerify.Fixtures.MySql](https://www.nuget.org/packages/LiteVerify.Fixtures.MySql) | 0.2.0 | LiteNova Solutions | MySQL 8.4 test fixture and database isolation for LiteVerify: single shared ser… |
| 2026-12-30 14:23:56 | [LiteVerify.Fixtures.RabbitMq](https://www.nuget.org/packages/LiteVerify.Fixtures.RabbitMq) | 0.2.0 | LiteNova Solutions | Session-shared RabbitMQ fixture for LiteVerify: Auto/External/Container host mo… |
| 2026-12-30 14:23:58 | [LiteVerify.Fixtures.Kafka](https://www.nuget.org/packages/LiteVerify.Fixtures.Kafka) | 0.2.0 | LiteNova Solutions | Kafka-compatible broker test fixture (Redpanda and Confluent Kafka) and per-lea… |
| 2026-12-30 14:24:00 | [LiteVerify.Fixtures.Workspace](https://www.nuget.org/packages/LiteVerify.Fixtures.Workspace) | 0.2.0 | LiteNova Solutions | Isolated temporary directory, pre-baked git repository template, worktree, proc… |
| 2026-12-30 14:24:02 | [LiteVerify.Fixtures.Roslyn](https://www.nuget.org/packages/LiteVerify.Fixtures.Roslyn) | 0.2.0 | LiteNova Solutions | Zero-xUnit Roslyn compilation, diagnostic analyzer, and incremental source gene… |
| 2026-12-30 14:24:04 | [LiteVerify.Snapshots](https://www.nuget.org/packages/LiteVerify.Snapshots) | 0.2.0 | LiteNova Solutions | NativeAOT-compatible golden snapshot verification with line-ending normalizatio… |
| 2026-12-30 14:27:09 | [Pageside.Engine](https://www.nuget.org/packages/Pageside.Engine) | 0.1.0 | staffannyren | Runs JavaScript in .NET, by turning it into .NET methods. There is no native co… |
| 2026-12-30 14:27:09 | [Pageside.Compiler](https://www.nuget.org/packages/Pageside.Compiler) | 0.1.0 | staffannyren | Turns TypeScript, TSX and JSX into ES modules and bundles them, in C# only. |
| 2026-12-30 14:28:34 | [Potel.Exporter.PowerShell](https://www.nuget.org/packages/Potel.Exporter.PowerShell) | 1.0.18 | Chris Hunt | OpenTelemetry exporter that keeps traces, metrics and events in memory as plain… |
| 2026-12-30 14:30:52 | [Crater.Mesh](https://www.nuget.org/packages/Crater.Mesh) | 1.1.1 | Uverse | Fast mesh geometry: Booleans, repair, simplify, remesh, smooth, slice and measu… |
| 2026-12-30 14:40:36 | [SpecWatch](https://www.nuget.org/packages/SpecWatch) | 0.1.0 | gmanucci | Keeps generated API clients in sync with OpenAPI contracts. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
