# 3SSH releases

## [0.1.1](https://github.com/stjnu/3ssh/releases/tag/v0.1.1) · Build 43

### English

- 3SSH opens a workspace only after connecting to SFTP and listing the last or initial remote folder. If the connection fails, the error appears below the password or passphrase field. You can retry in the same dialog.
- In **Folders**, upload to any writable remote folder. The upload button and context menu use the current remote folder. Drop files onto a folder to choose it instead. Transfer previews, path checks and conflict detection still apply.
- Only incremental uploads use the two root settings. The editor saves to the original file even outside those roots.
- Site fields no longer show sample values. The initial remote path is now labeled **Remote folder**.

### 简体中文

- 3SSH 连上 SFTP 并成功读取上次访问的远程目录或初始目录后，才会打开工作区。连接失败时，密码或私钥口令框下方会显示错误，可直接重试。
- **目录模式**下可上传到有写入权限的远程目录。上传按钮和右键菜单使用远程当前目录，拖到文件夹上可指定目标。仍需预览确认，并保留路径检查和冲突检测。
- 本地和远程根目录仅用于增量上传。编辑器只写回打开的原文件，即使该文件位于根目录之外。
- 站点表单移除了示例值，远程初始目录的标签改为「远程目录」。

## [0.1.0](https://github.com/stjnu/3ssh/releases/tag/v0.1.0) · Build 42

First public release. Both editions support Windows 11 x64 only and include the three-pane workspace, SFTP transfers, independent SSH terminals and text editing. The full edition includes the .NET 10 desktop runtime. The slim edition uses the runtime installed on your PC.

首次开放下载。完整版和精简版均仅支持 Windows 11 x64，提供三栏工作区、SFTP 文件传输、独立 SSH 终端和文本编辑器。完整版自带 .NET 10 桌面运行时，精简版使用电脑上安装的运行时。
