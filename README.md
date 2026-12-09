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

## Latest list — 2026-12-09 07:19 UTC

New packages created between 2026-12-09 06:20 UTC and 2026-12-09 07:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T07-19-15-021729Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 06:22:20 | [KclTool](https://www.nuget.org/packages/KclTool) | 0.13.4 | KCL Authors | KCL CLI for .NET — bundles the cross-platform `kcl` (or `kcl.exe` on Windows) e… |
| 2026-12-09 06:22:23 | [KclTool.runtime.linux-arm64](https://www.nuget.org/packages/KclTool.runtime.linux-arm64) | 0.13.4 | KCL Authors | Native binaries (kcl, libkcl.so) for KclTool on Linux arm64. Consumed via the m… |
| 2026-12-09 06:22:27 | [KclTool.runtime.linux-x64](https://www.nuget.org/packages/KclTool.runtime.linux-x64) | 0.13.4 | KCL Authors | Native binaries (kcl, libkcl.so) for KclTool on Linux x64. Consumed via the mat… |
| 2026-12-09 06:22:30 | [KclTool.runtime.osx-arm64](https://www.nuget.org/packages/KclTool.runtime.osx-arm64) | 0.13.4 | KCL Authors | Native binaries (kcl, libkcl.dylib) for KclTool on macOS arm64 (Apple Silicon).… |
| 2026-12-09 06:22:34 | [KclTool.runtime.osx-x64](https://www.nuget.org/packages/KclTool.runtime.osx-x64) | 0.13.4 | KCL Authors | Native binaries (kcl, libkcl.dylib) for KclTool on macOS x64 (Intel). Consumed… |
| 2026-12-09 06:22:39 | [KclTool.runtime.win-x64](https://www.nuget.org/packages/KclTool.runtime.win-x64) | 0.13.4 | KCL Authors | Native binaries (kcl.exe, kcl.dll) for KclTool on Windows x64. Consumed via the… |
| 2026-12-09 06:23:07 | [MioKit.MouseEnhance](https://www.nuget.org/packages/MioKit.MouseEnhance) | 1.0.0 | MioKit.MouseEnhance | {"schema":"miokit.plugin-package","schemaVersion":1,"plugin":{"metadataVersion"… |
| 2026-12-09 06:23:26 | [Rhinox.PostgreSql](https://www.nuget.org/packages/Rhinox.PostgreSql) | 0.0.42-alpha | Rodrigo Vidal | PostgreSQL provider and source generator for Rhinox. |
| 2026-12-09 06:27:37 | [Kdbndp_V9_Txts](https://www.nuget.org/packages/Kdbndp_V9_Txts) | 8.0.3.1209 | KingbaseES | 中电科金仓.net驱动，兼容pg、oracle、mysql、sqlserver，请根据.net版本选择驱动，8.0对应net8.0 |
| 2026-12-09 06:37:33 | [Tralys.Audio](https://www.nuget.org/packages/Tralys.Audio) | 0.1.0 | Tralys.Audio contributors | A managed audio mixer with WAV and MP3 decoders: voices with fades, looping and… |
| 2026-12-09 06:42:13 | [StringMethodsLibrary](https://www.nuget.org/packages/StringMethodsLibrary) | 1.0.0 | Mitesh | Strings methods will verify all strings |
| 2026-12-09 06:42:51 | [RapidRepo.Testing](https://www.nuget.org/packages/RapidRepo.Testing) | 10.1.0 | Tibor Horváth | An in-memory RapidRepo provider for unit tests: the same audit, soft-delete, op… |
| 2026-12-09 07:00:51 | [calculatormethodsLibrary](https://www.nuget.org/packages/calculatormethodsLibrary) | 1.0.0 | Mitesh | use method for calculation |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
