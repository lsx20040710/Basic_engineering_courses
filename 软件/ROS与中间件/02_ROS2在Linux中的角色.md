# ROS 2 在 Linux 中的角色

> 状态：草稿
> 顺序编号：02
> 上一篇：[为什么机器人需要 ROS 2](./01_为什么机器人需要ROS2.md)
> 下一篇：[使用 FishROS 安装 ROS 2](./02.5_使用FishROS安装ROS2.md)
> 更新时间：2026-10-02
> 适用范围：分清硬件、Ubuntu、ROS 2、机器人程序和 Shell 环境，解释为什么加载环境后才能使用 `ros2` 命令。

上一课说，ROS 2 能帮助多个机器人程序协作。但它的名字里带着“操作系统”，安装它时却又要先有 Ubuntu。这两者到底谁负责什么？另外，教程常常让你先执行 `source`，这一步是否已经启动了机器人？

本篇把这些动作分开。先读 [为什么机器人需要 ROS 2](./01_为什么机器人需要ROS2.md)，并回想 [环境变量、source 与 bashrc](../Linux基础/06_Linux环境变量source与bashrc.md) 中“安装文件”和“当前 Shell 找得到文件”的区别。还没有安装 ROS 2 也可以读完；命令用来说明关系，实际验证留到下一课。

## Ubuntu 负责运行程序，ROS 2 帮程序协作

你执行一个程序时，Ubuntu 提供运行所需的操作系统服务：安排处理器时间、管理内存和文件，并通过驱动提供设备访问。ROS 2 安装在这个系统之中，机器人程序再使用 ROS 2 的库和接口完成协作。

先看图里 Ubuntu 与 ROS 2 所在的位置，再看机器人程序依赖哪些部分：

![硬件、Ubuntu、ROS 2 与机器人程序的职责关系](./images/02_ros2_linux_role.svg)

图表示各部分的职责，不是所有数据都必须经过图上每一层。例如，一个图像处理程序可以使用 ROS 2 收发图像，同时使用其他程序库完成识别。安装 ROS 2 没有替换 Ubuntu，也没有让底下的设备自动具有驱动。

ROS 2 全称中的 `Robot Operating System` 是项目名称。本课程使用的是 Ubuntu 上的 ROS 2 软件生态。ROS 2 也支持 Windows 等平台，但发行版、安装方式和平台支持程度各有条件，不能拿 Ubuntu 的命令直接照搬过去。后续主线固定为 **Ubuntu 24.04 LTS 与 ROS 2 Jazzy**。

## 为什么不能把 ROS 2 理解为一个命令

安装完以后，你可能最先看到 `ros2`。它像 Ubuntu 里的其他命令一样，是一个可以从终端使用的入口。但 ROS 2 并不只包含这个入口。

机器人程序需要的通信功能由程序库提供，例如 Python 程序使用 `rclpy`，C++ 程序使用 `rclcpp`。`ros2` 命令行工具可以启动已有程序，查看节点和话题；包、构建与启动工具负责组织工程。驱动、定位和可视化等功能还可以由其他 ROS 软件包提供。

因此，“`ros2` 能显示帮助”说明命令入口可以使用；它没有证明所有库、设备和应用都已准备好，更没有证明机器人已经在运行。

## 文件已经安装，为什么当前终端还找不到

在常规 Ubuntu APT 安装中，Jazzy 的主要文件放在 `/opt/ros/jazzy`。安装让这些文件留在磁盘上，但 Bash 找命令要查 `PATH`，程序找库和 ROS 包也需要相应路径。

ROS 2 提供 `setup.bash` 来准备这些环境设置：

```bash
source /opt/ros/jazzy/setup.bash
```

`source` 在当前 Shell 中执行这个脚本，让修改留在这个 Shell 的环境里。它不会重新安装 ROS 2，也不会启动摄像头、规划程序或演示节点。

如果已经完成下一课的安装，可以在 Ubuntu 终端依次观察：

```bash
ls /opt/ros
source /opt/ros/jazzy/setup.bash
command -v ros2
echo "$ROS_DISTRO"
```

第一条查看磁盘上有哪些发行版目录，第二条准备当前终端，后两条查看当前环境。常规安装后，应能找到 `/opt/ros/jazzy/bin/ros2`，发行版变量应为 `jazzy`。如果还没安装，找不到这个文件是符合当前进度的，不必在本课排查。

这组输出支持“文件存在、当前终端能找到入口”，还不能支持“节点已启动”。启动节点要另行执行对应程序，比如下一课会用到的 `ros2 run`。

## 新终端为什么又要准备一遍

Linux 课已经说明，环境变量有作用范围。你在一个终端中执行 `source`，不会自动改变另一个已经打开的终端。

常见 Ubuntu 交互式 Bash 会读取 `~/.bashrc`。如果其中配置了加载 ROS 2 的命令，新开的相应终端就能自动准备环境。FishROS 会协助配置这部分，但仍要检查实际输出；不是所有 Shell、所有启动方式都读取这份文件。

沿着一次常见使用过程看：

```text
打开 Ubuntu 交互式 Bash
    ↓
读取 ~/.bashrc（若配置了 ROS 2 加载命令）
    ↓
加载 /opt/ros/jazzy/setup.bash
    ↓
当前终端能找到 ROS 2 命令、库和包
    ↓
你执行 ros2 run 或其他启动命令
    ↓
相应程序运行，并创建节点
```

最后两步需要真正执行程序。前面的路径准备再完整，也不会替你完成它们。

## 小练习：一条记录能证明到哪里

下面都是给定记录，不要求现在安装或故意破坏环境。

1. `/opt/ros/jazzy/setup.bash` 存在，某个终端的 `command -v ros2` 却没有输出。应该优先检查加载环境，还是直接重复安装？这条记录是否证明节点在运行？
2. 执行 `source /opt/ros/jazzy/setup.bash` 后，`echo "$ROS_DISTRO"` 显示 `jazzy`，`ros2 --help` 正常显示。能否据此说摄像头节点已经启动？若另一终端仍找不到 `ros2`，这两份记录是否矛盾？

### 参考结果与解释

1. 先在同一终端加载环境，再查看命令路径。文件存在只能提供安装文件的线索，尚未证明安装完整，也未证明当前 Shell 已正确准备；没有节点运行的证据。重复安装不是这一现象对应的第一项检查。
2. 不能。记录证明该终端加载了 Jazzy 环境且命令入口能运行；还需要启动并检查具体节点。两份记录不矛盾，因为两个终端拥有各自的环境。给另一终端加载环境后，再做同样检查即可。

## 扩展资料

| 资料 | 获取位置 | 版本/日期 | 用途 |
| --- | --- | --- | --- |
| ROS 2 官方：About ROS | https://docs.ros.org/en/jazzy/About-ROS.html | Jazzy | ROS 2 软件生态与平台条件 |
| ROS 2 官方：Configuring environment | https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html | Jazzy；2026-10-02 核对源码 | 每个 Shell 的环境加载、变量与启动配置 |
| ROS 2 官方文档源码 | https://github.com/ros2/ros2_documentation/tree/6e2d9851eea0517139ee31828a5e7ff9e561b2be | `jazzy`，固定提交 | 核对文档版本；本篇分层图是原有示意图，不是安装截图 |

## 下一篇

继续读 [使用 FishROS 安装 ROS 2](./02.5_使用FishROS安装ROS2.md)。下一课把“安装、准备当前终端、运行程序”分别做到，并用输出判断每一步的结果。
