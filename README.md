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

## Latest list — 2026-12-27 07:22 UTC

New packages created between 2026-12-27 06:22 UTC and 2026-12-27 07:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T07-22-57-594973Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 06:37:59 | [ProjectLadder.Apk](https://www.nuget.org/packages/ProjectLadder.Apk) | 1.0.25 | ahhhhhn0Q932 | Project-Ladder Android APK distribution payload (fast CDN delivery). |
| 2026-12-27 06:39:32 | [Sphere10.Framework.Windows.Forms.VisualRenderer](https://www.nuget.org/packages/Sphere10.Framework.Windows.Forms.VisualRenderer) | 3.3.0 | Herman Schoenfeld | Windows Forms hosts for the Sphere10 Framework visual renderer: a WebView2 view… |
| 2026-12-27 06:42:51 | [SwarmPatch](https://www.nuget.org/packages/SwarmPatch) | 0.3.1 | lofnyy | Peer-to-peer updater that you embed in your program: users pass new versions on… |
| 2026-12-27 06:54:55 | [Softly.Automation.Appium](https://www.nuget.org/packages/Softly.Automation.Appium) | 0.7.0 | o0lp | Mobile app testing for the Softly.Automation QA automation testing framework fo… |
| 2026-12-27 06:56:35 | [Synvro.Modulus.AI](https://www.nuget.org/packages/Synvro.Modulus.AI) | 3.7.0 | synvro | Governed access to AI models for Modulus apps: token budgets, audit and guards… |
| 2026-12-27 06:56:50 | [Synvro.Modulus.AI.Assistant](https://www.nuget.org/packages/Synvro.Modulus.AI.Assistant) | 3.7.0 | synvro | An in-app assistant: chat that answers from the app's data with the caller's ow… |
| 2026-12-27 06:57:44 | [Synvro.Modulus.AI.EntityFrameworkCore](https://www.nuget.org/packages/Synvro.Modulus.AI.EntityFrameworkCore) | 3.7.0 | synvro | Keeps AI token usage in a database, so budgets hold across restarts and replica… |
| 2026-12-27 06:57:58 | [Synvro.Modulus.AI.Mcp](https://www.nuget.org/packages/Synvro.Modulus.AI.Mcp) | 3.7.0 | synvro | Serves a Modulus app's read-only AI capabilities to agents over the Model Conte… |
| 2026-12-27 06:58:08 | [StdUnit.AceOne.WorkerApi](https://www.nuget.org/packages/StdUnit.AceOne.WorkerApi) | 0.5.0 | StdUnit | SharpFlare-based Cloudflare Worker API for StdUnit.AceOne |
| 2026-12-27 06:58:10 | [Synvro.Modulus.AI.Rag](https://www.nuget.org/packages/Synvro.Modulus.AI.Rag) | 3.7.0 | synvro | Search by meaning over a Modulus app's records, with every hit authorized as th… |
| 2026-12-27 06:58:14 | [StdUnit.AceOne.DAL.D1](https://www.nuget.org/packages/StdUnit.AceOne.DAL.D1) | 0.5.0 | StdUnit | StdUnit.AceOne DAL implementation for Cloudflare D1 based on SharpFlare |
| 2026-12-27 06:58:15 | [Synvro.Modulus.AI.Rag.PostgreSql](https://www.nuget.org/packages/Synvro.Modulus.AI.Rag.PostgreSql) | 3.7.0 | synvro | Keeps the Modulus AI search index in PostgreSQL with pgvector. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
