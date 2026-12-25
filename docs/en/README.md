# First connection

[Download 3SSH](https://github.com/stjnu/3ssh/releases/latest) for Windows 11 x64. Extract the ZIP to its own folder. If Slim prompts for .NET, install the x64 Desktop Runtime for .NET 10 or use Full.

1. Start **3SSH.exe** and add a site. Enter the server address, SSH port and username.
2. Choose password or private key authentication. For an encrypted key, enter its passphrase. Only enable credential storage on a trusted Windows account.
3. Set the initial folders, then save and connect. Compare the SHA256 host fingerprint with the server administrator through a trusted channel before accepting it. Stop if it changes unexpectedly.

![Site configuration](../../images/connect-en.webp)

## Transfer a file

Choose a local file and browse to its destination in the remote pane. In directory mode, uploading a file places it in the current remote folder. Selecting a folder includes its name. Review any overwrite prompt and check transfer progress before closing the site.

For incremental upload, set both roots. For example, with local root
`D:\site` and remote root `/srv/site`, the file `D:\site\css\app.css` maps to
`/srv/site/css/app.css` even when the remote pane shows another directory.
Scan for changes, review the selected paths and start the upload.

## Work across tabs

Open another shell for a second command. Changing the shell directory leaves both file panes untouched. In the editor, check the encoding before saving. Save open work before closing a site.

## Updates and troubleshooting

Close 3SSH before replacing the executable. Settings stay under
`%APPDATA%\NexSSH` for compatibility. Keep this directory private.
If login succeeds but file browsing fails, check SFTP access and directory permissions.
For [support](https://github.com/stjnu/3ssh/issues/new/choose), include the version and a sanitized error message.
