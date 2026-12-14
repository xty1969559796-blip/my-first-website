# 美味小厨房

本仓库用于部署美味小厨房 PWA。应用文件通过 GitHub Pages 提供 HTTPS 访问，支持 Android Chrome 与 iPhone Safari 添加到主屏幕；首次打开后可缓存核心页面供离线使用。

## 部署
1. 将 `mewei-kitchen-pwa-deploy.zip` 上传到仓库根目录。
2. ZIP 内应包含 `mewei_pwa/index.html`、`manifest.webmanifest`、`sw.js` 和 `assets/`。
3. GitHub Actions 会自动解压并部署到 GitHub Pages。
4. 部署成功后，在仓库 Settings → Pages 查看站点地址。

## 安装
- Android：用 Chrome 打开站点，选择“安装应用”或“添加到主屏幕”。
- iPhone：用 Safari 打开站点，分享 → 添加到主屏幕。

注意：这是可安装的跨平台 PWA，不是原生 APK/IPA。
