# 桌面版 Bunko

适用于 Linux 与 Windows 的 Bunko，书库、阅读进度与按条目设置都与安卓端共享。

## 界面截图

<img src="../docs/screenshots/desktop-library.jpg" alt="书库" />

| 条目详情 | 阅读器 |
| :---: | :---: |
| <img src="../docs/screenshots/desktop-entry.jpg" alt="条目详情" /> | <img src="../docs/screenshots/desktop-reader.jpg" alt="阅读器" /> |

## 安装

从 [releases](https://github.com/Suwayomi/Suwayomi-Bunko/releases) 下载带 `desktop-v…` 标签的安装包。

- **Linux。** `.deb`、`.rpm` 或 `.AppImage`，架构 x86_64。
- **Windows 10 / 11。** `setup.exe`。安装包未做签名，Windows 会给出警告：点「更多信息」→「仍要运行」。

## 构建

需要 Rust 1.93+、Node 22+ 以及 [Tauri 依赖](https://tauri.app/start/prerequisites/)。

```bash
npm ci
npx tauri build
```

## 许可

[MPL-2.0](LICENSE)。第三方素材：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
