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

## Latest list — 2026-12-09 10:22 UTC

New packages created between 2026-12-09 09:21 UTC and 2026-12-09 10:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T10-22-29-129109Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 09:37:37 | [Beehexa.Wp2cf](https://www.nuget.org/packages/Beehexa.Wp2cf) | 0.1.0 | Beehexa Corp | wp2cf (C# edition): migrate a public WordPress site to static HTML on Cloudflar… |
| 2026-12-09 09:39:44 | [Kable.Security](https://www.nuget.org/packages/Kable.Security) | 3.0.2 | Johnny | Standard security guards (path/hash launch guard, single-flight concurrency gua… |
| 2026-12-09 09:44:53 | [Spire.Office.EdgeAI.Linux-x64](https://www.nuget.org/packages/Spire.Office.EdgeAI.Linux-x64) | 11.12.0 | daisyrose | Spire.Office.EdgeAI runtime payload for Linux x64. Managed assemblies plus the… |
| 2026-12-09 09:46:55 | [Supabase.Typegen](https://www.nuget.org/packages/Supabase.Typegen) | 8.17.0 | Supabase | Official Supabase .NET tool that generates typed Supabase.Postgrest models from… |
| 2026-12-09 09:48:05 | [DataAnalysisLibrary.Connectors.InMemory](https://www.nuget.org/packages/DataAnalysisLibrary.Connectors.InMemory) | 1.4.0 | Jacky Su | In-memory connector for DataAnalysisLibrary: query typed rows held by the appli… |
| 2026-12-09 09:48:07 | [DataAnalysisLibrary.Federation](https://www.nuget.org/packages/DataAnalysisLibrary.Federation) | 1.4.0 | Jacky Su | Cross-source (federated) summarize for DataAnalysisLibrary: a many-to-one looku… |
| 2026-12-09 09:51:26 | [Consentify.Umbraco](https://www.nuget.org/packages/Consentify.Umbraco) | 1.0.0 | Consentify | Adds the Consentify cookie consent banner to an Umbraco site. Add your public t… |
| 2026-12-09 09:52:06 | [BasaltBE.Tracy](https://www.nuget.org/packages/BasaltBE.Tracy) | 1.0.1 | BasaltBE | Package Description |
| 2026-12-09 09:52:07 | [BasaltBE.Network](https://www.nuget.org/packages/BasaltBE.Network) | 1.0.1 | BasaltBE | Package Description |
| 2026-12-09 10:13:02 | [Fakturozrout.Client](https://www.nuget.org/packages/Fakturozrout.Client) | 0.40.1 | MedielSoft | .NET klient veřejného API Fakturožroutu: vygenerované metody z veřejného kontra… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
