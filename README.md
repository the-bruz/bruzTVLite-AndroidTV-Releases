# bruzTV Lite Android TV

Android TV 和 Fire TV 客户端，支持遥控器操作、聚合搜索、播放换源和弹幕。适用于 Android 6.0 及以上版本，需要自行配置服务或订阅。

**[下载最新版](https://github.com/the-bruz/bruzTVLite-AndroidTV-Releases/releases/latest)** · [查看所有版本和更新说明](https://github.com/the-bruz/bruzTVLite-AndroidTV-Releases/releases)

## 选择安装包

在版本页面的 **Assets** 中，按系统支持的应用架构下载一个 APK。

| 系统架构 | APK 文件名后缀 |
| --- | --- |
| 32 位 ARM | `-armeabi-v7a.apk` |
| 64 位 ARM | `-arm64-v8a.apk` |

v1.0.0 和 v1.0.1 用户需手动下载新版覆盖安装一次。

将 APK 传到电视后打开安装。更新时，使用与已安装版本相同架构的 APK 直接覆盖安装，即可保留设置。GitHub 自动生成的 Source code 压缩包只包含本仓库的发布文件。

## 校验下载

下载同一版本的 `SHA256SUMS.txt`，对照所选 APK 的 SHA-256。两个安装包的应用 ID 和签名证书相同。

- 应用 ID 为 `tv.bruz.lite`
- 签名证书 SHA-256 为 `c14c23b0961806798f705bd1e9419a3dfac48e904c70a24d7dd0109ac830490e`
