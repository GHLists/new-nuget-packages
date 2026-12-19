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

## Latest list — 2026-12-19 06:22 UTC

New packages created between 2026-12-19 05:19 UTC and 2026-12-19 06:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T06-22-34-195576Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 05:24:53 | [Cynosura.IdentityServer](https://www.nuget.org/packages/Cynosura.IdentityServer) | 0.6.0 | Vassily Ivanov | Cynosura IdentityServer helpers |
| 2026-12-19 05:32:32 | [ValidadoresBR](https://www.nuget.org/packages/ValidadoresBR) | 1.0.0 | Williamson | Validadores brasileiros em C# sem dependências: CPF, CNPJ (inclusive o novo CNP… |
| 2026-12-19 05:41:41 | [Litsea](https://www.nuget.org/packages/Litsea) | 0.18.0 | Minoru Osuka | .NET binding for Litsea, a compact word segmenter and part-of-speech tagger wit… |
| 2026-12-19 05:45:42 | [Wenczeslaw.HelixToolkit.Avalonia.SharpDX](https://www.nuget.org/packages/Wenczeslaw.HelixToolkit.Avalonia.SharpDX) | 3.1.2 | JeremyAnsel, Lunci, objo, Wen… | Unofficial Avalonia 12 (12.0.0+) port of HelixToolkit.Avalonia.SharpDX based on… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
