# 华感智能HJTech 下载页

HJT-606 / TH45 高精度蓝牙温湿度计的 Android 应用下载页（静态页，部署在 GitHub Pages）。

- 线上地址：https://jayce-gao.github.io/huagan-app/
- 页面源码：`site/index.html`、`site/privacy.html`
- 安装包：`site/download/huagan-app-v1.3.3.apk`（首次由 Actions 从云打包临时地址拉取并缓存到仓库）
- 图标 `site/icon.png` 与二维码 `site/qrcode.png` 由 `.github/workflows/build-site.yml` 构建时生成

发新版：把新的 APK 放进 `site/download/`，改 `site/index.html` 里的版本号/大小/SHA-256 与下载链接，提交后 Actions 自动重新发布。
