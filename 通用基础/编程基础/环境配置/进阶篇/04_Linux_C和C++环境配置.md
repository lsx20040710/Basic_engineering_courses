# Linux C 和 C++ 环境检查与补齐（选修）

> 状态：草稿
> 篇章级别：进阶篇\
> 顺序编号：04\
> 上一篇：[在 Ubuntu 中安装、更新与卸载软件](../../../Linux基础/入门篇/07_在Ubuntu中安装更新与卸载软件.md)\
> 下一篇：[软件学习路线](../../../../学习路线/软件学习路线.md)\
> 更新时间：2026-10-02\
> 课程性质：选修；FishROS 安装后编译构建工具检查失败，或需要普通 Linux C/C++ 开发时再读。\
> 适用范围：FishROS 安装后缺少 C/C++ 工具，或需要在未使用 FishROS 的 Ubuntu、树莓派、Jetson 中开发普通 C/C++ 项目。

你已经在 Windows 编译过 C/C++ 程序，现在把源码放到了 Ubuntu。VS Code 能打开文件，可“能编辑”还不能说明这里能编译、运行和调试。本篇先检查 Linux 中实际有哪些工具，再从两个短程序开始，逐步接上 CMake 工程和调试入口。

如果你只是继续 ROS 2 主线，检查当前课程需要的工具即可。GDB、Ninja 等普通开发工具没有全部装齐，不一定会阻止 ROS 2 入门；不要把本篇的完整练习变成所有 ROS 学习者的必修前置。

## 开始前需要会什么

先完成 [Windows C 和 C++ 环境配置](../入门篇/02_Windows_C和C++环境配置.md) 和 [第一次使用 Linux 终端](../../../Linux基础/入门篇/03_第一次使用Linux终端.md)，会新建、保存源文件以及在指定目录运行命令。WSL 用户还需要 [VS Code 连接 WSL 使用](../../../Linux基础/进阶篇/02.5_VSCode连接WSL使用.md)。

后半篇沿用 [CMake 基础](../../C_C++/进阶篇/03_CMake基础.md) 中的工程写法；还没学到 CMake 时，可以先做单文件编译，按编程路线学过工程组织后再回来。本篇不重新讲解 C/C++ 语法。

这里在 Ubuntu 24.04 中核对命令。树莓派、Jetson 也要先看设备的实际系统与厂商支持版本，不能为了匹配截图直接升级系统。本篇是在 Linux 本机编译本机程序，包括设备上的 ARM 程序；给 STM32 等其他目标生成程序的交叉编译工具链另有课程。

## 先看当前 Linux 能不能编译

用 FishROS 安装 ROS 2 Desktop 时，APT 会处理 ROS 软件包依赖，安装流程还会补充 `colcon`、`rosdep` 等工具。因此，入门开发环境可能已经可用，但安装脚本不保证每种普通 C/C++ 工具都存在。是否需要补装，要看你准备做什么，以及当前的检查结果。

在 **Ubuntu 终端**执行：

```bash
gcc --version
g++ --version
make --version
gdb --version
cmake --version
ninja --version
```

这些命令只查询版本，不会重新安装。`gcc` 是本篇编译 C 的程序，`g++` 用来编译并链接 C++；一个命令成功，不能代替对另一个的检查。后面需要暂停程序看它执行到哪里时，会用到调试器 GDB。CMake 用于组织工程，Make 和 Ninja 则负责按构建规则调用编译器；本篇的 CMake 示例选择 Ninja。

缺了什么，再按下面的对应关系补什么：

| 检查结果 | 本篇中何时需要 | Ubuntu 的补齐命令 |
| --- | --- | --- |
| `gcc`、`g++` 或 `make` 缺失 | C/C++ 编译或需要 Make 的工程 | `sudo apt install build-essential` |
| `gdb` 缺失 | 后面的断点调试 | `sudo apt install gdb` |
| `cmake` 缺失 | 后面的 CMake 工程 | `sudo apt install cmake` |
| `ninja` 缺失 | 本篇选择 Ninja 的构建方式 | `sudo apt install ninja-build` |

