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

## Latest list — 2026-12-06 08:21 UTC

New packages created between 2026-12-06 07:21 UTC and 2026-12-06 08:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T08-21-14-290381Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 07:41:08 | [ImmutableLedger.Cli](https://www.nuget.org/packages/ImmutableLedger.Cli) | 0.7.0 | Sentivium Team | Standalone offline auditor CLI for verifying ImmutableLedger v1 SHA-256 hash ch… |
| 2026-12-06 07:41:18 | [TatsuyaMukai.ClosedSwitch](https://www.nuget.org/packages/TatsuyaMukai.ClosedSwitch) | 0.1.0 | Tatsuya Mukai | Exhaustiveness checking for switch expressions over closed class hierarchies an… |
| 2026-12-06 07:41:44 | [HyperPresentation.App](https://www.nuget.org/packages/HyperPresentation.App) | 1.0.0 | Glenn Watson and Contributors | Runs a HyperPresentation element tree or JSON layout as a native app window on… |
| 2026-12-06 07:41:46 | [HyperPresentation.Controls](https://www.nuget.org/packages/HyperPresentation.Controls) | 1.0.0 | Glenn Watson and Contributors | Toolkit-free controls for HyperPresentation in the KDE Breeze style: colour sch… |
| 2026-12-06 07:41:48 | [HyperPresentation.Core](https://www.nuget.org/packages/HyperPresentation.Core) | 1.0.0 | Glenn Watson and Contributors | HyperPresentation primitives shared by every layer: the accessibility tree, BGR… |
| 2026-12-06 07:41:50 | [HyperPresentation.Platform.Linux](https://www.nuget.org/packages/HyperPresentation.Platform.Linux) | 1.0.0 | Glenn Watson and Contributors | HyperPresentation platform layer for Linux: native Wayland and X11 windows draw… |
| 2026-12-06 07:41:52 | [HyperPresentation.Platform.MacOS](https://www.nuget.org/packages/HyperPresentation.Platform.MacOS) | 1.0.0 | Glenn Watson and Contributors | HyperPresentation platform layer for macOS: a native Cocoa window drawn through… |
| 2026-12-06 07:41:54 | [HyperPresentation.Platform.Windows](https://www.nuget.org/packages/HyperPresentation.Platform.Windows) | 1.0.0 | Glenn Watson and Contributors | HyperPresentation platform layer for Windows: a native Win32 window drawn throu… |
| 2026-12-06 07:41:56 | [HyperPresentation.Rendering.Cpu](https://www.nuget.org/packages/HyperPresentation.Rendering.Cpu) | 1.0.0 | Glenn Watson and Contributors | Managed CPU render backend for the HyperPresentation platform layers: BGRA tile… |
| 2026-12-06 07:41:58 | [HyperPresentation.Rendering.Direct3D](https://www.nuget.org/packages/HyperPresentation.Rendering.Direct3D) | 1.0.0 | Glenn Watson and Contributors | Direct3D 11 render backend for the HyperPresentation Windows platform layer: ti… |
| 2026-12-06 07:42:00 | [HyperPresentation.Rendering.Direct3D12](https://www.nuget.org/packages/HyperPresentation.Rendering.Direct3D12) | 1.0.0 | Glenn Watson and Contributors | Direct3D 12 render backend for the HyperPresentation Windows platform layer: ti… |
| 2026-12-06 07:42:02 | [HyperPresentation.Rendering.Metal](https://www.nuget.org/packages/HyperPresentation.Rendering.Metal) | 1.0.0 | Glenn Watson and Contributors | Metal render backend for the HyperPresentation macOS platform layer: tiles are… |
| 2026-12-06 07:42:04 | [HyperPresentation.Rendering.Vulkan](https://www.nuget.org/packages/HyperPresentation.Rendering.Vulkan) | 1.0.0 | Glenn Watson and Contributors | Vulkan render backend for the HyperPresentation platform layers: tiles are uplo… |
| 2026-12-06 07:42:06 | [HyperPresentation.Text](https://www.nuget.org/packages/HyperPresentation.Text) | 1.0.0 | Glenn Watson and Contributors | Text for HyperPresentation with no native font library: reads TrueType and Open… |
| 2026-12-06 07:42:08 | [HyperPresentation.Windowing](https://www.nuget.org/packages/HyperPresentation.Windowing) | 1.0.0 | Glenn Watson and Contributors | Toolkit-free windowing, render backend and accessibility contracts shared by th… |
| 2026-12-06 07:42:28 | [ReverseMarkdown.Readability](https://www.nuget.org/packages/ReverseMarkdown.Readability) | 0.1.0 | Babu Annamalai | Reader-mode main-content extraction for .NET: get the article from any web page… |
| 2026-12-06 07:45:34 | [SsoSession.AspNet](https://www.nuget.org/packages/SsoSession.AspNet) | 1.0.0 | Ahmed Sayed Hussein Moustafa | Single sign-on session for ASP.NET (.NET Framework 4.6.2+, MVC 5 or Web Forms)… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
