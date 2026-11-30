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

## Latest list — 2026-11-30 18:19 UTC

New packages created between 2026-11-30 17:23 UTC and 2026-11-30 18:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T18-19-31-440852Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 17:23:08 | [Luces.Indicator](https://www.nuget.org/packages/Luces.Indicator) | 1.0.0 | Luces.Indicator | 技术指标库，提供趋势、动量、波动率、成交量、价格形态、市场数据指标与信号检测器。 |
| 2026-11-30 17:24:24 | [dotnet-crypt](https://www.nuget.org/packages/dotnet-crypt) | 1.0.0 | Thomas Galliker | Encrypt and decrypt files and folders with a password (AES-GCM or ChaCha20-Poly… |
| 2026-11-30 17:25:34 | [AlvorKit.Slang.Native](https://www.nuget.org/packages/AlvorKit.Slang.Native) | 2026.23.1 | AlvorKit | Native Shader Slang compiler binaries (slang-compiler and slang-glslang) for Al… |
| 2026-11-30 17:36:53 | [SwiftBindings.Apple.MusicUnderstanding](https://www.nuget.org/packages/SwiftBindings.Apple.MusicUnderstanding) | 27.2.0 | Justin Wojciechowski | Native Swift interop bindings for Apple MusicUnderstanding |
| 2026-11-30 17:37:14 | [AlexGamingDev.SweepIt](https://www.nuget.org/packages/AlexGamingDev.SweepIt) | 1.1.0 | Alex Gaming Studio | Organize files into folders by file type. |
| 2026-11-30 17:39:59 | [MSUO.Kernel](https://www.nuget.org/packages/MSUO.Kernel) | 0.1.0 | Reza Aghideh | MSUO™ Kernel - Developer-Preview |
| 2026-11-30 17:40:01 | [MSUO.Templates](https://www.nuget.org/packages/MSUO.Templates) | 0.1.0 | Reza Aghideh | MSUO developer application template for net9.0. |
| 2026-11-30 17:40:03 | [AlexGamingDev.ArchIt](https://www.nuget.org/packages/AlexGamingDev.ArchIt) | 1.1.0 | Alex Gaming Studio | Generate project files from JSON blueprints. |
| 2026-11-30 17:41:35 | [Faithlife.Security.Cryptography.Argon2](https://www.nuget.org/packages/Faithlife.Security.Cryptography.Argon2) | 2.0.0 | Keef Aragon,Faithlife | Argon2 password hashing (RFC 9106). |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
