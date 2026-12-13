# 编程环境配置

**通用基础**　会在 VS Code 里打开文件夹、保存文件并找到终端，就能开始。编辑器能给代码上色、补全提示，程序却跑不起来时，可以先读 [VS Code 插件与编程环境的区别](../../开发工具/VSCode/入门篇/02_VSCode插件与编程环境的区别.md)。

## 在 Windows 上开始

**入门篇**　选一门语言，在 Windows 上让一个最小程序输出结果，再进入对应的语言课。

| 路线 | 准备什么 | 成功后继续 |
| --- | --- | --- |
| [Windows Python](./入门篇/01_Windows_Python环境配置.md) | 本机 Python 解释器，确认 VS Code 用它运行文件 | [Python](../Python/README.md) |
| [Windows C 和 C++](./入门篇/02_Windows_C和C++环境配置.md) | 在 64 位 Windows 上通过 Visual Studio 的 C++ 工作负载准备 MSVC、CMake 与 Ninja | [C 和 C++](../C_C++/README.md) |

## 隔离环境与排查缺项

**进阶篇**　程序要在哪台电脑、哪个系统上运行，就在哪个环境里确认解释器或编译器可用。

- **Windows 上的多个 Python 项目需要不同版本的库**，先用 [Conda 隔离第一个项目](./进阶篇/01_Conda首次使用.md)，再按需学习[分享和清理环境](./进阶篇/02_Conda环境分享与清理.md)。
- **程序要在 Linux 上运行**，按语言选读 [Linux Python](./进阶篇/03_Linux_Python环境配置.md) 或 [Linux C 和 C++](./进阶篇/04_Linux_C和C++环境配置.md)。已经通过 FishROS 安装 ROS 2 的读者，先检查已有的工具，再补缺少的部分。
