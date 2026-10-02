# VS Code 安装、基础配置与常用插件

> 状态：草稿
> 顺序编号：01
> 上一篇：[为什么要学习多种编程语言](../../../软件/编程基础/01_为什么要学习多种编程语言.md)
> 下一篇：[VS Code 插件与编程环境的区别](./02_VSCode插件与编程环境的区别.md)
> 更新时间：2026-10-02
> 适用范围：Windows 本地开发、Windows 配合 WSL 2 使用，或原生 Ubuntu 桌面；面向第一次配置代码编辑器的读者。

上一篇里，我们看到同一套机器人软件可能使用多种语言。现在要开始写代码，先解决一个实际问题：文件放在哪里编辑，扩展从哪里安装，使用 Windows 或 WSL 时又该打开哪一种窗口？

VS Code 把文件列表、编辑区、终端和调试入口放在同一个窗口里。它是一款代码编辑器；安装到编辑器里的扩展，也叫插件，能够增加语言提示和操作入口。真正执行 Python 或编译 C++ 的工具，仍要在后面的语言环境课中安装。

本篇先带你安装编辑器、找到常用按钮，只启用当前任务需要的扩展。完成后，你应能打开一个练习文件夹、核对已安装扩展，并说清当前窗口使用 Windows 还是 Ubuntu 中的工具。

## 开始前需要会什么

先读 [为什么要学习多种编程语言](../../../软件/编程基础/01_为什么要学习多种编程语言.md)。默认从 Windows 本地学习开始，不需要先装 Linux。只有已经选择 WSL 路线时，才先完成 [安装 Linux](../../../软件/Linux基础/02_安装Linux.md)，再跟随本篇准备 Windows 版 VS Code 与 WSL 扩展。

下面沿着“准备一个练习文件夹”的任务往前走。先选择安装位置，再找到文件、扩展和设置入口；原生 Ubuntu 用户走对应安装分支，其余界面操作基本相同。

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

