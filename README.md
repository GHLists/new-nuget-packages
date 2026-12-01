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

## Latest list — 2026-12-01 10:20 UTC

New packages created between 2026-12-01 09:22 UTC and 2026-12-01 10:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T10-20-16-005219Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 09:25:17 | [Rsk.Bff](https://www.nuget.org/packages/Rsk.Bff) | 1.0.0-preview1 | Rock Solid Knowledge Ltd | A component for adding BFF (Backend for Frontend) to your application. To purch… |
| 2026-12-01 09:25:19 | [Rsk.Bff.EntityFramework](https://www.nuget.org/packages/Rsk.Bff.EntityFramework) | 1.0.0-preview1 | Rock Solid Knowledge Ltd | EntityFramework support for the Rsk.Bff package. To purchase a license or get a… |
| 2026-12-01 09:29:07 | [ViewModelPlus.Annotations](https://www.nuget.org/packages/ViewModelPlus.Annotations) | 1.0.10 | Mohamed Hamdy Merzban | Attributes for the ViewModelPlus source generator: notified properties, compute… |
| 2026-12-01 09:29:09 | [ViewModelPlus](https://www.nuget.org/packages/ViewModelPlus) | 1.1.88 | Mohamed Hamdy Merzban | Roslyn incremental source generator that writes view-model boilerplate: notifie… |
| 2026-12-01 09:34:34 | [Underdog.LicenseCore](https://www.nuget.org/packages/Underdog.LicenseCore) | 2.0.0 | Underdog | 跨平台授权核心：机器码格式、RSA 签名、AES 授权时间、机器码解析。 |
| 2026-12-01 09:39:54 | [Indiko.Imaging](https://www.nuget.org/packages/Indiko.Imaging) | 1.0.0 | INDIKO | Fully managed, cross-platform image decoding, encoding and processing for .NET.… |
| 2026-12-01 09:45:31 | [ShxToolkit](https://www.nuget.org/packages/ShxToolkit) | 1.0.0 | Tibor Váncza | Reads AutoCAD .shx fonts (shapes, unifont, big font, extended big font) and mea… |
| 2026-12-01 09:46:04 | [TypedXaml.Wpf](https://www.nuget.org/packages/TypedXaml.Wpf) | 0.1.0 | rosapanter98 | Compile-time checked XAML bindings and shorter XAML for WPF. |
| 2026-12-01 09:46:12 | [Compze.Serialization.SystemTextJson](https://www.nuget.org/packages/Compze.Serialization.SystemTextJson) | 0.1.0-alpha | Lidbom Solutions AB | Compze's serializer on System.Text.Json, for Tessaging, Typermedia, the tevent… |
| 2026-12-01 09:46:26 | [ShxToolkit.AutoCAD](https://www.nuget.org/packages/ShxToolkit.AutoCAD) | 1.0.0 | Tibor Váncza | Measures AutoCAD text entities (DBText, attributes, MText) with SHX fonts the w… |
| 2026-12-01 09:50:47 | [ITBees.GooglePlayPurchase](https://www.nuget.org/packages/ITBees.GooglePlayPurchase) | 8.0.1 | ITBees.GooglePlayPurchase | Google Play Billing for ITBees FAS applications: a platform subscription plan b… |
| 2026-12-01 10:08:17 | [CustomJsonParser](https://www.nuget.org/packages/CustomJsonParser) | 1.0.0 | ramona | A customizable JSON reader and parser for .NET. |
| 2026-12-01 10:10:06 | [NewLife.ML.Onnx](https://www.nuget.org/packages/NewLife.ML.Onnx) | 1.0.2026.1201 | 新生命开发团队 | ONNX Runtime adapter for NewLife.ML: load externally trained .onnx models and s… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
