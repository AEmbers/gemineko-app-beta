# Gemineko App（基米窝移动版 · Public Beta）

> 本仓库仅用于分发 **Gemineko App（Android）公开测试版安装包（Release APK）**、更新日志与问题反馈（Issues）。
> 源码仍保留在私有仓库独立维护；配套桌面端插件请前往 [AEmbers/gemineko-hive](https://github.com/AEmbers/gemineko-hive/releases/latest)（需 **`v1.2.1+`**）。

## 下载与安装（v0.7.0-beta.1）

1. 前往本仓库 [Releases 页面](https://github.com/AEmbers/gemineko-app-beta/releases/latest) 下载：
   - `gemineko-app-v0.7.0-beta.1-arm64-v8a.apk`
   - `SHA256SUMS.txt`（可选，用于校验完整性）
2. 系统要求：Android 8.0+（`arm64-v8a`，支持 Android 17 Edge-to-Edge 与 16KB ELF 页对齐）。
3. **升级提示**：如设备上此前装过早期开发 Debug 签名版，首次安装正式签名 Public Beta 前请先卸载旧版；此后 `v0.7.0-beta.1` 及后续正式版本均支持同签名直接覆盖安装与 App 内 OTA 检测更新。

## 配套桌面直连（Gemineko Hive v1.2.1+）

1. 在电脑端更新并重启 **Gemineko Hive（基米窝）至 `v1.2.1` 及以上版本**；
2. 打开侧边栏 **「📱 手机互联」** 面板，开启桌面直连并生成 6 位配对码（或使用自建零暴露远程中继）；
3. 在手机端 **「主机管理」** 扫码 / 输入配对码与局域网或中继地址即可直连使用。

## 已知测试说明与反馈（Issues）

- 若发现桌面直连、渲染、语音朗读或系统权限保活等问题，请在本仓库提交 [New Issue](https://github.com/AEmbers/gemineko-app-beta/issues/new)，并尽量附上：
  - App 版本号与基米窝版本号（如 `v0.7.0-beta.1` + `v1.2.1`）
  - 手机型号与系统版本（如 Android 版本 / HyperOS 版本）
  - 复现步骤与截图（请注意遮挡个人局域网 IP / Token 等隐私信息）
