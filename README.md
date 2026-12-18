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

## Latest list — 2026-12-18 19:21 UTC

New packages created between 2026-12-18 18:19 UTC and 2026-12-18 19:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T19-21-03-939712Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 18:22:21 | [Soltes.LeanTesting.Xunit.V4](https://www.nuget.org/packages/Soltes.LeanTesting.Xunit.V4) | 0.2.0 | Wiesław Šoltés | xUnit v4 integration for Lean 4 proof suites (built against the xunit.v3 4.x pa… |
| 2026-12-18 18:25:48 | [Bevel.Editor](https://www.nuget.org/packages/Bevel.Editor) | 0.15.0 | Khalid Abuhakmeh | Local-only data editor add-on for Bevel: wrap Razor components in <Editable> to… |
| 2026-12-18 18:35:34 | [Seedance3AI](https://www.nuget.org/packages/Seedance3AI) | 0.1.0 | seedance3ai.video | Unofficial reference package. It contains no code and does not generate video;… |
| 2026-12-18 18:47:33 | [AlibabaCloud.SDK.QwenB2BMed20261218](https://www.nuget.org/packages/AlibabaCloud.SDK.QwenB2BMed20261218) | 1.0.0 | Alibaba Cloud | Alibaba Cloud QwenB2BMed (20261218) SDK Library for .NET |
| 2026-12-18 18:51:18 | [Niobium.Facebook.ScrapeCreators](https://www.nuget.org/packages/Niobium.Facebook.ScrapeCreators) | 5.0.102 | Niobium | Read public Facebook Page publications and photos through ScrapeCreators. |
| 2026-12-18 18:55:05 | [BFC.Sprig.ZeroMQ](https://www.nuget.org/packages/BFC.Sprig.ZeroMQ) | 0.1.0-dev2 | Bruno Cruz | ZeroMQ transport for sprig servers and clients (NetMQ): ROUTER/DEALER for reque… |
| 2026-12-18 19:08:18 | [TextDates](https://www.nuget.org/packages/TextDates) | 0.1.0 | Abdul Moueed Alvi | Find natural-language dates in text, with their positions: "tomorrow at 5pm", "… |
| 2026-12-18 19:12:19 | [Pushq.S3](https://www.nuget.org/packages/Pushq.S3) | 1.2.9 | blissfulrays | Amazon S3 fallback store for the pushq .NET client: keeps tasks that couldn't b… |
| 2026-12-18 19:14:32 | [QuantumTecnology.FalconDataHub](https://www.nuget.org/packages/QuantumTecnology.FalconDataHub) | 0.1.0 | Gustavo Santarosa | SDK C#/.NET oficial do Falcon DataHub — dados públicos do Brasil (placas, CNPJ,… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
