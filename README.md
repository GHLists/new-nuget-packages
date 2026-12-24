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

## Latest list — 2026-12-24 13:22 UTC

New packages created between 2026-12-24 12:19 UTC and 2026-12-24 13:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T13-22-48-314824Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 12:32:35 | [Msobb.Quillheron](https://www.nuget.org/packages/Msobb.Quillheron) | 1.2.0.7 | MSOBB | MSOBB test package of a security researcher. It has no useful function. Please… |
| 2026-12-24 12:36:43 | [Danom.Async](https://www.nuget.org/packages/Danom.Async) | 3.0.0-beta1 | Pim Brouwers | Async combinators and helpers for Danom. |
| 2026-12-24 12:39:20 | [PascalABCNet.TreeSitter](https://www.nuget.org/packages/PascalABCNet.TreeSitter) | 0.0.1 | PascalABC.NET team | Tree-sitter parser for PascalABC.NET plus .NET bindings (fork of TreeSitter.Dot… |
| 2026-12-24 12:43:35 | [Novolis.Markup.Markdown.Site](https://www.nuget.org/packages/Novolis.Markup.Markdown.Site) | 2027.0.1.94 | Novolis | Markdown site factory that emits GitHub-relative navigation and comparable HTML. |
| 2026-12-24 12:50:45 | [Pixelpanda.BusinessCentral](https://www.nuget.org/packages/Pixelpanda.BusinessCentral) | 2.0.0 | Daniel Rückenbach | Lightweight, strongly-typed client for the Dynamics 365 Business Central OData… |
| 2026-12-24 12:50:46 | [Pixelpanda.BusinessCentral.Testing](https://www.nuget.org/packages/Pixelpanda.BusinessCentral.Testing) | 2.0.0 | Daniel Rückenbach | Test doubles for Pixelpanda.BusinessCentral: script responses, run your code ag… |
| 2026-12-24 12:51:16 | [ManticoreSearch.Net](https://www.nuget.org/packages/ManticoreSearch.Net) | 1.0.0 | gimmick | Minimal, strongly-typed .NET client for Manticore Search HTTP JSON API. |
| 2026-12-24 13:03:46 | [MuCraft](https://www.nuget.org/packages/MuCraft) | 0.1.0 | Nodirbek Abdulaxadov | Reads, draws, converts, changes and signs PDF, Office and many other documents.… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
