# CMake 基础

> 状态：草稿
> 篇章级别：进阶篇
> 顺序编号：03
> 上一篇：[声明、定义与头文件分工规则](./02.1_声明定义与头文件分工规则.md)
> 下一篇：[C 和 C++ 常用术语通俗解释](../参考资料/番外_C和C++常用术语通俗解释.md)
> 更新时间：2026-10-02
> 适用范围：已经会编译多文件程序，第一次使用 CMake 保存构建规则。

上一课的三文件已经能编译，但命令仍要手写 main.cpp 和 greeting.cpp。再增加一个源文件，就要记得补到命令里；把代码交给别人时，也要说明同一份清单。我们把这份规则保存到项目中的 CMakeLists.txt，再让工具按它生成程序。

读完后，你应能看懂最小规则文件，在 VS Code 中依次配置、构建、运行，并根据修改的是源码还是规则，判断下一步。

## 先确认多文件程序与工具都已就绪

先完成 [工程文件基础](./02_C和C++工程文件基础.md) 和 [声明、定义与头文件分工](./02.1_声明定义与头文件分工规则.md)。要会区分共享声明、函数体、编译和链接。

继续沿用 [Windows C/C++ 环境配置](../../环境配置/入门篇/02_Windows_C和C++环境配置.md)：Visual Studio 的“使用 C++ 的桌面开发”工作负载已经提供 MSVC、Windows SDK、CMake 和 Ninja，VS Code 已有 CMake Tools 扩展。本课不换编译器，仍用 C++17。若工具缺失，回到环境课核对安装组件。

## 先把同一组源码放进新文件夹

在 `C:\Users\<Windows用户名>\Code` 下新建 `hello_cmake`，这里的 `<Windows用户名>` 要替换为自己的账户目录名，不输入尖括号。第一次练习使用简单英文项目名，减少部分工具版本对路径编码的影响；这不是 C++ 语法禁止中文路径。

用 VS Code 的“文件 → 打开文件夹”打开 hello_cmake，在左侧资源管理器依次新建下面四个文件。CMakeLists.txt 的拼写和大小写照写，不把它放进另一个子文件夹：

```text
hello_cmake/
├─ CMakeLists.txt
├─ greeting.h
├─ greeting.cpp
└─ main.cpp
```

`greeting.h`：

```cpp
#pragma once

void PrintGreeting();
```

`greeting.cpp`：

```cpp
#include <iostream>

#include "greeting.h"

void PrintGreeting()
{
    std::cout << "Hello CMake\n";
}
```

`main.cpp`：

```cpp
#include "greeting.h"

int main()
{
    PrintGreeting();
    return 0;
}
```

这组三文件与前课的分工相同，只换了问候文字。新问题是怎样保存构建要求，所以 CMakeLists.txt 写成：

```cmake
# 本项目需要 CMake 3.20 或更高版本。
cmake_minimum_required(VERSION 3.20)

# 项目名称是 HelloCMake，使用 C++。
project(HelloCMake LANGUAGES CXX)

# 本课程统一使用 C++17。
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 用两个源文件生成名为 hello 的可执行程序。
add_executable(hello main.cpp greeting.cpp)
```

这里的命令写在文件中，不逐行输入 PowerShell。第一行规则声明最低 CMake 版本；project 给项目取名，并用 CXX 表示需要 C++ 编译器。两行 set 请求使用 C++17，并要求不能因编译器不支持而降到较旧标准。

最后一行最值得与旧命令对照：hello 是要生成的结果名称，后面是参与编译的两个源文件。CMake 把这种有名称的构建结果叫目标，界面里写作 target；本例目标是可执行程序，在 Windows 中生成 hello.exe。项目名称 HelloCMake 与程序目标 hello 不是同一个名称。

头文件已经由两个 cpp 引入，不需要为这个最小例子把 greeting.h 再列入 add_executable。实际工程也可以列出头文件帮助编辑器展示，这不表示头文件要像 cpp 一样独立编译。

## 让 VS Code 使用同一套 MSVC 与 Ninja

为了让下面的图形操作和终端复现使用相同配置，先选好工具环境与生成规则的方式。生成器指 CMake 要为哪一种构建工具生成规则；本课明确用 Ninja，而不让界面自动选成另一种生成器。

