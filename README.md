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

## Latest list — 2026-12-18 11:22 UTC

New packages created between 2026-12-18 10:19 UTC and 2026-12-18 11:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T11-22-14-355993Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 10:22:47 | [Plan9.Umbraco.EditGuard](https://www.nuget.org/packages/Plan9.Umbraco.EditGuard) | 1.0.0 | Plan 9 | Stops Umbraco editors, and AI assistants working through the Management API or… |
| 2026-12-18 10:42:42 | [VocalStack](https://www.nuget.org/packages/VocalStack) | 2.9.0 | VocalStack | VocalStack speech API SDK for .NET: one client grouped by resource, typed model… |
| 2026-12-18 10:43:16 | [Soryon.LiveChat.Client](https://www.nuget.org/packages/Soryon.LiveChat.Client) | 1.0.0 | Appliman | Widget Blazor et client SignalR M2M pour le chat en direct Soryon (same-origin… |
| 2026-12-18 10:57:43 | [Molde](https://www.nuget.org/packages/Molde) | 0.1.0 | Hadagalberto Junior | Generate and validate JSON Schema from .NET serialization contracts. |
| 2026-12-18 10:57:44 | [Molde.Extensions.AI](https://www.nuget.org/packages/Molde.Extensions.AI) | 0.1.0 | Hadagalberto Junior | Typed structured chat responses and tool schemas for Microsoft.Extensions.AI. |
| 2026-12-18 10:57:45 | [Molde.Generator](https://www.nuget.org/packages/Molde.Generator) | 0.1.0 | Hadagalberto Junior | Generate Molde schemas and AOT-safe streaming readers at compile time. |
| 2026-12-18 10:57:46 | [Molde.Cli](https://www.nuget.org/packages/Molde.Cli) | 0.1.0 | Hadagalberto Junior | Print and lint Molde provider schemas. |
| 2026-12-18 10:58:25 | [Fatia](https://www.nuget.org/packages/Fatia) | 0.1.0 | Fatia contributors | Offset-exact chunking, Portuguese and English lexical retrieval, hybrid fusion… |
| 2026-12-18 10:58:26 | [Fatia.Extensions.AI](https://www.nuget.org/packages/Fatia.Extensions.AI) | 0.1.0 | Fatia contributors | Semantic chunking, cached embeddings and in-memory vector storage for .NET. |
| 2026-12-18 10:58:27 | [Fatia.Vectors](https://www.nuget.org/packages/Fatia.Vectors) | 0.1.0 | Fatia contributors | Exact SIMD and approximate HNSW vector retrieval for .NET. |
| 2026-12-18 10:58:41 | [RepriseHttp](https://www.nuget.org/packages/RepriseHttp) | 0.1.0 | Hadagalberto Junior | Record and replay HTTP exchanges in .NET tests. |
| 2026-12-18 10:58:42 | [RepriseHttp.Cli](https://www.nuget.org/packages/RepriseHttp.Cli) | 0.1.0 | Hadagalberto Junior | Inspect and maintain Reprise cassettes. |
| 2026-12-18 10:58:43 | [RepriseHttp.Extensions.AI](https://www.nuget.org/packages/RepriseHttp.Extensions.AI) | 0.1.0 | Hadagalberto Junior | Record and replay Microsoft.Extensions.AI chat and embedding calls. |
| 2026-12-18 10:58:44 | [RepriseHttp.MSTest](https://www.nuget.org/packages/RepriseHttp.MSTest) | 0.1.0 | Hadagalberto Junior | Test-scoped Reprise cassette fixtures for MSTest. |
| 2026-12-18 10:58:45 | [RepriseHttp.NUnit](https://www.nuget.org/packages/RepriseHttp.NUnit) | 0.1.0 | Hadagalberto Junior | Test-scoped Reprise cassette fixtures for NUnit. |
| 2026-12-18 10:58:46 | [RepriseHttp.Xunit](https://www.nuget.org/packages/RepriseHttp.Xunit) | 0.1.0 | Hadagalberto Junior | Test-scoped Reprise cassette fixtures for xUnit v3. |
| 2026-12-18 10:59:10 | [PC.Stripe.Plugins.PaymentSheet](https://www.nuget.org/packages/PC.Stripe.Plugins.PaymentSheet) | 2.0.0 | Pirate Chicken | Stripe PaymentSheet for .NET MAUI on Android and iOS. |
| 2026-12-18 10:59:11 | [PC.Stripe.Plugins.TapToPay](https://www.nuget.org/packages/PC.Stripe.Plugins.TapToPay) | 2.0.0 | Pirate Chicken | Stripe Terminal Tap to Pay (iPhone and Android) for .NET MAUI. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
