# STM32 控制板

本文件夹保存 STM32 的通用开发指南、开发环境搭建教程和后续外设学习笔记。通用内容直接放在当前目录；某块开发板特有的引脚、原理图和问题记录放入对应开发板的子目录。

## 当前内容

| 内容 | 用途 |
| --- | --- |
| [DMF407 开发指南 V1.1（专用可选资料）](./DMF407开发指南_V1.1.pdf) | 仅供 DMF407 开发板学习 GPIO、定时器、串口等传统开发流程；不是通用 STM32 学习主线，具体引脚以该开发板资料为准 |
| [STM32CubeMX 与 VS Code 开发环境搭建](./01_STM32CubeMX与VSCode开发环境搭建.md) | 安装 ST 官方 VS Code 扩展，打开并识别实际 STM32 工程根目录，再完成编译与调试入口检查 |

## 开发方式入口

### MDK-ARM（MDK5 / Keil）

使用 DMF407 开发板、需要跟随其传统教程或维护对应 MDK 工程时，可以阅读 [DMF407 开发指南 V1.1（专用可选资料）](./DMF407开发指南_V1.1.pdf)。使用其他控制板时，不要直接套用其中的引脚和下载设置。

### STM32CubeMX + VS Code

这是本目录当前维护的主要开发方式。VS Code 必须把实际 STM32 工程根目录作为工作区文件夹，完整步骤见 [STM32CubeMX 与 VS Code 开发环境搭建](./01_STM32CubeMX与VSCode开发环境搭建.md)。

![STM32CubeMX 与 VS Code 开发流程](./images/01_stm32_cubemx_vscode_workflow.svg)

视频教程：[爽！手把手教你用 VSCode 开发 STM32【大人，时代变啦！！！】](https://www.bilibili.com/video/BV1QfbpzGENy?vd_source=1258722847d668ee38ba5fdfaaa3d11b)

视频中的扩展界面可能与当前版本不同；安装和工程导入步骤以本地教程引用的 本篇适用版本的 ST 官方文档为准。

### STM32CubeMX + CLion

本目录暂未编写 CLion 搭建教程，先参考下面的视频：

视频教程：[爽！手把手教你用 CLion 开发 STM32【大人，时代变啦！！！】](https://www.bilibili.com/video/BV1pnjizYEAk?vd_source=1258722847d668ee38ba5fdfaaa3d11b)
