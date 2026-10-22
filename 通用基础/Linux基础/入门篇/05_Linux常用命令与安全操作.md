# Linux 常用命令与安全操作

> 状态：草稿
> 篇章级别：入门篇
> 顺序编号：05
> 上一篇：[Linux 文件、目录与路径](./04_Linux文件目录与路径.md)
> 下一篇：[在 Ubuntu 中安装、更新与卸载软件](./07_在Ubuntu中安装更新与卸载软件.md)
> 更新时间：2026-10-02
> 适用范围：在自己的主目录中完成最小文件操作，读懂命令、选项和参数，并认识 `rm`、`sudo` 与 `apt` 的风险边界。

上一课已经会用路径指定目录。现在做一个小任务：在自己的主目录里写一份笔记，复制一份，再改名。通过比较操作前后的文件名和内容，你能确认每条命令改变了什么。

先完成 [Linux 文件、目录与路径](./04_Linux文件目录与路径.md)，会用 `pwd`、`ls` 和 `cd`。本课都在 Ubuntu 终端操作；个人文件练习不使用 `sudo`，系统软件命令先只读结构。

## 先给练习留一个确定的目录

先看目标是否已经存在：

```bash
ls ~/linux_practice
```

第一次可能显示 `No such file or directory`，表示还没有这个目录。如果已有内容，尤其是本课将用的 `note.txt`、`note_copy.txt`、`robot_note.txt`，不要覆盖；改用未占用的目录名，例如 `linux_practice_2`，并在后续所有路径中同步替换。

确认目标后，逐条执行：

```bash
mkdir -p ~/linux_practice
cd ~/linux_practice
pwd
```

`mkdir` 创建目录。`-p` 允许补齐缺少的父目录，目录已经存在时也不会因此报错，但不会清空已有内容。最后 `pwd` 应显示 `/home/自己的用户名/linux_practice`；`cd` 失败时先处理，不继续写文件。

## 一条命令中，选项和路径各管哪一部分

输入：

```bash
ls -l ~/linux_practice
```

`ls` 决定“列出目录内容”，`-l` 这个选项改变显示方式，后面的路径指定“列哪一个目录”。广义上它们都是传给命令的参数；阅读时分成命令名、选项、目标更容易核对。路径即使在行末，也决定实际操作对象。

## 从空文件到有文字的笔记

仍在练习目录中执行：

```bash
touch note.txt
ls -l note.txt
```

`touch` 在目标不存在时创建空文件；已经存在时通常更新文件时间，不会清空内容。确认这是自己的练习文件后，再执行：

```bash
echo "hello robot" > note.txt
cat note.txt
```

`>` 把左边命令的输出写到右边文件，**会覆盖原内容**，也能创建尚不存在的文件。`cat` 显示文件内容，预期为：

```text
hello robot
```

现在希望保留第一行并增加一行，使用 `>>`：

```bash
echo "status ready" >> note.txt
cat note.txt
```

`>>` 追加到末尾，预期两行：

```text
hello robot
status ready
```

这两种符号由 Shell 处理，分别决定输出去哪里，不是文字内容的一部分。不要把 `>` 用到已有配置文件上，期待它“只补一行”。

## 复制保留原文件，改名改变目标位置

确保两个目标名字尚未占用，再执行：

```bash
cp note.txt note_copy.txt
mv note_copy.txt robot_note.txt
ls
cat robot_note.txt
```

`cp` 从第一个路径复制到第二个路径，`note.txt` 仍在。这里复制的是单个文件；复制目录及其中内容要使用递归选项，例如 `cp -r 源目录 目标目录`，同样先确认目标。`mv` 把第二份文件改名为 `robot_note.txt`，原来的 `note_copy.txt` 不再存在；跨目录给目标路径时则是移动。

`ls` 应能看到 `note.txt` 和 `robot_note.txt`，`cat` 应显示刚才两行文字。若目标已存在，普通 `cp`、`mv` 可能覆盖它；需要交互确认时可用 `cp -i`、`mv -i`，出现覆盖询问后先读目标，输入 `n` 可拒绝。这不是在任何操作前都会出现的通用询问，仍要先检查名字。

下面的实际截图保留创建、写入、追加、复制与改名的输入，以及变化后的目录和文件内容：

![Ubuntu 中写笔记、追加文字、复制和改名的实际记录](../images/05_actual_file_operations.png)

图中最后没有 `note_copy.txt`，但还有 `note.txt`，这两处一起说明复制后只改了副本的名字。截图来自 Ubuntu 24.04 容器，不表示在 WSL 图形界面实测。

## 文字变多后，怎样查看与查找

在同一目录执行：

```bash
grep "robot" note.txt
```

`grep` 查找包含给定文字的行，本例预期只显示 `hello robot`。没有匹配时通常没有输出，不代表文件为空；可以用 `cat note.txt` 检查全部内容。

文件变长时，可用 `less note.txt` 分页查看：方向键滚动，按 `q` 退出回到提示符。如果精简系统没有 `less`，先用本课的 `cat` 查看短文件，安装方法留到软件管理课。

| 已出现的命令 | 你可以怎样检查结果 |
| --- | --- |
| `pwd`、`ls`、`cd` | 看当前路径与目录内容 |
| `mkdir`、`touch` | 用 `ls` 确认目录或文件 |
| `cat`、`less` | 查看文本内容 |
| `cp`、`mv` | 比较源名字、目标名字和内容 |
| `grep` | 看匹配的是哪一行 |
| `command -v` | 查询 Shell 会使用的命令入口 |

