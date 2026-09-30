# Linux C 和 C++ 环境检查与补齐（选修）

> 状态：草稿
> 顺序编号：04
> 上一篇：[在 Ubuntu 中安装、更新与卸载软件](../../Linux基础/07_在Ubuntu中安装更新与卸载软件.md)
> 下一篇：[软件学习路线](../../00_软件学习路线.md)
> 更新时间：2026-07-28
> 课程性质：选修；FishROS 安装后只有编译构建工具检查失败时再读。
> 适用范围：FishROS 安装后缺少 C/C++ 工具，或需要在未使用 FishROS 的 Ubuntu、树莓派、Jetson 中开发普通 C/C++ 项目。

## 学习目标

完成本篇后，应能先验证 Ubuntu 中的 GCC、G++、Make、GDB、CMake 和 Ninja，只安装缺少的工具，并按需验证最小 C、C++ 与 CMake 工程。

## 前置知识

先完成 [Windows C 和 C++ 环境配置](./02_Windows_C和C++环境配置.md) 和 [第一次使用 Linux 终端](../../Linux基础/03_第一次使用Linux终端.md)。使用 WSL 2 时，还应完成 [VS Code 连接 WSL 使用](../../Linux基础/02.5_VSCode连接WSL使用.md)。

## 为什么这是选修

使用 FishROS 安装 ROS 2 Desktop 时，ROS 软件包及其 APT 依赖会顺便准备大部分入门开发环境，安装器还会补充 `colcon`、`rosdep` 等 ROS 构建与依赖工具。因此 ROS 2 主线先安装 FishROS，再检查实际工具，不需要提前完整执行本篇。

FishROS 脚本没有逐项保证 GDB、Ninja 等每个普通 C/C++ 工具都存在，所以本篇保留为兜底。第 1 步检查全部通过时可以直接返回 ROS 2 课程；只有命令缺失，或需要开发普通非 ROS Linux 项目时，才继续安装和练习。

## 这套 Linux 配置与 Windows 是什么关系

Linux C/C++ 也可以使用 Clang、Make、Qt Creator 或 CLion。本篇选择 GCC/GDB + CMake + Ninja，是为了复用 Windows 已经学过的现代 CMake 工程结构；底层编译器从 Windows 的 MSVC `cl.exe` 换成 Linux 的 `/usr/bin/g++`。

VS Code 的界面和 `CMakeLists.txt` 可以继续使用，Windows 生成 `.exe`，Linux 生成无扩展名的可执行文件。插件和工具链必须安装在代码实际运行的 WSL、树莓派、Jetson 或远程 Ubuntu 中。

![Linux C/C++ 底层工具与 ROS 2 构建层](./images/04_linux_cpp_toolchain.svg)

## 安装命令中的 build-essential 是什么

`build-essential` = Ubuntu 的基础编译工具集合，主要提供 GCC、G++、Make 和常用开发文件。它不会安装 VS Code，也不会把 Windows 的 MSVC 复制到 Linux。

## 第 1 步：检查并安装工具链

先检查当前环境：

```bash
gcc --version
g++ --version
make --version
gdb --version
cmake --version
ninja --version
```

任一命令缺失时，执行：

```bash
# 更新软件索引并安装普通 C/C++ 开发工具。
sudo apt update
sudo apt install -y build-essential gdb cmake ninja-build
```

六条命令原本就都有版本输出时，不需要重复安装。只为继续 ROS 2 入门课程进行检查的读者，到这里即可结束本篇；后面的最小程序用于普通 C/C++ 开发或进一步验证编译链。

达标检查：重新执行六个版本命令，每条都有版本输出；`command -v gcc g++ make gdb cmake ninja` 应给出 Linux 路径。终端命令和实际输出就是验收依据，不需要另外保存截图。

## 第 2 步：编译运行最小 C 程序

```bash
mkdir -p ~/Code/c_hello
cd ~/Code/c_hello
```

在 VS Code 中点击“文件（File）→ 打开文件夹（Open Folder）”，打开 `/home/<用户名>/Code/c_hello`，新建 `hello.c`：

`<用户名>` 要换成当前 Linux 用户名；也可以在文件选择器中依次进入“主文件夹 → Code → c_hello”。

```c
// 验证 Linux C 编译和运行链路。
#include <stdio.h>

int main(void) {
  printf("Hello, C on Linux\n");
  return 0;
}
```

在 Ubuntu 终端执行：

