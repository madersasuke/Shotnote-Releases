# Shotnote · 拉片手记

[下载安卓 APK](https://github.com/madersasuke/Shotnote-Releases/releases/latest/download/Shotnote.apk)　·　[下载 Windows ZIP](https://github.com/madersasuke/Shotnote-Releases/releases/latest/download/Shotnote-Windows.zip)　·　[版本记录](https://github.com/madersasuke/Shotnote-Releases/releases)

两个下载链接始终指向最新正式版。

## 安装和更新

- 安卓平板需要 Android 8.0 或以上。已有旧版时，请直接覆盖安装，避免卸载或清除应用数据。建议使用最新的 Android System WebView。
- Windows 请解压到独立目录，双击 `start.cmd`。需要 Node.js 22.18 以上、npm、FFmpeg 和 ffprobe。首次启动需联网安装运行依赖。使用 HTTPS_PROXY 时建议 Node.js 24.14 或以上。
- 启动时每天最多自动检查一次。也可点「检查更新」，查看更新说明和大小，点「下载更新」。安卓按系统提示确认安装。Windows 确认安装后等工程保存完成，关闭服务窗口，再双击原目录的 `start.cmd`。
- Windows 的 `.zip.sig` 由应用自动下载验证。需要回退时，关闭服务，在原安装目录运行 `.\update.cmd --rollback`，再启动。请保留 `.updates` 和 `library`。

## 停帧批注

1. 导入本地影片，拖动时间轴，用逐帧按钮选定画面。
2. 写字、打标签、手绘或添加参考片段，当前帧就会自动加入批注序列。同一镜头可以记录多帧。
3. 点击「导出 PDF」。每条批注都配上记录时的画面，未批注的镜头不会列入。

两端独立运行。影片、工程和批注保存在各自设备上，不随更新上传。
