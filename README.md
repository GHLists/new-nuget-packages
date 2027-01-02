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

## Latest list — 2027-01-02 18:22 UTC

New packages created between 2027-01-02 17:21 UTC and 2027-01-02 18:22 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T18-22-22-58772Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 17:27:56 | [TotpAuthSharp.Core](https://www.nuget.org/packages/TotpAuthSharp.Core) | 3.3.0 | SmithSoftStudios | TOTP codes, keys, recovery codes and setup links, without QR code images or nat… |
| 2027-01-02 17:27:57 | [TotpAuthSharp.FeatherQR](https://www.nuget.org/packages/TotpAuthSharp.FeatherQR) | 3.3.0 | SmithSoftStudios | TOTP authentication with PNG and SVG QR codes and no native libraries: TotpAuth… |
| 2027-01-02 17:27:58 | [TotpAuthSharp.ZXing](https://www.nuget.org/packages/TotpAuthSharp.ZXing) | 3.3.0 | SmithSoftStudios | TOTP authentication with PNG QR codes from ZXing.Net and no native libraries: T… |
| 2027-01-02 17:29:31 | [AspDeck.Snippers.Harsh](https://www.nuget.org/packages/AspDeck.Snippers.Harsh) | 0.8.0 | AspDeck.Snippers | The rules of AspDeck for the style of an app and its routes. Breaking one fails… |
| 2027-01-02 17:29:33 | [AspDeck.Snippers.Tolerant](https://www.nuget.org/packages/AspDeck.Snippers.Tolerant) | 0.8.0 | AspDeck.Snippers | The rules of AspDeck for the style of an app and its routes. Breaking one is a… |
| 2027-01-02 17:29:34 | [AspDeck.Templates](https://www.nuget.org/packages/AspDeck.Templates) | 0.8.0 | AspDeck.Templates | dotnet new aspdeck-agents adds an AGENTS.md to a project. It tells a coding age… |
| 2027-01-02 17:41:37 | [Xlinx](https://www.nuget.org/packages/Xlinx) | 0.4.0 | The xlinx authors | The xlinx protocol for a device and for an app, as state machines without a net… |
| 2027-01-02 17:41:37 | [Xlinx.Driver](https://www.nuget.org/packages/Xlinx.Driver) | 0.4.0 | The xlinx authors | Makes xlinx devices out of hardware that doesn't speak xlinx |
| 2027-01-02 17:41:38 | [Xlinx.Mqtt](https://www.nuget.org/packages/Xlinx.Mqtt) | 0.4.0 | The xlinx authors | Brings an xlinx device or app to a broker |
| 2027-01-02 17:58:35 | [Fuaran.DB.SchemaChange](https://www.nuget.org/packages/Fuaran.DB.SchemaChange) | 0.12.0 | Andrew J. Willshire | Fuaran.DB.SchemaChange — a schema change planned as data, with the effect of ev… |
| 2027-01-02 17:58:37 | [Fuaran.DB.Store](https://www.nuget.org/packages/Fuaran.DB.Store) | 0.12.0 | Andrew J. Willshire | Fuaran.DB.Store — a stream store over PostgreSQL and SQL Server, meeting the Fu… |
| 2027-01-02 17:59:28 | [ihui.ai](https://www.nuget.org/packages/ihui.ai) | 0.1.0 | IHUI AI | IHUI AI .NET SDK for integrating with the IHUI AI Agent platform. |
| 2027-01-02 18:02:47 | [HandyAgentFramework.Reranking](https://www.nuget.org/packages/HandyAgentFramework.Reranking) | 1.0.0 | HandyAgentFramework.Reranking | Package Description |
| 2027-01-02 18:06:23 | [Yotei.Tools.NStd20](https://www.nuget.org/packages/Yotei.Tools.NStd20) | 0.8.0 | mbarbac@hotmail.com | Yotei Common Tools for NET Standard 2.0 environments. |
| 2027-01-02 18:09:30 | [Muzzle.Maui](https://www.nuget.org/packages/Muzzle.Maui) | 0.1.0 | Mr. Squirrely | Muzzle for .NET MAUI: the cozy, pastel design system of Muzzle.Theme for mobile… |
| 2027-01-02 18:10:05 | [Atomtick.RoslynAnalyzer](https://www.nuget.org/packages/Atomtick.RoslynAnalyzer) | 1.0.0 | Atomtick.RoslynAnalyzer | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
