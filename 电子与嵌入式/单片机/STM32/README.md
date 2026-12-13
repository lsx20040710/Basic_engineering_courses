# STM32

**专业方向**　这里用 Windows、VS Code 和 ST 扩展 3.x，带你从安装工具走到第一次构建。先掌握 [C/C++ 的变量、判断、循环和函数](../../../计算机与软件/编程基础/C_C++/README.md)，并熟悉 [VS Code 基本操作](../../../计算机与软件/开发工具/VSCode/README.md)。

## 准备工具

**入门篇**　第一次搭建开发环境，先读 [STM32 开发工具安装](./入门篇/01_STM32开发工具安装.md)。对照 CubeMX、ST 官方扩展、编译组件和探针驱动的用途，检查电脑上还缺哪一项。

## 构建与调试

**进阶篇**　工具装好后，读[生成 STM32 工程与首次构建调试](./进阶篇/02_生成工程与首次构建调试.md)。从最小 CMake 工程开始，在电脑上确认工程根目录和构建结果。有板卡和调试器后，再验证下载、运行和调试。

## 板卡和工具参考

- [DMF407 开发指南 V1.1](./参考资料/DMF407开发指南_V1.1.pdf) 供对应板卡查阅，引脚和传统 MDK 操作仅适用于相应条件。
- 开发方式参考视频包括 [VS Code](https://www.bilibili.com/video/BV1QfbpzGENy?vd_source=1258722847d668ee38ba5fdfaaa3d11b) 和 [CLion](https://www.bilibili.com/video/BV1pnjizYEAk?vd_source=1258722847d668ee38ba5fdfaaa3d11b)。当前分步教学使用 VS Code，界面有差异时以各篇注明的版本为准。

GPIO、定时器和 PWM 等外设课程仍在规划中。
