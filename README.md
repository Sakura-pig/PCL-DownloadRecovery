# PCL 下载恢复（PCL-DownloadRecovery）

PCL 从 2.99.0.0 正式版开始去掉了 MC 下载功能：下载页的「原版」入口被替换成一条红色提示，整合包、修改页里的安装入口也一起关掉了。2.99.0.1 把「原版」「游戏资源」入口从下载页左栏藏了起来；2.99.1.x 又改成运行时判断——功能代码都保留，只有带开发者密钥时才放行。

这个仓库提供补丁工具和自动流水线：对官方发布的任意 PCL 2.99.x 正式版打补丁，把下载功能和各处入口加回来，产物除了补丁点之外与原版一致。

## 下载哪个

Release 里有两类文件，按需要选：

### 修改包（开箱即用）

适合只想直接用的：

- `PCL_<版本>_MCfix.zip`：便携包，解压即用（内含 `PCL\Setup.ini`，已关闭更新提示）
- `Plain Craft Launcher 2.exe`：单个 exe，替换你现有的 PCL 即可（替换前先备份）

### 工具（自行打补丁）

适合已有官方 PCL、想自己动手的：

- `PCLDownloadRecovery-Tool.zip`：图形界面 + 命令行补丁器
- 免安装：.NET Framework 4.8 由 Windows 自带，不用另外装 .NET 8

启动器会检查更新。为防止修复版被自动更新覆盖，修改包里的 `Setup.ini` 已经写好 `SystemSystemUpdate:3`；如果你用的是自己的数据文件夹，在 `PCL\Setup.ini` 里加一行 `SystemSystemUpdate:3`，或者在设置里把更新改成「关闭更新提示」。

## 工具用法

### 图形界面

1. 解压 `PCLDownloadRecovery-Tool.zip`；
2. 双击 `PCLDownloadRecovery.GUI.exe`；
3. 把官方 PCL 的 exe 拖进窗口，或点「浏览…」选择；
4. 点「开始补丁」，会在原文件旁边生成 `原文件名 (dl-restore).exe`；
5. 用生成的文件替换原 PCL（替换前先备份）。

补丁过程会显示在窗口里，失败时会提示原因，不会写出半成品。

### 命令行

```
McRestorePatcher.exe "<官方 exe>" "<输出 exe>"
```

也可以不带参数运行，按提示把 PCL 的 exe 拖进窗口。工具会自动识别版本，输出每处补丁的状态（OK / SKIP / FAIL），全部成功才会写出文件，任何必需补丁失败都会返回非 0。

辅助模式（调试用）：

```
McRestorePatcher.exe --dump <exe> PCL.PageDownloadLeft .ctor
McRestorePatcher.exe --refs <exe> get_ItemInstall
McRestorePatcher.exe --strings <exe> "相关法律法规"
```

## 从源码构建

需要 .NET 8 SDK（只用来编译，产物本身只依赖 .NET Framework 4.8）：

```
dotnet build McRestorePatcher/McRestorePatcher.csproj -c Release
csc /target:winexe /out:GUI\PCLDownloadRecovery.GUI.exe /reference:System.Windows.Forms.dll /reference:System.Drawing.dll GUI\PatchTool.cs
```

## 自动流水线

`.github/workflows/auto-patch.yml` 每天检查一次官方仓库（Meloong-Git/PCL）的 `最新正式版.zip`：

1. 取出官方最新版 exe；
2. 用 `McRestorePatcher` 打补丁（自动识别版本，匹配失败会直接退出）；
3. 对产物再跑一次补丁做自检（必须全部跳过且退出码 0）；
4. 同时生成修改包和工具包，发布 `v<版本号>` 的 Release。

如果某次官方更新把代码结构改得对不上，流水线会失败并自动开 Issue，需要人工适配补丁工具。也可以在 Actions 页面手动触发。

## 上游同步

