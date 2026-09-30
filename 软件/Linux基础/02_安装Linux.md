# 安装 Linux

> 状态：草稿
> 顺序编号：02
> 上一篇：[认识计算机、操作系统与 Linux](./01_认识计算机操作系统与Linux.md)
> 下一篇：[第一次使用 Linux 终端](./03_第一次使用Linux终端.md)
> 更新时间：2026-07-28
> 适用范围：Windows 10 或 Windows 11 用户选择 Linux 安装方式，并通过 WSL 2 安装 Ubuntu 24.04 LTS。

## 学习目标

读完本篇后，应能分清原生 Linux、WSL 2 和虚拟机，并能在 Windows 中完成 Ubuntu 24.04 LTS 的 WSL 2 安装与验证。

## 前置知识

先读 [认识计算机、操作系统与 Linux](./01_认识计算机操作系统与Linux.md)。上一篇已经说明 Ubuntu 是完整的 Linux 发行版，本篇选择它在电脑中的安装位置和运行方式。

## 为什么要先选择安装方式

Ubuntu 可以直接接管物理电脑，也可以运行在 Windows 提供的 WSL 2 或虚拟机中。三种方式看到的 Linux 命令相近，磁盘风险、硬件访问和日常启动方法却不同；没有先分清用途，就可能为了练习终端而改动磁盘分区，或在需要直接连接硬件时选到受限制的环境。

本篇先根据当前任务选择运行位置，再只展开适合 Windows 初学者的 WSL 2 主线。原生安装和虚拟机保留明确入口，不在一篇入门课中同时展开三套操作。

## 三种安装方式怎样选择

原生 Linux = 把 Ubuntu 直接安装到电脑硬盘，由电脑开机后直接运行；它可能独占硬盘，也可能与 Windows 组成双系统。

WSL = Windows Subsystem for Linux，Windows 提供的 Linux 运行环境。WSL 2 使用真正的 Linux 内核和 Windows 管理的轻量虚拟化环境，但不需要用户像 VirtualBox 一样创建和维护一台完整虚拟电脑。

虚拟机 = 使用 VirtualBox、VMware 等软件，在 Windows 中创建一台具有虚拟处理器、内存、硬盘和网卡的完整电脑，再在其中安装 Ubuntu。

| 安装方式 | Ubuntu 运行在哪里 | 主要优点 | 需要注意 | 适合场景 |
| --- | --- | --- | --- | --- |
| 原生 Linux | 直接运行在物理电脑上 | 直接使用硬件，系统行为最接近实际 Linux 机器人电脑 | 安装时涉及启动盘、磁盘分区和数据备份 | 专用机器人电脑、长期 Linux 主力机 |
| WSL 2 | 运行在 Windows 管理的 Linux 环境中 | 安装步骤少，可同时使用 Windows 和 Linux 命令行 | USB、相机、串口和部分网络场景可能需要额外配置 | Windows 初学者、ROS 2 学习、代码编译 |
| 虚拟机 | 运行在虚拟机软件创建的完整虚拟电脑中 | 与 Windows 隔离，可练习完整 Ubuntu 桌面 | 需要单独分配处理器、内存和磁盘空间 | Ubuntu 桌面练习、隔离测试 |

当前使用 Windows 学习 Linux 和 ROS 2，推荐先选 WSL 2；准备把电脑长期作为机器人主机并直接连接大量硬件时，再评估原生 Ubuntu。

