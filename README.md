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

## Latest list — 2026-12-07 00:19 UTC

New packages created between 2026-12-06 23:20 UTC and 2026-12-07 00:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T00-19-18-386408Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 23:22:56 | [Sachssoft.Sasogine.Scripting](https://www.nuget.org/packages/Sachssoft.Sasogine.Scripting) | 0.15.0-alpha | Tobias Sachs | Language-independent scripting infrastructure for the Sasogine game engine. |
| 2026-12-06 23:23:18 | [Sachssoft.Sasogine.Templates](https://www.nuget.org/packages/Sachssoft.Sasogine.Templates) | 0.15.0-alpha | Tobias Sachs | Project templates for the Sasogine game engine. |
| 2026-12-06 23:30:04 | [GaWeCodes.Thessera.Analyzers](https://www.nuget.org/packages/GaWeCodes.Thessera.Analyzers) | 1.0.0 | GaWeCodes | Compile-time twin of Thessera's startup and runtime checks: an aggregate withou… |
| 2026-12-06 23:30:04 | [GaWeCodes.Thessera.Application](https://www.nuget.org/packages/GaWeCodes.Thessera.Application) | 1.0.0 | GaWeCodes | The contracts a Thessera application layer talks to: commands, queries and thei… |
| 2026-12-06 23:30:04 | [GaWeCodes.Thessera.Core](https://www.nuget.org/packages/GaWeCodes.Thessera.Core) | 1.0.0 | GaWeCodes | The Thessera composition root and runtime: AddThessera, the CQRS dispatcher, do… |
| 2026-12-06 23:30:04 | [GaWeCodes.Thessera.Domain](https://www.nuget.org/packages/GaWeCodes.Thessera.Domain) | 1.0.0 | GaWeCodes | Tactical DDD building blocks - aggregates, entities, domain events, typed ident… |
| 2026-12-06 23:30:05 | [GaWeCodes.Thessera.Gdpr](https://www.nuget.org/packages/GaWeCodes.Thessera.Gdpr) | 1.0.0 | GaWeCodes | Crypto-shredding for Thessera: fields marked [PersonalData] are encrypted with… |
| 2026-12-06 23:30:05 | [GaWeCodes.Thessera.Messaging.RabbitMq](https://www.nuget.org/packages/GaWeCodes.Thessera.Messaging.RabbitMq) | 1.0.0 | GaWeCodes | Publishes Thessera integration events to RabbitMQ and subscribes to other bound… |
| 2026-12-06 23:30:05 | [GaWeCodes.Thessera.Npgsql](https://www.nuget.org/packages/GaWeCodes.Thessera.Npgsql) | 1.0.0 | GaWeCodes | The PostgreSQL error knowledge both Thessera stores share: transient-fault dete… |
| 2026-12-06 23:30:06 | [GaWeCodes.Thessera.Persistence.EfCore](https://www.nuget.org/packages/GaWeCodes.Thessera.Persistence.EfCore) | 1.0.0 | GaWeCodes | The database-agnostic half of Thessera state-stored persistence: state reconcil… |
| 2026-12-06 23:30:06 | [GaWeCodes.Thessera.Persistence.EfCore.Postgres](https://www.nuget.org/packages/GaWeCodes.Thessera.Persistence.EfCore.Postgres) | 1.0.0 | GaWeCodes | Stores Thessera aggregates as state in PostgreSQL through EF Core, with the dom… |
| 2026-12-06 23:30:07 | [GaWeCodes.Thessera.Persistence.Marten](https://www.nuget.org/packages/GaWeCodes.Thessera.Persistence.Marten) | 1.0.0 | GaWeCodes | Stores Thessera aggregates as an event stream in PostgreSQL through Marten, wit… |
| 2026-12-06 23:30:07 | [GaWeCodes.Thessera.Testing](https://www.nuget.org/packages/GaWeCodes.Thessera.Testing) | 1.0.0 | GaWeCodes | Test helpers for a Thessera domain: aggregate convention checks that move the r… |
| 2026-12-06 23:30:07 | [GaWeCodes.Thessera.Wolverine](https://www.nuget.org/packages/GaWeCodes.Thessera.Wolverine) | 1.0.0 | GaWeCodes | The Wolverine runtime leg of Thessera: durable local queues for domain events a… |
| 2026-12-06 23:35:33 | [Animal.Casino.Tables](https://www.nuget.org/packages/Animal.Casino.Tables) | 1.0.0 | Gary E. Kellstrom, III | Ready-to-play casino tables for MonoGame games, on top of Animal.Casino and its… |
| 2026-12-06 23:35:41 | [Animal.Battles](https://www.nuget.org/packages/Animal.Battles) | 1.0.0 | Gary E. Kellstrom, III | Turn-based creature battles for games: teams of up to three with one out at a t… |
| 2026-12-06 23:53:11 | [CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever) | 1.0.340.1432 | Jeremy Ellis | A 2D and 2.5D game engine for the Rust-to-WebAssembly browser frontend of a Cod… |
| 2026-12-06 23:53:47 | [CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever) | 1.0.340.1432 | Jeremy Ellis | Cards, decks, piles, dice and an animated tabletop for the Rust-to-WebAssembly… |
| 2026-12-06 23:56:02 | [AIGuiders.Platform.LanguageIntelligence.Bundled](https://www.nuget.org/packages/AIGuiders.Platform.LanguageIntelligence.Bundled) | 0.31.1 | AI Guiders | Bundled editor slash commands and catalog projections (GUIDERS-ADR-0025 P1, ADR… |
| 2026-12-06 23:56:03 | [AIGuiders.Platform.LanguageIntelligence.Edit](https://www.nuget.org/packages/AIGuiders.Platform.LanguageIntelligence.Edit) | 0.31.1 | AI Guiders | Editor buffer context and command registry (GUIDERS-ADR-0025 P1, ADR-0043). |
| 2026-12-06 23:56:04 | [AIGuiders.Platform.LanguageIntelligence.Line](https://www.nuget.org/packages/AIGuiders.Platform.LanguageIntelligence.Line) | 0.31.1 | AI Guiders | Line-range parse and text ops (GUIDERS-ADR-0025 P1, ADR-0043). |
| 2026-12-06 23:56:05 | [AIGuiders.Platform.LanguageIntelligence.Markup](https://www.nuget.org/packages/AIGuiders.Platform.LanguageIntelligence.Markup) | 0.31.1 | AI Guiders | Text dialects and insert transforms (GUIDERS-ADR-0025 P1, ADR-0043). |
| 2026-12-07 00:02:02 | [DemaConsulting.LintMark](https://www.nuget.org/packages/DemaConsulting.LintMark) | 0.1.0 | DEMA Consulting | Markdown linting and formatting tool for DEMA Consulting |
| 2026-12-07 00:02:42 | [DemaConsulting.TextLint](https://www.nuget.org/packages/DemaConsulting.TextLint) | 0.1.0 | DEMA Consulting | DEMA Consulting TextLint library for fast linting of code and documentation |
| 2026-12-07 00:02:43 | [DemaConsulting.TextLint.Tool](https://www.nuget.org/packages/DemaConsulting.TextLint.Tool) | 0.1.0 | DEMA Consulting | DEMA Consulting TextLint command-line tool |
| 2026-12-07 00:04:58 | [MyAgents.Aspire](https://www.nuget.org/packages/MyAgents.Aspire) | 1.6.0 | Michspirit99 | .NET Aspire integration for MyAgents Community — wires PostgreSQL durable runs,… |
| 2026-12-07 00:07:28 | [CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever) | 1.0.341.6 | Jeremy Ellis | User-level tests, written in C#, for CodeBrix.WebPlatform web applications: a t… |
| 2026-12-07 00:07:35 | [Wayfinder.Calculations](https://www.nuget.org/packages/Wayfinder.Calculations) | 0.30.0 | Jonny Muir | The Wayfinder calculation language on its own: a total, side-effect-free expres… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
