# 奇妙记账 · 收支 / 票据 / 报销

鸿蒙手机可安装的离线记账 PWA。单文件前端，无后端，数据存在手机本机 IndexedDB。

## 在线地址

发布后为：`https://zhentang88.github.io/qimiao-ledger/`

## 目录

| 文件 | 作用 |
| --- | --- |
| `index.html` | 全部界面与逻辑（样式/页面/脚本都在里面，文件开头有代码地图） |
| `sw.js` | Service Worker：离线缓存 + 版本更新 |
| `manifest.webmanifest` | 桌面图标、全屏、快捷方式 |
| `icon-192.png` / `icon-512.png` | 应用图标（安装到桌面用） |
| `.github/workflows/deploy.yml` | push 到 main 自动发布到 GitHub Pages |

## 怎么改、怎么发新版

1. 改 `index.html`。
2. 改版本号两处：`index.html` 里的 `const APP_VERSION`、`sw.js` 里的 `SW_VERSION`，保持一致（如 1.1.1）。
3. 提交到 `main`。
4. 等 Actions 跑完（约 1 分钟），线上即为新版。
5. 手机端打开旧版会顶部弹「发现新版本 → 立即更新」，点一下即更新，数据不受影响。

## 本地预览

```bash
npx serve .      # 或 python -m http.server 8080
```

必须用 http(s) 访问，直接双击 `file://` 打开会退成兼容模式（无离线缓存、不能安装、不存图片）。

## 手机安装

华为浏览器打开线上地址 → 右下角菜单 →「添加到桌面」。首次打开后离线可用。

## 数据安全

数据在浏览器 IndexedDB，清除站点数据会丢失。建议定期「我的 → 备份与设置 → 导出备份」。
