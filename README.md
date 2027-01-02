# 秒传Pro 官方网站（静态站）

本目录是秒传Pro 的官方宣传网站，纯静态 HTML / CSS / JS，无外部字体、框架或 CDN 依赖，可离线预览，也可直接部署到 GitHub Pages、Cloudflare Pages、Nginx 或任意静态托管。

## 本地预览

```powershell
# 任选一种：
python -m http.server 8080 --directory website
# 或直接用浏览器打开 website\index.html
```

打开 `http://127.0.0.1:8080/` 即可。

## 目录结构

```text
website/
├─ index.html     # 页面结构与文案
├─ styles.css     # 响应式样式（深色主题 + 三云盘强调色）
├─ app.js         # 移动端导航、云盘标签切换、FAQ 手风琴、滚动出现动画
└─ assets/
   ├─ logo.png    # 品牌 Logo
   └─ icon.png    # 站点图标 / Favicon
```

## 内容维护

- 下载链接当前指向 GitHub Release `v2.0.2` 的资产：
  - `FastlinkPro-windows-v2.0.2.zip`
  - `FastlinkPro-android-v2.0.2.apk`
  - `Fastlinkpro-mac-arm64-v2.0.2.zip`
  - `Fastlinkpro-mac-x64-v2.0.2.zip`
  - `Fastlinkpro-docker-2.0.2.tar`
- 发布新版本时同步更新 `index.html` 中的版本号与下载链接即可。
- 更新日志与版本说明见仓库根目录 `升级说明.md`，不要覆盖既有记录，只做补充与更正。
