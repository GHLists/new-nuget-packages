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

## Latest list — 2026-12-26 08:22 UTC

New packages created between 2026-12-26 07:19 UTC and 2026-12-26 08:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T08-22-21-382822Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 07:25:47 | [MedAppDev.Monitoring](https://www.nuget.org/packages/MedAppDev.Monitoring) | 1.0.1 | Soft24 Technologies | Official MedApp Error Monitoring SDK for .NET: exception capture, Microsoft.Ext… |
| 2026-12-26 07:25:47 | [MedAppDev.Monitoring.AspNetCore](https://www.nuget.org/packages/MedAppDev.Monitoring.AspNetCore) | 1.0.1 | Soft24 Technologies | MedApp Error Monitoring for ASP.NET Core: request-context middleware and IExcep… |
| 2026-12-26 07:29:42 | [FSharp.Wasm.Qr](https://www.nuget.org/packages/FSharp.Wasm.Qr) | 0.2.3-preview | The fsharp-wasm contributors | QR code encoder (byte mode, versions 1-40, levels L, M, Q, H). Runs under .NET… |
| 2026-12-26 07:29:43 | [FSharp.Wasm.Info.Markdown](https://www.nuget.org/packages/FSharp.Wasm.Info.Markdown) | 0.2.3-preview | The fsharp-wasm contributors | Markdown read into and written from the elements of FSharp.Wasm.Info. Runs unde… |
| 2026-12-26 07:29:45 | [FSharp.Wasm.Info](https://www.nuget.org/packages/FSharp.Wasm.Info) | 0.2.3-preview | The fsharp-wasm contributors | Documents as graphs: one tree shape for every format, kept in an incremental da… |
| 2026-12-26 07:29:47 | [FSharp.Wasm.Registers](https://www.nuget.org/packages/FSharp.Wasm.Registers) | 0.2.3-preview | The fsharp-wasm contributors | Registers as data: columns, links, record numbering, typed values, derived colu… |
| 2026-12-26 07:46:19 | [MasonLab.Webhooks.Signatures.EntityFrameworkCore](https://www.nuget.org/packages/MasonLab.Webhooks.Signatures.EntityFrameworkCore) | 0.2.0 | MasonLab | An atomic EF Core replay guard for MasonLab.Webhooks.Signatures.AspNetCore: eac… |
| 2026-12-26 07:51:42 | [TranscribeDotNet](https://www.nuget.org/packages/TranscribeDotNet) | 0.6.0 | mmahdium | .NET bindings for transcribe.cpp (speech-to-text). Targets the transcribe.cpp v… |
| 2026-12-26 07:51:44 | [TranscribeDotNet.Runtime.LinuxX64.Vulkan](https://www.nuget.org/packages/TranscribeDotNet.Runtime.LinuxX64.Vulkan) | 0.6.0 | mmahdium | Linux x64 (CPU+Vulkan) native runtime for TranscribeDotNet/transcribe.cpp. Cont… |
| 2026-12-26 07:58:18 | [LeXtudio.UI.DataTransfer](https://www.nuget.org/packages/LeXtudio.UI.DataTransfer) | 1.0.0 | LeXtudio | The system clipboard for .NET on Windows, macOS, Linux, iOS, Android and in bro… |
| 2026-12-26 08:01:41 | [Doxa.Guard](https://www.nuget.org/packages/Doxa.Guard) | 0.2.0 | Doxa | Doxa Shield for ASP.NET Core apps: one line of middleware (app.UseDoxaShield) t… |
| 2026-12-26 08:04:19 | [Beep.Utility](https://www.nuget.org/packages/Beep.Utility) | 1.0.1 | Beep | Package Description |
| 2026-12-26 08:04:47 | [Softly.Automation](https://www.nuget.org/packages/Softly.Automation) | 0.3.0 | o0lp | Shared dependencies for .NET QA automation with Softly, Fetchly, and Waitr. |
| 2026-12-26 08:04:48 | [Softly.Automation.Execution](https://www.nuget.org/packages/Softly.Automation.Execution) | 0.3.0 | o0lp | Runs desktop programs and test suites for QA automation, checks measured budget… |
| 2026-12-26 08:04:49 | [Softly.Automation.MSTest](https://www.nuget.org/packages/Softly.Automation.MSTest) | 0.3.0 | o0lp | MSTest base class for Softly.Automation. |
| 2026-12-26 08:04:50 | [Softly.Automation.NUnit](https://www.nuget.org/packages/Softly.Automation.NUnit) | 0.3.0 | o0lp | NUnit base class for Softly.Automation. |
| 2026-12-26 08:04:51 | [Softly.Automation.Playwright](https://www.nuget.org/packages/Softly.Automation.Playwright) | 0.3.0 | o0lp | Optional Playwright dependencies and Waitr integration for Softly.Automation. |
| 2026-12-26 08:04:52 | [Softly.Automation.Selenium](https://www.nuget.org/packages/Softly.Automation.Selenium) | 0.3.0 | o0lp | Optional Selenium dependencies and Waitr integration for Softly.Automation. |
| 2026-12-26 08:04:53 | [Softly.Automation.XUnit](https://www.nuget.org/packages/Softly.Automation.XUnit) | 0.3.0 | o0lp | xUnit v2 base class for Softly.Automation. |
| 2026-12-26 08:04:54 | [Softly.Automation.XUnit.V3](https://www.nuget.org/packages/Softly.Automation.XUnit.V3) | 0.3.0 | o0lp | xUnit v3 base class for Softly.Automation. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
