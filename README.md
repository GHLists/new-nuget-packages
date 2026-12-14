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

## Latest list — 2026-12-14 11:21 UTC

New packages created between 2026-12-14 10:20 UTC and 2026-12-14 11:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T11-21-25-61727Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 10:35:44 | [Re.Module.Testing](https://www.nuget.org/packages/Re.Module.Testing) | 0.1.0-pre | Hoxiee | Test host for Rook game modules: a real host and command runner over in-memory… |
| 2026-12-14 10:35:46 | [Re.Module.Analyzers](https://www.nuget.org/packages/Re.Module.Analyzers) | 0.1.0-pre | Hoxiee | Compile-time Roslyn analyzers and MSBuild reference checks for Rook modules. Op… |
| 2026-12-14 10:36:37 | [Clover.Bindery](https://www.nuget.org/packages/Clover.Bindery) | 0.3.0 | Bindery contributors | Contract-first C# bindings for Swift and Kotlin, including the build integratio… |
| 2026-12-14 10:46:33 | [CampaignCanvas.uSync](https://www.nuget.org/packages/CampaignCanvas.uSync) | 1.3.10 | CampaignCanvas | uSync add-on for CampaignCanvas. Export and import forms, email templates and n… |
| 2026-12-14 11:01:39 | [StoneToolkit.Common](https://www.nuget.org/packages/StoneToolkit.Common) | 1.0.0 | stone6409 | General-purpose base library for .NET: Serilog based logging, binary helpers, c… |
| 2026-12-14 11:01:40 | [StoneToolkit.Extension](https://www.nuget.org/packages/StoneToolkit.Extension) | 1.0.0 | stone6409 | Extension methods and Windows utilities (registry, auto start, scheduled task,… |
| 2026-12-14 11:01:41 | [StoneToolkit.Web](https://www.nuget.org/packages/StoneToolkit.Web) | 1.0.0 | stone6409 | ASP.NET Core web infrastructure: JWT and API key authentication, HttpClient wra… |
| 2026-12-14 11:01:41 | [StoneToolkit.WpfControl](https://www.nuget.org/packages/StoneToolkit.WpfControl) | 1.0.0 | stone6409 | WPF custom controls: PropertyGrid, ColorPicker, SplitLayout, Markdown editor an… |
| 2026-12-14 11:01:42 | [StoneToolkit.WpfShape](https://www.nuget.org/packages/StoneToolkit.WpfShape) | 1.0.0 | stone6409 | WPF shape drawing primitives: arc, ruler, text and custom shapes. |
| 2026-12-14 11:01:43 | [StoneToolkit.OpenAi](https://www.nuget.org/packages/StoneToolkit.OpenAi) | 1.0.0 | stone6409 | Lightweight OpenAI client wrapper built on Newtonsoft.Json. |
| 2026-12-14 11:01:43 | [StoneToolkit.WpfCommon](https://www.nuget.org/packages/StoneToolkit.WpfCommon) | 1.0.0 | stone6409 | Common WPF infrastructure: MVVM base types, dialogs, theming and WPF helper ext… |
| 2026-12-14 11:01:44 | [StoneToolkit.WpfCustomControl](https://www.nuget.org/packages/StoneToolkit.WpfCustomControl) | 1.0.0 | stone6409 | Templated WPF custom controls with theme support. |
| 2026-12-14 11:01:45 | [StoneToolkit.WpfUserControl](https://www.nuget.org/packages/StoneToolkit.WpfUserControl) | 1.0.0 | stone6409 | Reusable WPF user controls, including the About dialog. |
| 2026-12-14 11:05:29 | [Mangle.Datalog.Toml](https://www.nuget.org/packages/Mangle.Datalog.Toml) | 1.0.0 | Eugene Bolshakov | TOML interoperability for Mangle.Datalog: convert TOML tables, arrays, and scal… |
| 2026-12-14 11:05:29 | [Mangle.Datalog](https://www.nuget.org/packages/Mangle.Datalog) | 1.0.0 | Eugene Bolshakov | Mangle Datalog for .NET: a deductive database and logic programming library wit… |
| 2026-12-14 11:05:30 | [Mangle.Datalog.Protobuf](https://www.nuget.org/packages/Mangle.Datalog.Protobuf) | 1.0.0 | Eugene Bolshakov | Protocol buffer interoperability for Mangle.Datalog: convert Google.Protobuf me… |
| 2026-12-14 11:10:17 | [Iyu.DataQuery](https://www.nuget.org/packages/Iyu.DataQuery) | 0.1.0 | iyulab | Questions about an application's data answered from what the caller may see: a… |
| 2026-12-14 11:10:21 | [Iyu.DataQuery.PostgreSql](https://www.nuget.org/packages/Iyu.DataQuery.PostgreSql) | 0.1.0 | iyulab | The PostgreSQL executor for Iyu.DataQuery: a statement a model wrote runs on a… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
