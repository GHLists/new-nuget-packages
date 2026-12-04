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

## Latest list — 2026-12-04 13:19 UTC

New packages created between 2026-12-04 12:20 UTC and 2026-12-04 13:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T13-19-59-935798Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 12:21:20 | [Jxls.Npoi](https://www.nuget.org/packages/Jxls.Npoi) | 3.0.0 | Jxls.Net Contributors | NPOI Excel transformer and template filler for Jxls.Net. |
| 2026-12-04 12:21:24 | [Jxls.Core](https://www.nuget.org/packages/Jxls.Core) | 3.0.0 | Jxls.Net Contributors | Core template engine for Jxls.Net, a C#/.NET port of JXLS 3.x. |
| 2026-12-04 12:24:20 | [WarlockCode.WarToolsAI.Sqlite](https://www.nuget.org/packages/WarlockCode.WarToolsAI.Sqlite) | 0.1.2 | WarlockCode | SQLite-backed KvStore (persistent, TTL, namespaces, optional FTS5) for WarlockC… |
| 2026-12-04 12:38:29 | [MidwayProxy.Client](https://www.nuget.org/packages/MidwayProxy.Client) | 0.1.4 | Florian Gilde | Client, models and expression language for Midway, the developer debugging prox… |
| 2026-12-04 12:38:38 | [Animal.Casino](https://www.nuget.org/packages/Animal.Casino) | 1.0.0 | Gary E. Kellstrom, III | Casino building blocks for MonoGame games, on top of Animal: a fake-chip wallet… |
| 2026-12-04 12:39:38 | [Animal.Casino.Roulette](https://www.nuget.org/packages/Animal.Casino.Roulette) | 1.1.0 | Gary E. Kellstrom, III | Roulette for MonoGame games, on top of Animal.Casino: American and European whe… |
| 2026-12-04 12:40:21 | [Mauve.Cli](https://www.nuget.org/packages/Mauve.Cli) | 1.0.0 | mauve | A typed, NativeAOT-compatible command-line parsing library. |
| 2026-12-04 12:40:25 | [Mauve.Cli.Generators](https://www.nuget.org/packages/Mauve.Cli.Generators) | 1.0.0 | mauve | Build-time source generator for Mauve.Cli command-line applications. |
| 2026-12-04 12:43:27 | [LambdaOrm.DataGateway.Client](https://www.nuget.org/packages/LambdaOrm.DataGateway.Client) | 0.4.0 | lambda-orm | C# client of the λORM Data Gateway: one API over REST, WebSocket and MCP, the t… |
| 2026-12-04 12:44:24 | [DbRelay.MariaDb](https://www.nuget.org/packages/DbRelay.MariaDb) | 0.4.0 | DbRelay contributors | MariaDB storage provider for DbRelay: relay.UseMariaDb(connectionString) regist… |
| 2026-12-04 12:45:46 | [Novolis.Analyzers.ReadabilityComplexity](https://www.nuget.org/packages/Novolis.Analyzers.ReadabilityComplexity) | 2027.0.0.4 | Novolis | Roslyn analyzer that estimates C# method readability complexity from local cogn… |
| 2026-12-04 12:46:43 | [Vip.Pix](https://www.nuget.org/packages/Vip.Pix) | 1.0.1-beta | Leandro Ferreira | Biblioteca responsável pela comunicação, transação e gerenciamento de pagamento… |
| 2026-12-04 12:53:49 | [UmbracoWebsiteOptimizer.Core](https://www.nuget.org/packages/UmbracoWebsiteOptimizer.Core) | 1.0.0 | Mohamed Sakeer Hussain | Umbraco-independent core logic for Umbraco Website Optimizer. Install the Umbra… |
| 2026-12-04 12:54:38 | [UmbracoWebsiteOptimizer](https://www.nuget.org/packages/UmbracoWebsiteOptimizer) | 18.0.0 | Mohamed Sakeer Hussain | Website quality tooling in the Umbraco backoffice: SEO, accessibility, performa… |
| 2026-12-04 12:54:43 | [Itsum.AuditManager](https://www.nuget.org/packages/Itsum.AuditManager) | 1.2026.12.2 | Mustafa Ulus | Shows organization, table and column auditing for several Dataverse / Dynamics… |
| 2026-12-04 12:54:47 | [Itsum.TranslationManager](https://www.nuget.org/packages/Itsum.TranslationManager) | 1.2026.12.2 | Mustafa Ulus | Lists the labels of tables, columns, choices (local and global, status, yes/no)… |
| 2026-12-04 13:06:35 | [RecursiveAI.OneOcr.Models.Cjk](https://www.nuget.org/packages/RecursiveAI.OneOcr.Models.Cjk) | 1.2.0 | Recursive AI, LLC | Recognizer weights for one script family of RecursiveAI.OneOcr. Built with OneO… |
| 2026-12-04 13:07:42 | [RecursiveAI.OneOcr.Models.Hebrew](https://www.nuget.org/packages/RecursiveAI.OneOcr.Models.Hebrew) | 1.2.0 | Recursive AI, LLC | Recognizer weights for one script family of RecursiveAI.OneOcr. Built with OneO… |
| 2026-12-04 13:08:49 | [RecursiveAI.OneOcr.Models.Indic](https://www.nuget.org/packages/RecursiveAI.OneOcr.Models.Indic) | 1.2.0 | Recursive AI, LLC | Recognizer weights for one script family of RecursiveAI.OneOcr. Built with OneO… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
