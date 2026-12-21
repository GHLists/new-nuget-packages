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

## Latest list — 2026-12-21 17:20 UTC

New packages created between 2026-12-21 16:20 UTC and 2026-12-21 17:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T17-20-17-360608Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-21 16:30:31 | [Togglemint.Cli](https://www.nuget.org/packages/Togglemint.Cli) | 0.1.0 | Togglemint | The togglemint command-line tool: save an environment's flag rules to a file (o… |
| 2026-12-21 16:30:31 | [Togglemint.OpenFeature](https://www.nuget.org/packages/Togglemint.OpenFeature) | 0.1.0 | Togglemint | OpenFeature provider for Togglemint: in-process evaluation through the .NET SDK… |
| 2026-12-21 16:30:32 | [Togglemint.Client](https://www.nuget.org/packages/Togglemint.Client) | 0.1.0 | Togglemint | .NET SDK for Togglemint: local flag evaluation with live updates for servers, r… |
| 2026-12-21 16:40:05 | [Acta](https://www.nuget.org/packages/Acta) | 1.0.0 | Marko Voncina | Durable execution for .NET: workflows and jobs as plain C# handlers, with recor… |
| 2026-12-21 16:40:05 | [Acta.SqlServer](https://www.nuget.org/packages/Acta.SqlServer) | 1.0.0 | Marko Voncina | Acta on SQL Server: durable workflows and jobs for .NET, stored as rows in the… |
| 2026-12-21 16:40:05 | [Acta.Sqlite](https://www.nuget.org/packages/Acta.Sqlite) | 1.0.0 | Marko Voncina | Acta on SQLite: durable workflows and jobs for .NET in one embedded database fi… |
| 2026-12-21 16:40:06 | [Acta.Dashboard](https://www.nuget.org/packages/Acta.Dashboard) | 1.0.0 | Marko Voncina | Acta.Dashboard is the embedded web dashboard for Acta, a Svelte app the host se… |
| 2026-12-21 16:40:06 | [Acta.Postgres](https://www.nuget.org/packages/Acta.Postgres) | 1.0.0 | Marko Voncina | Acta on PostgreSQL: durable workflows and jobs for .NET, stored as rows in the… |
| 2026-12-21 16:40:06 | [Acta.AspNetCore](https://www.nuget.org/packages/Acta.AspNetCore) | 1.0.0 | Marko Voncina | Acta.AspNetCore maps the Acta HTTP API: query endpoints over IJobs, optional jo… |
| 2026-12-21 16:40:07 | [Acta.EntityFrameworkCore](https://www.nuget.org/packages/Acta.EntityFrameworkCore) | 1.0.0 | Marko Voncina | Acta.EntityFrameworkCore stages an Acta job on a DbContext, and the context's S… |
| 2026-12-21 16:40:07 | [Acta.Testing](https://www.nuget.org/packages/Acta.Testing) | 1.0.0 | Marko Voncina | Acta.Testing provides ActaTestHost, a test-framework-agnostic harness (xUnit, N… |
| 2026-12-21 16:41:12 | [RealtimeRegister](https://www.nuget.org/packages/RealtimeRegister) | 0.1.0 | Realtime Register BV | The .NET client for the Realtime Register API: domains, contacts, DNS, SSL cert… |
| 2026-12-21 16:47:28 | [CloudyWing.DesktopKit.Core](https://www.nuget.org/packages/CloudyWing.DesktopKit.Core) | 0.1.0 | 周尚緯 | 桌面 App 的核心共用套件，提供原子檔案儲存、泛型 JSON 設定儲存（含設定檔版本遷移與出廠範本）、使用者資料目錄、輪替檔案記錄、忙碌狀態協調（含作業鍵觀… |
| 2026-12-21 16:47:29 | [CloudyWing.DesktopKit.Hosting](https://www.nuget.org/packages/CloudyWing.DesktopKit.Hosting) | 0.1.0 | 周尚緯 | DesktopKit 的 WPF Blazor Hybrid 啟動流程組裝：以 Generic Host 建立服務容器，依固定順序執行 Velopack、We… |
| 2026-12-21 16:47:30 | [CloudyWing.DesktopKit.MudBlazor](https://www.nuget.org/packages/CloudyWing.DesktopKit.MudBlazor) | 0.1.0 | 周尚緯 | 桌面 App 的 MudBlazor 共用套件，提供共用調色盤、主題模式偏好與切換選單、基底 CSS、版面骨架與頁面標題、設定頁共用區塊（外觀、關閉行為、開機… |
| 2026-12-21 16:47:31 | [CloudyWing.DesktopKit.Security](https://www.nuget.org/packages/CloudyWing.DesktopKit.Security) | 0.1.0 | 周尚緯 | 桌面 App 的機密保護套件，提供以 Windows DPAPI 保護位元組與字串的介面與實作。只支援 Windows。 |
| 2026-12-21 16:47:33 | [CloudyWing.DesktopKit.Testing.Components](https://www.nuget.org/packages/CloudyWing.DesktopKit.Testing.Components) | 0.1.0 | 周尚緯 | DesktopKit 的 bUnit 元件測試支援：寬鬆 JSInterop 與 MudBlazor 服務的測試基底、對話框與彈出層容器、依文字與標籤查詢元素… |
| 2026-12-21 16:47:34 | [CloudyWing.DesktopKit.Testing.Desktop](https://www.nuget.org/packages/CloudyWing.DesktopKit.Testing.Desktop) | 0.1.0 | 周尚緯 | DesktopKit 的 FlaUI 桌面 UI 測試支援：以暫存資料目錄啟動 App、等待啟動完成標記、依名稱與型別等待元素、讀取 WebView 內對話框… |
| 2026-12-21 16:47:35 | [CloudyWing.DesktopKit.Updates](https://www.nuget.org/packages/CloudyWing.DesktopKit.Updates) | 0.1.0 | 周尚緯 | 桌面 App 的更新套件，包裝 Velopack 並提供更新狀態機、套用前檢查與 Hook、啟動與定時檢查，以及以忙碌協調器判定的更新閘門。不依賴 Blazo… |
| 2026-12-21 16:47:36 | [CloudyWing.DesktopKit.Updates.MudBlazor](https://www.nuget.org/packages/CloudyWing.DesktopKit.Updates.MudBlazor) | 0.1.0 | 周尚緯 | 桌面 App 的更新設定元件，提供更新設定面板、AppBar「可套用」更新提示與啟動觸發元件。 |
| 2026-12-21 16:47:38 | [CloudyWing.DesktopKit.Wpf](https://www.nuget.org/packages/CloudyWing.DesktopKit.Wpf) | 0.1.0 | 周尚緯 | 桌面 App 的 WPF 宿主共用套件，提供 BlazorWebView 宿主、WebView 權限預設拒絕、WebView 重建、單一執行個體與啟動參數傳遞… |
| 2026-12-21 17:02:39 | [CloudyWing.DesktopKit.Templates](https://www.nuget.org/packages/CloudyWing.DesktopKit.Templates) | 0.1.0 | 周尚緯 | DesktopKit 的 dotnet new 專案範本：產生以 DesktopKit.Hosting 啟動、介面採用 MudBlazor 的 WPF Bla… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