1. 保存四个文件，退出当前 VS Code 窗口。在 Windows 开始菜单搜索并打开 **x64 Native Tools Command Prompt for VS**，年份或版本以已安装的 Visual Studio 为准。这个窗口准备好 x64 MSVC 的工具环境。
2. 在这个开发者命令提示符中进入项目并重新启动编辑器：

   ```bat
   cd /d "%USERPROFILE%\Code\hello_cmake"
   code .
   ```

   `%USERPROFILE%` 自动表示自己的用户目录；`cd /d` 同时允许切换盘符。这两条只是进入目录、启动编辑器，不是 CMake 构建命令。后续集成 PowerShell 继承这套环境。
3. 点击 VS Code 左下角齿轮 →“设置”，在设置页上方选择“工作区 / Workspace”。搜索 `cmake.generator`，把 **Cmake: Generator** 的值填为 `Ninja`。这样只改变这个项目，首次配置前就确定生成器。
4. 若编辑器提前弹出 Kit 选择列表，先取消，完成 Ninja 工作区设置后再选择。回到左侧资源管理器，确认 CMakeLists.txt 在文件夹最上层。点击左侧活动栏的 CMake 图标，打开 **PROJECT STATUS / 项目状态**。若图标没出现，先到扩展页确认 CMake Tools 已在当前窗口启用。

本例没有创建 CMakePresets.json，CMake Tools 默认的自动模式会使用 Kit。Kit 是扩展保存的一组编译工具选择，接下来选与开发者终端一致的 Visual Studio x64 / amd64 编译器。不要一边用 x86 终端，一边选 x64 Kit 复用同一个 build。

若窗口显示的是 Configure Preset，先检查是否打开了另一个项目、是否已有 CMakePresets.json。本课没有要求添加预设文件。确需在当前练习项目切回 Kit 时，可在“工作区”设置搜索 `cmake.useCMakePresets` 并选择 `never`；做完可恢复 `auto`。不要为匹配旧图自行创建预设。

## Configure 先准备构建规则

在项目状态区域展开 Configure，点击当前 Kit 名称或“未选择”位置，在弹出的列表中选择已安装 Visual Studio 对应的 x64 / amd64 Kit，随后点击 Configure 行的配置按钮。若首次打开项目已经弹出编译器选择列表，也是在这里选同一项。

**配置**这一步让 CMake 读取 CMakeLists.txt、检查编译器，并在构建目录中生成 Ninja 后续使用的规则。默认构建目录是项目内的 build；原来的四个文件仍是源码。配置日志末尾应有 `Configuring done`、`Generating done` 与生成文件所在路径。

下面保留官方项目状态总览，先认出 Configure、Build 和 Launch 的位置：

![CMake Tools 项目状态总览](../images/08_official_cmake_project_status.png)

这张官方旧图采用 **Preset 模式**，其中 gcc-base、gcc-debug 是预设名称；不是本课要选择的 Visual Studio Kit。两种模式共享 Configure、Build、Launch 区域，但 Configure 下的选择项不同。本课以自己的 Kit 名称与 MSVC 配置日志为准，不照抄图中的 GCC 预设。上方工具栏是快捷操作，逐项操作可在对应行找到按钮。

CMake 在此负责生成规则，没有替代编译器；仅看到配置成功，还不能判断 hello.exe 已生成。

## Build 再生成 hello.exe

展开 Build。点击目标名称旁的铅笔按钮，在列表中选 hello，然后点击 Build 行的构建按钮。若目前选择的是 all，构建也会包含本项目的 hello；第一次练习选具体目标，便于核对。

下面的官方原图能帮助识别“改构建目标”的位置：

![Build 中目标名称旁的铅笔按钮用于设置构建目标](../images/official-cmake-build-target.png)

图中项目是 bullet3，当前目标为 all，绿色框标出铅笔与 `Set Build Target` 提示。本课应选择 hello；图中 x64 Debug 和 Test Preset 属于官方示例配置，不需要照做。

**构建**按生成的规则调用编译器和链接器。观察构建日志：应有两个 cpp 的编译步骤，以及链接 hello.exe 的步骤，随后显示构建完成。在默认 Ninja 配置中，程序位于 build\hello.exe。若编译失败，先按错误指向的源码与行号检查，不用配置成功当作程序已经成功。

```text
CMakeLists.txt ──配置──> build 中的 Ninja 规则
                              │
                         Ninja 发起构建
                              ↓
                        MSVC 编译与链接
                              ↓
                         build\hello.exe
```

四个源码文件保留我们编写的内容；build 中保存生成的规则、中间文件和程序。不要手工修改生成文件来改变长期规则，要修改源码或 CMakeLists.txt。

