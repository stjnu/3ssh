# First connection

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
Scan for changes, review the selected paths and start the upload.

## Work across tabs

Open another shell for a second command. Changing the shell directory leaves both file panes untouched. The editor saves changes only to the original file, regardless of the deployment roots or the folders now open in the file panes. Check the encoding and save your work before closing the site.

## Updates and troubleshooting

Close 3SSH before replacing the executable. Settings stay under
`%APPDATA%\NexSSH` for compatibility. Keep this directory private.
If the workspace does not open, check your credentials, SFTP access and permission to list the remote folder.
For [support](https://github.com/stjnu/3ssh/issues/new/choose), include the version and a sanitized error message.