需要安装时，先执行一次 `sudo apt update`，再选择表中实际需要的命令。阅读 APT 的变更计划后确认；不要把“任选所需项”理解为整表必须安装。`build-essential` 是基础编译工具集合，主要带来 GCC、G++、Make 和开发文件，并不同时提供 VS Code、GDB、CMake 和 Ninja。

安装后重新检查对应版本。想确认找到的是 Linux 程序，还可以执行：

```bash
command -v gcc g++ make gdb cmake ninja
```

这些路径通常位于 `/usr/bin/`。版本和路径能说明当前工具可调用，不能说明一定是 FishROS 装好的。只为 ROS 2 补缺项的读者，完成当前课程要求的检查后就可以返回主线；后面用于验证普通 C/C++ 开发。

## 源码放在 Linux，编译器也要在 Linux

在 Windows 中，Visual Studio 提供了 MSVC 的 `cl.exe`；到了 Ubuntu，我们使用 GCC/G++。同样的源码通常可以重新编译，但 Windows 的 `.exe` 不会因此自动变成 Linux 程序。Linux 可执行文件常常没有扩展名。Linux 还有 Clang 等编译器，以及 Qt Creator、CLion 等开发工具；本篇继续使用 GCC/GDB、CMake 和 Ninja，便于复用前面已经理解的工程组织方法。

原生 Ubuntu 用户在 Ubuntu 打开 VS Code；WSL 用户先连接到实际的 Ubuntu；远程设备用户则连接到代码运行的那台 Linux。编译工具和扩展都要在相应环境中可用，不能用 Windows 本地安装结果代替设备上的检查。

在“文件（File）→ 打开文件夹（Open Folder）”中进入 Linux 主文件夹，新建 `Code/c_hello` 并打开。已有同名文件夹且有其他内容时，改用新的练习名称。这里的 `Code` 和 Python 选修中的 `code` 大小写不同，在 Linux 中是两个目录。

也可以用 Ubuntu 终端创建，再由 VS Code 打开：

```bash
mkdir -p ~/Code/c_hello
cd ~/Code/c_hello
```

后面命令都从这个练习目录执行。在 VS Code 的终端用 `pwd` 看当前位置；目录不对时先切换，不急着修改安装配置。

## 从一个 C 文件到能运行的程序

在左侧资源管理器中新建 `hello.c`，输入并保存：

```c
// 验证 Linux C 编译和运行链路。
#include <stdio.h>

int main(void) {
  printf("Hello, C on Linux\n");
  return 0;
}
```

在练习目录的 Ubuntu 终端执行：

```bash
gcc -std=c17 -Wall -Wextra hello.c -o hello_c
```

`hello.c` 是输入源码，`-o hello_c` 指定输出文件名；`-std=c17` 选择已经在 C 基础中接触的语言标准，`-Wall -Wextra` 开启常用警告。成功时通常没有额外输出，目录里会出现 `hello_c`。有报错时先解决报错，不能仅凭旧文件还在就判断本次编译成功。

再执行：

```bash
./hello_c
```

预期输出 `Hello, C on Linux`。`./` 表示在当前目录找程序，因此这个命令运行的是刚才生成的文件。源码负责描述程序，可执行文件才是这一步真正交给系统运行的对象。

## 换成 C++，先验证编译器这一层

在同一目录新建并保存 `hello.cpp`：

```cpp
// 验证 Linux C++ 编译、链接和运行链路。
#include <iostream>

int main() {
  std::cout << "Hello, C++ on Linux" << std::endl;
  return 0;
}
```

执行：

```bash
g++ -std=c++17 -Wall -Wextra hello.cpp -o hello_cpp
./hello_cpp
```

这里使用 `g++`，它按 C++ 的需要完成编译与链接。预期输出 `Hello, C++ on Linux`。不要看到列表里也有 `gcc`，就随意替换 C++ 教程的命令。

![Ubuntu 中编译并运行 C 与 C++ 程序的真实终端](../images/04_actual_linux_compile.png)

