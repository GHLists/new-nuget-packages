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

## Latest list — 2026-12-15 13:21 UTC

New packages created between 2026-12-15 12:21 UTC and 2026-12-15 13:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T13-21-19-042646Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 12:22:57 | [UblValidator.Net](https://www.nuget.org/packages/UblValidator.Net) | 0.1.0 | Fatih Akarsu | UBL XSD + Schematron validation for .NET. Built-in GİB UBL-TR (e-Fatura / e-Arş… |
| 2026-12-15 12:23:55 | [Searchus](https://www.nuget.org/packages/Searchus) | 0.1.0 | vdasus | fzf-style fuzzy search for .NET: subsequence matching with fzf scoring, ranking… |
| 2026-12-15 12:23:57 | [Searchus.Avalonia](https://www.nuget.org/packages/Searchus.Avalonia) | 0.1.0 | vdasus | Avalonia controls for Searchus fzf-style fuzzy search: a FuzzyComboBox with ran… |
| 2026-12-15 12:23:59 | [Searchus.Blazor](https://www.nuget.org/packages/Searchus.Blazor) | 0.1.0 | vdasus | Blazor fuzzy-search combo box built on Searchus: fzf-style matching, ranked res… |
| 2026-12-15 12:24:00 | [Searchus.WinForms](https://www.nuget.org/packages/Searchus.WinForms) | 0.1.0 | vdasus | fzf-style fuzzy search for Windows Forms: filters and sorts ComboBox, ListBox a… |
| 2026-12-15 12:24:01 | [Searchus.Wpf](https://www.nuget.org/packages/Searchus.Wpf) | 0.1.0 | vdasus | fzf-style fuzzy search for WPF: an attached behavior for editable ComboBox and… |
| 2026-12-15 12:33:01 | [Shofli.linux-arm64](https://www.nuget.org/packages/Shofli.linux-arm64) | 0.1.0 | Moaid Hathot | Shofli watches videos so you don't have to: paste a YouTube (or any) video link… |
| 2026-12-15 12:33:07 | [Shofli.linux-x64](https://www.nuget.org/packages/Shofli.linux-x64) | 0.1.0 | Moaid Hathot | Shofli watches videos so you don't have to: paste a YouTube (or any) video link… |
| 2026-12-15 12:33:13 | [Shofli.osx-arm64](https://www.nuget.org/packages/Shofli.osx-arm64) | 0.1.0 | Moaid Hathot | Shofli watches videos so you don't have to: paste a YouTube (or any) video link… |
| 2026-12-15 12:33:18 | [Shofli.osx-x64](https://www.nuget.org/packages/Shofli.osx-x64) | 0.1.0 | Moaid Hathot | Shofli watches videos so you don't have to: paste a YouTube (or any) video link… |
| 2026-12-15 12:33:23 | [Shofli.win-arm64](https://www.nuget.org/packages/Shofli.win-arm64) | 0.1.0 | Moaid Hathot | Shofli watches videos so you don't have to: paste a YouTube (or any) video link… |
| 2026-12-15 12:33:29 | [Shofli.win-x64](https://www.nuget.org/packages/Shofli.win-x64) | 0.1.0 | Moaid Hathot | Shofli watches videos so you don't have to: paste a YouTube (or any) video link… |
| 2026-12-15 12:33:30 | [Shofli](https://www.nuget.org/packages/Shofli) | 0.1.0 | Moaid Hathot | Shofli watches videos so you don't have to: paste a YouTube (or any) video link… |
| 2026-12-15 12:36:24 | [NkkinSoft.Sqlite.Raw](https://www.nuget.org/packages/NkkinSoft.Sqlite.Raw) | 1.2.0 | NkkinSoft | Modern .NET 10/.NET 11 native SQLite provider for NkkinSqlite. Forked from SQLi… |
| 2026-12-15 12:50:54 | [Engobe.Plugin.ContactForm](https://www.nuget.org/packages/Engobe.Plugin.ContactForm) | 1.0.0 | PepperPix | Accessible contact forms for Engobe. Currently requires Nanopix form hosting or… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
