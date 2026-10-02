# VS Code 在 WSL 中的扩展位置

> 状态：草稿
> 篇章级别：进阶篇
> 上一篇：[编辑器入门](../入门篇/01_VSCode安装配置与常用插件.md)
> 下一篇：[实际连接 WSL](../../../Linux基础/进阶篇/02.5_VSCode连接WSL使用.md)
> 更新时间：2026-10-02
> 适用范围：已经安装 Windows VS Code 并准备 WSL Ubuntu；本篇比较本地与 Linux 的扩展职责。

先完成 [编辑器入门](../入门篇/01_VSCode安装配置与常用插件.md) 和 [Linux 安装](../../../Linux基础/入门篇/02_安装Linux.md)。当前只在 Windows 学语法时可以跳过。

## WSL：让 Windows 中的 VS Code 使用 Ubuntu 工具

只有采用“Windows + WSL”路线时才需要安装 `WSL` 扩展。扩展本身装在 Windows 本地，连接成功后由 Ubuntu 中的 VS Code Server 访问 Linux 文件、终端和编程工具。

![VS Code 官方 WSL 工作结构图](../images/02.5_official_vscode_wsl_architecture.png)

图中左侧是 Windows 中的 VS Code 界面，右侧是 WSL 中的文件、终端、应用程序和调试器。具体连接操作见 [番外：使用 VS Code 连接 WSL](../../../Linux基础/进阶篇/02.5_VSCode连接WSL使用.md)。

## WSL 中的插件应该装在哪里

| 内容 | 推荐位置 | 原因 |
| --- | --- | --- |
| 中文语言包、主题和窗口外观扩展 | Local（Windows） | 它们负责本地 VS Code 界面 |
| WSL 扩展本身 | Local（Windows） | 它负责建立 Windows 与 Ubuntu 的连接 |
| Python、C/C++、CMake Tools、ROS 等开发插件 | WSL: Ubuntu | 它们需要读取 Linux 文件、解释器、编译器和头文件 |
| Python、GCC、GDB、ROS 2 | Ubuntu 系统 | 它们是真正运行、编译或调试程序的工具 |

左下角没有 `WSL: ...` 时，当前仍是 Windows 本地窗口；这时安装 Python 或 C/C++ 插件只会配置 Windows 侧。连接步骤见 [番外：使用 VS Code 连接 WSL](../../../Linux基础/进阶篇/02.5_VSCode连接WSL使用.md)。

## 小练习：同名扩展装在哪一端

Windows 本地已有 Python 扩展，连接 WSL 后准备运行 Ubuntu 中的 Python 文件。是否仅凭本地扩展已安装，就能证明 Linux 解释器和扩展都已准备好？

### 参考结果与解释

不能。窗口连接位置、扩展安装位置和真实解释器是分别检查的条件。按本篇表格检查 WSL 的开发扩展，并在 Ubuntu 中检查解释器。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| VS Code 官方 Windows 安装文档 | https://code.visualstudio.com/docs/setup/windows | 2026-10-01 | 核对 User Setup、安装位置、PATH 和更新方式 |
| VS Code 官方 Linux 安装文档 | https://code.visualstudio.com/docs/setup/linux | 2026-10-01 | 核对 Ubuntu `.deb`、官方软件源与 Snap 安装方式 |
| VS Code 官方显示语言文档 | https://code.visualstudio.com/docs/configure/locales | 2026-07-16 | 核对简体中文语言包、`Configure Display Language` 和 `zh-cn`；正文提示图来自该页 |
| VS Code 官方扩展市场文档 | https://code.visualstudio.com/docs/configure/extensions/extension-marketplace | 2026-07-16 | 核对扩展搜索、安装、标识、禁用和卸载；正文 Python 扩展图来自该页 |
| VS Code 官方 Profiles 文档 | https://code.visualstudio.com/docs/configure/profiles | 2026-10-01 | 核对空 Profile、扩展隔离、当前 Profile、工作区关联和切换入口 |
| VS Code 官方设置文档 | https://code.visualstudio.com/docs/configure/settings | 2026-10-01 | 核对用户设置、工作区设置、图形设置页和 `settings.json` |
| Microsoft / VS Code 真实配图原图 | [窗口](https://github.com/microsoft/vscode-docs/blob/b8a4313cf7a13ae864d0a064cb8a24c1ee50dfd7/docs/configure/images/custom-layout/primary-side-bar.png)、[Python 补全](https://github.com/microsoft/vscode-docs/blob/b8a4313cf7a13ae864d0a064cb8a24c1ee50dfd7/docs/python/images/tutorial/intellisense01.png)、[User 标签](https://github.com/microsoft/vscode-docs/blob/b8a4313cf7a13ae864d0a064cb8a24c1ee50dfd7/docs/configure/images/settings/settings-editor-user-tab.png)、[设置搜索](https://github.com/microsoft/vscode-docs/blob/b8a4313cf7a13ae864d0a064cb8a24c1ee50dfd7/docs/configure/images/settings/settings-search.png)；来源页：[界面布局](https://code.visualstudio.com/docs/configure/custom-layout)、[Python 教程](https://code.visualstudio.com/docs/python/python-tutorial)及上方设置文档 | 固定提交 `b8a4313`，2026-10-01 获取；原图未改动 | 辨认真实窗口、补全、设置范围与相近选项；署名 Microsoft，文档许可见 [CC BY 3.0 US 声明](https://github.com/microsoft/vscode-docs/blob/b8a4313cf7a13ae864d0a064cb8a24c1ee50dfd7/LICENSE.md) |
| VS Code 官方 C++ Linux 教程 | https://code.visualstudio.com/docs/cpp/config-linux | 2026-07-16 | 核对 C/C++ 插件、GCC 与 GDB 分工；正文 C/C++ 扩展图来自该页 |
| VS Code 官方 WSL 入门教程 | https://code.visualstudio.com/docs/remote/wsl-tutorial | 2026-07-16 | 核对 Windows—WSL 分工、Server 和扩展安装位置；正文 WSL 结构图来自该页 |

## 下一步

继续 [VS Code 连接 WSL](../../../Linux基础/进阶篇/02.5_VSCode连接WSL使用.md) 的实际步骤；本地开发回 [编辑器入门](../入门篇/01_VSCode安装配置与常用插件.md)。
