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

## Latest list — 2026-12-02 17:21 UTC

New packages created between 2026-12-02 16:21 UTC and 2026-12-02 17:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T17-21-52-194362Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 16:31:03 | [Fuju.WebView.WPE](https://www.nuget.org/packages/Fuju.WebView.WPE) | 2.54.4 | Fuju contributors | WPE WebKit for Fuju.WebView on Linux, carried with the application: the engine… |
| 2026-12-02 16:31:45 | [PactNet.Extensions.Grpc](https://www.nuget.org/packages/PactNet.Extensions.Grpc) | 0.1.0 | Pact Foundation,Max Lancaster | gRPC consumer contract testing with PactNet and the Pact protobuf plugin. |
| 2026-12-02 16:34:56 | [ParlotJsoncParser](https://www.nuget.org/packages/ParlotJsoncParser) | 2026.1203.131.39 | JavaCommons,Gemini(Google Lar… | ParlotJsoncParser Library |
| 2026-12-02 16:35:20 | [Metapsi.JsonSerializer](https://www.nuget.org/packages/Metapsi.JsonSerializer) | 0.69.0 | qwebsolutions.eu | Abstraction for the Metapsi JSON Serializer |
| 2026-12-02 16:39:41 | [Zenze.Orm.Sqlite](https://www.nuget.org/packages/Zenze.Orm.Sqlite) | 0.5.0 | Luca Pasquini | The crudder extensions of Zenze for SQLite: update that skips the refused rows… |
| 2026-12-02 16:39:44 | [Zenze.Orm.PostgreSql](https://www.nuget.org/packages/Zenze.Orm.PostgreSql) | 0.5.0 | Luca Pasquini | The crudder extensions of Zenze for PostgreSQL: BulkCopyAsync, which loads enti… |
| 2026-12-02 16:39:59 | [Zenze.Orm.MySql](https://www.nuget.org/packages/Zenze.Orm.MySql) | 0.5.0 | Luca Pasquini | The crudder extensions of Zenze for MySQL and MariaDB: update and delete that s… |
| 2026-12-02 16:44:56 | [Platform.Maui.Web.Templates](https://www.nuget.org/packages/Platform.Maui.Web.Templates) | 0.8.0-beta1 | aritchie,redth | dotnet new templates for Platform.Maui.Web: maui-browser (a .NET MAUI single pr… |
| 2026-12-02 16:44:56 | [Platform.Maui.Web.Sdk](https://www.nuget.org/packages/Platform.Maui.Web.Sdk) | 0.8.0-beta1 | aritchie,redth | MSBuild SDK for .NET MAUI single projects that also target the browser (net11.0… |
| 2026-12-02 16:57:24 | [SmartSolrSchema.SC105](https://www.nuget.org/packages/SmartSolrSchema.SC105) | 2.0.0 | Mark Gibbons | Smart Solr Schema Populate Module for Sitecore 10.5 (Solr 10). Extends the Site… |
| 2026-12-02 17:02:45 | [BPS.Canvario](https://www.nuget.org/packages/BPS.Canvario) | 0.1.0 | BPS | Turns a small JSON recipe into one self-contained HTML report page (charts, til… |
| 2026-12-02 17:03:43 | [BPS.Canvario.Tool](https://www.nuget.org/packages/BPS.Canvario.Tool) | 0.1.0 | BPS | canvasctl: check a Canvario report recipe, draw it to an HTML page, print the s… |
| 2026-12-02 17:08:53 | [HorusStudio.DotMotion.Maui.Core](https://www.nuget.org/packages/HorusStudio.DotMotion.Maui.Core) | 1.0.0 | Horus Studio | Shared rendering contracts and registration for DotMotion effects on .NET MAUI.… |
| 2026-12-02 17:08:54 | [HorusStudio.DotMotion.Maui.SkiaSharp](https://www.nuget.org/packages/HorusStudio.DotMotion.Maui.SkiaSharp) | 1.0.0 | Horus Studio | Direct SkiaSharp rendering connector for DotMotion effects on .NET MAUI iOS and… |
| 2026-12-02 17:08:55 | [HorusStudio.DotMotion.Maui.DrawnUI](https://www.nuget.org/packages/HorusStudio.DotMotion.Maui.DrawnUI) | 1.0.0 | Horus Studio | DrawnUI rendering connector for DotMotion effects on .NET MAUI iOS and Android.… |
| 2026-12-02 17:08:56 | [HorusStudio.DotMotion.BorderBeam.Maui](https://www.nuget.org/packages/HorusStudio.DotMotion.BorderBeam.Maui) | 1.0.0 | Horus Studio | Add an animated gradient border and optional inner and outer glow to existing .… |
| 2026-12-02 17:08:57 | [HorusStudio.DotMotion.BorderBeam.Uno](https://www.nuget.org/packages/HorusStudio.DotMotion.BorderBeam.Uno) | 1.0.0 | Horus Studio | Add an animated gradient border and optional glow to Uno Platform controls on i… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
