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

## Latest list — 2026-12-03 07:20 UTC

New packages created between 2026-12-03 06:21 UTC and 2026-12-03 07:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T07-20-55-942759Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 06:26:42 | [Umbraco.Community.DynamicImages](https://www.nuget.org/packages/Umbraco.Community.DynamicImages) | 1.0.0-rc01 | Paul Seal | Generates Open Graph / social share images from your content on publish, design… |
| 2026-12-03 06:26:43 | [Umbraco.Community.DynamicImages.uSync](https://www.nuget.org/packages/Umbraco.Community.DynamicImages.uSync) | 1.0.0-rc01 | Paul Seal | uSync handlers for Umbraco.Community.DynamicImages: moves its template and font… |
| 2026-12-03 06:52:41 | [YuiForms](https://www.nuget.org/packages/YuiForms) | 0.1.0 | Yui | 适用于桌面软件和上位机的 WinForms 控件库，包含节点流程编辑器、主题、树表格、报警、趋势、轴位置和料槽视图。 |
| 2026-12-03 07:06:50 | [Tubatools.MinecraftLauncher](https://www.nuget.org/packages/Tubatools.MinecraftLauncher) | 1.0.10 | 图吧工具箱 | 我的世界启动器：现代 Minecraft 界面、一键安装原版/Fabric/Quilt/Forge/NeoForge、Modrinth 模组光影资源包、微软正… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
