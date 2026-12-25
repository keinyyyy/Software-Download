# 拾卷 · Folio

![Version](https://img.shields.io/badge/version-ke--2.3.6-6B5B45)
![Android](https://img.shields.io/badge/Android-正式签名加固版-3DDC84)
![iOS](https://img.shields.io/badge/iOS-ke--2.3.5%20最终纪念版-8A5A19)
![Ad-Free](https://img.shields.io/badge/纯净体验-零广告%20%C2%B7%20零账号-5C7C6B)

**本地优先 · 开放标准（EPUB / TXT / RSS / WebDAV / OPML）· 零广告开源阅读器**——断网也能安心精排、全文搜索与离线听书。

> **服务稳定性说明**：本地多格式、中文精排、FTS5 离线搜索、系统离线 TTS、RSS/OPML、WebDAV 与一键搬家为**长期稳定核心能力**；第三方规则抓取、Edge 在线语音、Google 免费翻译、外部免费 AI 额度与公版在线镜像均属**「尽力而为（Best-Effort）」增强能力**，波动时提供明确降级与离线切换提示。

- **公开下载页**：https://keinyyyy.github.io/Software-Download/
- **演示视频直达**：https://keinyyyy.github.io/Software-Download/#videos
- **仓库介绍页**：https://github.com/keinyyyy/Software-Download/tree/main/folio
- **Android 正式版蓝奏云下载（提取码 `2222`）**：https://kein2.lanzouw.com/iKphp4ko9l2b
- **GitHub Releases（`folio-ke-2.3.6`）**：https://github.com/keinyyyy/Software-Download/releases/tag/folio-ke-2.3.6

---

## `ke-2.3.6`（`2.3.6+12`）更新日志

> 发布日期：2026-12-24 · 相比 `ke-2.3.5` 正式版主要更新：

1. **彻底修复阅读界面卡顿与文字跳动**：锁定小说与漫画阅读页安全区与软键盘高度（`resizeToAvoidBottomInset: false` + 稳定安全区内边距），呼出菜单、开弹窗、弹键盘时正文不再跳动或全章重排。
2. **全项目 `BackdropFilter` 清零 & 3D 曲面卷页 Shader**：壁纸改用 `RepaintBoundary` + `ImageFiltered`，控制栏改为实感半透明面板；仿真翻页采用单层 GLSL Shader（`shaders/page_curl.frag`，自动回退贝塞尔）。
3. **免网盘多设备同步**：新增本地/Syncthing 目录双向合并同步，以及同一 Wi-Fi 下双机直连一次性令牌双向同步。
4. **原生拖选光标划线与自定义订阅管理**：升级选段面板为原生 `SelectableText` 蓝条光标划词；新增自定义订阅管理面板与重启自动恢复定时检查。
5. **系统能力与验证**：新增 Android 桌面小组件、App Shortcuts、网络安全配置、更新检查、FTS5 本地离线全文搜索、「用拾卷打开」本地 TXT/EPUB；`flutter analyze` 0 问题，**177/177** 测试全绿。

---

## 核心功能全景

### 本地多格式阅读、排版与听书
- **本地电子书与精排阅读器**：支持 TXT / EPUB / DOCX / CBZ / ZIP 本地导入及 TXT / EPUB 导出；自研中文分页画布，支持仿真（含 3D 卷页 Shader）、覆盖、平移、滚动与墨水屏（E-Ink）5 种翻页模式，避头尾精致排版、横屏双栏、九宫格自定义点击区、20 项页眉页脚与真实电量、简繁转换、自定义 `.ttf / .otf` 字体、正文正则高亮与自配 Key（BYOK）双语翻译缓存。
- **图片 / 漫画阅读模式**：支持竖向条漫、单页左翻、日漫右翻、横屏双页 4 种浏览模式，提供留白滑块、缩放锁定与自动清理旧话缓存。
- **语音听书与伴读**：内置微软 Edge Neural TTS（11 音色）、系统离线 TTS、`qsread` HTTP TTS 自定义导入、±15s 快进快退、睡眠定时、独立伴读氛围 BGM 与侧边悬浮书签。
- **开放文学与 RSS 订阅**：支持 RSS 2.0 / Atom / RSSHub / OPML 订阅聚合，内置公版诗词与开放文学阅读示例，配合宣纸风金句卡片分享与跨书摘录中心。

### 开源工具与自定义规则解析
- **通用规则引擎**：兼容通用 JSON 规则解析与跨端 JS 沙盒，支持用户自管规则订阅、异常规则「停用不删除」、净化替换、划词词典、坏章体检与调试。
- **局域网无线传书与控制台**：手机扫码直连电脑浏览器，拖拽传书、大屏编辑与实时调试规则、管理净化规则、一键备份与恢复。

### 个性化装扮与效率工具
- **装扮中心**：内置 8 套主题配色（宣纸素雅 / 青瓷微澜 / 经典棕色 / 典雅蓝 / 黑白素雅 / 星夜深炭 / A屏纯墨 / 墨水纯白）、WCAG 2.1 实时对比度校验、壁纸暗化/高斯模糊与「我的套装」一键切换分享。
- **书房效率**：自定义书架分组、养肥区囤章提醒、书架清理、物理按键翻页录制、阅读时长统计、设置关键词搜索与内置使用说明书。

### 本地多格式与零账号换机
- **导入与导出**：支持 TXT / EPUB / DOCX / CBZ / ZIP 本地导入，以及 TXT / EPUB 电子书导出（带 ZIP 安全校验）。
- **一键全量搬家（`folio_full_v2`）**：无需注册账号或依赖云端服务器，在「我的 → 一键全量搬家」导出 `.zip` 备份包，完整带走书架、阅读进度、分组、书签、自定义规则、翻译缓存、本地导入书籍、自定义字体、自选封面与壁纸；换新机后一键导入恢复。
- **WebDAV 加密云同步**：支持自有 WebDAV 网盘，基于 PBKDF2-HMAC-SHA256 + AES-256-GCM 端到端加密同步书架进度与规则。

---

## 下载安装包（`ke-2.3.6`）

**Android 正式版下载入口**：  
- **国内高速分流（蓝奏云）**：https://kein2.lanzouw.com/iKphp4ko9l2b（提取码：**`2222`**）  
- **GitHub Releases 官方直链**：https://github.com/keinyyyy/Software-Download/releases/tag/folio-ke-2.3.6（如需国内加速可打开[公开下载页](https://keinyyyy.github.io/Software-Download/)切换备用加速 1 / 2 / 3）

下载后可核对下方 MD5 / SHA-256 校验值确保文件完整。

### Android 正式签名加固版（持续维护主力版）

| 文件名 | 适用设备 | 大小 | 直链下载 | MD5 校验 |
| :--- | :--- | :---: | :---: | :--- |
| **`Folio-ke-2.3.6-arm64-v8a-release.apk`**（推荐） | 主流安卓手机（近 6 年绝大多数机型） | 30.69 MB | [下载 APK](https://github.com/keinyyyy/Software-Download/releases/download/folio-ke-2.3.6/Folio-ke-2.3.6-arm64-v8a-release.apk) | `53AAC8A7B02EE25635A57FED68A004D7` |
| `Folio-ke-2.3.6-armeabi-v7a-release.apk` | 较老的 32 位安卓手机 | 28.84 MB | [下载 APK](https://github.com/keinyyyy/Software-Download/releases/download/folio-ke-2.3.6/Folio-ke-2.3.6-armeabi-v7a-release.apk) | `C17C5B5675976B957F926199430C5E71` |
| `Folio-ke-2.3.6-x86_64-release.apk` | 电脑安卓模拟器 / x86 平板 | 32.31 MB | [下载 APK](https://github.com/keinyyyy/Software-Download/releases/download/folio-ke-2.3.6/Folio-ke-2.3.6-x86_64-release.apk) | `EE62451C4E521946C6F52264394B5AFB` |

<details>
<summary>查看 Android SHA-256 校验值</summary>

- `Folio-ke-2.3.6-arm64-v8a-release.apk`: `BB09B119DD3E0CDB0C694B6AD945BBFB77D9464EEB18F11299D4A7F92B87DC99`
- `Folio-ke-2.3.6-armeabi-v7a-release.apk`: `F17FDC0A4BE0791D78F05B64CDE10C2D09A6D8BFDEA5492D30BB4B2ED3F411B7`
- `Folio-ke-2.3.6-x86_64-release.apk`: `3BBE9223B527F8AF35BB3F6D3625215610FA492F822D0A35`

</details>

---

## iOS 最终纪念版下载与安装说明

> **重要说明**：自 **`ke-2.3.5`** 起，本项目**仅继续开发、构建与维护 Android 版，不再制作或维护 iOS 版**。  
> 原因：iOS 免费 Apple ID 自签每 7 天过期、TestFlight / Ad-Hoc / App Store 均需持续投入 **$99/年** 开发者账号成本。因此将 `ke-2.3.5` 作为 **iOS 最终纪念版** 永久留存。

| 文件名 | 最低系统 | Bundle ID | 大小 | 下载入口 | MD5 校验 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`Folio-ke-2.3.5-ios-unsigned.ipa`**（无签名 · 资产已加密） | iOS 15.0 | `com.folio.reader` | 14.32 MB（15,020,270 字节） | [**蓝奏云（密码 `2222`）**](https://kein2.lanzouw.com/i8YYB4knusne)<br>[GitHub 直链](https://github.com/keinyyyy/Software-Download/releases/download/folio-ke-2.3.5/Folio-ke-2.3.5-ios-unsigned.ipa) | `32F5C2822EB316BB683F1F9B15F6A2D7` |

- **SHA-256**：`15BC009B716CA2C045B222ED4582255BA73C50A30F2BA3C1EF460E0D8D0BF37A`
- **构建来源**：macOS-15 CI 实编验证通过（119 个条目校验完好，含 `CryptoKit` `AES-256-GCM` 资产解密、Dart `--obfuscate` 混淆、`device_control` / Keychain `secure_store` 原生通道与局域网权限说明）。
- **加密保护**：随包默认配置文件已加密为 `.fenc`（`0` 明文泄漏）；因免费分发为无签名 IPA（供用户自签），不包含 Android 端绑定 RSA 证书指纹的防重签校验。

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
- 随时间推移，部分第三方网络接口或云端 TTS 服务可能改版失效；本地 TXT / EPUB 阅读、系统离线 TTS 与用户自行导入的常规规则 / RSS 可长期使用。
- 若未来 Android 新版升级数据库结构或备份格式，老 iOS 版可能无法恢复新版备份，建议定期用 `backup.zip` / WebDAV 保存个人数据。

---

## 演示视频

| 版本 | 时长 | 大小 | 在线观看 / 下载 |
| :--- | :---: | :---: | :--- |
| **精简快览版** | 30s | 2.3 MB | [在线播放](https://keinyyyy.github.io/Software-Download/#videos) · [下载 MP4](videos/folio_ke236_30s.mp4) |
| **标准讲解版** | 3m05s | 5.1 MB | [在线播放](https://keinyyyy.github.io/Software-Download/#videos) · [下载 MP4](videos/folio_ke236_3m05s.mp4) |
| **全功能完整版** | 6m33s | 11.5 MB | [在线播放](https://keinyyyy.github.io/Software-Download/#videos) · [下载 MP4](videos/folio_ke236_6m33s.mp4) |

> 全部视频已同步更新为 `ke-2.3.6` 实拍，演示阅读流畅度修复、3D 卷页 Shader、免网盘双机/目录同步、自定义订阅管理、FTS5 离线全文搜索及桌面小组件生态。

---

## 界面预览

### `ke-2.3.6` 更新内容截图

| 欢迎引导页 · `ke-2.3.6` | 免网盘双机 / 目录同步 | 自定义订阅管理 | FTS5 离线正文全文搜索 |
| :---: | :---: | :---: | :---: |
| ![欢迎引导页](screenshots/01_welcome_ke236.png) | ![免网盘双机目录同步](screenshots/30_sync_lan_dir_ke236.png) | ![自定义订阅管理](screenshots/34_source_sub_ke236.png) | ![FTS5 离线正文全文搜索](screenshots/35_fts5_search_ke236.png) |

| 只读检查版本更新 | 局域网扫码直连 |
| :---: | :---: |
| ![只读检查版本更新](screenshots/36_profile_update_ke236.png) | ![局域网扫码直连](screenshots/31_lan_qr_ke235.png) |

**四标签页电脑端 Web 控制台（书架传书 / 规则编辑调试 / 净化规则 / 备份恢复）**

![四标签页电脑端 Web 控制台](screenshots/33_lan_web_console.png)

### 核心界面一览

| 首页布局与频道 | 拾卷书房 · 本地书架 | 纯净中文精排体验 | 排版工坊 |
| :---: | :---: | :---: | :---: |
| ![首页布局与频道](screenshots/03_home_bookmall.png) | ![拾卷书房 · 本地书架](screenshots/07_bookshelf.png) | ![纯净中文精排体验](screenshots/10_clean_reader.png) | ![排版工坊](screenshots/14_typography_panel.png) |

| 宣纸风金句卡片 | 听书与伴读 BGM | 8 套主题装扮 | 一键全量搬家 |
| :---: | :---: | :---: | :---: |
| ![宣纸风金句卡片](screenshots/18_quote_card.png) | ![听书与伴读 BGM](screenshots/19_audio_bgm.png) | ![8 套主题装扮](screenshots/22_appearance_themes.png) | ![一键全量搬家](screenshots/29_full_backup.png) |

---

## 常见问题

**1. Android 应该选哪个安装包？**  
不确定机型时，直接下载 **`Folio-ke-2.3.6-arm64-v8a-release.apk`**（推荐）即可；极老的 32 位手机选 `armeabi-v7a`，模拟器/x86 平板选 `x86_64`。

**2. 蓝奏云下载后文件后缀不对怎么办？**  
部分手机浏览器可能会把文件名改成 `.apk.1`、`.ipa.1` 或打成 `.zip`。只需重命名去掉多余后缀（或先解压）即可正常安装 / 导入自签工具。

**3. 从旧版升级到 `ke-2.3.6` 会丢书架吗？**  
从 `ke-2.3.4` 等正式签名版升级可直接覆盖安装，数据完整保留；若之前安装的是签名不同的测试版（debug），请先在 **「我的 → 一键全量搬家」** 导出备份包 → 卸载旧版 → 安装正式版 → 导入恢复。

**4. 换手机怎么迁移数据？**  
在旧手机打开 **「我的 → 一键全量搬家」** 导出 `.zip` 备份包，传到新手机后同一页面导入即可（支持携带本地书、字体、封面与壁纸）。

---

## 免责声明与版权说明

1. **工具定位**：「拾卷 · Folio」是一款**本地优先的开源阅读器与文本排版工具**，专注本地电子书阅读（TXT / EPUB / DOCX / CBZ / ZIP）、中文精排、语音听书（TTS）、RSS 订阅聚合及通用规则解析能力。
2. **内容中立**：本软件及本发布页**不制作、不提供、不存储、不分发**任何受版权保护的小说、漫画、音频或其他出版物内容。
3. **用户自管**：任何第三方规则、订阅地址或外部网络内容均由用户自行配置、导入与访问；开发者无法控制也不对第三方站点内容的合法性、准确性或可用性承担责任。
4. **合规使用**：请严格遵守所在地区法律法规与知识产权规定，严禁将本软件用于侵权盗版或其他违法用途。如认为相关示例或外部索引涉嫌侵权，请直接联系对应内容站点处理。
5. **免费与反倒卖**：本软件坚持完全免费、零广告、零账号，严禁修改包名、更换图标、植入广告 SDK、解包重签、重新上架或任何形式的收费倒卖。
6. **风险提示**：软件按“现状”提供，使用前请做好个人数据备份；因使用第三方网络接口或自定义规则产生的风险与责任由使用者自行承担。