原生安装步骤见 [Ubuntu 24.04 官方桌面安装教程](https://documentation.ubuntu.com/desktop/en/24.04/tutorial/install-ubuntu-desktop/)。该方式会操作启动盘和磁盘分区，开始前必须备份重要文件。

虚拟机软件的创建界面会随产品版本变化，本篇不固定 VMware 或 VirtualBox 的操作步骤。创建虚拟机并加载 Ubuntu 安装镜像后，仍按照上面的 Ubuntu 官方安装向导完成系统安装。

## WSL 2 安装 Ubuntu 24.04 LTS

LTS = Long Term Support，长期支持版本。Ubuntu 24.04 LTS 于 2024 年 4 月发布，标准安全维护持续到 2029 年 5 月 31 日。它在 WSL 在线列表中的发行版名称通常为 `Ubuntu-24.04`，安装前仍以 `wsl --list --online` 的实际输出为准。

下面的安装过程分为两个命令窗口：

| 窗口 | 提示符示例 | 在这里执行什么 |
| --- | --- | --- |
| Windows PowerShell | `PS C:\Users\user>` | `wsl --install`、`wsl --list` 等 Windows 管理命令 |
| Ubuntu 终端 | `user@computer:~$` | `sudo apt update` 等 Linux 命令 |

![使用 WSL 2 安装 Ubuntu 24.04 LTS 的流程](images/02_wsl_ubuntu_install_flow.svg)

### 第 1 步：确认 Windows 版本

`wsl --install` 要求 Windows 11，或 Windows 10 版本 2004 及以上且操作系统内部版本为 19041 及以上。

按 `Win + R`，输入 `winver` 并按回车，在弹出的窗口中查看版本。版本过旧时，先按照 [微软的旧版 WSL 手动安装说明](https://learn.microsoft.com/en-us/windows/wsl/install-manual) 处理。

### 第 2 步：以管理员身份打开 PowerShell

PowerShell = Windows 提供的命令行操作环境。打开开始菜单，搜索 `PowerShell`，右键选择“以管理员身份运行”；后面标注为“PowerShell”的命令都在这个窗口执行。

### 第 3 步：确认在线名称并开始安装

先在管理员 PowerShell 中查看当前可安装的发行版：

```powershell
wsl --list --online
```

在输出中确认存在 `Ubuntu-24.04`，再执行：

```powershell
wsl --install -d Ubuntu-24.04
```

这条命令会启用 WSL 所需的 Windows 功能，并下载、安装 Ubuntu 24.04 LTS。使用 `wsl --install` 新安装的发行版默认采用 WSL 2；只有系统明确要求重启时，才需要保存其他工作并重启 Windows。

### 第 4 步：第一次启动并创建 Linux 用户

安装命令没有自动进入 Ubuntu 时，在开始菜单打开“Ubuntu 24.04 LTS”；也可以在 PowerShell 中执行：

```powershell
wsl -d Ubuntu-24.04
```

![Windows 开始菜单中的 WSL 入口](images/02_wsl_start_menu_entry.png)

开始菜单中出现 `WSL` 时，点击它会进入当前默认的 WSL 发行版。为了确保第一次启动的是刚安装的版本，优先点击名称明确的“Ubuntu 24.04 LTS”，或执行上面的 `wsl -d Ubuntu-24.04`。

第一次启动会先解压系统文件，然后要求输入 Linux 用户名和密码。这个账户只属于当前 Ubuntu 发行版，可以与 Windows 用户名和密码不同；输入密码时终端不会显示字符，输入完成后直接按回车。

![在 PowerShell 中安装 Ubuntu 24.04 并首次创建 Linux 用户](images/02_wsl_ubuntu_24_04_install_and_first_start.png)

上图记录了一次实际操作：先在在线列表中确认 `Ubuntu-24.04`，再执行 `wsl --install -d Ubuntu-24.04`，安装后按提示创建 Linux 用户。列表里的 `Ubuntu-26.04` 只是另一项可选发行版，本课程实际安装和使用的仍是 `Ubuntu-24.04`。

看到类似下面的提示符，表示已经进入 Ubuntu：

```text
user@computer:~$
```

如果从 PowerShell 启动后看到的路径是 `/mnt/c/Users/<Windows用户名>`，表示 Ubuntu 继承了 PowerShell 当前所在的 Windows 目录，安装本身已经成功。先执行下面两条命令回到 Linux 主目录：

```bash
cd ~
pwd
```

`pwd` 输出应为 `/home/<Linux用户名>`。

### 第 5 步：更新 Ubuntu 软件包

APT = Ubuntu 用来查询、下载、安装和升级软件包的管理工具。软件包 = 按规定格式封装、可由系统安装和管理的软件文件集合。

确认当前窗口已经显示 Ubuntu 提示符，再执行：

```bash
# 更新可安装软件的索引。
sudo apt update

# 安装当前 Ubuntu 版本已经发布的软件包更新。
sudo apt full-upgrade -y
```

`sudo` = 以管理员权限执行后面的 Linux 命令。系统要求输入密码时，使用第 4 步创建的 Linux 密码；输入过程仍不会显示字符。

### 第 6 步：验证 Ubuntu 版本和 WSL 版本

先在 Ubuntu 终端中执行：

```bash
cat /etc/os-release
```

输出中的 `VERSION_ID` 应为 `"24.04"`；`VERSION` 可能显示当前点版本，例如 `24.04.4 LTS`。然后输入 `exit` 返回 PowerShell，再执行：

```powershell
wsl --list --verbose
```

在 `Ubuntu-24.04` 所在行检查 `VERSION` 列，值应为 `2`。这里的 `VERSION` 表示 WSL 架构版本，与 `/etc/os-release` 中的 Ubuntu `VERSION_ID` 不是同一个字段。如果值为 `1`，执行下面的转换命令，转换前先备份 Ubuntu 中的重要文件：

```powershell
wsl --set-version Ubuntu-24.04 2
```

### 第 7 步：以后怎样启动和退出

| 操作 | 执行位置 | 命令或入口 |
| --- | --- | --- |
| 启动 Ubuntu | Windows 开始菜单 | 打开“Ubuntu 24.04 LTS” |
| 启动指定发行版 | PowerShell | `wsl -d Ubuntu-24.04` |
| 退出当前 Ubuntu 终端 | Ubuntu 终端 | `exit` |
| 停止全部 WSL 发行版 | PowerShell | `wsl --shutdown` |

如果使用 Windows Terminal，也可以点击标签栏中 `+` 右侧的向下箭头，再点击已经安装的 Ubuntu 发行版：

![从 Windows Terminal 的配置文件列表启动 Ubuntu](images/02_windows_terminal_ubuntu_profile.png)

截图中的 Windows Terminal 已经列出 `Ubuntu-24.04`，点击它即可启动本篇安装的发行版。列表中暂时没有该入口时，仍可在 PowerShell 执行 `wsl -d Ubuntu-24.04` 启动。

在 Ubuntu 中学习 Linux 或建立 ROS 2 工程时，优先把文件放在 Linux 主目录，例如 `~/ros2_ws`。Windows 的 `C:` 盘会出现在 `/mnt/c`，但跨 Windows 与 Linux 文件系统频繁编译通常更慢。

## 安装失败时先检查这 3 项

1. 执行 `wsl --install` 只显示帮助：WSL 已经存在，执行 `wsl --list --online`，再执行 `wsl --install -d Ubuntu-24.04`。
2. 下载长时间停在 `0.0%`：在管理员 PowerShell 中执行 `wsl --install --web-download -d Ubuntu-24.04`。
3. 出现 WSL 内核或虚拟化错误：先执行 `wsl --update` 并重启 Windows，再按 [微软 WSL 安装故障排除](https://learn.microsoft.com/en-us/windows/wsl/troubleshooting#installation-issues) 检查 Windows 功能和处理器虚拟化设置。

## 关键要点

原生 Linux、WSL 2 和虚拟机都能运行 Ubuntu，但运行位置和硬件访问方式不同。Windows 初学者使用 `wsl --install -d Ubuntu-24.04` 可以保留 Windows，同时得到 Ubuntu 24.04 LTS 命令行环境。

## 常见误区

误区：在 Ubuntu 终端中输入 `wsl --install`。

判断：`wsl` 是 Windows 管理命令，安装和查看发行版时在 PowerShell 中执行。

误区：输入 Linux 密码时没有字符就是键盘失效。

判断：Linux 终端输入密码时默认不回显字符，输入完成后按回车即可。

误区：WSL 2 安装完成后，Windows 被替换成 Ubuntu。

判断：Windows 仍是当前电脑的操作系统，Ubuntu 作为 WSL 发行版在 Windows 管理的环境中运行。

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

## 下一篇

继续读 [第一次使用 Linux 终端](./03_第一次使用Linux终端.md)，系统学习终端、Shell、提示符和基础命令。

[番外：使用 VS Code 连接 WSL](./02.5_VSCode连接WSL使用.md) 是选修旁支。完成 VS Code 安装课后，需要用 Windows 中的 VS Code 打开 WSL 工程时再学习。
