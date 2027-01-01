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

## Latest list — 2027-01-01 05:18 UTC

New packages created between 2027-01-01 04:20 UTC and 2027-01-01 05:18 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T05-18-47-231205Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 04:25:36 | [Testwalk.any](https://www.nuget.org/packages/Testwalk.any) | 0.9.0 | Standard Beagle | A test runner for any language that runs the tests likeliest to fail first, rep… |
| 2027-01-01 04:25:37 | [Testwalk.linux-arm64](https://www.nuget.org/packages/Testwalk.linux-arm64) | 0.9.0 | Standard Beagle | A test runner for any language that runs the tests likeliest to fail first, rep… |
| 2027-01-01 04:25:39 | [Testwalk.linux-musl-arm64](https://www.nuget.org/packages/Testwalk.linux-musl-arm64) | 0.9.0 | Standard Beagle | A test runner for any language that runs the tests likeliest to fail first, rep… |
| 2027-01-01 04:25:40 | [Testwalk.linux-musl-x64](https://www.nuget.org/packages/Testwalk.linux-musl-x64) | 0.9.0 | Standard Beagle | A test runner for any language that runs the tests likeliest to fail first, rep… |
| 2027-01-01 04:25:42 | [Testwalk.linux-x64](https://www.nuget.org/packages/Testwalk.linux-x64) | 0.9.0 | Standard Beagle | A test runner for any language that runs the tests likeliest to fail first, rep… |
| 2027-01-01 04:25:43 | [Testwalk.osx-arm64](https://www.nuget.org/packages/Testwalk.osx-arm64) | 0.9.0 | Standard Beagle | A test runner for any language that runs the tests likeliest to fail first, rep… |
| 2027-01-01 04:35:05 | [Decionis.VerifyingProvider](https://www.nuget.org/packages/Decionis.VerifyingProvider) | 0.1.0 | Decionis, Inc. | An independent .NET implementation of the Verifying Provider Profile (agent-saf… |
| 2027-01-01 04:44:51 | [PowerVerse360.Xrm.UserAccessInspector](https://www.nuget.org/packages/PowerVerse360.Xrm.UserAccessInspector) | 1.0.0 | Mohsin Ali | User Access Inspector is an XrmToolBox tool that simplifies Dataverse user acce… |
| 2027-01-01 04:47:59 | [Taskferry.Templates](https://www.nuget.org/packages/Taskferry.Templates) | 0.2.0 | redd34 | dotnet new templates for calling async Rust from C# with Taskferry: a console a… |
| 2027-01-01 05:09:50 | [GeometryRecognition.Contracts](https://www.nuget.org/packages/GeometryRecognition.Contracts) | 0.2.0 | CJKmkp | Versioned request and response contracts for GeometryRecognition integrations. |
| 2027-01-01 05:09:52 | [GeometryRecognition.Wpf](https://www.nuget.org/packages/GeometryRecognition.Wpf) | 0.2.0 | CJKmkp | WPF InkCanvas Stroke adapter for GeometryRecognition, preserving pressure and s… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