## Launch 运行刚才的目标

展开 Launch，点击下面的目标名称选择 hello，再点击 Launch 行右侧的播放三角形。终端应显示程序自己的输出：

```text
Hello CMake
```

下面的官方原图展示了运行位置与按钮提示：

![Launch 旁的播放三角形会在终端运行所选目标](../images/official-cmake-launch-target.png)

图中选的是 App_HelloWorld，鼠标提示为 `Run in Terminal`。本课要看到 hello。Build 的目标与 Launch 的目标可以分别选择，因此不能只改 Build 就认为运行目标也已经改对。图中的项目和预设不是本课环境，只借它辨认同名区域与播放按钮。

配置准备规则，构建生成程序，运行才执行程序。CMake Tools 的启动操作默认可能先触发构建；学习时仍分开点一次 Build、再点 Launch，便于观察每一步。

## 可选补充：在终端重复同一过程

确认界面已经选 Ninja、Visual Studio x64 Kit，并仍是从 x64 开发者终端启动的窗口。点击“终端 → 新建终端”，使用集成 PowerShell，提示符应位于 hello_cmake。依次执行，前一步成功再做下一步：

```powershell
cmake -S . -B build -G Ninja
cmake --build build
.\build\hello.exe
```

`-S .` 选择当前源码目录，那里要有 CMakeLists.txt；`-B build` 选择保存生成规则与程序的构建目录，首次会建立它；`-G Ninja` 选择 Ninja 生成器。第二条命令让 CMake 调用构建工具处理已有规则，第三条才运行程序。程序输出仍应是 Hello CMake，而不是配置日志。

下面实际截图把三次操作放在同一终端中，先看配置完成，再看构建进度 `3/3` 与链接目标，最后看输出：

![最小 CMake 规则经过配置和 Ninja 构建后运行 hello](../images/actual-cpp-cmake-build.png)

图来自 Debian 13.6、G++ 14.2.0、CMake 3.31.6、Ninja 1.11.1.git.kitware.jobserver-1，使用正文相同四个文件。它验证规则与程序输出；Linux 生成的是 build/hello，没有 exe 后缀。图中的编译器识别为 GNU，Windows 主线应为 MSVC。没有在 Windows 点击或执行上述命令的实测记录。

## 修改后，观察哪一步产生新结果

只改 greeting.cpp 中的问候文字，保存后重新点 Build，再点 Launch。终端方式对应重新执行 `cmake --build build`，成功后再运行 `.\build\hello.exe`。直接运行旧程序不会自动读取 cpp 中的新文字。

改的是 CMakeLists.txt，例如目标名称或源文件清单，则需要更新生成规则。可明确点 Configure、Build、Launch，终端也按刚才的三条命令顺序重复。CMake 生成的 Ninja 规则通常会检测规则文件变化并自动重新配置；这里显式执行配置，是为了让初学者看清规则何时更新，并不是要求所有工程必须手动触发。

## 从错误中的路径找下一项检查

若提示源码目录没有 CMakeLists.txt，先比较错误给出的目录与资源管理器最上层。终端的 `-S .` 指向提示符当前目录；打开了上一级或进入 build，都可能选错源码目录。回到包含四文件的 hello_cmake 再配置。

若配置报找不到某个源文件，比较 add_executable 中的名字与实际文件，修正后重新配置。若配置成功但运行找不到 hello，先查是否完成 Build、目标是否仍叫 hello、构建目录是否为 build；配置并不保证可执行文件已经存在。

若错误明确说当前生成器与之前使用的不一致，说明同一 build 留有另一套配置。不要在已有缓存中强换生成器。本课新项目最好在第一次配置前就选 Ninja；若已经产生冲突，可在工作区设置把 `cmake.buildDirectory` 暂改为 `${workspaceFolder}/build_ninja`，其中 `${workspaceFolder}` 由扩展替换为当前项目根目录，然后重新配置和构建。此时终端也必须把两条命令中的 build 改为 build_ninja，运行路径改为 `.\build_ninja\hello.exe`，不混用两个目录。恢复默认 build 前，先确认旧目录使用的工具与生成器。

## 小练习：让改动留下可核对的结果

使用 hello_cmake 四文件、同一个 VS Code 窗口和默认 build。开始前先确认原例输出 Hello CMake。每题做完恢复原源码或目标名称，再配置、构建，以免下一题混入上题改动。

