# Linux 环境变量、source 与 bashrc

> 状态：草稿
> 顺序编号：06
> 上一篇：[Linux 常用命令与安全操作](./05_Linux常用命令与安全操作.md)
> 下一篇：[在 Ubuntu 中安装、更新与卸载软件](./07_在Ubuntu中安装更新与卸载软件.md)
> 更新时间：2026-07-24
> 适用范围：理解环境变量、`PATH`、`export`、`source`、`setup.bash` 和 `~/.bashrc`，为进入 ROS 2 做最后一项 Linux 准备。

## 学习目标

读完本篇后，应能解释 Shell 怎样找到命令；能分清 `setup.bash` 和 `~/.bashrc`；能说明为什么执行 `source` 后只有当前终端生效。

## 前置知识

先读 [Linux 常用命令与安全操作](./05_Linux常用命令与安全操作.md)。上一篇已经能拆解命令和路径，本篇开始学习 Shell 运行命令时使用的配置数据。

## 为什么同一条命令在两个终端中结果不同

安装 ROS 2 后，一个终端可能能运行 `ros2`，新开的终端却提示 `command not found`；执行过 `source` 的窗口有效，关闭后又失效。程序文件没有消失，变化的是当前 Shell 保存的搜索路径和配置。

环境变量、`source` 和 `~/.bashrc` 就是为管理这些“当前终端应该到哪里找程序和软件包”的信息而存在。本篇先用普通练习变量观察生效范围，最后再把同一规律对应到 ROS 2。

## 环境变量是什么

进程 = 操作系统中正在运行的程序实例。

环境变量 = 进程保存的一组“名称—值”配置，子进程启动时会得到父进程环境的一份副本。

当前 Bash 本身是一个进程。它启动 `ls`、Python 或 `ros2` 时，这些程序会得到 Bash 传递的环境变量。

```bash
# 显示当前用户主目录变量。
echo "$HOME"

# 显示当前 Shell 使用的命令搜索路径。
echo "$PATH"

# 显示全部环境变量；输出较多，使用 less 分页查看。
printenv | less
```

变量名前的 `$` 表示读取变量值，例如 `$HOME` 会被 Bash 替换为 `/home/当前用户名`。

## `PATH` 决定怎样找到命令

`PATH` = Shell 查找命令时依次搜索的目录列表，Linux 中各目录用冒号 `:` 分隔。

输入 `ros2` 后，Bash 会在 `PATH` 的各目录中依次查找名为 `ros2` 的可执行程序。可以用下面的命令查看实际结果：

```bash
# 找到时显示程序路径，找不到时没有输出。
command -v ros2
```

程序文件已经存在于磁盘，但它所在目录没有进入当前 `PATH` 时，Bash 仍会提示 `command not found`。

## `export` 修改当前 Shell 环境

`export` = 在当前 Shell 中设置环境变量，并允许之后启动的子进程继承它。

```bash
# 设置一个只用于练习的环境变量。
export ROBOT_NAME="demo_robot"

# 读取并显示变量值。
echo "$ROBOT_NAME"
```

关闭当前终端后，这次设置随当前 Bash 进程结束。要让新终端重复设置，需要把命令写入 Shell 的启动配置文件。

## `source` 在当前 Shell 中执行脚本

脚本 = 保存多条 Shell 命令的文本文件。

`source` = 让当前 Shell 读取并执行脚本，使脚本中的环境变量修改保留在当前 Shell 中。

先用普通练习脚本观察效果，不要求当前电脑已经安装 ROS 2：

```bash
# 创建一个只设置练习变量的脚本。
echo 'export ROBOT_MODE="practice"' > ~/robot_env.sh

# 让当前 Bash 读取脚本，再检查变量。
source ~/robot_env.sh
echo "$ROBOT_MODE"
```

最后一条命令应输出：

```text
practice
```

`unset` = 删除当前 Shell 中指定的变量。下面再比较直接启动子 Bash 的结果：

```bash
# 清除当前 Shell 中的练习变量。
unset ROBOT_MODE

# 启动一个子 Bash 执行脚本。
bash ~/robot_env.sh

# 子 Bash 已结束，当前 Shell 中仍没有这个变量，因此输出空行。
echo "$ROBOT_MODE"
```

`bash ~/robot_env.sh` 会启动一个子 Bash；子 Bash 结束后，它对环境的修改不会返回当前 Bash，所以加载当前终端环境时使用 `source`。

## `setup.bash` 和 `~/.bashrc`

![新终端加载 ROS 2 环境的过程](images/06_ros2_environment_loading.svg)

