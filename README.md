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

## Latest list — 2026-12-04 05:21 UTC

New packages created between 2026-12-04 04:20 UTC and 2026-12-04 05:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T05-21-13-079436Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 04:20:50 | [PureDb.SqlSugar](https://www.nuget.org/packages/PureDb.SqlSugar) | 1.1.0 | PureDb contributors | SqlSugar integration using native PureDb files with a per-client managed ADO.NE… |
| 2026-12-04 04:22:04 | [Werecodent.CreateAndFake.Design](https://www.nuget.org/packages/Werecodent.CreateAndFake.Design) | 2.0.1 | Werecodent,CreateAndFake Cont… | Create & Fake is a test support library, developed by humans, that makes robust… |
| 2026-12-04 04:22:04 | [Werecodent.CreateAndFake.MSTest.v3](https://www.nuget.org/packages/Werecodent.CreateAndFake.MSTest.v3) | 2.0.1 | Werecodent,CreateAndFake Cont… | Create & Fake is a test support library, developed by humans, that makes robust… |
| 2026-12-04 04:22:04 | [Werecodent.CreateAndFake.MSTest.v4](https://www.nuget.org/packages/Werecodent.CreateAndFake.MSTest.v4) | 2.0.1 | Werecodent,CreateAndFake Cont… | Create & Fake is a test support library, developed by humans, that makes robust… |
| 2026-12-04 04:22:05 | [Werecodent.CreateAndFake.NUnit.v3](https://www.nuget.org/packages/Werecodent.CreateAndFake.NUnit.v3) | 2.0.1 | Werecodent,CreateAndFake Cont… | Create & Fake is a test support library, developed by humans, that makes robust… |
| 2026-12-04 04:22:05 | [Werecodent.CreateAndFake.Toolbox](https://www.nuget.org/packages/Werecodent.CreateAndFake.Toolbox) | 2.0.1 | Werecodent,CreateAndFake Cont… | Create & Fake is a test support library, developed by humans, that makes robust… |
| 2026-12-04 04:22:05 | [Werecodent.CreateAndFake.xUnit.v2](https://www.nuget.org/packages/Werecodent.CreateAndFake.xUnit.v2) | 2.0.1 | Werecodent,CreateAndFake Cont… | Create & Fake is a test support library, developed by humans, that makes robust… |
| 2026-12-04 04:22:07 | [Werecodent.CreateAndFake.xUnit.v3](https://www.nuget.org/packages/Werecodent.CreateAndFake.xUnit.v3) | 2.0.1 | Werecodent,CreateAndFake Cont… | Create & Fake is a test support library, developed by humans, that makes robust… |
| 2026-12-04 04:46:07 | [Vane.Pack](https://www.nuget.org/packages/Vane.Pack) | 1.0.0 | qingsongwang | Vane.Pack：面向 .NET 10 的高性能二进制序列化库（反射 + 源生成双路径，微内核；基元标量读侧零分配，集合读侧按元素数一次性扩容）。 |
| 2026-12-04 04:47:18 | [Vane.Pack.SourceGenerator](https://www.nuget.org/packages/Vane.Pack.SourceGenerator) | 1.0.0 | qingsongwang | Vane.Pack 的 Roslyn 源生成器：为 [Ordered] 契约类型在编译期直出读写代码（netstandard2.0 分析器）。 |
| 2026-12-04 05:13:39 | [Findx.SkiaSharp](https://www.nuget.org/packages/Findx.SkiaSharp) | 11.1.2026.1204 | Findx | 图片处理（验证码、缩放、裁剪、压缩、二值化、旋转、翻转、添加图片、添加文字、水印、元数据读取），基于SkiaSharp实现 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
