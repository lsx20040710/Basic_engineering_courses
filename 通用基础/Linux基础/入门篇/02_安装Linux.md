# 安装 Linux

> 状态：草稿
> 篇章级别：入门篇
> 顺序编号：02
> 上一篇：[认识计算机、操作系统与 Linux](./01_认识计算机操作系统与Linux.md)
> 下一篇：[第一次使用 Linux 终端](./03_第一次使用Linux终端.md)
> 更新时间：2026-10-02
> 适用范围：Windows 10 或 Windows 11 用户选择 Linux 安装方式，并通过 WSL 2 安装 Ubuntu 24.04 LTS。

上一篇分清了 Windows、Linux、Ubuntu 和机器人程序的关系。现在要让电脑有一个可以执行 Linux 命令的地方，而现有 Windows 里的文件和软件仍要继续使用。

本篇主线是 **Windows + WSL 2 + Ubuntu 24.04 LTS**。完成后，你应能打开 Ubuntu、建立 Linux 账号，并分别确认 Ubuntu 的发行版本和 WSL 的运行版本。这里先使用少量安装与检查命令，不要求已经熟悉终端。

## 先决定 Ubuntu 放在哪里

| 方式 | 使用时是什么样子 | 这一步需要考虑什么 |
| --- | --- | --- |
| WSL 2 | 在 Windows 中打开 Ubuntu 终端，Windows 应用仍可使用 | 适合本课程入门；设备接入、网络和图形程序可能需要额外配置 |
| 普通虚拟机 | 在虚拟机软件中运行一套 Ubuntu，可带完整桌面 | 要分配处理器、内存和磁盘；设备连接经过虚拟机配置 |
| 原生安装 | 电脑直接启动 Ubuntu，也可设置 Windows/Ubuntu 双系统 | 涉及启动和磁盘分区，先备份已有文件，再按官方安装教程操作 |

WSL 2 使用真正的 Linux 内核和轻量虚拟机技术，不只是把 Linux 命令翻译成 Windows 命令。它适合先学习终端、软件管理和 ROS 2；后续若需要特定 USB 设备或部署到机器人，再根据设备条件处理。这里不展开双系统分区或虚拟机安装。

本课程固定 Ubuntu **24.04 LTS**，与 ROS 2 Jazzy 的官方 Ubuntu 软件包对应。LTS 表示长期支持版本，24.04 的标准支持期限到 2029 年 5 月；不同支持服务覆盖的软件和期限还要看官方说明。不要因为在线列表出现更新的 Ubuntu，就把本课程的版本随意换掉。

## 在 Windows 中检查并启动安装

先用鼠标打开 Windows“开始 → 设置 → 系统 → 关于”，查看 Windows 版本及操作系统内部版本。下面的简化安装命令适用于 Windows 11，或 Windows 10 版本 2004、内部版本 19041 及以上。旧版本使用文末的 WSL 手动安装说明，不能假定同一条命令处处可用。

可选快捷方式是按 `Win + R`，输入 `winver` 并确认，查看同样的版本信息。

接下来在开始菜单搜索 `PowerShell`，右键“Windows PowerShell”，选择“以管理员身份运行”，按系统提示确认。**以下两条命令输入在这个 Windows PowerShell 窗口中**，每次输入一条后按回车：

```powershell
wsl --list --online
```

它列出可以安装的发行版。看 `NAME` 列中是否有 `Ubuntu-24.04`，再执行：

```powershell
wsl --install -d Ubuntu-24.04
```

`-d` 后面指定发行版名称。下载、安装需要联网；按提示等待，要求重启时先保存工作并重启，再继续首次启动。新安装默认使用 WSL 2，稍后仍要实际检查。

下面的流程图把 Windows 中的安装与 Ubuntu 中的账号设置分开：

![WSL 安装 Ubuntu 的步骤与窗口分工](../images/02_wsl_ubuntu_install_flow_生成示意.png)

AI 生成教学示意，非实拍。

