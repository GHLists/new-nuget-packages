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

## Latest list — 2026-12-06 15:20 UTC

New packages created between 2026-12-06 14:22 UTC and 2026-12-06 15:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T15-20-00-219078Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 14:42:37 | [Ryuji.CsvHandler](https://www.nuget.org/packages/Ryuji.CsvHandler) | 0.1.0 | Ryuji.CsvHandler | Package Description |
| 2026-12-06 15:12:32 | [AdaskoTheBeAsT.YaraX.Native](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Native) | 1.25.0 | AdaskoTheBeAsT | Meta-package referencing all available per-RID AdaskoTheBeAsT.YaraX.Native.<rid… |
| 2026-12-06 15:12:34 | [AdaskoTheBeAsT.YaraX.Native.linux-arm64](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Native.linux-arm64) | 1.25.0 | AdaskoTheBeAsT | Precompiled VirusTotal YARA-X C API native library (libyara_x_capi.so, BSD 3-Cl… |
| 2026-12-06 15:12:36 | [AdaskoTheBeAsT.YaraX.Native.linux-musl-arm64](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Native.linux-musl-arm64) | 1.25.0 | AdaskoTheBeAsT | Precompiled VirusTotal YARA-X C API native library (libyara_x_capi.so, BSD 3-Cl… |
| 2026-12-06 15:12:38 | [AdaskoTheBeAsT.YaraX.Native.linux-musl-x64](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Native.linux-musl-x64) | 1.25.0 | AdaskoTheBeAsT | Precompiled VirusTotal YARA-X C API native library (libyara_x_capi.so, BSD 3-Cl… |
| 2026-12-06 15:12:40 | [AdaskoTheBeAsT.YaraX.Native.linux-x64](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Native.linux-x64) | 1.25.0 | AdaskoTheBeAsT | Precompiled VirusTotal YARA-X C API native library (libyara_x_capi.so, BSD 3-Cl… |
| 2026-12-06 15:12:42 | [AdaskoTheBeAsT.YaraX.Native.osx-arm64](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Native.osx-arm64) | 1.25.0 | AdaskoTheBeAsT | Precompiled VirusTotal YARA-X C API native library (libyara_x_capi.dylib, BSD 3… |
| 2026-12-06 15:12:44 | [AdaskoTheBeAsT.YaraX.Native.osx-x64](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Native.osx-x64) | 1.25.0 | AdaskoTheBeAsT | Precompiled VirusTotal YARA-X C API native library (libyara_x_capi.dylib, BSD 3… |
| 2026-12-06 15:12:46 | [AdaskoTheBeAsT.YaraX.Native.win-arm64](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Native.win-arm64) | 1.25.0 | AdaskoTheBeAsT | Precompiled VirusTotal YARA-X C API native library (yara_x_capi.dll, BSD 3-Clau… |
| 2026-12-06 15:12:48 | [AdaskoTheBeAsT.YaraX.Native.win-x64](https://www.nuget.org/packages/AdaskoTheBeAsT.YaraX.Native.win-x64) | 1.25.0 | AdaskoTheBeAsT | Precompiled VirusTotal YARA-X C API native library (yara_x_capi.dll, BSD 3-Clau… |
| 2026-12-06 15:15:59 | [Karqen.Core.Security](https://www.nuget.org/packages/Karqen.Core.Security) | 1.0.0 | Karqen | Karqen.Core security: password hashing (PBKDF2-SHA512), opaque-token hashing, J… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
