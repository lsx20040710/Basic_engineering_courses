# VS Code 安装、基础配置与常用插件

> 状态：草稿
> 篇章级别：入门篇
> 顺序编号：01
> 上一篇：[为什么要学习多种编程语言](../../../编程基础/入门篇/01_为什么要学习多种编程语言.md)
> 下一篇：[VS Code 插件与编程环境的区别](./02_VSCode插件与编程环境的区别.md)
> 更新时间：2026-10-02
> 适用范围：Windows 本地开发、Windows 配合 WSL 2 使用，或原生 Ubuntu 桌面；面向第一次配置代码编辑器的读者。

上一篇里，我们看到同一套机器人软件可能使用多种语言。现在要开始写代码，先解决一个实际问题：文件放在哪里编辑，扩展从哪里安装，使用 Windows 或 WSL 时又该打开哪一种窗口？

VS Code 把文件列表、编辑区、终端和调试入口放在同一个窗口里。它是一款代码编辑器；安装到编辑器里的扩展，也叫插件，能够增加语言提示和操作入口。真正执行 Python 或编译 C++ 的工具，仍要在后面的语言环境课中安装。

本篇先带你安装编辑器、找到常用按钮，只启用当前任务需要的扩展。完成后，你应能打开一个练习文件夹、核对已安装扩展，并说清当前窗口使用 Windows 还是 Ubuntu 中的工具。

## 开始前需要会什么

先读 [为什么要学习多种编程语言](../../../编程基础/入门篇/01_为什么要学习多种编程语言.md)。默认从 Windows 本地学习开始，不需要先装 Linux。只有已经选择 WSL 路线时，才先完成 [安装 Linux](../../../Linux/入门篇/02_安装Linux.md)，再跟随本篇准备 Windows 版 VS Code 与 WSL 扩展。

下面沿着“准备一个练习文件夹”的任务往前走。先选择安装位置，再找到文件、扩展和设置入口；原生 Ubuntu 用户走对应安装分支，其余界面操作基本相同。

![根据 Windows、WSL 或原生 Ubuntu 选择 VS Code 安装方式](../images/01_vscode_setup_flow_生成示意.png)

AI 生成教学示意，非实拍。

## 第 1 步：先按实际系统选择安装位置

| 实际学习环境 | VS Code 安装在哪里 | 关键要求 |
| --- | --- | --- |
| Windows 本地开发 | Windows | 安装 Windows 版 VS Code |
| Windows + WSL 中开发 Linux/ROS 工程 | Windows | 安装 Windows 版 VS Code，再用 WSL 插件连接 Ubuntu |
| 原生 Ubuntu 桌面 | Ubuntu | 安装 Linux 官方安装包 |

WSL 中不需要再装一套 Linux 图形版 VS Code，由 Windows 版通过 WSL 插件直接连接 Ubuntu。选择路线时看“代码最终在哪个系统运行”：零基础阶段默认先走 **Windows 本地开发** 路线。

## 第 2 步：在 Windows 中安装 VS Code

Windows 本地用户和 Windows + WSL 用户都按下面三步安装：

