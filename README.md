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

## Latest list — 2026-12-19 08:19 UTC

New packages created between 2026-12-19 07:20 UTC and 2026-12-19 08:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T08-19-54-692691Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 07:41:09 | [YetAnotherPacketParserCommandLine](https://www.nuget.org/packages/YetAnotherPacketParserCommandLine) | 1.5.0 | Alejandro Lopez-Lago | Yet Another Packet Parser parses quiz bowl packets and translates them to diffe… |
| 2026-12-19 07:54:46 | [Nodsoft.MoltenObsidian.Import.GitHubWiki](https://www.nuget.org/packages/Nodsoft.MoltenObsidian.Import.GitHubWiki) | 1.3.1 | Sakura Akeno Isayeki | Import a GitHub wiki and its attachments into a writable Molten Obsidian vault. |
| 2026-12-19 07:54:49 | [Nodsoft.MoltenObsidian.Export.Archive](https://www.nuget.org/packages/Nodsoft.MoltenObsidian.Export.Archive) | 1.3.1 | Sakura Akeno Isayeki | Export an Obsidian vault to ZIP or to TAR compressed with gzip, bzip2 or Zstand… |
| 2026-12-19 07:56:14 | [CodaQue.Request.Collections](https://www.nuget.org/packages/CodaQue.Request.Collections) | 1.0.2 | Sleddie | Package Description |
| 2026-12-19 08:02:22 | [Patterns.Images.Abstractions](https://www.nuget.org/packages/Patterns.Images.Abstractions) | 1.0.2544.14262 | Matthew Hancock | Contracts and primitives of Patterns.Images, with no codecs and no native code:… |
| 2026-12-19 08:02:23 | [Patterns.Images.Png](https://www.nuget.org/packages/Patterns.Images.Png) | 1.0.2544.14262 | Matthew Hancock | PNG decode and encode for Patterns.Images: every colour type and bit depth, int… |
| 2026-12-19 08:02:24 | [Patterns.Images.Jpeg](https://www.nuget.org/packages/Patterns.Images.Jpeg) | 1.0.2544.14262 | Matthew Hancock | JPEG decode and encode for Patterns.Images: baseline and progressive, scaled (s… |
| 2026-12-19 08:02:25 | [Patterns.Images.WebP](https://www.nuget.org/packages/Patterns.Images.WebP) | 1.0.2544.14262 | Matthew Hancock | WebP decode and encode for Patterns.Images: lossless (VP8L) and lossy (VP8), al… |
| 2026-12-19 08:02:26 | [Patterns.Images.Gif](https://www.nuget.org/packages/Patterns.Images.Gif) | 1.0.2544.14262 | Matthew Hancock | GIF decode and encode for Patterns.Images, including animations, with colour qu… |
| 2026-12-19 08:02:27 | [Patterns.Images.Processing](https://www.nuget.org/packages/Patterns.Images.Processing) | 1.0.2544.14262 | Matthew Hancock | Image processing for Patterns.Images: resize (Lanczos, bicubic and other kernel… |
| 2026-12-19 08:02:29 | [Patterns.Images.Avif](https://www.nuget.org/packages/Patterns.Images.Avif) | 1.0.2544.14262 | Matthew Hancock | AVIF decode and encode for Patterns.Images. Opt-in (configuration.AddAvif()) an… |
| 2026-12-19 08:02:30 | [Patterns.Images.Heic](https://www.nuget.org/packages/Patterns.Images.Heic) | 1.0.2544.14262 | Matthew Hancock | HEIC (HEVC in HEIF) decoding for Patterns.Images: input only, opt-in (configura… |
| 2026-12-19 08:02:31 | [Patterns.Images](https://www.nuget.org/packages/Patterns.Images) | 1.0.2544.14262 | Matthew Hancock | Managed image library with no native dependencies. JPEG (baseline and progressi… |
| 2026-12-19 08:10:43 | [Tedd.DNS.Llmnr](https://www.nuget.org/packages/Tedd.DNS.Llmnr) | 0.5.1 | Tedd Hansen | High-performance asynchronous LLMNR (RFC 4795) client and server library: alloc… |
| 2026-12-19 08:10:44 | [Tedd.DNS.NetBios](https://www.nuget.org/packages/Tedd.DNS.NetBios) | 0.5.1 | Tedd Hansen | High-performance asynchronous NetBIOS Name Service (NBNS / NBSTAT, RFC 1001/100… |
| 2026-12-19 08:10:46 | [Tedd.DNS.Client.Mdns](https://www.nuget.org/packages/Tedd.DNS.Client.Mdns) | 0.5.1 | Tedd Hansen | Low-level, high-performance Multicast DNS (mDNS, RFC 6762) and DNS-SD (RFC 6763… |
| 2026-12-19 08:10:49 | [Tedd.DNS.Server.Mdns](https://www.nuget.org/packages/Tedd.DNS.Server.Mdns) | 0.5.1 | Tedd Hansen | Low-level, high-performance Multicast DNS (mDNS, RFC 6762) and DNS-SD (RFC 6763… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
