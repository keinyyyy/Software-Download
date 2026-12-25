# 软件下载中心 · Software Download

集中发布 **拾卷 · Folio** 等独立维护软件的介绍、演示视频与正式版下载入口（Android 正式签名加固版 + iOS 最终纪念版无签名 IPA）。

> **账号隔离说明**：本仓库与 `keinyyyy` 账号专职用于公开软件分发与版本发布，与开发者个人主账号严格隔离。

- **公开下载页（推荐）**：https://keinyyyy.github.io/Software-Download/
- **演示视频直达**：https://keinyyyy.github.io/Software-Download/#videos
- **仓库介绍页**：https://github.com/keinyyyy/Software-Download/tree/main/folio
- **Android 蓝奏云镜像（暂为 `ke-2.3.6`，提取码 `2222`）**：https://kein2.lanzouw.com/iKphp4ko9l2b（最新 `ke-2.4.5` 请优先使用下方 GitHub Releases）
- **GitHub Releases（`folio-ke-2.4.5`）**：https://github.com/keinyyyy/Software-Download/releases/tag/folio-ke-2.4.5

---

## 软件列表

| 软件 | 简介 | 当前版本 | 平台 | 说明与下载 |
| :--- | :--- | :---: | :---: | :--- |
| **[拾卷 · Folio](folio/)** | 本地优先的开源阅读器与文本排版工具（本地电子书 · 中文精排 · TTS 听书 · RSS 订阅） | `ke-2.4.5` | Android 正式版<br>iOS 最终纪念版 (`ke-2.3.5`) | [详情介绍](folio/) · [GitHub Releases](https://github.com/keinyyyy/Software-Download/releases/tag/folio-ke-2.4.5) · [蓝奏云（旧版 `ke-2.3.6`，密码 `2222`）](https://kein2.lanzouw.com/iKphp4ko9l2b) |

---

## 快速选包说明

1. **Android 主流手机**：优先下载 **`Folio-ke-2.4.5-arm64-v8a-release.apk`**（推荐）。
2. **Android 老旧 32 位手机**：下载 **`Folio-ke-2.4.5-armeabi-v7a-release.apk`**；电脑模拟器或 x86 平板选择 **`Folio-ke-2.4.5-x86_64-release.apk`**。
3. **iOS 最终纪念版**：下载 **`Folio-ke-2.3.5-ios-unsigned.ipa`**（无签名安装包，需自行签名或通过 TrollStore 安装；详见 [folio/README.md](folio/README.md#ios-最终纪念版下载与安装说明)）。
4. 所有安装包均为官方校验版本，下载后建议核对详情页公布的 **MD5 / SHA-256** 校验值以确保文件完整。

---

## 仓库结构

```text
Software-Download/
├── README.md        # 软件总目录（本文件）
├── index.html       # 统一在线下载页（GitHub Pages）
└── folio/           # 拾卷 · Folio 详细介绍、界面截图与演示视频
```

> 后续新增软件时，只需新增对应软件文件夹、在根目录本表格补充一行，并在 `index.html` 的 `APPS` 列表中追加配置即可。

---

## 免责声明

本仓库发布的「拾卷 · Folio」等软件均为**本地优先的开源阅读、排版与效率工具**，不制作、不提供、不存储、不分发任何受版权保护的小说、漫画、音频或其他出版物内容。任何第三方规则、订阅地址或外部网络内容均由用户自行配置、导入与访问；严禁将相关工具用于侵权盗版或其他违法用途。软件按“现状”提供，完全免费、无广告，严禁修改包名或二次收费倒卖。
