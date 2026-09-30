# ROS 2 在 Linux 中的角色

> 状态：草稿
> 顺序编号：02
> 上一篇：[为什么机器人需要 ROS 2](./01_为什么机器人需要ROS2.md)
> 下一篇：[使用 FishROS 安装 ROS 2](./02.5_使用FishROS安装ROS2.md)
> 更新时间：2026-07-24
> 适用范围：分清硬件、Ubuntu、ROS 2、机器人程序和 Shell 环境，解释为什么加载环境后才能使用 `ros2` 命令。

## 学习目标

读完本篇后，应能准确回答“ROS 2 是软件、环境还是系统”，能分清安装、加载环境和启动节点这 3 个不同动作。

## 前置知识

先读 [为什么机器人需要 ROS 2](./01_为什么机器人需要ROS2.md)。需要同时理解 [Linux 环境变量、source 与 bashrc](../Linux基础/06_Linux环境变量source与bashrc.md) 中的 `PATH`、`source` 和 `~/.bashrc`。

## 为什么“机器人操作系统”这个名称容易误导

看到 ROS 全称中的“Operating System”，初学者容易把 ROS 2、Ubuntu 和整台机器人当成同一层：以为安装 ROS 2 就替换了 Linux，或者执行一次 `source` 就已经启动了机器人程序。

这会把三个独立动作混在一起：把软件安装到磁盘、让当前终端找到软件、真正启动节点。本篇先确定 ROS 2 在 Linux 之上的位置，再逐项区分这三个动作。

## ROS 2 的准确角色

ROS 2 是一套安装在操作系统之上的机器人软件生态。它同时包含以下软件内容：

- 可执行程序，例如统一命令行入口 `ros2`。
- 程序库，例如供 C++ 和 Python 节点使用的客户端库。
- 通信与组织规则，例如节点、话题、服务和动作。
- 工程工具，例如构建、启动、记录和调试工具。
- 功能包，例如传感器驱动、机器人模型、导航和可视化工具。

Linux 或 Ubuntu 继续负责管理处理器、内存、文件、网络、权限和硬件设备。ROS 2 使用操作系统提供的这些基础能力来运行机器人程序。

![ROS 2 在 Linux 机器人电脑中的位置](images/02_ros2_linux_role.svg)

## 为什么名字中有“操作系统”

ROS = Robot Operating System，中文常译为机器人操作系统。

这个名称描述它为机器人软件提供了一套接近系统级的公共能力。实际安装时，ROS 2 需要 Linux、Windows 或 macOS 等操作系统承载；在常见 Ubuntu 机器人电脑中，它作为上层软件运行。

## “软件、环境、系统”怎样区分

| 说法 | 在这里的具体含义 | ROS 2 的关系 |
| --- | --- | --- |
| 软件 | 安装在磁盘上的程序、库、工具和数据 | ROS 2 本体属于软件生态 |
| Shell 环境 | 当前终端保存的路径、变量和发行版选择 | ROS 2 使用环境变量选择程序、库和包 |
| 操作系统 | 管理硬件和基础资源的系统 | Ubuntu 等操作系统承载 ROS 2 |
| 机器人系统 | 多个硬件和软件共同完成任务的整体 | ROS 2 可以组织其中的软件部分 |

因此可以完整回答：ROS 2 是机器人软件生态；使用它时需要配置当前 Shell 环境；它运行在 Ubuntu 等操作系统中，并参与组成完整机器人系统。

## 安装、加载环境、启动程序是 3 个动作

| 动作 | 发生什么 | 常见验证方式 |
| --- | --- | --- |
| 安装 ROS 2 | 程序、库和包写入 `/opt/ros/<发行版>/` | `ls /opt/ros` |
| 加载 ROS 2 环境 | 当前 Bash 得到对应发行版的搜索路径和变量 | `command -v ros2`、`echo $ROS_DISTRO` |
| 启动 ROS 2 节点 | 具体机器人程序开始运行并加入 ROS 图 | `ros2 node list` |

`source /opt/ros/jazzy/setup.bash` 只完成第 2 个动作。它不会自动启动相机、导航或控制节点。

## `ros2` 命令为什么需要加载环境

`ros2` = ROS 2 提供的统一命令行入口，用于运行节点、查看通信、调用服务、设置参数和启动系统。

系统安装的 ROS 2 文件通常位于 `/opt/ros/<发行版>/`。新 Bash 默认没有选择具体发行版，执行相应 `setup.bash` 后，当前 Shell 才得到 `ros2` 程序、库和包的搜索路径。

```bash
# 查看已安装的 ROS 2 发行版目录。
ls /opt/ros

# 本系列参考环境使用 ROS 2 Jazzy。
source /opt/ros/jazzy/setup.bash

# 查看 ros2 命令的实际位置。
command -v ros2

# 查看当前选择的 ROS 2 发行版。
echo "$ROS_DISTRO"
```

把 `source /opt/ros/jazzy/setup.bash` 写入 `~/.bashrc`，表示以后每次启动常见 Bash 终端时自动完成环境加载。它不会把 ROS 2 变成 Ubuntu 的一部分，也不会自动运行节点。

## 从终端到机器人功能的完整链路

```text
Ubuntu 启动 Bash
      ↓
Bash 读取 ~/.bashrc
      ↓
source 执行 ROS 2 的 setup.bash
      ↓
当前 Bash 找到 ros2 程序、库和包
      ↓
用户执行 ros2 run 或 ros2 launch
      ↓
具体 ROS 2 节点开始运行
```

## 关键要点

ROS 2 本体是软件生态，Shell 环境负责让当前终端找到正确的 ROS 2，Ubuntu 负责运行这些软件并管理计算机资源。安装、加载环境和启动节点分别对应文件存在、终端可用、功能运行。

## 常见误区

误区：`source setup.bash` 等于启动 ROS 2。

判断：它只修改当前 Shell 环境，节点仍需单独启动。

误区：每个 Linux 终端天然都能找到所有 ROS 2 版本。

判断：当前终端通过环境变量选择具体发行版和工作空间。

误区：`ros2` 命令就是整个 ROS 2。

判断：`ros2` 是统一命令行入口，ROS 2 还包含程序库、通信规则、工具和功能包。

## 扩展资料

| 资料 | 获取位置 | 版本/日期 | 用途 |
| --- | --- | --- | --- |
| ROS 2 官方：About ROS | https://docs.ros.org/en/jazzy/About-ROS.html | Jazzy，2026-07-16 查询 | 核对 ROS 2 软件生态的组成 |
| ROS 2 官方：Configuring environment | https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html | Jazzy，2026-07-16 查询 | 核对 `source setup.bash`、环境变量和 `~/.bashrc` |

## 下一篇

继续读 [使用 FishROS 安装 ROS 2](./02.5_使用FishROS安装ROS2.md)，按照本系列参考环境安装 ROS 2 Jazzy Desktop，并完成环境加载和最小通信测试。
