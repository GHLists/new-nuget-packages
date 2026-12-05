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

## Latest list — 2026-12-05 00:19 UTC

New packages created between 2026-12-04 23:19 UTC and 2026-12-05 00:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T00-19-13-998131Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 23:35:35 | [EtherSharp.EFCore.Postgres](https://www.nuget.org/packages/EtherSharp.EFCore.Postgres) | 1.0.4 | Playwo | Entity Framework Core PostgreSQL integration for EtherSharp. |
| 2026-12-04 23:39:14 | [RecursiveAI.OnePdf.Html](https://www.nuget.org/packages/RecursiveAI.OnePdf.Html) | 1.0.0 | Recursive AI, LLC | Converts PDF files to HTML in .NET: reflowing semantic HTML or fixed-layout HTM… |
| 2026-12-04 23:39:16 | [RecursiveAI.OnePdf.Html.Ocr](https://www.nuget.org/packages/RecursiveAI.OnePdf.Html.Ocr) | 1.0.0 | Recursive AI, LLC | A text source for RecursiveAI.OnePdf.Html that supplies recognised text for sca… |
| 2026-12-04 23:39:18 | [RecursiveAI.OnePdf.Html.Render](https://www.nuget.org/packages/RecursiveAI.OnePdf.Html.Render) | 1.0.0 | Recursive AI, LLC | Converts HTML to PDF in .NET: a string, file, stream or URL in, a tagged PDF ou… |
| 2026-12-04 23:45:16 | [Atc.Wpf.AppVersion](https://www.nuget.org/packages/Atc.Wpf.AppVersion) | 5.1.0 | atc-net | Everything about a WPF application's version: a SemVer-aware version, an update… |
| 2026-12-04 23:47:57 | [RecursiveAI.OnePdf.Html.Tool.any](https://www.nuget.org/packages/RecursiveAI.OnePdf.Html.Tool.any) | 1.0.0 | Recursive AI, LLC | Command-line converter between PDF and HTML: onepdf-html in.pdf -o out.html (re… |
| 2026-12-04 23:48:01 | [RecursiveAI.OnePdf.Html.Tool.linux-arm64](https://www.nuget.org/packages/RecursiveAI.OnePdf.Html.Tool.linux-arm64) | 1.0.0 | Recursive AI, LLC | Command-line converter between PDF and HTML: onepdf-html in.pdf -o out.html (re… |
| 2026-12-04 23:48:06 | [RecursiveAI.OnePdf.Html.Tool.linux-x64](https://www.nuget.org/packages/RecursiveAI.OnePdf.Html.Tool.linux-x64) | 1.0.0 | Recursive AI, LLC | Command-line converter between PDF and HTML: onepdf-html in.pdf -o out.html (re… |
| 2026-12-04 23:48:09 | [RecursiveAI.OnePdf.Html.Tool.osx-arm64](https://www.nuget.org/packages/RecursiveAI.OnePdf.Html.Tool.osx-arm64) | 1.0.0 | Recursive AI, LLC | Command-line converter between PDF and HTML: onepdf-html in.pdf -o out.html (re… |
| 2026-12-04 23:48:13 | [RecursiveAI.OnePdf.Html.Tool.win-x64](https://www.nuget.org/packages/RecursiveAI.OnePdf.Html.Tool.win-x64) | 1.0.0 | Recursive AI, LLC | Command-line converter between PDF and HTML: onepdf-html in.pdf -o out.html (re… |
| 2026-12-04 23:48:13 | [RecursiveAI.OnePdf.Html.Tool](https://www.nuget.org/packages/RecursiveAI.OnePdf.Html.Tool) | 1.0.0 | Recursive AI, LLC | Command-line converter between PDF and HTML: onepdf-html in.pdf -o out.html (re… |
| 2026-12-04 23:56:09 | [DataFenceOutputGuard](https://www.nuget.org/packages/DataFenceOutputGuard) | 1.0.1 | DataFence | Free .NET component for AI and LLM applications. OutputGuard inspects and sanit… |
| 2026-12-05 00:07:51 | [Novolis.Security.OAuth.Client](https://www.nuget.org/packages/Novolis.Security.OAuth.Client) | 2027.0.0.66 | Novolis | Closed DI registration for outbound Novolis OAuth resource clients. Not a gener… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
