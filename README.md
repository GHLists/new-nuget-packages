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

## Latest list — 2026-12-22 02:20 UTC

New packages created between 2026-12-22 01:19 UTC and 2026-12-22 02:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T02-20-26-968985Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 01:20:05 | [TenonAdmin.Mcp](https://www.nuget.org/packages/TenonAdmin.Mcp) | 0.9.0 | huguodong | TenonAdmin 可选 MCP 服务端。按用户授权 AI 客户端，提供只读诊断工具、业务查询扩展与逐调用审计。 |
| 2026-12-22 01:21:39 | [SharpNinja.Uno.RemoteControl.Protocol](https://www.nuget.org/packages/SharpNinja.Uno.RemoteControl.Protocol) | 0.8.1 | Sharp Ninja | Versioned gRPC and bridge protocol contracts for Uno Remote Control. |
| 2026-12-22 01:21:39 | [SharpNinja.Uno.RemoteControl.Runtime](https://www.nuget.org/packages/SharpNinja.Uno.RemoteControl.Runtime) | 0.8.1 | Sharp Ninja | Host-independent Uno Platform remote inspection and control runtime services. |
| 2026-12-22 01:21:40 | [SharpNinja.Uno.RemoteControl.Server](https://www.nuget.org/packages/SharpNinja.Uno.RemoteControl.Server) | 0.8.1 | Sharp Ninja | Embeddable remote inspection and control server for Uno Platform applications. |
| 2026-12-22 01:21:41 | [SharpNinja.Uno.RemoteControl.Client](https://www.nuget.org/packages/SharpNinja.Uno.RemoteControl.Client) | 0.8.1 | Sharp Ninja | Typed gRPC and bridge client for Uno Remote Control. |
| 2026-12-22 01:22:42 | [Supprocom.Secrets.AzureKeyVault](https://www.nuget.org/packages/Supprocom.Secrets.AzureKeyVault) | 0.2.0 | Supprocom | Commercial or AGPL-3.0. Reads the settings of Supprocom.Secrets from Azure Key… |
| 2026-12-22 01:39:00 | [NCode.Secrets.KeyRing](https://www.nuget.org/packages/NCode.Secrets.KeyRing) | 1.10.0 | NCode Group | Keep NCode.Secrets keys in a TPM or a hardware security module through the oper… |
| 2026-12-22 01:55:12 | [Metis.Net](https://www.nuget.org/packages/Metis.Net) | 0.1.0 | Ondrej Svitek | Unofficial .NET bindings for METIS, the serial graph partitioning and fill-redu… |
| 2026-12-22 01:56:35 | [RaptorQ](https://www.nuget.org/packages/RaptorQ) | 0.1.0-preview | Steven Cheatham | RaptorQ (RFC 6330) forward error correction for .NET. Pure C# with no dependenc… |
| 2026-12-22 02:01:56 | [PhoenixLmdb](https://www.nuget.org/packages/PhoenixLmdb) | 0.1.0 | Endpoint Systems | Managed MVCC key-value storage engine: one writer, snapshot readers across thre… |
| 2026-12-22 02:01:58 | [PhoenixLmdb.PhoenixmlDb](https://www.nuget.org/packages/PhoenixLmdb.PhoenixmlDb) | 0.1.0 | Endpoint Systems | PhoenixmlDb IStorageEngine implementation over the managed PhoenixLmdb engine. |
| 2026-12-22 02:01:59 | [PhoenixLmdb.Raft](https://www.nuget.org/packages/PhoenixLmdb.Raft) | 0.1.0 | Endpoint Systems | Durable, managed Raft log and persistent-state store. |
| 2026-12-22 02:04:34 | [Manjalabs.Core.MsSql](https://www.nuget.org/packages/Manjalabs.Core.MsSql) | 1.0.4-pre-release | Manjalabs | Microsoft SQL Server (EF Core) data store for Manjalabs.Core: IRepoClient imple… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
