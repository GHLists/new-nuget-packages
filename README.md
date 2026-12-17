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

## Latest list — 2026-12-17 21:21 UTC

New packages created between 2026-12-17 20:21 UTC and 2026-12-17 21:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T21-21-55-415549Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 20:22:33 | [Wappalyzer.Sdk](https://www.nuget.org/packages/Wappalyzer.Sdk) | 1.0.0 | Wappalyzer | Official .NET client for Wappalyzer API v3 |
| 2026-12-17 20:36:49 | [Udibo.OAuth2](https://www.nuget.org/packages/Udibo.OAuth2) | 0.1.0 | Udibo | OAuth 2.0 and OpenID Connect for .NET. |
| 2026-12-17 20:36:50 | [Udibo.OAuth2.AspNetCore](https://www.nuget.org/packages/Udibo.OAuth2.AspNetCore) | 0.1.0 | Udibo | ASP.NET Core authentication and authorization for Udibo.OAuth2. |
| 2026-12-17 20:36:52 | [Udibo.OAuth2.Cli](https://www.nuget.org/packages/Udibo.OAuth2.Cli) | 0.1.0 | Udibo | Package Description |
| 2026-12-17 20:36:53 | [Udibo.OAuth2.Identity](https://www.nuget.org/packages/Udibo.OAuth2.Identity) | 0.1.0 | Udibo | Identity and sign-in helpers for Udibo.OAuth2. |
| 2026-12-17 20:36:54 | [Udibo.OAuth2.Testing](https://www.nuget.org/packages/Udibo.OAuth2.Testing) | 0.1.0 | Udibo | OAuth 2.0 and OpenID Connect for .NET. |
| 2026-12-17 20:39:25 | [NAudio.Nam](https://www.nuget.org/packages/NAudio.Nam) | 3.4.0 | Mark Heath | Native C# inference for Neural Amp Modeler (NAM) guitar amp and pedal captures.… |
| 2026-12-17 20:54:45 | [GHIElectronics.Endpoint.Devices.Signals](https://www.nuget.org/packages/GHIElectronics.Endpoint.Devices.Signals) | 0.5.8-preview | GHI Electronics, LLC | Exact pin timing: DigitalSignal plays a list of durations (nanoseconds) on a pi… |
| 2026-12-17 20:55:29 | [GHIElectronics.Endpoint.Drivers.Omnivision.OV9655](https://www.nuget.org/packages/GHIElectronics.Endpoint.Drivers.Omnivision.OV9655) | 0.5.8-preview | GHI Electronics, LLC | The OmniVision OV9655 camera driver for Endpoint's DCMI (parallel camera interf… |
| 2026-12-17 20:55:35 | [GHIElectronics.Endpoint.Drivers.Worldsemi.WS2812](https://www.nuget.org/packages/GHIElectronics.Endpoint.Drivers.Worldsemi.WS2812) | 0.5.8-preview | GHI Electronics, LLC | The Worldsemi WS2812 (NeoPixel) LED driver for Endpoint: a strip or panel of an… |
| 2026-12-17 21:08:41 | [SignalGate.Oss](https://www.nuget.org/packages/SignalGate.Oss) | 0.1.0 | SignalGate | Thin HTTP client for a SignalGate Open Source server: POST /v1/check and POST /… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