```bash
gcc -std=c17 -Wall -Wextra hello.c -o hello_c
./hello_c
```

Linux 可执行文件通常没有 `.exe` 后缀，`./` 表示运行当前目录中的程序。

自己修改：把输出改为 `My first C program on Linux`，重新编译并运行。新文字出现，说明当前 Linux 编译器使用了修改后的源码。

## 第 3 步：编译运行最小 C++ 程序

新建 `hello.cpp`：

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

这一步只验证 G++ 能单独工作。它成功以后再加入 CMake，可以在 CMake 出错时准确判断问题位于工程配置层，而不是编译器安装层。

## 第 4 步：用同一份 CMake 工程构建

在当前目录新建 `CMakeLists.txt`：

```cmake
cmake_minimum_required(VERSION 3.20)
project(cpp_hello LANGUAGES CXX)

add_executable(hello_cpp hello.cpp)
target_compile_features(hello_cpp PRIVATE cxx_std_17)
```

这个文件与 Windows 教程保持一致。执行：

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/hello_cpp
```

达标检查：CMake 配置成功，Ninja 完成构建，运行结果与单文件编译一致。以后修改 `hello.cpp` 时，只需要再次执行 `cmake --build build`。

## 第 5 步：连接 VS Code 的 Linux 工具

1. 在 VS Code 左下角确认当前窗口显示 `WSL: Ubuntu...` 或实际远程 Linux 主机。
2. 打开扩展页，确认 C/C++ 插件显示安装在当前 WSL 或远程环境中。
3. 确认 CMake Tools 也安装在当前 WSL 或远程环境中，而不是只安装在 Windows 本地。
4. 打开 `hello.cpp`，点击右上角运行按钮旁的下拉箭头。
5. 选择“Debug C/C++ File”，再选择 `C/C++: g++ build and debug active file`。
6. 在代码左侧设置断点并启动调试，程序应在断点处暂停。

![VS Code 官方运行与调试按钮位置](./images/04_vscode_official_run_button.png)

![VS Code 官方 Linux G++ 构建与调试选项](./images/04_vscode_official_linux_build_debug.png)

上面两张图来自 VS Code 官方 Linux C++ 教程，说明单文件运行入口和 G++ 选择位置。本篇的工程主线仍使用 CMake Tools；单文件入口用于验证编译器或临时调试一个文件。

使用 CMake 工程时，在 CMake Tools 的项目状态区域选择指向 `/usr/bin/g++` 的工具包，再依次点击 Configure 和 Build；配置完成后应能看到当前构建类型和目标。

Windows 中 Visual Studio 提供的 MSVC 不能替代 Linux 中的 `/usr/bin/g++`。VS Code 界面和 `CMakeLists.txt` 可以共用，插件服务端与编译工具链必须安装在代码实际运行的系统中。

## 最终验收

```bash
command -v gcc g++ make gdb cmake ninja
gcc -std=c17 -Wall -Wextra hello.c -o hello_c
./hello_c
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/hello_cpp
```

六个工具路径、C 单文件编译、CMake 配置与构建、两个程序运行全部成功，表示 Linux 普通 C/C++ 环境已经配置完成。

## 常见误区

误区：Windows 和 Linux 应生成相同的可执行文件名。

判断：Windows 常见 `hello.exe`，Linux 通常生成没有扩展名的 `hello`。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| VS Code 官方 Linux C++ 教程 | https://code.visualstudio.com/docs/cpp/config-linux | 2026-07-18 | 两张官方步骤图的来源；核对 `build-essential`、GDB 与 `/usr/bin/g++` |
| VS Code 官方 CMake 快速入门 | https://code.visualstudio.com/docs/cpp/cmake-quickstart | 2026-07-28 | 核对同一 CMake 工程在 VS Code 中的配置和构建入口 |
| FishROS ROS 安装源码 | https://github.com/fishros/install/blob/561560f732482c32a87f0d144606183d3e35b3eb/tools/tool_install_ros.py | 2026-07-28 | 核对 ROS 2 Desktop、colcon、argcomplete 和 rosdep 的安装逻辑 |
| ROS 2 Jazzy 官方 Ubuntu APT 安装文档 | https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html | 2026-07-28 | 核对 ROS 2 Desktop 软件包与基础版边界 |

## 下一篇

回到 [软件学习路线](../../00_软件学习路线.md) 继续当前分支。FishROS 已安装且工具检查通过时，直接继续 ROS 2 节点、通信、包和工作空间课程。