| 文件 | 谁提供 | 作用 |
| --- | --- | --- |
| `/opt/ros/jazzy/setup.bash` | ROS 2 安装包 | 把 ROS 2 Jazzy 的程序、库和包路径加入当前 Shell 环境 |
| `~/.bashrc` | 当前用户维护 | Bash 打开常见交互终端时自动执行其中的命令 |

`~/.bashrc` 文件名前的 `.` 表示隐藏文件，可以用 `ls -la ~` 查看。

`setup.bash` 由 ROS 2 安装包提供。在完成 [使用 FishROS 安装 ROS 2](../ROS与中间件/02.5_使用FishROS安装ROS2.md) 之前，`/opt/ros/jazzy/setup.bash` 通常还不存在；本篇先理解职责，不提前执行 ROS 2 命令。

## 完成 FishROS 安装后再加载 ROS 2

完成 FishROS 安装后，先检查 Jazzy 的环境脚本：

```bash
ls -l /opt/ros/jazzy/setup.bash
```

只有这条命令显示文件信息时，才继续执行下面的加载命令；出现 `No such file or directory` 时应返回 FishROS 安装课检查安装结果，不要向 `~/.bashrc` 写入无效路径。

### 只让当前终端生效

确认文件存在后执行：

```bash
source /opt/ros/jazzy/setup.bash
```

这条命令只修改当前 Bash。关闭终端后，新终端不会继承这次修改。

### 让以后新开的 Bash 自动加载

FishROS 通常会自动配置 `~/.bashrc`。先同时确认环境脚本存在，并检查启动配置中是否已经有加载行：

```bash
# 再次确认准备写入的目标脚本确实存在。
ls -l /opt/ros/jazzy/setup.bash

# 检查是否已经存在指向同一环境脚本的加载配置。
grep -nF "/opt/ros/jazzy/setup.bash" ~/.bashrc
```

第一条命令必须显示文件信息。第二条命令已经显示包含该路径的加载行时，不要重复追加；第二条命令没有输出时，才执行：

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc

# 让当前已打开的终端立即重新读取配置。
source ~/.bashrc
```

`>>` 会追加内容，不会覆盖原文件。本系列参考环境固定使用 Ubuntu 24.04 LTS + ROS 2 Jazzy，因此这里检查并写入 `jazzy` 的实际路径。

## 从 Linux 过渡到 ROS 2

完成 FishROS 安装并加载 Jazzy 后，环境变化过程如下：

```text
ROS 2 Jazzy 文件安装到 /opt/ros/jazzy
             ↓
当前 Bash 尚未获得 ROS 2 的搜索路径
             ↓
source setup.bash 修改当前 Bash 环境
             ↓
PATH 等变量包含 ROS 2 对应路径
             ↓
Bash 能找到 ros2，ROS 2 工具能找到包和库
```

完成安装和 `source` 后，可以使用下面 3 条只读命令检查：

```bash
command -v ros2
printenv | grep -E '^ROS_(VERSION|DISTRO)='
ros2 --help
```

正确加载 Jazzy 后，`ROS_DISTRO` 应为 `jazzy`，`ROS_VERSION` 应为 `2`，`command -v ros2` 应输出 `/opt/ros/jazzy/bin/ros2`。如果尚未完成 FishROS 安装，本节只需读懂流程，不执行这些命令。

## 关键要点

`source` 会让脚本对环境变量的修改保留在当前 Shell；直接使用 `bash 脚本路径` 时，修改只存在于子 Bash。ROS 2 安装完成后，`setup.bash` 设置当前终端的 ROS 2 环境，`~/.bashrc` 可以让新 Bash 自动重复加载，但写入前必须确认脚本真实存在且没有重复加载行。

## 常见误区

误区：执行一次 `source` 后，所有终端永久生效。

判断：环境变量属于进程，新终端会启动新的 Bash；写入 `~/.bashrc` 后才能自动重复加载。

误区：`.bashrc` 是 ROS 2 专用文件。

判断：`.bashrc` 是用户的 Bash 配置文件，也可以包含别名、代理和其他环境设置。

误区：`ros2: command not found` 只能说明 ROS 2 没有安装。

判断：按“安装目录是否存在 → 当前终端是否 source → `PATH` 是否包含正确路径”的顺序检查。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| GNU Bash：Bash Startup Files | https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files | 2026-07-14 | 确认 Bash 何时读取 `~/.bashrc` |
| ROS 2 Jazzy：Configuring environment | https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html | 2026-07-16 | 确认 `source setup.bash`、写入 `~/.bashrc` 和环境变量检查方式 |

## 下一篇

继续读 [在 Ubuntu 中安装、更新与卸载软件](./07_在Ubuntu中安装更新与卸载软件.md)，完成进入 ROS 2 前最后一项 Linux 实际操作。
