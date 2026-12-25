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

## Latest list — 2026-12-25 07:21 UTC

New packages created between 2026-12-25 06:19 UTC and 2026-12-25 07:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T07-21-01-381091Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 06:19:59 | [UsdWasmSharp](https://www.nuget.org/packages/UsdWasmSharp) | 0.3.1 | UsdWasmSharp contributors | Experimental generated typed C# bindings for OpenUSD 26.11.1 compiled to WebAss… |
| 2026-12-25 06:20:00 | [UsdWasmSharp.Imaging](https://www.nuget.org/packages/UsdWasmSharp.Imaging) | 0.3.1 | UsdWasmSharp contributors | Optional Hydra scene extraction for UsdWasmSharp: meshes, materials, cameras an… |
| 2026-12-25 06:27:11 | [FSharp.Wasm.Sim](https://www.nuget.org/packages/FSharp.Wasm.Sim) | 0.2.0-preview | The fsharp-wasm contributors | Deterministic simulation: a seeded random value, a fixed time step, particles a… |
| 2026-12-25 06:27:11 | [FSharp.Wasm.Persist](https://www.nuget.org/packages/FSharp.Wasm.Persist) | 0.2.0-preview | The fsharp-wasm contributors | Persistent structures for snapshots: a 32-way vector, an int map and a text map… |
| 2026-12-25 06:27:12 | [FSharp.Wasm.Payroll](https://www.nuget.org/packages/FSharp.Wasm.Payroll) | 0.2.0-preview | The fsharp-wasm contributors | Payroll of a month from dated rules: shares with a ceiling, progressive bands,… |
| 2026-12-25 06:27:12 | [FSharp.Wasm.Interop](https://www.nuget.org/packages/FSharp.Wasm.Interop) | 0.2.0-preview | The fsharp-wasm contributors | The host-interop attributes of programs compiled by fsharp-wasm to WebAssembly… |
| 2026-12-25 06:27:13 | [FSharp.Wasm.Markdown](https://www.nuget.org/packages/FSharp.Wasm.Markdown) | 0.2.0-preview | The fsharp-wasm contributors | Markdown (CommonMark subset, tables, task lists) with the source position of ev… |
| 2026-12-25 06:27:14 | [FSharp.Wasm.Store.Files](https://www.nuget.org/packages/FSharp.Wasm.Store.Files) | 0.2.0-preview | The fsharp-wasm contributors | The stores of a .NET host: a directory of files (atomic writes) and an HttpClie… |
| 2026-12-25 06:27:15 | [FSharp.Wasm.Documents](https://www.nuget.org/packages/FSharp.Wasm.Documents) | 0.2.0-preview | The fsharp-wasm contributors | Word (DOCX) and PDF documents as Markdown, with their comments and annotations… |
| 2026-12-25 06:27:15 | [FSharp.Wasm.Review](https://www.nuget.org/packages/FSharp.Wasm.Review) | 0.2.0-preview | The fsharp-wasm contributors | Comments anchored to passages of a text: instructions for a person or a model o… |
| 2026-12-25 06:27:16 | [FSharp.Wasm.Store](https://www.nuget.org/packages/FSharp.Wasm.Store) | 0.2.0-preview | The fsharp-wasm contributors | Document stores: one interface for memory, the browser, files and SurrealDB; a… |
| 2026-12-25 06:27:16 | [FSharp.Wasm.Accounts](https://www.nuget.org/packages/FSharp.Wasm.Accounts) | 0.2.0-preview | The fsharp-wasm contributors | Accounts, roles and end-to-end sealed offline sync: a policy as data, the clien… |
| 2026-12-25 06:37:21 | [Princz.Outbox.Diagnostics.HealthChecks](https://www.nuget.org/packages/Princz.Outbox.Diagnostics.HealthChecks) | 0.2.0 | Tamás Princz | Health checks for Princz.Outbox: a backlog check (degraded only), a broker-outa… |
| 2026-12-25 06:37:25 | [Princz.Outbox.Transport.RabbitMq](https://www.nuget.org/packages/Princz.Outbox.Transport.RabbitMq) | 0.2.0 | Tamás Princz | Direct RabbitMQ publisher for Princz.Outbox, with publisher confirms tracked pe… |
| 2026-12-25 06:38:20 | [Wasmecto](https://www.nuget.org/packages/Wasmecto) | 0.2.0-preview | The fsharp-wasm contributors | A small Expecto-style test framework: suites written once run under .NET and as… |
| 2026-12-25 06:40:26 | [FSharpWasmRuntime](https://www.nuget.org/packages/FSharpWasmRuntime) | 0.2.0-preview | The fsharp-wasm contributors | F# browser runtime for WebAssembly GC: typed DOM, Canvas, Fetch, storage, the E… |
| 2026-12-25 06:40:27 | [FSharpWasmRuntime.Store](https://www.nuget.org/packages/FSharpWasmRuntime.Store) | 0.2.0-preview | The fsharp-wasm contributors | The browser stores of FSharp.Wasm.Store: localStorage, IndexedDB and HTTP (Surr… |
| 2026-12-25 06:40:27 | [FSharpWasmRuntime.Accounts](https://www.nuget.org/packages/FSharpWasmRuntime.Accounts) | 0.2.0-preview | The fsharp-wasm contributors | The browser ports of FSharp.Wasm.Accounts: Web Crypto and fetch. Needs the fsha… |
| 2026-12-25 06:41:32 | [FSharp.Graphics.Plot.Live](https://www.nuget.org/packages/FSharp.Graphics.Plot.Live) | 0.2.0-preview | The fsharp-wasm contributors | Animated charts bound to an incremental data graph: an edit of a column moves t… |
| 2026-12-25 06:41:34 | [FSharp.Graphics.Diagrams](https://www.nuget.org/packages/FSharp.Graphics.Diagrams) | 0.2.0-preview | The fsharp-wasm contributors | Node-link diagrams from the scene graph: a layered layout (cycles broken, cross… |
| 2026-12-25 06:41:35 | [FSharp.Graphics.Plot](https://www.nuget.org/packages/FSharp.Graphics.Plot) | 0.2.0-preview | The fsharp-wasm contributors | Declarative charts on the scene graph: line, area, bar, scatter, bubble, waterf… |
| 2026-12-25 06:41:36 | [FSharp.Graphics.Charts.Live](https://www.nuget.org/packages/FSharp.Graphics.Charts.Live) | 0.2.0-preview | The fsharp-wasm contributors | Charts on an incremental data graph: columns of a document as pyramids, histogr… |
| 2026-12-25 06:46:46 | [FSharp.Gui.Markdown](https://www.nuget.org/packages/FSharp.Gui.Markdown) | 0.2.0-preview | The fsharp-wasm contributors | Markdown in the widget toolkit: a rendered view with source positions (select a… |
| 2026-12-25 06:46:47 | [FSharp.Gui.Charts](https://www.nuget.org/packages/FSharp.Gui.Charts) | 0.2.0-preview | The fsharp-wasm contributors | Charts on a page of the widget toolkit: the colours of a chart from the page's… |
| 2026-12-25 06:46:47 | [FSharp.Gui.Brand](https://www.nuget.org/packages/FSharp.Gui.Brand) | 0.2.0-preview | The fsharp-wasm contributors | The theme of the widgets from the design tokens of the platform (FSharp.Wasm.De… |
| 2026-12-25 06:46:48 | [FSharp.Gui](https://www.nuget.org/packages/FSharp.Gui) | 0.2.0-preview | The fsharp-wasm contributors | The widgets of the platform, drawn by the scene graph: theme, controls, propert… |
| 2026-12-25 06:49:35 | [Sixnet.Database.DaMeng](https://www.nuget.org/packages/Sixnet.Database.DaMeng) | 3.0.0 | DingBin.Li | Provides access to DaMeng databases based on the Sixnet development framework |
| 2026-12-25 06:50:28 | [Sixnet.Database.Kingbase](https://www.nuget.org/packages/Sixnet.Database.Kingbase) | 3.0.0 | DingBin.Li | Provides access to Kingbase databases based on the Sixnet development framework |
| 2026-12-25 06:56:34 | [PJSouzaSoftware.GlobalStorage](https://www.nuget.org/packages/PJSouzaSoftware.GlobalStorage) | 0.0.1 | Pedro Jesus | Unified C# library for cloud storage: Google Drive, OneDrive, Dropbox. CRUD + s… |
| 2026-12-25 06:57:26 | [GenderRecognition](https://www.nuget.org/packages/GenderRecognition) | 1.0.0 | MoonSys LTD | Official .NET client for the GenderRecognition.com API: gender, age, ethnicity… |
| 2026-12-25 07:05:34 | [RuntimeLens.Integrations.Kafka](https://www.nuget.org/packages/RuntimeLens.Integrations.Kafka) | 2.1.0 | Ramazan Erbasaran | Optional Apache Kafka instrumentation for RuntimeLens. Records produced and con… |
| 2026-12-25 07:06:11 | [RuntimeLens.Storage.Oracle](https://www.nuget.org/packages/RuntimeLens.Storage.Oracle) | 2.1.0 | Ramazan Erbasaran | Oracle Database storage for RuntimeLens. Persists traces, logs, metrics, alerts… |
| 2026-12-25 07:06:23 | [RuntimeLens.Storage.PostgreSql](https://www.nuget.org/packages/RuntimeLens.Storage.PostgreSql) | 2.1.0 | Ramazan Erbasaran | PostgreSQL storage for RuntimeLens. Persists traces, logs, metrics, alerts, das… |
| 2026-12-25 07:06:50 | [RuntimeLens.Storage.SqlServer](https://www.nuget.org/packages/RuntimeLens.Storage.SqlServer) | 2.1.0 | Ramazan Erbasaran | SQL Server and Azure SQL storage for RuntimeLens. Persists traces, logs, metric… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
