# 华感智能HJTech 下载页

HJT-606 / TH45 高精度蓝牙温湿度计的 Android 应用下载页（静态页，部署在 GitHub Pages）。

- 线上地址：https://jayce-gao.github.io/huagan-app/
- 页面源码：`site/index.html`、`site/privacy.html`
- 安装包：`site/download/huagan-app-v1.3.6.apk`（构建时由 Actions 从 Release `v1.3.6` 的资源 `huagan-app-v1.3.6-539k.apk` 拉取并校验 SHA-256）
- 图标 `site/icon.png` 与二维码 `site/qrcode.png` 由 `.github/workflows/build-site.yml` 构建时生成

发新版：把新 APK 传到 Release 作为资源，改 `site/index.html` 里的版本号/大小/SHA-256，把 `.github/workflows/build-site.yml` 里的资源地址和校验值改成新资源，提交后 Actions 自动拉包校验并发布。