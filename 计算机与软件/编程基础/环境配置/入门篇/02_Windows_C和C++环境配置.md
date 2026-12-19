# Windows C 和 C++ 环境配置

> 状态：草稿
> 篇章级别：入门篇
> 顺序编号：02
> 上一篇：[VS Code 插件与编程环境的区别](../../../开发工具/VSCode/入门篇/02_VSCode插件与编程环境的区别.md)
> 下一篇：[C 和 C++ 零基础学习路线](../../C_C++/入门篇/01_C和C++零基础学习路线.md)
> 更新时间：2026-10-02
> 适用范围：在 64 位 Windows 本机使用 VS Code 学习 C 和 C++；统一使用 Visual Studio 提供的 MSVC 工具链。

前面的编辑器课已经能让你打开文件、安装扩展。现在准备运行一个 `hello.cpp`，却发现“有运行按钮”并不等于“能生成程序”：按钮还要找到真正的编译工具。

本篇会把这条过程接起来：用一个安装器准备工具，先编译并运行两个小程序，再让 VS Code 调用同一套工具、停在断点。先用现成的小程序验证环境，具体 C/C++ 语法随后在语言课中学习。

## 开始前需要会什么

先完成 [VS Code 安装、基础配置与常用插件](../../../开发工具/VSCode/入门篇/01_VSCode安装配置与常用插件.md) 和 [VS Code 插件与编程环境的区别](../../../开发工具/VSCode/入门篇/02_VSCode插件与编程环境的区别.md)，会打开文件夹、保存文件和找到终端。Profile 模板是整理扩展的选修操作，不是安装编译工具的前置条件；也不要求先学 Python 或 Conda。

这里使用普通 Intel、AMD 电脑上的 64 位 Windows。下载前核对当前 Visual Studio 支持的 Windows 版本；ARM 电脑还需核对架构支持，不照抄 x64/x86 组件选择。

## 要运行源码，还缺一套编译工具

我们在编辑器里保存的是人能读的源码。C/C++ 源码通常要先由编译器转换成目标文件，再由链接器把目标文件与需要的库组合成可执行程序。Windows 中，这个可执行文件通常以 `.exe` 结尾；编辑器里的文字不会因为保存了就自动变成它。

本课使用微软提供的 **MSVC 工具链**，也就是完成这些步骤的一组配套工具。`cl.exe` 是编译驱动程序，能编译源码并接着调用 `link.exe` 链接；配套的标准库和 Windows SDK 提供所需头文件、库等内容。

分别下载、查找和配置这些组件容易漏项，所以本篇通过 **Visual Studio** 的安装器一起获得它们。Visual Studio 是微软的完整开发环境，与 VS Code 是两个软件；装好以后仍然在 VS Code 写代码，不必打开 Visual Studio 的编辑界面才能编译。Linux、WSL 与 ROS 2 使用 Linux 自己的 GCC/G++ 工具，不能用这套 Windows MSVC 替代。

## 在安装器里选择真正需要的组件

