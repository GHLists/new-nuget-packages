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

## Latest list — 2026-12-27 22:19 UTC

New packages created between 2026-12-27 21:19 UTC and 2026-12-27 22:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T22-19-11-668294Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 21:25:29 | [Sanet.SharpGate](https://www.nuget.org/packages/Sanet.SharpGate) | 0.1.0 | Anton Makarevich | Diff-scoped .NET analyzer and style gate. Runs dotnet format analyzers/style an… |
| 2026-12-27 21:30:17 | [WhiteLightRising.Foundry.Desktop](https://www.nuget.org/packages/WhiteLightRising.Foundry.Desktop) | 0.2.0 | Stu Smith | The shared look, splash screen, launch screen and common windows of the Foundry… |
| 2026-12-27 21:40:49 | [ExcelGen](https://www.nuget.org/packages/ExcelGen) | 1.0.0 | RVerheggen | Source generator that turns annotated C# classes and records into fast, strongl… |
| 2026-12-27 21:47:02 | [Dvali.Orm](https://www.nuget.org/packages/Dvali.Orm) | 1.0.0 | Daviti Dvali | Core of Dvali.Orm, a lightweight async ORM for .NET with a typed, SQL-like quer… |
| 2026-12-27 21:48:06 | [BitLakeLab.Cav.Runtime](https://www.nuget.org/packages/BitLakeLab.Cav.Runtime) | 0.3.0 | Bit Lake Lab | The CAV Runtime for .NET: AI models on the user's own machine. Models named by… |
| 2026-12-27 21:54:45 | [Vemento.Health](https://www.nuget.org/packages/Vemento.Health) | 1.0.0 | Vemento | Health endpoints for ASP.NET Core APIs: an open /health with only a status, and… |
| 2026-12-27 21:56:32 | [AvaloniaCrt](https://www.nuget.org/packages/AvaloniaCrt) | 0.1.0 | Chris Stone | A CRT shader effect for Avalonia applications and SkiaSharp that simulates how… |
| 2026-12-27 21:56:33 | [AvaloniaCrt.Avalonia11](https://www.nuget.org/packages/AvaloniaCrt.Avalonia11) | 0.1.0 | Chris Stone | A CRT shader effect for Avalonia applications and SkiaSharp that simulates how… |
| 2026-12-27 21:56:34 | [AvaloniaCrt.Skia](https://www.nuget.org/packages/AvaloniaCrt.Skia) | 0.1.0 | Chris Stone | A CRT shader effect for Avalonia applications and SkiaSharp that simulates how… |
| 2026-12-27 22:00:05 | [Keboo.SourceWeaver.Templates](https://www.nuget.org/packages/Keboo.SourceWeaver.Templates) | 0.0.2 | Keboo | Scaffold a C# project using the Keboo.SourceWeaver SDK. |
| 2026-12-27 22:00:14 | [PdfPinata.ImagePastel](https://www.nuget.org/packages/PdfPinata.ImagePastel) | 0.7.0 | Stefan Steiger and Contributo… | PinataLabs.ImagePastel imaging and font backend for PdfPinata. Provides ImageSh… |
| 2026-12-27 22:00:15 | [PdfPinata.Rendering.ImagePastel](https://www.nuget.org/packages/PdfPinata.Rendering.ImagePastel) | 0.7.0 | Stefan Steiger and Contributo… | ICC colour management, JPEG 2000 decoding and exact CMYK JPEG inks for PdfPinat… |
| 2026-12-27 22:00:15 | [PdfPinata.Rendering.Skia](https://www.nuget.org/packages/PdfPinata.Rendering.Skia) | 0.7.0 | Stefan Steiger and Contributo… | Draws the pages of an existing PDF onto a SkiaSharp canvas, picture, bitmap or… |
| 2026-12-27 22:03:18 | [Dvali.Orm.SqlServer](https://www.nuget.org/packages/Dvali.Orm.SqlServer) | 1.0.0 | Daviti Dvali | SQL Server provider for Dvali.Orm, a lightweight async ORM for .NET with a type… |
| 2026-12-27 22:04:20 | [Dvali.Orm.PostgreSql](https://www.nuget.org/packages/Dvali.Orm.PostgreSql) | 1.0.0 | Daviti Dvali | PostgreSQL provider for Dvali.Orm, a lightweight async ORM for .NET with a type… |
| 2026-12-27 22:06:23 | [OSK.Petra.Abilities](https://www.nuget.org/packages/OSK.Petra.Abilities) | 0.1.1 | BlankDev117 | Provides an engine-agnostic system for executing abilities and tracking the eff… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
