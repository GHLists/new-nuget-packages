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

## Latest list — 2027-01-02 08:22 UTC

New packages created between 2027-01-02 07:19 UTC and 2027-01-02 08:22 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T08-22-02-4549Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 07:21:45 | [CoreAssertions](https://www.nuget.org/packages/CoreAssertions) | 0.1.0 | John Verheij | The base of assertion packages that work with MSTest, NUnit and xUnit.net alike… |
| 2027-01-02 07:21:46 | [CoreAssertions.MSTest](https://www.nuget.org/packages/CoreAssertions.MSTest) | 0.1.0 | John Verheij | Adds await Assert.That(value) to MSTest, for the assertions of the packages tha… |
| 2027-01-02 07:21:47 | [CoreAssertions.NUnit](https://www.nuget.org/packages/CoreAssertions.NUnit) | 0.1.0 | John Verheij | Adds await Assert.That(value) to NUnit, for the assertions of the packages that… |
| 2027-01-02 07:21:48 | [CoreAssertions.Xunit](https://www.nuget.org/packages/CoreAssertions.Xunit) | 0.1.0 | John Verheij | Adds await Assert.That(value) to xUnit.net v3, for the assertions of the packag… |
| 2027-01-02 07:21:49 | [CoreAssertions.Xunit.Aot](https://www.nuget.org/packages/CoreAssertions.Xunit.Aot) | 0.1.0 | John Verheij | Adds await Assert.That(value) to the Native AOT version of xUnit.net v3 (xunit.… |
| 2027-01-02 07:33:49 | [Shmuelie.Dsc.Settings](https://www.nuget.org/packages/Shmuelie.Dsc.Settings) | 1.0.0 | Shmueli Englard | Trim-safe, NativeAOT-compatible atomic JSON settings storage and partial DSC re… |
| 2027-01-02 07:33:56 | [Shmuelie.Dsc.Resources.Shmuelie.Python](https://www.nuget.org/packages/Shmuelie.Dsc.Resources.Shmuelie.Python) | 1.0.0 | Shmueli Englard | Strongly-typed, NativeAOT-compatible .NET 10 & .NET 11 DSC v3 resource models a… |
| 2027-01-02 07:34:06 | [Shmuelie.Dsc.Resources.Shmuelie.DotNet](https://www.nuget.org/packages/Shmuelie.Dsc.Resources.Shmuelie.DotNet) | 1.0.0 | Shmueli Englard | Strongly-typed, NativeAOT-compatible .NET 10 & .NET 11 DSC v3 resource models a… |
| 2027-01-02 07:34:19 | [Shmuelie.Dsc.Resources.Shmuelie.VisualStudio](https://www.nuget.org/packages/Shmuelie.Dsc.Resources.Shmuelie.VisualStudio) | 1.0.0 | Shmueli Englard | Strongly-typed, NativeAOT-compatible .NET 10 & .NET 11 DSC v3 resource models a… |
| 2027-01-02 07:34:26 | [Shmuelie.Dsc.Resources.Shmuelie.GitHub](https://www.nuget.org/packages/Shmuelie.Dsc.Resources.Shmuelie.GitHub) | 1.0.0 | Shmueli Englard | Strongly-typed, NativeAOT-compatible .NET 10 & .NET 11 DSC v3 resource models a… |
| 2027-01-02 07:34:28 | [Shmuelie.Dsc.Resources.Shmuelie.Chocolatey](https://www.nuget.org/packages/Shmuelie.Dsc.Resources.Shmuelie.Chocolatey) | 1.0.0 | Shmueli Englard | Strongly-typed, NativeAOT-compatible .NET 10 & .NET 11 DSC v3 resource models a… |
| 2027-01-02 07:34:37 | [Shmuelie.Dsc.Resources.Shmuelie.Npm](https://www.nuget.org/packages/Shmuelie.Dsc.Resources.Shmuelie.Npm) | 1.0.0 | Shmueli Englard | Strongly-typed, NativeAOT-compatible .NET 10 & .NET 11 DSC v3 resource models a… |
| 2027-01-02 07:34:43 | [Shmuelie.Dsc.Resources.Shmuelie.Copilot](https://www.nuget.org/packages/Shmuelie.Dsc.Resources.Shmuelie.Copilot) | 1.0.0 | Shmueli Englard | Strongly-typed, NativeAOT-compatible .NET 10 & .NET 11 DSC v3 resource models a… |
| 2027-01-02 07:49:27 | [Shmuelie.Dsc.Tools.DotNet](https://www.nuget.org/packages/Shmuelie.Dsc.Tools.DotNet) | 1.0.0 | Shmueli Englard | Cross-platform DSC v3 CLI and JSON-RPC 2.0 resource tool hosting Shmuelie.Dsc.D… |
| 2027-01-02 07:49:27 | [Shmuelie.Dsc.Tools.Copilot](https://www.nuget.org/packages/Shmuelie.Dsc.Tools.Copilot) | 1.0.0 | Shmueli Englard | Cross-platform DSC v3 CLI and JSON-RPC 2.0 resource tool hosting Shmuelie.Dsc.C… |
| 2027-01-02 07:49:47 | [Shmuelie.Dsc.Tools.GitHub](https://www.nuget.org/packages/Shmuelie.Dsc.Tools.GitHub) | 1.0.0 | Shmueli Englard | Cross-platform DSC v3 CLI and JSON-RPC 2.0 resource tool hosting Shmuelie.Dsc.G… |
| 2027-01-02 07:50:34 | [Shmuelie.Dsc.Tools.Chocolatey](https://www.nuget.org/packages/Shmuelie.Dsc.Tools.Chocolatey) | 1.0.0 | Shmueli Englard | Windows DSC v3 CLI and JSON-RPC 2.0 resource tool hosting Shmuelie.Dsc.Chocolat… |
| 2027-01-02 07:50:41 | [Shmuelie.Dsc.Tools.Npm](https://www.nuget.org/packages/Shmuelie.Dsc.Tools.Npm) | 1.0.0 | Shmueli Englard | Cross-platform DSC v3 CLI and JSON-RPC 2.0 resource tool hosting Shmuelie.Dsc.N… |
| 2027-01-02 07:51:17 | [Shmuelie.Dsc.Tools.VisualStudio](https://www.nuget.org/packages/Shmuelie.Dsc.Tools.VisualStudio) | 1.0.0 | Shmueli Englard | Windows DSC v3 CLI and JSON-RPC 2.0 resource tool hosting Shmuelie.Dsc.VisualSt… |
| 2027-01-02 07:51:38 | [Shmuelie.Dsc.Tools.Python](https://www.nuget.org/packages/Shmuelie.Dsc.Tools.Python) | 1.0.0 | Shmueli Englard | Cross-platform DSC v3 CLI and JSON-RPC 2.0 resource tool hosting Shmuelie.Dsc.P… |
| 2027-01-02 07:52:12 | [CleanArchPro.CLI](https://www.nuget.org/packages/CleanArchPro.CLI) | 1.0.0 | imabdul-dev | CleanArch Pro CLI - Developer tooling for Clean Architecture, Vertical Slice Ar… |
| 2027-01-02 07:56:55 | [CleanArchPro.Mediator.Abstractions](https://www.nuget.org/packages/CleanArchPro.Mediator.Abstractions) | 1.0.0 | imabdul-dev | CleanArch Pro framework — an opinionated, contract-first foundation for buildin… |
| 2027-01-02 08:00:57 | [CleanArchPro.Mediator](https://www.nuget.org/packages/CleanArchPro.Mediator) | 1.0.0 | imabdul-dev | CleanArch Pro framework — an opinionated, contract-first foundation for buildin… |
| 2027-01-02 08:06:49 | [MorphNet.Server](https://www.nuget.org/packages/MorphNet.Server) | 0.1.0 | MorphNet | Сервер для MorphNet |
| 2027-01-02 08:06:50 | [MorphNet.Client](https://www.nuget.org/packages/MorphNet.Client) | 0.1.0 | MorphNet | Клиент для MorphNet |
| 2027-01-02 08:06:51 | [MorphNet.Core](https://www.nuget.org/packages/MorphNet.Core) | 0.1.0 | MorphNet | Ядро для MorphNet |
| 2027-01-02 08:15:27 | [Kern.Contrib.Pages](https://www.nuget.org/packages/Kern.Contrib.Pages) | 0.0.2 | Kern Contributors | Official kern-contrib visual block page builder for Kern monoliths: typed block… |
| 2027-01-02 08:15:29 | [Kern.Contrib.ML](https://www.nuget.org/packages/Kern.Contrib.ML) | 0.0.2 | Kern Contributors | Official kern-contrib zero-runtime-dependency ML model serving spine for Kern m… |
| 2027-01-02 08:15:30 | [Kern.Contrib.Content](https://www.nuget.org/packages/Kern.Contrib.Content) | 0.0.2 | Kern Contributors | Official kern-contrib content collections, Markdown + frontmatter, inline Kern.… |
| 2027-01-02 08:15:31 | [Kern.Contrib.Monitor](https://www.nuget.org/packages/Kern.Contrib.Monitor) | 0.0.2 | Kern Contributors | Official kern-contrib correlated in-app activity inspector and time-bucketed he… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
