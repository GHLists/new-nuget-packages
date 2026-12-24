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

## Latest list — 2026-12-24 19:20 UTC

New packages created between 2026-12-24 18:19 UTC and 2026-12-24 19:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T19-20-43-956557Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 18:30:08 | [Farlook.Sdk](https://www.nuget.org/packages/Farlook.Sdk) | 0.2.0 | Farlook | .NET client for Farlook web search, extraction, crawling and monitoring. |
| 2026-12-24 18:33:24 | [RequestProcessing.Core.Messaging](https://www.nuget.org/packages/RequestProcessing.Core.Messaging) | 1.0.0 | RequestProcessing SDK | Provider-independent contracts for durable messages and transactional outboxes. |
| 2026-12-24 18:33:26 | [RequestProcessing.Core.RemoteCapability](https://www.nuget.org/packages/RequestProcessing.Core.RemoteCapability) | 1.0.0 | RequestProcessing SDK | Declare and call versioned remote services across miniapps. |
| 2026-12-24 18:33:28 | [RequestProcessing.Core.Workflow](https://www.nuget.org/packages/RequestProcessing.Core.Workflow) | 1.0.0 | RequestProcessing SDK | Compile JSON and YAML workflow definitions and execute versioned workflows. |
| 2026-12-24 18:33:29 | [RequestProcessing.Core.Workflow.Triggers](https://www.nuget.org/packages/RequestProcessing.Core.Workflow.Triggers) | 1.0.0 | RequestProcessing SDK | Connect durable application messages to workflow triggers. |
| 2026-12-24 18:33:31 | [RequestProcessing.Core.Messaging.Wolverine](https://www.nuget.org/packages/RequestProcessing.Core.Messaging.Wolverine) | 1.0.0 | RequestProcessing SDK | Deliver durable messages with Wolverine using SQL Server and RabbitMQ. |
| 2026-12-24 18:33:33 | [RequestProcessing.Core.Workflow.SqlServer](https://www.nuget.org/packages/RequestProcessing.Core.Workflow.SqlServer) | 1.0.0 | RequestProcessing SDK | Persist workflow definitions and runtime state in SQL Server. |
| 2026-12-24 18:33:35 | [RequestProcessing.Core.Workflow.WorkflowCoreAdapter](https://www.nuget.org/packages/RequestProcessing.Core.Workflow.WorkflowCoreAdapter) | 1.0.0 | RequestProcessing SDK | Run workflow plans with Workflow Core and its SQL Server provider. |
| 2026-12-24 18:33:36 | [RequestProcessing.Core.Workflow.SqlServer.Wolverine](https://www.nuget.org/packages/RequestProcessing.Core.Workflow.SqlServer.Wolverine) | 1.0.0 | RequestProcessing SDK | Coordinate SQL Server workflow commands with a Wolverine outbox. |
| 2026-12-24 18:33:38 | [RequestProcessing.Core.RemoteCapability.Workflow](https://www.nuget.org/packages/RequestProcessing.Core.RemoteCapability.Workflow) | 1.0.0 | RequestProcessing SDK | Connect versioned remote services to workflow operations and triggers. |
| 2026-12-24 18:35:56 | [TooPayZ.ComCore](https://www.nuget.org/packages/TooPayZ.ComCore) | 1.0.4 | TooPayZ | A reusable .NET library for serial port communication, connection management, a… |
| 2026-12-24 18:36:30 | [TooPayZ.ComWinForm](https://www.nuget.org/packages/TooPayZ.ComWinForm) | 1.0.7 | TooPayZ | Windows Forms interface for ComCore serial communication library. |
| 2026-12-24 18:59:01 | [LiveSet.Postgrest](https://www.nuget.org/packages/LiveSet.Postgrest) | 0.1.6 | Slava Knyazev | PostgREST connector for LiveSet: tables read and saved through a PostgREST API,… |
| 2026-12-24 18:59:02 | [LiveSet.Supabase](https://www.nuget.org/packages/LiveSet.Supabase) | 0.1.6 | Slava Knyazev | Supabase connector for LiveSet: snapshots and writes through PostgREST, live ch… |
| 2026-12-24 19:01:00 | [DevEcho.Testing](https://www.nuget.org/packages/DevEcho.Testing) | 0.3.0 | ODickins | Test client for DevEcho, a mock HTTP server with an SMTP inbox. Lets automated… |
| 2026-12-24 19:03:43 | [BasePoint.Core.Testing](https://www.nuget.org/packages/BasePoint.Core.Testing) | 0.0.34 | Elias Silva | Test helpers, with Moq, for applications built on BasePoint.Core |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
