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

## Latest list — 2026-12-05 20:20 UTC

New packages created between 2026-12-05 19:20 UTC and 2026-12-05 20:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T20-20-47-765506Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 19:22:03 | [Pinga](https://www.nuget.org/packages/Pinga) | 0.0.0 | Pinga | SDK oficial do Pinga — API de email transacional (pinga.api.br). Em desenvolvim… |
| 2026-12-05 19:24:54 | [VeloxDev.Extensions.Agent](https://www.nuget.org/packages/VeloxDev.Extensions.Agent) | 14.0.0 | Axvser | MAF-based Workflow Agent extensions for VeloxDev: 60+ function-calling tools, M… |
| 2026-12-05 19:24:55 | [VeloxDev.Extensions.DependencyInjection](https://www.nuget.org/packages/VeloxDev.Extensions.DependencyInjection) | 14.0.0 | Axvser | Microsoft.Extensions.DependencyInjection integration for VeloxDev workflow grap… |
| 2026-12-05 19:24:58 | [VeloxDev.Extensions.Execution](https://www.nuget.org/packages/VeloxDev.Extensions.Execution) | 14.0.0 | Axvser | Execution and persistence extensions for VeloxDev.Core: file checkpoints, idemp… |
| 2026-12-05 19:25:00 | [VeloxDev.Extensions.Telemetry](https://www.nuget.org/packages/VeloxDev.Extensions.Telemetry) | 14.0.0 | Axvser | OpenTelemetry export, tracing and health snapshots for VeloxDev compiled workfl… |
| 2026-12-05 19:28:36 | [Brainfucknow.DotnetMetrics](https://www.nuget.org/packages/Brainfucknow.DotnetMetrics) | 0.1.0 | DotnetMetrics | Code metrics for C#, F# and Visual Basic: complexity, Halstead, maintainability… |
| 2026-12-05 19:30:02 | [WizardControls.WinForms](https://www.nuget.org/packages/WizardControls.WinForms) | 1.1.0 | Dwain Snickles | Dark-themed Windows Forms control pack: the L-shaped ImageBox surface with lett… |
| 2026-12-05 19:53:09 | [Okisioli.Teacups.Connect.GitHub](https://www.nuget.org/packages/Okisioli.Teacups.Connect.GitHub) | 0.1.0 | Okisioli.Teacups.Connect.GitH… | GitHub account connections via OAuth and the GitHub CLI for .NET applications. |
| 2026-12-05 19:53:12 | [Okisioli.Teacups.Connect.Spotify](https://www.nuget.org/packages/Okisioli.Teacups.Connect.Spotify) | 0.1.0 | Okisioli.Teacups.Connect.Spot… | Spotify account connections via server-side OAuth for .NET applications. |
| 2026-12-05 19:56:10 | [Elarion.EntityFrameworkCore.Design](https://www.nuget.org/packages/Elarion.EntityFrameworkCore.Design) | 0.5.2 | Simon Wimmesberger | Design-time services for EF Core migrations in an Elarion application (ADR-0134… |
| 2026-12-05 20:04:23 | [TfsSync](https://www.nuget.org/packages/TfsSync) | 0.7.1 | TfsSync contributors | Stateless CLI to declare, validate, plan, and sync TFS / Azure DevOps work item… |
| 2026-12-05 20:08:34 | [DexKit](https://www.nuget.org/packages/DexKit) | 1.0.0 | DEX AI Studios | A modern, thoughtfully engineered collection of powerful utilities and develope… |
| 2026-12-05 20:14:16 | [AutoValidator.Extensions.DependencyInjection](https://www.nuget.org/packages/AutoValidator.Extensions.DependencyInjection) | 1.0.0 | Jon Hawkins | Microsoft.Extensions.DependencyInjection integration for AutoValidator: registe… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
