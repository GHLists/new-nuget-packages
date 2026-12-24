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

## Latest list — 2026-12-24 23:19 UTC

New packages created between 2026-12-24 22:21 UTC and 2026-12-24 23:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T23-19-49-266186Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 22:33:59 | [Gpf.SimpleCQRS](https://www.nuget.org/packages/Gpf.SimpleCQRS) | 0.1.0 | Gunnar Peipman | Simple CQRS library for .NET with request dispatching, pipelines, and notificat… |
| 2026-12-24 22:34:48 | [Angelves.Mapper](https://www.nuget.org/packages/Angelves.Mapper) | 1.0.1 | Angelves | Simple, inspectable object transfer for .NET Standard 2.0 and .NET 10. |
| 2026-12-24 22:53:12 | [Chrono.Net](https://www.nuget.org/packages/Chrono.Net) | 0.1.0 | Gravicode Studios (led by Kan… | High-performance .NET 10 wrapper for Project Chrono: multibody dynamics, contac… |
| 2026-12-24 22:53:13 | [Chrono.Net.Avalonia](https://www.nuget.org/packages/Chrono.Net.Avalonia) | 0.1.0 | Gravicode Studios (led by Kan… | Avalonia UI controls for Chrono.Net: interactive 3D simulation viewport, live s… |
| 2026-12-24 22:53:14 | [Vercuski.EventDriven.Templates](https://www.nuget.org/packages/Vercuski.EventDriven.Templates) | 1.0.0.2 | Scott Vercuski | A .NET 11 service template that publishes and handles events through a swappabl… |
| 2026-12-24 22:53:14 | [Chrono.Net.Blazor](https://www.nuget.org/packages/Chrono.Net.Blazor) | 0.1.0 | Gravicode Studios (led by Kan… | Blazor components for Chrono.Net: WebGL (three.js) simulation viewport, live SV… |
| 2026-12-24 22:53:16 | [Chrono.Net.Cli](https://www.nuget.org/packages/Chrono.Net.Cli) | 0.1.0 | Gravicode Studios (led by Kan… | Command-line tool for Chrono.Net: inspect the engine, run and benchmark scenes,… |
| 2026-12-24 22:53:17 | [Chrono.Net.Rendering](https://www.nuget.org/packages/Chrono.Net.Rendering) | 0.1.0 | Gravicode Studios (led by Kan… | Platform-neutral rendering for Chrono.Net: render meshes from Chrono visual sha… |
| 2026-12-24 22:53:18 | [Chrono.Net.Samples](https://www.nuget.org/packages/Chrono.Net.Samples) | 0.1.0 | Gravicode Studios (led by Kan… | Ready-to-run Chrono.Net sample scenes (mechanisms, contacts, robotics, FEA, veh… |
| 2026-12-24 22:53:19 | [Chrono.Net.Templates](https://www.nuget.org/packages/Chrono.Net.Templates) | 0.1.0 | Gravicode Studios (led by Kan… | dotnet new templates for Chrono.Net: console simulation (chrono-console), Avalo… |
| 2026-12-24 22:54:43 | [AotValidation.Bridge](https://www.nuget.org/packages/AotValidation.Bridge) | 0.2.2 | AotValidation Contributors | Optional drop-in compatibility bridge enabling existing FluentValidation-namesp… |
| 2026-12-24 23:09:11 | [AppUp.Bitbucket](https://www.nuget.org/packages/AppUp.Bitbucket) | 3.0.0 | LyuVV | Bitbucket Cloud update source provider for AppUp (repository tags and downloads… |
| 2026-12-24 23:09:12 | [AppUp.Gitee](https://www.nuget.org/packages/AppUp.Gitee) | 3.0.0 | LyuVV | Gitee Releases update source provider for AppUp. |
| 2026-12-24 23:09:13 | [AppUp.GitHub](https://www.nuget.org/packages/AppUp.GitHub) | 3.0.0 | LyuVV | GitHub Releases update source provider for AppUp. |
| 2026-12-24 23:09:14 | [AppUp.GitLab](https://www.nuget.org/packages/AppUp.GitLab) | 3.0.0 | LyuVV | GitLab Releases update source provider for AppUp. |
| 2026-12-24 23:09:15 | [AppUp.GitVerse](https://www.nuget.org/packages/AppUp.GitVerse) | 3.0.0 | LyuVV | GitVerse Releases update source provider for AppUp. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
