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

## Latest list — 2026-12-25 14:21 UTC

New packages created between 2026-12-25 13:19 UTC and 2026-12-25 14:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T14-21-16-534371Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 13:49:57 | [sqlite1.1](https://www.nuget.org/packages/sqlite1.1) | 1.1.1 | ExamHelper | PostgreSQL project toolkit: schema constructor, SQL/Python code generation, and… |
| 2026-12-25 13:52:52 | [Rito.Bindings](https://www.nuget.org/packages/Rito.Bindings) | 4.3.0 | Rito.NET Contributors | Auto-generated full C# P/Invoke bindings (via ClangSharpPInvokeGenerator) and m… |
| 2026-12-25 13:56:06 | [Rito.NativeAssets.Desktop](https://www.nuget.org/packages/Rito.NativeAssets.Desktop) | 4.3.0 | Rito.NativeAssets.Desktop | Desktop (Windows, Linux, macOS) native binaries for Rito.Bindings. |
| 2026-12-25 13:57:28 | [Rito.NativeAssets.Android](https://www.nuget.org/packages/Rito.NativeAssets.Android) | 4.3.0 | Rito.NativeAssets.Android | Android native binaries (arm64-v8a, x86_64) for Rito.Bindings. |
| 2026-12-25 13:58:36 | [Rito.NativeAssets.iOS](https://www.nuget.org/packages/Rito.NativeAssets.iOS) | 4.3.0 | Rito.NativeAssets.iOS | iOS and iPadOS XCFramework native assets for Rito.Bindings. |
| 2026-12-25 13:59:00 | [Rito.NativeAssets.WebAssembly](https://www.nuget.org/packages/Rito.NativeAssets.WebAssembly) | 4.3.0 | Rito.NativeAssets.Web | WebAssembly (wasm32 + JS glue) native assets for Rito.Bindings. |
| 2026-12-25 14:03:23 | [DylansTechStack.Pro.Worklist.Abstractions](https://www.nuget.org/packages/DylansTechStack.Pro.Worklist.Abstractions) | 0.74.0 | Dylan Snel | WorkAssignment, the value object with the person or the role that a piece of wo… |
| 2026-12-25 14:03:25 | [DylansTechStack.Pro.Worklist](https://www.nuget.org/packages/DylansTechStack.Pro.Worklist) | 0.74.0 | Dylan Snel | One list with the open work of a person from every module. The package holds th… |
| 2026-12-25 14:03:28 | [DylansTechStack.Pro.Worklist.Tenancy](https://www.nuget.org/packages/DylansTechStack.Pro.Worklist.Tenancy) | 0.74.0 | Dylan Snel | Connects Worklist to Tenancy. Each row of the list has a tenant and a seat. A c… |
| 2026-12-25 14:03:30 | [DylansTechStack.Pro.Worklist.DataLoaders](https://www.nuget.org/packages/DylansTechStack.Pro.Worklist.DataLoaders) | 0.74.0 | Dylan Snel | A GreenDonut DataLoader over the reader of Worklist. Each key gives the open wo… |
| 2026-12-25 14:03:33 | [DylansTechStack.Pro.Worklist.EntityFramework](https://www.nuget.org/packages/DylansTechStack.Pro.Worklist.EntityFramework) | 0.74.0 | Dylan Snel | Stores the work of every module in one table with a row per person, from the in… |
| 2026-12-25 14:03:56 | [PyNet.Modules.Jinja2](https://www.nuget.org/packages/PyNet.Modules.Jinja2) | 3.1.6 | Roman Lytvyn | Jinja2 template engine for .NET: the Jinja2 template language with the same syn… |
| 2026-12-25 14:10:45 | [PaymentProviders.Api.Opayo](https://www.nuget.org/packages/PaymentProviders.Api.Opayo) | 1.0.0 | Roman Lytvyn | .NET client for the Opayo (Elavon UK) REST API |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
