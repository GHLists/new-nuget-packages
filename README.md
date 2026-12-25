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

## Latest list — 2026-12-25 19:22 UTC

New packages created between 2026-12-25 18:20 UTC and 2026-12-25 19:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T19-22-05-717379Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 18:23:30 | [lispish-web](https://www.nuget.org/packages/lispish-web) | 0.2.2 | Alex Henderson | Runs Lispish programs that serve HTTP, on ASP.NET Core. |
| 2026-12-25 18:23:31 | [lispish](https://www.nuget.org/packages/lispish) | 0.2.2 | Alex Henderson | Lispish, a Lisp on .NET: a REPL, a script runner and a formatter. |
| 2026-12-25 18:29:51 | [NuvTools.Notification.Chat](https://www.nuget.org/packages/NuvTools.Notification.Chat) | 11.0.0 | Nuv Tools | Abstraction library for chat channels in .NET applications. Defines the contrac… |
| 2026-12-25 18:31:39 | [Sanitizer.Html](https://www.nuget.org/packages/Sanitizer.Html) | 1.1.0 | AlexFlexer | A .NET library for sanitizing HTML and electronic documents by removing scripts… |
| 2026-12-25 18:31:41 | [Sanitizer.Pdf](https://www.nuget.org/packages/Sanitizer.Pdf) | 1.1.0 | AlexFlexer | A .NET library for aggressively sanitizing PDF documents by stripping embedded… |
| 2026-12-25 18:37:03 | [NuvTools.Notification.Chat.WhatsApp.Meta](https://www.nuget.org/packages/NuvTools.Notification.Chat.WhatsApp.Meta) | 11.0.0 | Nuv Tools | WhatsApp implementation for NuvTools.Notification.Chat, through the Meta WhatsA… |
| 2026-12-25 18:44:37 | [MVFC.Aspire.Helpers.Solace](https://www.nuget.org/packages/MVFC.Aspire.Helpers.Solace) | 14.0.0 | Marcus Vinicius de Freitas Co… | Helpers para Solace Event Broker (Standard) em projetos .NET Aspire, com provis… |
| 2026-12-25 18:44:38 | [MVFC.Aspire.Helpers.Vault](https://www.nuget.org/packages/MVFC.Aspire.Helpers.Vault) | 14.0.0 | Marcus Vinicius de Freitas Co… | Helpers para HashiCorp Vault em projetos .NET Aspire, com inicialização automát… |
| 2026-12-25 18:55:11 | [Devart.Data.GoogleSheets](https://www.nuget.org/packages/Devart.Data.GoogleSheets) | 1.0.277 | Devart | dotConnect for Google Sheets is an ADO.NET provider for working with Google She… |
| 2026-12-25 18:55:14 | [Devart.Data.GoogleSheets.EFCore](https://www.nuget.org/packages/Devart.Data.GoogleSheets.EFCore) | 1.0.277.11 | Devart | dotConnect for Google Sheets is an ADO.NET provider for working with Google She… |
| 2026-12-25 18:55:27 | [Devart.Data.HubSpot](https://www.nuget.org/packages/Devart.Data.HubSpot) | 1.0.277 | Devart | dotConnect for HubSpot is an ADO.NET provider for working with HubSpot data thr… |
| 2026-12-25 18:55:30 | [Devart.Data.HubSpot.EFCore](https://www.nuget.org/packages/Devart.Data.HubSpot.EFCore) | 1.0.277.11 | Devart | dotConnect for HubSpot is an ADO.NET provider for working with HubSpot data thr… |
| 2026-12-25 19:01:56 | [Devart.Data.Zendesk](https://www.nuget.org/packages/Devart.Data.Zendesk) | 1.0.277 | Devart | dotConnect for Zendesk is an ADO.NET provider for working with Zendesk data thr… |
| 2026-12-25 19:01:59 | [Devart.Data.Zendesk.EFCore](https://www.nuget.org/packages/Devart.Data.Zendesk.EFCore) | 1.0.277.11 | Devart | dotConnect for Zendesk is an ADO.NET provider for working with Zendesk data thr… |
| 2026-12-25 19:04:18 | [DylansTechStack.Pro.Jobs.EntityFramework](https://www.nuget.org/packages/DylansTechStack.Pro.Jobs.EntityFramework) | 0.76.0 | Dylan Snel | Stores Jobs with Entity Framework Core: the table Jobs with its indexes, the re… |
| 2026-12-25 19:04:20 | [DylansTechStack.Pro.Jobs](https://www.nuget.org/packages/DylansTechStack.Pro.Jobs) | 0.76.0 | Dylan Snel | Background jobs in the database of the application. The save of the change also… |
| 2026-12-25 19:04:40 | [DylansTechStack.Pro.DocumentConversion](https://www.nuget.org/packages/DylansTechStack.Pro.DocumentConversion) | 0.76.0 | Dylan Snel | Converts a Word document to a PDF through IDocumentConverter. The first provide… |
| 2026-12-25 19:11:41 | [Uremot](https://www.nuget.org/packages/Uremot) | 0.1.0 | Uremot | Hire AI agents from your own program, send them work and get answers your code… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
