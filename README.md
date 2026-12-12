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

## Latest list — 2026-12-12 04:20 UTC

New packages created between 2026-12-12 03:22 UTC and 2026-12-12 04:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T04-20-38-617566Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 03:24:43 | [Luovell](https://www.nuget.org/packages/Luovell) | 0.0.0 | Wei Lin | Placeholder only. Contains no library or executable code. |
| 2026-12-12 03:33:29 | [VroidBlendShapes](https://www.nuget.org/packages/VroidBlendShapes) | 1.0.0 | VroidBlendShapes | A list of blend shape names used in VRM character models from VRoid Studio. |
| 2026-12-12 03:37:29 | [Isent](https://www.nuget.org/packages/Isent) | 1.0.0 | isent | The official .NET SDK for the isent email API: send email, manage domains, cont… |
| 2026-12-12 03:37:30 | [Isent.Extensions.DependencyInjection](https://www.nuget.org/packages/Isent.Extensions.DependencyInjection) | 1.0.0 | isent | Registers the isent client with Microsoft.Extensions.DependencyInjection: a typ… |
| 2026-12-12 03:58:38 | [Sashimi343.Obrussa](https://www.nuget.org/packages/Sashimi343.Obrussa) | 0.1.0 | Kohei Kakimoto | Test quality gates for .NET + xUnit: static test checks, per-project branch cov… |
| 2026-12-12 04:12:16 | [Vela.Avalonia.Data](https://www.nuget.org/packages/Vela.Avalonia.Data) | 0.2.0 | Vela.Avalonia Contributors | Data view controls (DataGrid, TreeView, TreeTable, DragList) for Vela.Avalonia. |
| 2026-12-12 04:12:17 | [Vela.Avalonia.Glass](https://www.nuget.org/packages/Vela.Avalonia.Glass) | 0.2.0 | Vela.Avalonia Contributors | Optional Skia-backed optical glass surfaces (LiquidGlass, GlassCard, GlassMenu)… |
| 2026-12-12 04:12:18 | [Vela.Avalonia.Desktop](https://www.nuget.org/packages/Vela.Avalonia.Desktop) | 0.2.0 | Vela.Avalonia Contributors | Desktop platform integration (system tray icon, native Win32/macOS bridge, and… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
