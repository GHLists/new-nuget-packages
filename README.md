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

## Latest list — 2027-01-02 02:20 UTC

New packages created between 2027-01-02 01:21 UTC and 2027-01-02 02:20 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T02-20-40-551316Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 01:25:25 | [AdvanceDynamic.Pdf](https://www.nuget.org/packages/AdvanceDynamic.Pdf) | 1.0.0 | Advance Dynamic | Creates, reads and changes PDF files without native dependencies: HTML, DOCX, X… |
| 2027-01-02 01:25:27 | [AdvanceDynamic.Pdf.Rdlc](https://www.nuget.org/packages/AdvanceDynamic.Pdf.Rdlc) | 1.0.0 | Advance Dynamic | Renders RDLC report definitions to PDF with AdvanceDynamic.Pdf. Fully managed. |
| 2027-01-02 01:40:48 | [Starlings.Models.PaddleOcr](https://www.nuget.org/packages/Starlings.Models.PaddleOcr) | 0.6.0 | StarlingHq | 0.6.0 Linux x64 CPU only. PP-OCRv5 mobile text detection and recognition on ONN… |
| 2027-01-02 01:51:29 | [Hecate.Particles](https://www.nuget.org/packages/Hecate.Particles) | 2027.1.0-preview | Bruno Sales | Fire, smoke, rain, and other effects described by data, with a simulation that… |
| 2027-01-02 01:51:30 | [Hecate.Audio](https://www.nuget.org/packages/Hecate.Audio) | 2027.1.0-preview | Bruno Sales | Sounds in groups with volumes and positions, and music that fades, mixed into o… |
| 2027-01-02 01:51:31 | [Hecate.Network](https://www.nuget.org/packages/Hecate.Network) | 2027.1.0-preview | Bruno Sales | Binary messages over WebSocket for the servers and the clients of games, with l… |
| 2027-01-02 01:51:31 | [Hecate.Assets](https://www.nuget.org/packages/Hecate.Assets) | 2027.1.0-preview | Bruno Sales | Loads glTF binary models and animations, TrueType fonts, PNG images, color tabl… |
| 2027-01-02 01:51:32 | [Hecate.Core](https://www.nuget.org/packages/Hecate.Core) | 2027.1.0-preview | Bruno Sales | Easing, linear colors, rays, signals, and a fixed-step clock for games. |
| 2027-01-02 01:51:33 | [Hecate.Animation](https://www.nuget.org/packages/Hecate.Animation) | 2027.1.0-preview | Bruno Sales | Skeletons, clips, and blending for 3D games, and the frames of an image. |
| 2027-01-02 01:51:33 | [Hecate.Engine](https://www.nuget.org/packages/Hecate.Engine) | 2027.1.0-preview | Bruno Sales | Joins the modules of Hecate to the Roxy ECS: transforms, mesh renderers, camera… |
| 2027-01-02 01:51:34 | [Hecate.UI](https://www.nuget.org/packages/Hecate.UI) | 2027.1.0-preview | Bruno Sales | Screens composed from C# functions, text, and images, as rectangles that any re… |
| 2027-01-02 01:51:35 | [Hecate.Input](https://www.nuget.org/packages/Hecate.Input) | 2027.1.0-preview | Bruno Sales | Keyboard, mouse, and controller state, and the actions that players can bind to… |
| 2027-01-02 01:51:35 | [Hecate.Graphics](https://www.nuget.org/packages/Hecate.Graphics) | 2027.1.0-preview | Bruno Sales | Direct3D 12 renderer on SDL GPU for 3D games seen from above, with shadows, poi… |
| 2027-01-02 01:51:36 | [Hecate.Platform](https://www.nuget.org/packages/Hecate.Platform) | 2027.1.0-preview | Bruno Sales | Window, events, controllers, and the output of the sound, on SDL3. Runs on Wind… |
| 2027-01-02 02:05:24 | [GameNet.Core](https://www.nuget.org/packages/GameNet.Core) | 1.0.0 | jzx | 跨平台游戏网络底层（C ABI 原生库 + C# P/Invoke 封装），支持可靠有序、不可靠与广播传输。 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
