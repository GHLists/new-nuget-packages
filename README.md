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

## Latest list — 2026-12-30 02:23 UTC

New packages created between 2026-12-30 01:19 UTC and 2026-12-30 02:23 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T02-23-17-099169Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 01:36:52 | [CyberEye.Saga.Lib](https://www.nuget.org/packages/CyberEye.Saga.Lib) | 4.2.0 | Ce | Package điều phối nghiệp vụ nhiều bước giữa các service (Saga), chạy trên Outbo… |
| 2026-12-30 01:41:10 | [Transtopdf](https://www.nuget.org/packages/Transtopdf) | 0.2.0-preview | chp | 纯托管 C# 文档转 PDF 库：支持 DOCX/PPTX/XLSX、纯文本 TXT、图片（JPG/PNG 多图合一）与 Markdown，生成带字体子集裁剪… |
| 2026-12-30 01:42:41 | [cs_puli](https://www.nuget.org/packages/cs_puli) | 0.1.0 | electroglyph | Run Loyal-Puli-1.5-30B from C# with prebuilt CUDA and Vulkan engines for Window… |
| 2026-12-30 01:47:01 | [CacheOnCue](https://www.nuget.org/packages/CacheOnCue) | 3.0.0 | Valentin Telegin | Process-local snapshots and optional JVM prediction for .NET. |
| 2026-12-30 01:54:06 | [GigECamera.Sdk](https://www.nuget.org/packages/GigECamera.Sdk) | 1.2.0 | GigECamera.Sdk | GigE 相机采集、二维码和指示灯识别及 WPF 操作界面。 |
| 2026-12-30 02:12:39 | [Norvik.TpmLicensing.Net](https://www.nuget.org/packages/Norvik.TpmLicensing.Net) | 1.2.0 | Norvik Labs | TPM 2.0 licensing, offline activation, protected modules, and PIV authenticatio… |
| 2026-12-30 02:13:21 | [Norvik.PublishBundle.Net](https://www.nuget.org/packages/Norvik.PublishBundle.Net) | 1.2.0 | Norvik Labs | Native publishing, managed protection, and hardware-backed signing for desktop… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
