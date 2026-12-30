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

## Latest list — 2026-12-30 16:21 UTC

New packages created between 2026-12-30 15:21 UTC and 2026-12-30 16:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T16-21-43-17557Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 15:25:46 | [XenoAtom.Interop.moltenvk](https://www.nuget.org/packages/XenoAtom.Interop.moltenvk) | 1.0.0 | Alexandre Mutel | Native libraries of MoltenVK 1.4.2 for Vulkan on macOS (Apple silicon and Intel… |
| 2026-12-30 15:50:11 | [ImpTrax.TinyAsr.Net.Runtime](https://www.nuget.org/packages/ImpTrax.TinyAsr.Net.Runtime) | 0.1.0 | Mubasher Abadullah | Native tinyASR and TinyLid libraries for the unofficial ImpTrax.TinyAsr.Net bin… |
| 2026-12-30 15:50:22 | [Pageside](https://www.nuget.org/packages/Pageside) | 0.2.0 | staffannyren | Pages in React or C# with JSX for ASP.NET Core. An endpoint returns a view mode… |
| 2026-12-30 15:50:23 | [Pageside.JavaScript](https://www.nuget.org/packages/Pageside.JavaScript) | 0.2.0 | staffannyren | Pages in React for ASP.NET Core. They are rendered on the server, without Node… |
| 2026-12-30 15:50:23 | [Pageside.CSharp](https://www.nuget.org/packages/Pageside.CSharp) | 0.2.0 | staffannyren | Pages in C# with JSX for ASP.NET Core. They are rendered on the server and run… |
| 2026-12-30 15:50:24 | [Pageside.Headless](https://www.nuget.org/packages/Pageside.Headless) | 0.2.0 | staffannyren | Menus, dialogs, lists and other components without a look of their own, for pag… |
| 2026-12-30 15:50:31 | [ImpTrax.TinyAsr.Net](https://www.nuget.org/packages/ImpTrax.TinyAsr.Net) | 0.1.0 | Mubasher Abadullah | Unofficial .NET binding to the Rust tinyASR engine for file and streaming speec… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
