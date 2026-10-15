# Linux 环境变量、source 与 bashrc

> 状态：草稿
> 篇章级别：进阶篇
> 顺序编号：06
> 上一篇：[Linux 常用命令与安全操作](../入门篇/05_Linux常用命令与安全操作.md)
> 下一篇：[ROS 2 学习入口](../../../专业基础/ROS与中间件/README.md)
> 更新时间：2026-10-02
> 适用范围：理解环境变量、`PATH`、`export`、`source`、`setup.bash` 和 `~/.bashrc`，为进入 ROS 2 做最后一项 Linux 准备。

上一课用 `command -v` 查看了命令入口。现在遇到另一个问题：软件文件明明在磁盘上，一个终端能运行，另一个却提示 `command not found`。为什么同一台电脑上的终端不一定知道同样的东西？

本篇接着 [Linux 常用命令与安全操作](../入门篇/05_Linux常用命令与安全操作.md)，需要会查看文件、使用 `echo`、理解 `>` 与 `>>`。先在 Ubuntu 的 Bash 中做一个普通文字变量实验，再解释 `source` 与 `.bashrc`；ROS 2 部分留到安装完成后使用。

## 先保存一个值，看它属于谁

下面使用未占用的练习变量名；如果自己的配置已经使用 `ROBOT_NAME`，换一个新名字并同步替换后续命令。在 Ubuntu 终端输入：

```bash
ROBOT_NAME="demo_robot"
echo "$ROBOT_NAME"
```

第一条把文字保存到名为 `ROBOT_NAME` 的 Shell 变量中，等号两边不加空格。第二条中的 `$ROBOT_NAME` 要求 Bash 取出变量值，预期显示：

```text
demo_robot
```

这里的 `$` 是取值写法，与提示符末尾表示输入位置的 `$` 作用不同。双引号让取出的内容保持为一段文字，含空格时也不会被拆开。

但这时用下面的命令查询，通常还没有输出：

```bash
printenv ROBOT_NAME
```

`printenv` 查看传给程序的**环境变量**。刚才只在当前 Bash 中保存值，还没有要求它交给随后启动的程序。现在执行：

```bash
export ROBOT_NAME
printenv ROBOT_NAME
```

`export` 把这个变量标为可传给后续程序的环境变量，第二条这时应显示 `demo_robot`。也可把保存与导出合写为 `export ROBOT_NAME="demo_robot"`。

运行中的程序实例叫**进程**。Bash 也是一个进程；它启动其他程序时，这些子进程取得当时环境的副本。之后子进程改自己的环境，不会把修改反写回父 Bash，也不会改到另一个已经打开的独立终端。

## 已有的 HOME 和 PATH 也用这个机制

先查看两个常见环境变量，不修改它们：

```bash
echo "$HOME"
echo "$PATH"
```

`HOME` 通常表示当前用户主目录。`PATH` 通常是一串用冒号 `:` 分隔的目录，例如：

```text
/usr/local/bin:/usr/bin:/bin
```

输入不带路径的外部命令时，Bash 会按照搜索规则到这些目录找程序；内建命令等有自己的查找规则，因此 `command -v` 也可能返回内建命令名称。直接给 `/usr/bin/某程序` 或 `./某程序` 这样的路径，则不靠 PATH 搜索同名文件。

这就区分了“程序是否安装”和“当前 Shell 是否能找到它”。出现 `command not found` 时，先核对名字，再看 `command -v` 和安装位置；不是一看到错误就重新安装。

希望分页查看环境时，可以在自己的终端运行 `printenv | less`，按 `q` 退出。竖线 `|` 把前一个命令的输出交给后一个命令；这里把环境列表交给分页查看器。完整列表可能含代理或凭据等私人配置，不把整份内容分享出去。本课更适合查询具体名字，例如 `printenv ROBOT_NAME`。

## 把一条设置放进文件，为什么运行方法会影响结果

我们想把环境设置保存下来，不每次重新手打。先用 `ls -l ~/robot_env.sh` 检查目标：没有这个文件时才按下面创建；如果已有自己的文件，改用一个未占用的练习名并同步替换路径。

```bash
echo 'export ROBOT_MODE="practice"' > ~/robot_env.sh
cat ~/robot_env.sh
```

这次用单引号把整条设置按文字写入文件，预期文件内容为：

```bash
export ROBOT_MODE="practice"
```

`.sh` 是常见 Shell 脚本后缀；真正决定执行动作的是文件中的命令，不是后缀本身。

先清除可能留在当前 Bash 中的同名变量，再让另一个 Bash 运行文件：

```bash
unset ROBOT_MODE
bash ~/robot_env.sh
echo "$ROBOT_MODE"
```

