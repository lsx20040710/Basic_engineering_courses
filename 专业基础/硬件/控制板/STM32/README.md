# STM32 学习入口

先会 C/C++ 的变量、判断、循环与函数，并会使用 VS Code。课程保持原 Windows 与 ST 扩展 3.x 条件，不因分层更换工具链。

| 分支 | 内容与终点 |
| --- | --- |
| [入门篇](./入门篇/README.md) | CubeMX、ST 官方扩展、编译组件与探针驱动的准备 |
| [进阶篇](./进阶篇/README.md) | 生成最小 CMake 工程、识别根目录、Build 与首次下载调试；分别记录编译和设备结果 |
| [DMF407 指南 V1.1](./参考资料/DMF407开发指南_V1.1.pdf) | 仅适用于相应板卡的可选资料，引脚和传统 MDK 操作不代替通用主线 |

没有板卡可以先理解工具职责并完成适用的构建检查，下载调试留待实际设备验证。GPIO、定时器、PWM 等连续 Markdown 课程仍待建设。

原开发方式视频保留：[VS Code](https://www.bilibili.com/video/BV1QfbpzGENy?vd_source=1258722847d668ee38ba5fdfaaa3d11b)、[CLion](https://www.bilibili.com/video/BV1pnjizYEAk?vd_source=1258722847d668ee38ba5fdfaaa3d11b)。CLion 尚无本地搭建课；视频界面差异按现行课的适用版本核对。
