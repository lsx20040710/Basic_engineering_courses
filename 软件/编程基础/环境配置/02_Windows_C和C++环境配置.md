# Windows C 和 C++ 环境配置

> 状态：草稿  
> 顺序编号：02  
> 上一篇：[导入 VS Code 插件配置模板](../../../工具分享/开发工具/VSCode/03_VSCode插件配置模板导入.md)  
> 下一篇：[C 和 C++ 零基础学习路线](../C_C++/01_C和C++零基础学习路线.md)  
> 更新时间：2026-07-28  
> 适用范围：在 64 位 Windows 本机使用 VS Code 学习 C 和 C++；统一使用 Visual Studio 提供的 MSVC 工具链。

## 学习目标

完成本篇后，应能通过一个 Visual Studio 安装器获得 MSVC、Windows SDK、CMake 和 Ninja，验证 `cl.exe`，并在 VS Code 中编译、运行和调试单个 `.c` 或 `.cpp` 文件。进入多文件阶段后，同一套工具可以继续供 CMake Tools 调用，不需要为了 CMake 改装 GCC。

## 前置知识

先完成 [VS Code 安装、基础配置与常用插件](../../../工具分享/开发工具/VSCode/01_VSCode安装配置与常用插件.md) 和 [VS Code 插件与编程环境的区别](../../../工具分享/开发工具/VSCode/02_VSCode插件与编程环境的区别.md)。Profile 模板只用于按场景整理扩展，不是安装 C/C++ 工具链的前置条件。

## Windows 主线为什么改用 Visual Studio

Windows 新手只完成一次图形化安装，不再单独安装 MSYS2、GCC、G++、GDB、CMake 和 Ninja，也不需要手工修改多套工具的 PATH。VS Code 仍负责编辑和显示运行、调试入口，真正的编译器来自 Visual Studio。

```text
单文件：源码 → VS Code C/C++ 扩展 → MSVC cl.exe → .exe

多文件：源码 + CMakeLists.txt → CMake Tools → CMake
       → Ninja 或 MSBuild → MSVC cl.exe → .exe
```

![Windows 中 VS Code、CMake、Ninja 和 MSVC 的分工](./images/02_windows_cpp_cmake_toolchain.svg)

Linux、WSL 和 ROS 2 仍然使用 Linux 自己的 GCC/G++、GDB、CMake 和 Ninja。Windows 的 MSVC 不能直接替代 Linux 工具链。

## 开始安装前先认识 5 个名称

Visual Studio = 微软在 Windows 上提供的完整开发环境。本课程不要求改用它写代码，只使用它的安装器一次装齐 C/C++ 工具链。

MSVC = Microsoft C/C++ 编译工具链。`cl.exe` 负责编译 C/C++，`link.exe` 负责链接，Windows SDK 提供 Windows 程序需要的头文件和库。

这些组件会随 Visual Studio 的“使用 C++ 的桌面开发”工作负载一起安装。本课程不要求分别下载、拼接或手工配置编译器和链接器。

Developer Command Prompt = Visual Studio 提供的专用终端。它会自动设置 `PATH`、`INCLUDE`、`LIB` 等环境变量，让 `cl.exe` 能找到编译器、标准头文件和库。

CMake = 读取 `CMakeLists.txt` 并生成构建规则的工具。Ninja 或 MSBuild = 执行这些构建规则并调用 `cl.exe` 的构建工具。

## 第 1 步：安装 Visual Studio Community

