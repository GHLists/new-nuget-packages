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

## Latest list — 2026-12-26 06:20 UTC

New packages created between 2026-12-26 05:20 UTC and 2026-12-26 06:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T06-20-34-318919Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 05:21:47 | [Hmz.Core.Ai.Mcp](https://www.nuget.org/packages/Hmz.Core.Ai.Mcp) | 0.1.0 | Hmz | In-process bridge connecting Hmz.Core.Mcp catalog tools (IMcpToolExecutor) to H… |
| 2026-12-26 05:31:01 | [ValhallaTech.Security.IdentityModel](https://www.nuget.org/packages/ValhallaTech.Security.IdentityModel) | 1.0.0 | ValhallaTech | Makes and checks signed and encrypted JSON Web Tokens with the ValhallaTech hou… |
| 2026-12-26 05:31:03 | [ValhallaTech.Security.IdentityModel.AspNetCore](https://www.nuget.org/packages/ValhallaTech.Security.IdentityModel.AspNetCore) | 1.0.0 | ValhallaTech | ASP.NET Core setup for ValhallaTech token checks, and password rules for ASP.NE… |
| 2026-12-26 05:39:19 | [Verify.OfficeOpenXml](https://www.nuget.org/packages/Verify.OfficeOpenXml) | 1.0.0 | https://github.com/VerifyTest… | Extends Verify (https://github.com/VerifyTests/Verify) to allow verification of… |
| 2026-12-26 06:13:22 | [SealMark.Core](https://www.nuget.org/packages/SealMark.Core) | 1.0.0 | Wang125510 | Zero-dependency post-quantum (NIST FIPS 204 ML-DSA-65 + SHA3-512) invisible PDF… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
