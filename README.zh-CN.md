<img src="images/logo.svg" width="52" alt="3SSH">

# 3SSH Windows 客户端

[English](README.md) · [官网](https://3ssh.net/) · [历史版本](https://github.com/stjnu/3ssh/releases)

左边浏览本地文件，中间管理远程目录，右边运行 SSH 终端。每个站点都有独立的工作区，切换标签后，其他会话继续运行。

![三栏工作区](images/workspace-zh-cn.webp)

## 下载 Windows 11 x64 版

[**完整版 · 70.9 MiB**](https://github.com/stjnu/3ssh/releases/download/v0.1.3/3SSH-0.1.3-win-x64-full.zip) · [精简版 · 4.5 MiB](https://github.com/stjnu/3ssh/releases/download/v0.1.3/3SSH-0.1.3-win-x64-slim.zip) · [SHA-256 校验值](https://github.com/stjnu/3ssh/releases/download/v0.1.3/SHA256SUMS.txt)

**0.1.3 · Build 46**。首次使用推荐完整版，自带运行时。已安装 [.NET 10 桌面运行时 x64](https://dotnet.microsoft.com/zh-cn/download/dotnet/10.0) 的电脑可选精简版。两个版本功能相同，解压后运行 **3SSH.exe**。

[使用指南](docs/zh-CN/README.md) · [更新记录](CHANGELOG.md)

## 上传时保留目录结构

临时传一个文件，可以直接在远程面板打开目标目录。经常更新同一个项目时，设置本地和远程根目录，使用增量模式按相对路径上传。在增量上传预览中核对路径和冲突，用左下角的「全选」「反选」调整勾选范围。确认后，只有当前列表中勾选的文件进入队列。

![增量上传](images/incremental-zh-cn.webp)

## 编辑文件，切回终端验证

在站点内打开文本文件，检查编码和换行符，保存后切回同一站点的 Shell 验证结果。左键拖选文字，松开即复制，点右键粘贴。远端程序接管鼠标时，按住 Shift 再操作。

![内置编辑器](images/editor-zh-cn.webp)

## 调整工作区

拖动分隔条调整三栏宽度，选择浅色、深色或跟随系统。设置中可切换 28 种界面语言。

![深色主题](images/dark-zh-cn.webp)

## 反馈与支持

[使用讨论](https://github.com/stjnu/3ssh/discussions) · [提交问题或建议](https://github.com/stjnu/3ssh/issues/new/choose) · [私密报告安全问题](SECURITY.md)

3SSH 为[闭源软件](LICENSE)，本仓库提供下载和使用文档。[第三方许可声明](THIRD-PARTY-NOTICES.md)
