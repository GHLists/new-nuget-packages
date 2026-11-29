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

## Latest list — 2026-11-29 19:21 UTC

New packages created between 2026-11-29 18:22 UTC and 2026-11-29 19:21 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T19-21-42-6756Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 18:30:24 | [Scxy.Baiyi.Ocr.Contracts](https://www.nuget.org/packages/Scxy.Baiyi.Ocr.Contracts) | 2.0.2 | Scxy.Baiyi.Ocr.Contracts | Package Description |
| 2026-11-29 18:31:16 | [Scxy.Baiyi.Ocr](https://www.nuget.org/packages/Scxy.Baiyi.Ocr) | 2.0.2 | Scxy.Baiyi.Ocr | Scxy.Baiyi 离线OCR识别类库 - 基于 .NET 11 的 PaddleOCRSharp 证件识别 |
| 2026-11-29 18:31:21 | [Scxy.Baiyi.Ocr.Balancer](https://www.nuget.org/packages/Scxy.Baiyi.Ocr.Balancer) | 2.0.2 | Scxy.Baiyi.Ocr.Balancer | Package Description |
| 2026-11-29 18:40:59 | [Sunmeat.Diff](https://www.nuget.org/packages/Sunmeat.Diff) | 1.0.0 | Олександр Загоруйко | Every change tells a story. Universal object, text, file and structured data co… |
| 2026-11-29 18:47:33 | [NermNermNerm.ModPublisher](https://www.nuget.org/packages/NermNermNerm.ModPublisher) | 1.0.1 | Steve Benz | A dotnet tool for releasing Stardew Valley mods. |
| 2026-11-29 19:01:09 | [TrValidators](https://www.nuget.org/packages/TrValidators) | 1.0.0 | Mehmet Fatih İçin | Zero-dependency validators for Turkish identifiers: T.C. kimlik numarası (TCKN)… |
| 2026-11-29 19:12:36 | [PixelSimd](https://www.nuget.org/packages/PixelSimd) | 0.1.0 | Filip Dudziec | Zero-allocation, SIMD-accelerated (AVX-512/AVX2/Vector128) pure .NET image proc… |
| 2026-11-29 19:12:54 | [SIPSorcery.VP9](https://www.nuget.org/packages/SIPSorcery.VP9) | 10.0.20-pre | Aaron Clauson | A pure .NET (no native code) port of the libvpx VP9 video codec: the full 8-bit… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