1. 打开 [Visual Studio 官方下载页](https://visualstudio.microsoft.com/downloads/)，找到当前稳定版 **Visual Studio Community**，下载 Windows 安装器。
2. 在“下载”文件夹双击取得的安装器，名称可能是 `VisualStudioSetup.exe` 或 `vs_community.exe`，以官方实际下载文件为准。核对来源，按提示允许安装器运行、阅读条款并继续。
3. 安装器准备完成后，在“工作负载（Workloads）”页面勾选“使用 C++ 的桌面开发（Desktop development with C++）”。

一个工作负载就是面向某类开发任务的一组组件。看图中被勾选的卡片，确认是桌面 C++，不是旁边的其他应用开发选项。

![Visual Studio Installer 中勾选 Desktop development with C++ 工作负载](../images/02_official_visual_studio_cpp_workload.png)

英文图里的名称对应中文“使用 C++ 的桌面开发”。接着看右侧“安装详细信息（Installation details）”，保留以下内容：

| 组件 | 本篇用它做什么 |
| --- | --- |
| 当前版本的 MSVC C++ x64/x86 生成工具 | 用 `cl.exe` 编译 C 和 C++ |
| 当前支持的 Windows 10 SDK 或 Windows 11 SDK | 提供 Windows 开发所需的头文件与库 |
| `C++ CMake tools for Windows` | 提供后续工程用的 CMake 与 Ninja |
| MSBuild | 提供 Visual Studio 的构建工具 |

按名称与作用核对，不要求寻找截图中的固定小版本。若组件不在右侧显示，切到“单个组件（Individual components）”查看；勾选工作负载后，推荐组件也要确认没有被取消。

### 安装到哪里，先在这里决定

安装前点击顶部“安装位置（Installation locations）”。先读 [截图与安装目录说明](../../../README.md#使用截图和选择安装目录)：你可以按剩余空间和个人管理习惯，在安装器允许的位置选择 D 盘或其他目录，不必照抄网络截图的 C 盘路径。

![Visual Studio 官方安装位置页面](../images/02_official_visual_studio_install_locations.png)

图中是 Visual Studio Community 2026 的**修改**页面：左侧依次列出产品位置、下载缓存、共享组件与 SDK，右侧使用了 .NET 示例；这里借用安装位置入口，不改选 .NET 工作负载。路径为灰色也有意义——这些位置不是装好后随时都能修改。

首次安装时可选择允许更改的目录；已经装过的产品位置、缓存位置和共享组件路径可能不能更改。有些工具与 SDK 仍会装到系统盘，所以选择 D 盘后也要给 C 盘留空间。不要把安装后的程序目录直接搬走，也不要求为了配合本篇卸载一套已有可用环境。

核对工作负载、组件和空间后点击“安装（Install）”，等待完成。如果要求重启，先保存其他工作再按提示处理。

已经装过 Visual Studio 的读者，在 Windows“开始”搜索并打开 **Visual Studio Installer**，找到自己的版本，点击“修改（Modify）”，补齐上述组件即可。

## 先让专用终端找到工具

工具已经装在磁盘上，但普通终端未必知道它们在哪；编译器还要知道到哪里找头文件和库。安装器提供的 **Developer Command Prompt** 会一起设置这些位置，我们先从这个入口验证。

点击 Windows“开始”，搜索 `Developer Command Prompt`，打开与已安装 Visual Studio 版本对应的结果。

![Windows 开始菜单中的开发者命令提示符入口](../images/02_official_developer_prompt_entry.png)

官方旧图显示 VS 2017，只用于辨认入口名称；你应打开自己安装版本对应的入口。开发者命令提示符会自动配好头文件和库的位置，普通入口就足够完成本课练习，不需要手动把 `cl.exe` 加进全局 PATH。

在打开的命令提示符窗口中逐条输入：

```bat
cl
where.exe cl
```

`cl` 没有附带源码，所以预期显示编译器版本和用法，不会生成程序。`where.exe cl` 查找当前终端中的命令位置，你的路径应指向 Visual Studio 安装目录中的 `VC\Tools\MSVC\...`。

![在 Developer Command Prompt 中执行 cl 的官方示例](../images/02_official_msvc_cl_verified.png)

图中先输入 `cl`，下面显示 Microsoft 编译器信息和 `usage`，说明编译器已能启动（图中的 VS 2019、x86 和 C 盘路径是旧示例，不需要照抄）。如果专用终端里找不到 `cl`，先核对打开的入口版本，再回到 Visual Studio Installer 确认已勾选 MSVC 组件。

## 把已经可用的环境交给 VS Code

专用终端验证通过后，我们希望编辑器里的编译也使用这些设置。新启动的程序可以继承启动它的进程环境，因此从开发者命令提示符启动 VS Code。

1. 在文件资源管理器中，进入自己的用户文件夹，新建 `Code\cpp_hello`。也可把练习目录放在其他盘，但后面的命令要换成自己的实际目录。
2. 保存所有 VS Code 窗口中的文件，通过顶部“文件 → 退出”关闭已有 VS Code 窗口，再从开发者命令提示符启动。已有进程会影响后续窗口继承的环境，不能只新开一个窗口就认为已经换好。
3. 回到刚才验证通过的 Developer Command Prompt，执行：

```bat
cd /d "%USERPROFILE%\Code\cpp_hello"
code .
```

`%USERPROFILE%` 在这个命令提示符中表示你的 Windows 用户目录；`cd /d` 切换盘符和文件夹。若用 D 盘目录，把引号中的路径整体换成自己创建的目录，例如 `D:\Code\cpp_hello`。`code .` 要求 VS Code 打开当前文件夹。

若提示找不到 `code`，先核对前面的 VS Code 安装是否启用了 PATH 入口，再关闭、重开 Developer Command Prompt。这个失败还没有涉及 C/C++ 源码，不用修改程序。

### 给编辑器装上调用入口

在刚打开的 VS Code 中点击左侧四方块“扩展（Extensions）”图标，搜索 `@id:ms-vscode.cpptools`，核对发布者 Microsoft，安装或启用 **C/C++**。

![VS Code 官方 C/C++ 扩展安装界面](../images/02_vscode_official_cpp_extension.png)

图中红框里的 C/C++ 和 Microsoft 是识别重点。图里的搜索词较宽，本篇使用精确扩展 ID，避免选到名称相似的扩展。安装扩展提供编辑、运行和调试入口，编译器仍来自刚才的 Visual Studio 安装。

点击顶部“终端（Terminal）→ 新建终端（New Terminal）”。下面的编译示例按 VS Code 中的 PowerShell 写；如果当前终端不是 PowerShell，点击终端面板 `+` 旁的下拉箭头，选择 PowerShell 新建。执行：

```powershell
cl
where.exe cl
```

这里也应找到刚才那套工具。若开发者命令提示符能启动 `cl`，而这里找不到，先重新检查是否保存并关闭了旧 VS Code、是否确实从专用终端启动，再关闭旧集成终端并新建。普通 PowerShell 单独打开时没有这些设置，并不等于 MSVC 没装好。

## 保存一个 C 文件，把它变成程序

在 VS Code 左侧资源管理器点击“新建文件”，创建 `hello.c`，输入并保存：

```c
// 验证 Windows C 的编译和运行。
#include <stdio.h>

int main(void) {
  printf("Hello, C on Windows\n");
  return 0;
}
```

现在先把它当作环境测试文件：它的任务是输出一行文字，具体语法在语言课继续讲。确认终端位于 `cpp_hello` 文件夹，再输入第一条命令：

```powershell
cl /nologo /W4 /utf-8 /std:c17 .\hello.c /Fe:.\hello_c.exe
```

`.\hello.c` 是当前目录的源码，`/Fe:` 指定生成的程序名；前面以 `/` 开头的选项负责精简提示、开启警告、使用 UTF-8 编码和 C17 标准，现阶段直接照抄即可。

没有编译或链接错误时，再输入：

```powershell
.\hello_c.exe
```

**预期输出：**

```text
Hello, C on Windows
```

这两条命令完成不同动作：前一条让 `cl` 编译并调用链接器生成程序，后一条运行生成的程序。目录中出现 `.obj` 等中间文件是正常现象。若第一条失败，先处理它的错误，不直接运行可能遗留的旧 `.exe`。

## 同样的过程，再试一个 C++ 文件

在同一文件夹新建 `hello.cpp`，输入并保存：

```cpp
// 验证 Windows C++ 的编译、链接和运行。
#include <iostream>

int main() {
  std::cout << "Hello, C++ on Windows" << std::endl;
  return 0;
}
```

在刚才的 VS Code PowerShell 终端中，先编译，确认成功后再运行：

```powershell
cl /nologo /EHsc /W4 /utf-8 /std:c++17 /Zi .\hello.cpp /Fe:.\hello_cpp.exe
.\hello_cpp.exe
```

这次改用 C++17 标准并加上 `/Zi` 生成调试信息（供后面的断点操作使用），其余选项直接照抄即可。

**预期输出：**

```text
Hello, C++ on Windows
```

两份文件都调用 `cl.exe`，但它根据 `.c`、`.cpp` 后缀选择相应语言；C 和 C++ 仍是两种语言。以后修改源码，要保存并重新编译，原来的 `.exe` 不会因为文字改了就自动更新。

## 让运行按钮替我们重复编译

命令已经把过程走通，现在可以把它交给编辑器入口。保持 `hello.cpp` 为当前打开、已保存且有焦点的文件；右下角语言模式应为 C++。若显示“纯文本（Plain Text）”，点击它并选择 C++。

看编辑区右上角三角形旁的小箭头，点击并选择“运行 C/C++ 文件（Run C/C++ File）”。

![VS Code 编辑器右上角的 C/C++ 运行按钮](../images/02_official_vscode_cpp_run_button.png)

图里的源码比本例复杂，只看右上角 `Run C/C++ File` 与 `Debug C/C++ File` 两个选项，不需要复制图中的程序。若入口没有出现，先查 C/C++ 扩展是否启用、当前文件后缀与语言模式是否正确。

第一次运行可能要求选编译器。选择 `C/C++: cl.exe build and debug active file`：

![第一次运行时选择 cl.exe 编译任务](../images/02_official_vscode_msvc_picker.png)

图中框出的是 `cl.exe`，不是上面的 `clang-cl.exe` 或 `g++.exe`。`active file` 指当前获得焦点的文件，所以运行前切回 `hello.cpp`，不要让配置文件成为当前文件。

编译成功后应输出本例的问候语。VS Code 会在项目的 `.vscode` 文件夹自动生成 `tasks.json` 记录编译任务，并生成与源码同名的 `hello.exe`（与刚才手动生成的 `hello_cpp.exe` 是两个文件）。初学单文件阶段直接点击运行按钮即可，不需要手改 JSON 文件。

### 提示开发者环境缺失时，回到证据检查

如果点击后出现下面的提示，先读出它指出的条件：

![VS Code 官方的 MSVC 开发者环境错误提示](../images/02_official_msvc_environment_error.png)

图中说的是当前运行方式需要 Developer Command Prompt 准备的环境，不是说这份源码有语法错误。本篇通过专用终端准备开发者环境，因此先回到那里核对 `cl`，再保存并退出全部 VS Code 窗口、重新执行 `code .`，最后在新终端检查并运行同一个文件。

若能找到 `cl`，编译却说找不到 `stdio.h`、`iostream` 或某个库，还要区分完整环境设置与组件缺失：在专用终端编译同一文件。如果那里成功而 VS Code 失败，优先检查环境继承；两边都失败，再核对 MSVC、SDK 组件和完整错误，不把同一现象直接归结为唯一原因。

## 让程序停在输出之前

能输出后，我们再确认调试入口可用。在 `hello.cpp` 的 `std::cout` 行左侧、行号旁单击，放置一个红色断点。断点用于要求调试器在这个位置暂停。

点击三角形旁的下拉箭头，选择“调试 C/C++ 文件（Debug C/C++ File）”；若再次询问编译器，仍选 `cl.exe`。预期程序暂停在输出行附近，编辑区出现当前执行位置标记，左侧“运行和调试”显示变量与调用堆栈。

![程序停在断点时的 VS Code 调试界面](../images/02_official_vscode_cpp_breakpoint.png)

这张原有官方图使用另一份示例和 GDB 调试，这里只借用共通界面：左侧变量、黄色暂停行和调用堆栈。它不是本篇 Windows MSVC 的实测结果，也不要求安装 GDB。本例没有自行定义的局部变量，变量区不一定有图里的 `word`，能停在指定输出行才是当前检查重点。

点击上方调试工具栏的“继续（Continue）”三角形，应输出问候语并结束。若断点未命中，先核对当前文件、编译是否成功、生成的调试信息与实际运行程序是否对应，不只凭已经出现红点认定调试通过。

## 以后文件变多，这套工具还能用吗

可以。单文件练习只需要把当前源码交给 `cl.exe`；以后源码和依赖变多时，再接上刚才一并安装的 **CMake** 和构建工具（Ninja / MSBuild）来统一组织工程，同样调用这套 MSVC 编译器。

![Windows 中 VS Code、CMake、Ninja 和 MSVC 的分工](../images/02_windows_cpp_cmake_toolchain_生成示意.png)

AI 生成教学示意，非实拍。

![VS Code 运行 C/C++ 的两条路线](../images/07_vscode_cpp_two_run_paths_生成示意.png)

AI 生成教学示意，非实拍。

今天只走单文件路线；等多文件工程需要统一编译规则时，再进入 [CMake 基础](../../C_C++/进阶篇/03_CMake基础.md) 安装配套插件并学习 `CMakeLists.txt`。

## 小练习：源码改了，程序也改了吗

保留已经跑通的两个文件。第一题可以在 Windows 本机操作；没有相应环境时，也可按给定步骤推演。后两题只判断记录，不要求重装或制造故障。

1. 在 `hello.c` 中，把输出文字改成 `My first C program` 并保存，先只运行原来的 `hello_c.exe`，再用本篇的 C 命令重新编译、运行。两次应分别看到什么？随后在 `hello.cpp` 的原输出行下面，增加 `std::cout << "Build updated" << std::endl;`，保存后用本篇的 C++ 命令重新编译、运行，应该看到几行？
2. 给定记录：Developer Command Prompt 中 `cl` 能显示版本、编译原示例成功；从桌面图标打开的 VS Code 中 `cl` 无法识别。现有证据能否说明必须重装 MSVC？先改变哪一个条件，再看什么结果？
3. 只有 `hello.cpp` 一个单文件的练习目录里没有 `CMakeLists.txt`。为了运行今天的程序，需要先创建它吗？应该使用哪个入口？

### 参考结果与判断依据

1. 第一次仍是 `Hello, C on Windows`，因为运行的是上次生成的程序；重新编译成功后才输出 `My first C program`。C++ 重新编译后应有两行，先 `Hello, C++ on Windows`，再 `Build updated`。运行按钮有自己的生成文件和任务参数，不能拿另一个旧 `.exe` 判断它。练习后恢复 C 的原文字、删去新增 C++ 输出行，保存并重新编译，再用按钮重建，回到正文起点。
2. 不能。专用终端已经能完成同一源码的编译。先保存退出全部 VS Code 窗口，从开发者终端进入目录并执行 `code .`，新建终端核对 `cl` 与实际路径，再编译同一文件，检查环境是否传递。
3. 不需要。单文件练习直接使用 C/C++ 扩展的“运行 C/C++ 文件”，或本篇的 `cl` 编译命令即可；`CMakeLists.txt` 留到后续多文件工程课。

## 本篇做到哪一步就可以继续

专用终端与 VS Code 都能找到同一套 MSVC，C 和 C++ 两个文件都能编译并输出预期文字，按钮任务能运行当前文件，调试能在输出行暂停并继续，就可以进入语言课了。此时不要求建立 CMake 工程。

## 扩展资料

| 资料 | 获取位置与核对范围 |
| --- | --- |
| Visual Studio 官方下载 | https://visualstudio.microsoft.com/downloads/，原查询 2026-07-17；下载时按官网当前稳定版选择 |
| 微软 C++ 安装说明 | [网页](https://learn.microsoft.com/en-us/cpp/build/vscpp-step-0-installation?view=msvc-170)；[本次核对的固定源文](https://github.com/MicrosoftDocs/cpp-docs/blob/f2355df9f7136d8a2097193fc507882a7caeb5f5/docs/build/vscpp-step-0-installation.md)，2026-10-02 |
| Community 工作负载与组件 | [网页](https://learn.microsoft.com/en-us/visualstudio/install/workload-component-id-vs-community?view=visualstudio)；[2026 组件清单](https://github.com/MicrosoftDocs/visualstudio-docs/blob/653cd6e4ffe7e1ff69ba2c4eade3c29ed49a4336/docs/install/includes/vs-2026/workload-component-id-vs-community.md)，2026-10-02 |
| Visual Studio 安装位置及真实配图 | Microsoft；[来源页](https://github.com/MicrosoftDocs/visualstudio-docs/blob/653cd6e4ffe7e1ff69ba2c4eade3c29ed49a4336/docs/install/change-installation-locations.md)；[原图](https://github.com/MicrosoftDocs/visualstudio-docs/blob/653cd6e4ffe7e1ff69ba2c4eade3c29ed49a4336/docs/install/media/visualstudio/vs-installer-installation-locations-tab.png)，2026-10-02 获取，未改动；文档 [CC BY 4.0 许可](https://github.com/MicrosoftDocs/visualstudio-docs/blob/653cd6e4ffe7e1ff69ba2c4eade3c29ed49a4336/LICENSE) |
| MSVC 命令行与字符集 | [开发者终端源文](https://github.com/MicrosoftDocs/cpp-docs/blob/f2355df9f7136d8a2097193fc507882a7caeb5f5/docs/build/building-on-the-command-line.md)、[/utf-8 源文](https://github.com/MicrosoftDocs/cpp-docs/blob/f2355df9f7136d8a2097193fc507882a7caeb5f5/docs/build/reference/utf-8-set-source-and-executable-character-sets-to-utf-8.md)，2026-10-02 |
| VS Code 官方 MSVC 教程与配图 | [网页](https://code.visualstudio.com/docs/cpp/config-msvc)；保留 [原源文入口](https://github.com/microsoft/vscode-docs/blob/main/docs/cpp/config-msvc.md)，本次核对固定提交 `c642b585b02a55cbc28508a56c927d34262fded6`；新增原图 [开始菜单入口](https://github.com/microsoft/vscode-docs/blob/c642b585b02a55cbc28508a56c927d34262fded6/docs/cpp/images/msvc/developer-cmd-prompt-menu.png)、[开发者环境错误](https://github.com/microsoft/vscode-docs/blob/c642b585b02a55cbc28508a56c927d34262fded6/docs/cpp/images/playbutton/dev-command-prompt-error.png)，2026-10-02 获取，未改动，署名 Microsoft，文档 [CC BY 3.0 US 许可](https://github.com/microsoft/vscode-docs/blob/c642b585b02a55cbc28508a56c927d34262fded6/LICENSE.md) |
| VS Code 多实例环境继承 | [官方源文](https://github.com/microsoft/vscode-docs/blob/c642b585b02a55cbc28508a56c927d34262fded6/docs/terminal/advanced.md)，2026-10-02；核对关闭旧窗口的原因 |
| 后续 CMake 资料 | [CMake Tools 官方仓库](https://github.com/microsoft/vscode-cmake-tools)、[CMake 生成器文档](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html)，原查询 2026-07-17；用于后续工程课 |

## 下一篇

继续读 [C 和 C++ 零基础学习路线](../../C_C++/入门篇/01_C和C++零基础学习路线.md)，从第一份程序里的数据开始学。12 节语法小课直接用 `cl.exe` 编译单文件；理解源码、头文件和目标文件之后，再进入工程文件与 CMake。
