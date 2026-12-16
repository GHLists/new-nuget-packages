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

## Latest list — 2026-12-16 22:19 UTC

New packages created between 2026-12-16 21:20 UTC and 2026-12-16 22:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T22-19-25-629827Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 21:21:30 | [NSail.Telemetry.Sdk](https://www.nuget.org/packages/NSail.Telemetry.Sdk) | 0.1.2099 | Leonardo Porro,Emmanuel Arias | NSail.Telemetry.Sdk, part of NSail Stack: a .NET modular-monolith framework (me… |
| 2026-12-16 21:28:37 | [Limiter.Core](https://www.nuget.org/packages/Limiter.Core) | 0.1.0 | vinipux28 | Bounded per-key rate limiting and a circuit breaker for .NET 10 with no runtime… |
| 2026-12-16 21:33:23 | [Bookland](https://www.nuget.org/packages/Bookland) | 1.0.0 | Hakan Ensari | Immutable, offline ISBN-10 and ISBN-13 library |
| 2026-12-16 21:34:16 | [BagusErp.Abstractions](https://www.nuget.org/packages/BagusErp.Abstractions) | 0.1.0 | Gravicode Studios | Contracts of Bagus ERP: modules, entities, documents, events and metadata attri… |
| 2026-12-16 21:34:17 | [BagusErp.Ai](https://www.nuget.org/packages/BagusErp.Ai) | 0.1.0 | Gravicode Studios | Assistant, demand forecast and anomaly detection for Bagus ERP. Works with Open… |
| 2026-12-16 21:34:19 | [BagusErp.Caching](https://www.nuget.org/packages/BagusErp.Caching) | 0.1.0 | Gravicode Studios | Optional cache for Bagus ERP: HybridCache or FusionCache, with or without Redis. |
| 2026-12-16 21:34:21 | [BagusErp.Cli](https://www.nuget.org/packages/BagusErp.Cli) | 0.1.0 | Gravicode Studios | Command line tool for Bagus ERP: list and change records, import and export fil… |
| 2026-12-16 21:34:23 | [BagusErp.Client](https://www.nuget.org/packages/BagusErp.Client) | 0.1.0 | Gravicode Studios | .NET client for the Bagus ERP API: records, documents, import/export, reports a… |
| 2026-12-16 21:34:24 | [BagusErp.Composition](https://www.nuget.org/packages/BagusErp.Composition) | 0.1.0 | Gravicode Studios | Puts all Bagus ERP modules together, with reference and demo data. |
| 2026-12-16 21:34:26 | [BagusErp.Crm](https://www.nuget.org/packages/BagusErp.Crm) | 0.1.0 | Gravicode Studios | Crm module of Bagus ERP: leads, projects, timesheets and tickets. |
| 2026-12-16 21:34:28 | [BagusErp.Crm.Contracts](https://www.nuget.org/packages/BagusErp.Crm.Contracts) | 0.1.0 | Gravicode Studios | Contracts other modules use to talk to the Crm module of Bagus ERP. |
| 2026-12-16 21:34:29 | [BagusErp.Data.PostgreSql](https://www.nuget.org/packages/BagusErp.Data.PostgreSql) | 0.1.0 | Gravicode Studios | PostgreSQL provider for Bagus ERP. |
| 2026-12-16 21:34:31 | [BagusErp.Data.SqlServer](https://www.nuget.org/packages/BagusErp.Data.SqlServer) | 0.1.0 | Gravicode Studios | SQL Server provider for Bagus ERP. |
| 2026-12-16 21:34:33 | [BagusErp.Data.Sqlite](https://www.nuget.org/packages/BagusErp.Data.Sqlite) | 0.1.0 | Gravicode Studios | SQLite provider for Bagus ERP. For development and demos. |
| 2026-12-16 21:34:35 | [BagusErp.Finance](https://www.nuget.org/packages/BagusErp.Finance) | 0.1.0 | Gravicode Studios | Finance module of Bagus ERP: general ledger, receivables, payables, tax, assets… |
| 2026-12-16 21:34:37 | [BagusErp.Finance.Contracts](https://www.nuget.org/packages/BagusErp.Finance.Contracts) | 0.1.0 | Gravicode Studios | Contracts other modules use to talk to the Finance module of Bagus ERP. |
| 2026-12-16 21:34:38 | [BagusErp.Hosting](https://www.nuget.org/packages/BagusErp.Hosting) | 0.1.0 | Gravicode Studios | One-line setup of Bagus ERP for ASP.NET Core and worker hosts. |
| 2026-12-16 21:34:40 | [BagusErp.Hr](https://www.nuget.org/packages/BagusErp.Hr) | 0.1.0 | Gravicode Studios | Hr module of Bagus ERP: employees, attendance, leave and payroll. |
| 2026-12-16 21:34:42 | [BagusErp.Hr.Contracts](https://www.nuget.org/packages/BagusErp.Hr.Contracts) | 0.1.0 | Gravicode Studios | Contracts other modules use to talk to the Hr module of Bagus ERP. |
| 2026-12-16 21:34:43 | [BagusErp.Inventory](https://www.nuget.org/packages/BagusErp.Inventory) | 0.1.0 | Gravicode Studios | Inventory module of Bagus ERP: multi-warehouse stock with average and FIFO cost… |
| 2026-12-16 21:34:45 | [BagusErp.Inventory.Contracts](https://www.nuget.org/packages/BagusErp.Inventory.Contracts) | 0.1.0 | Gravicode Studios | Contracts other modules use to talk to the Inventory module of Bagus ERP. |
| 2026-12-16 21:34:47 | [BagusErp.Iot](https://www.nuget.org/packages/BagusErp.Iot) | 0.1.0 | Gravicode Studios | Device telemetry over MQTT and HTTP for Bagus ERP, with alarms that open ticket… |
| 2026-12-16 21:34:48 | [BagusErp.Kernel](https://www.nuget.org/packages/BagusErp.Kernel) | 0.1.0 | Gravicode Studios | Core of Bagus ERP: document lifecycle, metadata-driven forms and API, permissio… |
| 2026-12-16 21:34:50 | [BagusErp.Localization.Indonesia](https://www.nuget.org/packages/BagusErp.Localization.Indonesia) | 0.1.0 | Gravicode Studios | Indonesian tax and payroll for Bagus ERP: PPN, PPh 21, BPJS and e-Faktur XML. |
| 2026-12-16 21:34:52 | [BagusErp.Manufacturing](https://www.nuget.org/packages/BagusErp.Manufacturing) | 0.1.0 | Gravicode Studios | Manufacturing module of Bagus ERP: bills of materials, work orders, MRP and qua… |
| 2026-12-16 21:34:53 | [BagusErp.Manufacturing.Contracts](https://www.nuget.org/packages/BagusErp.Manufacturing.Contracts) | 0.1.0 | Gravicode Studios | Contracts other modules use to talk to the Manufacturing module of Bagus ERP. |
| 2026-12-16 21:34:55 | [BagusErp.Purchasing](https://www.nuget.org/packages/BagusErp.Purchasing) | 0.1.0 | Gravicode Studios | Purchasing module of Bagus ERP: requisitions, orders, receipts and three-way ma… |
| 2026-12-16 21:34:57 | [BagusErp.Purchasing.Contracts](https://www.nuget.org/packages/BagusErp.Purchasing.Contracts) | 0.1.0 | Gravicode Studios | Contracts other modules use to talk to the Purchasing module of Bagus ERP. |
| 2026-12-16 21:34:59 | [BagusErp.Sales](https://www.nuget.org/packages/BagusErp.Sales) | 0.1.0 | Gravicode Studios | Sales module of Bagus ERP: quotations, orders, deliveries, invoices and point o… |
| 2026-12-16 21:35:00 | [BagusErp.Sales.Contracts](https://www.nuget.org/packages/BagusErp.Sales.Contracts) | 0.1.0 | Gravicode Studios | Contracts other modules use to talk to the Sales module of Bagus ERP. |
| 2026-12-16 21:35:02 | [BagusErp.Storage.AzureBlob](https://www.nuget.org/packages/BagusErp.Storage.AzureBlob) | 0.1.0 | Gravicode Studios | Azure Blob file storage for Bagus ERP. |
| 2026-12-16 21:35:04 | [BagusErp.Storage.S3](https://www.nuget.org/packages/BagusErp.Storage.S3) | 0.1.0 | Gravicode Studios | S3-compatible file storage for Bagus ERP. |
| 2026-12-16 21:35:05 | [BagusErp.Templates](https://www.nuget.org/packages/BagusErp.Templates) | 0.1.0 | Gravicode Studios | dotnet new templates for Bagus ERP: API host, plugin, integration and webhook r… |
| 2026-12-16 21:35:07 | [BagusErp.Visual3D](https://www.nuget.org/packages/BagusErp.Visual3D) | 0.1.0 | Gravicode Studios | 3D warehouse data for Bagus ERP. |
| 2026-12-16 21:39:49 | [XRechnung](https://www.nuget.org/packages/XRechnung) | 0.1.1 | usercode | .NET library for reading and writing XRechnung (UBL 2.1) files |
| 2026-12-16 21:44:49 | [Joist.AspNetCore.Idempotency.Redis](https://www.nuget.org/packages/Joist.AspNetCore.Idempotency.Redis) | 1.1.0 | Joist contributors | Redis store for Joist.AspNetCore.Idempotency. Claims each key atomically on the… |
| 2026-12-16 21:44:52 | [Joist.AI.Budgets.Redis](https://www.nuget.org/packages/Joist.AI.Budgets.Redis) | 1.1.0 | Joist contributors | Redis store for Joist.AI.Budgets. Budgets are shared by every app instance and… |
| 2026-12-16 21:50:52 | [Uralstech.UAI.LiteRTLM](https://www.nuget.org/packages/Uralstech.UAI.LiteRTLM) | 3.0.0 | Udayshankar Ravikumar | Bindings for the cross-platform LiteRT-LM C API for .NET apps. |
| 2026-12-16 22:02:59 | [VFDO](https://www.nuget.org/packages/VFDO) | 0.2.1 | alexSSB | Drag and drop or copy virtual files (content supplied on demand by streams) fro… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
