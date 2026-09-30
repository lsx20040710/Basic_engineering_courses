# CMake 基础

> 状态：草稿
> 顺序编号：03
> 上一篇：[声明、定义与头文件分工规则](./02.1_声明定义与头文件分工规则.md)
> 下一篇：[C 和 C++ 常用术语通俗解释](./番外_C和C++常用术语通俗解释.md)
> 更新时间：2026-07-30
> 适用范围：已经会编译多文件程序，第一次使用 CMake 保存构建规则。

一个程序只有 `main.cpp` 时，编译命令很短。文件增加后，每次都手写全部文件名，容易漏掉某个源文件，也不方便让另一台电脑使用同样的构建步骤。

CMake 把“要编译哪些文件、要生成什么程序”写进 `CMakeLists.txt`。以后先让 CMake 读取这份规则，再由构建工具调用编译器。

## 学习目标

完成本课后，应能看懂最小 `CMakeLists.txt`，并独立完成配置、构建和运行。

## 前置知识

先完成 [C 和 C++ 工程文件基础](./02_C和C++工程文件基础.md) 和 [声明、定义与头文件分工规则](./02.1_声明定义与头文件分工规则.md)。环境方面应已完成 [Windows C 和 C++ 环境配置](../环境配置/02_Windows_C和C++环境配置.md)：Visual Studio 的 C++ 工作负载已经把编译环境、CMake 和 Ninja 一次装齐，本课直接使用，不分别配置。

## 旧写法的具体麻烦

多文件程序可以直接这样编译：

```powershell
cl main.cpp greeting.cpp /Fe:hello.exe
```

每增加一个 `.cpp`，都要记得修改命令。CMake 让文件清单留在项目内部，不再依靠人反复输入。

## CMake 在构建过程中的位置

CMake = 读取 `CMakeLists.txt` 并生成构建规则的工具。

配置 = CMake 读取项目规则，在构建目录中生成后续构建需要的文件。

构建 = 根据已经生成的规则，调用编译器和链接器得到程序。

target = CMake 中一个有名称的构建结果。本课的 target 是可执行程序 `hello`。

```text
CMakeLists.txt
      ↓ 配置
build 中的构建规则
      ↓ 构建
编译器和链接器
      ↓
hello.exe
```

CMake 不负责替代 C++ 编译器。它负责保存和生成规则，真正翻译 `.cpp` 的仍是编译器。

## 建立最小多文件工程

在环境配置课使用的 `C:\Users\<Windows用户名>\Code` 下新建 `hello_cmake`。第一次练习先让项目路径只包含英文字母、数字和下划线，避免某些工具版本因路径编码而中断；这不表示 C++ 语法禁止中文。

目录内容如下：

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

`CMakeLists.txt`：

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

逐行理解：

- `cmake_minimum_required()` 说明能够处理本项目的最低 CMake 版本。
- `project()` 建立项目名称，并说明使用 C++。
- 两行 `set()` 统一使用 C++17。
- `add_executable()` 建立可执行 target，括号中先写 target 名称，再列出两个源文件。头文件会由 `#include` 引入，不需要重复写进这条最小规则。

## 在 VS Code 中配置、构建和运行

1. 点击顶部菜单“文件 → 打开文件夹”，打开整个 `hello_cmake` 文件夹。资源管理器最上层应直接看到 `CMakeLists.txt`、两个 `.cpp` 和一个 `.h`。
2. 点击左侧活动栏的 CMake 图标。第一次配置时，在 `Configure` 区域选择由 Visual Studio 提供、已经在环境课程中验证过的编译器。
3. 展开 `Build`，确认目标是 `hello`，点击该行旁的构建按钮。这一步会先配置缺失的规则，再编译和链接程序。
4. 展开 `Launch`，选择 `hello`，点击该行旁的播放三角形。终端应显示 `Hello CMake`。

![CMake Tools 项目状态界面](./images/08_official_cmake_project_status.png)

上图展示了左侧 CMake 图标以及 `Configure`、`Build`、`Launch` 所在的项目状态区域。图中的 `gcc-base`、`gcc-debug` 和 `all` 是官方示例项目的名称；本课应看到 Visual Studio 提供的编译环境和 `hello` 目标。界面文字和排列可能随扩展版本变化，应按同名区域与图标判断。

三个区域的职责依次是：`Configure` 准备规则，`Build` 生成程序，`Launch` 运行程序。

## 用终端重复同一过程

在前置课程启动的 VS Code 集成 PowerShell 中进入 `hello_cmake`，执行。这个终端已经继承 Visual Studio 提供的环境，下面是在使用现成工具构建程序，不是在手工配置工具：

```powershell
cmake -S . -B build -G Ninja
cmake --build build
.\build\hello.exe
```

`-S .` 表示源码目录是当前目录；源码目录保存 `CMakeLists.txt`、源码和头文件。

`-B build` 表示构建目录是 `build`；构建目录保存生成的规则和编译结果。

`-G Ninja` 表示让 CMake 生成 Ninja 能执行的构建规则。

前两条命令会分别显示 CMake 配置日志和 Ninja 构建日志；第三条命令运行程序后，程序自己的输出为：

```text
Hello CMake
```

按顺序追踪：

1. 第一条命令配置项目，并在 `build` 中生成规则。
2. 第二条命令按照规则编译 `main.cpp` 和 `greeting.cpp`，再生成 `hello.exe`。
3. 第三条命令运行生成的程序。

## 修改后怎样重新构建

只修改 `.cpp` 时，重新执行 `cmake --build build`，再运行 `.\build\hello.exe`。

修改 `CMakeLists.txt` 后，先重新执行 `cmake -S . -B build -G Ninja`，再构建和运行。

不要手工修改 `build` 中的生成文件。长期有效的规则应写在源码目录的 `CMakeLists.txt` 中。

## 两个最常见的问题

| 现象 | 先检查什么 |
| --- | --- |
| 提示源码目录中没有 `CMakeLists.txt` | 是否打开并配置了真正包含该文件的目录 |
| 配置成功，但没有生成 `hello` | `add_executable(hello main.cpp greeting.cpp)` 是否存在，文件名是否正确 |

## 自己修改

1. 把输出改为 `CMake build succeeded`。
2. 只执行构建和运行，确认新文字出现。
3. 把 target 名称从 `hello` 改为 `greeting`，重新配置并构建，观察生成的程序名称变化。

## 达标检查

1. CMake 与编译器分别负责什么？
2. 配置、构建和运行的先后顺序是什么？
3. `add_executable(hello main.cpp greeting.cpp)` 中的 `hello` 和两个 `.cpp` 分别表示什么？
4. 源码目录和构建目录分别保存什么？
5. 修改 `CMakeLists.txt` 后为什么要重新配置？

## 扩展资料

| 资料 | 查询日期 | 用途 |
| --- | --- | --- |
| [CMake 官方入门教程](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) | 2026-07-30 | 核对最小项目、配置和构建过程 |
| [VS Code 官方 CMake 快速入门](https://code.visualstudio.com/docs/cpp/cmake-quickstart) | 2026-07-30 | 核对图形界面的配置、构建和运行入口 |

## 上一篇和下一篇

- 上一篇：[声明、定义与头文件分工规则](./02.1_声明定义与头文件分工规则.md)
- 下一篇：[C 和 C++ 常用术语通俗解释](./番外_C和C++常用术语通俗解释.md)
