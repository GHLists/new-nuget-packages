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

## Latest list — 2026-12-05 19:20 UTC

New packages created between 2026-12-05 18:22 UTC and 2026-12-05 19:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T19-20-53-89662Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 18:28:18 | [WebTools.StcAjaxInformation](https://www.nuget.org/packages/WebTools.StcAjaxInformation) | 10.0.0 | WebTools.StcAjaxInformation | Package Description |
| 2026-12-05 18:28:44 | [WebTools.StcCodeViewStd](https://www.nuget.org/packages/WebTools.StcCodeViewStd) | 10.0.0 | WebTools.StcCodeViewStd | Package Description |
| 2026-12-05 18:29:20 | [WebTools.StcTools](https://www.nuget.org/packages/WebTools.StcTools) | 10.0.0 | WebTools.StcTools | Package Description |
| 2026-12-05 18:29:46 | [WebTools.StcTree](https://www.nuget.org/packages/WebTools.StcTree) | 10.0.0 | WebTools.StcTree | Package Description |
| 2026-12-05 18:32:05 | [JDogo](https://www.nuget.org/packages/JDogo) | 3.0.0 | JDogo contributors | JDogo, a compact, lossless text format for JSON-like data, made for LLM prompts… |
| 2026-12-05 18:33:48 | [Gridora](https://www.nuget.org/packages/Gridora) | 1.0.0 | Afshin Moradi | A lightweight server-side data grid and card component library for ASP.NET Core. |
| 2026-12-05 19:01:01 | [Xui.Middleware.DevTools](https://www.nuget.org/packages/Xui.Middleware.DevTools) | 0.0.343-alpha | Xui Apps | Package Description |
| 2026-12-05 19:01:03 | [Xui.Runtime.Android.Host](https://www.nuget.org/packages/Xui.Runtime.Android.Host) | 0.0.343-alpha | Xui Apps | Package Description |
| 2026-12-05 19:02:27 | [Xui.Runtime.Android](https://www.nuget.org/packages/Xui.Runtime.Android) | 0.0.343-alpha | Xui Apps | Package Description |
| 2026-12-05 19:02:31 | [Xui.ToolKit.UI](https://www.nuget.org/packages/Xui.ToolKit.UI) | 0.0.343-alpha | Xui Apps | Package Description |
| 2026-12-05 19:08:13 | [PublicAiInstall](https://www.nuget.org/packages/PublicAiInstall) | 0.0.86 | CodyTVWeber | Download the public AI pack |
| 2026-12-05 19:15:18 | [SignGuard.OpenMod](https://www.nuget.org/packages/SignGuard.OpenMod) | 1.0.1 | Nasiva | Unturned OpenMod plugin for sign edit auditing, Discord webhook alerts, session… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
