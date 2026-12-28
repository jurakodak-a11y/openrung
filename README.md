# OpenRung 收藏页（个人书签）

> 这是我的个人收藏仓库，不是 OpenRung 官方仓库，也不是官方镜像。
> 官方仓库：电脑版 <https://github.com/openrung/openrung> ｜ 手机版 <https://github.com/openrung/openrung-mobile-app> ｜ 官网：<https://openrung.org>
> OpenRung 是开源软件，许可证 GPL-3.0-or-later。

## 这个软件是什么

OpenRung：开源中继网络，帮助在网络受限时访问被阻断的网站和应用。电脑和手机是两个不同的安装包，要分别下载。

## 电脑版（Windows）

- **全部版本和更新日志（升级就看这里）**：<https://github.com/openrung/openrung/releases>
- **最新版直达**：<https://github.com/openrung/openrung/releases/latest>
- 截至 2026-12-28，最新桌面版是 **desktop-v1.2.1**（2026-12-25 发布）
  - Windows 64 位安装包：<https://github.com/openrung/openrung/releases/download/desktop-v1.2.1/OpenRung-windows-amd64.zip>（约 15 MB）

### 电脑版怎么升级（Windows）

1. 打开上面的 Releases 页面，最上面一条 `desktop-vX.Y.Z` 就是最新版，下载 `OpenRung-windows-amd64.zip`。
2. 先完全退出正在运行的 OpenRung（任务栏右下角托盘图标 → 退出）。
3. 解压压缩包，把里面 4 个文件（`OpenRung.exe`、`LICENSE`、`THIRD_PARTY_NOTICES.md`、`THIRD_PARTY_NOTICES.txt`）复制到 `D:/Program Files\OpenRung\` 覆盖旧文件。
4. 重新打开 OpenRung 即可。
5. 也可以不手动：连上以后在软件内检查更新，它会从官方 GitHub 下载并校验新版，下次启动自动生效。

## 手机版（安卓 / 小米手机用这个）

手机版是单独的 App，**不是**电脑上的 `OpenRung.exe`。

- **全部版本（手机版）**：<https://github.com/openrung/openrung-mobile-app/releases>
- 截至 2026-12-28，最新手机版是 **v1.2.1（build 27）**（2026-12-24 发布）
  - 安卓安装包（APK，约 76 MB）：<https://github.com/openrung/openrung-mobile-app/releases/download/v1.2.1/openrung-android.apk>
- 要求：安卓 8.0 及以上、64 位（arm64）；近几年的小米 / 红米手机都满足。
- iPhone：App Store 搜 OpenRung，或 <https://apps.apple.com/app/id6791778805>

### 小米手机怎么装

1. 手机浏览器打开上面的 APK 链接下载（或把电脑下载好的 APK 用微信/QQ 传到手机）。
2. 点开下载好的 `openrung-android.apk`。
3. 如果提示禁止安装：手机「设置 → 隐私保护 → 特殊权限 → 安装未知应用」，给你用来打开安装包的那个应用（浏览器 / 文件管理 / 微信）打开开关。
4. 如果被「纯净模式」拦住：在安装页面右上角「设置 → 纯净模式」里点「授权单次安装」，再回到安装包重装一次。
5. 装好后打开 App，点 Connect（连接），弹出 VPN 授权时点确定；语言可以在设置里改简体中文。

## 我的安装记录

| 日期 | 位置 / 版本 | 说明 |
| --- | --- | --- |
| 2026-11-29 | 电脑 v1.0.0 | 最初安装于 `D:/Program Files\OpenRung` |
| 2026-12-28 | 电脑 v1.2.1 | 已关闭程序并覆盖升级到官方最新版（旧版 v1.0.0 已备份） |
| 2026-12-28 | 手机 v1.2.1（待装） | 已下载安卓 APK，准备装到小米手机 |
