# Profile 与多场景配置

> 状态：草稿
> 篇章级别：进阶篇
> 上一篇：[编辑器入门](../入门篇/01_VSCode安装配置与常用插件.md)
> 下一篇：[导入配置模板](./03_VSCode插件配置模板导入.md)
> 更新时间：2026-10-02
> 适用范围：已经会安装扩展、区分用户设置和工作区设置；需要切换多个开发场景时选读。

先回读 [编辑器入门](../入门篇/01_VSCode安装配置与常用插件.md) 的设置范围；本篇只管理编辑器配置，不要求重新安装语言环境。

## 使用 Profile 分开不同开发场景

如果以后学习 Python、C++ 和 ROS 2 时，发现扩展越来越多、很难判断当前启用了哪些功能，可以把每个场景的扩展、用户设置和界面布局分别存成一套配置。这种可以命名、切换的组合叫 **Profile（配置文件）**。

Profile 管理当前窗口的编辑器配置；工程中的 `.vscode/settings.json` 则负责那个工程的工作区设置。两者范围不同。

只有在不同场景的扩展较多、容易相互干扰时，才需要建立多个 Profile。例如，可以把 Python、普通 C/C++ 和 ROS 2 分成不同 Profile；只学习一种语言时，继续使用默认 Profile 即可。

创建时点击“文件（File）→ 首选项（Preferences）→ 配置文件（Profiles）”，进入 Profiles 编辑器，再点击“新建配置文件（New Profile）”。选择空配置后，只安装当前场景需要的扩展；切换时在 Profiles 编辑器找到目标名称，点击“在当前窗口中使用此配置文件（Use this Profile for Current Window）”。左下角齿轮中的“配置文件”也能打开这个编辑器。Profile 不会安装解释器、编译器、ROS 2 或设备工具链，也不会自动识别应该打开哪个工程目录。

本知识库提供的模板及完整导入步骤见 [导入 VS Code 插件配置模板](./03_VSCode插件配置模板导入.md)。模板只是快速建立扩展组合的入口，不是后续课程的必需条件。

## 小练习：切换配置能解决哪类问题

Python 和 STM32 的扩展互相干扰，以及机器上没有 Python 解释器，这两种情况都能靠新建 Profile 解决吗？

### 参考结果与解释

Profile 可以分开扩展组合与编辑器偏好；没有解释器时仍需语言环境配置。切换编辑器配置不能安装或代替真实工具链。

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

需要复用现有配置时读 [导入配置模板](./03_VSCode插件配置模板导入.md)；否则回 [VS Code 入口](../README.md)。
