# 3SSH releases

## [0.1.2](https://github.com/stjnu/3ssh/releases/tag/v0.1.2) · Build 45

### English

- Narrow windows now use a compact layout for smaller screens such as 1024 × 768. Each file fits on one line, and the transfer queue collapses when empty and idle. Widen the window to restore the regular layout.
- Hold the left mouse button and drag up or down to select a range in either file pane or the Changes list. Drag back to shrink the selection. You can still drag files across panes to transfer them.
- Upload and download previews highlight matching filenames when file sizes or modification times differ. The ≠ symbol marks each difference. Hover to compare exact byte counts and timestamps.
- Choose “Compare contents” in the upload preview for Folders or Changes to keep only new folders and new or changed files. For files of the same size, 3SSH reads the remote file over SFTP and compares SHA-256 hashes. Review the results and confirm before uploading.
- Enhanced vi is on by default for new and existing sites. In compatible shells such as Bash and Zsh, vi uses vim or vim.tiny with line numbers, a mode indicator and arrow key support in Insert mode. It skips vimrc and plugins to avoid E1187 when defaults.vim is missing. Run vim directly for your usual settings, or turn the option off per site.
- The workspace status bar now shows the version and build number. Hover over the version to see the processor architecture.

### 简体中文

- 窗口较窄时自动切换到紧凑布局，适合 1024×768 等小屏幕。文件列表每行显示一项。清除已结束的任务后，空队列会自动收起。拉宽窗口后恢复常规布局。
- 本地、远程和增量文件列表支持按住鼠标左键上下拖选，往回拖可缩小选区。横向拖到另一栏仍可传输文件。
- 上传和下载预览会高亮大小或修改时间不同的同名文件，并在差异项旁标注「≠」。悬停可对照双方的精确字节数和修改时间。
- 在目录或增量上传预览中点「比较内容，仅传差异」，只保留新增目录、新文件和内容不同的文件。同名文件大小相同时，3SSH 通过 SFTP 读取远程文件并比较双方的 SHA-256。核对结果后再确认上传。
- 新建和已有站点默认开启「增强 vi」。在 Bash、Zsh 等兼容 Shell 中，vi 优先调用 vim，其次调用 vim.tiny，显示行号和模式提示，插入时可用方向键。增强模式跳过 vimrc 和插件，避免缺少 defaults.vim 时出现 E1187。直接运行 vim 可沿用原配置，也可按站点关闭增强功能。
- 工作区底部状态栏显示版本号和构建号，鼠标悬停可查看处理器架构。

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
