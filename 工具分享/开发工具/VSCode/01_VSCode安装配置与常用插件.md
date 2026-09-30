# VS Code 安装、基础配置与常用插件

> 状态：草稿
> 顺序编号：01
> 上一篇：[为什么要学习多种编程语言](../../../软件/编程基础/01_为什么要学习多种编程语言.md)
> 下一篇：[VS Code 插件与编程环境的区别](./02_VSCode插件与编程环境的区别.md)
> 更新时间：2026-07-28
> 适用范围：Windows 本地开发、Windows 配合 WSL 2 使用，或原生 Ubuntu 桌面；面向第一次配置代码编辑器的读者。

## 学习目标

读完本篇后，应能按自己的系统选择正确的 VS Code 安装位置，通过图形界面安装当前学习任务需要的语言或远程扩展，理解用户设置、工作区设置和 Profile 的范围，并能验证 VS Code 和扩展是否安装成功。

## 前置知识

先读 [为什么要学习多种编程语言](../../../软件/编程基础/01_为什么要学习多种编程语言.md)，知道机器人项目经常同时使用 Python 和 C++。使用 WSL 时，只需先完成 [安装 Linux](../../../软件/Linux基础/02_安装Linux.md)；本篇安装好 Windows 版 VS Code 和 WSL 扩展后，再进入连接 WSL 的选修教程。

## 为什么先统一代码编辑入口

只用记事本也能写代码，但文件一多，就难以同时确认目录、语法提示、运行终端和当前使用的编程环境。机器人学习还会在 Windows 与 WSL 之间切换，同一个文件如果在错误的系统或解释器中运行，报错往往与代码本身无关。

VS Code 的用途是把文件、终端、插件和调试入口组织在一个窗口中。本篇先安装这个共同入口，并明确它应该装在哪个系统；Python 解释器、C++ 编译器和 ROS 2 本体仍由后续环境课负责。

## VS Code 是什么

VS Code = 微软提供的代码编辑器，负责打开工程、编辑文件、显示终端、运行插件和组织调试界面。

插件 = 安装到 VS Code 中、给编辑器增加语言支持或工具入口的软件组件。插件可以提供补全、跳转和调试按钮，但不等于 Python 解释器或 C++ 编译器。

![根据 Windows、WSL 或原生 Ubuntu 选择 VS Code 安装方式](images/01_vscode_setup_flow.svg)

## 第 1 步：先按实际系统选择安装位置

| 实际学习环境 | VS Code 安装在哪里 | 关键要求 |
| --- | --- | --- |
| Windows 本地开发 | Windows | 安装 Windows 版 VS Code |
| Windows + WSL 中开发 Linux/ROS 工程 | Windows | 安装 Windows 版 VS Code，再用 WSL 插件连接 Ubuntu |
| 原生 Ubuntu 桌面 | Ubuntu | 安装 Linux `.deb` 或官方 Snap 包 |
| 只有终端的 Ubuntu Server | 通常装在自己的电脑 | 使用 WSL、Remote SSH 等远程方式连接服务器 |

WSL 中不要再安装一套 Linux 图形版 VS Code。Windows 负责显示 VS Code 窗口，WSL 插件会自动在 Ubuntu 中安装 VS Code Server，并让 Linux 侧插件、解释器和编译器在那里运行。

选择路线时看“代码最终在哪个系统运行”：Windows 本地程序走 Windows 路线，Linux 或 ROS 工程放在 WSL 中时走 Windows + WSL 路线，电脑直接安装 Ubuntu 时走原生 Ubuntu 路线。

## 第 2 步 A：在 Windows 中安装 VS Code

Windows 本地用户和 Windows + WSL 用户都执行这一组步骤。

