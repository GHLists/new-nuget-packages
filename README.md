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

## Latest list — 2027-01-02 11:18 UTC

New packages created between 2027-01-02 10:21 UTC and 2027-01-02 11:18 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T11-18-39-957614Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 10:25:30 | [RSafeRouteIds](https://www.nuget.org/packages/RSafeRouteIds) | 1.0.0 | Rahul Shreebastav | Encrypted, tamper-proof route IDs for .NET using Data Protection. |
| 2027-01-02 10:29:21 | [Cemiori.Typst.Native.win-x64](https://www.nuget.org/packages/Cemiori.Typst.Native.win-x64) | 0.15.1 | Cemiori | Native Windows x64 runtime library (static MSVC CRT) for Cemiori.Typst.Native (… |
| 2027-01-02 10:29:23 | [Cemiori.Typst.Native.linux-x64](https://www.nuget.org/packages/Cemiori.Typst.Native.linux-x64) | 0.15.1 | Cemiori | Native Linux x64 runtime library for Cemiori.Typst.Native (in-process Typst 0.1… |
| 2027-01-02 10:29:26 | [Cemiori.Typst.Native.linux-arm64](https://www.nuget.org/packages/Cemiori.Typst.Native.linux-arm64) | 0.15.1 | Cemiori | Native Linux arm64 runtime library for Cemiori.Typst.Native (in-process Typst 0… |
| 2027-01-02 10:29:28 | [Cemiori.Typst.Native.osx-arm64](https://www.nuget.org/packages/Cemiori.Typst.Native.osx-arm64) | 0.15.1 | Cemiori | Native macOS arm64 (Apple Silicon) runtime library for Cemiori.Typst.Native (in… |
| 2027-01-02 10:29:30 | [Cemiori.Typst.Native](https://www.nuget.org/packages/Cemiori.Typst.Native) | 0.15.1 | Cemiori | All-in-one meta-package providing prebuilt native Typst 0.15.1 compilation libr… |
| 2027-01-02 10:38:43 | [Evariops.IO.Rings.Kestrel](https://www.nuget.org/packages/Evariops.IO.Rings.Kestrel) | 0.1.0 | Evariops | Kestrel on io_uring (Linux): the network connections of ASP.NET Core accepted,… |
| 2027-01-02 10:38:43 | [Evariops.IO.Rings.Network](https://www.nuget.org/packages/Evariops.IO.Rings.Network) | 0.1.0 | Evariops | The network on io_uring (Linux), for a server of one's own: TCP connections, th… |
| 2027-01-02 10:38:44 | [Evariops.IO.Rings](https://www.nuget.org/packages/Evariops.IO.Rings) | 0.1.0 | Evariops | The kernel's I/O rings for .NET, and files on them: async-only disk I/O on io_u… |
| 2027-01-02 10:41:59 | [BinaryVibrance.Cairnel.Command](https://www.nuget.org/packages/BinaryVibrance.Cairnel.Command) | 0.7.0 | AtomicBlom | The command cairnel, for whoever works on a game and the programs that help the… |
| 2027-01-02 10:48:33 | [Cubicle.PublicApi](https://www.nuget.org/packages/Cubicle.PublicApi) | 1.0.0 | Fooxboy | Клиент публичного API Cubicle для сторонних приложений и лаунчеров: вход, катал… |
| 2027-01-02 11:11:52 | [SlimBridge.WinUI](https://www.nuget.org/packages/SlimBridge.WinUI) | 1.1.0 | Project Flora | The SlimBridge WinUI 3 adapter: the protocol transport on the WinRT CoreWebView… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
