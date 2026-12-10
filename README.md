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

## Latest list — 2026-12-10 18:19 UTC

New packages created between 2026-12-10 17:19 UTC and 2026-12-10 18:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T18-19-12-562646Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 17:26:02 | [PioneerRxAPI](https://www.nuget.org/packages/PioneerRxAPI) | 0.1.0 | Drew Crandall | A C# client library for the PioneerRx Enterprise API. Handles request signing,… |
| 2026-12-10 17:26:44 | [CheeseSolutions.Templates](https://www.nuget.org/packages/CheeseSolutions.Templates) | 0.10.0 | CheeseSolutions contributors | dotnet new templates for CheeseSolutions apps (cheese-app). |
| 2026-12-10 17:27:54 | [CData.Talkdesk](https://www.nuget.org/packages/CData.Talkdesk) | 26.0.9839 | CData Software, Inc. | Enables you to use standard drivers to connect to Talkdesk objects. Just specif… |
| 2026-12-10 17:27:55 | [CData.Talkdesk.EntityFrameworkCore10](https://www.nuget.org/packages/CData.Talkdesk.EntityFrameworkCore10) | 26.0.9839 | CData Software, Inc. | Enables you to use standard drivers to connect to Talkdesk objects. Just specif… |
| 2026-12-10 17:37:54 | [CData.SAPSuccessFactorsLMS](https://www.nuget.org/packages/CData.SAPSuccessFactorsLMS) | 26.0.9840 | CData Software, Inc. | Enables you to use standard drivers to connect to SAP SuccessFactors LMS object… |
| 2026-12-10 17:37:55 | [CData.SAPSuccessFactorsLMS.EntityFrameworkCore10](https://www.nuget.org/packages/CData.SAPSuccessFactorsLMS.EntityFrameworkCore10) | 26.0.9840 | CData Software, Inc. | Enables you to use standard drivers to connect to SAP SuccessFactors LMS object… |
| 2026-12-10 17:49:30 | [ForEach.Telephony.ThreeCx.Simulator](https://www.nuget.org/packages/ForEach.Telephony.ThreeCx.Simulator) | 0.1.0 | For-Each Smederevo | A fake 3CX PBX for development and test environments: the same OAuth2 token end… |
| 2026-12-10 17:49:31 | [ForEach.Telephony.Abstractions](https://www.nuget.org/packages/ForEach.Telephony.Abstractions) | 0.1.0 | For-Each Smederevo | The vendor-neutral contract of the ForEach.Telephony family: ICallEventSource (… |
| 2026-12-10 17:49:32 | [ForEach.Telephony.ThreeCx](https://www.nuget.org/packages/ForEach.Telephony.ThreeCx) | 0.1.0 | For-Each Smederevo | 3CX (V20) provider of ForEach.Telephony.Abstractions on the 3CX Call Control AP… |
| 2026-12-10 17:53:45 | [ProgRender.Avalonia3D](https://www.nuget.org/packages/ProgRender.Avalonia3D) | 1.0.0 | viachpaliy | Software (CPU) 3D mesh rendering controls for Avalonia: Viewport3D, ModelVisual… |
| 2026-12-10 17:55:23 | [TCProgramIntegration.FlowsAsCode](https://www.nuget.org/packages/TCProgramIntegration.FlowsAsCode) | 1.10.3 | Mohammed Elhasnaoui | Edit Power Automate cloud flows of Dataverse solutions as local JSON files, dif… |
| 2026-12-10 17:55:45 | [TCProgramIntegration.SolutionDelta](https://www.nuget.org/packages/TCProgramIntegration.SolutionDelta) | 0.5.3 | Mohammed Elhasnaoui | Push changed forms and views from a pac-unpacked Dataverse solution folder dire… |
| 2026-12-10 17:55:48 | [TCProgramIntegration.SchemaAsCode](https://www.nuget.org/packages/TCProgramIntegration.SchemaAsCode) | 0.5.3 | Mohammed Elhasnaoui | Create and update Dataverse tables, columns, choices, status reasons, relations… |
| 2026-12-10 17:56:03 | [TCProgramIntegration.CommandButtons](https://www.nuget.org/packages/TCProgramIntegration.CommandButtons) | 1.5.3 | Mohammed Elhasnaoui | Create or update modern model-driven command bar buttons from dist/deploy.json… |
| 2026-12-10 17:59:18 | [Gue.Host.Browser](https://www.nuget.org/packages/Gue.Host.Browser) | 1.1.0 | Jeff Nyman | Browser host for the Gue interpreters: a canvas, Web Audio, keyboard and mouse,… |
| 2026-12-10 18:04:26 | [Pleccative](https://www.nuget.org/packages/Pleccative) | 0.1.0 | Pleccative contributors | Three-sign integer arithmetic for .NET. Parse \|3, add by magnitude cancellation… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