截图来自 Ubuntu 24.04 容器，编译的是上面的两份源码。两次编译成功且输出分别对应两个文件，就说明基础编译器这一步可用。接下来 CMake 若失败，我们可以先检查工程配置，而不是从头猜编译器是否装过。

## 文件多起来后，让 CMake 记住构建要求

一个文件可以手动输入编译命令。工程变大后，还要说明哪些源码属于哪个程序、采用什么标准，以及生成文件放在哪里；这些要求在前面的 CMake 课程里已经写进 `CMakeLists.txt`。到了 Linux，仍可以使用这套写法，只是实际调用的编译器换成了 G++。

![Linux C/C++ 底层工具与 ROS 2 构建层](../images/04_linux_cpp_toolchain_生成示意.png)

AI 生成教学示意，非实拍。

图中列出的是不同层的职责，不表示每次都要逐个运行所有工具。普通工程可以由 CMake 生成规则、Ninja 调用 G++；ROS 2 工作空间则由 `colcon` 组织包的构建、`rosdep` 帮助处理依赖，它们不替代底层编译器。

在练习目录中新建并保存 `CMakeLists.txt`：

```cmake
cmake_minimum_required(VERSION 3.20)
project(cpp_hello LANGUAGES CXX)

add_executable(hello_cpp hello.cpp)
target_compile_features(hello_cpp PRIVATE cxx_std_17)
```

这里仍按前置课的方法声明项目和程序目标，不过为了验证环境，只使用一个 `hello.cpp`。`add_executable` 指定生成 `hello_cpp`；设置标准采用另一种目标写法：`target_compile_features` 给这个目标提出编译要求，`PRIVATE` 表示这项要求用于当前目标，`cxx_std_17` 表示 C++17。第一行要求 CMake 至少为 3.20；如果设备版本更低，先查所用系统或厂商的支持方案，不随意修改设备软件源。

### 先在 VS Code 中配置和构建

打开扩展页，在当前 Linux 环境安装 Microsoft 的 **C/C++**（`ms-vscode.cpptools`）和 **CMake Tools**（`ms-vscode.cmake-tools`）。扩展帮助我们调用已经安装的工具，不代替前面的工具检查。

本练习没有 `CMakePresets.json`，因此使用 CMake Tools 的工具包（Kit）选择编译器。点击左侧 CMake 图标，在 **Project Status（项目状态）→ Configure（配置）** 下找到 Kit 一栏，点击旁边的编辑按钮，选择当前 Linux 的 GCC/G++ 工具包。选择时扩展会扫描可用编译器；若列表仍缺少所需项，先在 Ubuntu 终端检查 `command -v gcc g++`，再从“查看 → 命令面板”执行 `CMake: Scan for Kits`，重新选择。它应对应前面检查的 Linux 编译器，而不是 Windows MSVC。

![VS Code 官方 CMake 工具包选择入口](../images/04_official_cmake_kit.png)

官方图中的名称是旧版本 `GCC for c99 7.5.0`，这里只借用 Kit 一栏和编辑按钮；按你的实际 GCC/G++ 版本选择，不要求装 7.5.0，也不把图中的名称当作本课的 C++ 标准设置。

在同一区域把构建类型选为 **Debug**。然后打开“文件 → 首选项 → 设置”，切到 **工作区（Workspace）**，搜索 `cmake.generator`，将生成器设为 `Ninja`。只设置这个新练习工作区，不需要改全部项目的设置。

回到 CMake 区域，依次点击 **Configure（配置）** 和 **Build（构建）**。配置用于生成构建规则；构建才会调用编译器生成程序。界面应显示所选工具包、Debug 和构建目标，输出区域应报告构建成功。

![VS Code 官方 CMake 构建按钮](../images/04_official_cmake_build.png)

这张官方图使用较早的状态栏布局，绿色框标出了 Build。较新的界面也可以从 Project Status 中执行 Build，以你安装的 CMake Tools 界面为准。

本课使用默认的 `build` 构建目录；若你已有设置让输出区域显示了其他目录，按实际目录寻找产物。在练习目录的终端执行 `./build/hello_cpp`，应得到与单文件编译相同的问候语。注意，它与外层的 `./hello_cpp` 是两个文件：运行时要写清你要验证哪一个。

