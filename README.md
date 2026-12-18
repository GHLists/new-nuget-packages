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

## Latest list — 2026-12-18 09:21 UTC

New packages created between 2026-12-18 08:21 UTC and 2026-12-18 09:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T09-21-23-935032Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 08:45:10 | [GDGL](https://www.nuget.org/packages/GDGL) | 0.0.0 | NGUST-Project-Team | Godot Galgame Language |
| 2026-12-18 08:54:23 | [Mdturin.InvoiceLint](https://www.nuget.org/packages/Mdturin.InvoiceLint) | 0.1.1 | Md. Mujahedul Azad | Validate German e-invoices (XRechnung 3.0, UBL and CII) in pure .NET. Runs KoSI… |
| 2026-12-18 08:54:24 | [Mdturin.InvoiceLint.Cli](https://www.nuget.org/packages/Mdturin.InvoiceLint.Cli) | 0.1.1 | Md. Mujahedul Azad | Validate German e-invoices (XRechnung, UBL and CII) from the command line, with… |
| 2026-12-18 08:55:05 | [PaymentProviders.Api.Polar](https://www.nuget.org/packages/PaymentProviders.Api.Polar) | 1.0.0 | Roman Lytvyn | .NET client for the Polar API |
| 2026-12-18 08:56:53 | [EasyPeasy.Xml](https://www.nuget.org/packages/EasyPeasy.Xml) | 3.0.0 | Matt Channer | XML (DataContractSerializer) support for EasyPeasy clients. |
| 2026-12-18 08:56:54 | [EasyPeasy.Extensions.DependencyInjection](https://www.nuget.org/packages/EasyPeasy.Extensions.DependencyInjection) | 3.0.0 | Matt Channer | Registers EasyPeasy clients with IHttpClientFactory: services.AddEasyPeasyClien… |
| 2026-12-18 08:56:54 | [EasyPeasy.SkiaSharp](https://www.nuget.org/packages/EasyPeasy.SkiaSharp) | 3.0.0 | Matt Channer | Send and receive SkiaSharp images (SKBitmap, SKImage) with EasyPeasy clients. |
| 2026-12-18 08:57:58 | [Robbiblubber.Localization.Controls.Eto](https://www.nuget.org/packages/Robbiblubber.Localization.Controls.Eto) | 2.5.0 | Alexander Lang | The robbiblubber.org Localization Controls Library for Eto.Forms localizes cros… |
| 2026-12-18 09:06:47 | [ReactWeaver.Templates](https://www.nuget.org/packages/ReactWeaver.Templates) | 0.1.0 | Toma Rosa | Weaving the power of ASP.NET Core and React into one seamless experience. Full… |
| 2026-12-18 09:11:22 | [SimdMath](https://www.nuget.org/packages/SimdMath) | 1.0.0 | Sunny | SimdMath 是面向.NET10/11，支持 AOT 的纯托管 .NET SIMD 数学库。 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
