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

## Latest list — 2026-12-09 11:22 UTC

New packages created between 2026-12-09 10:22 UTC and 2026-12-09 11:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T11-22-36-618664Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 10:33:06 | [Blink-Templates](https://www.nuget.org/packages/Blink-Templates) | 1.0.0 | Blink | Blink: a fast Jinja/Nunjucks-style HTML template engine for .NET. No dependenci… |
| 2026-12-09 10:34:42 | [CoralCore.Draw.GL](https://www.nuget.org/packages/CoralCore.Draw.GL) | 8.0.28 | Robert Persson | Addon for CoralCore.Draw drawing with OpenGL 3.3 core |
| 2026-12-09 10:34:45 | [CoralCore.OpenGL](https://www.nuget.org/packages/CoralCore.OpenGL) | 8.0.28 | Robert Persson | Minimal OpenGL 3.3 core bindings (function pointers, no dependencies) and the I… |
| 2026-12-09 10:36:34 | [Opervia.ThemeKit.Cli](https://www.nuget.org/packages/Opervia.ThemeKit.Cli) | 1.0.0 | Opervia Theme Kit Contributors | opervia-theme: create, validate, preview, render and package Opervia themes (HT… |
| 2026-12-09 10:36:36 | [Opervia.ThemeKit.Format](https://www.nuget.org/packages/Opervia.ThemeKit.Format) | 0.1.0 | Opervia Theme Kit Contributors | The Opervia theme format, version 1: load and validate themes, site values and… |
| 2026-12-09 10:36:38 | [Opervia.ThemeKit.Mcp](https://www.nuget.org/packages/Opervia.ThemeKit.Mcp) | 1.0.0 | Opervia Theme Kit Contributors | opervia-theme-mcp: a local MCP server (stdio) that lets an AI assistant validat… |
| 2026-12-09 10:36:40 | [Opervia.ThemeKit.Rendering](https://www.nuget.org/packages/Opervia.ThemeKit.Rendering) | 0.1.0 | Opervia Theme Kit Contributors | Sandboxed rendering of Opervia themes for one site: Liquid templates, untrusted… |
| 2026-12-09 10:50:03 | [Enigma-Postgres](https://www.nuget.org/packages/Enigma-Postgres) | 1.0.0 | Enigma.Postgres | A small async PostgreSQL client (wire protocol v3) with a pool and transactions. |
| 2026-12-09 10:56:47 | [DbMcp.win-x64](https://www.nuget.org/packages/DbMcp.win-x64) | 4.1.1 | Kevin Valmorbida | A local stdio MCP server for SQL Server, PostgreSQL, SQLite and Oracle: the sch… |
| 2026-12-09 10:56:50 | [DbMcp.linux-x64](https://www.nuget.org/packages/DbMcp.linux-x64) | 4.1.1 | Kevin Valmorbida | A local stdio MCP server for SQL Server, PostgreSQL, SQLite and Oracle: the sch… |
| 2026-12-09 10:56:52 | [DbMcp.osx-arm64](https://www.nuget.org/packages/DbMcp.osx-arm64) | 4.1.1 | Kevin Valmorbida | A local stdio MCP server for SQL Server, PostgreSQL, SQLite and Oracle: the sch… |
| 2026-12-09 10:56:54 | [DbMcp](https://www.nuget.org/packages/DbMcp) | 4.1.1 | Kevin Valmorbida | A local stdio MCP server for SQL Server, PostgreSQL, SQLite and Oracle: the sch… |
| 2026-12-09 10:58:18 | [Gapfy.Echo.Cli](https://www.nuget.org/packages/Gapfy.Echo.Cli) | 1.0.0.3666 | Gapfy | Run Echo collections and chains from files or the Gapfy API in CI. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
