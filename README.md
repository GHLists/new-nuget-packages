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

## Latest list — 2026-11-29 13:19 UTC

New packages created between 2026-11-29 12:21 UTC and 2026-11-29 13:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T13-19-15-559635Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 12:47:09 | [AbpRadzen.HttpApi](https://www.nuget.org/packages/AbpRadzen.HttpApi) | 3.5.0 | ShaoHans | Opt-in HTTP API controllers for ABP RadzenUI built-in modules |
| 2026-11-29 12:48:57 | [xw.OpenCvSharp4.YuNet](https://www.nuget.org/packages/xw.OpenCvSharp4.YuNet) | 4.11.0 | OpenCvSharp4.YuNet contributo… | 为 OpenCvSharp4 补上 cv::FaceDetectorYN（YuNet）人脸检测能力，基于 OpenCV 4.11 原生库，随包附带 ONNX… |
| 2026-11-29 12:51:21 | [SharpCommon.Mvvm](https://www.nuget.org/packages/SharpCommon.Mvvm) | 0.3.0 | myd7349 | Common library for .NET projects. |
| 2026-11-29 13:01:38 | [xw.OpenCvSharp4.LineMod](https://www.nuget.org/packages/xw.OpenCvSharp4.LineMod) | 4.11.0 | OpenCvSharp4.LineMod contribu… | 为 OpenCvSharp4 补上 cv::linemod::Detector（LINE-MOD 模板匹配）能力，基于 OpenCV 4.11 + openc… |
| 2026-11-29 13:04:36 | [CanFx.FakeData](https://www.nuget.org/packages/CanFx.FakeData) | 0.6.0 | Oğuzhan Can | Belirlenimci (tekrar üretilebilir) sahte veri: Türkçe ad, adres, telefon, şirke… |
| 2026-11-29 13:04:42 | [CanFx.Reporting.Jobs](https://www.nuget.org/packages/CanFx.Reporting.Jobs) | 0.6.0 | Oğuzhan Can | Belge raporları için arka plan işleri: kuyruklu dışa aktarma (büyük raporlar, s… |
| 2026-11-29 13:05:36 | [CanFx.Reporting.Documents](https://www.nuget.org/packages/CanFx.Reporting.Documents) | 0.6.0 | Oğuzhan Can | Sayfalı belge raporları (fatura, liste, ekstre): bantlar (rapor/sayfa/grup başl… |
| 2026-11-29 13:06:56 | [CanFx.Reporting.Skia](https://www.nuget.org/packages/CanFx.Reporting.Skia) | 0.6.0 | Oğuzhan Can | Belge raporları için PNG / JPEG dışa aktarma (SkiaSharp, MIT): sayfa başına gör… |
| 2026-11-29 13:13:21 | [Wrap.Either.Testing](https://www.nuget.org/packages/Wrap.Either.Testing) | 2.0.0 | bfren | Either.Testing library |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
