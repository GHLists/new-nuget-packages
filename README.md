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

## Latest list — 2026-11-29 20:21 UTC

New packages created between 2026-11-29 19:21 UTC and 2026-11-29 20:21 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T20-21-00-21945Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 19:22:50 | [SpCraft.Blazor.Common.Layout.Footer](https://www.nuget.org/packages/SpCraft.Blazor.Common.Layout.Footer) | 2.0.50 | SpCraft.Blazor.Common.Layout.… | Package Description |
| 2026-11-29 19:31:38 | [OzFw.Modular.RabbitMq](https://www.nuget.org/packages/OzFw.Modular.RabbitMq) | 1.0.0 | aozan88 | RabbitMQ transport for OzFw.Modular: outbox dispatcher with publisher confirms… |
| 2026-11-29 19:31:42 | [OzFw.Modular.Abstractions](https://www.nuget.org/packages/OzFw.Modular.Abstractions) | 1.0.0 | aozan88 | Dependency-free building blocks for OzFw modules and their Contracts: entities… |
| 2026-11-29 19:31:48 | [OzFw.Modular](https://www.nuget.org/packages/OzFw.Modular) | 1.0.0 | aozan88 | Modular core for ASP.NET Core: module contract and topology validation, per-mod… |
| 2026-11-29 19:31:53 | [OzFw.Modular.Testing](https://www.nuget.org/packages/OzFw.Modular.Testing) | 1.0.0 | aozan88 | Architecture rules for OzFw modules: detects references to another module inter… |
| 2026-11-29 19:32:12 | [OzFw.Tool](https://www.nuget.org/packages/OzFw.Tool) | 1.0.0 | aozan88 | ozfw: model-driven generator for OzFw.Modular backends. Generates modules (REST… |
| 2026-11-29 19:40:07 | [Sunmeat.Morph](https://www.nuget.org/packages/Sunmeat.Morph) | 1.0.0 | Олександр Загоруйко | Change the shape. Keep the essence. Convention-based object mapping, conversion… |
| 2026-11-29 19:45:24 | [Ruvio.Extensions.FusionCache](https://www.nuget.org/packages/Ruvio.Extensions.FusionCache) | 0.2.0 | Salih Cantekin | FusionCache backplane for Ruvio: tells every app node to drop its in-memory cop… |
| 2026-11-29 19:49:30 | [Oxidized.CodeFixes](https://www.nuget.org/packages/Oxidized.CodeFixes) | 1.1.1 | Brad Westness | Roslyn IDE code fix providers for Oxidized diagnostics (OX0001 explicit discard… |
| 2026-11-29 19:57:32 | [BlazorHMR.WebAssembly](https://www.nuget.org/packages/BlazorHMR.WebAssembly) | 0.1.20 | Marco van den Oever | Hot reload for Blazor WebAssembly apps that applies (almost) any change while t… |
| 2026-11-29 20:00:07 | [KIYT](https://www.nuget.org/packages/KIYT) | 1.0.0 | KIYT Labs | Official KIYT Brain API client |
| 2026-11-29 20:02:12 | [Ohirok.HookFailure.ReqnrollPlugin](https://www.nuget.org/packages/Ohirok.HookFailure.ReqnrollPlugin) | 0.0.3 | Oles Menzer (Oleksandr Menzer… | Reqnroll plugin that decides what happens when a cleanup hook ([AfterScenario],… |
| 2026-11-29 20:02:14 | [Ohirok.OpenTelemetry.ReqnrollPlugin](https://www.nuget.org/packages/Ohirok.OpenTelemetry.ReqnrollPlugin) | 0.0.3 | Oles Menzer (Oleksandr Menzer… | Reqnroll plugin that traces test runs with OpenTelemetry: a span for the run, e… |
| 2026-11-29 20:06:54 | [Oxidized.Pedantic](https://www.nuget.org/packages/Oxidized.Pedantic) | 1.1.1 | Brad Westness | Clippy-style pedantic Roslyn analyzers for .NET (OX0400 exhaustive enums, OX040… |
| 2026-11-29 20:08:32 | [Jeninnet.Localization](https://www.nuget.org/packages/Jeninnet.Localization) | 1.0.0 | Tarek Najem | The Jeninnet.Localization discoverability package: the canonical localization p… |
| 2026-11-29 20:08:33 | [Jeninnet.Localization.Abstractions](https://www.nuget.org/packages/Jeninnet.Localization.Abstractions) | 1.0.0 | Tarek Najem | Contracts for the Jeninnet.Localization pipeline: message providers, localizers… |
| 2026-11-29 20:08:33 | [Jeninnet.Localization.Analyzers.Localizability](https://www.nuget.org/packages/Jeninnet.Localization.Analyzers.Localizability) | 1.0.0 | Tarek Najem | Roslyn analyzer for Jeninnet.Localization: flags hardcoded user-facing strings… |
| 2026-11-29 20:08:33 | [Jeninnet.Localization.Core](https://www.nuget.org/packages/Jeninnet.Localization.Core) | 1.0.0 | Tarek Najem | The Jeninnet.Localization runtime pipeline: localizer, default and ICU formatte… |
| 2026-11-29 20:08:34 | [Oxidized.Tool](https://www.nuget.org/packages/Oxidized.Tool) | 1.1.0 | Brad Westness | The `dotnet oxidized` CLI tool: expand [DiscriminatedUnion] generated code, vis… |
| 2026-11-29 20:08:34 | [Jeninnet.Localization.Generators.Keys](https://www.nuget.org/packages/Jeninnet.Localization.Generators.Keys) | 1.0.0 | Tarek Najem | Roslyn source generator for Jeninnet.Localization: strongly typed key constants… |
| 2026-11-29 20:08:34 | [Jeninnet.Localization.Integrations.Avalonia](https://www.nuget.org/packages/Jeninnet.Localization.Integrations.Avalonia) | 1.0.0 | Tarek Najem | Avalonia host integration for Jeninnet.Localization: culture service, file pers… |
| 2026-11-29 20:08:35 | [Jeninnet.Localization.Integrations.Blazor](https://www.nuget.org/packages/Jeninnet.Localization.Integrations.Blazor) | 1.0.0 | Tarek Najem | Blazor host integration for Jeninnet.Localization: circuit and WASM culture man… |
| 2026-11-29 20:08:35 | [Jeninnet.Localization.Integrations.DataAnnotations](https://www.nuget.org/packages/Jeninnet.Localization.Integrations.DataAnnotations) | 1.0.0 | Tarek Najem | Localized DataAnnotations for Jeninnet.Localization: validation attributes reso… |
| 2026-11-29 20:08:35 | [Jeninnet.Localization.Integrations.Diagnostics](https://www.nuget.org/packages/Jeninnet.Localization.Integrations.Diagnostics) | 1.0.0 | Tarek Najem | Diagnostics integration for Jeninnet.Localization: provider and store health ch… |
| 2026-11-29 20:08:36 | [Jeninnet.Localization.Integrations.JavaScript](https://www.nuget.org/packages/Jeninnet.Localization.Integrations.JavaScript) | 1.0.0 | Tarek Najem | JavaScript resource delivery for Jeninnet.Localization: versioned endpoint and… |
| 2026-11-29 20:08:36 | [Jeninnet.Localization.Integrations.Maui](https://www.nuget.org/packages/Jeninnet.Localization.Integrations.Maui) | 1.0.0 | Tarek Najem | MAUI host integration for Jeninnet.Localization: culture service with preferenc… |
| 2026-11-29 20:08:36 | [Jeninnet.Localization.Integrations.Mvc.Validation](https://www.nuget.org/packages/Jeninnet.Localization.Integrations.Mvc.Validation) | 1.0.0 | Tarek Najem | MVC validation integration for Jeninnet.Localization: metadata, HTML-safe local… |
| 2026-11-29 20:08:37 | [Jeninnet.Localization.Integrations.RequestLocalization](https://www.nuget.org/packages/Jeninnet.Localization.Integrations.RequestLocalization) | 1.0.0 | Tarek Najem | Request-localization bridge for Jeninnet.Localization: builds request culture o… |
| 2026-11-29 20:08:37 | [Jeninnet.Localization.Integrations.WinUI](https://www.nuget.org/packages/Jeninnet.Localization.Integrations.WinUI) | 1.0.0 | Tarek Najem | WinUI 3 host integration for Jeninnet.Localization: culture service with applic… |
| 2026-11-29 20:08:37 | [Jeninnet.Localization.Interchange.Abstractions](https://www.nuget.org/packages/Jeninnet.Localization.Interchange.Abstractions) | 1.0.0 | Tarek Najem | Shared contracts for the Jeninnet.Localization catalog interchange family. |
| 2026-11-29 20:08:38 | [Jeninnet.Localization.Interchange.Csv](https://www.nuget.org/packages/Jeninnet.Localization.Interchange.Csv) | 1.0.0 | Tarek Najem | CSV catalog interchange for Jeninnet.Localization: RFC 4180 export and validate… |
| 2026-11-29 20:08:38 | [Jeninnet.Localization.Interchange.Po](https://www.nuget.org/packages/Jeninnet.Localization.Interchange.Po) | 1.0.0 | Tarek Najem | PO catalog interchange for Jeninnet.Localization: gettext export and import for… |
| 2026-11-29 20:08:38 | [Jeninnet.Localization.Interchange.ResX](https://www.nuget.org/packages/Jeninnet.Localization.Interchange.ResX) | 1.0.0 | Tarek Najem | ResX catalog interchange for Jeninnet.Localization: canonical ResX 2.0 export a… |
| 2026-11-29 20:08:39 | [Jeninnet.Localization.Interchange.Xliff](https://www.nuget.org/packages/Jeninnet.Localization.Interchange.Xliff) | 1.0.0 | Tarek Najem | XLIFF 2.0 catalog interchange for Jeninnet.Localization: vendor export and impo… |
| 2026-11-29 20:08:39 | [Jeninnet.Localization.Providers.Caching](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Caching) | 1.0.0 | Tarek Najem | Message-provider cache decorators for Jeninnet.Localization: in-memory and dist… |
| 2026-11-29 20:08:39 | [Jeninnet.Localization.Providers.Composite](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Composite) | 1.0.0 | Tarek Najem | Ordered composite message provider for Jeninnet.Localization: first-exact-wins… |
| 2026-11-29 20:08:40 | [Jeninnet.Localization.Providers.Database.Abstractions](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Database.Abstractions) | 1.0.0 | Tarek Najem | Shared base types for the Jeninnet.Localization ADO.NET database message provid… |
| 2026-11-29 20:08:40 | [Jeninnet.Localization.Providers.Database.EntityFrameworkCore](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Database.EntityFrameworkCore) | 1.0.0 | Tarek Najem | EF Core resource-set store for Jeninnet.Localization: administered sets with au… |
| 2026-11-29 20:08:40 | [Jeninnet.Localization.Providers.Database.MySql](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Database.MySql) | 1.0.0 | Tarek Najem | MySQL message provider for Jeninnet.Localization: reads the LocalizationMessage… |
| 2026-11-29 20:08:41 | [Jeninnet.Localization.Providers.Database.PostgreSQL](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Database.PostgreSQL) | 1.0.0 | Tarek Najem | PostgreSQL message provider for Jeninnet.Localization: reads the LocalizationMe… |
| 2026-11-29 20:08:41 | [Jeninnet.Localization.Providers.Database.SQLite](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Database.SQLite) | 1.0.0 | Tarek Najem | SQLite message provider for Jeninnet.Localization: reads the LocalizationMessag… |
| 2026-11-29 20:08:41 | [Jeninnet.Localization.Providers.Database.SqlServer](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Database.SqlServer) | 1.0.0 | Tarek Najem | SQL Server message provider for Jeninnet.Localization: reads the LocalizationMe… |
| 2026-11-29 20:08:42 | [Jeninnet.Localization.Providers.Ini](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Ini) | 1.0.0 | Tarek Najem | INI file message provider for Jeninnet.Localization: flat key=value catalogs wi… |
| 2026-11-29 20:08:42 | [Jeninnet.Localization.Providers.Json](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Json) | 1.0.0 | Tarek Najem | JSON file message provider for Jeninnet.Localization: flat JSON catalogs with o… |
| 2026-11-29 20:08:42 | [Jeninnet.Localization.Providers.Memory](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Memory) | 1.0.0 | Tarek Najem | In-memory message provider for Jeninnet.Localization: one immutable dictionary… |
| 2026-11-29 20:08:43 | [Jeninnet.Localization.Providers.Po](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Po) | 1.0.0 | Tarek Najem | Gettext PO/MO message provider for Jeninnet.Localization: contexts and plural t… |
| 2026-11-29 20:08:43 | [Jeninnet.Localization.Providers.Pseudo](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Pseudo) | 1.0.0 | Tarek Najem | Pseudo-localization provider for Jeninnet.Localization: synthetic culture for o… |
| 2026-11-29 20:08:43 | [Jeninnet.Localization.Providers.ResX](https://www.nuget.org/packages/Jeninnet.Localization.Providers.ResX) | 1.0.0 | Tarek Najem | ResX message provider for Jeninnet.Localization: embedded .resx resources via R… |
| 2026-11-29 20:08:44 | [Jeninnet.Localization.Providers.Satellite](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Satellite) | 1.0.0 | Tarek Najem | Satellite message provider for Jeninnet.Localization: compiled neutral resource… |
| 2026-11-29 20:08:44 | [Jeninnet.Localization.Providers.Toml](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Toml) | 1.0.0 | Tarek Najem | TOML file message provider for Jeninnet.Localization: flat string-only catalogs… |
| 2026-11-29 20:08:44 | [Jeninnet.Localization.Providers.Xml](https://www.nuget.org/packages/Jeninnet.Localization.Providers.Xml) | 1.0.0 | Tarek Najem | XML file message provider for Jeninnet.Localization: flat XML catalogs with opt… |
| 2026-11-29 20:08:45 | [Jeninnet.Localization.Storage](https://www.nuget.org/packages/Jeninnet.Localization.Storage) | 1.0.0 | Tarek Najem | Canonical message data models shared by Jeninnet.Localization file providers an… |
| 2026-11-29 20:08:45 | [Jeninnet.Localization.Tools.Keys](https://www.nuget.org/packages/Jeninnet.Localization.Tools.Keys) | 1.0.0 | Tarek Najem | Catalog parity CLI for Jeninnet.Localization: key extraction and missing/unused… |
| 2026-11-29 20:08:46 | [Jeninnet.Localization.Translation.Azure](https://www.nuget.org/packages/Jeninnet.Localization.Translation.Azure) | 1.0.0 | Tarek Najem | Azure Translator provider for Jeninnet.Localization: cached, batched, resilient… |
| 2026-11-29 20:08:46 | [Jeninnet.Localization.Translation.DeepL](https://www.nuget.org/packages/Jeninnet.Localization.Translation.DeepL) | 1.0.0 | Tarek Najem | DeepL machine translation provider for Jeninnet.Localization: cached, batched,… |
| 2026-11-29 20:08:46 | [Jeninnet.Localization.Translation.Google](https://www.nuget.org/packages/Jeninnet.Localization.Translation.Google) | 1.0.0 | Tarek Najem | Google Translate provider for Jeninnet.Localization: minimal single-key machine… |
| 2026-11-29 20:08:47 | [Jeninnet.Localization.Translation.Tms](https://www.nuget.org/packages/Jeninnet.Localization.Translation.Tms) | 1.0.0 | Tarek Najem | Vendor-neutral translation management system (TMS) connector contract for Jenin… |
| 2026-11-29 20:08:47 | [Jeninnet.Localization.Translation.Tms.Crowdin](https://www.nuget.org/packages/Jeninnet.Localization.Translation.Tms.Crowdin) | 1.0.0 | Tarek Najem | Crowdin TMS connector for Jeninnet.Localization: pull translated snapshots and… |
| 2026-11-29 20:08:47 | [Jeninnet.Localization.Translation.Tms.Weblate](https://www.nuget.org/packages/Jeninnet.Localization.Translation.Tms.Weblate) | 1.0.0 | Tarek Najem | Weblate TMS connector for Jeninnet.Localization: pull translated snapshots and… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
