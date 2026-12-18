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

## Latest list — 2026-12-18 12:22 UTC

New packages created between 2026-12-18 11:22 UTC and 2026-12-18 12:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T12-22-15-054663Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 11:25:24 | [Statewalk.Seams](https://www.nuget.org/packages/Statewalk.Seams) | 1.2.0 | Standard Beagle | Pause points for driving statewalk race models through real code: Seams.At("poi… |
| 2026-12-18 11:25:24 | [Statewalk.DriverKit](https://www.nuget.org/packages/Statewalk.DriverKit) | 1.2.0 | Standard Beagle | The statewalk driver protocol and a host loop for writing statewalk drivers in… |
| 2026-12-18 11:25:25 | [Statewalk](https://www.nuget.org/packages/Statewalk) | 1.2.0 | Standard Beagle | Model-based state testing: write a lifecycle model in KDL, explore every reacha… |
| 2026-12-18 11:42:48 | [Goo.Wasm](https://www.nuget.org/packages/Goo.Wasm) | 0.34.0 | Xaz | WebAssembly and WebGPU browser adapter for Goo's declarative .NET UI runtime. |
| 2026-12-18 12:01:06 | [Aiursoft.Dotlang.Analyzers](https://www.nuget.org/packages/Aiursoft.Dotlang.Analyzers) | 10.0.77 | Aiursoft.Dotlang.Analyzers | Roslyn analyzer ensuring ASP.NET Core localization keys are static string liter… |
| 2026-12-18 12:08:03 | [Testwalk](https://www.nuget.org/packages/Testwalk) | 0.2.5 | Standard Beagle | A test runner for any language that runs the tests likeliest to fail first, rep… |
| 2026-12-18 12:12:02 | [Dante19973.CaesarCipher](https://www.nuget.org/packages/Dante19973.CaesarCipher) | 1.0.0 | dante19973-cyber | Caesar cipher library for Latin and Ukrainian text. |
| 2026-12-18 12:13:42 | [NewBeeDoc.Filters](https://www.nuget.org/packages/NewBeeDoc.Filters) | 1.0.2 | geblab | 轻量级文件筛选与逐行文本过滤工具库，提供 FileFilter、LineFilter 与 Mock 模式。 |
| 2026-12-18 12:14:13 | [z3l.FastHtmlParser.StructuredData](https://www.nuget.org/packages/z3l.FastHtmlParser.StructuredData) | 1.9.1 | z3l | Fast JSON-LD reader for .NET 9/10/11, built on z3l.FastHtmlParser: the schema.o… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
