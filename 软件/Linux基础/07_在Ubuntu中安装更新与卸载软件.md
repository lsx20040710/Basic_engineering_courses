# 在 Ubuntu 中安装、更新与卸载软件

> 状态：草稿
> 顺序编号：07
> 上一篇：[Linux 环境变量、source 与 bashrc](./06_Linux环境变量source与bashrc.md)
> 下一篇：[为什么机器人需要 ROS 2](../ROS与中间件/01_为什么机器人需要ROS2.md)
> 更新时间：2026-10-02
> 适用范围：Ubuntu 桌面、Ubuntu Server 和 WSL 中的 Ubuntu；以命令行软件包管理为主。

前面已经会找路径、执行命令、查看环境。现在需要一个新的工具时，怎样知道安装了什么、它是否能运行，以及以后该从哪里卸载？只下载一个文件，或者只看到一段“完成”提示，都不足以回答这些问题。

本篇接着 [Linux 环境变量、source 与 bashrc](./06_Linux环境变量source与bashrc.md)，在 Ubuntu 终端练习 **APT** 软件包管理。主例使用查看系统任务的 `htop`；Ubuntu Desktop、Server 和 WSL Ubuntu 都可使用这条 APT 路线，不需要先安装 ROS 2。

## 安装程序时，还可能需要别的软件

`htop` 不只是一串源代码，它要以可运行文件、相关资料和版本信息安装到系统中。Ubuntu 把这些内容组织成**软件包**。某个包还需要别的库或程序才能工作，这种关系叫**依赖**。

APT 根据配置的**软件源**获取这些包；软件源是提供可用软件包及版本信息的仓库。它在本机保存索引，记录有哪些包和版本，安装时再下载实际内容并处理依赖。所以“更新索引”和“更新已装的软件”是两步。

先看流程图中索引与程序安装的位置：

![APT 从软件源、索引到安装与卸载的流程](./images/07_ubuntu_software_lifecycle.svg)

`update` 改变索引，`install` 改变实际安装状态；查询、验证和卸载各自还有独立结果，不只看最后一个提示符。

## 先更新索引，再确认包的名字

在 Ubuntu 终端执行：

```bash
sudo apt update
```

输入 Linux 密码时不显示字符。正常完成会看到软件源获取记录及索引读取结果；若出现 `Failed to fetch`、`E:`，或者提示部分索引失败并沿用旧文件，先处理对应源和网络问题，不能仅凭最后显示可升级数量就认定所有源已更新。

然后查询：

```bash
apt search htop
apt show htop
```

`search` 在包名和描述中搜索，结果可能不止一个；`show` 查看指定包的细节。核对 `Package: htop`，再看 `Version`、`Depends`、下载大小与安装后占用空间，确认这就是要装的工具。版本和依赖随软件源变化，不按截图中的数字强行匹配。

查询可使用当前缓存索引，不加 `sudo`；索引很久没更新时，查询到的信息也可能较旧，这就是本例先执行 `update` 的原因。

## 看清变更清单，再安装

执行：

```bash
sudo apt install htop
```

APT 可能列出新增包、升级包、删除包、下载量和占用空间，再询问 `Do you want to continue? [Y/n]`。先看计划是否与本次安装对应；接受时输入 `Y`，不接受时输入 `n`。若包已经是最新版本，可能不再询问，也不会重复新增一份。

没有加 `-y`，就是保留这次人工阅读确认。它不是解决报错的选项，不应在不明白清单时用来跳过步骤。

## 文件存在、包已安装和命令能运行分别检查

安装完成后执行：

```bash
command -v htop
htop --version
apt list --installed htop
```

常规 APT 安装的第一条通常返回 `/usr/bin/htop`，第二条显示版本，第三条列出带 `[installed]` 标记的包记录。它们分别确认当前 Shell 找到的入口、实际能启动的程序和 APT 管理的安装状态。

下面是 Ubuntu 24.04 容器中实际安装 `htop` 后取得的记录：

