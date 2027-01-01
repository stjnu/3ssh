# 3SSH 0.1.7 · Build 50

## First connection

[Download 3SSH](https://github.com/stjnu/3ssh/releases/latest) for Windows 11 x64. Extract the ZIP to its own folder. If Slim prompts for .NET, install the x64 Desktop Runtime for .NET 10 or use Full.

1. Start **3SSH.exe** and add a site. Enter the server address, SSH port and username.
2. Choose password or private key authentication. For an encrypted key, enter its passphrase. Only enable credential storage on a trusted Windows account.
3. Under **Paths & deployment**, set **Remote folder** to the initial SFTP folder or leave it blank to use the SFTP home folder. Save and connect. Compare the SHA256 host fingerprint with the server administrator through a trusted channel before accepting it. Stop if it changes unexpectedly.

The **Connecting** dialog shows the site, address and progress while 3SSH connects to SFTP and reads the remote folder. Choose **Cancel** to return to your sites. If the connection fails, check the error and retry in the same dialog. On success, the workspace opens. When you reopen a site, 3SSH tries the last folder first and falls back to the initial folder if needed.

In **Sites**, look in the upper-right corner of the **New site** or **Edit site** form for the version and build number, such as `v0.1.7 #50`. You can also find them on the workspace status bar. Hover over the version to see the processor architecture.

![Site configuration](../../images/connect-en.webp)

## Transfer a file

In **Folders**, you can upload to any writable remote folder, including destinations outside the SFTP home folder and the incremental deployment root. Select local files or folders and use the upload button or context menu to send them to the current remote folder. To choose another destination, drag the selection onto a folder in the remote pane.

Uploading a folder preserves its name and contents. 3SSH checks paths and detects conflicts. Confirm the destination in the preview and decide how to handle any existing files. Check transfer progress before closing the site.

For incremental upload, set both roots. For example, with local root
`D:\site` and remote root `/srv/site`, the file `D:\site\css\app.css` maps to
`/srv/site/css/app.css` even when the remote pane shows another directory.

## Choose files for an incremental upload

Open **Changes** and choose a time range. 3SSH lists files by their last local modification time. Press Ctrl+F to filter the results. Start with `*.py *.js -test -backup` to list Python and JavaScript files outside all `test` and `backup` folders.

### Filter files and folders

Separate rules with spaces. Prefix a rule with `-` to exclude matches. If you include both file and folder patterns, a result must match at least one pattern from each group. Exclusions always win. Matching ignores case and accepts both slash styles.

| Filter | What it does |
| --- | --- |
| `src static` | Includes both folder trees at any depth. |
| `-test` | Excludes folders named `test` and their contents. Keeps `test2` and `latest`. |
| `-test*` | Also excludes folders such as `test2` and `test_data`. |
| `-static/js` | Excludes the folder under the local root, keeping `modules/static/js`. |
| `*.js static -vendor -lib` | Includes JavaScript files under `static` and skips `vendor` and `lib` trees. |
| `-"old backup"` | Excludes a folder whose name contains a space. |
| `file:README` | Matches a file without an extension. |
| `dir:build.v2` | Matches a folder with a dot in its name. |
| `text:login` | Restores the earlier substring search anywhere in the relative path. |

Plain words and names such as `.git` match entire folder names. Use `*` for all filenames, `*.*` for names containing a dot, or `file:new*` for filenames starting with `new`. A wildcard in a path stays within one folder name. The shortcut `-*/temp/*` works like `-temp`.

3SSH remembers the last valid filter for each site and local root. An unmatched quote hides the results until you correct it. Choose **×** to clear the filter. 3SSH rescans skipped folders as needed, keeping the same starting time.

### Check destinations and confirm

1. Select files again whenever the filter changes. **Select all** and **Invert selection** at the bottom left apply to all matching files, including rows outside the window.
2. Choose **Upload selected…**. 3SSH checks the selected files against the remote root and shows progress, failures and elapsed time. For example, **4/14** means 4 of 14 files have been checked. You can switch sites, minimize 3SSH or use another app while the checks run. If any checks fail, return to the original site to see the paths and errors and choose **Retry failed items**. **Cancel** stops the check and keeps your local selection.
3. Once all checks succeed, the upload preview opens when the original site is active. Every file starts checked. Click a row to review its source and destination. Use its checkbox to include or exclude the file. **Select all** and **Invert selection** at the bottom left apply to the current preview list. The file count, total size and conflict count update as you make changes.
4. Choose **Compare contents** to see only differences. In both **Folders** and **Changes**, 3SSH reads each same-size remote file over SFTP and compares SHA-256 hashes locally. It checks the entire preview, including unchecked files. If you cancel or a comparison fails, the original list stays in place. Inverting the selection in the differences list leaves hidden files unchanged. **Show all** brings back the full list with your choices intact.
5. Review any conflicts and confirm. Only checked files in the current list go into the queue. Overwrite and skip decisions apply only to those files.

If a batch is waiting for confirmation, open **Transfer queue** at the bottom of the workspace. Choose **Review transfers** to inspect the list or **Cancel** next to it to discard the batch. Completed transfers can stay in the queue when you start your next upload.

Under **Connection** for the site, set **Parallel remote comparisons** to 1, 2, 4, 8 or 16. Reopen the site to apply the change. This limit applies to both the initial destination checks in **Changes** and **Compare contents** in either upload preview. The default is 8. For example, if six files have remote copies of the same size, 3SSH can compare all six at once with separate SFTP connections. Initial checks can share a folder listing, so they may use fewer connections. Try 1 or 2 if your server limits connections. **Parallel uploads** controls uploads separately.

When you select a small batch across folders, 3SSH checks the selected paths in parallel. This can reduce the wait for an upload preview, especially in large folders.

## Work across tabs

Open another shell for a second command. Changing the shell directory leaves both file panes untouched. The editor saves changes only to the original file, regardless of the deployment roots or the folders now open in the file panes. Check the encoding and save your work before closing the site.

## Copy, paste and edit in the shell

- Hold the left mouse button and drag over text. For longer output, keep the pointer at the top or bottom edge of the shell to scroll and extend the selection. Move back toward the center to pause. Release the button to copy the entire selection. Right-click to paste. If Vim or another program handles the mouse, hold Shift while dragging or right-clicking.
- Copy with Ctrl+Insert or Ctrl+Shift+C. Paste with Shift+Insert or Ctrl+Shift+V. Ctrl+C still goes to the remote program. Review the confirmation prompt before pasting line breaks or control characters other than tabs.
- Pressing Enter immediately after selecting text leaves the command line untouched. Press Enter again to send it.
- In Vim, press `i` to enter Insert mode before pasting code. If Vim requests bracketed paste, 3SSH marks the start and end of the text so Vim can preserve its indentation. On older versions, try `:set paste` in Normal mode, press `i` and paste, then press Esc and run `:set nopaste`.
- **Enhance vi** is on by default for compatible shells such as Bash and Zsh. It starts `vim` or `vim.tiny` with line numbers, a mode indicator and arrow key support. It waits up to 100 ms after Esc for special keys. To use the server’s configuration and plugins, run `vim` directly or turn off **Enhance vi** under **Sites → Paths & deployment** and reconnect. Turn it off before connecting to a device console.

## Updates and troubleshooting

Close 3SSH before replacing the executable. Settings stay under
`%APPDATA%\NexSSH` for compatibility. Keep this directory private.
If the workspace does not open, check your credentials, SFTP access and permission to list the remote folder.
For [support](https://github.com/stjnu/3ssh/issues/new/choose), include the version and a sanitized error message.
