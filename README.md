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

## Latest list — 2026-12-14 05:19 UTC

New packages created between 2026-12-14 04:21 UTC and 2026-12-14 05:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T05-19-37-210892Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 04:28:01 | [Gua.Reporting](https://www.nuget.org/packages/Gua.Reporting) | 1.0.1 | Gua contributors | Gua QA foundation: Gua.Reporting. |
| 2026-12-14 04:32:10 | [GeWuYou.GFramework.Godot.Vfx](https://www.nuget.org/packages/GeWuYou.GFramework.Godot.Vfx) | 2.8.0 | GFramework.Godot.Vfx | Opt-in Godot 4.8 VFX, sprite-sheet manifest, act choreography, hitstop/camera-t… |
| 2026-12-14 04:32:44 | [Gua.Reporting.Cloud](https://www.nuget.org/packages/Gua.Reporting.Cloud) | 1.0.1 | Gua contributors | Gua QA foundation: Gua.Reporting.Cloud. |
| 2026-12-14 04:54:46 | [QClr.PiHw.Framebuffer](https://www.nuget.org/packages/QClr.PiHw.Framebuffer) | 0.2.1-preview | Allister Beharry | Draw on a Raspberry Pi 4's HDMI display from C# on QNX, on QCLR's Mono runtime:… |
| 2026-12-14 04:56:19 | [QClr.PiHw.RobotHat](https://www.nuget.org/packages/QClr.PiHw.RobotHat) | 0.2.1-preview | Allister Beharry | A C# driver for SunFounder's Robot HAT (PiCar-X) on QNX, on QCLR's Mono runtime… |
| 2026-12-14 05:01:09 | [Ruth.JYC.Deployment.Package](https://www.nuget.org/packages/Ruth.JYC.Deployment.Package) | 2026.12.14 | ruthlessafei | site.pkg 的读写端：AES-256-GCM 加解密、键名映射、模块白名单。工具（写包）与业务站（读包）共用，保证格式与密钥永远一致。 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
