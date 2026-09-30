# VS Code 插件与编程环境的区别

> 状态：草稿
> 顺序编号：02
> 上一篇：[VS Code 安装、基础配置与常用插件](./01_VSCode安装配置与常用插件.md)
> 下一篇：[导入 VS Code 插件配置模板](./03_VSCode插件配置模板导入.md)
> 更新时间：2026-07-28
> 适用范围：在开始配置 Windows 或 Linux 编程环境前，先分清编辑器、插件、解释器、编译器、调试器和项目依赖。

## 学习目标

读完本篇后，应能解释“安装 VS Code 插件”和“安装编程环境”为什么是两件事，并能根据报错判断应该检查插件、解释器、编译器还是项目依赖。

## 前置知识

先完成 [VS Code 安装、基础配置与常用插件](./01_VSCode安装配置与常用插件.md)，知道扩展页、编辑区、终端和状态栏分别位于哪里。

## 为什么安装插件后仍可能不能运行程序

初学者常在 VS Code 扩展页安装 Python 或 C/C++ 插件，随后点击运行却看到 `python`、`cl`、`gcc` 或 `g++` 找不到。原因是扩展只给编辑器增加识别、提示和操作入口，真正执行代码的程序仍需安装在当前操作系统中。

先分清插件和编程环境，才能把“编辑器没有按钮”与“系统没有解释器或编译器”分开检查。

## 一句话分清

VS Code 插件负责让编辑器识别、提示、运行和调试某种语言；编程环境负责真正解释、编译和执行程序。插件会连接编程环境，但不会代替编程环境。

![VS Code 插件与 Python、C++ 编程环境的分层](images/02_extension_environment_layers.svg)

## 会反复出现的术语

解释器 = 读取并执行 Python 源码的程序，例如 Windows 中的 `python.exe` 或 Ubuntu 中的 `/usr/bin/python3`。

编译器 = 把 C/C++ 源码翻译成目标文件的程序，例如 GCC、Clang 或 MSVC。

链接器 = 把目标文件和库组合成可执行文件或库文件的程序。

调试器 = 控制程序暂停、单步执行并查看变量的工具，例如 Visual Studio 调试组件或 GDB。

Python 环境 = 一个可用的 Python 解释器，加上该解释器能导入的软件包集合。

C/C++ 工具链 = 编译器、链接器、标准头文件、构建工具和调试器等一组开发工具。

Conda 环境 = 由 Conda 单独管理的一套 Python 版本和软件包集合。本知识库在完成 Python 基础、真实项目需要依赖隔离时再使用。

## Python 与 C/C++ 在同一层怎样对应

| 层 | Python | C/C++ |
| --- | --- | --- |
| 源码 | `hello.py` | `hello.c`、`hello.cpp` |
| VS Code 插件 | Python、Pylance | C/C++ |
| 真正处理源码的工具 | Python 解释器 | GCC、Clang 或 MSVC 编译器 |
| 项目依赖 | 基础课使用本机包；工程阶段可使用 Conda | 头文件、库文件和构建配置 |
| 调试入口 | 插件连接所选 Python | 插件连接编译器和调试器 |
| 最终运行 | 解释器执行 `.py` | 操作系统执行编译生成的程序 |

## 为什么要按操作系统分别配置

Windows 与 Linux 上的源码语法基本相同，工具名称、安装方法、路径和运行命令不同：

| 项目 | Windows | Linux |
| --- | --- | --- |
| 常用终端 | PowerShell | Bash |
| Python 命令 | `python`、`py` | `python3` |
| 基础课解释器 | Windows 本机 `python.exe` | Ubuntu 系统 `/usr/bin/python3` |
| C/C++ 可执行文件 | 常见 `.exe` | 通常没有扩展名 |
| 运行当前目录程序 | `.\hello.exe` | `./hello` |
| 常用安装方式 | Visual Studio 等图形安装器、Windows 设置 | APT |