![实际查询 htop 包、程序路径、版本与安装状态](./images/07_actual_package_verification.png)

图中提示符为 `root`，因为它来自隔离验证容器；本课个人 Ubuntu 中仍按前文使用普通账号和 `sudo`。图中 Bash 为 5.2、APT 为 2.8，`htop` 版本只表示这份记录，不要求你的软件源提供完全相同的小版本。

想使用时可直接输入 `htop`，看到任务列表后按 `q` 退出。不需要为了证明安装成功一直运行它。

## 更新已有软件，仍要分成索引与升级

准备升级时，先保存正在进行的工作，依次执行：

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade
```

第二条只读查看可以升级的包，第三条才真正升级。`upgrade` 在当前发行版内更新软件，必要时可安装新依赖，但不移除已有包；需要移除包才能完成的更新可能被保留。`full-upgrade` 则允许必要的移除，使用前更要核对清单。

这些命令不会把 Ubuntu 24.04 自动升级为下一发行版本。运行中的机器人任务不要一边工作一边盲目升级关键依赖；先记录相关版本并安排验证，避免软件变化影响当前任务。这里不要求为了练习执行一次整机升级，读懂清单即可。

## 卸载：程序、系统配置和个人文件分别考虑

如果 `htop` 是自己为本课新装、之后不需要的工具，可以卸载。若原本就在使用，保留它，用后面的给定记录完成练习即可。

只移除包的程序等内容，通常保留包管理的系统配置：

```bash
sudo apt remove htop
```

如果希望连包管理的残留配置一起清理，可以选择：

```bash
sudo apt purge htop
```

这两种按目的选用；也可以在 `remove` 后再 `purge` 处理残留配置。它们通常不会删除主目录中的个人配置或项目文件；某个包本身没有此类系统配置时，差别也可能不明显。

删除包后，再用：

```bash
apt list --installed htop
hash -r
command -v htop
```

第一条不应再列出它的已安装记录。Bash 可能还缓存着此前找到的命令路径，`hash -r` 清除这个查找缓存，再让 `command -v` 重新查找；它不删除程序或个人文件。当前环境没有其他同名程序时，最后一条通常没有输出。若仍有路径，先看是否是另一种方式安装的程序，不把 APT 卸载成功等同于“所有来源的同名工具都消失”。

下面的真实记录先卸载，再比较缓存路径与文件是否存在：

![卸载后 Bash 保留旧命令路径以及清除缓存后的对照](./images/07_actual_cached_lookup.png)

图中首次查询还返回 `/usr/bin/htop`，但 `ls -l` 已显示文件不存在；执行 `hash -r` 后查询才没有输出。这份 Ubuntu 24.04 容器记录解释了为什么只凭一个路径不能判定卸载失败。普通用户仍按上文使用 `sudo`。

一些包原来作为依赖自动安装，后来不再被已装包需要。先预览：

```bash
sudo apt autoremove --dry-run
```

`--dry-run` 只显示计划，不执行删除。确认清单里没有自己还要使用的工具后，才考虑实际运行 `sudo apt autoremove`；本课不要求清理其他依赖。

## 本地 deb 文件也能交给 APT，但先确认系统和文件

Ubuntu 软件不一定都直接从软件源找到，也可能从厂商下载 `.deb` 安装包。原生 Ubuntu Desktop 中安装 Linux 版 VS Code 是一个例子；**WSL 中使用 Windows VS Code 的读者仍按前面的连接番外，不为了这段示例再装 Linux 桌面版 VS Code。**

只有实际需要本地包时再操作。先确认厂商来源、适用 Ubuntu 版本和处理器架构。用终端进入这个文件真实所在的目录；桌面浏览器下载目录常见是 `~/Downloads`，但 WSL 不保证有这个目录，Windows 下载文件也可能在 `/mnt/c/Users/.../Downloads`。占位路径必须按自己的位置替换。

以实际已下载的 `code_*.deb` 为例，在对应目录先运行：

```bash
ls code_*.deb
```

星号 `*` 匹配文件名中任意一段文字。只有确认匹配到**一个**准备安装的文件，才继续：

```bash
dpkg-deb -f ./code_*.deb Package Version
sudo apt install ./code_*.deb
```

第一条读取包内部的真实包名和版本；第二条的 `./` 指明这是当前目录的本地文件，APT 同时处理依赖。若有多份匹配，改用完整且明确的文件名分别核对，不把它们全交给安装命令。

卸载时用内部包名，例如 `sudo apt remove code`，不是安装包文件名。删除下载的 `.deb` 文件只删除安装材料，不会卸载已经装到系统中的程序。本段不用下载或安装来完成本课练习。

## 不同方式装的程序，找回对应的管理入口

| 安装来源 | 常见管理方式 | 判断边界 |
| --- | --- | --- |
| APT 软件源或交给 APT 的本地 `.deb` | `apt install/remove/purge` | 使用包名管理 |
| Snap | `snap install/list/remove` | 属于 Snap 记录，需要可用的 Snap 服务 |
| Python 的 pip | 在对应环境用 `python -m pip list` 查看、`python -m pip uninstall 包名` 卸载 | 项目 `.venv` 等隔离环境按语言课程安排；不拿 APT 删除另一环境的依赖 |
| 压缩包、AppImage、手工编译 | 按发行说明及实际目录管理 | 删除程序文件不必然清除配置或启动项 |
| 厂商脚本 | 查看脚本及厂商说明 | 没有一种通用卸载命令适用于所有脚本 |

例如在 **Snap 服务已可用**的 Ubuntu 环境，可用 `snap find vlc` 查找、`sudo snap install vlc` 安装、`snap list` 查看、`sudo snap remove vlc` 卸载。它是另一种管理路线，不是本课的第二个必装软件；精简 WSL 或容器不能默认已有可运行的 Snap 服务。

AppImage 通常以单个可执行文件提供；删除这个文件会移除程序本体，但快捷方式和个人配置仍可能存在。

看到网上的下载脚本时，也先判断它将使用哪种安装方式。不要把未经阅读的 `curl ... | bash` 当作所有软件的统一安装入口；脚本的维护和卸载方法要回到其来源说明。

## 当前命令究竟来自哪个包

在日常排查里，命令名、文件路径、软件包名不一定相同。先找入口，再查包记录，例如：

```bash
command -v python3
dpkg -S "$(command -v python3)"
```

`$(...)` 先执行括号里的命令，再把它的输出放到外面的命令中；双引号把路径保持为一个参数。这里查询“哪个已登记的 deb 包提供了这个路径”。只有第一条确实返回文件路径时才继续，内建命令或空结果不适合这种查询。

如果入口属于手工安装、另一个 Python 环境或不同管理方式，`dpkg -S` 可能找不到；这不证明程序不存在。符号链接是指向另一个路径的文件入口，也可能让入口路径与真实执行文件不同，应保留路径及错误记录，再按实际安装方式核对。这里只用于识别来源，不要求卸载系统 Python。

## 失败时，先找正在失败的那一步

| 错误或现象 | 先取哪条证据 | 下一步怎样分情况 |
| --- | --- | --- |
| `Unable to locate package` | 请求的完整包名、`apt update` 的结果 | 先核对拼写与索引，再确认当前 Ubuntu 版本的软件源是否提供这个包 |
| `Temporary failure resolving` | 失败主机名与解析错误 | 检查网络及名称解析；不要把某个源解析失败直接改成所有软件重装 |
| `Could not get lock` | 提示占锁的进程和是否正在更新 | 等待相关管理任务结束；不要直接删除锁文件或终止不明任务 |
| `Permission denied` | 哪个系统路径没有写权限，当前使用哪个用户 | 若确实是在安装系统包，核对是否按步骤使用 `sudo`；不对个人文件操作一律提升权限 |
| `Unmet dependencies` | 哪个包要求哪个依赖，是否混用了发行版或来源 | 先核对来源与版本，再预览修复计划，避免盲目接受删除 |
| 包已安装，命令仍找不到 | `apt list --installed`、`command -v`、当前环境 | 区分包安装、命令名称与 PATH，而不是重复安装全部软件 |

需要处理确实存在的损坏依赖时，可以先运行只预览的 `apt --fix-broken --simulate install`，读清它建议安装或移除什么；原因和清单确认后，再考虑 `sudo apt --fix-broken install`。修复命令不保证按自己的预想处理所有问题，完成后还要回到原来的安装或运行检查。

## 小练习：安装和卸载分别需要哪些证据

优先用给定记录作答，无需升级整机或卸载原有软件。若 `htop` 是为本课新装的，也可在自己的 Ubuntu 中核对查询命令；练习不改配置。

1. 记录 A：`apt update` 完成并显示“3 packages can be upgraded”；尚未执行 `upgrade`。是否已证明这三个包升级完成？
2. 记录 B：`command -v htop` 返回 `/usr/bin/htop`，`htop --version` 显示版本，`apt list --installed htop` 显示 `[installed]`。这三项分别补上什么证据？
3. 记录 C：执行 `apt remove htop` 后，APT 不再列出已安装的 `htop`，但主目录中还有自己的配置文件。卸载是否必然失败？若还有同名命令路径，应先检查哪里？

只为本课新装的工具，可按上文选择保留或 `remove`；需要再用时可通过同一包名重新安装。不执行练习范围外的 `autoremove`，也不删除个人配置来追求空目录。

## 参考结果与解释

1. 没有。`update` 更新索引并发现可升级版本；程序升级还需要后续的 `upgrade`。
2. 依次确认当前 Shell 找到入口、入口对应程序可以运行、APT 管理的包已安装。查询到版本存在于软件源不能代替这些检查。
3. 不必然失败。包管理卸载通常不清除主目录中的个人配置；若命令仍存在，先看 `command -v` 返回的路径与安装来源，区分另一份程序和刚卸载的包。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| Ubuntu 官方：Install and manage packages | https://ubuntu.com/server/docs/how-to/software/package-management/ | 2026-07-16 | 核对 `apt update`、`install`、`remove`、`purge` 和 `upgrade` |
| Ubuntu 官方：Managing your software | https://documentation.ubuntu.com/server/tutorial/managing-software/ | 2026-07-16 | 理解 APT 软件包、依赖和 `autoremove` |
| Snap 官方入门文档 | https://snapcraft.io/docs/tutorials/get-started/ | 2026-07-16 | 查询 Snap 的查找、安装、列表和卸载命令 |

| Canonical 官方固定源文 | [软件包管理](https://github.com/canonical/ubuntu-server-documentation/blob/3238607359310a573aca203209e86362003f8754/docs/how-to/software/package-management.md)、[软件管理入门](https://github.com/canonical/ubuntu-server-documentation/blob/3238607359310a573aca203209e86362003f8754/docs/tutorial/managing-software.md) | 2026-10-02 核对 | 索引、安装、升级、移除和依赖；源文 26.04 示例不替换本课 24.04 条件 |
| Ubuntu 24.04 本机 APT 与 Bash 手册 | `apt 2.8.3` 的 `apt(8)`；GNU `bash-doc 5.2.21-2ubuntu4` 的命令查找与 hash 章节 | 2026-10-02 核对 | upgrade/full-upgrade、配置保留和 Bash 命令缓存 |
| 本文实际终端截图 | Ubuntu 24.04.5 容器，Bash 5.2.21、APT 2.8.3；[配图来源与核验](./配图来源与核验.md) | 2026-10-02 截取 | 对照实际输入、输出和错误，不代表 Windows、WSL 或 ROS 2 实测 |

## 下一篇

继续读 [为什么机器人需要 ROS 2](../ROS与中间件/01_为什么机器人需要ROS2.md)，开始把 Linux 基础操作用于机器人软件系统。
