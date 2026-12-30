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

## Latest list — 2026-12-30 01:19 UTC

New packages created between 2026-12-30 00:19 UTC and 2026-12-30 01:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T01-19-43-414317Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 00:23:31 | [Nox.Avalonia.Graph](https://www.nuget.org/packages/Nox.Avalonia.Graph) | 2.0.0 | Ricardo Dalarme | Node graph control in the Nox theme: nodes with ports, automatic layout, zoom,… |
| 2026-12-30 00:36:33 | [WebSpark.DataSpark](https://www.nuget.org/packages/WebSpark.DataSpark) | 5.6.0 | Mark Hazleton,Make Bold Solut… | Load CSV data, profile its columns, filter and pivot it, and get chart-ready re… |
| 2026-12-30 00:38:09 | [Ziarno.Usage.PostgreSql](https://www.nuget.org/packages/Ziarno.Usage.PostgreSql) | 0.3.0 | Damian Tarnowski | Usage records and budgets for Ziarno in PostgreSQL: every model call with its t… |
| 2026-12-30 00:38:37 | [Ziarno.Usage.Sqlite](https://www.nuget.org/packages/Ziarno.Usage.Sqlite) | 0.3.0 | Damian Tarnowski | Usage records and budgets for Ziarno in a SQLite file: exact costs in each curr… |
| 2026-12-30 00:47:49 | [Duxel.MacOS.App](https://www.nuget.org/packages/Duxel.MacOS.App) | 0.7.11 | dimohy | AppKit desktop host for Duxel on macOS using Core Text and Metal. |
| 2026-12-30 00:50:35 | [RemoteLock](https://www.nuget.org/packages/RemoteLock) | 0.0.1 | RemoteLock | Not released yet. Don't install this. RemoteLock's SDK will be published under… |
| 2026-12-30 01:08:01 | [DrSounds.WFC](https://www.nuget.org/packages/DrSounds.WFC) | 0.1.0 | drsounds | A Windows Forms document/view library inspired by MFC. |
| 2026-12-30 01:12:07 | [Mjonir.Remote.Protocol](https://www.nuget.org/packages/Mjonir.Remote.Protocol) | 12.3.999-cibuild010… | Avalonia Team | Avalonia is a cross-platform UI framework for .NET providing a flexible styling… |
| 2026-12-30 01:12:08 | [Mjonir](https://www.nuget.org/packages/Mjonir) | 12.3.999-cibuild010… | Avalonia Team | Mjonir is Dargianz's fork of Avalonia, a cross-platform UI framework for .NET. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
