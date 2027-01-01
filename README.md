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

## Latest list — 2027-01-01 06:21 UTC

New packages created between 2027-01-01 05:18 UTC and 2027-01-01 06:21 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T06-21-59-266323Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 05:40:17 | [Sora.Sdk](https://www.nuget.org/packages/Sora.Sdk) | 0.1.0 | Sora contributors | MSBuild SDK for the Sora programming language: compile .sora sources to .NET as… |
| 2027-01-01 05:41:13 | [Sora.Templates](https://www.nuget.org/packages/Sora.Templates) | 0.1.0 | Sora contributors | dotnet new templates for the Sora programming language (sora-console, sora-clas… |
| 2027-01-01 05:55:50 | [EdgeMem](https://www.nuget.org/packages/EdgeMem) | 0.1.0 | edge-mem contributors | Lightweight, zero-LLM, CPU-first embedded agent memory library powered by a Rus… |
| 2027-01-01 06:01:34 | [XenoAtom.Drawing.Metal](https://www.nuget.org/packages/XenoAtom.Drawing.Metal) | 0.9.0 | Alexandre Mutel | Draws the pictures of XenoAtom.Drawing on the GPU with Metal, on Apple silicon.… |
| 2027-01-01 06:14:04 | [Tweed](https://www.nuget.org/packages/Tweed) | 1.0.0 | Qulane Creative Solutions Inc. | Tailored data access for your database. Tweed weaves your stored procedures, ta… |
| 2027-01-01 06:14:06 | [Tweed.Cli](https://www.nuget.org/packages/Tweed.Cli) | 1.0.0 | Qulane Creative Solutions Inc. | The tweed command: generates C# from SQL Server stored procedures, tables, view… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
