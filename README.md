<div align="center">
  <img src="resources/icon.png" width="88" height="88" alt="Bunko" />
  <br />
  <img src="docs/banner.svg" width="420" height="48" alt="bunko — suwayomi client" />
  <p><code>suwayomi-server</code> &middot; <code>graphql</code> &middot; <code>jetpack compose</code> &middot; <code>不做历史包袱</code></p>
</div>

> 本仓库为 **Suwayomi-Bunko 简体中文版**：应用界面与项目文档均已完整中文化。

## 界面截图

| 书库 | 条目详情 | 阅读器 |
| :---: | :---: | :---: |
| <img src="docs/screenshots/library.jpg" width="240" alt="书库" /> | <img src="docs/screenshots/entry.jpg" width="240" alt="条目详情" /> | <img src="docs/screenshots/reader.jpg" width="240" alt="阅读器" /> |

<img src="docs/screenshots/desktop-library.jpg" width="802" alt="桌面端书库" />

## 功能与不同之处

- **服务器优先。** 通过 GraphQL 直连 suwayomi-server，不再需要在本地管理扩展与备份。
- **不做历史包袱。** 去掉 Tachiyomi 系的向下兼容与本地 SQLite 副本，书库同步更快、资源开销更低。
- **按条目筛选。** 可按汉化组、已读 / 已下载 / 已收藏状态以及排序方式筛选——条件都保存在服务器上，多设备间自动同步。
- **双地址支持。** 可同时设置主用的局域网地址与备用地址（用于 WireGuard / Tailscale），凭据按地址隔离。
- **动态取色。** 从作品封面提取 Material 3 配色，支持整章离线下载与追踪服务。

## 环境要求

- **Android 8.0 及以上**；桌面端需 **Linux / Windows 10 及以上**（见 [desktop/README.md](desktop/README.md)）。
- **suwayomi-server 2.4.2366 及以上，并已启用 GraphQL。**

## 安装 / 构建

从 [releases](https://github.com/Suwayomi/Suwayomi-Bunko/releases) 下载最新 APK 或桌面安装包，也可以自行构建：

```bash
git clone https://github.com/Suwayomi/Suwayomi-Bunko.git
cd Suwayomi-Bunko
./gradlew assembleRelease
```

APK 输出在 `android/build/outputs/apk/release/android-release.apk`。

## 致谢

- **[suwayomi-jui](https://github.com/Suwayomi/Suwayomi-JUI)** — 主要 GraphQL 客户端与 Compose 基础
- **[suwayomi-tsumiru](https://github.com/Suwayomi/Suwayomi-Tsumiru)** — 界面与功能灵感来源
- **[komikku](https://github.com/komikku-app/komikku)** — 阅读器与封面取色设计参考；底部导航图标动画（Apache-2.0，见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)）
- **[suwayomi-server](https://github.com/Suwayomi/Suwayomi-Server)** — 后端服务器

## 许可

[LICENSE](LICENSE)。第三方素材及其许可：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