例如 `command -v ls` 通常显示程序路径；`command -v cd` 可能只显示 `cd`，因为它是 Bash 自己提供的内建命令，结果不总是磁盘文件路径。

不确定选项时可用 `ls --help`；要看本机手册可用 `man ls`，按 `q` 退出。有些最小系统未装手册，`man` 不存在不等于 `ls` 不存在。

## 删除前，先确认完整目标

完成练习后，若不需要副本，先运行：

```bash
ls -l ~/linux_practice/robot_note.txt
cat ~/linux_practice/robot_note.txt
```

确认是自己刚创建的副本，再执行：

```bash
rm ~/linux_practice/robot_note.txt
ls ~/linux_practice
```

`rm` 删除文件，通常不进入桌面回收站。列表中应该只剩本课的 `note.txt`；若还有原有内容，以实际目录为准，不额外清理。

认识选项但不在这里操作系统目录：`rm -r` 会递归处理目录及其内容，`rm -f` 跳过确认并忽略不存在目标等情况，不会凭空获得权限。组合 `rm -rf` 的影响取决于目标路径，不能因为教程里出现就直接复制执行。需要删除自己的目录时，先确认路径及全部内容；本课保留练习目录和原笔记即可。

## 为什么个人练习不加 sudo，装系统软件却会用它

普通用户可以管理自己有权限的文件；root 是 Linux 的系统管理账号，拥有广泛管理权限。`sudo` 按系统规则让后面的命令以另一个用户身份运行，默认通常是 root，因此常用于系统管理。

主目录里的本课练习一般不用 `sudo`。如果出现 `Permission denied`，先用 `pwd` 和 `ls -l` 核对目标位置与文件权限，不把所有失败都改成管理员执行。

只把需要的权限用于对应命令，称为**最小权限**。密码在终端提示出现时手动输入；不写入脚本、环境变量或 `echo 密码 | sudo -S`，也不为整个用户设置 `NOPASSWD: ALL` 来跳过所有确认。这些做法会扩大错误操作和其他程序取得管理权限的影响。

Ubuntu 里的系统软件常以**软件包**组织，包含程序、库和配置等；`apt` 根据软件仓库中的信息管理它们。下面只读命令结构，不要求现在安装 `tree`：

```bash
sudo apt update
sudo apt install tree
```

第一条更新“有哪些版本可以获取”的索引，第二条才安装具体的 `tree` 包。安装可能还要带上依赖的软件包，确认前要读清单；完整安装、更新和卸载会在本组最后一篇练习。

## 小练习：一次替换，再保留一次

在 Ubuntu 终端的本课练习目录中进行，先确认 `exercise.txt` 尚不存在；如已存在，改用另一个新名字。没有 Ubuntu 时直接预测下面的文件内容。

1. 依次执行 `echo "first" > exercise.txt`、`echo "second" > exercise.txt`、`echo "third" >> exercise.txt`，先预测再用 `cat exercise.txt` 核对。
2. 用本课学过的 `grep` 查找含 `third` 的行。为什么只有这一行，不能据此断定文件只有一行？
3. 复制为尚未占用的 `exercise_copy.txt`，再把副本改名为 `exercise_saved.txt`。最后哪些名字应存在？用 `ls` 检查。

恢复方法：确认这些都是自己的练习文件后，可以用 `rm exercise.txt exercise_saved.txt` 删除这两个目标，或保留它们；不要删除原笔记或整个主目录。

## 参考结果与解释

1. 最终两行是 `second`、`third`。第二次 `>` 覆盖第一行，最后 `>>` 追加。
2. 使用 `grep "third" exercise.txt`，输出 `third`。它只显示匹配行，全部内容仍需 `cat` 判断。
3. 执行 `cp exercise.txt exercise_copy.txt`，再执行 `mv exercise_copy.txt exercise_saved.txt`；应有 `exercise.txt` 和 `exercise_saved.txt`，没有 `exercise_copy.txt`。源文件不因复制而消失，改名作用在副本上。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| Ubuntu 官方命令行入门 | https://documentation.ubuntu.com/desktop/en/latest/tutorial/the-linux-command-line-for-beginners/ | 2026-07-14 | 学习创建、移动、复制、删除、手册页和 `sudo` |
| GNU Coreutils 官方手册 | https://www.gnu.org/software/coreutils/manual/coreutils.html | 2026-07-14 | 查询 `ls`、`cp`、`mv`、`rm` 等基础命令 |
| Ubuntu `sudo` 手册页 | https://manpages.ubuntu.com/manpages/noble/man8/sudo.8.html | 2026-07-17 | 核对 `sudo` 的权限提升作用和认证方式 |

| Canonical 官方固定源文 | [命令行入门](https://github.com/canonical/ubuntu-desktop-documentation/blob/b5b6f4305211682320d753af5dcf51bca1745eba/docs/tutorial/the-linux-command-line-for-beginners.md) | 2026-10-02 核对 | 终端、路径、文件操作；当前源文的 26.04 界面不当作本课 24.04 截图 |
| 本文实际终端截图 | Ubuntu 24.04.5 容器，Bash 5.2.21、APT 2.8.3；[配图来源与核验](../配图来源与核验.md) | 2026-10-02 截取 | 对照实际输入、输出和错误，不代表 Windows、WSL 或 ROS 2 实测 |

## 下一篇

继续 [在 Ubuntu 中安装、更新与卸载软件](./07_在Ubuntu中安装更新与卸载软件.md)，练习安装、验证和移除软件包。需要理解环境变量与 source 时，再选读 Linux 进阶篇。
