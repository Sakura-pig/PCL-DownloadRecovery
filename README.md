# PCL 下载恢复（PCL-DownloadRecovery）

> **PCL 官方已恢复 MC 下载功能。祝贺 PCL，祝贺龙腾猫跃！**
>
> 本仓库不再跟进更新，已归档。请直接使用 [PCL 官方版本](https://github.com/Meloong-Git/PCL/releases)。

PCL 官方 2.100.0.0 的更新说明：「在 PCL 登录过正版账号后，即可正常下载 MC、安装整合包！」下载功能已经回来，不再需要本仓库的补丁。

PCL 曾在 2.99.x 关掉 MC 下载：2.99.0.x 在编译期删掉相关代码；2.99.1.x 改成运行时判断开发者密钥；2.100.0.0 要登录正版账号才放行（`CanDownloadMc`）。

本仓库曾提供补丁工具：对官方 2.99.x 和 2.100.0.0 正式版打补丁，恢复下载功能和各处入口，除补丁点外与原版一致。现已停止维护。

## 下载

| 文件 | 用途 |
| --- | --- |
| `PCL_<版本>_MCfix.zip` | 修改包，解压即用（`Setup.ini` 已关闭更新提示） |
| `Plain Craft Launcher 2.exe` | 单个修复版 exe，替换原文件即可 |
| `PCLDownloadRecovery-Tool.zip` | 工具，给已有官方 PCL 自行打补丁（免装 .NET 8） |

替换前先备份。用自己数据文件夹的话，在 `PCL\Setup.ini` 加一行 `SystemSystemUpdate:3` 关掉更新提示。

## 工具用法

图形界面：解压后双击 `PCLDownloadRecovery.GUI.exe`，把官方 exe 拖进窗口，点「开始补丁」，会在原文件旁生成 `原文件名 (dl-restore).exe`。

命令行：

```
McRestorePatcher.exe "<官方 exe>" "<输出 exe>"
```

不带参数运行会提示拖入文件。工具自动识别版本，全部补丁成功才写出文件（失败返回非 0）。

## 补了什么

- **2.99.0.x**：编译期用 `RestrictMcDownload` 把受限分支折叠掉了，需要重建方法体：下载页版本列表、整合包安装（选择框 + 类型分发）、修改页 MC 卡片、资源页安装按钮；2.99.0.1 起另外恢复 7 处入口（左栏「原版」、资源页「安装整合包」、Mod 禁用页下载、启动页下载状态、导入整合包、空版本下载按钮、更新弹窗下载按钮）。
- **2.99.1.x / 2.99.2.x**：官方保留了功能代码，只由 `ModSecret.HasDeveloperKey()` 控制；工具把这 5 处下载相关判断改成 `true`，其余沿用官方实现。
- **2.100.0.0**：官方把开关收拢成 `ModDownload.CanDownloadMc`（= `HasDeveloperKey OrElse Settings("HintBuy")`，正版 Microsoft 登录成功后置真），下载相关判断都读它；工具让这个 getter 恒返回 `true`，其余沿用官方实现。

## 上游同步

源码同步自 [Meloong-Git/PCL](https://github.com/Meloong-Git/PCL)，最终为 `f034589`（2.100.0.0 正式版）。下游只多维护 `McRestorePatcher/`、`GUI/`、`.github/workflows/auto-patch.yml`、`README.md`；同步用 `git merge upstream/main`。

## 自动流水线

`auto-patch.yml` 每天检查上游 `最新正式版.zip`，打补丁、自检、发布 `v<版本>` Release（修改包和工具一起发）。仓库归档后 GitHub 会停用定时任务。

## 注意

- 仅适用于 2.99.0.x / 2.99.1.x / 2.99.2.x / 2.100.0.0；本仓库已归档，不再适配新版本。请使用 PCL 官方版本。
- 改过二进制，可能被杀软误报；官方更新可能覆盖修复版。

## 免责声明

非官方项目，与 PCL 开发者无关，PCL 版权归其作者与所属公司所有。

- 工具只读取本机 PCL 副本并生成新文件，不包含、也不分发 PCL 的代码或二进制。
- 修改后的 exe 可能被误报，请自行判断。
- PCL 移除下载是开发者为遵守法律法规所做的决定；使用本仓库可能违反当地法律法规，请自行确认并承担后果。
- 按「现状」提供，无任何担保；使用前请备份，损失自负。
- 仅供个人学习交流，请勿商用；建议支持官方版本。
