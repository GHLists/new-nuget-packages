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

## Latest list — 2026-12-09 18:22 UTC

New packages created between 2026-12-09 17:19 UTC and 2026-12-09 18:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T18-22-58-388294Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 17:22:53 | [Kernelward](https://www.nuget.org/packages/Kernelward) | 0.1.0 | jay-tank | Static analyzer that flags .NET Semantic Kernel / Azure OpenAI chat-completion… |
| 2026-12-09 17:40:18 | [Varify](https://www.nuget.org/packages/Varify) | 0.1.0 | Varify Software GmbH | Server-side A/B testing with Varify: loads a team's experiments, assigns visito… |
| 2026-12-09 17:40:18 | [Varify.AspNetCore](https://www.nuget.org/packages/Varify.AspNetCore) | 0.1.0 | Varify Software GmbH | Server-side A/B testing with Varify for ASP.NET Core. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
