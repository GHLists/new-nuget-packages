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

## Latest list — 2026-12-27 03:20 UTC

New packages created between 2026-12-27 02:22 UTC and 2026-12-27 03:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T03-20-23-924767Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 02:31:20 | [Themia.ETax.Chromium](https://www.nuget.org/packages/Themia.ETax.Chromium) | 0.80.0 | Sarawut Phaekuntod | Opt-in legacy HTML/Handlebars/Chromium rendering for Themia.ETax (versions "1"… |
| 2026-12-27 02:48:28 | [NekoLib.Mcp](https://www.nuget.org/packages/NekoLib.Mcp) | 3.0.0 | Rafael Sakamoto | Typed Model Context Protocol tools, clients and servers over standard streams w… |
| 2026-12-27 02:48:32 | [NekoLib.Navigation.Generators](https://www.nuget.org/packages/NekoLib.Navigation.Generators) | 3.0.0 | Rafael Sakamoto | Opt-in C# discovery of Navigation page types in one assembly. |
| 2026-12-27 02:48:35 | [NekoLib.Navigation.WinForms.Design](https://www.nuget.org/packages/NekoLib.Navigation.WinForms.Design) | 3.0.0 | Rafael Sakamoto | Optional WinForms Navigation host and loading mask with native design-time prev… |
| 2026-12-27 02:48:38 | [NekoLib.Navigation.Wpf.Design](https://www.nuget.org/packages/NekoLib.Navigation.Wpf.Design) | 3.0.0 | Rafael Sakamoto | Optional WPF Navigation host and loading mask with native design-time previews. |
| 2026-12-27 03:00:33 | [Majorsilence.Forms.Avalonia.NativeStatic](https://www.nuget.org/packages/Majorsilence.Forms.Avalonia.NativeStatic) | 26.13.0 | Majorsilence | Statically links SkiaSharp, HarfBuzzSharp, ANGLE (Windows) and libAvaloniaNativ… |
| 2026-12-27 03:04:14 | [FeralBool.BlazorQuery](https://www.nuget.org/packages/FeralBool.BlazorQuery) | 0.1.0 | FeralBool | Typed queries, shared caching and mutations for Blazor WebAssembly and Interact… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
