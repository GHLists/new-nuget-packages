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

## Latest list — 2026-12-16 21:20 UTC

New packages created between 2026-12-16 20:20 UTC and 2026-12-16 21:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T21-20-44-41945Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 20:23:09 | [Patchbay](https://www.nuget.org/packages/Patchbay) | 1.1.0 | leberkas-org | Shared connection plumbing for the Patchbay family of Akka.Streams protocol cli… |
| 2026-12-16 20:24:22 | [FosRest.Engine](https://www.nuget.org/packages/FosRest.Engine) | 0.3.0 | Birk Føste | Generic REST engine for FosRest-generated API clients: registered engines (base… |
| 2026-12-16 20:24:23 | [FosRest.Engine.PowerShell](https://www.nuget.org/packages/FosRest.Engine.PowerShell) | 0.3.0 | Birk Føste | PowerShell cmdlets and the binary-cmdlet base for FosRest-generated modules. |
| 2026-12-16 20:24:25 | [FosRest.Extensions.DependencyInjection](https://www.nuget.org/packages/FosRest.Extensions.DependencyInjection) | 0.3.0 | Birk Føste | Dependency injection for FosRest-generated API clients: named connections (one… |
| 2026-12-16 20:24:27 | [FosRest.Tool](https://www.nuget.org/packages/FosRest.Tool) | 0.3.0 | Birk Føste | The fosrest tool: generates .NET client libraries and binary PowerShell modules… |
| 2026-12-16 20:24:33 | [TabbedWindow.WinForms](https://www.nuget.org/packages/TabbedWindow.WinForms) | 1.0.0 | Wouter Saaltink | WinForms main window with the menu in a custom title bar and a browser-like tab… |
| 2026-12-16 20:34:22 | [Bevel.Minify](https://www.nuget.org/packages/Bevel.Minify) | 0.14.0 | Khalid Abuhakmeh | HTML, CSS and JavaScript minification for Bevel sites using NUglify (preview). |
| 2026-12-16 20:45:30 | [TypedXaml.Wpf.Controls](https://www.nuget.org/packages/TypedXaml.Wpf.Controls) | 2.5.0 | rosapanter98 | Optional native WPF controls built with Typed XAML. Forms, selection, commands… |
| 2026-12-16 20:59:14 | [Patchbay.Midea](https://www.nuget.org/packages/Patchbay.Midea) | 1.1.0 | leberkas-org | Akka.Streams-based client for Midea air conditioners via the local LAN protocol |
| 2026-12-16 21:04:05 | [SshJobs](https://www.nuget.org/packages/SshJobs) | 0.1.0 | usikpavel | MCP server, CLI and dashboard for long-running SSH jobs. |
| 2026-12-16 21:04:30 | [LerpMcGerk.Lumi2D](https://www.nuget.org/packages/LerpMcGerk.Lumi2D) | 0.2.1 | LerpMcGerk | Lumi2D is a simple 2D game framework written in C# (.NET 10) |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