本知识库把 Windows 作为编程语言学习的默认环境。先在 Windows 中完成环境配置和语法课；进入 Linux 与 ROS 2 路线后先使用 FishROS 安装桌面版，再验证它顺便准备的主要开发工具，只有缺项时才选修 Linux 环境补齐。

## 从哪里开始配置

按下面的顺序选择一条主线：

1. 学 Python：先完成 [Windows Python 环境配置](../../../软件/编程基础/环境配置/01_Windows_Python环境配置.md)，直接使用本机 Python 完成 [Python 零基础学习路线](../../../软件/编程基础/Python/01_Python零基础学习路线.md)；需要项目隔离时再学 [Windows Conda 环境管理](../../../软件/编程基础/环境配置/01.5_Windows_Conda环境管理.md)。
2. 学 C/C++：先完成 [Windows C 和 C++ 环境配置](../../../软件/编程基础/环境配置/02_Windows_C和C++环境配置.md)，用 MSVC 的 `cl.exe` 完成 [C 和 C++ 零基础学习路线](../../../软件/编程基础/C_C++/01_C和C++零基础学习路线.md)，理解工程文件后再学 CMake。
3. 进入 Linux 或 ROS 2 实践后，先使用 FishROS 安装 ROS 2 Desktop 并检查常用工具；只有检查失败，或开发普通非 ROS Linux 项目时，才选修 [Linux Python 环境检查与补齐](../../../软件/编程基础/环境配置/03_Linux_Python环境配置.md) 或 [Linux C 和 C++ 环境检查与补齐](../../../软件/编程基础/环境配置/04_Linux_C和C++环境配置.md)。

## 怎样判断问题发生在哪一层

| 现象 | 更可能出问题的层 | 最短检查 |
| --- | --- | --- |
| 没有补全、跳转或运行按钮 | VS Code 插件 | 扩展页核对名称、发布者和启用状态 |
| `python` 或 `python3` 找不到 | Python 解释器 | 查看版本与实际路径 |
| Python 能运行但 `import` 失败 | 当前解释器中的软件包 | 核对解释器路径；Windows 项目再检查 Conda，Linux 优先检查 APT/ROS 软件包 |
| Windows 的 `cl` 或 Linux 的 `gcc`、`g++` 找不到 | C/C++ 工具链 | Windows 核对 Developer Command Prompt；Linux 核对安装状态与 `PATH` |
| 终端能编译，编辑器仍有头文件红线 | C/C++ 插件配置 | 核对插件选择的编译器路径 |
| Windows 能运行，WSL 不能运行 | 工具安装在不同系统 | 分别在 PowerShell 和 Ubuntu 终端检查 |

## 常见误区

误区：Python 插件显示“已安装”，电脑就已经有 Python。

判断：插件不包含 Python 解释器，必须在目标系统中单独安装并验证。

误区：C/C++ 插件可以直接把 `.cpp` 变成可执行文件。

判断：插件提供编辑和调试入口，真正编译源码的是 GCC、Clang 或 MSVC。

误区：Windows 已经配置好环境，WSL 中可以直接使用同一套工具。

判断：Windows 与 WSL 是两套运行环境，工具必须存在于代码实际运行的系统中；FishROS 可以在 Ubuntu 侧顺便准备主要开发环境，检查缺项后再补充。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| VS Code 官方 Python 教程 | https://code.visualstudio.com/docs/python/python-tutorial | 2026-07-28 | 核对 VS Code、Python 插件与解释器相互独立 |
| VS Code 官方 C/C++ 说明 | https://code.visualstudio.com/docs/languages/cpp/ | 2026-07-17 | 核对 C/C++ 插件不会自带编译器和调试器 |

## 下一篇

需要复用本地 `.code-profile` 时，继续读 [导入 VS Code 插件配置模板](./03_VSCode插件配置模板导入.md)；不使用 Profile 模板时，直接进入 [编程环境配置](../../../软件/编程基础/环境配置/README.md)。
