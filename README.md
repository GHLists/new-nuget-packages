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

## Latest list — 2026-12-31 20:19 UTC

New packages created between 2026-12-31 19:22 UTC and 2026-12-31 20:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T20-19-17-898751Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 19:23:20 | [Pomme](https://www.nuget.org/packages/Pomme) | 0.1.0 | Alexandre Mutel | Objective-C runtime and Foundation bindings for .NET on macOS. |
| 2026-12-31 19:23:25 | [Pomme.Matter](https://www.nuget.org/packages/Pomme.Matter) | 0.1.0 | Alexandre Mutel | Matter bindings for .NET on macOS. |
| 2026-12-31 19:23:29 | [Pomme.Metal](https://www.nuget.org/packages/Pomme.Metal) | 0.1.0 | Alexandre Mutel | Metal compute and Core Graphics bindings for .NET on macOS. |
| 2026-12-31 19:23:33 | [Pomme.AppKit](https://www.nuget.org/packages/Pomme.AppKit) | 0.1.0 | Alexandre Mutel | AppKit and related media frameworks bindings for .NET on macOS. |
| 2026-12-31 19:23:33 | [ScriptTaskExecutor.Jint](https://www.nuget.org/packages/ScriptTaskExecutor.Jint) | 1.0.0 | Adeleh Tamaskani Zahedi | Pure .NET JavaScript execution engine for ScriptTaskExecutor powered by Jint (n… |
| 2026-12-31 19:23:37 | [Pomme.Frameworks](https://www.nuget.org/packages/Pomme.Frameworks) | 0.1.0 | Alexandre Mutel | Additional macOS frameworks bindings for .NET on macOS. |
| 2026-12-31 19:40:43 | [DylansTechStack.Pro.RecycleBin.Abstractions](https://www.nuget.org/packages/DylansTechStack.Pro.RecycleBin.Abstractions) | 0.107.0 | Dylan Snel | The value objects of the recycle bin: the kind of a record, the module, the cou… |
| 2026-12-31 19:40:45 | [DylansTechStack.Pro.RecycleBin.EntityFramework](https://www.nuget.org/packages/DylansTechStack.Pro.RecycleBin.EntityFramework) | 0.107.0 | Dylan Snel | Stores the recycle bin with Entity Framework Core: the tables RecycledRecords,… |
| 2026-12-31 19:40:48 | [DylansTechStack.Pro.RecycleBin](https://www.nuget.org/packages/DylansTechStack.Pro.RecycleBin) | 0.107.0 | Dylan Snel | A recycle bin for the records of an application. A deleted record stays in the… |
| 2026-12-31 19:45:19 | [Eternet.IVR.Asterisk.Contracts](https://www.nuget.org/packages/Eternet.IVR.Asterisk.Contracts) | 1.0.0 | Eternet.IVR.Asterisk.Contracts | HTTP contracts for the Eternet.IVR.Asterisk Central Telefónica service. |
| 2026-12-31 20:06:11 | [PyDotNet.Arrow](https://www.nuget.org/packages/PyDotNet.Arrow) | 2.0.0 | Zoltan Csizmadia | Apache Arrow for PyDotNet: exported C# methods take and return Apache.Arrow rec… |
| 2026-12-31 20:10:19 | [DebridLinkSharp](https://www.nuget.org/packages/DebridLinkSharp) | 1.0.0 | MCmoderSD | Small .NET client for the Debrid-Link API v2: reads the account information, ad… |
| 2026-12-31 20:10:32 | [UnscriptedEngine.linux-arm64](https://www.nuget.org/packages/UnscriptedEngine.linux-arm64) | 0.1.0 | Joshua Peddle | A free, MIT licensed 2D game engine for .NET with a built-in MCP server. AI age… |
| 2026-12-31 20:10:34 | [UnscriptedEngine.linux-x64](https://www.nuget.org/packages/UnscriptedEngine.linux-x64) | 0.1.0 | Joshua Peddle | A free, MIT licensed 2D game engine for .NET with a built-in MCP server. AI age… |
| 2026-12-31 20:10:36 | [UnscriptedEngine.osx-arm64](https://www.nuget.org/packages/UnscriptedEngine.osx-arm64) | 0.1.0 | Joshua Peddle | A free, MIT licensed 2D game engine for .NET with a built-in MCP server. AI age… |
| 2026-12-31 20:10:38 | [UnscriptedEngine.osx-x64](https://www.nuget.org/packages/UnscriptedEngine.osx-x64) | 0.1.0 | Joshua Peddle | A free, MIT licensed 2D game engine for .NET with a built-in MCP server. AI age… |
| 2026-12-31 20:10:40 | [UnscriptedEngine.win-arm64](https://www.nuget.org/packages/UnscriptedEngine.win-arm64) | 0.1.0 | Joshua Peddle | A free, MIT licensed 2D game engine for .NET with a built-in MCP server. AI age… |
| 2026-12-31 20:10:42 | [UnscriptedEngine.win-x64](https://www.nuget.org/packages/UnscriptedEngine.win-x64) | 0.1.0 | Joshua Peddle | A free, MIT licensed 2D game engine for .NET with a built-in MCP server. AI age… |
| 2026-12-31 20:10:43 | [UnscriptedEngine](https://www.nuget.org/packages/UnscriptedEngine) | 0.1.0 | Joshua Peddle | A free, MIT licensed 2D game engine for .NET with a built-in MCP server. AI age… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
