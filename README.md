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

## Latest list — 2026-12-26 20:19 UTC

New packages created between 2026-12-26 19:19 UTC and 2026-12-26 20:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T20-19-50-539985Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 19:31:27 | [CloudyWing.DesktopKit.Store](https://www.nuget.org/packages/CloudyWing.DesktopKit.Store) | 0.4.0 | 周尚緯 | 桌面 App 的 Microsoft Store 共用套件，提供 MSIX 套件身分偵測與 Store 授權與商品資訊查詢，不依賴 WPF，主控台程式也可以使… |
| 2026-12-26 19:34:08 | [LazyCat.CodeGenerator](https://www.nuget.org/packages/LazyCat.CodeGenerator) | 1.0.59 | LazyCat | LazyCat Source Generator |
| 2026-12-26 19:35:06 | [MoqStatic.Analyzers](https://www.nuget.org/packages/MoqStatic.Analyzers) | 1.0.1 | Stepami | Roslyn diagnostics and code fixes for MoqStatic interception expressions, argum… |
| 2026-12-26 19:35:07 | [MoqStatic](https://www.nuget.org/packages/MoqStatic) | 1.0.1 | Stepami | Mock static methods, extension methods and non-virtual methods in C# with Rosly… |
| 2026-12-26 19:42:39 | [catiqueue.PaintDotNet.Toolkit](https://www.nuget.org/packages/catiqueue.PaintDotNet.Toolkit) | 1.0.0 | catiqueue | Paint.NET plugin toolkit with immutable UI nodes, fluent builders, validated ke… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
