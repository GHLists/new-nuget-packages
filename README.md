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

## Latest list — 2026-12-22 05:20 UTC

New packages created between 2026-12-22 04:19 UTC and 2026-12-22 05:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T05-20-46-293589Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 04:20:28 | [Meadowlark.Foundation.Http](https://www.nuget.org/packages/Meadowlark.Foundation.Http) | 0.21.0 | Meadowlark Software | Typed HTTP clients for third-party sources, with a User-Agent that names a cont… |
| 2026-12-22 04:44:42 | [Modelwright.Tool](https://www.nuget.org/packages/Modelwright.Tool) | 1.3.0 | Ahsan Ullah | dotnet tool for Modelwright: builds a project, finds its IModelwrightSetup and… |
| 2026-12-22 04:46:33 | [DngSharp.Dng.Sdk.Gpu](https://www.nuget.org/packages/DngSharp.Dng.Sdk.Gpu) | 0.2.2 | dng-net contributors | ILGPU (CUDA / OpenCL / CPU) back-end for the DngSharp.Dng.Sdk render pipeline:… |
| 2026-12-22 04:55:51 | [dotrack-plugin-mirror](https://www.nuget.org/packages/dotrack-plugin-mirror) | 0.2.4 | Dotrack | Cross-network CLI command mirroring plugin for Dotrack (mirror up, join, hosts,… |
| 2026-12-22 04:59:54 | [RecaptchaWrapper.Swift.iOS](https://www.nuget.org/packages/RecaptchaWrapper.Swift.iOS) | 1.0.0 | Jinang Shah | .NET for iOS and .NET MAUI bindings for the Google reCAPTCHA Enterprise iOS SDK… |
| 2026-12-22 05:00:06 | [IoNepal.NepaliDate.WinForms](https://www.nuget.org/packages/IoNepal.NepaliDate.WinForms) | 1.0.0 | Jyotis Patro | Bikram Sambat (Nepali) date pickers for Windows Forms by Jyotis Patro (ionepal.… |
| 2026-12-22 05:00:07 | [IoNepal.NepaliDate.Wpf](https://www.nuget.org/packages/IoNepal.NepaliDate.Wpf) | 1.0.0 | Jyotis Patro | Bikram Sambat (Nepali) date pickers for WPF by Jyotis Patro (ionepal.com): Nepa… |
| 2026-12-22 05:00:09 | [IoNepal.NepaliDate.Blazor](https://www.nuget.org/packages/IoNepal.NepaliDate.Blazor) | 1.0.0 | Jyotis Patro | Bikram Sambat (Nepali) date pickers for Blazor by Jyotis Patro (ionepal.com): N… |
| 2026-12-22 05:00:10 | [IoNepal.NepaliDate.Maui](https://www.nuget.org/packages/IoNepal.NepaliDate.Maui) | 1.0.0 | Jyotis Patro | Bikram Sambat (Nepali) date pickers for .NET MAUI (Android, iOS, Mac Catalyst,… |
| 2026-12-22 05:01:02 | [CreateTanks](https://www.nuget.org/packages/CreateTanks) | 0.0.1 | Grakovich | This is just a practice session for sending libraries. |
| 2026-12-22 05:02:16 | [Ivyware.Msgcore](https://www.nuget.org/packages/Ivyware.Msgcore) | 4.2.1 | Ivyware Pty Ltd | Structured message store for native Windows projects: headers, import library a… |
| 2026-12-22 05:02:29 | [Ivyware.TargetCore](https://www.nuget.org/packages/Ivyware.TargetCore) | 3.18.0 | Ivyware Pty Ltd | Message-routing kernel for native Windows projects: hubs, routing and transport… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
