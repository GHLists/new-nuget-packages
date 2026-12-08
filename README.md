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

## Latest list — 2026-12-08 20:22 UTC

New packages created between 2026-12-08 19:18 UTC and 2026-12-08 20:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T20-22-25-291501Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 19:21:04 | [CodaQue.Dbms.MsSqlServer](https://www.nuget.org/packages/CodaQue.Dbms.MsSqlServer) | 1.0.1 | Sleddie | Package Description |
| 2026-12-08 19:25:13 | [Gtk4.ProjectConverter](https://www.nuget.org/packages/Gtk4.ProjectConverter) | 1.0.0.26342 | Microsoft, Piero Viano | Command-line project converter of the Gtk4 compatibility layers: rewrites a WPF… |
| 2026-12-08 19:25:16 | [Gtk4.Uwp](https://www.nuget.org/packages/Gtk4.Uwp) | 1.0.0.26342 | Microsoft, Piero Viano | Meta-package: add one PackageReference to run an existing UWP app on GTK 4 with… |
| 2026-12-08 19:25:20 | [Gtk4.Uwp.WinUI2](https://www.nuget.org/packages/Gtk4.Uwp.WinUI2) | 1.0.0.26342 | Microsoft, Piero Viano | Package Description |
| 2026-12-08 19:25:26 | [Gtk4.Uwp.Xaml](https://www.nuget.org/packages/Gtk4.Uwp.Xaml) | 1.0.0.26342 | Microsoft, Piero Viano | Package Description |
| 2026-12-08 19:25:42 | [Net4x.WinForms2Wpf](https://www.nuget.org/packages/Net4x.WinForms2Wpf) | 1.0.0.26342 | Piero Viano | Converts SDK-style Windows Forms projects into separate .NET 10 WPF (or WinUI 3… |
| 2026-12-08 19:32:48 | [SequenceProcessing](https://www.nuget.org/packages/SequenceProcessing) | 1.0.1 | SequenceProcessing | Package Description |
| 2026-12-08 19:50:00 | [AWSSDK.Startups](https://www.nuget.org/packages/AWSSDK.Startups) | 4.1.0 | Amazon Web Services | The Amazon Web Services SDK for .NET - Startups |
| 2026-12-08 19:52:43 | [Anarchy.Toolkit.Testing.Core](https://www.nuget.org/packages/Anarchy.Toolkit.Testing.Core) | 1.0.0 | Leandro Melão Medeiros | Shared fixtures and mockers for Core events, health metadata, and messaging con… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