先完成 Windows 这一侧的 WSL 和发行版安装，才会进入 Ubuntu 的用户创建步骤；不要把 Ubuntu 的检查命令提前输入 PowerShell。

## 第一次进入 Ubuntu，创建的是 Linux 账号

安装后，在 Windows 开始菜单搜索并打开 `Ubuntu-24.04`。如果安装程序已经自动打开它，直接在那个窗口继续。

![Windows 开始菜单中的 WSL 入口示例](../images/02_wsl_start_menu_entry.png)

这张旧图只显示 Windows 开始菜单中的 `WSL` 入口，不是 `Ubuntu-24.04` 安装完成的证据。实际应搜索 `Ubuntu-24.04` 并打开目标应用；若只找到 WSL，在 PowerShell 用 `wsl --list --verbose` 核对安装项，再用 `wsl -d Ubuntu-24.04` 启动。以后使用不需要重复安装。

首次启动会解压、配置系统，并要求创建 Linux 用户名和密码。用户名可以用小写英文，例如 `learner`，但要以自己填写的名字为准。这个账号属于 Ubuntu，不必与 Windows 用户同名。

输入密码时通常不显示字符，也不显示星号；输入后按回车，再输入同一个密码确认。看到密码更新成功及类似 `用户名@计算机名:路径$` 的提示符，才表示可以继续输入 Linux 命令。

下面保留一份安装到首次启动的真实记录，重点看 `Ubuntu-24.04`、用户创建提示和最下面的 Linux 提示符：

![WSL 安装 Ubuntu 24.04 并创建 Linux 用户的记录](../images/02_wsl_ubuntu_24_04_install_and_first_start.png)

图中的用户名、Windows 路径、`(base)` 和其他发行版来自截图现场，不需要照抄或安装。最下面的路径是 `/mnt/c/Users/...`：这说明 Ubuntu 可能沿用了启动时的 Windows 工作目录，不能单凭打开成功就认定已经在 Linux 主目录。

## 回到 Linux 主目录，做第一次更新

现在在 **Ubuntu 窗口**中执行：

```bash
cd ~
pwd
```

`cd ~` 回到当前 Linux 用户的主目录，`pwd` 显示当前目录。预期类似：

```text
/home/learner
```

`learner` 换成你创建的用户名。以后项目优先放在这里，例如主目录里的 `ros2_ws`，因为 Linux 工具访问 Linux 文件系统通常比访问 `/mnt/c` 下的 Windows 文件更合适。本篇还不创建 ROS 2 工程。

然后依次执行：

```bash
sudo apt update
sudo apt upgrade
```

这里的 `sudo` 请求以管理权限执行后面的命令，可能要求输入刚才创建的 **Linux 密码**，输入时仍不会显示。`apt update` 更新可安装软件的索引；`apt upgrade` 再根据索引升级已安装的软件。

第二条命令如果列出需要变更的包并询问 `Do you want to continue? [Y/n]`，先读清单，接受这次更新再输入 `Y`。如果没有待更新软件，可能不会询问。出现下载失败或 `E:` 错误时，先按错误处理，不能把最后显示了提示符当成更新成功。

有些安装说明使用 `sudo apt full-upgrade`。它允许为完成依赖调整移除已安装的包，需要额外检查清单；本篇默认使用 `upgrade`。`-y` 会自动回答确认问题，因此这里保留人工确认。软件管理课会进一步解释这些区别。

## 两个“版本”分别检查

还在 Ubuntu 中，执行：

```bash
cat /etc/os-release
```

`cat` 显示文件内容。看其中的 `NAME` 和 `VERSION_ID`，本课程应满足：

```text
NAME="Ubuntu"
VERSION_ID="24.04"
```

其他行可以不同，`PRETTY_NAME` 中的 `24.04.x LTS` 末尾小版本也可能更新。`VERSION_ID` 判断的是 Ubuntu 发行版，不是 WSL 1 或 WSL 2。

现在输入：

```bash
exit
```

它结束当前 Shell 会话。再回到 **Windows PowerShell**，执行：

```powershell
wsl --list --verbose
```

