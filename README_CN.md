<div align="center">

# Killion 文件管理器

**一款面向 Android 13+ 的现代化文件管理器，完全使用 Kotlin 与 Jetpack Compose 构建。**

*以 Material Design 3 界面，提供特权访问、全能压缩、私密空间与文件管家能力*

![Languages](https://img.shields.io/badge/README-EN%20%7C%20ZH%20%7C%20RU%20%7C%20FR%20%7C%20DE%20%7C%20JA%20%7C%20KO%20%7C%20SV%20%7C%20NO%20%7C%20FI%20%7C%20DA-blue)

[English](README.md) · [Русский](README_RU.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [日本語](README_JA.md) · [한국어](README_KO.md) · [Svenska](README_SV.md) · [Norsk](README_NO.md) · [Suomi](README_FI.md) · [Dansk](README_DA.md)

</div>

---

## 项目简介

Killion 文件管理器（包名 `com.killion.files`）是一款多功能文件管理工具，目标是把"本地文件访问 + 远程文件访问 + 隐私保护 + 文件清理+root/shizuku支持"整合进一个轻量、流畅的应用里：

| | | |
|---|---|---|
| ![截图](screenshots/Screenshot_20260828-220851_Killion_Files.png) | ![截图](screenshots/Screenshot_20260828-220859_Killion_Files.png) | ![截图](screenshots/Screenshot_20260828-220919_Killion_Files.png) |
| ![截图](screenshots/Screenshot_20260828-220938_Killion_Files.png) | ![截图](screenshots/Screenshot_20260828-221007_Killion_Files.png) | ![截图](screenshots/Screenshot_20260828-221013_Killion_Files.png) |
| ![截图](screenshots/Screenshot_20260828-221108_Killion_Files.png) | ![截图](screenshots/Screenshot_20260830-164028_Killion%20Files.png) | ![截图](screenshots/Screenshot_20260830-170713_Killion%20Files.png) |

---

## 支持的语言

Killion 的界面支持 **25 种语言**：

- 阿拉伯语 · 中文（简体 & 繁体）· 捷克语 · 丹麦语 · 荷兰语
- 英文（默认）· 芬兰语 · 法语 · 德语 · 希伯来语
- 印地语 · 印尼语 · 意大利语 · 日语 · 韩语
- 马来语 · 挪威语 · 波兰语 · 葡萄牙语 · 俄语
- 西班牙语 · 瑞典语 · 泰语 · 土耳其语 · 乌克兰语 · 越南语
- 翻译为AI翻译，有误请指正
---

## 主要特性

### 特权访问
* **ROOT 与 Shizuku 双通道**：基于 `libsu` 与 Shizuku API，无需解锁 bootloader 也能安全访问受限目录。
* **根目录直达**：支持通过 ROOT / Shizuku 提权浏览系统根目录与受保护路径。
* **多存储卷切换**：长按面包屑导航栏的「根目录」即可快速选择当前存储卷（内置 / 外置 SD / 根目录）。

### 压缩包管理
* **多格式解压与创建**：`ZIP`、`7Z`、`TAR.XZ`、`TAR.GZ`。
* **加密压缩**：ZIP 使用 `zip4j` 提供 AES-256 加密；7Z 内置强加密。
* **分卷压缩**：大文件可拆分多卷，便于传输与存储。
* **智能线程调度**：7Z 通过原生 `7zr` 子进程运行并自动注入 `-mmt`（按可用核数治理线程数）；多任务由统一调度器并行（最多 3 个任务并发），兼顾吞吐与设备流畅。
* **压缩包密码共享和查询**：解压或者压缩时你可以选择共享密码至云端，防止以后忘记压缩包密码，你也可以查询别人共享的压缩包密码。

### 私密空间
* **独立保险库**：文件移入私密空间后从普通列表隔离。
* **入口可隐藏**：可在设置中隐藏私密空间入口，外人无从察觉。
* **隐蔽进入**：主页**长按下滑**即可唤起私密空间，无需在界面留痕。

### 文件管家
* **垃圾清理**：扫描缓存、残留与无效文件，一键释放空间。
* **相似文件筛选**：按内容 / 哈希识别重复与近似图片、文件，便于批量清理。
* **图片 / 视频压缩**：内置压缩能力，缩小多媒体体积、节省存储，支持原生（CMake）加速。

### 远程文件与共享
* **远程协议客户端**：支持 `FTP(S)`、`SMB`、`WebDAV(S)`，原生管理远程存储（浏览 / 下载 / 上传 / 删除）。
* **FTP 服务端**：可一键在本机发起 FTP / FTPS 服务（`apache-ftpserver`，FTPS 使用自签 BKS 证书），在局域网内共享文件。

### 内置查看器
* **图片查看器**：基于 `Coil 3` + `Telephoto`，支持缩放、子采样瓦片解码，大图不卡顿。
* **视频 / 音频播放器**：基于 `Media3 (ExoPlayer)`，支持常见格式播放。
* **阅读器**：内置文档阅读能力，快速预览文本与常见文档。

---



## 导航与任务

### 导航栈（Navigation 3）
* **类型安全路由**：基于 **AndroidX Navigation 3**（Jetpack 最新导航框架），全程 `NavKey` 强类型，告别字符串路由拼错。
* **多返回栈（Multi-Backstack）**：每个底部 Tab 独立保存深层级导航状态（子目录面包屑、滚动位置），切换 Tab 再切回不丢位置。
* **目录即真实路径栈**：文件浏览由 `DirectoryNavigator` 维护一条"祖先链"作为唯一真相源，面包屑始终反映真实层级，`popTo` 可一键跳回任意上级。
* **统一返回入口**：系统返回手势与顶栏返回按钮共用同一 `onBack` 逻辑（`UnifiedBack`），避免"两种返回行为不一致"的回归。
* **安全的根边界**：到达存储卷根目录即触底，长按面包屑"根目录"可切换存储卷（内置 / 外置 SD / 根目录），不会误出卷外。

### 任务面板（FileJobManager）
* **后台任务引擎**：复制 / 移动 / 删除 / 压缩 / 解压 / 私密空间导入导出 全部与界面生命周期解耦——关掉页面任务仍在后台跑。
* **多任务并行**：最多 `3` 个并发工作线程从队列拉取任务，多余的自动排队、按提交顺序执行，互不阻塞。
* **常驻进度面板**：文件页内常驻小型任务面板，实时显示每个任务的进度、速度、剩余时间（ETA）与队列位置；同时有系统通知进度，锁屏也能看到。
* **压缩 / 解压智能核调度**： 为所有归档重操作分配统一的 CPU 核数预算（预留 1 核给系统）。7Z 用原生 `7zr` 子进程并自动按剩余核数平分多线程；ZIP / TAR 等单核引擎只占位登记，避免"7Z 吃满核 + 多个 ZIP 各占 1 核"超订。多格式任务可同时并行且互不拖慢。

---

## 致谢

本项目的设计与实现大量借鉴了以下优秀的开源项目，在此致以谢意：

- **[Material Files](https://github.com/Hushenghao/MaterialFiles)**：导航架构的主要参考蓝本——`TrailData` 路径链（`NaviState`）、数据型 `FileItem` 模型（`FileInfoData`）、WebDAV / FTP 设计、以及返回键驱动 `canNavigateUpBreadcrumb` 的思路，均源于此。
- **[Prism File Explorer](https://github.com/Raival-e/Prism-File-Explorer)**：诸多交互与实现思路的来源，包括视频播放器状态、文本编辑器工具栏（撤销 / 重做 / 保存 / 更多菜单）、稳定二次排序与 `naturalCompare`、列表状态以路径映射，以及「开源地址」页的 `ActionCard` 设计。
- **[Amaze File Manager](https://github.com/TeamAmaze/AmazeFileManager)**：文件任务队列模型（`FileJobManager` 的并行队列）、深度搜索、历史清除、FTP 超时默认等行为设计的参考。
- **[Ghost Commander](https://github.com/ghostcommander)**：凭据密文持久化（明文仅驻留内存瞬间、不落盘）的设计思路。
- **Sandbox（AOSP `packages_apps_Sandbox`）**：私密空间 `SecurityType`（PIN 机制）的借鉴来源。

同时感谢以下开源库与组件的支撑：`zip4j`、`Apache Commons Compress`、`libsu`、`Shizuku`、`SMBJ`、`sardine-android`（WebDAV）、`Media3 (ExoPlayer)`、`Coil 3 + Telephoto`、`Apache FtpServer`，以及 AndroidX（Hilt / Navigation 3 / Compose / DataStore 等）。
