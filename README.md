<img src="images/logo.svg" width="52" alt="3SSH">

# 3SSH for Windows

[简体中文](README.zh-CN.md) · [Website](https://3ssh.net/) · [All releases](https://github.com/stjnu/3ssh/releases)

Keep your local folder, remote files and SSH terminals side by side. Each site has its own tabs and remembers where you left off.

![The three panes in 3SSH](images/workspace-en.webp)

## Download for Windows 11 x64

[**Full edition · 71.0 MiB**](https://github.com/stjnu/3ssh/releases/download/v0.1.7/3SSH-0.1.7-win-x64-full.zip) · [Slim edition · 4.5 MiB](https://github.com/stjnu/3ssh/releases/download/v0.1.7/3SSH-0.1.7-win-x64-slim.zip) · [Checksums](https://github.com/stjnu/3ssh/releases/download/v0.1.7/SHA256SUMS.txt)

**v0.1.7 · Build 50** includes the .NET desktop runtime in the Full edition. Slim requires the [.NET 10 Desktop Runtime for x64](https://dotnet.microsoft.com/download/dotnet/10.0). Extract the ZIP and run **3SSH.exe**. Both editions include all features.

[Set up your first site](docs/en/README.md) · [Release notes](CHANGELOG.md)

## Upload to the right folder

For a quick transfer, open the destination in the remote pane. For repeat deployments, set the local and remote roots and open **Changes**. Enter `*.py *.js -test -backup` to find Python and JavaScript files outside the `test` and `backup` folders.

Select files and choose **Upload selected…**. You can switch apps or sites while 3SSH checks remote destinations in parallel. Return to the original site to review the file list or retry failed checks. Only checked files in the current list enter the queue when you confirm.

In the upload preview, choose **Compare contents** to hide identical files. The site’s **Parallel remote comparisons** setting controls how many files 3SSH can compare at once. The default is 8.

![Incremental file selection](images/incremental-en.webp)

## Edit and check your work

Open text files in a site tab. Check the encoding and line endings, save your changes and switch to a shell to inspect the result. To copy more than one screen of output, drag to the top or bottom edge and hold to keep scrolling. Move back toward the center to pause. Release to copy and right-click to paste. Hold Shift for these actions when a remote program handles mouse clicks. Other sessions keep running in the background.

![Built-in text editor](images/editor-en.webp)

## Make the workspace yours

Resize the panes, switch between light and dark themes or follow Windows. Choose from 28 interface languages in Settings. To check your version and build number, open **Sites** and look at the top right of the site form.

![Dark theme](images/dark-en.webp)

## Support

[Ask a question](https://github.com/stjnu/3ssh/discussions) · [Report a bug or request a feature](https://github.com/stjnu/3ssh/issues/new/choose) · [Report a security issue privately](SECURITY.md)

3SSH is [proprietary](LICENSE). This repository hosts downloads and documentation. [Third-party notices](THIRD-PARTY-NOTICES.md)
