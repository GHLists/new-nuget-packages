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

## Latest list — 2026-12-02 01:21 UTC

New packages created between 2026-12-02 00:20 UTC and 2026-12-02 01:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T01-21-38-010529Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 00:52:10 | [Arc56.Generated.algorandfoundation.algokit-py](https://www.nuget.org/packages/Arc56.Generated.algorandfoundation.algokit-py) | 1.0.1.2026120200 | algorandfoundation | Generated ARC-56 Algorand smart-contract clients for algorandfoundation/algokit… |
| 2026-12-02 01:13:53 | [RandsUI](https://www.nuget.org/packages/RandsUI) | 0.2.0 | Rands | Owner-drawn WinForms controls: UIButton, UITextBox, UIPanel, UITimeline, UITabS… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
