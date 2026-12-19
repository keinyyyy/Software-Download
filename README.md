# 软件下载中心 · Software Download

集中提供正式签名 Android 安装包（APK）的不限速直链下载。每个软件独立目录存放功能介绍与截图，安装包统一发布在 **[Releases](https://github.com/keinyyyy/Software-Download/releases)**，避免仓库体积膨胀。

- **在线下载页（推荐）**：https://keinyyyy.github.io/Software-Download/
- **全部版本发布**：https://github.com/keinyyyy/Software-Download/releases

---

## 软件列表

| 软件 | 简介 | 当前版本 | 平台 | 说明与下载 |
| :--- | :--- | :---: | :---: | :--- |
| **[拾卷 · Folio](folio/)** | 零广告、零账号、纯本地优先的三合一数字书房阅读器（小说 + 漫画 + 听书） | `ke-2.3.4` | Android | [详情介绍](folio/) · [蓝奏云（密码 `2222`）](https://kein2.lanzouw.com/iEUsr4k9guwh) · [GitHub Releases](https://github.com/keinyyyy/Software-Download/releases/tag/folio-ke-2.3.4) |

---

## 下载与安装说明

1. 绝大多数近几年发布的安卓手机请直接选择 **`arm64-v8a`** 版本（推荐）。
2. 老款 32 位安卓手机请选择 **`armeabi-v7a`** 版本；电脑模拟器或 x86 平板请选择 **`x86_64`** 版本。
3. 所有安装包均为正式签名版本；安装后可在软件介绍页核对 MD5 / SHA-256 校验值以确保文件完整。
4. 若下载速度较慢，可打开[在线下载页](https://keinyyyy.github.io/Software-Download/)切换备用加速线路。

---

## 仓库结构

```text
Software-Download/
├── README.md        # 软件总目录（本文件）
├── index.html       # 统一在线下载页（GitHub Pages）
└── folio/           # 拾卷 · Folio 功能介绍与界面预览
```

> 后续新增软件时，只需新增对应软件文件夹、在根目录本表格补充一行、在 `index.html` 的 `APPS` 列表中追加配置，并在 **Releases** 中以 `<软件标识>-<版本号>` 为标签上传正式签名 APK 即可。