### 终端也可以完成同一条构建过程

在 `~/Code/c_hello` 执行：

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/hello_cpp
```

`-S .` 指当前目录是源码目录，`-B build` 把生成文件放入 `build`；`-G Ninja` 选择负责执行构建规则的工具，`-DCMAKE_BUILD_TYPE=Debug` 选择带调试信息的构建类型。第二条按已生成的规则构建，第三条运行生成的程序。三步的职责不同，单独完成配置并不等于程序已经编译过。

![Ubuntu 中用 CMake 和 Ninja 构建并运行的真实终端](../images/04_actual_linux_cmake.png)

截图是终端实际运行结果，不是 VS Code 图形界面的实测。其中 `/root` 是容器演示用户的主目录，不要求你以 root 身份开发；自己的路径以 `~` 和实际用户名为准。先看配置完成的信息，再看构建的链接步骤，最后才是程序输出的问候语。

这个练习应使用新的构建目录。若已有 `build` 来自另一种生成器，CMake 会报告生成器不匹配；先检查已有工程用途，可改用新的练习目录或新的构建目录，不照抄删除旧工程的命令。修改构建目录后，构建和运行命令也要一起改。

以后只改 `hello.cpp`，保存后再点 Build 或执行 `cmake --build build`；改工程配置时重新 Configure，再 Build。切换生成器则使用新的构建目录。每次运行都在读取可执行文件，修改源码不会自动改掉此前的产物。

## 能运行以后，再看程序能不能在断点停下

输出正常，还不能说明调试已经可用。现在打开 `hello.cpp`，在 `std::cout` 这一行左侧点击行号旁的空白处，出现红点就是设置了断点；我们希望程序执行到这一行时先暂停。

点击编辑器右上角运行按钮旁的下拉箭头，选择 **Debug C/C++ File（调试 C/C++ 文件）**，再选择 **C/C++: g++ build and debug active file**。这里验证单文件的编译与 GDB 调试入口，扩展会按所选任务构建带调试信息的文件。

![VS Code 官方运行与调试按钮位置](../images/04_vscode_official_run_button.png)

![VS Code 官方 Linux G++ 构建与调试选项](../images/04_vscode_official_linux_build_debug.png)

这两张保留的官方图采用另一份源码，只借用按钮和 `g++` 选项，不能当作本课程序已调试成功的证据。请选择 C++ 对应的 `g++` 项，不因为 `gcc` 也列在界面里就选择它。

暂停后，输出行应被标示为当前执行位置，左侧能看到调用堆栈；本例没有自定义局部变量，变量区很少或没有内容并不表示失败。点击调试工具栏中的继续按钮，才会执行输出并结束。完成后可再次点击红点去掉断点。

这与直接点击运行、读到一行文字不同：断点处实际暂停，才证明本次调试链路工作了。普通单文件编译命令没有额外指定调试信息；要调试手动构建的文件，应使用带调试信息的构建。本课的 CMake Debug 构建和上述扩展调试入口各自处理这一点。

## 如果失败，先找到失败的那一层

| 现象 | 先看什么 | 为什么这样检查 |
| --- | --- | --- |
| `command not found` | 对应工具的版本检查和安装位置 | 编辑器打开文件不代表编译器、生成器或调试器存在 |
| `hello.cpp: No such file or directory` | `pwd`、`ls`，以及文件是否保存为正确名称 | 编译器已启动，却没找到输入；重装编译器不会改变目录 |
| 编译报错后，运行仍出现旧问候语 | 本次编译是否成功、运行的是哪个文件 | 旧的可执行文件可能仍在，不能替本次编译作证 |
| CMake 配置成功，却没有 `build/hello_cpp` | 是否执行 Build，输出是否报告成功 | 配置只是准备构建规则 |
| GDB 找不到，或断点没有停下 | `gdb --version`、是否选 Debug、所调试的目标 | 运行和调试需要不同条件；先区分工具缺失、构建信息和目标选择 |

继续搜索时，保留第一条关键错误文字，加上 Ubuntu、GCC 或 CMake 的实际版本；核对搜索结果是否属于相同系统和构建方式。不要一次同时换编译器、工程文件和目录，否则很难判断哪一个改变产生了效果。

## 小练习

先做题，再对照参考结果。操作题只修改自己的练习源码，不删除其他工程。

1. **只补实际需要的工具。** 某台 Ubuntu 的 `gcc`、`g++`、`make`、`cmake` 都有版本输出，`gdb` 与 `ninja` 显示命令不存在。现在只想编译并运行一个 C 文件，需要先把六项全装齐吗？如果改为做本课的 CMake + Ninja 构建，还缺什么？
2. **让 C 的修改进入程序。** 把 `hello.c` 的问候语改为 `My first C program on Linux`，保存、重新编译并运行。完成后可恢复原文字，再编译一次。
3. **比较源码与旧产物。** 在已经成功生成 `hello_cpp` 后，把 `hello.cpp` 的问候语改为 `C++ source changed` 并保存。先直接运行 `./hello_cpp`，再重新用 G++ 编译并运行；比较两次结果。最后恢复原文并重新编译。
4. **选择真正运行的目标。** 已经用 CMake 构建过 `build/hello_cpp`。随后修改了 `hello.cpp`，只执行 `cmake --build build`，却运行 `./hello_cpp`，仍看到旧文字。应先重装 CMake，还是检查运行路径？完成后把源码恢复为本课原文，重新构建验证。

### 参考结果与解释

1. 单独编译运行 C 文件已有 `gcc`，不需要先装 GDB 或 Ninja。做本课的 CMake + Ninja 构建才需补 `ninja-build`；若还要断点调试，再补 `gdb`。工具是否必要由当前任务决定。
2. 重新编译成功后应输出新问候语。只保存源码而不重新编译，可执行文件不会变化；如果仍是旧文字，先检查保存状态、本次编译结果与运行目录。
3. 第一遍运行旧文件，仍是原来的问候语；成功重新编译后才输出 `C++ source changed`。这两次只改变了编译是否发生，因此能观察源码与可执行文件之间的关系。
4. 先检查路径。CMake 本次更新的是 `build/hello_cpp`，应运行 `./build/hello_cpp`；外层的 `hello_cpp` 属于先前的单文件编译。恢复源码后再构建，可以让这个 CMake 目标回到原输出。

## 到这里怎样判断完成了

只做缺项补齐时，以当前课程需要的工具能调用为终点。若做了完整普通开发练习，应能分别编译 C 与 C++，配置并构建 CMake 工程，运行正确目录里的产物；调试时还应观察到程序在输出行暂停。版本查询、编译成功、运行成功、断点暂停是不同的证据，不能互相代替。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| VS Code 官方 Linux C++ 教程 | https://code.visualstudio.com/docs/cpp/config-linux | 2026-10-02 | `build-essential`、GDB、G++ 及单文件运行调试入口；原有两张截图的来源 |
| VS Code 官方 CMake 快速入门 | https://code.visualstudio.com/docs/cpp/cmake-quickstart | 2026-10-02 | 工程配置与构建；新版本的预设流程留待工程课程，本课不创建预设文件 |
| VS Code 官方 Linux CMake 教程 | https://code.visualstudio.com/docs/cpp/cmake-linux | 2026-10-02 | 无预设文件时的 Kit、Debug 与 Build；两张新增官方界面图的来源 |
| FishROS ROS 安装源码 | https://github.com/fishros/install/blob/561560f732482c32a87f0d144606183d3e35b3eb/tools/tool_install_ros.py | 2026-10-02 | 核对 ROS 2 Desktop、colcon、argcomplete 和 rosdep 的安装逻辑 |
| ROS 2 Jazzy 官方 Ubuntu APT 安装文档 | https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html | 2026-10-02 | 核对 ROS 2 Desktop 软件包与基础版边界 |

## 下一篇

回到 [软件学习路线](../../../../学习路线/软件学习路线.md) 继续当前分支。FishROS 已安装且当前课程所需工具检查通过时，继续 ROS 2 节点、通信、包和工作空间课程，不必重复这篇普通 C/C++ 练习。
