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

## Latest list — 2026-12-09 00:21 UTC

New packages created between 2026-12-08 23:21 UTC and 2026-12-09 00:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T00-21-28-097974Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 23:31:37 | [RunicArtifex.CommandLine](https://www.nuget.org/packages/RunicArtifex.CommandLine) | 0.16.0 | RunicArtifex | Parser-neutral command catalog, execution, host integration, and output kernel… |
| 2026-12-08 23:31:38 | [RunicArtifex.CommandLine.Processes](https://www.nuget.org/packages/RunicArtifex.CommandLine.Processes) | 0.16.0 | RunicArtifex | Bounded and cancellable local process execution for command-line clients. |
| 2026-12-08 23:31:39 | [RunicArtifex.CommandLine.Spectre](https://www.nuget.org/packages/RunicArtifex.CommandLine.Spectre) | 0.16.0 | RunicArtifex | Spectre.Console presentation for Runic Command Line applications. |
| 2026-12-08 23:31:40 | [RunicArtifex.CommandLine.Testing](https://www.nuget.org/packages/RunicArtifex.CommandLine.Testing) | 0.16.0 | RunicArtifex | Deterministic test helpers for Runic Command Line applications. |
| 2026-12-08 23:34:29 | [Animal.Discord](https://www.nuget.org/packages/Animal.Discord) | 1.0.0 | Gary E. Kellstrom, III | Discord for games on the Animal relay: players link their relay account to Disc… |
| 2026-12-08 23:37:36 | [DisVM](https://www.nuget.org/packages/DisVM) | 0.1.1 | Scott J. Guyton | A C# implementation of the Inferno Dis virtual machine, loading and executing r… |
| 2026-12-08 23:45:03 | [Tunnelward](https://www.nuget.org/packages/Tunnelward) | 0.0.32 | Sebastien Rousseau | Tunnelward for .NET: signed-receipt verification and the agent side of gateway-… |
| 2026-12-08 23:51:36 | [DeveSoPlex](https://www.nuget.org/packages/DeveSoPlex) | 1.0.9 | SoPlexSharp contributors (por… | C# port of SoPlex, the Sequential object-oriented simPlex LP solver. |
| 2026-12-08 23:56:21 | [OfficeHost.Protocol](https://www.nuget.org/packages/OfficeHost.Protocol) | 0.12.0 | https://github.com/Papyrine/O… | The client side of the cell storage service of SharePoint (MS-FSSHTTP), with no… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
