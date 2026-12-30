# 3SSH releases

## [0.1.3](https://github.com/stjnu/3ssh/releases/tag/v0.1.3) · Build 46

### English

- In the shell, drag to select text and release the left mouse button to copy it. Right-click to paste. If a remote program handles mouse clicks, hold Shift while selecting or right-clicking.
- Use Ctrl+Insert to copy and Shift+Insert to paste. Ctrl+Shift+C and Ctrl+Shift+V still work, and Ctrl+C still goes to the remote program. All paste methods ask for confirmation if the text contains line breaks or control characters other than tabs.
- To paste code into Vim, press i to enter Insert mode, then right-click or press Shift+Insert. When Vim enables bracketed paste, it can distinguish pasted code from typing and avoid adding extra indentation.
- Enhanced vi now waits just 100 ms after Esc for a special key sequence, so you can return to Normal mode faster. To keep your server settings, run vim directly or turn off “Enhance vi” under “Paths & deployment” and reconnect.
- In Changes, use “Invert selection” next to “Select all” to switch the selection across all search results. To upload everything except a few files, select those files first, then invert the selection.
- The incremental upload preview starts with every file checked. Uncheck files or choose “Invert selection” to update the totals. “Compare contents” and “Show all” preserve your choices. When you confirm, only checked files in the current list enter the queue.

### 简体中文

- Shell 中按住左键拖选文字，松开即复制，点右键粘贴。远程程序接管鼠标时，按住 Shift 再拖选或点右键。
- 新增 Ctrl+Insert 复制和 Shift+Insert 粘贴，原有的 Ctrl+Shift+C 和 Ctrl+Shift+V 仍可用。Ctrl+C 继续发送给远程程序。无论用哪种方式粘贴，遇到换行或制表符以外的控制字符，3SSH 都会先请你确认。
- 在 Vim 中粘贴代码时，先按 i 进入插入模式，再点右键或按 Shift+Insert。Vim 启用括号粘贴后，可以区分粘贴和逐字输入，避免重复缩进。
- 「增强 vi」将 Esc 后识别特殊按键的等待时间缩短至 100 毫秒，更快返回普通模式。要沿用服务器配置，可直接运行 vim，或在「目录与部署」中关闭「增强 vi」后重新连接。
- 增量模式左下角的「全选」旁新增「反选」，作用于当前全部搜索结果。只想排除几个文件时，先选中它们，再点「反选」即可选中其余文件。
- 增量上传预览默认勾选所有文件。逐项取消勾选或点击「反选」后，文件数和总大小随之更新。切换「比较内容，仅传差异」和「显示全部」时会保留勾选状态。确认后，只有当前列表中勾选的文件进入队列。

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
