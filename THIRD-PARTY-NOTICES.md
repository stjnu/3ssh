# 3SSH 随附组件

组件版权归各自作者所有。许可原文随 3SSH.exe 内嵌，运行时释放到单文件缓存下的 licenses 目录。完整版包含 .NET 10 桌面运行时，精简版使用系统安装的运行时。所有软件按各自许可证提供。

| 组件 | 实际版本 | 许可证及原文 |
| --- | --- | --- |
| [Windows Terminal](https://github.com/microsoft/terminal/tree/9ae724aa5b080aafbeea2bbf88db630b182cc802/src/cascadia/WpfTerminalControl) | CI.Microsoft.Terminal.Wpf 1.25.260303002，WPF 和 win-x64 原生 DLL | MIT，WindowsTerminal.txt、WindowsTerminal.NOTICE.md |
| [AvalonEdit](https://github.com/icsharpcode/AvalonEdit/tree/862415d51eddc9eac93f462dbc522ffbf929cd52) | 6.3.1.120 | MIT，AvalonEdit.txt |
| [SSH.NET](https://github.com/sshnet/SSH.NET/tree/2026.0.1) | 2026.0.1 | MIT，SSH.NET.txt |
| [BouncyCastle.Cryptography](https://www.nuget.org/packages/BouncyCastle.Cryptography/2.7.0) | 2.7.0 | MIT，BouncyCastle.md |
| [CommunityToolkit.Mvvm](https://github.com/CommunityToolkit/dotnet) | 8.4.2 | MIT，MVVM.md、MVVM.NOTICE.txt |
| Microsoft.Extensions.Logging.Abstractions、Microsoft.Extensions.DependencyInjection.Abstractions | 8.0.3、8.0.2 | MIT，Logging.*、DI.* |
| [.NET Runtime 与 Windows Desktop](https://github.com/dotnet/runtime) | 完整版随附 10.0.16 x64，精简版使用系统安装的 10.0 x64 | MIT，Runtime.*、WindowsDesktop.txt |

终端 NuGet 包由 CI2Nuget Repackage Team 重新打包。包元数据没有单列许可证，以上许可与公告取自其记录的 Microsoft 源码提交。构建时校验两个 DLL 的 Microsoft Authenticode 签名。未分发 OpenSSH、ConPTY、测试服务器、测试框架、虚拟机或第三方完整源码。
