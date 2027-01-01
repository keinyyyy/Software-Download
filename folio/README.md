# 拾卷 · Folio

![Version](https://img.shields.io/badge/version-ke--2.5.3-6B5B45)
![Android](https://img.shields.io/badge/Android-正式签名加固版-3DDC84)
![iOS](https://img.shields.io/badge/iOS-ke--2.3.5%20最终纪念版-8A5A19)
![Ad-Free](https://img.shields.io/badge/纯净体验-零广告%20%C2%B7%20零账号-5C7C6B)

**本地优先 · 开放标准（EPUB / TXT / RSS / WebDAV / OPML）· 零广告开源阅读器**——断网也能安心精排、全文搜索与离线听书。

> **服务稳定性说明**：本地多格式、中文精排、FTS5 离线搜索、系统离线 TTS、RSS/OPML、WebDAV 与一键搬家为**长期稳定核心能力**；第三方规则抓取、Edge 在线语音、Google 免费翻译、外部免费 AI 额度与公版在线镜像均属**「尽力而为（Best-Effort）」增强能力**，波动时提供明确降级与离线切换提示。

- **公开下载页**：https://keinyyyy.github.io/Software-Download/
- **演示视频直达**：https://keinyyyy.github.io/Software-Download/#videos
- **仓库介绍页**：https://github.com/keinyyyy/Software-Download/tree/main/folio
- **Android 正式版蓝奏云下载（提取码 `2222`）**：https://kein2.lanzouw.com/izXCb4lh5nfg
- **GitHub Releases（`folio-ke-2.5.3`）**：https://github.com/keinyyyy/Software-Download/releases/tag/folio-ke-2.5.3

---

## `ke-2.5.3`（`2.5.3+25`）更新日志

> 发布日期：2027-01-01 · 可直接覆盖旧版正式签名版升级，完整保留书架、笔记与阅读进度。

1. **书源体检与质量加固**：完善书源引擎、坏章/防盗章识别、单章多源回退与健康统计，新增 `tools/source_curator.py` 自动化筛选管线；修复无可用书源时的 `clamp` 崩溃。
2. **离线缓存与后台下载体系重构**：新增全局下载管理器、缓存前预检、缓存元数据索引、坏章标记、Android `dataSync` 前台服务与首次下载 `POST_NOTIFICATIONS` 权限申请；缓存管理页升级单条 SQL 聚合统计与状态筛选。
3. **全链路数据安全与同步修复**：修复 WebDAV 智能双向同步覆盖远端书源/规则/分组/设置及哈希幂等问题；书架清理自动保护本地书/PDF 正文，移出书架统一补二次确认并清理托管副本；本地导入改用文件内容指纹避免重复导入并保留进度/分组/置顶。
4. **阅读器、听书与设置搜索深度优化**：修复小说换源未同步章节索引、滚屏切章不回顶、目录索引错位、听书高亮覆盖用户划线、阅读引导卡片透字；修复漫画浅色主题提示不可见、单页重试/降采样与条漫退出补存页码；补齐有声书代际守卫、音频焦点恢复、统一阅读器路由分发与设置搜索 23 项三语本地化（`2402` 键全对齐，修复「字号 / 深色 / 浅色 / 翻页 / 字体」命中）。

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

## 下载安装包（`ke-2.5.3`）

**Android 正式版下载入口**：  
- **GitHub Releases 官方直链（最新 `ke-2.5.3`，推荐）**：https://github.com/keinyyyy/Software-Download/releases/tag/folio-ke-2.5.3（如需国内加速可打开[公开下载页](https://keinyyyy.github.io/Software-Download/)切换备用加速 1 / 2 / 3）
- **国内高速分流（蓝奏云 · 最新 `ke-2.5.3`）**：https://kein2.lanzouw.com/izXCb4lh5nfg（提取码：**`2222`**）  
- **历史正式版（`ke-2.5.2`）网盘下载**：https://kein2.lanzouw.com/ivTh64l65kli（提取码：**`2222`**）

下载后可核对下方 MD5 / SHA-256 校验值确保文件完整。

### Android 正式签名加固版（持续维护主力版）

| 文件名 | 适用设备 | 大小 | 直链下载 | MD5 校验 |
| :--- | :--- | :---: | :---: | :--- |
| **`Folio-ke-2.5.3-arm64-v8a-release.apk`**（推荐） | 主流安卓手机（近 6 年绝大多数机型） | 36.22 MB | [下载 APK](https://github.com/keinyyyy/Software-Download/releases/download/folio-ke-2.5.3/Folio-ke-2.5.3-arm64-v8a-release.apk) | `CFB7C978B12DC63F5B9557ED9F24DCFD` |
| `Folio-ke-2.5.3-armeabi-v7a-release.apk` | 较老的 32 位安卓手机 | 34.88 MB | [下载 APK](https://github.com/keinyyyy/Software-Download/releases/download/folio-ke-2.5.3/Folio-ke-2.5.3-armeabi-v7a-release.apk) | `6192627941AF8435F2B97B237635BA6B` |
| `Folio-ke-2.5.3-x86_64-release.apk` | 电脑安卓模拟器 / x86 平板 | 37.96 MB | [下载 APK](https://github.com/keinyyyy/Software-Download/releases/download/folio-ke-2.5.3/Folio-ke-2.5.3-x86_64-release.apk) | `9579C022BE488F4C58EA8C9F9F34AF07` |

<details>
<summary>查看 Android SHA-256 校验值</summary>

- `Folio-ke-2.5.3-arm64-v8a-release.apk`: `68724281D08CA2819EAB4DDFE1AF369D92B85B503BF6B116275861BDFBA17088`
- `Folio-ke-2.5.3-armeabi-v7a-release.apk`: `F8C551CBBEC0E013AC032A28DB0CE49F9029AAE114DFFD2CF0519D9A2687EBB4`
- `Folio-ke-2.5.3-x86_64-release.apk`: `D4138A42A7A97340663B49806D658CEF1C282EDA46C36B629EAFD20586398F6B`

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
| **精简快览版** | 30s | 2.5 MB | [在线播放](https://keinyyyy.github.io/Software-Download/#videos) · [下载 MP4](videos/folio_ke253_30s.mp4) · [封面](videos/poster_ke253_30s.png) |
| **标准讲解版** | 4m37s | 8.2 MB | [在线播放](https://keinyyyy.github.io/Software-Download/#videos) · [下载 MP4](videos/folio_ke253_4m37s.mp4) · [封面](videos/poster_ke253_4m37s.png) |
| **全功能完整版** | 7m32s | 13.4 MB | [在线播放](https://keinyyyy.github.io/Software-Download/#videos) · [下载 MP4](videos/folio_ke253_7m32s.mp4) · [封面](videos/poster_ke253_7m32s.png) |

> 全部视频已同步更新为 `ke-2.5.3` 实拍（**MP4 文件内均已嵌入专属竖版海报封面**），重点演示新增「下载与缓存管理中心」、全局后台下载队列与坏章回退、不透明阅读引导、RSS 条件请求、通勤 TTS 并发预合成池、WebDAV 后台 Isolate 与全格式局域网传书。

![全功能完整版封面](videos/poster_ke253_7m32s.png)

---

## 界面预览

### `ke-2.5.3` 更新内容截图

| 3 屏零术语欢迎引导 | 新增：下载与缓存管理（存储） | 新增：全局后台下载队列 | 不透明阅读引导（零透底） |
| :---: | :---: | :---: | :---: |
| ![欢迎引导页](screenshots/01_welcome_ke253.png) | ![下载与缓存管理存储](screenshots/48_cache_storage_ke253.png) | ![下载队列](screenshots/47_cache_queue_ke253.png) | ![不透明阅读引导](screenshots/50_reader_guide_2_ke253.png) |

| 高对比手势热区引导 | 「我的」页（新增缓存管理） | 真·古籍竖排（朱砂句读） | 全新 Bento 书架 |
| :---: | :---: | :---: | :---: |
| ![手势热区引导](screenshots/49_reader_guide_1_ke253.png) | ![我的页面](screenshots/21_profile_ke253.png) | ![真古籍竖排](screenshots/41_vertical_classical_ke252.png) | ![新版 Bento 书架](screenshots/07_bookshelf_ke252.png) |

**五标签页电脑端 Web 控制台（支持全格式拖拽上传）& 网页端接力阅读器（WebSocket 实时双向同步）**

![五标签页电脑端 Web 控制台](screenshots/33_lan_web_console_ke253.png)

![网页端接力阅读器](screenshots/42_web_relay_reader_ke252.png)

### 更多核心界面

| 零剧透世界观关系图谱 | 8 套主题 + WCAG 检测 | 随景自动配乐听书 | 简 / 繁 / 英三语切换 |
| :---: | :---: | :---: | :---: |
| ![世界观图谱](screenshots/46_world_graph_ke252.png) | ![8 套主题](screenshots/22_appearance_themes_ke252.png) | ![随景自动配乐](screenshots/19_audio_bgm_ke252.png) | ![三语切换](screenshots/45_language_ke252.png) |

| 免网盘双机 / 目录同步 | 自定义订阅管理 | FTS5 离线正文全文搜索 | 只读检查更新与版权 |
| :---: | :---: | :---: | :---: |
| ![免网盘双机目录同步](screenshots/30_sync_lan_dir_ke236.png) | ![自定义订阅管理](screenshots/34_source_sub_ke236.png) | ![FTS5 离线正文全文搜索](screenshots/35_fts5_search_ke236.png) | ![只读检查更新](screenshots/36_profile_update_ke253.png) |

---

## 常见问题

**1. Android 应该选哪个安装包？**  
不确定机型时，直接下载 **`Folio-ke-2.5.3-arm64-v8a-release.apk`**（推荐）即可；极老的 32 位手机选 `armeabi-v7a`，模拟器/x86 平板选 `x86_64`。

**2. 蓝奏云下载后文件后缀不对怎么办？**  
部分手机浏览器可能会把文件名改成 `.apk.1`、`.ipa.1` 或打成 `.zip`。只需重命名去掉多余后缀（或先解压）即可正常安装 / 导入自签工具。

**3. 从旧版升级到 `ke-2.5.3` 会丢书架吗？**  
从 `ke-2.3.x` / `ke-2.4.x` / `ke-2.5.x` 等正式签名版升级可直接覆盖安装，数据完整保留；若之前安装的是签名不同的测试版（debug），请先在 **「我的 → 一键全量搬家」** 导出备份包 → 卸载旧版 → 安装正式版 → 导入恢复。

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
