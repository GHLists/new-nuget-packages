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

## Latest list — 2026-12-08 16:18 UTC

New packages created between 2026-12-08 15:19 UTC and 2026-12-08 16:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T16-18-48-504673Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 15:26:37 | [StudentMathLib_Khodorenkov2026](https://www.nuget.org/packages/StudentMathLib_Khodorenkov2026) | 1.0.0 | Khodorenkov | Учебный пакет для лабораторной работы 5 |
| 2026-12-08 15:28:53 | [C-Sharp-V.CawdAnalyzer-Debug](https://www.nuget.org/packages/C-Sharp-V.CawdAnalyzer-Debug) | 1.1.1 | David Le Bansais | The C#V Contract Analysis With Dafny Analyzer. |
| 2026-12-08 15:28:55 | [C-Sharp-V.CawdAnalyzer](https://www.nuget.org/packages/C-Sharp-V.CawdAnalyzer) | 1.1.1 | David Le Bansais | The C#V Contract Analysis With Dafny Analyzer. |
| 2026-12-08 15:34:23 | [Blattkern](https://www.nuget.org/packages/Blattkern) | 0.2.0 | Dariusz Parys | Dependency-free .NET 10 PDF library for embedded files, PDF/A-3 associated file… |
| 2026-12-08 15:36:29 | [Helix.Core](https://www.nuget.org/packages/Helix.Core) | 1.0.0 | Helix | CQRS propio: commands, queries, domain events, decorators (validación y logging… |
| 2026-12-08 15:46:23 | [C-Sharp-V.Verification-Debug](https://www.nuget.org/packages/C-Sharp-V.Verification-Debug) | 1.2.1 | David Le Bansais | Adds the C#V contract verification to the build of a project. |
| 2026-12-08 15:46:25 | [C-Sharp-V.Verification](https://www.nuget.org/packages/C-Sharp-V.Verification) | 1.2.1 | David Le Bansais | Adds the C#V contract verification to the build of a project. |
| 2026-12-08 15:46:54 | [ParoIT.Atapi](https://www.nuget.org/packages/ParoIT.Atapi) | 1.6.0 | Mark Smith,paro IT GmbH | Managed .NET wrapper for the Windows Telephony API (TAPI 2.x). Maintained fork… |
| 2026-12-08 15:49:14 | [Raitung.Validation.Pdf](https://www.nuget.org/packages/Raitung.Validation.Pdf) | 1.0.0 | Dariusz Parys | Validation of EN 16931 e-invoices embedded in hybrid PDFs (Factur-X, ZUGFeRD, X… |
| 2026-12-08 15:49:15 | [Raitung.Schematron](https://www.nuget.org/packages/Raitung.Schematron) | 1.0.0 | Dariusz Parys | A Schematron engine with an XPath 2.0 subset for .NET, without third-party depe… |
| 2026-12-08 15:49:15 | [Raitung.Ubl](https://www.nuget.org/packages/Raitung.Ubl) | 1.0.0 | Dariusz Parys | EN 16931 e-invoices for .NET in OASIS UBL 2.1: writer and reader for Invoice an… |
| 2026-12-08 15:49:15 | [Raitung](https://www.nuget.org/packages/Raitung) | 1.0.0 | Dariusz Parys | EN 16931 e-invoices for .NET: semantic model, totals calculation, CII (Factur-X… |
| 2026-12-08 15:49:16 | [Raitung.Validation](https://www.nuget.org/packages/Raitung.Validation) | 1.0.0 | Dariusz Parys | Validation of EN 16931 e-invoices for .NET: XSD plus the official Schematron ru… |
| 2026-12-08 15:49:16 | [Raitung.Pdf](https://www.nuget.org/packages/Raitung.Pdf) | 1.0.0 | Dariusz Parys | Factur-X / ZUGFeRD hybrid invoices for .NET: embeds EN 16931 CII XML into an ex… |
| 2026-12-08 15:57:57 | [Takenet.Iris.Messaging.Payment](https://www.nuget.org/packages/Takenet.Iris.Messaging.Payment) | 0.6.2 | Take Blip | Iris messaging Payment data types package |
| 2026-12-08 15:58:40 | [CleanArch.Cli](https://www.nuget.org/packages/CleanArch.Cli) | 10.0.0 | Pierre-MarieMarchio | The tool a project generated from the CleanArch.WebApi.Templates package pins a… |
| 2026-12-08 16:05:18 | [Enigma-Blink](https://www.nuget.org/packages/Enigma-Blink) | 1.0.0 | Blink.Enigma | Blink templates for the Enigma web framework |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
