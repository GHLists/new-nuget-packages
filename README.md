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

## Latest list — 2026-12-14 23:21 UTC

New packages created between 2026-12-14 22:21 UTC and 2026-12-14 23:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T23-21-20-27054Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 22:50:49 | [ManagedCompressions.Xz](https://www.nuget.org/packages/ManagedCompressions.Xz) | 0.5.0 | Evariops | The XZ format (.xz, LZMA2) in fully managed C#: liblzma 5.8.4's bytes and verdi… |
| 2026-12-14 22:50:50 | [ManagedCompressions.Zlib](https://www.nuget.org/packages/ManagedCompressions.Zlib) | 0.5.0 | Evariops | DEFLATE (RFC 1951), zlib (RFC 1950) and gzip (RFC 1952) in fully managed C#: zl… |
| 2026-12-14 22:54:08 | [Boring](https://www.nuget.org/packages/Boring) | 0.1.0 | MDA2AV | A boring epoll TCP engine for .NET. A few reactor threads only wait and accept,… |
| 2026-12-14 23:06:26 | [Nikita.Lab5Demo.20261215](https://www.nuget.org/packages/Nikita.Lab5Demo.20261215) | 1.0.0 | PolyakovNikita | Учебная библиотека для демонстрации public и internal. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
