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

## Latest list — 2027-01-02 07:19 UTC

New packages created between 2027-01-02 06:20 UTC and 2027-01-02 07:19 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T07-19-17-005435Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 06:27:11 | [Pebble.Json](https://www.nuget.org/packages/Pebble.Json) | 0.0.1 | Sverre Winkelmans | Explicit, allocation-conscious F# JSON codecs backed by System.Text.Json. |
| 2027-01-02 06:27:13 | [Pebble.Json.Oxpecker](https://www.nuget.org/packages/Pebble.Json.Oxpecker) | 0.0.1 | Sverre Winkelmans | Oxpecker integration for explicit Pebble.Json codecs. |
| 2027-01-02 06:50:06 | [AJut.UX.Gtk](https://www.nuget.org/packages/AJut.UX.Gtk) | 2.5.0 | AJ Badarni | C# / dotnet 10 / GTK 4 (Linux) controls & utility library, created by AJ Badarni |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
