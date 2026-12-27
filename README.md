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

## Latest list — 2026-12-27 05:22 UTC

New packages created between 2026-12-27 04:19 UTC and 2026-12-27 05:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T05-22-44-064363Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 04:26:46 | [AppMare.Mauneo.Maui](https://www.nuget.org/packages/AppMare.Mauneo.Maui) | 1.2.1 | AppMare | .NET MAUI for the web: run your MAUI app in the browser as a real website. Your… |
| 2026-12-27 04:29:41 | [Shmuelie.MSBuild.MsixPackaging.Templates](https://www.nuget.org/packages/Shmuelie.MSBuild.MsixPackaging.Templates) | 1.2.0 | Shmueli Englard | dotnet new, Visual Studio, and JetBrains Rider project and item templates for S… |
| 2026-12-27 04:42:47 | [EdgeSync.SequenceGuard](https://www.nuget.org/packages/EdgeSync.SequenceGuard) | 1.0.0 | Rambabu Budithe | Thread-safe, bounded sequence tracking for IoT telemetry. Detect gaps, duplicat… |
| 2026-12-27 04:45:23 | [Fungusware.UniversalFS](https://www.nuget.org/packages/Fungusware.UniversalFS) | 2026.12.27.444 | Fungusware | One async, System.IO-style API for any file system, with providers discovered a… |
| 2026-12-27 04:45:25 | [Fungusware.UniversalFS.AzureBlob](https://www.nuget.org/packages/Fungusware.UniversalFS.AzureBlob) | 2026.12.27.444 | Fungusware | Azure Blob Storage provider for Fungusware.UniversalFS. |
| 2026-12-27 04:45:28 | [Fungusware.UniversalFS.Ftp](https://www.nuget.org/packages/Fungusware.UniversalFS.Ftp) | 2026.12.27.444 | Fungusware | FTP and FTPS provider for Fungusware.UniversalFS, built on FluentFTP. |
| 2026-12-27 04:45:30 | [Fungusware.UniversalFS.Nfs](https://www.nuget.org/packages/Fungusware.UniversalFS.Nfs) | 2026.12.27.444 | Fungusware | NFS (v3, v4.0, v4.1) provider for Fungusware.UniversalFS, built on the Funguswa… |
| 2026-12-27 04:45:33 | [Fungusware.UniversalFS.S3](https://www.nuget.org/packages/Fungusware.UniversalFS.S3) | 2026.12.27.444 | Fungusware | Amazon S3 and S3-compatible (MinIO, Backblaze B2, Wasabi, Cloudflare R2, Ceph)… |
| 2026-12-27 04:45:35 | [Fungusware.UniversalFS.Sftp](https://www.nuget.org/packages/Fungusware.UniversalFS.Sftp) | 2026.12.27.444 | Fungusware | SFTP provider for Fungusware.UniversalFS, built on SSH.NET. |
| 2026-12-27 04:45:37 | [Fungusware.UniversalFS.Smb](https://www.nuget.org/packages/Fungusware.UniversalFS.Smb) | 2026.12.27.444 | Fungusware | SMB (Windows share / Samba) provider for Fungusware.UniversalFS, built on SMBLi… |
| 2026-12-27 05:01:56 | [WasmOffice.Native.linux-arm64](https://www.nuget.org/packages/WasmOffice.Native.linux-arm64) | 0.0.5 | WasmOffice contributors | Prebuilt linux-arm64 native runtime (libwasmoffice_native.so) for the WasmOffic… |
| 2026-12-27 05:01:57 | [WasmOffice.Native.osx-arm64](https://www.nuget.org/packages/WasmOffice.Native.osx-arm64) | 0.0.5 | WasmOffice contributors | Prebuilt osx-arm64 native runtime (libwasmoffice_native.dylib) for the WasmOffi… |
| 2026-12-27 05:01:59 | [WasmOffice.Native.win-x64](https://www.nuget.org/packages/WasmOffice.Native.win-x64) | 0.0.5 | WasmOffice contributors | Prebuilt win-x64 native runtime (wasmoffice_native.dll) for the WasmOffice .NET… |
| 2026-12-27 05:02:00 | [WasmOffice.Native.linux-x64](https://www.nuget.org/packages/WasmOffice.Native.linux-x64) | 0.0.5 | WasmOffice contributors | Prebuilt linux-x64 native runtime (libwasmoffice_native.so) for the WasmOffice… |
| 2026-12-27 05:02:00 | [WasmOffice](https://www.nuget.org/packages/WasmOffice) | 0.0.5 | WasmOffice contributors | .NET P/Invoke SafeHandle bindings for the WasmOffice native C ABI (ABI 19). |
| 2026-12-27 05:11:29 | [EdgeSync.DeviceHealth](https://www.nuget.org/packages/EdgeSync.DeviceHealth) | 1.0.0 | Rambabu Budithe | Track device heartbeat freshness, reported faults and explicit disconnects in .… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
