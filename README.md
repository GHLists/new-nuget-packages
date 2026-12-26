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

## Latest list — 2026-12-26 22:20 UTC

New packages created between 2026-12-26 21:21 UTC and 2026-12-26 22:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T22-20-49-954911Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 21:25:34 | [Levante.Keyshift](https://www.nuget.org/packages/Levante.Keyshift) | 0.1.0 | Sergey Lapshin | Envelope encryption for .NET with AES-256-GCM. Switch the KMS or rotate the key… |
| 2026-12-26 21:25:34 | [Levante.Keyshift.Abstractions](https://www.nuget.org/packages/Levante.Keyshift.Abstractions) | 0.1.0 | Sergey Lapshin | Contracts for writing your own KMS adapter for Levante.Keyshift, envelope encry… |
| 2026-12-26 21:25:34 | [Levante.Keyshift.Vault](https://www.nuget.org/packages/Levante.Keyshift.Vault) | 0.1.0 | Sergey Lapshin | HashiCorp Vault Transit and OpenBao adapter for Levante.Keyshift, envelope encr… |
| 2026-12-26 21:25:35 | [Levante.Keyshift.Vault.StrictTls](https://www.nuget.org/packages/Levante.Keyshift.Vault.StrictTls) | 0.1.0 | Sergey Lapshin | Experimental. TLS for the Levante.Keyshift.Vault adapter that refuses a connect… |
| 2026-12-26 21:25:35 | [Levante.Keyshift.Testing](https://www.nuget.org/packages/Levante.Keyshift.Testing) | 0.1.0 | Sergey Lapshin | In-memory KMS and contract tests for Levante.Keyshift adapters. For tests only,… |
| 2026-12-26 21:38:17 | [Turkish.HRSolutions.SalaryCalculator](https://www.nuget.org/packages/Turkish.HRSolutions.SalaryCalculator) | 0.1.0 | Deniz İrgin | Turkish payroll calculator: gross to net, net to gross and total cost to gross,… |
| 2026-12-26 21:40:25 | [Cratis.Arc.EntityFrameworkCore.PostgreSql](https://www.nuget.org/packages/Cratis.Arc.EntityFrameworkCore.PostgreSql) | 25.91.0 | Cratis | PostgreSQL for the Entity Framework Core persistence of Cratis Arc. |
| 2026-12-26 21:40:28 | [Cratis.Arc.EntityFrameworkCore.SqlServer](https://www.nuget.org/packages/Cratis.Arc.EntityFrameworkCore.SqlServer) | 25.91.0 | Cratis | SQL Server for the Entity Framework Core persistence of Cratis Arc. |
| 2026-12-26 21:40:31 | [Cratis.Arc.EntityFrameworkCore.Sqlite](https://www.nuget.org/packages/Cratis.Arc.EntityFrameworkCore.Sqlite) | 25.91.0 | Cratis | SQLite for the Entity Framework Core persistence of Cratis Arc. |
| 2026-12-26 21:45:00 | [Diesis.Proving](https://www.nuget.org/packages/Diesis.Proving) | 2.0.0 | Diesis contributors | A test tries some inputs, a proof is about every input. Check Lean 4.36.0 proof… |
| 2026-12-26 21:45:01 | [Diesis.Proving.Lean.4.37.0](https://www.nuget.org/packages/Diesis.Proving.Lean.4.37.0) | 2.0.0 | Diesis contributors | A test tries some inputs, a proof is about every input. Check Lean 4.37.0 proof… |
| 2026-12-26 21:45:03 | [Diesis.Proving.Lean.4.37.1](https://www.nuget.org/packages/Diesis.Proving.Lean.4.37.1) | 2.0.0 | Diesis contributors | A test tries some inputs, a proof is about every input. Check Lean 4.37.1 proof… |
| 2026-12-26 21:45:04 | [Diesis.Proving.Lean.4.38.0-rc1](https://www.nuget.org/packages/Diesis.Proving.Lean.4.38.0-rc1) | 2.0.0 | Diesis contributors | A test tries some inputs, a proof is about every input. Check Lean 4.38.0-rc1 p… |
| 2026-12-26 21:57:53 | [Legate.Abstractions](https://www.nuget.org/packages/Legate.Abstractions) | 0.1.2 | KubeBridge | Contracts for the Legate agent harness: domain types, store, tool, workspace, a… |
| 2026-12-26 21:57:56 | [Legate.AspNetCore](https://www.nuget.org/packages/Legate.AspNetCore) | 0.1.2 | KubeBridge | ASP.NET Core registration and tenant-bound request integration for Legate. |
| 2026-12-26 21:57:57 | [Legate.Cluster.Kubernetes](https://www.nuget.org/packages/Legate.Cluster.Kubernetes) | 0.1.2 | KubeBridge | Kubernetes bootstrap for Legate's clustered runtime: Akka.Management plus Akka.… |
| 2026-12-26 21:57:59 | [Legate.Coordination.Redis](https://www.nuget.org/packages/Legate.Coordination.Redis) | 0.1.2 | KubeBridge | Distributed LLM admission over Redis for Legate: an IDistributedLlmAdmission cl… |
| 2026-12-26 21:58:01 | [Legate.Llm.Anthropic](https://www.nuget.org/packages/Legate.Llm.Anthropic) | 0.1.2 | KubeBridge | Native Anthropic LLM provider for the Legate agent harness: ILlmProvider over t… |
| 2026-12-26 21:58:02 | [Legate.Llm.Google](https://www.nuget.org/packages/Legate.Llm.Google) | 0.1.2 | KubeBridge | Google Gemini LLM provider for the Legate agent harness: ILlmProvider over the… |
| 2026-12-26 21:58:04 | [Legate.Llm.OpenAI](https://www.nuget.org/packages/Legate.Llm.OpenAI) | 0.1.2 | KubeBridge | OpenAI, Anthropic (OpenAI-compatible), Ollama Cloud, and generic OpenAI-compati… |
| 2026-12-26 21:58:05 | [Legate.Mcp](https://www.nuget.org/packages/Legate.Mcp) | 0.1.2 | KubeBridge | MCP server connections for Legate: an IToolSource over the ModelContextProtocol… |
| 2026-12-26 21:58:07 | [Legate.Storage.FileSystem](https://www.nuget.org/packages/Legate.Storage.FileSystem) | 0.1.2 | KubeBridge | File-system implementations of the Legate blob and agent package stores over on… |
| 2026-12-26 21:58:08 | [Legate.Storage.InMemory](https://www.nuget.org/packages/Legate.Storage.InMemory) | 0.1.2 | KubeBridge | In-memory implementations of the Legate store contracts: sessions, events, agen… |
| 2026-12-26 21:58:10 | [Legate.Storage.Migrations](https://www.nuget.org/packages/Legate.Storage.Migrations) | 0.1.2 | KubeBridge | Shared FluentMigrator migrations for the Legate relational stores: one versione… |
| 2026-12-26 21:58:11 | [Legate.Storage.Packages](https://www.nuget.org/packages/Legate.Storage.Packages) | 0.1.2 | KubeBridge | Shared renewing agent-package lease service over the Legate package contracts:… |
| 2026-12-26 21:58:12 | [Legate.Storage.Postgres](https://www.nuget.org/packages/Legate.Storage.Postgres) | 0.1.2 | KubeBridge | PostgreSQL implementations of the Legate store contracts: sessions, events, and… |
| 2026-12-26 21:58:14 | [Legate.Storage.S3](https://www.nuget.org/packages/Legate.Storage.S3) | 0.1.2 | KubeBridge | S3-compatible implementations of the Legate blob and agent package contracts: I… |
| 2026-12-26 21:58:15 | [Legate.Storage.Sqlite](https://www.nuget.org/packages/Legate.Storage.Sqlite) | 0.1.2 | KubeBridge | SQLite implementations of the Legate store contracts: sessions, events, agents,… |
| 2026-12-26 21:58:16 | [Legate.Workspace.Docker](https://www.nuget.org/packages/Legate.Workspace.Docker) | 0.1.2 | KubeBridge | A Legate workspace runtime with one container per session over the docker CLI,… |
| 2026-12-26 21:58:17 | [Legate.Workspace.HostDirectory](https://www.nuget.org/packages/Legate.Workspace.HostDirectory) | 0.1.2 | KubeBridge | A Legate workspace runtime bound to a host directory with symlink-aware path co… |
| 2026-12-26 21:58:19 | [Legate.Workspace.Process](https://www.nuget.org/packages/Legate.Workspace.Process) | 0.1.2 | KubeBridge | A Legate workspace runtime on a per-session scratch directory with host-shell e… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
