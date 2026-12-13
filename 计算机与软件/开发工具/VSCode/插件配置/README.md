# VS Code 插件配置

本目录保存按学习和开发场景整理的 VS Code Profile 配置。每个 `.code-profile` 文件都是一套可导入的配置快照，用于把不同场景需要的扩展和相关设置分开管理。

本页提供模板索引与选择依据，完整导入方法见 [导入 VS Code 插件配置模板](../进阶篇/03_VSCode插件配置模板导入.md)。

## 模板索引

| 配置文件 | 适用场景 | 当前配置方向 |
| --- | --- | --- |
| [C-C++.code-profile](./C-C++.code-profile) | 学习普通 C/C++、阅读 CMake 工程 | Microsoft C/C++、CMake Tools 等普通 C/C++ 扩展 |
| [Python.code-profile](./Python.code-profile) | 学习和开发 Python | Python 语言支持、调试、环境管理、代码检查与按需的数据工具 |
| [ros2.code-profile](./ros2.code-profile) | 在 Linux 或 WSL 中学习 ROS 2 | Python、C/C++、ROS 2、URDF 和 Markdown 相关扩展 |
| [STM32.code-profile](./STM32.code-profile) | 学习 STM32 工程、构建和调试 | STM32Cube、CMake、调试器和 MCU 状态查看扩展 |
| [水下机器人.code-profile](./水下机器人.code-profile) | 特定水下机器人项目，普通学习无需导入 | Python、STM32Cube、clangd 和 CMake 相关扩展 |
| [阅读.code-profile](./阅读.code-profile) | 阅读文档、查阅笔记 | Office Viewer、中文语言包和文件图标等扩展 |

## 使用边界

- 按当前学习或开发场景选用参考模板，需要复用扩展组合时再导入。
- Profile 可以包含扩展、设置、代码片段和界面状态；导入前应预览内容，跨电脑使用时必须重新核对工具路径。
- 导入 Profile 不会安装 Python、MSVC、GCC、ROS 2、STM32 工具链或设备驱动。真实编程环境仍按对应环境教程安装和验证。
- Profile 只决定当前窗口使用哪些扩展，不会自动选择项目目录，也不会代替项目自身的构建配置。
- 扩展版本、依赖和发布状态会变化，实际内容以当前 `.code-profile` 文件和 VS Code 导入预览为准。

## 相关入口

- [VS Code 安装、基础配置与常用插件](../入门篇/01_VSCode安装配置与常用插件.md)
- [VS Code 插件与编程环境的区别](../入门篇/02_VSCode插件与编程环境的区别.md)
- [导入 VS Code 插件配置模板](../进阶篇/03_VSCode插件配置模板导入.md)