预期示例：

```text
  NAME             STATE           VERSION
* Ubuntu-24.04     Stopped         2
```

重点是 `Ubuntu-24.04` 那一行的 `VERSION` 为 `2`。`Running` 或 `Stopped` 是当前运行状态，星号表示默认发行版，都不能代替版本判断。若该行确实是 `1`，先备份发行版中的重要文件，再按官方版本转换说明执行：

```powershell
wsl --set-version Ubuntu-24.04 2
```

转换完成后重新检查，不因名称带 `24.04` 就认为转换成功。

## 以后从哪个入口打开

在 Windows 开始菜单中打开 Ubuntu；也可以打开 Windows Terminal，点击顶部标签旁边的向下箭头，选择 `Ubuntu-24.04`。

![Windows Terminal 下拉菜单中的 Ubuntu 24.04 配置](../images/02_windows_terminal_ubuntu_profile.png)

图中的 `Ubuntu-24.04` 才是本课要选择的入口。上面的 PowerShell、Anaconda 等属于其他环境，不需要安装，也不应拿它们代替 Ubuntu。

可选命令方式是在 PowerShell 执行 `wsl -d Ubuntu-24.04`。指定 `-d` 可以避免电脑有多个发行版时进入另一个系统。

`exit` 只退出当前会话，不保证 Ubuntu 中所有后台程序已经停止。确实需要停止所有 WSL 发行版时，先保存文件、结束相关任务，再在 PowerShell 使用 `wsl --shutdown`；它会影响所有正在运行的 WSL 发行版。

## 安装结果不同，先依据哪条记录继续

| 实际现象 | 能说明什么 | 下一项检查 |
| --- | --- | --- |
| `wsl --install` 只显示帮助 | 这次没有按预期进入安装，可能已经有 WSL | 在 PowerShell 用 `wsl --list --verbose` 看已安装项，再对照在线列表选择 `Ubuntu-24.04` |
| 下载长期停在 `0.0%` | 下载步骤尚未完成 | 对照微软说明尝试 `wsl --install --web-download -d Ubuntu-24.04`，并检查实际网络错误 |
| 报内核、虚拟化或可选功能错误 | WSL 运行条件有一项未满足 | 保存完整错误码，按官方故障说明区分内核更新、功能启用与固件虚拟化；只有对应内核更新问题时再考虑 `wsl --update` |
| `pwd` 仍是 `/mnt/c/...` | 当前目录在 Windows 挂载路径 | 在 Ubuntu 执行 `cd ~`，再用 `pwd` 确认 |
| Ubuntu 版本不是 `24.04` | 进入或安装了另一发行版 | 用 PowerShell 列表核对名称，并用 `wsl -d Ubuntu-24.04` 进入目标；不删除已有发行版来凑结果 |

处理后重新执行刚才未通过的检查，判断范围仍是“Ubuntu 24.04 + WSL 2 可用”。这一步没有安装 ROS 2，也没有证明摄像头或 USB 设备已经能使用。

## 小练习：两条记录应该怎样读

不重新安装软件，只依据给定记录作答。若愿意在自己的电脑核对，PowerShell 只运行 `wsl --list --verbose`，Ubuntu 只运行 `cat /etc/os-release` 和 `pwd`，不修改配置。

1. PowerShell 的列表中 `Ubuntu-24.04` 一行显示 `VERSION 2`；Ubuntu 文件显示 `VERSION_ID="24.04"`。它们分别证明什么？
2. 同时看到 Ubuntu 提示符和 `pwd` 输出 `/mnt/c/Users/alex`。想把之后的练习放在 Linux 主目录，应该在哪个窗口输入什么，再观察什么？
3. 列表显示 `Stopped`，能否据此断定安装失败？

## 参考结果与解释