1. 把 greeting.cpp 的文字改为 `CMake build succeeded`。保存后重新 Build 和 Launch，核对终端输出。若只用 PowerShell 直接运行旧 exe，为什么不能要求新文字已经出现？
2. 把 add_executable 的目标名从 hello 改为 greeting，源文件清单不动。重新配置并构建；把 Build 和 Launch 的选择都改为 greeting，或在终端运行 `.\build\greeting.exe`。观察程序文件名称与输出文字是否都因改目标名而变化。
3. 对照本课三个阶段：一位同学只看到 Configuring done 就记录“程序输出正确”，另一位完成构建后才运行并核对文字。第一份记录还缺哪两步？指出源码目录与构建目录分别提供什么。

### 参考结果与解释

1. 重新构建成功后预期输出 CMake build succeeded。只保存源码不更新旧 exe；若 Launch 默认自动构建，也要看构建记录，而不能把行为归因于 exe 读取源码。
2. Windows 默认生成 greeting.exe；源码中仍写 Hello CMake，输出不会因目标改名而自动改字。旧 hello.exe 可能留在目录中，不代表新规则仍以它为目标，要运行新目标核对。
3. 还缺构建和运行。源码目录提供 CMakeLists.txt、cpp 与头文件；构建目录保存生成规则、中间文件与程序。配置成功只支持“规则准备完成”，不能证明程序输出。

## 扩展资料

| 资料 | 查询日期 | 用途 |
| --- | --- | --- |
| [CMake 官方入门教程](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) | 原入口保留 | 后续学习完整项目；本课规则依据另见下列已读固定版源文 |
| [VS Code 官方 CMake 快速入门](https://code.visualstudio.com/docs/cpp/cmake-quickstart) | 2026-10-02 | 当前快速入门使用 Preset 向导，与本课 Kit 路线有区别 |
| [CMake 4.4.3：add_executable](https://github.com/Kitware/CMake/blob/v4.4.3/Help/command/add_executable.rst)、[命令行手册](https://github.com/Kitware/CMake/blob/v4.4.3/Help/manual/cmake.1.rst) | 2026-10-02 | 目标名称、平台文件名、源码目录与构建步骤 |
| [CMake 4.4.3：CXX_STANDARD_REQUIRED](https://github.com/Kitware/CMake/blob/v4.4.3/Help/prop_tgt/CXX_STANDARD_REQUIRED.rst) | 2026-10-02 | 不降到较旧语言标准的含义 |
| [CMake Tools：Kit](https://github.com/microsoft/vscode-cmake-tools/blob/27ad50e2dd2737a38c14567240f85a2a36c9cabe/docs/kits.md)、[Preset](https://github.com/microsoft/vscode-cmake-tools/blob/27ad50e2dd2737a38c14567240f85a2a36c9cabe/docs/cmake-presets.md)、[设置](https://github.com/microsoft/vscode-cmake-tools/blob/27ad50e2dd2737a38c14567240f85a2a36c9cabe/docs/cmake-settings.md) | 2026-10-02 | 自动模式、生成器、默认构建目录与启动前构建 |
| [CMake Tools：Build](https://github.com/microsoft/vscode-cmake-tools/blob/27ad50e2dd2737a38c14567240f85a2a36c9cabe/docs/build.md)、[Launch](https://github.com/microsoft/vscode-cmake-tools/blob/27ad50e2dd2737a38c14567240f85a2a36c9cabe/docs/debug-launch.md) | 2026-10-02 | 两张新增官方原图来自 docs/images/build-target.png 与 launch-target.png，同一固定提交；图中使用 bullet3 项目，只用于辨认按钮 |

两张构建与运行界面图保留官方原图，来源仓库采用 MIT 许可，署名与许可见 [配图来源与核验](../配图来源与核验.md)。三张界面图用于辨认官方示例中的操作区域；本课的项目名、工具链与目标选择按各步骤说明核对。

## 上一篇和下一篇

C++ 主线到这里已经能保存并运行一个最小多文件工程。遇到陌生词时，可以查下一篇的术语表。想把程序放到机器人上运行，可以接着学 [Linux](../../../Linux/README.md) 和 [ROS 2](../../../ROS2/README.md)。

- 上一篇：[声明、定义与头文件分工规则](./02.1_声明定义与头文件分工规则.md)
- 下一篇：[C 和 C++ 常用术语通俗解释](../参考资料/番外_C和C++常用术语通俗解释.md)
