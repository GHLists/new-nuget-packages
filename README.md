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

## Latest list — 2027-01-01 00:19 UTC

New packages created between 2026-12-31 23:22 UTC and 2027-01-01 00:19 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T00-19-39-576116Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 23:48:55 | [StarryLive](https://www.nuget.org/packages/StarryLive) | 0.4.0 | iron-water | Cross-platform copy-on-write cloning, directory sync and content storage for .N… |
| 2026-12-31 23:49:35 | [StarryLive.Store](https://www.nuget.org/packages/StarryLive.Store) | 0.4.0 | iron-water | Store v4 project states, atomic references, logical edits, delta composition an… |
| 2026-12-31 23:49:57 | [BarcoderX.Licensing.Cli](https://www.nuget.org/packages/BarcoderX.Licensing.Cli) | 1.1.0 | P4 Software | bx-license: the command-line tool that shows a BarcoderX license, checks a lice… |
| 2026-12-31 23:51:23 | [OBaseAdminPages](https://www.nuget.org/packages/OBaseAdminPages) | 27.0.40 | Oesam Technology | The admin pages that every OBase admin portal shows (AdminCP, OBaseHub Factory)… |
| 2026-12-31 23:55:04 | [ContextEncDec.ApexPack](https://www.nuget.org/packages/ContextEncDec.ApexPack) | 0.1.2 | AloneCraft | ContextEncDec を ApexPack のメンバーで使うための部品 |
| 2026-12-31 23:57:39 | [BarcoderX.AspNetCore](https://www.nuget.org/packages/BarcoderX.AspNetCore) | 1.1.0 | P4 Software | The server side of the BarcoderX web label editor, for your own ASP.NET Core ap… |
| 2026-12-31 23:58:39 | [BarcoderX](https://www.nuget.org/packages/BarcoderX) | 1.1.0 | P4 Software | The BarcoderX label and barcode SDK: draws labels from a template as pictures (… |
| 2027-01-01 00:03:20 | [Diagramma.Blazor](https://www.nuget.org/packages/Diagramma.Blazor) | 0.1.0 | trackd | A Blazor component for Mermaid diagrams. Give it Mermaid text or a diagram buil… |
| 2027-01-01 00:03:21 | [Diagramma.Cli](https://www.nuget.org/packages/Diagramma.Cli) | 0.1.0 | trackd | The diagramma command: draws Mermaid files and the diagrams in Markdown as SVG,… |
| 2027-01-01 00:03:22 | [Diagramma.Markdig](https://www.nuget.org/packages/Diagramma.Markdig) | 0.1.0 | trackd | Draws the Mermaid diagrams in your Markdown as SVG while Markdig writes the HTM… |
| 2027-01-01 00:03:23 | [Diagramma.EntityFrameworkCore](https://www.nuget.org/packages/Diagramma.EntityFrameworkCore) | 0.1.0 | trackd | Turns your Entity Framework Core model into an entity relationship diagram, as… |
| 2027-01-01 00:03:23 | [Diagramma.Editor](https://www.nuget.org/packages/Diagramma.Editor) | 0.1.0 | trackd | Read and change Mermaid diagrams from code. Find each element and its place in… |
| 2027-01-01 00:03:24 | [Diagramma](https://www.nuget.org/packages/Diagramma) | 0.1.0 | trackd | Mermaid diagrams in .NET, as SVG, PNG or terminal output. Draw Mermaid text or… |
| 2027-01-01 00:06:51 | [ClearUI-TagHelpers](https://www.nuget.org/packages/ClearUI-TagHelpers) | 1.0.3 | Phil Bird | Razor Tag Helpers for use with ClearUI Vue Components |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
