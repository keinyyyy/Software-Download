# 拾卷 · Folio

![Version](https://img.shields.io/badge/version-ke--2.3.5-6B5B45)
![Android](https://img.shields.io/badge/Android-正式签名加固版-3DDC84)
![iOS](https://img.shields.io/badge/iOS-ke--2.3.5%20最终纪念版-8A5A19)
![Ad-Free](https://img.shields.io/badge/纯净体验-零广告%20%C2%B7%20零账号-5C7C6B)

**零广告、零账号、纯本地优先的三合一数字书房阅读器**，集**小说、漫画、听书、开放文学与期刊杂志**于一体，专注干净沉浸的阅读体验。

- **公开下载页**：https://keinyyyy.github.io/Software-Download/
- **演示视频直达**：https://keinyyyy.github.io/Software-Download/#videos
- **仓库介绍页**：https://github.com/keinyyyy/Software-Download/tree/main/folio
- **Android 正式版蓝奏云下载（提取码 `2222`）**：https://kein2.lanzouw.com/iGkPJ4knl67c
- **GitHub Releases（`folio-ke-2.3.5`）**：https://github.com/keinyyyy/Software-Download/releases/tag/folio-ke-2.3.5

---

## `ke-2.3.5`（`2.3.5+11`）更新日志

> 发布日期：2026-12-24 · 相比 `ke-2.3.4` 正式版主要更新：

1. **局域网扫码直连**：新增纯 Dart 零依赖二维码生成组件，在「我的 → 局域网传书」直接展示可扫码二维码，并支持多网卡 IP 一键切换。
2. **局域网 Web 管理台升级为四标签页**：电脑浏览器支持拖拽传 TXT / EPUB，新增**书源读取 / 编辑保存 / 启停 / 删除 / 批量测速**、**未保存草稿全链路实时调试**（搜书 → 详情 → 目录 → 正文）以及**一键备份导出 / 恢复**。
3. **iOS 原生能力对齐与最终纪念版留档**：补齐屏幕常亮、窗口亮度保存/恢复、真实电量读取、Keychain 安全存储与局域网权限说明，并在 macOS 云端首次实编产出 `Folio-ke-2.3.5-ios-unsigned.ipa`。
4. **Android 加固发版与命名规范统一**：7 份内置资产经 AES-256-GCM 加密 + V2 正式签名 + 零明文泄漏校验通过；全部安装包统一带上版本号，便于识别与留存。
5. **回归测试与文档同步**：`flutter analyze` 0 issues、159/159 单元与组件测试全部通过，同步更新使用手册与归档说明。

---

## 核心功能全景

### 三合一阅读引擎 + 开放文学杂志
- **小说阅读器**：自研中文分页画布，支持仿真、覆盖、平移、滚动与墨水屏（E-Ink）5 种翻页模式，避头尾精致排版、横屏双栏、九宫格自定义点击区、18 项页眉页脚、简繁转换、自定义 `.ttf / .otf` 字体、正文正则高亮、只读段评与 AI / Google 章节翻译缓存。
- **漫画阅读器**：支持竖向条漫、单页左翻、日漫右翻、横屏双页 4 种浏览模式，提供留白滑块、缩放锁定与按保留话数自动清理旧话缓存。
- **听书模式**：内置微软 Edge Neural TTS（11 音色）、系统 TTS、`qsread` HTTP TTS 导入、有声书源、±15s 快进快退、睡眠定时、独立伴读氛围 BGM 与侧边悬浮书签。
- **开放文学与期刊杂志**：内置名著、短文、诗集馆与开源期刊 / RSS 订阅聚合，支持宣纸风金句卡片分享与阅读笔记汇集。

### 书源生态与局域网工坊
- **统一书源引擎**：兼容 Legado 主流 JSON 书源规则与跨端 JS 沙盒，支持 `QueryTTF` 混淆字体解码、异常书源「停用不删除」与一键复测复活。
- **搜书、净化与体检**：支持聚合同名源、净化替换、划词词典、目录与正文坏章质量校验、自动换源。
- **局域网无线传书与控制台**：手机扫码直连电脑浏览器，拖拽传书、大屏编辑与实时调试书源、管理净化规则、一键备份与恢复。

### 个性化装扮与效率工具
- **装扮中心**：内置 8 套主题配色（宣纸素雅 / 青瓷微澜 / 经典棕色 / 典雅蓝 / 黑白素雅 / 星夜深炭 / A屏纯墨 / 墨水纯白）、WCAG 2.1 实时对比度校验、壁纸暗化/高斯模糊与「我的套装」一键切换分享。
- **书房效率**：自定义书架分组、养肥区囤章提醒、书架清理、物理按键翻页录制、阅读时长统计、设置关键词搜索与内置使用说明书。

### 本地多格式与零账号换机
- **导入与导出**：支持 TXT / EPUB / DOCX / CBZ / ZIP 本地导入，以及 TXT / EPUB 电子书导出（带 ZIP 安全校验）。
- **一键全量搬家（`folio_full_v2`）**：无需注册账号或依赖云端服务器，在「我的 → 一键全量搬家」导出 `.zip` 备份包，完整带走书架、阅读进度、分组、书签、书源、规则、翻译缓存、本地导入书籍、自定义字体、自选封面与壁纸；换新机后一键导入恢复。
- **WebDAV 加密云同步**：支持自有 WebDAV 网盘，基于 PBKDF2-HMAC-SHA256 + AES-256-GCM 端到端加密同步书架进度与规则。

---

## 下载安装包（`ke-2.3.5`）

**Android 正式版下载入口**：  
- **国内高速分流（蓝奏云）**：https://kein2.lanzouw.com/iGkPJ4knl67c（提取码：**`2222`**）  
- **GitHub Releases 官方直链**：https://github.com/keinyyyy/Software-Download/releases/tag/folio-ke-2.3.5（如需国内加速可打开[公开下载页](https://keinyyyy.github.io/Software-Download/)切换备用加速 1 / 2 / 3）

下载后可核对下方 MD5 / SHA-256 校验值确保文件完整。

### Android 正式签名加固版（持续维护主力版）

| 文件名 | 适用设备 | 大小 | 直链下载 | MD5 校验 |
| :--- | :--- | :---: | :---: | :--- |
| **`Folio-ke-2.3.5-arm64-v8a-release.apk`**（推荐） | 主流安卓手机（近 6 年绝大多数机型） | 30.46 MB | [下载 APK](https://github.com/keinyyyy/Software-Download/releases/download/folio-ke-2.3.5/Folio-ke-2.3.5-arm64-v8a-release.apk) | `E0B954DBE96548A38FC4513BCB01CE10` |
| `Folio-ke-2.3.5-armeabi-v7a-release.apk` | 较老的 32 位安卓手机 | 28.57 MB | [下载 APK](https://github.com/keinyyyy/Software-Download/releases/download/folio-ke-2.3.5/Folio-ke-2.3.5-armeabi-v7a-release.apk) | `5879F3971392B683634997A23DDC7D63` |
| `Folio-ke-2.3.5-x86_64-release.apk` | 电脑安卓模拟器 / x86 平板 | 32.01 MB | [下载 APK](https://github.com/keinyyyy/Software-Download/releases/download/folio-ke-2.3.5/Folio-ke-2.3.5-x86_64-release.apk) | `117B049282C4CFC662BE9F01CFDCB8D4` |

<details>
<summary>查看 Android SHA-256 校验值</summary>

- `Folio-ke-2.3.5-arm64-v8a-release.apk`: `206D0ED1131E93CE2BAB0B26C7E8D1FC38BBAC591B791B792F7132D943D22344`
- `Folio-ke-2.3.5-armeabi-v7a-release.apk`: `64196060375213980B9ED596CC30F0B3326F6D33A1713A00AB4C188938EDFBDE`
- `Folio-ke-2.3.5-x86_64-release.apk`: `D8A2F0704F9A7B47EC1954FD74E04B8D046A3B93A74930146F4CEF01ED357C5BF`

</details>

---

## iOS 最终纪念版下载与安装说明

> **重要说明**：自 **`ke-2.3.5`** 起，本项目**仅继续开发、构建与维护 Android 版，不再制作或维护 iOS 版**。  
> 原因：iOS 免费 Apple ID 自签每 7 天过期、TestFlight / Ad-Hoc / App Store 均需持续投入 **$99/年** 开发者账号成本，且上架审核无法保留内置第三方书源。因此将 `ke-2.3.5` 作为 **iOS 最终纪念版** 永久留存。

| 文件名 | 最低系统 | Bundle ID | 大小 | 下载入口 | MD5 校验 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`Folio-ke-2.3.5-ios-unsigned.ipa`**（无签名 · 资产已加密） | iOS 15.0 | `com.folio.reader` | 14.32 MB（15,020,270 字节） | [**蓝奏云（密码 `2222`）**](https://kein2.lanzouw.com/i8YYB4knusne)<br>[GitHub 直链](https://github.com/keinyyyy/Software-Download/releases/download/folio-ke-2.3.5/Folio-ke-2.3.5-ios-unsigned.ipa) | `32F5C2822EB316BB683F1F9B15F6A2D7` |

- **SHA-256**：`15BC009B716CA2C045B222ED4582255BA73C50A30F2BA3C1EF460E0D8D0BF37A`
- **构建来源**：GitHub Actions `macos-15` 实编验证通过（Run `51531460645`，119 个条目校验完好，含 `CryptoKit` `AES-256-GCM` 资产解密、Dart `--obfuscate` 混淆、`device_control` / Keychain `secure_store` 原生通道与局域网权限说明）。
- **加密保护**：7 份默认资产已全部加密为 `.fenc`（`0` 明文泄漏，解压无法直接读取书源与规则 JSON）；因免费分发为无签名 IPA（供用户自签），不包含 Android 端绑定 RSA 证书指纹的防重签校验。

### iOS 安装与自签方式（点击展开详细教程）

<details>
<summary><strong>方式 A · 免费 Apple ID 自签（推荐大多数人 · 零费用 · 每 7 天续签）</strong></summary>

- **准备条件**：Windows / macOS 电脑 + 数据线 + 已下载 `Folio-ke-2.3.5-ios-unsigned.ipa` + 任意普通 Apple ID（Windows 需安装**官网版** iTunes 与 iCloud）。
- **步骤**：
  1. 安装签名工具：新手首选 [Sideloadly](https://sideloadly.io/)；如需无线自动续签可选 [AltStore](https://altstore.io/) 或 [SideStore](https://sidestore.io/)。
  2. 数据线连接手机并解锁，弹窗点击「信任此电脑」。
  3. 打开 Sideloadly，确认识别到设备，拖入 `Folio-ke-2.3.5-ios-unsigned.ipa`，填入 Apple ID 邮箱。
  4. 点击 **Start**，输入密码与 6 位验证码，等待显示 `Done` 安装完成。
  5. **首次必做**：前往 **设置 → 通用 → VPN 与设备管理 → 开发者 APP**，信任你的 Apple ID。
  6. **iOS 16+ 必做**：前往 **设置 → 隐私与安全性 → 开发者模式**，开启后重启并确认。
- **提醒**：免费账号最多同时激活 **3 个**自签 App；7 天到期后不会丢数据，用同一 Apple ID 重新覆盖安装即可续签 7 天。

</details>

<details>
<summary><strong>方式 B · 自有开发者账号 Ad-Hoc（$99/年 · 最长 1 年免续签）</strong></summary>

- **准备条件**：已开通的 Apple Developer 账号（$99/年）、设备 UDID、`Folio-ke-2.3.5-ios-unsigned.ipa`。
- **最省事方式**：直接用 Sideloadly 登录开发者账号导入 IPA 签名，即可自动获得 1 年有效期。
- **标准重签步骤**：
  1. 在 [Apple Developer 后台](https://developer.apple.com/account/) → `Devices` 添加设备 UDID。
  2. 在 `Certificates` 创建证书，在 `Identifiers` 注册唯一 Bundle ID（若 `com.folio.reader` 被占用请改用自己的）。
  3. 在 `Profiles` 创建 **Ad Hoc** 描述文件并下载 `.mobileprovision`。
  4. 使用 iOS App Signer / [zsign](https://github.com/zhlynn/zsign) 等工具重签输出已签名 `.ipa`。
  5. 通过 Finder、Apple Configurator、Xcode 或 Sideloadly 装机即可。
- **提醒**：请勿使用来路不明的共享企业签/拼单证书，存在掉签丢数据与被二次重签风险。

</details>

<details>
<summary><strong>方式 C · 巨魔商店 TrollStore（永久免签 · 仅支持特定旧版 iOS）</strong></summary>

- **适用系统**：仅支持部分 **iOS 14.0 – 16.6.1、16.7 RC（20H18）及 17.0**（**iOS 17.0.1 及以上不支持**，请以[官方兼容表](https://ios.cfw.guide/installing-trollstore/)为准）。
- **步骤**：
  1. 在 **设置 → 通用 → 关于本机** 核对系统版本受支持后，参考官方仓库 [opa334/TrollStore](https://github.com/opa334/TrollStore) 安装 TrollStore 本体。
  2. 在手机下载 `Folio-ke-2.3.5-ios-unsigned.ipa`（若蓝奏云后缀变为 `.ipa.1` 或 `.zip` 请改回 `.ipa`）。
  3. 在「文件」App 共享给 TrollStore，或在 TrollStore 点右上角 `+` → `Install IPA File` 选择安装。
  4. 装完即永久可用，无需信任证书或开发者模式。
- **提醒**：请仅从 GitHub 官方仓库获取 TrollStore，切勿使用付费代装；如需保留永久免签能力请勿升级系统。

</details>

### iOS 长期使用提示

- 以后仅更新 Android 版不会影响已安装的本 iOS 版正常打开使用。
- 随时间推移，部分外部在线书源网站或云端 TTS 接口可能改版失效；本地 TXT / EPUB 阅读、系统 TTS 与自行导入的常规书源可长期使用。
- 若未来 Android 新版升级数据库结构或备份格式，老 iOS 版可能无法恢复新版备份，建议定期用 `backup.zip` / WebDAV 保存个人数据。

---

## 演示视频

| 版本 | 时长 | 大小 | 在线观看 / 下载 |
| :--- | :---: | :---: | :--- |
| **精简快览版** | 28s | 2.2 MB | [在线播放](https://keinyyyy.github.io/Software-Download/#videos) · [下载 MP4](videos/folio_ke235_28s.mp4) |
| **标准讲解版** | 2m55s | 5.0 MB | [在线播放](https://keinyyyy.github.io/Software-Download/#videos) · [下载 MP4](videos/folio_ke235_2m55s.mp4) |
| **全功能完整版** | 6m05s | 10.8 MB | [在线播放](https://keinyyyy.github.io/Software-Download/#videos) · [下载 MP4](videos/folio_ke235_6m05s.mp4) |

> 全部视频已同步更新为 `ke-2.3.5` 实拍，包含局域网扫码直连与四标签页电脑端 Web 控制台演示。

---

## 界面预览

### `ke-2.3.5` 更新内容截图

| 欢迎引导页 · `ke-2.3.5` | 局域网扫码直连（含二维码与令牌） |
| :---: | :---: |
| ![欢迎引导页](screenshots/01_welcome_ke235.png) | ![局域网扫码直连](screenshots/31_lan_qr_ke235.png) |

**四标签页电脑端 Web 控制台（书架传书 / 书源编辑调试 / 净化规则 / 备份恢复）**

![四标签页电脑端 Web 控制台](screenshots/33_lan_web_console.png)

### 核心界面一览

| 首页聚合书城 | 拾卷书房 · 书架 | 纯净阅读体验 | 排版工坊 |
| :---: | :---: | :---: | :---: |
| ![首页聚合书城](screenshots/03_home_bookmall.png) | ![拾卷书房 · 书架](screenshots/07_bookshelf.png) | ![纯净阅读体验](screenshots/10_clean_reader.png) | ![排版工坊](screenshots/14_typography_panel.png) |

| 宣纸风金句卡片 | 听书与伴读 BGM | 8 套主题装扮 | 一键全量搬家 |
| :---: | :---: | :---: | :---: |
| ![宣纸风金句卡片](screenshots/18_quote_card.png) | ![听书与伴读 BGM](screenshots/19_audio_bgm.png) | ![8 套主题装扮](screenshots/22_appearance_themes.png) | ![一键全量搬家](screenshots/29_full_backup.png) |

---

## 常见问题

**1. Android 应该选哪个安装包？**  
不确定机型时，直接下载 **`Folio-ke-2.3.5-arm64-v8a-release.apk`**（推荐）即可；极老的 32 位手机选 `armeabi-v7a`，模拟器/x86 平板选 `x86_64`。

**2. 蓝奏云下载后文件后缀不对怎么办？**  
部分手机浏览器可能会把文件名改成 `.apk.1`、`.ipa.1` 或打成 `.zip`。只需重命名去掉多余后缀（或先解压）即可正常安装 / 导入自签工具。

**3. 从旧版升级到 `ke-2.3.5` 会丢书架吗？**  
从 `ke-2.3.4` 等正式签名版升级可直接覆盖安装，数据完整保留；若之前安装的是签名不同的测试版（debug），请先在 **「我的 → 一键全量搬家」** 导出备份包 → 卸载旧版 → 安装正式版 → 导入恢复。

**4. 换手机怎么迁移数据？**  
在旧手机打开 **「我的 → 一键全量搬家」** 导出 `.zip` 备份包，传到新手机后同一页面导入即可（支持携带本地书、字体、封面与壁纸）。

---

## 声明

本软件由 **kein** 独立制作，坚持完全免费、零广告、纯净使用。严禁修改包名、更换图标、植入广告 SDK、解包重签、重新上架或任何形式的收费倒卖。