1. 打开 [Visual Studio 官方下载页](https://visualstudio.microsoft.com/downloads/)，找到 `Visual Studio Community` 并下载安装器。
2. 双击下载的 `vs_community.exe`；安装器准备完成后进入“工作负载（Workloads）”页面。
3. 在“桌面和移动设备”区域勾选“使用 C++ 的桌面开发（Desktop development with C++）”。
4. 查看右侧“安装详细信息”，确认保留以下组件：
   - 当前版本的 MSVC C++ x64/x86 生成工具；
   - Windows 10 SDK 或 Windows 11 SDK；
   - C++ CMake tools for Windows；
   - MSBuild。
5. 点击“安装”。需要重启 Windows 时，先保存其他工作再按安装器提示重启。

![Visual Studio Installer 中勾选 Desktop development with C++ 工作负载](./images/02_official_visual_studio_cpp_workload.png)

官方图使用英文界面，中文界面中的对应名称是“使用 C++ 的桌面开发”。版本号会随 Visual Studio 更新变化，教程只要求选择当前版本的 MSVC 和 Windows SDK，不要求读者寻找某个固定的小版本；右侧“安装详细信息”中按上面的组件全称逐项核对即可。

已经安装 Visual Studio 时，从 Windows 开始菜单打开“Visual Studio Installer”，在当前版本右侧点击“修改（Modify）”，确认上述工作负载与组件已勾选即可，不需要卸载重装。

## 第 2 步：准备 VS Code 的 C/C++ 扩展

1. 打开 VS Code，点击左侧活动栏四方块“扩展（Extensions）”图标。
2. 搜索 `@id:ms-vscode.cpptools`，核对发布者为 Microsoft，再安装 C/C++ 扩展。
3. 搜索 `@id:ms-vscode.cmake-tools`，核对发布者为 Microsoft，再安装 CMake Tools。
4. 已经使用多个 Profile 时，先确认当前窗口位于用于普通 C/C++ 学习的 Profile；只使用默认 Profile 时无需额外创建。

![VS Code 官方 C/C++ 扩展安装界面](./images/02_vscode_official_cpp_extension.png)

C/C++ 扩展负责代码提示、单文件运行入口和调试界面；CMake Tools 负责后续 CMake 工程的 Configure、Build 和 Launch。扩展只提供编辑器入口，真正的编译器和构建工具仍由 Visual Studio 安装。

## 第 3 步：在开发者命令提示符中验证工具

1. 点击 Windows 开始菜单，在搜索框输入 `Developer Command Prompt`。
2. 打开名称以“Developer Command Prompt for VS”开头、并与已安装 Visual Studio 版本对应的结果。
3. 依次执行：

```bat
cl
where cl
cmake --version
ninja --version
where cmake
where ninja
```

达标结果：

- `cl` 显示 Microsoft C/C++ 编译器版本和用法，不出现“不是内部或外部命令”；
- `where cl` 指向 Visual Studio 安装目录中的 `VC\Tools\MSVC\...\cl.exe`；
- CMake 和 Ninja 都能显示版本；
- CMake 或 Ninja 的路径可以位于 Visual Studio 的 `CommonExtensions\Microsoft\CMake` 目录。

`where cmake` 或 `where ninja` 显示多行，说明电脑以前还安装过其他副本，不代表失败；命令默认使用第一行路径。已经存在且能正常工作的副本不必立刻卸载，后续只要确认 VS Code 和终端使用的是同一套版本即可。

![在 Developer Command Prompt 中执行 cl 的官方示例](./images/02_official_msvc_cl_verified.png)

官方图中的 Visual Studio 年份和编译器版本较早，只用于说明 `cl` 成功时会显示编译器信息与用法；本机应以实际安装版本以及上面的 CMake、Ninja 检查为准。

这里不要求把 `cl.exe` 手工加入 Windows PATH。MSVC 还依赖 `INCLUDE` 和 `LIB`，只复制编译器路径会造成“能找到 cl，但找不到标准头文件或库”。版本和路径检查以终端实际输出为准，不需要另外保存截图。

若 `cl` 成功而 CMake 或 Ninja 找不到，打开 Visual Studio Installer →“修改”→“单个组件（Individual components）”，补选 `C++ CMake tools for Windows`。

## 第 4 步：从开发者命令提示符打开 VS Code

MSVC 的环境变量必须传给 VS Code。第一次学习时使用最稳定的方法：从 Developer Command Prompt 打开工程文件夹。

1. 在自己的 Windows 用户文件夹中创建 `Code\cpp_hello`，完整路径类似 `C:\Users\<Windows用户名>\Code\cpp_hello`。
2. 回到 Developer Command Prompt，执行：

```bat
cd /d "%USERPROFILE%\Code\cpp_hello"
code .
```

`cd /d` 会同时切换盘符和目录；`code .` 表示让 VS Code 打开当前文件夹。这个 VS Code 窗口会继承 Visual Studio 已准备好的 MSVC 环境。

3. 在 VS Code 顶部点击“终端（Terminal）→ 新建终端（New Terminal）”，再次执行 `cl`。仍能看到编译器版本，才说明 VS Code 已经继承环境。

以后做 Windows C/C++ 单文件练习时，先打开 Developer Command Prompt，再进入练习文件夹执行 `code .`。普通 PowerShell 中 `cl` 找不到是正常现象，不要为此把 Visual Studio 内部目录逐条加入 PATH。

## 第 5 步：验证 C 单文件编译

在 VS Code 左侧资源管理器新建 `hello.c`，输入：

```c
// 验证 Windows C 源码能够通过 MSVC 完成编译和运行。
#include <stdio.h>

int main(void) {
  printf("Hello, C on Windows\n");
  return 0;
}
```

在 VS Code 终端执行：

```powershell
cl /nologo /W4 /utf-8 /std:c17 .\hello.c /Fe:.\hello_c.exe
.\hello_c.exe
```

- `/W4` 打开较完整的编译警告；
- `/utf-8` 让 MSVC 按 UTF-8 读取源码并生成文字，后续中文注释和输出不会依赖本机代码页；
- `/std:c17` 要求使用 C17 语言标准；
- `/Fe:` 指定生成的可执行文件名；
- `cl.exe` 会同时调用链接器生成 `.exe`。

终端出现 `Hello, C on Windows`，说明 C 编译链路正常。目录中同时出现 `.obj` 等中间文件是正常现象。

自己修改：把输出改成 `My first C program`，保存后重新执行编译与运行命令。新文字出现才算完成。

## 第 6 步：验证 C++ 单文件编译

在同一文件夹中新建 `hello.cpp`，输入：

```cpp
// 验证 Windows C++ 源码能够通过 MSVC 完成编译、链接和运行。
#include <iostream>

int main() {
  std::cout << "Hello, C++ on Windows" << std::endl;
  return 0;
}
```

在 VS Code 终端执行：

```powershell
cl /nologo /EHsc /W4 /utf-8 /std:c++17 /Zi .\hello.cpp /Fe:.\hello_cpp.exe
.\hello_cpp.exe
```

- `/EHsc` 启用常用的 C++ 异常处理模型；
- `/std:c++17` 使用 C++17；
- `/Zi` 写入调试信息，供断点调试查看源码与变量。

终端出现 `Hello, C++ on Windows`，说明 C++ 编译和链接正常。

自己修改：再增加一行输出，保存后重新编译并运行。只修改源码而不重新执行编译时，旧的 `.exe` 不会自动变化。

## 第 7 步：用 VS Code 三角形运行当前 C/C++ 文件

先分清两条路线：

| 当前内容 | 使用的 VS Code 入口 | 是否需要 `CMakeLists.txt` |
| --- | --- | --- |
| 只有一个 `.c` 或 `.cpp` 练习文件 | C/C++ 扩展的右上角三角形 | 不需要 |
| 多个源码组成的 CMake 工程 | CMake Tools 的 Configure、Build、Launch | 需要 |

![VS Code 运行 C/C++ 的两条路线](./images/07_vscode_cpp_two_run_paths.svg)

### 7.1 先确认运行按钮的出现条件

1. 当前 VS Code 窗口由 Developer Command Prompt 中的 `code .` 打开。
2. 扩展页中 Microsoft C/C++ 扩展已启用；使用 Profile 时还要确认当前窗口位于预期 Profile。
3. `hello.cpp` 已保存并处于当前标签页。
4. 右下角语言模式显示 `C++`；若显示“纯文本（Plain Text）”，点击它并选择 `C++`。
5. VS Code 终端执行 `cl` 能显示编译器版本。

这些条件满足后，编辑器右上角应出现三角形运行按钮。点击按钮右侧的小箭头可以在“运行 C/C++ 文件”和“调试 C/C++ 文件”之间选择。

![VS Code 编辑器右上角的 C/C++ 运行按钮](./images/02_official_vscode_cpp_run_button.png)

### 7.2 第一次选择 MSVC 编译器

1. 保持 `hello.cpp` 为当前文件，点击编辑器右上角三角形。
2. 选择 `C/C++: cl.exe build and debug active file`。
3. 等待底部终端完成编译和运行；应显示 `Hello, C++ on Windows`。
4. VS Code 会在当前文件夹生成 `.vscode\tasks.json`，记录以后怎样调用 `cl.exe`。这是单文件任务配置，不是 CMake 工程。
5. 在左侧资源管理器展开 `.vscode`，打开 `tasks.json`；找到 `"args"` 列表，确认其中有 `"/utf-8"`。没有时把它作为单独一项加入列表并保存。

这里只补充源码编码参数，不填写 Visual Studio 内部路径，也不手工配置编译器或链接器。

![第一次运行时选择 cl.exe 编译任务](./images/02_official_vscode_msvc_picker.png)

`active file` = 当前编辑器正在显示并获得焦点的文件。运行 `.c` 和 `.cpp` 都选择 `cl.exe`；MSVC 会根据文件后缀判断按 C 还是 C++ 编译。

### 7.3 验证断点调试

1. 在 `std::cout` 所在行左侧单击，出现红色断点。
2. 点击三角形旁的下拉箭头，选择“调试 C/C++ 文件（Debug C/C++ File）”。
3. 若再次询问编译器，仍选择 `cl.exe`。
4. 程序应在断点处暂停，左侧“运行和调试”区域能看到局部变量和调用堆栈。

![程序停在断点时的 VS Code 调试界面](./images/02_official_vscode_cpp_breakpoint.png)

官方图中的示例源码和界面语言可能与本篇不同，判断重点是黄色暂停行、左侧变量区域和调用堆栈已经出现。

## 第 8 步：确认这套工具支持 CMake 多文件工程

可以。CMake 不绑定 GCC；它能生成 Ninja、MSBuild 或 Visual Studio 工程规则，再让这些构建工具调用 MSVC 的 `cl.exe`。Visual Studio 的 C++ 工作负载已经提供这条链需要的工具。

进入 [CMake 基础](../C_C++/03_CMake基础.md) 后，VS Code 中的操作主线是：

1. 用“文件 → 打开文件夹”打开根目录直接包含 `CMakeLists.txt` 的工程。
2. 打开左侧 CMake Tools 项目状态，选择名称含 `Visual Studio`、`MSVC` 和 `amd64` 的 Kit。
3. 依次点击 Configure → Build，在 `Launch` 节点选择要运行的 target，再点击 Launch。

终端中的等价主线是：

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
```

这两条命令在 Developer Command Prompt 环境中会让 Ninja 调用 MSVC。此处只确认工具链兼容，不要求现在编写多文件工程。

## 常见问题

| 现象 | 直接检查 | 正确状态 |
| --- | --- | --- |
| 普通 PowerShell 提示找不到 `cl` | 是否从 Developer Command Prompt 启动 VS Code | 在开发者终端执行 `code .` 后，VS Code 终端能运行 `cl` |
| `cl` 存在但提示找不到 `iostream`、`stdio.h` 或库 | VS Code 是否只配置了 `cl.exe` 路径，却没有继承 `INCLUDE`、`LIB` | 重新从 Developer Command Prompt 打开 VS Code |
| 编辑器右上角没有运行三角形 | C/C++ 扩展、当前 Profile、文件后缀和语言模式 | C/C++ 扩展已启用，当前文件为已保存的 `.c` 或 `.cpp` |
| 编译器列表中没有 `cl.exe` | VS Code 终端执行 `cl` | 能显示 MSVC 版本，再重新加载窗口 |
| CMake 或 Ninja 找不到 | Visual Studio Installer 的单个组件 | 已安装 `C++ CMake tools for Windows` |
| CMake Tools 提示找不到 `CMakeLists.txt` | 当前是否只是单文件练习 | 单文件路线不使用 CMake Tools |
| CMake Configure 后没有可执行 target | `CMakeLists.txt` 是否包含 `add_executable()` | 源码已写入某个 target 的规则中 |

## 最终验收

在 Developer Command Prompt 中进入练习目录并打开 VS Code：

```bat
cd /d "%USERPROFILE%\Code\cpp_hello"
code .
```

在 VS Code 终端完成：

```powershell
cl
cmake --version
ninja --version

cl /nologo /W4 /utf-8 /std:c17 .\hello.c /Fe:.\hello_c.exe
.\hello_c.exe

cl /nologo /EHsc /W4 /utf-8 /std:c++17 /Zi .\hello.cpp /Fe:.\hello_cpp.exe
.\hello_cpp.exe
```

MSVC、CMake 和 Ninja 检查成功，C 与 C++ 两个单文件都能编译运行，VS Code 能用 `cl.exe` 运行并停在断点，表示 Windows C/C++ 环境完成。这里没有 `CMakeLists.txt`，因此不需要执行 CMake 构建。

## 常见误区

误区：VS Code 在调用完整的 Visual Studio 界面编译代码。

判断：VS Code 调用的是 Visual Studio 安装的 MSVC、Windows SDK、调试器和构建工具，不需要启动 Visual Studio IDE。

误区：把 `cl.exe` 的目录加入 PATH 就完成了 MSVC 配置。

判断：MSVC 还需要标准头文件和库对应的 `INCLUDE`、`LIB` 等变量；使用 Developer Command Prompt 初始化最可靠。

误区：CMake 只能配合 GCC/G++。

判断：CMake 可以配合 MSVC、GCC 或 Clang。Windows 使用 MSVC，Linux 后续使用 GCC/G++，同一份 `CMakeLists.txt` 可以按平台生成不同构建规则。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| Visual Studio 官方下载页 | https://visualstudio.microsoft.com/downloads/ | 2026-07-17 | 下载当前稳定版 Visual Studio Community |
| Visual Studio 官方 C++ 安装教程 | https://learn.microsoft.com/en-us/cpp/build/vscpp-step-0-installation?view=msvc-170 | 2026-07-18 | 工作负载步骤图来源；核对“使用 C++ 的桌面开发”的安装入口 |
| Visual Studio Community 工作负载与组件 | https://learn.microsoft.com/en-us/visualstudio/install/workload-component-id-vs-community?view=visualstudio | 2026-07-28 | 核对“使用 C++ 的桌面开发”、MSVC、Windows SDK、MSBuild 和 CMake 组件 |
| VS Code 官方 MSVC 教程 | https://code.visualstudio.com/docs/cpp/config-msvc | 2026-07-28 | 核对 C/C++ 扩展、Developer Command Prompt、`cl.exe` 单文件运行与调试 |
| VS Code 官方教程源文件与原图 | https://github.com/microsoft/vscode-docs/blob/main/docs/cpp/config-msvc.md | 2026-07-17 | 获取运行按钮、`cl.exe` 选择和断点调试的官方原图 |
| CMake Tools 官方仓库 | https://github.com/microsoft/vscode-cmake-tools | 2026-07-17 | 核对 CMake Tools 可以使用 Visual Studio 随附的 CMake |
| CMake 官方生成器文档 | https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html | 2026-07-17 | 核对 Ninja、Makefiles 和 Visual Studio 等生成器 |

## 下一篇

继续读 [C 和 C++ 零基础学习路线](../C_C++/01_C和C++零基础学习路线.md)。12 节语法小课直接使用 `cl.exe` 编译单文件；理解源码、头文件和目标文件后，再进入 CMake 多文件工程。