1. 打开 [VS Code 官方下载页](https://code.visualstudio.com/download)，下载 Windows 的 `User Installer`。
2. 运行 `VSCodeUserSetup-<版本>.exe`，按安装向导完成安装。官方推荐多数个人用户使用 User Setup，它无需管理员权限并支持平滑更新。
3. 从 Windows 开始菜单打开 VS Code，点击顶部菜单“帮助（Help）→ 关于（About）”。弹窗能显示版本号、提交标识和处理器架构，说明图形程序安装成功。

安装向导中的 `Add to PATH` 仍建议勾选，它让 PowerShell 和 WSL 能找到 `code` 命令；初次验证不要求先打开终端。

Windows 本地开发用户安装插件后可以直接使用当前窗口。使用 WSL 时，接着完成 [番外：使用 VS Code 连接 WSL](../../../软件/Linux基础/02.5_VSCode连接WSL使用.md)：WSL 插件装在 Windows 本地，第一次连接时 VS Code Server 自动装入 Ubuntu。

## 第 2 步 B：在原生 Ubuntu 桌面安装 VS Code

原生 Ubuntu 桌面用户执行这一组步骤，WSL 用户跳过。

1. 先确认处理器架构：

```bash
dpkg --print-architecture
```

常见电脑输出 `amd64`，ARM 设备可能输出 `arm64`。在 [VS Code 官方下载页](https://code.visualstudio.com/download) 下载与架构一致的 Ubuntu `.deb`。

2. 浏览器下载完成后，在终端执行：

```bash
cd ~/Downloads

# 确认目录中只有一个准备安装的 VS Code deb。
ls code_*.deb

# 使用 APT 安装本地 deb，并自动处理依赖。
sudo apt install ./code_*.deb
```

官方 `.deb` 会询问是否加入微软的软件源和签名密钥；同意后，后续可以随 Ubuntu 软件包一起更新。

3. 验证安装：

```bash
code --version
command -v code
```

Ubuntu 也可执行 `sudo snap install --classic code` 使用官方 Snap 包。学习阶段选 `.deb` 或 Snap 其中一种，不要重复安装两份。

## 第 3 步：认识最常用的界面入口

![VS Code 中文主界面区域标注](images/01_vscode_main_interface_generic.svg)

上图使用不绑定具体项目的界面示意。初学时先记住：①活动栏负责切换工具，②资源管理器负责找文件，③编辑区负责写代码，④底部面板包含终端，⑤状态栏显示当前环境，⑥顶部用于识别和搜索工程，⑦三角形按钮用于运行。

其中，本篇最常用的图形入口如下：

| 界面位置 | 打开方法 | 用途 |
| --- | --- | --- |
| 文件资源管理器 | 点击左侧活动栏最上方的文件图标 | 查看工程目录和文件 |
| 扩展 | 点击左侧活动栏的四方块图标 | 安装、禁用和卸载插件 |
| 命令面板 | 点击顶部菜单“查看（View）→ 命令面板（Command Palette）” | 搜索 VS Code 和插件提供的命令 |
| 设置 | 点击左下角齿轮 →“设置（Settings）” | 修改编辑器和插件设置 |
| 集成终端 | 点击顶部菜单“终端（Terminal）→ 新建终端（New Terminal）” | 在当前工程环境中执行命令 |

打开工程时优先选择“File → Open Folder”，让 VS Code 把项目根目录作为工作区。项目根目录 = 当前要构建和运行的工程入口所在目录，它不一定是 Git 仓库最外层；只打开单个源码文件或包含多个项目的共同父目录时，部分构建配置和插件功能无法确定当前工程。

熟悉界面后可以再学习快捷键；本篇所有基础操作都能通过可见图标或菜单完成。

## 第 4 步：安装简体中文界面

1. 点击 VS Code 左侧活动栏的四方块图标，打开“扩展（Extensions）”页面。
2. 搜索 `chinese`。
3. 确认名称为 `Chinese (Simplified) Language Pack for Visual Studio Code`、发布者为 Microsoft，再点击 `Install`。
4. 点击右下角通知中的“Change Language and Restart”或“更改语言并重启”，选择 `zh-cn` 后让 VS Code 重启。

![VS Code 官方简体中文语言包重启提示](images/01_official_chinese_language_pack.png)

语言包只改变菜单、按钮和提示文字，不会增加 Python 或 C++ 编程能力。

## 第 5 步：按扩展标识安装常用插件

扩展标识 = `发布者.扩展名` 形式的唯一名称。只搜“Python”或“C++”会出现很多同名结果，初学阶段使用 `@id:` 精确搜索。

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

下面按插件分别说明用途。初学阶段只安装当前确实需要的插件，不要求一次全部安装。

### 5.1 Python：提供 Python 编辑和运行入口

`Python` 插件负责语法高亮、代码补全、运行按钮、调试入口和解释器选择。它不会安装 Python 解释器；真正运行代码的 Python 环境将在后续环境配置课中安装。

![VS Code 官方扩展页中的 Python 插件](images/01_official_extensions_python.png)

上图左侧活动栏中被选中的四方块就是扩展入口。搜索结果中会出现多个名称相近的插件，应认准名称 `Python`、发布者 Microsoft 和标识 `ms-python.python`。

### 5.2 C/C++：提供补全、跳转和调试入口

`C/C++` 插件让 VS Code 能识别 C 和 C++ 源码，并提供代码补全、定义跳转和调试界面。它不会安装 `g++`、Clang、MSVC 或 GDB。

![VS Code 官方扩展页中的 C/C++ 插件](images/02_official_cpp_extension.png)

C/C++ 插件同样以 Microsoft 和 `ms-vscode.cpptools` 为准。Windows 主线下一步通过 Visual Studio 安装 MSVC 与调试工具；使用 WSL 时，应在已经连接 WSL 的窗口中点击 `Install in WSL: Ubuntu`，Linux 环境再安装 G++ 与 GDB。

### 5.3 WSL：让 Windows 中的 VS Code 使用 Ubuntu 工具

只有采用“Windows + WSL”路线时才需要安装 `WSL` 扩展。扩展本身装在 Windows 本地，连接成功后由 Ubuntu 中的 VS Code Server 访问 Linux 文件、终端和编程工具。

![VS Code 官方 WSL 工作结构图](images/02.5_official_vscode_wsl_architecture.png)

图中左侧是 Windows 中的 VS Code 界面，右侧是 WSL 中的文件、终端、应用程序和调试器。具体连接操作见 [番外：使用 VS Code 连接 WSL](../../../软件/Linux基础/02.5_VSCode连接WSL使用.md)。

## 第 6 步：完成最少且可控的基础配置

用户设置 = 对当前 VS Code 用户打开的所有工程生效的设置。

工作区设置 = 保存在当前工程 `.vscode/settings.json` 中、只对该工程生效的设置；它可以覆盖用户设置。

点击左下角齿轮，再点击“设置（Settings）”打开图形设置页；先选择 `User` 标签，再配置：

| 搜索关键词 | 设置项 | 初学阶段建议 |
| --- | --- | --- |
| `Auto Save` | `Files: Auto Save` | 选择 `afterDelay`，减少忘记保存 |
| `Font Size` | `Editor: Font Size` | 按屏幕调整，例如 `14` |
| `Word Wrap` | `Editor: Word Wrap` | 阅读 Markdown 或长注释时设为 `on` |
| `Format On Save` | `Editor: Format On Save` | 暂时关闭，先为具体语言确定格式化工具 |

`Format On Save` 会在保存时改写文件。Python、C++、Markdown 使用的格式化工具不同，尚未确定项目规则时不要全局打开。

需要查看实际配置文件时，点击图形设置页右上角的“打开设置 JSON（Open Settings JSON）”按钮。对应的最小示例如下：

```json
{
  "files.autoSave": "afterDelay",
  "editor.fontSize": 14,
  "editor.wordWrap": "on",
  "editor.formatOnSave": false
}
```

JSON 每一项之间必须有英文逗号。图形设置页和 `settings.json` 修改的是同一组配置，初学阶段优先使用图形设置页。

## WSL 中的插件应该装在哪里

| 内容 | 推荐位置 | 原因 |
| --- | --- | --- |
| 中文语言包、主题和窗口外观扩展 | Local（Windows） | 它们负责本地 VS Code 界面 |
| WSL 扩展本身 | Local（Windows） | 它负责建立 Windows 与 Ubuntu 的连接 |
| Python、C/C++、CMake Tools、ROS 等开发插件 | WSL: Ubuntu | 它们需要读取 Linux 文件、解释器、编译器和头文件 |
| Python、GCC、GDB、ROS 2 | Ubuntu 系统 | 它们是真正运行、编译或调试程序的工具 |

左下角没有 `WSL: ...` 时，当前仍是 Windows 本地窗口；这时安装 Python 或 C/C++ 插件只会配置 Windows 侧。连接步骤见 [番外：使用 VS Code 连接 WSL](../../../软件/Linux基础/02.5_VSCode连接WSL使用.md)。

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

## 使用 Profile 分开不同开发场景

VS Code Profile（配置文件）= 一套可以单独切换的扩展、用户设置和界面布局组合。Profile 决定当前窗口加载哪套编辑器功能；工程中的 `.vscode/settings.json` 只保存该工程自己的设置。

只有在不同场景的扩展较多、容易相互干扰时，才需要建立多个 Profile。例如，可以把 Python、普通 C/C++ 和 ROS 2 分成不同 Profile；只学习一种语言时，继续使用默认 Profile 即可。

创建时点击左下角齿轮 →“配置文件（Profiles）”→“新建配置文件（New Profile）”。选择空配置后，只安装当前场景需要的扩展，再通过同一入口切换 Profile。Profile 不会安装解释器、编译器、ROS 2 或设备工具链，也不会自动识别应该打开哪个工程目录。

本知识库提供的模板及完整导入步骤见 [导入 VS Code 插件配置模板](./03_VSCode插件配置模板导入.md)。模板只是快速建立扩展组合的入口，不是后续课程的必需条件。

## 常见问题

| 现象 | 先检查什么 |
| --- | --- |
| PowerShell 提示 `code` 不是命令 | 完全重开终端，再执行 `code --version`；确认安装的是 Windows Installer 版本 |
| WSL 中 `code .` 无法连接 | Windows 是否安装 WSL 插件，Ubuntu 是否联网，左下角是否显示 WSL |
| 搜索 Python 出现很多同名插件 | 使用 `@id:ms-python.python`，核对发布者 Microsoft |
| 插件已安装但 Python 仍不能运行 | Python 解释器没有安装或没有被选中，先读下一篇分清插件与环境，再按路线进入 Python 环境配置 |
| 安装插件后工程变慢或报错 | 先对当前工作区禁用该插件，确认是否为插件冲突，再决定卸载 |
| C/C++ 的运行按钮突然消失 | 查看当前 Profile、C/C++ 扩展、文件后缀和当前文件的语言模式 |

## 关键要点

Windows + WSL 只在 Windows 安装 VS Code 图形程序，再把开发扩展和语言工具放到 WSL 环境。初学者先通过活动栏、菜单、设置页和状态栏完成操作，再按需要学习快捷键；安装扩展时用扩展标识核对唯一身份。Profile 是扩展较多时使用的分组工具，不是运行代码的前置条件。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| VS Code 官方 Windows 安装文档 | https://code.visualstudio.com/docs/setup/windows | 2026-07-28 | 核对 User Setup、安装位置、PATH 和更新方式 |
| VS Code 官方 Linux 安装文档 | https://code.visualstudio.com/docs/setup/linux | 2026-07-16 | 核对 Ubuntu `.deb`、官方软件源与 Snap 安装方式 |
| VS Code 官方显示语言文档 | https://code.visualstudio.com/docs/configure/locales | 2026-07-16 | 核对简体中文语言包、`Configure Display Language` 和 `zh-cn`；正文提示图来自该页 |
| VS Code 官方扩展市场文档 | https://code.visualstudio.com/docs/configure/extensions/extension-marketplace | 2026-07-16 | 核对扩展搜索、安装、标识、禁用和卸载；正文 Python 扩展图来自该页 |
| VS Code 官方 Profiles 文档 | https://code.visualstudio.com/docs/configure/profiles | 2026-07-28 | 核对空 Profile、扩展隔离、当前 Profile、工作区关联和切换入口 |
| VS Code 官方设置文档 | https://code.visualstudio.com/docs/configure/settings | 2026-07-16 | 核对用户设置、工作区设置、图形设置页和 `settings.json` |
| VS Code 官方 C++ Linux 教程 | https://code.visualstudio.com/docs/cpp/config-linux | 2026-07-16 | 核对 C/C++ 插件、GCC 与 GDB 分工；正文 C/C++ 扩展图来自该页 |
| VS Code 官方 WSL 入门教程 | https://code.visualstudio.com/docs/remote/wsl-tutorial | 2026-07-16 | 核对 Windows—WSL 分工、Server 和扩展安装位置；正文 WSL 结构图来自该页 |

## 下一篇

继续读 [VS Code 插件与编程环境的区别](./02_VSCode插件与编程环境的区别.md)，先理解插件与真实工具的分工，再进入 [编程基础的环境配置](../../../软件/编程基础/环境配置/README.md)；两篇 Linux 环境笔记只在 FishROS 安装后检查出缺项时选修。
