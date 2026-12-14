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

## Latest list — 2026-12-14 08:21 UTC

New packages created between 2026-12-14 07:18 UTC and 2026-12-14 08:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T08-21-23-061118Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 07:24:38 | [Audacity01.DevKit](https://www.nuget.org/packages/Audacity01.DevKit) | 1.1.0 | Vaibhav Joshi | One command-line tool for everyday developer chores: format and validate JSON,… |
| 2026-12-14 07:30:33 | [Superboyiii.NeoExpress.Express](https://www.nuget.org/packages/Superboyiii.NeoExpress.Express) | 3.11.3 | The Neo Project | neo-express is a Neo developer blockchain tool |
| 2026-12-14 07:30:37 | [Superboyiii.NeoExpress.Trace](https://www.nuget.org/packages/Superboyiii.NeoExpress.Trace) | 3.11.3 | The Neo Project | neotrace generates debug trace files for existing blocks and/or transactions |
| 2026-12-14 07:30:41 | [Superboyiii.NeoExpress.Debug](https://www.nuget.org/packages/Superboyiii.NeoExpress.Debug) | 3.11.3 | The Neo Project | Source-level (Debug Adapter Protocol) debugger for Neo N3 smart contracts |
| 2026-12-14 07:30:43 | [Superboyiii.NeoExpress.BlockchainToolkit](https://www.nuget.org/packages/Superboyiii.NeoExpress.BlockchainToolkit) | 3.11.3 | The Neo Project | Package Description |
| 2026-12-14 07:30:44 | [Superboyiii.NeoExpress.Assertions](https://www.nuget.org/packages/Superboyiii.NeoExpress.Assertions) | 3.11.3 | The Neo Project | Package Description |
| 2026-12-14 07:30:46 | [Superboyiii.NeoExpress.BuildTasks](https://www.nuget.org/packages/Superboyiii.NeoExpress.BuildTasks) | 3.11.3 | The Neo Project | Package Description |
| 2026-12-14 07:30:47 | [Superboyiii.NeoExpress.Collector](https://www.nuget.org/packages/Superboyiii.NeoExpress.Collector) | 3.11.3 | The Neo Project | Package Description |
| 2026-12-14 07:30:50 | [Superboyiii.NeoExpress.Test.Runner](https://www.nuget.org/packages/Superboyiii.NeoExpress.Test.Runner) | 3.11.3 | The Neo Project | neo-test-runner is a utility for executing contract unit tests in an emulated N… |
| 2026-12-14 07:30:53 | [Superboyiii.NeoExpress.Test.Harness](https://www.nuget.org/packages/Superboyiii.NeoExpress.Test.Harness) | 3.11.3 | The Neo Project | Package Description |
| 2026-12-14 07:30:56 | [Superboyiii.NeoExpress.WorkNet](https://www.nuget.org/packages/Superboyiii.NeoExpress.WorkNet) | 3.11.3 | The Neo Project | Package Description |
| 2026-12-14 07:32:22 | [Shorthand.UmbracoAnalytics](https://www.nuget.org/packages/Shorthand.UmbracoAnalytics) | 19.0.0 | Karl-Johan Sjögren | Cookieless, privacy friendly analytics for Umbraco. Collects visitors, page vie… |
| 2026-12-14 07:34:14 | [Synker.MudMotion](https://www.nuget.org/packages/Synker.MudMotion) | 1.0.1 | Fazzani | Animated Razor components and CSS effects for MudBlazor. Add button feedback, l… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
