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

## Latest list — 2026-12-01 09:22 UTC

New packages created between 2026-12-01 08:22 UTC and 2026-12-01 09:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T09-22-41-082107Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 08:29:09 | [ND.FW.Observability](https://www.nuget.org/packages/ND.FW.Observability) | 0.0.11 | NDApplicationFrameworkTeam | Version: 0.0.11 Added: - Ambient log context via new INDLogContextAccessor / ND… |
| 2026-12-01 08:32:11 | [XCode.Presto](https://www.nuget.org/packages/XCode.Presto) | 11.25.2026.1201 | 新生命开发团队 | Provides Presto and Trino database driver integration and SQL dialect support f… |
| 2026-12-01 08:32:21 | [XCode.TDengine](https://www.nuget.org/packages/XCode.TDengine) | 11.25.2026.1201 | 新生命开发团队 | Provides TDengine database driver integration and SQL dialect support for XCode… |
| 2026-12-01 08:34:19 | [ApeFree.PyramidMenu](https://www.nuget.org/packages/ApeFree.PyramidMenu) | 2.0.0 | GuijieLi | A lightweight, decoupled hierarchical text menu and navigation state machine en… |
| 2026-12-01 08:34:27 | [ApeFree.PyramidMenu.Visual.Forms](https://www.nuget.org/packages/ApeFree.PyramidMenu.Visual.Forms) | 2.0.0 | GuijieLi | Windows Forms visual controls and Cake2D-powered rendering for ApeFree.PyramidM… |
| 2026-12-01 08:43:47 | [Fajfield.EInvoice](https://www.nuget.org/packages/Fajfield.EInvoice) | 0.1.0 | Fajfield | Build, check and read UAE e-invoices (Peppol PINT AE, UBL 2.1) from .NET. Plain… |
| 2026-12-01 08:48:53 | [TesseractOCR.Barcodes](https://www.nuget.org/packages/TesseractOCR.Barcodes) | 1.0.0 | Kees van Spelde | Barcode reading and hOCR integration for TesseractOCR using ZXing.Net. |
| 2026-12-01 08:52:33 | [TcHmiVirtualCursor](https://www.nuget.org/packages/TcHmiVirtualCursor) | 1.1.0 | Abdullah Omar | TwinCAT HMI control: a D-pad that moves a virtual mouse cursor over the HMI. Ho… |
| 2026-12-01 08:55:08 | [SverigeId](https://www.nuget.org/packages/SverigeId) | 0.0.2 | SverigeId | Unofficial SverigeID client library (under development). Not affiliated with or… |
| 2026-12-01 08:55:33 | [com.IvanMurzak.McpPlugin.Rql](https://www.nuget.org/packages/com.IvanMurzak.McpPlugin.Rql) | 9.0.0 | Ivan Murzak | RQL as the value layer of McpPlugin tools: argument types described, arguments… |
| 2026-12-01 09:01:27 | [Reglet.Ods](https://www.nuget.org/packages/Reglet.Ods) | 1.9.0 | Maik Rehder | ODS (OpenDocument Spreadsheet, LibreOffice Calc) workbook writer and reader for… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