`unset` 移除当前 Shell 的变量。`bash 文件路径` 启动子 Bash 读取脚本；设置发生在那个子进程中，它结束后，当前 Bash 的变量仍没有被设置。因此最后的 `echo` 只输出空行。

现在我们需要改变的正是当前 Bash，改用：

```bash
source ~/robot_env.sh
echo "$ROBOT_MODE"
```

`source` 在当前 Shell 中读取并执行文件命令，预期显示 `practice`。它不启动一个负责这些设置的独立子 Bash，所以执行结束后，修改留在当前 Shell 中。

下面的真实 Ubuntu 24.04 记录先用 `bash`，再用 `source`，最后让子 Bash读取导出的值：

![bash 执行与 source 加载的环境变化对照](../images/06_actual_source_and_child.png)

空行与后面的 `practice` 来自相同脚本、不同执行方法。图中最后的 `bash -c 'printenv ROBOT_MODE'` 让一个子 Bash 执行引号中的命令；它也能读到 `practice`，因为 `export` 把当前值传给随后启动的程序。这不表示已打开的其他终端一起变化。

`source` 执行的是脚本里的全部命令，不只是读几项变量；只加载自己了解且来源可信的脚本。查看 `cat` 的内容与执行 `source` 是两个不同动作。

## 关闭后还想自动设置，需要启动配置

刚才的 `source` 留在当前进程中。独立新开的终端会启动新的 Shell，它从自己的父进程取得环境，不会自动读取另一个终端刚做的修改；从已设置的 Bash 启动子 Shell则可能继承这些值。

如果希望每次打开日常 Bash 终端时都执行同一条设置，可以放进用户的 `~/.bashrc`。点号开头使它默认隐藏，这是 Bash 的启动配置文件，不是 ROS 2 专用文件，也不是 ROS 2 安装目录。

通常的交互式、非登录 Bash 会读取 `.bashrc`；登录 Shell 的启动文件顺序不同，Ubuntu 的默认登录配置通常会进一步读取它。其他 Shell、非交互脚本或特意跳过配置的启动方式不能一概而论。修改磁盘上的 `.bashrc`，也不会立刻改动所有已经运行的进程。

本课不把练习变量写进真实 `.bashrc`。完成后可执行 `unset ROBOT_NAME ROBOT_MODE`，清除两个练习变量；确认 `~/robot_env.sh` 是自己创建的文件后，可保留或用 `rm ~/robot_env.sh` 删除。

## ROS 2 的 setup.bash 和个人 bashrc 各负责什么

后面的课程使用 **Ubuntu 24.04 + ROS 2 Jazzy**。ROS 2 安装包会提供 `/opt/ros/jazzy/setup.bash`，其中的命令把程序搜索路径和 ROS 环境信息配置到当前 Shell。

先看图中的手动加载与后续自动加载两条路线：

![当前 Bash 加载 ROS 2 与启动配置的关系](../images/06_ros2_environment_loading_生成示意.png)

AI 生成教学示意，非实拍。

这张图的前提是 ROS 2 已安装、当前 Bash 尚未加载环境，且新终端按正常交互式 Bash 配置启动。`source` 对当前 Bash 的影响还会被随后启动的子进程继承；图中“自动读取”不适用于所有 Shell 启动方式。

`setup.bash` 属于 ROS 2 的安装文件；`.bashrc` 属于用户的 Bash 设置，后者可以保存一条“加载前者”的命令。不要把两份文件混为一份。

## 以下只在 FishROS 安装完成后使用

现在尚未安装 ROS 2 时，读懂这节即可。完成 [使用 FishROS 安装 ROS 2](../../../专业基础/ROS与中间件/入门篇/02.5_使用FishROS安装ROS2.md) 后，再在 Ubuntu 中检查：

```bash
ls -l /opt/ros/jazzy/setup.bash
```

只有文件确实存在才继续；若是 `No such file or directory`，先回到安装课核对安装结果，不把无效路径写入 `.bashrc`。确认后可以只加载到当前 Bash：

```bash
source /opt/ros/jazzy/setup.bash
```

FishROS 可能已经配置自动加载，所以先检查再决定是否改文件：

```bash
grep -nF "/opt/ros/jazzy/setup.bash" ~/.bashrc
```

`-n` 显示行号，`-F` 按原样匹配这段路径。**匹配到路径不等于加载已经生效**：如果行首是 `#`，它是注释；若在条件语句里，还要看条件。先阅读匹配行及附近内容，确认是否已有有效的 `source /opt/ros/jazzy/setup.bash`。读文件报错也不能当作“没有匹配”。