1. 打开 [VS Code 官方下载页](https://code.visualstudio.com/download)，找到 Windows 区域，按电脑的处理器架构选择 `User Installer`。一般 Intel/AMD 电脑选 x64，Windows ARM 设备选 Arm64；不确定时在“开始 → 设置 → 系统 → 关于”中查看系统类型。
2. 运行 `VSCodeUserSetup-<版本>.exe`，按安装向导完成安装。官方推荐多数个人用户使用 User Setup，它无需管理员权限并支持平滑更新。向导中的 `Add to PATH` 建议保持勾选，方便后续在终端使用 `code` 命令。
3. 从 Windows 开始菜单打开 VS Code，点击顶部菜单“帮助（Help）→ 关于（About）”。弹窗能显示版本号，说明图形程序安装成功。

> 如果后续使用 WSL，可按 [番外：使用 VS Code 连接 WSL](../../../Linux/进阶篇/02.5_VSCode连接WSL使用.md) 接入 Ubuntu；原生 Ubuntu 桌面用户可在同一下载页获取对应架构的 `.deb` 安装包，按 Ubuntu 常规软件方式安装。

## 第 3 步：认识最常用的界面入口

先看真实窗口，找到左侧竖排图标，以及紧邻它的文件列表。下面是 VS Code 官方截图：

![VS Code 官方真实窗口中的活动栏和资源管理器](../images/01_official_primary_side_bar.png)

最左侧被选中的双页纸图标是资源管理器入口，红框中的 `EXPLORER` 区域显示当前文件夹和文件。顶部是窗口标题区，底部是状态栏。图中的 `VSCODE101` 和文件属于官方示例，你无需创建相同项目；还没有打开文件时，中间显示 VS Code 标志也正常。

再看下面这张真实窗口的区域标注，按编号逐个找到相同位置：

![真实 VS Code 窗口中的七个常用区域标注](../images/01_vscode_main_interface_annotated.png)

上图基于仓库已有的 Windows 实际窗口截图，圈号是后加标注。项目名、串口代码、终端路径与 Conda 环境只属于截图现场，不需要照着创建或运行；这里仅辨认窗口区域。初学时先记住：①活动栏负责切换工具，②资源管理器负责找文件，③编辑区负责写代码，④底部面板包含终端，⑤状态栏显示当前环境，⑥顶部用于识别和搜索工程，⑦三角形按钮用于运行。

其中，本篇最常用的图形入口如下：

| 界面位置 | 打开方法 | 用途 |
| --- | --- | --- |
| 文件资源管理器 | 点击左侧活动栏最上方的文件图标 | 查看工程目录和文件 |
| 扩展 | 点击左侧活动栏的四方块图标 | 安装、禁用和卸载插件 |
| 命令面板 | 点击顶部菜单“查看（View）→ 命令面板（Command Palette）” | 搜索 VS Code 和插件提供的命令 |
| 设置 | 点击左下角齿轮 →“设置（Settings）” | 修改编辑器和插件设置 |
| 集成终端 | 点击顶部菜单“终端（Terminal）→ 新建终端（New Terminal）” | 在当前工程环境中执行命令 |

先做一个不需要语言环境的操作：

1. 在系统文件管理器中，在自己的文档目录新建 `code_practice` 文件夹。
2. 回到 VS Code，点击“文件（File）→ 打开文件夹（Open Folder）”，选择刚创建的文件夹并确认。
3. 点击左侧文件图标，确认文件列表顶部显示 `code_practice`。此时文件夹为空，是正常结果。

以后练习代码时，就把文件保存在所打开的文件夹里。VS Code 会把它作为当前工作区，也就是这一窗口正在处理的一组文件。完整工程应打开包含构建或运行入口的根目录；这个目录不一定是 Git 仓库的最外层。只打开单个文件或多个工程的共同父目录时，插件可能无法判断该使用哪个工程配置。

熟悉界面后可以再学习快捷键；本篇所有基础操作都能通过可见图标或菜单完成。

## 第 4 步：安装简体中文界面

1. 点击 VS Code 左侧活动栏的四方块图标，打开“扩展（Extensions）”页面。
2. 搜索 `chinese`。
3. 确认名称为 `Chinese (Simplified) Language Pack for Visual Studio Code`、发布者为 Microsoft，再点击 `Install`。
4. 点击右下角通知中的“Change Language and Restart”或“更改语言并重启”，选择 `zh-cn` 后让 VS Code 重启。

![VS Code 官方简体中文语言包重启提示](../images/01_official_chinese_language_pack.png)

语言包只改变菜单、按钮和提示文字，不会增加 Python 或 C++ 编程能力。

## 第 5 步：按扩展标识安装常用插件

现在文件夹已经能打开，接下来让编辑器认识你准备学习的语言。在扩展页只搜“Python”或“C++”，会出现很多名称相近的结果。每个扩展还有一个 `发布者.扩展名` 形式的唯一标识；用 `@id:` 加上这个标识搜索，可以直接找到目标扩展。

学 Python 时先装 Python 扩展，学 C/C++ 时先装 C/C++ 扩展。WSL 扩展等你选择 WSL 路线时再装，不要求把整张表一次装齐。

| 需要的功能 | 扩展名称 | 精确扩展标识 | 发布者 |
| --- | --- | --- | --- |
| Python 编辑、运行和调试入口 | Python | `ms-python.python` | Microsoft |
| C/C++ 补全、导航和调试入口 | C/C++ | `ms-vscode.cpptools` | Microsoft |
| Windows 连接 WSL | WSL | `ms-vscode-remote.remote-wsl` | Microsoft |

这些插件都从同一个图形入口安装：

1. 点击左侧活动栏的四方块图标，打开扩展页。
2. 在搜索框输入完整的 `@id:<扩展标识>`。
3. 核对名称、发布者和扩展标识。
4. 点击 `Install`；在 WSL 窗口中，Python 和 C/C++ 旁可能显示 `Install in WSL: Ubuntu`，应点击该按钮安装到 Linux 侧。
5. 安装完成后，按钮会变成齿轮菜单或 `Uninstall`；出现“Reload Required”提示时，点击提示中的重新加载按钮。

下面分别说明 Python 和 C/C++ 插件的用途，按当前学习的语言选择即可。

### 5.1 Python：提供 Python 编辑和运行入口

`Python` 插件负责语法高亮、代码补全、运行按钮、调试入口和解释器选择。它不会安装 Python 解释器；真正运行代码的 Python 环境将在后续环境配置课中安装。

![VS Code 官方扩展页中的 Python 插件](../images/01_official_extensions_python.png)

上图左侧活动栏中被选中的四方块就是扩展入口。搜索结果中会出现多个名称相近的插件，应认准名称 `Python`、发布者 Microsoft 和标识 `ms-python.python`。

代码补全具体会出现在什么地方？看下面官方截图中正在输入的 `pr`：

![VS Code Python 插件在输入处给出 print 补全建议](../images/01_official_python_completion.png)

候选列表紧跟在输入处，第一项是 `print`。这是插件提供的编辑提示，画面上没有显示程序运行结果，因此不能凭补全出现就判断 Python 已经能运行。图中的代码和 `.venv` 文件夹来自官方示例，本篇只辨认补全界面；后续基础课使用本机解释器，无需照图建立虚拟环境。

### 5.2 C/C++：提供补全、跳转和调试入口

`C/C++` 插件让 VS Code 能识别 C 和 C++ 源码，并提供代码补全、定义跳转和调试界面。它不会安装 `g++`、Clang、MSVC 或 GDB。

![VS Code 官方扩展页中的 C/C++ 插件](../images/02_official_cpp_extension.png)

C/C++ 插件同样以 Microsoft 和 `ms-vscode.cpptools` 为准。Windows 主线下一步通过 Visual Studio 安装 MSVC 与调试工具；使用 WSL 时，应在已经连接 WSL 的窗口中点击 `Install in WSL: Ubuntu`，Linux 环境再安装 G++ 与 GDB。

需要连接 WSL 时，另读 [WSL 中的扩展位置](../进阶篇/04_WSL中的扩展位置.md)；当前 Windows 本地学习可以继续下面的设置。

## 第 6 步：完成最少且可控的基础配置

如果每次打开新文件夹都要重新调整字号，就很麻烦。VS Code 把设置分为两层：

- **用户设置（User）**：对当前电脑上打开的各个工程都生效，适合放字号、自动保存等通用偏好。
- **工作区设置（Workspace）**：只对当前打开的这一个文件夹生效（保存在该目录的 `.vscode/settings.json` 中），同名设置会覆盖用户设置。

点击左下角齿轮，再点击“设置（Settings）”打开图形设置页；先选择 `User` 标签，再配置：

![VS Code 官方设置页中的 User 标签与自动保存选项](../images/01_official_settings_user_tab.png)

红框中的 `User` 表示正在修改用户设置，旁边的 `Workspace` 是工作区设置。下方 `Files: Auto Save` 的下拉框显示 `afterDelay`，表示修改后等待一小段时间自动保存。先认准作用范围，再改选项。

搜索时不要只看第一个结果；同一个关键词可能对应多个不同设置：

![VS Code 官方设置页中搜索 wordwrap 的多个结果](../images/01_official_settings_search.png)

图中 `Diff Editor: Word Wrap` 面向文件差异比较，正文表格要找的是 `Editor: Word Wrap`。后者在截图中还是 `off`，本课需要时把它改为 `on`。

| 搜索关键词 | 设置项 | 初学阶段建议 |
| --- | --- | --- |
| `Auto Save` | `Files: Auto Save` | 选择 `afterDelay`，减少忘记保存 |
| `Font Size` | `Editor: Font Size` | 按屏幕调整，例如 `14` |
| `Word Wrap` | `Editor: Word Wrap` | 阅读 Markdown 或长注释时设为 `on` |
| `Format On Save` | `Editor: Format On Save` | 暂时关闭，先为具体语言确定格式化工具 |

`Format On Save` 会在保存时自动改写代码格式。Python、C++、Markdown 使用的格式化工具不同，尚未确定项目规则时不要全局打开。图形设置页修改后会自动写入配置文件，现阶段不需要手写 `settings.json`。

## 第 7 步：完成安装验证

按下面的图形界面路径确认：

1. 点击“帮助（Help）→ 关于（About）”，确认能看到 VS Code 版本号。
2. 点击左侧四方块图标，在扩展页搜索 `@installed`，确认需要的插件显示为已安装。
3. 使用 WSL 时，左下角显示 `WSL: Ubuntu...`，开发插件位于 `WSL: Ubuntu - Installed`。
4. 点击“终端（Terminal）→ 新建终端（New Terminal）”；WSL 窗口里执行 `cat /etc/os-release` 应显示 Ubuntu。

## 插件的禁用与卸载

1. 点击左侧活动栏的四方块图标，在扩展页搜索 `@installed`。
2. 点击目标插件右侧齿轮。
3. 临时排查冲突时选 `Disable` 或 `Disable (Workspace)`；确定不再使用时选 `Uninstall`。
4. 按提示执行 `Restart Extensions` 或重新加载窗口。

禁用只停止插件运行，卸载会删除插件文件；两者都不会卸载 Python、GCC 或项目里的依赖包。

多个开发场景需要隔离时，可选读 [Profile 与多场景配置](../进阶篇/05_Profile与多场景配置.md)，再学习模板导入；本机语法课使用默认 Profile 即可。

## 常见问题

| 现象 | 先检查什么 |
| --- | --- |
| PowerShell 提示 `code` 不是命令 | 完全重开终端，再执行 `code --version`；确认安装的是 Windows Installer 版本 |
| WSL 中 `code .` 无法连接 | Windows 是否安装 WSL 插件，Ubuntu 是否联网，左下角是否显示 WSL |
| 搜索 Python 出现很多同名插件 | 使用 `@id:ms-python.python`，核对发布者 Microsoft |
| 插件已安装但 Python 仍不能运行 | Python 解释器没有安装或没有被选中，先读下一篇分清插件与环境，再按路线进入 Python 环境配置 |
| 安装插件后工程变慢或报错 | 先对当前工作区禁用该插件，确认是否为插件冲突，再决定卸载 |
| C/C++ 的运行按钮突然消失 | 查看 C/C++ 扩展是否启用、文件后缀和右下角语言模式 |

## 小练习：字号改动属于哪个范围

保持 `code_practice` 文件夹打开，只改编辑器字号，不安装或运行语言环境。

1. 点击左下角齿轮 → 设置，记下 `User` 中 `Editor: Font Size` 的原值，暂时改成一个不同且看得清的值。观察编辑区，再通过“文件 → 新建窗口”打开一个空窗口：两边字号应怎样变化？
2. 如果只想让 `code_practice` 使用不同字号，应选 `User` 还是 `Workspace`？完成观察后，把改过的值恢复；若增加了工作区覆盖项，也将它清除。

### 参考结果与解释

1. 没有其他覆盖设置时，两边都使用修改后的字号，因为改的是用户设置。若不一致，先核对工作区是否单独覆盖了字号，不必重装编辑器。
2. 选该文件夹的 `Workspace`。它只限定当前工程范围，而不是让所有窗口都采用这项偏好。能解释作用范围，比只看到字号变大更能说明设置改对了。

完成本篇后，应能打开练习文件夹、找到插件、确认窗口与设置范围。解释器和编译器的安装与运行验证，接下来按语言环境课程完成。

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

## 下一篇

继续读 [VS Code 插件与编程环境的区别](./02_VSCode插件与编程环境的区别.md)，先理解插件与真实工具的分工，再进入 [编程基础的环境配置](../../../编程基础/环境配置/README.md)；两篇 Linux 环境笔记只在 FishROS 安装后检查出缺项时选修。
