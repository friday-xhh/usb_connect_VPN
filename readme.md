一加 Ace 5 至尊版可以通过 USB 数据线使用电脑的宽带网络，这个功能叫 **USB 反向网络共享（Reverse Tethering）**。

推荐使用 **Gnirehtet**，支持 Windows，无需 Root，也不需要电脑有无线网卡。[GitHub](https://github.com/Genymobile/gnirehtet/blob/master/README.md?utm_source=chatgpt.com)

### 第一步：开启手机 USB 调试

1. 打开「设置」→「关于本机」→「版本信息」。
2. 连续点击 7 次「版本号」，开启开发者模式。
3. 返回「设置」→「系统与更新」→「开发者选项」。
4. 打开「USB 调试」。[support.oppo.com](https://support.oppo.com/au/answer/?aid=neu9332\&utm_source=chatgpt.com)

### 第二步：电脑下载两个工具

- [Gnirehtet 网络共享工具（Windows 版）](https://github.com/Genymobile/gnirehtet/releases/download/v2.5.1/gnirehtet-rust-win64-v2.5.1.zip)
- [ADB 工具（Google 官方）](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)

解压后，将下面这 6 个文件放到同一个文件夹，例如 `D:\gnirehtet`。

- gnirehtet.exe
- gnirehtet.apk
- gnirehtet-run.cmd
- adb.exe
- AdbWinApi.dll
- AdbWinUsbApi.dll

### 第三步：连接并启动

1. 使用支持数据传输的 USB 数据线连接手机和电脑。
2. 手机上允许 USB 调试授权。
3. 电脑双击 `gnirehtet-run.cmd`。
4. 手机上确认安装及 VPN 连接请求。
5. 保持电脑命令窗口运行。

### 第四步：验证是否成功

关闭手机 Wi-Fi 和移动数据，打开浏览器访问网页。如果能正常访问，就说明已经在使用电脑的宽带了。

**注意事项**

- 不要开启手机自带的「USB 网络共享」，那个功能是将手机网络分享给电脑，方向相反。
- 该工具会占用手机的 VPN 通道。
- 该项目目前已不再积极维护，新版 ColorOS 的兼容性需要实际测试。

**如果你现在手机就在旁边，可以直接用数据线连接电脑，开启 USB 调试，我来帮你配置电脑端，做成以后双击就能使用的形式。**