本仓库是 [Meloong-Git/PCL](https://github.com/Meloong-Git/PCL) 的下游镜像，源码部分与上游保持同步，当前同步到 `827f9a3`（2.99.1.1 正式版，2026-12-07）。

下游只额外维护这几个文件，其余目录与上游一致：

- `McRestorePatcher/`：补丁器
- `GUI/`：图形界面
- `.github/workflows/auto-patch.yml`：自动发版流水线
- `README.md`：本说明

同步方式：`git fetch upstream main && git merge upstream/main`，冲突时保留上面这些文件。

## 补了什么

官方有两种限制方式，工具按版本自动选择：

- **2.99.0.x**：编译期用 `RestrictMcDownload` 常量把受限分支折叠掉，旧逻辑不在二进制里，需要按「语义锚点 + 折叠形态」逐处重建。核心 5 处，2.99.0.1 起额外有 7 处入口隐藏。
- **2.99.1.x**：功能代码都在，只由 `ModSecret.HasDeveloperKey()`（开发者密钥）在运行时决定是否执行；工具把这几个下载相关方法里的开关调用替换成 `true`，其余沿用官方实现。

下表按 2.99.0.x 的 12 处列出；2.99.1.x 只涉及其中带下载动作的几处：

| 位置 | 恢复内容 |
| --- | --- |
| `PageDownloadInstall.LoaderInit` | 加载器改回 `DlClientListLoader`，下载页能正常拉版本列表 |
| `ModModpack.ModpackInstall()` | 「安装整合包」恢复文件选择框和后台安装 |
| `ModModpack.ModpackInstall(File)` | 恢复整合包类型分发（CurseForge / HMCL / MMC / MCBBS / Modrinth / 启动器包 / 普通压缩包） |
| `PageDownloadModify.LoadInstanceFinished` | 修改页的「MC 版本」卡片恢复显示 |
| `PageDownloadResourceDetail.InitializeStackResourceVersions` | 整合包版本列表恢复「安装」按钮 |
| `PageDownloadLeft..ctor` | 恢复下载页左栏的「原版游戏」入口和「游戏资源」分组标题 |
| `PageResource.set_PageType` | 资源页恢复「安装整合包」按钮 |
| `PageInstanceModDisabled.BtnDownload_Loaded` | Mod 禁用页恢复「下载」按钮 |
| `PageLaunchLeft.RefreshButtonsUI` | 没有可用版本时恢复「下载游戏」引导状态 |
| `PageSelectLeft.McFolderListUI` | 恢复「导入整合包」列表项 |
| `PageSelectRight.McInstanceListUI` | 空版本时恢复「下载」按钮 |
| `ModMinecraft.McDownloadClientUpdateHint` | MC 更新提示弹窗恢复「下载」按钮 |

2.99.1.x 的改动面比 2.99.0.x 小得多：只解除开关，不重建方法体，几处入口界面官方本来就已经放出来了。

## 容错设计

官方的合规改动基本是「同一套代码换文案 / 换折叠结果」，所以补丁匹配做了比较宽的容错，避免官方小改一下就失效：

- 锚点按成员名（`get_ItemInstall`、`set_Visibility` 等）而不是偏移量，忽略 nop 填充；
- 常量匹配兼容 `ldc.i4.0~8`、`ldc.i4`、`ldc.i4.s` 各种编码；
- 文案锚点（如合规异常文本）失效时，退回结构特征定位（例如 `ldstr + new Exception(string) + throw` 的形态）；
- 每处补丁带幂等检查，重复运行只会全部 SKIP，不会二次修改；
- 版本不匹配或必需补丁缺失时拒绝输出，宁可失败也不产出坏 exe。

## 验证

打开启动器，进入「下载」→「原版」，能看到 Mojang 的版本列表就说明补丁生效了。整合包列表的安装按钮、修改页的版本卡片也应该是正常状态。

## 注意

- 适用于官方 **2.99.0.x / 2.99.1.x 系列**。更老的版本本来就没有限制；更新的版本如果结构大改，需要按 Issue 提示人工适配。
- 改过二进制，部分杀毒软件可能误报。
- 官方后续更新可能会覆盖修复版，记得关掉更新提示。

## 免责声明

本仓库不是 PCL 官方项目，与 PCL 开发者无关；PCL 及其相关知识产权归其作者与所属公司所有。

- 工具只读取你本机的 PCL 副本，在它旁边生成一个新文件，不包含、也不分发 PCL 的代码或二进制。
- 修改后的 exe 可能被杀毒软件误报，请自行判断。
- PCL 移除下载功能是开发者为遵守相关法律法规所做的决定。使用本仓库的内容可能违反当地法律法规或平台规则，请自行确认所在地的相关规定，并承担全部后果。
- 本仓库按「现状」提供，不提供任何明示或暗示的担保。使用前请备份原文件，因使用本仓库造成的任何直接或间接损失，由使用者自行承担。
- 仅供个人学习、研究与技术交流，请勿用于商业用途；建议支持官方版本。

## 关于本仓库

源码目录与上游 Meloong-Git/PCL 保持同步（见上文「上游同步」），方便对照版本、调试补丁。补丁工具在 `McRestorePatcher/`，图形界面在 `GUI/`。

本仓库的源码部分遵循上游协议，详见 [LICENCE](LICENCE)。
