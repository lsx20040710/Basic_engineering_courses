# 编程环境配置

本目录主要解决解释器、编译器、调试器、依赖管理器和构建工具的安装与验证。VS Code 的安装、插件和 Profile 配置属于 [开发工具中的 VS Code 课程](../../../工具分享/开发工具/VSCode/README.md)；语言语法放在 `Python` 与 `C_C++` 子目录。Windows 环境是基础课必修内容，Linux 两篇只在 FishROS 安装后发现缺项时选修。

## 统一学习逻辑

![编程语言与工程工具的分阶段学习路线](./images/03_programming_learning_stages.svg)

```text
第 1 层：先把工具装好并运行第一个单文件程序
第 2 层：专心学习语言语法
第 3 层：出现真实工程需求后，再学习依赖管理和构建系统
第 4 层：把已经会的知识迁移到 Linux 和 ROS 2
```

这四层解决不同问题。环境配置不提前展开 CMake 语法，语言基础也不承担操作系统教学。

## 本知识库采用的基准路线

| 系统与语言 | 基础学习阶段 | 工程阶段 | 选择原因 |
| --- | --- | --- | --- |
| Windows Python | 本机 Python + VS Code，不建虚拟环境 | 需要隔离项目依赖时使用 Miniconda/Conda | 先减少环境概念，后集中管理版本和依赖 |
| Windows C/C++ | Visual Studio C++ 工作负载提供 MSVC、Windows SDK 和构建组件；单文件使用 `cl.exe` | CMake Tools 生成规则，再由可用构建工具调用 MSVC | 一次图形化安装，减少新手手工配置工具和 PATH |
| Linux Python（选修） | FishROS 后先验证 `/usr/bin/python3`；缺失时再用 APT 补齐 | 与 ROS 2 共用系统 Python 和软件包 | FishROS 通常已准备主要环境，避免重复安装 |
| Linux C/C++（选修） | FishROS 后先验证 GCC/G++、GDB、CMake 和 Ninja；缺失时再补齐 | 普通 Linux C/C++ 或 ROS 2 C++ 的构建链 | 只处理缺项，不把兜底教程变成主线前置条件 |

基准路线不是唯一方案。其他项目可以使用 uv、pyenv、GCC、Clang 或不同 IDE；本知识库先保持一条能逐项验证的主线。

## 配置笔记与使用时机

| 顺序 | 笔记 | 使用阶段 |
| --- | --- | --- |
| 1 | [Windows Python 环境配置](./01_Windows_Python环境配置.md) | 第一次学习 Python 前 |
| 1.5 | [Windows Conda 环境管理](./01.5_Windows_Conda环境管理.md) | 完成 Python 基础，真实项目需要依赖隔离时 |
| 2 | [Windows C 和 C++ 环境配置](./02_Windows_C和C++环境配置.md) | 第一次学习 C/C++ 前；CMake 只安装验证 |
| 3（选修） | [Linux Python 环境检查与补齐](./03_Linux_Python环境配置.md) | FishROS 后 `python3` 检查失败，或未使用 FishROS 的普通 Ubuntu 环境 |
| 4（选修） | [Linux C 和 C++ 环境检查与补齐](./04_Linux_C和C++环境配置.md) | FishROS 后编译构建工具检查失败，或开发普通非 ROS Linux 项目 |

需要按场景整理 VS Code 扩展时，查看 [VS Code 插件配置](../../../工具分享/开发工具/VSCode/插件配置/README.md)；完整导入步骤见 [导入 VS Code 插件配置模板](../../../工具分享/开发工具/VSCode/03_VSCode插件配置模板导入.md)。

## 两条 Windows 主线

```text
Python：本机 Python → 5 个语法单元（10 节小课）→ [需要时] Conda → FishROS
        → [缺项时选修] Linux 系统 Python 检查与补齐

C++：安装 Visual Studio C++ 工作负载并用 cl.exe 验证 → 5 个语法单元（12 节小课）
     → 工程文件基础 → 声明与定义规则 → CMake → FishROS
     → [缺项时选修] Linux C/C++ 工具链检查与补齐
```

Windows C/C++ 环境由 Visual Studio 一次装齐 MSVC、Windows SDK、CMake 与 Ninja，但 12 节语法小课只直接使用 `cl.exe`。CMake 在读者已经理解源码、头文件、目标文件和多文件编译之后再系统讲解。

当前 FishROS 安装器会安装 ROS 2 Desktop，并补充 Python、colcon、rosdep 等 ROS 开发组件；APT 依赖通常会同时准备入门所需的主要编译构建环境。因此先完成 FishROS 安装与工具检查，检查通过就跳过两篇 Linux 环境笔记，只有缺项时才按对应选修文档补齐。
