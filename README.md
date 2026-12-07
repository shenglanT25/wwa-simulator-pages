# 鸣潮伤害模拟器 PWA 静态发布目录

本目录用于 GitHub Pages 发布「鸣潮伤害模拟器」PWA，仅包含构建后的静态资源：

- `index.html`：模拟器入口（单文件构建产物）。
- `manifest.webmanifest`：PWA 清单。
- `sw.js`：版本化 Service Worker。
- `icons/icon-192.png`、`icons/icon-512.png`：安装图标。
- `.nojekyll`：禁用 Jekyll 处理，保留静态文件原名。

源项目：`C:\002START\鸣潮伤害模拟器2`。本目录不包含主项目源码、依赖或临时产物；重新发布时应从主项目 `ui-v2\dist` 更新静态文件，并同步更新 Service Worker 的缓存版本。
