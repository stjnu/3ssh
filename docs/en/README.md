# 3SSH 0.1.3 · Build 46

## First connection

[Download 3SSH](https://github.com/stjnu/3ssh/releases/latest) for Windows 11 x64. Extract the ZIP to its own folder. If Slim prompts for .NET, install the x64 Desktop Runtime for .NET 10 or use Full.

1. Start **3SSH.exe** and add a site. Enter the server address, SSH port and username.
2. Choose password or private key authentication. For an encrypted key, enter its passphrase. Only enable credential storage on a trusted Windows account.
3. Under **Paths & deployment**, set **Remote folder** to the initial SFTP folder or leave it blank to use the SFTP home folder. Save and connect. Compare the SHA256 host fingerprint with the server administrator through a trusted channel before accepting it. Stop if it changes unexpectedly.

3SSH opens the workspace only after it connects to SFTP and reads the remote folder. When you reopen a site, it tries the last folder first and falls back to the initial folder if needed. If the connection fails, check the error below the password or passphrase field and retry in the same dialog.

![Site configuration](../../images/connect-en.webp)

## Transfer a file

In **Folders**, you can upload to any writable remote folder, including destinations outside the SFTP home folder and the incremental deployment root. Select local files or folders and use the upload button or context menu to send them to the current remote folder. To choose another destination, drag the selection onto a folder in the remote pane.

Uploading a folder preserves its name and contents. 3SSH checks paths and detects conflicts. Confirm the destination in the preview and decide how to handle any existing files. Check transfer progress before closing the site.

For incremental upload, set both roots. For example, with local root
`D:\site` and remote root `/srv/site`, the file `D:\site\css\app.css` maps to
`/srv/site/css/app.css` even when the remote pane shows another directory.

## Choose files for an incremental upload

1. Open **Changes** and filter the results by relative path. **Select all** and **Invert selection** at the bottom left apply to all matching files, including rows outside the window. To leave out a few files, select them first and then invert the selection.
2. Open the upload preview. Every file starts checked. Click a row to review its source and destination. Use its checkbox to include or exclude the file. **Select all** and **Invert selection** at the bottom left apply to the current preview list. The file count, total size and conflict count update as you make changes.
3. Choose **Compare contents** to see only differences. For same-size files, 3SSH reads the remote file over SFTP to compare SHA-256 hashes. Inverting the selection here leaves hidden files unchanged. **Show all** brings back the full list with your choices intact.
4. Review any conflicts and confirm. Only checked files in the current list go into the queue. Overwrite and skip decisions apply only to those files.

## Work across tabs

Open another shell for a second command. Changing the shell directory leaves both file panes untouched. The editor saves changes only to the original file, regardless of the deployment roots or the folders now open in the file panes. Check the encoding and save your work before closing the site.

## Copy, paste and edit in the shell

- Drag over text with the left mouse button and release to copy. Right-click to paste. If Vim or another program handles the mouse, hold Shift while dragging or right-clicking.
- Copy with Ctrl+Insert or Ctrl+Shift+C. Paste with Shift+Insert or Ctrl+Shift+V. Ctrl+C still goes to the remote program. Review the confirmation prompt before pasting line breaks or control characters other than tabs.
- Pressing Enter immediately after selecting text leaves the command line untouched. Press Enter again to send it.
- In Vim, press `i` to enter Insert mode before pasting code. If Vim requests bracketed paste, 3SSH marks the start and end of the text so Vim can preserve its indentation. On older versions, try `:set paste` in Normal mode, press `i` and paste, then press Esc and run `:set nopaste`.
- **Enhance vi** is on by default for compatible shells such as Bash and Zsh. It starts `vim` or `vim.tiny` with line numbers, a mode indicator and arrow key support. It waits up to 100 ms after Esc for special keys. To use the server’s configuration and plugins, run `vim` directly or turn off **Enhance vi** under **Sites → Paths & deployment** and reconnect. Turn it off before connecting to a device console.

## Updates and troubleshooting

Close 3SSH before replacing the executable. Settings stay under
`%APPDATA%\NexSSH` for compatibility. Keep this directory private.
If the workspace does not open, check your credentials, SFTP access and permission to list the remote folder.
For [support](https://github.com/stjnu/3ssh/issues/new/choose), include the version and a sanitized error message.
