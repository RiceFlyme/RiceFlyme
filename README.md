# RiceFlyme 的 Avalonia 桌面工具集

基于 **Avalonia UI 12 + .NET 10（C#）** 开发的一组 Windows 桌面工具，统一为**绿色免安装的自包含单文件 zip**（win-x64，解压即用，无需安装运行时）。

![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![Avalonia 12](https://img.shields.io/badge/Avalonia-12-5B2D8E?logo=avalonia&logoColor=white)
![C#](https://img.shields.io/badge/C%23-10-239120?logo=csharp&logoColor=white)
![Windows 10/11](https://img.shields.io/badge/Windows-10%2F11-0078D4?logo=windows&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

> 所有项目均为个人学习与日常运维用途，代码开源（MIT）。系统操作类工具（PE 安装、备份还原、UUP 精简、软件安装等）请先备份重要数据，并以管理员身份运行。

---

## 日常工具

| 项目 | 简介 | 版本 | 下载 |
|---|---|---|---|
| **[Avalonia-Toolbox](https://github.com/RiceFlyme-Avalonia/Avalonia-Toolbox)** 多功能软件工具箱 | 软件分类启动、网站导航、文档/工具快捷方式、系统命令、Steam 游戏图标解析、多皮肤与窗口个性化 | v1.0.16 | [Releases](https://github.com/RiceFlyme-Avalonia/Avalonia-Toolbox/releases/latest) |
| **[Avalonia-Player](https://github.com/RiceFlyme-Avalonia/Avalonia-Player)** 媒体播放器 | FFmpeg 解码，在线搜索 / 本地歌曲 / 播放页三种模式，支持 ape/flac/mp3，歌词写真、下载、多皮肤与欢迎窗口 | v1.0.15 | [Releases](https://github.com/RiceFlyme-Avalonia/Avalonia-Player/releases/latest) |
| **[Avalonia-Todo](https://github.com/RiceFlyme-Avalonia/Avalonia-Todo)** 待办事项 | 任务勾选、顺序执行、命令构建器，复刻 AutoIt 版三大类功能与多页表单，JSON 持久化 | v1.0.0 | [Releases](https://github.com/RiceFlyme-Avalonia/Avalonia-Todo/releases/latest) |
| **[Avalonia-MihoyoCacheExtractor](https://github.com/RiceFlyme-Avalonia/Avalonia-MihoyoCacheExtractor)** 米哈游启动器视频/图片提取 | 扫描米哈游启动器缓存提取 webm 视频与 webp 图片，支持在线下载、下载失败分片拼接兜底、链接复制与批量导出 | v2.0.0 | [Releases](https://github.com/RiceFlyme-Avalonia/Avalonia-MihoyoCacheExtractor/releases/latest) |

## 系统部署与维护

| 项目 | 简介 | 版本 | 下载 |
|---|---|---|---|
| **[Avalonia-UupDist](https://github.com/RiceFlyme-Avalonia/Avalonia-UupDist)** UUP 系统分发工具 | 在线 UUP 查询下载 / ISO 转换、成品 ISO 直接精简、驱动集成、无人值守定制、组件精简与系统优化 | v1.0.37 | [Releases](https://github.com/RiceFlyme-Avalonia/Avalonia-UupDist/releases/latest) |
| **[Avalonia-PeInstaller](https://github.com/RiceFlyme-Avalonia/Avalonia-PeInstaller)** PE 硬盘安装工具 | wim/sdi 与附加文件部署、BCD 引导写入、PE ISO 引导菜单扫描、安装台账与一键完整卸载 | v1.0.0 | [Releases](https://github.com/RiceFlyme-Avalonia/Avalonia-PeInstaller/releases/latest) |
| **[Avalonia-BackupRestore](https://github.com/RiceFlyme-Avalonia/Avalonia-BackupRestore)** 备份还原 | 磁盘/分区镜像备份与还原、镜像校验与信息查看，原生 WMI 枚举，兼容 Windows PE | v1.0.0 | [Releases](https://github.com/RiceFlyme-Avalonia/Avalonia-BackupRestore/releases/latest) |
| **[Avalonia-OfficeInstaller](https://github.com/RiceFlyme-Avalonia/Avalonia-OfficeInstaller)** Office 在线安装 | 基于微软 ODT 部署 Office / Visio，组件、位宽、语言、快捷方式与激活模式可选 | v1.0.2 | [Releases](https://github.com/RiceFlyme-Avalonia/Avalonia-OfficeInstaller/releases/latest) |
| **[pwsh-min](https://github.com/RiceFlyme-Avalonia/pwsh-min)** pwsh 极简版 · PowerShell 7.6.6 绿色运行时（PE 依赖） | 基于微软 PowerShell 7.6.6 的免安装便携版（解压约 116 MB，MIT），PE 无系统 PowerShell 时供脚本类工具调用；解压即用，可放 exe 同级 / 套装根 / PEtools，也可用官方完整版替代 | v7.6.6 | [Releases](https://github.com/RiceFlyme-Avalonia/pwsh-min/releases/latest) |

## 软件安装

| 项目 | 简介 | 版本 | 下载 |
|---|---|---|---|
| **[Avalonia-OnlineAppInstaller](https://github.com/RiceFlyme-Avalonia/Avalonia-OnlineAppInstaller)** 软件在线安装器 | 内置分类清单，基于 WinGet / PowerShell 静默安装与批量升级，支持 x64 / ARM64 | v1.0.0 | [Releases](https://github.com/RiceFlyme-Avalonia/Avalonia-OnlineAppInstaller/releases/latest) |
| **[Avalonia-OfflineAppInstaller](https://github.com/RiceFlyme-Avalonia/Avalonia-OfflineAppInstaller)** 软件离线安装器 | 本地安装包 / 离线源清单批量静默安装，面向 PE、内网与无网络环境 | v1.0.0 | [Releases](https://github.com/RiceFlyme-Avalonia/Avalonia-OfflineAppInstaller/releases/latest) |

---

## 使用说明

- 每个仓库的 **Releases** 页面提供 `Avalonia-<项目>-v<版本>-win-x64.zip`，解压后运行对应 `.exe` 即可，无需安装 .NET 运行时（自包含）。
- 程序未做代码签名，首次运行若出现 SmartScreen 提示，请选择 **“更多信息 → 仍要运行”**。
- 播放器 Release 已附带 FFmpeg 原生运行库（LGPL-2.1-or-later）；版权字体、启动音效等不随包预置。
- 部分工具在 Windows PE 下会自动降级 PowerShell 相关能力；PE 环境建议使用对应绿色包并以管理员身份运行。
- 需要执行脚本的工具在 PE 中可使用共享的精简版 PowerShell 7 运行时 **pwsh-min**，详见下方“PE 环境依赖（pwsh-min）”小节。

## PE 环境依赖（pwsh-min）

`pwsh-min` 是**精简版 PowerShell 7 自包含运行时**（`pwsh.exe`，基于微软 PowerShell 7，MIT 许可，绿色免安装），仅在 **Windows PE 且系统没有 `powershell.exe` / `pwsh.exe`** 时，供需要调用脚本的工具使用。备份还原等纯 WMI 工具不依赖它：WMI 服务不可用时返回空列表并在界面降级提示。

**自动查找顺序**：PE 下程序会依次检查下列位置，每个位置先找 `pwsh-min\pwsh.exe`，并兼容旧的 `pwsh\pwsh.exe` 布局以及“该目录本身就是 pwsh-min、`pwsh.exe` 直接在目录下”的情况：

1. 程序所在目录；
2. 程序目录下的 `config` 子目录；
3. 程序目录的父目录；
4. 程序所在盘根的 `PEtools`、`software` 文件夹；
5. 系统盘根的 `PEtools`、`software` 文件夹。

找不到 `pwsh-min` 时，会继续尝试系统 PowerShell（`WindowsPowerShell\v1.0\powershell.exe`）以及 PATH 中的 `pwsh`；仍不可用则由调用方降级为原生 WMI 或无操作，部分依赖脚本的功能在 PE 下不可用。

**分发与放置方式**：

- **套装版（推荐）**：套装根目录附带一份共享的 `pwsh-min`（解压后约 116 MB，PowerShell 7.6.6）。各工具位于套装子目录，通过“父目录”自动命中，无需每个工具重复携带。
- **单独 zip / PE 单包**：各工具 Release zip 默认**不内置** `pwsh-min`，避免每个包重复约 116 MB。若需要在 PE 中解压即用，可把 `pwsh-min` 放到 exe 同级目录（或上述任一查找位置，推荐 exe 同级、盘根 `PEtools` 或 `software`）；使用发布脚本时也可加 `-IncludePwsh` 开关，把运行时复制到发布目录的 `pwsh-min\` 后再压缩成自包含包。
- **运行时来源**：极简版 `pwsh-min` 可从 [pwsh-min 仓库 Releases](https://github.com/RiceFlyme-Avalonia/pwsh-min/releases/latest) 下载（`pwsh-min-7.6.6-win-x64.zip`，解压得到 `pwsh-min` 文件夹），套装内也已附带；也可从微软官方 PowerShell 7 发布页 <https://github.com/PowerShell/PowerShell/releases> 获取完整运行时替代，按上述 `pwsh-min` 目录布局放置即可。

> `pwsh-min` 是通用运行时依赖（基于微软 PowerShell 7.6.6，MIT），已在上方“系统部署与维护”表列出，项目页与下载见 [RiceFlyme-Avalonia/pwsh-min](https://github.com/RiceFlyme-Avalonia/pwsh-min)；极简版约 116 MB，随套装根目录共享分发，不随每个工具 Release zip 重复上传，需要 PE 单包内置时可用发布脚本 -IncludePwsh。

## 截图预览

<table>
  <tr>
    <td align="center" width="190"><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-Toolbox"><img src="https://raw.githubusercontent.com/RiceFlyme-Avalonia/Avalonia-Toolbox/main/docs/screenshots/01-main.png" width="180" alt="多功能软件工具箱"/></a><br/><sub><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-Toolbox"><b>多功能软件工具箱</b></a></sub></td>
    <td align="center" width="190"><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-Player"><img src="https://raw.githubusercontent.com/RiceFlyme-Avalonia/Avalonia-Player/main/docs/screenshots/01-main.png" width="180" alt="媒体播放器"/></a><br/><sub><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-Player"><b>媒体播放器</b></a></sub></td>
    <td align="center" width="190"><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-Todo"><img src="https://raw.githubusercontent.com/RiceFlyme-Avalonia/Avalonia-Todo/main/docs/screenshots/01-main.png" width="180" alt="待办事项"/></a><br/><sub><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-Todo"><b>待办事项</b></a></sub></td>
  </tr>
  <tr>
    <td align="center" width="190"><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-UupDist"><img src="https://raw.githubusercontent.com/RiceFlyme-Avalonia/Avalonia-UupDist/main/docs/screenshots/01-uup.png" width="180" alt="UUP 系统分发"/></a><br/><sub><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-UupDist"><b>UUP 系统分发</b></a></sub></td>
    <td align="center" width="190"><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-PeInstaller"><img src="https://raw.githubusercontent.com/RiceFlyme-Avalonia/Avalonia-PeInstaller/main/docs/screenshots/01-main.png" width="180" alt="PE 硬盘安装"/></a><br/><sub><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-PeInstaller"><b>PE 硬盘安装</b></a></sub></td>
    <td align="center" width="190"><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-BackupRestore"><img src="https://raw.githubusercontent.com/RiceFlyme-Avalonia/Avalonia-BackupRestore/main/docs/screenshots/01-main.png" width="180" alt="备份还原"/></a><br/><sub><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-BackupRestore"><b>备份还原</b></a></sub></td>
  </tr>
  <tr>
    <td align="center" width="190"><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-OfficeInstaller"><img src="https://raw.githubusercontent.com/RiceFlyme-Avalonia/Avalonia-OfficeInstaller/main/docs/screenshots/01-main.png" width="180" alt="Office 在线安装"/></a><br/><sub><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-OfficeInstaller"><b>Office 在线安装</b></a></sub></td>
    <td align="center" width="190"><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-OnlineAppInstaller"><img src="https://raw.githubusercontent.com/RiceFlyme-Avalonia/Avalonia-OnlineAppInstaller/main/docs/screenshots/01-main.png" width="180" alt="软件在线安装"/></a><br/><sub><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-OnlineAppInstaller"><b>软件在线安装</b></a></sub></td>
    <td align="center" width="190"><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-OfflineAppInstaller"><img src="https://raw.githubusercontent.com/RiceFlyme-Avalonia/Avalonia-OfflineAppInstaller/main/docs/screenshots/01-main.png" width="180" alt="软件离线安装"/></a><br/><sub><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-OfflineAppInstaller"><b>软件离线安装</b></a></sub></td>
  </tr>
  <tr>
    <td align="center" width="190"><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-MihoyoCacheExtractor"><img src="https://raw.githubusercontent.com/RiceFlyme-Avalonia/Avalonia-MihoyoCacheExtractor/main/docs/screenshots/01-main.png" width="180" alt="米哈游启动器视频/图片提取"/></a><br/><sub><a href="https://github.com/RiceFlyme-Avalonia/Avalonia-MihoyoCacheExtractor"><b>米哈游启动器视频/图片提取</b></a></sub></td>
  </tr>
</table>

## 开源许可

除特别说明外，本集合中的各项目均基于 [MIT License](https://opensource.org/licenses/MIT) 开源，Copyright © 2026 RiceFlyme。

媒体播放器动态链接的 FFmpeg 原生库采用 LGPL-2.1-or-later，详见该仓库的 `THIRD-PARTY-NOTICES.md`；Avalonia、NAudio、TagLibSharp 等第三方依赖遵循各自许可证。