1. 第一条确认目标发行版采用 WSL 2；第二条确认该 Ubuntu 的发行版本为 24.04。两个版本各有自己的对象。
2. 在 Ubuntu 窗口执行 `cd ~`，再运行 `pwd`；应变成 `/home/自己的Linux用户名`。这只切换目录，不搬走原有文件。
3. 不能。`Stopped` 描述目前没有运行该发行版；从开始菜单或指定发行版命令启动后，再检查是否能进入 Ubuntu。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| 微软官方：安装 WSL | https://learn.microsoft.com/en-us/windows/wsl/install | 2026-07-28 | 核对系统要求、安装命令、重启和常见安装问题 |
| 微软官方：WSL 基本命令 | https://learn.microsoft.com/en-us/windows/wsl/basic-commands | 2026-07-14 | 核对发行版列表、版本检查、更新和关闭命令 |
| 微软官方：WSL 是什么 | https://learn.microsoft.com/en-us/windows/wsl/about | 2026-07-14 | 核对 WSL 2 的 Linux 内核和轻量虚拟化结构 |
| 微软官方：跨 Windows 与 Linux 文件系统工作 | https://learn.microsoft.com/en-us/windows/wsl/filesystems | 2026-07-14 | 核对 WSL 工程文件的推荐保存位置 |
| 微软官方：旧版 WSL 手动安装 | https://learn.microsoft.com/en-us/windows/wsl/install-manual | 2026-07-24 | 处理不支持当前简化安装命令的旧版 Windows |
| 微软官方：WSL 安装故障排除 | https://learn.microsoft.com/en-us/windows/wsl/troubleshooting#installation-issues | 2026-07-24 | 排查内核更新、Windows 功能和虚拟化错误 |
| Ubuntu 24.04 LTS 发行说明 | https://documentation.ubuntu.com/release-notes/24.04/ | 2026-07-28 | 核对 24.04 LTS 名称和标准安全维护期限 |
| Ubuntu 24.04 官方桌面安装教程 | https://documentation.ubuntu.com/desktop/en/24.04/tutorial/install-ubuntu-desktop/ | 2026-07-24 | 原生安装时核对启动盘、磁盘分区和安装向导 |
| Ubuntu 官方：在 WSL 2 中安装 Ubuntu | https://documentation.ubuntu.com/wsl/latest/guides/install-ubuntu-wsl2/ | 2026-07-17 | 交叉核对 Ubuntu 在 WSL 2 中的安装与首次启动流程 |

| Microsoft 官方固定源文 | [WSL 安装](https://github.com/MicrosoftDocs/WSL/blob/a1473a69d10c9eacdfe5e99f7496652795af28d9/WSL/install.md)、[命令](https://github.com/MicrosoftDocs/WSL/blob/a1473a69d10c9eacdfe5e99f7496652795af28d9/WSL/basic-commands.md)、[文件系统](https://github.com/MicrosoftDocs/WSL/blob/a1473a69d10c9eacdfe5e99f7496652795af28d9/WSL/filesystems.md) | 2026-10-02 核对 | 系统要求、指定发行版、WSL 版本与主目录建议；Windows 步骤未实测 |
| Ubuntu 24.04 软件包中的支持期限记录 | [distro-info-data（Noble）](https://packages.ubuntu.com/noble/distro-info-data)；`0.72-0ubuntu0.24.04.1` 的 `/usr/share/distro-info/ubuntu.csv` | 2026-10-02 本地核对 | Noble 的 `eol` 为 2029-05-31；发行说明页面未重新读取，原链接及日期保留 |
| Ubuntu 24.04 APT 本机手册 | `apt 2.8.3` 提供的 `apt(8)`；[APT 手册入口](https://manpages.ubuntu.com/manpages/noble/man8/apt.8.html) | 2026-10-02 核对 | 区分 upgrade、full-upgrade 与人工确认 |

## 下一篇

继续读 [第一次使用 Linux 终端](./03_第一次使用Linux终端.md)，系统学习终端、Shell、提示符和基础命令。

[番外：使用 VS Code 连接 WSL](../进阶篇/02.5_VSCode连接WSL使用.md) 是选修旁支。完成 VS Code 安装课后，需要用 Windows 中的 VS Code 打开 WSL 工程时再学习。