1. 打开 [VS Code 官方下载页](https://code.visualstudio.com/download)，找到 Windows 区域，按电脑的处理器架构选择 `User Installer`。一般 Intel/AMD 电脑选 x64，Windows ARM 设备选 Arm64；不确定时在“开始 → 设置 → 系统 → 关于”中查看系统类型。
2. 运行 `VSCodeUserSetup-<版本>.exe`，按安装向导完成安装。官方推荐多数个人用户使用 User Setup，它无需管理员权限并支持平滑更新。
3. 从 Windows 开始菜单打开 VS Code，点击顶部菜单“帮助（Help）→ 关于（About）”。弹窗能显示版本号、提交标识和处理器架构，说明图形程序安装成功。

安装向导中的 `Add to PATH` 仍建议勾选，它让 PowerShell 和 WSL 能找到 `code` 命令；初次验证不要求先打开终端。

Windows 本地开发用户安装插件后可以直接使用当前窗口。使用 WSL 时，接着完成 [番外：使用 VS Code 连接 WSL](../../../软件/Linux基础/02.5_VSCode连接WSL使用.md)：WSL 插件装在 Windows 本地，第一次连接时 VS Code Server 自动装入 Ubuntu。

## 第 2 步 B：在原生 Ubuntu 桌面安装 VS Code

原生 Ubuntu 桌面用户执行这一组步骤，WSL 用户跳过。

先点击 Ubuntu 桌面的应用菜单，搜索并打开“终端（Terminal）”，输入下面的命令后按回车。它会告诉我们应该下载哪种架构的安装包：

```bash
dpkg --print-architecture
```

常见电脑的预期结果是 `amd64`，ARM 设备可能是 `arm64`。在 [VS Code 官方下载页](https://code.visualstudio.com/download) 选择匹配架构的 `.deb`，等待浏览器下载完成。`.deb` 是 Debian/Ubuntu 使用的一种软件安装包。

如果桌面提供“软件安装”这类本地包安装器，可以在文件管理器的下载目录右键点击该 `.deb` →“打开方式”→ 选择软件安装器 → 点击“安装”，按提示输入账号密码。不同桌面和 Ubuntu 版本提供的入口不同；没有这个入口，或双击只打开归档管理器时，使用下面的终端方式。

### 可选补充：通过 APT 安装下载的包

回到刚才的 Ubuntu 终端，逐条执行：

```bash
cd ~/Downloads
ls code_*.deb
```

`cd` 把终端切换到下载目录，`ls` 列出名称匹配的文件。下载目录被改名或改位置时，应把第一行替换为自己的实际目录。如果第二行只显示一个准备安装的 VS Code 包，再执行：

```bash
sudo apt install ./code_*.deb
```

`sudo` 表示用管理员权限执行安装，输入密码时终端通常不显示字符，输完后按回车。`./` 表示当前目录；`*` 会匹配文件名中的版本部分。若目录里有多个匹配包，先确定要用的文件，把上面的 `code_*.deb` 换成那个完整文件名，不要一起安装多个版本。

官方 `.deb` 会询问是否加入微软的软件源和签名密钥；同意后，后续可以随 Ubuntu 软件包一起更新。安装结束后，从应用菜单搜索并打开 VS Code，再点“帮助（Help）→ 关于（About）”查看版本。

需要确认终端是否也能找到它时，输入：

```bash
code --version
command -v code
```

前者预期显示版本等信息，后者预期显示可执行入口的路径。Ubuntu 也可使用官方 Snap 包，命令是 `sudo snap install --classic code`；学习阶段选 `.deb` 或 Snap 一种即可。

## 第 3 步：认识最常用的界面入口

先看真实窗口，找到左侧竖排图标，以及紧邻它的文件列表。下面是 VS Code 官方截图：

![VS Code 官方真实窗口中的活动栏和资源管理器](images/01_official_primary_side_bar.png)

最左侧被选中的双页纸图标是资源管理器入口，红框中的 `EXPLORER` 区域显示当前文件夹和文件。顶部是窗口标题区，底部是状态栏。图中的 `VSCODE101` 和文件属于官方示例，你无需创建相同项目；还没有打开文件时，中间显示 VS Code 标志也正常。

再把这些可见位置与下面的区域示意对照：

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

![VS Code 官方简体中文语言包重启提示](images/01_official_chinese_language_pack.png)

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

下面按插件分别说明用途。初学阶段只安装当前确实需要的插件，不要求一次全部安装。

### 5.1 Python：提供 Python 编辑和运行入口

`Python` 插件负责语法高亮、代码补全、运行按钮、调试入口和解释器选择。它不会安装 Python 解释器；真正运行代码的 Python 环境将在后续环境配置课中安装。

![VS Code 官方扩展页中的 Python 插件](images/01_official_extensions_python.png)

上图左侧活动栏中被选中的四方块就是扩展入口。搜索结果中会出现多个名称相近的插件，应认准名称 `Python`、发布者 Microsoft 和标识 `ms-python.python`。

代码补全具体会出现在什么地方？看下面官方截图中正在输入的 `pr`：

![VS Code Python 插件在输入处给出 print 补全建议](images/01_official_python_completion.png)

候选列表紧跟在输入处，第一项是 `print`。这是插件提供的编辑提示，画面上没有显示程序运行结果，因此不能凭补全出现就判断 Python 已经能运行。图中的代码和 `.venv` 文件夹来自官方示例，本篇只辨认补全界面；后续基础课使用本机解释器，无需照图建立虚拟环境。

### 5.2 C/C++：提供补全、跳转和调试入口

`C/C++` 插件让 VS Code 能识别 C 和 C++ 源码，并提供代码补全、定义跳转和调试界面。它不会安装 `g++`、Clang、MSVC 或 GDB。

![VS Code 官方扩展页中的 C/C++ 插件](images/02_official_cpp_extension.png)

C/C++ 插件同样以 Microsoft 和 `ms-vscode.cpptools` 为准。Windows 主线下一步通过 Visual Studio 安装 MSVC 与调试工具；使用 WSL 时，应在已经连接 WSL 的窗口中点击 `Install in WSL: Ubuntu`，Linux 环境再安装 G++ 与 GDB。

### 5.3 WSL：让 Windows 中的 VS Code 使用 Ubuntu 工具

只有采用“Windows + WSL”路线时才需要安装 `WSL` 扩展。扩展本身装在 Windows 本地，连接成功后由 Ubuntu 中的 VS Code Server 访问 Linux 文件、终端和编程工具。

![VS Code 官方 WSL 工作结构图](images/02.5_official_vscode_wsl_architecture.png)

图中左侧是 Windows 中的 VS Code 界面，右侧是 WSL 中的文件、终端、应用程序和调试器。具体连接操作见 [番外：使用 VS Code 连接 WSL](../../../软件/Linux基础/02.5_VSCode连接WSL使用.md)。

## 第 6 步：完成最少且可控的基础配置

如果每次打开文件夹都要重新调整字号，就很麻烦。你可以把通用偏好写在**用户设置**里，通常会用于当前 Profile 打开的各个工程；后面切换 Profile 时，它可以有另一套用户设置。

如果只想让某一个工程使用特殊设置，就放在**工作区设置**里。单文件夹工作区通常把它保存在 `.vscode/settings.json` 中，同一项工作区设置通常会覆盖用户设置。本篇先使用默认 Profile 的用户设置，不急着编辑工程配置文件。

点击左下角齿轮，再点击“设置（Settings）”打开图形设置页；先选择 `User` 标签，再配置：

![VS Code 官方设置页中的 User 标签与自动保存选项](images/01_official_settings_user_tab.png)

红框中的 `User` 表示正在修改用户设置，旁边的 `Workspace` 是工作区设置。下方 `Files: Auto Save` 的下拉框显示 `afterDelay`，表示修改后等待一小段时间自动保存。先认准作用范围，再改选项。

搜索时不要只看第一个结果；同一个关键词可能对应多个不同设置：

![VS Code 官方设置页中搜索 wordwrap 的多个结果](images/01_official_settings_search.png)

图中 `Diff Editor: Word Wrap` 面向文件差异比较，正文表格要找的是 `Editor: Word Wrap`。后者在截图中还是 `off`，本课需要时把它改为 `on`；图片展示入口和辨认方法，并不是已经完成的推荐配置。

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

这个例子用名称和值记录四项设置，例如 `"editor.fontSize": 14` 表示把字号设为 `14`，相邻项目用英文逗号分隔。VS Code 的设置文件还允许注释等写法，但本篇无需手写它：图形设置页已经会把对应结果记录到设置文件里。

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

如果以后学习 Python、C++ 和 ROS 2 时，发现扩展越来越多、很难判断当前启用了哪些功能，可以把每个场景的扩展、用户设置和界面布局分别存成一套配置。这种可以命名、切换的组合叫 **Profile（配置文件）**。

Profile 管理当前窗口的编辑器配置；工程中的 `.vscode/settings.json` 则负责那个工程的工作区设置。两者范围不同。

只有在不同场景的扩展较多、容易相互干扰时，才需要建立多个 Profile。例如，可以把 Python、普通 C/C++ 和 ROS 2 分成不同 Profile；只学习一种语言时，继续使用默认 Profile 即可。

创建时点击“文件（File）→ 首选项（Preferences）→ 配置文件（Profiles）”，进入 Profiles 编辑器，再点击“新建配置文件（New Profile）”。选择空配置后，只安装当前场景需要的扩展；切换时在 Profiles 编辑器找到目标名称，点击“在当前窗口中使用此配置文件（Use this Profile for Current Window）”。左下角齿轮中的“配置文件”也能打开这个编辑器。Profile 不会安装解释器、编译器、ROS 2 或设备工具链，也不会自动识别应该打开哪个工程目录。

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

## 小练习：字号改动属于哪个范围

保持 `code_practice` 文件夹打开，沿用同一个 Profile。这次只改编辑器字号，不安装或运行语言环境。

1. 点击左下角齿轮 → 设置，记下 `User` 中 `Editor: Font Size` 的原值，暂时改成一个不同且看得清的值。观察编辑区，再通过“文件 → 新建窗口”打开同一 Profile 的空窗口：两边字号应怎样变化？
2. 如果只想让 `code_practice` 使用不同字号，应选 `User` 还是 `Workspace`？完成观察后，把改过的值恢复；若增加了工作区覆盖项，也将它清除。

### 参考结果与解释

1. 没有其他覆盖设置时，两边都使用修改后的字号，因为改的是当前 Profile 的用户设置。若不一致，先核对 Profile 和工作区是否覆盖字号，不必重装编辑器。
2. 选该文件夹的 `Workspace`。它限定工程范围，而不是让所有窗口都采用这项偏好。能解释作用范围，比只看到字号变大更能说明设置改对了。

本篇的终点仍是能打开练习文件夹、找到插件、确认窗口与设置范围；运行按钮不能证明解释器或编译器已经准备好。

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

继续读 [VS Code 插件与编程环境的区别](./02_VSCode插件与编程环境的区别.md)，先理解插件与真实工具的分工，再进入 [编程基础的环境配置](../../../软件/编程基础/环境配置/README.md)；两篇 Linux 环境笔记只在 FishROS 安装后检查出缺项时选修。