已有有效加载行就不重复追加。没有有效配置、文件可正常读取、且没有另一个 ROS 发行版设置需要协调时，再备份。先用 `ls -l ~/.bashrc.before_ros2` 检查备份名未被占用；若已有这个备份，换一个未占用的名字并同步替换命令，不覆盖它。确认后执行：

```bash
cp ~/.bashrc ~/.bashrc.before_ros2
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

`>>` 追加加载行，最后重新读取配置，让当前 Bash 立即使用。每条单独执行；备份失败时先处理，不继续修改。若需撤销这次新增行，用熟悉的编辑器打开 `.bashrc`，只删除本次追加的加载行并保存；若期间没有其他配置变化，也可以用 `cp ~/.bashrc.before_ros2 ~/.bashrc` 从本次备份恢复。不要为了修改一行清空整个文件。删除加载行或恢复配置，不会自动清除当前 Bash 已经导出的值；结束当前会话后，从 Ubuntu 应用入口打开独立新终端，再核对自动加载情况。

随后用三条检查核对结果：

```bash
command -v ros2
printenv | grep -E '^ROS_(VERSION|DISTRO)='
ros2 --help
```

第二条先列出环境，再筛选以 `ROS_VERSION=` 或 `ROS_DISTRO=` 开头的行；`-E` 启用这里的表达式，`^` 表示行首，括号中的 `|` 表示两个名字择一，外面的竖线仍是管道。

本课程的常规 Jazzy 安装预期有：

```text
/opt/ros/jazzy/bin/ros2
ROS_VERSION=2
ROS_DISTRO=jazzy
```

两条变量行顺序可以不同。命令路径、环境值和帮助输出一起确认当前 Shell 能找到目标工具；若路径指向别的安装或变量不同，再核对实际加载脚本，而不是继续叠加多个发行版。

## 小练习：子进程的设置回不回来

使用本篇自己创建的 `~/robot_env.sh`，不改真实 `.bashrc`；没有 Ubuntu 时根据脚本的 `export ROBOT_MODE="practice"` 作答。

1. 当前 Bash 先执行 `export ROBOT_MODE="manual"`，再执行 `bash ~/robot_env.sh`，最后 `echo "$ROBOT_MODE"` 应显示什么？
2. 在同一个 Bash 改为执行 `source ~/robot_env.sh` 后，输出怎样变化？随后启动的子 Bash 能否继承这个值？
3. `.bashrc` 中只有 `# source /opt/ros/jazzy/setup.bash`，路径搜索能匹配到它。是否已经证明自动加载？

练习后执行 `unset ROBOT_MODE`，恢复当前 Shell 的练习变量。脚本的保留或删除按上文处理，不执行任何 ROS 2 安装或真实设备操作。

## 参考结果与解释

1. 显示 `manual`。子 Bash 把自己的副本改为 `practice`，没有反写当前 Bash。
2. 显示 `practice`，因为设置在当前 Bash 执行。脚本使用 `export`，后续启动的子进程会取得该值的副本；已运行的其他终端不因此同步。
3. 没有。`#` 开头表示注释，不会执行；匹配只证明文字存在，还要判断它是否是实际执行的加载行。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| GNU Bash：Bash Startup Files | https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files | 2026-07-14 | 确认 Bash 何时读取 `~/.bashrc` |
| ROS 2 Jazzy：Configuring environment | https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html | 2026-07-16 | 确认 `source setup.bash`、写入 `~/.bashrc` 和环境变量检查方式 |

| GNU Bash 5.2 本机参考手册 | Ubuntu 包 `bash-doc 5.2.21-2ubuntu4` 中的 `bashref.html`，6.2 Bash Startup Files；`help source`、`help export` | 2026-10-02 核对 | source 与 export 的进程范围、交互和登录启动差别 |
| ROS 2 Jazzy 官方固定源文 | [Configuring environment](https://github.com/ros2/ros2_documentation/blob/6e2d9851eea0517139ee31828a5e7ff9e561b2be/source/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.rst) | 2026-10-02 核对 | setup.bash、启动配置与环境检查；未在 ROS 2 安装环境实测 |
| 本文实际终端截图 | Ubuntu 24.04.5 容器，Bash 5.2.21、APT 2.8.3；[配图来源与核验](../配图来源与核验.md) | 2026-10-02 截取 | 对照实际输入、输出和错误，不代表 Windows、WSL 或 ROS 2 实测 |

## 下一步

环境变量与加载机制已经解释到这里。需要机器人软件时进入 [ROS 2 学习入口](../../../专业基础/ROS与中间件/README.md)；其他 Linux 任务回 [Linux 入口](../README.md)。ROS 2 的具体环境设置仍只在安装完成后使用。
