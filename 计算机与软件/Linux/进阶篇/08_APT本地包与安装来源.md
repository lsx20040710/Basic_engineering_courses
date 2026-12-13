# APT 本地包与安装来源

> 状态：草稿
> 篇章级别：进阶篇
> 上一篇：[APT 入门](../入门篇/07_在Ubuntu中安装更新与卸载软件.md)
> 下一篇：[Linux 入口](../README.md)
> 更新时间：2026-10-02
> 适用范围：已理解 APT 安装、验证和移除，会使用终端与路径；需要识别本地包和不同安装来源时选读。

先完成 [APT 入门](../入门篇/07_在Ubuntu中安装更新与卸载软件.md)。下面延用包、路径与管理入口的区别，只在有相应文件或安装来源时操作。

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

## 小练习：删除的是安装材料还是程序

1. APT 已安装本地 `.deb`，随后删除下载的 `.deb` 文件。程序是否已经卸载？
2. `dpkg -S` 找不到一个命令路径，是否证明该程序不存在？

### 参考结果与解释

1. 没有。下载文件是安装材料，已安装的程序由包名管理。
2. 不能。它可能来自另一环境、手工安装或另一种包管理器，先保留实际路径并核对来源。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| Ubuntu 官方：Install and manage packages | https://ubuntu.com/server/docs/how-to/software/package-management/ | 2026-07-16 | 核对 `apt update`、`install`、`remove`、`purge` 和 `upgrade` |
| Ubuntu 官方：Managing your software | https://documentation.ubuntu.com/server/tutorial/managing-software/ | 2026-07-16 | 理解 APT 软件包、依赖和 `autoremove` |
| Snap 官方入门文档 | https://snapcraft.io/docs/tutorials/get-started/ | 2026-07-16 | 查询 Snap 的查找、安装、列表和卸载命令 |

| Canonical 官方固定源文 | [软件包管理](https://github.com/canonical/ubuntu-server-documentation/blob/3238607359310a573aca203209e86362003f8754/docs/how-to/software/package-management.md)、[软件管理入门](https://github.com/canonical/ubuntu-server-documentation/blob/3238607359310a573aca203209e86362003f8754/docs/tutorial/managing-software.md) | 2026-10-02 核对 | 索引、安装、升级、移除和依赖；源文 26.04 示例不替换本课 24.04 条件 |
| Ubuntu 24.04 本机 APT 与 Bash 手册 | `apt 2.8.3` 的 `apt(8)`；GNU `bash-doc 5.2.21-2ubuntu4` 的命令查找与 hash 章节 | 2026-10-02 核对 | upgrade/full-upgrade、配置保留和 Bash 命令缓存 |
| 本文实际终端截图 | Ubuntu 24.04.5 容器，Bash 5.2.21、APT 2.8.3；[配图来源与核验](../配图来源与核验.md) | 2026-10-02 截取 | 对照实际输入、输出和错误，不代表 Windows、WSL 或 ROS 2 实测 |

## 返回与继续

基础包管理步骤回 [APT 入门](../入门篇/07_在Ubuntu中安装更新与卸载软件.md)，当前分支完成后回 [Linux 入口](../README.md)。
