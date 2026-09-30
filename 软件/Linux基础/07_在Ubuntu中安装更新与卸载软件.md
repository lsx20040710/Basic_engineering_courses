# 在 Ubuntu 中安装、更新与卸载软件

> 状态：草稿
> 顺序编号：07
> 上一篇：[Linux 环境变量、source 与 bashrc](./06_Linux环境变量source与bashrc.md)
> 下一篇：[为什么机器人需要 ROS 2](../ROS与中间件/01_为什么机器人需要ROS2.md)
> 更新时间：2026-07-24
> 适用范围：Ubuntu 桌面、Ubuntu Server 和 WSL 中的 Ubuntu；以命令行软件包管理为主。

## 学习目标

读完本篇后，应能用 APT 查找、安装、更新和卸载软件；能分清 `remove`、`purge` 与 `autoremove`；能安装本地 `.deb` 文件，并能判断一个软件应由 APT、Snap 还是原安装程序卸载。

## 前置知识

先读 [Linux 环境变量、source 与 bashrc](./06_Linux环境变量source与bashrc.md)。需要会打开终端、看懂路径、使用 `sudo`，并知道“程序文件已安装”和“当前终端能找到命令”是两件事。

## 为什么需要软件包管理器

如果每个程序都从网页手工下载、自己寻找依赖并分别记录卸载方法，安装数量增加后就很难判断缺少什么、哪些文件可以更新、卸载时应删除哪些内容。机器人开发工具还经常共享基础库，手工管理更容易造成版本和依赖混乱。

软件包管理器集中记录软件来源、版本、依赖和安装状态，使“查询 → 安装 → 更新 → 卸载”使用同一套规则。理解这个用途后，再认识 APT 使用的三个概念。

## 先认识 3 个概念

软件包 = 把程序文件、版本信息、依赖关系和安装规则整理在一起的发布单元。Ubuntu 的 APT 软件包通常以 `.deb` 为底层格式。

软件源 = Ubuntu 查询和下载软件包的服务器地址及其索引。

软件包管理器 = 负责查询、下载、安装、更新和卸载软件包的工具。Ubuntu 的首选命令行工具是 APT。

![Ubuntu 使用 APT 管理软件的完整过程](images/07_ubuntu_software_lifecycle.svg)

`sudo apt update` 只更新“有哪些软件、各是什么版本”的本地索引，不会更新已安装程序。`sudo apt upgrade` 才会根据新索引升级已经安装的软件包。

## 第 1 组操作：用 APT 安装软件

下面用终端监控工具 `htop` 做完整练习。

### 1. 查找并查看软件包

```bash
# 在软件包名称和简介中搜索 htop。
apt search htop

# 查看 htop 的说明、版本、依赖和下载大小。
apt show htop
```

搜索结果很多时，先核对软件包名称和说明，不要只看到相似名字就安装。

### 2. 更新软件包索引

```bash
sudo apt update
```

命令正常结束时，最后通常会显示可以升级的软件包数量。出现 `Failed to fetch`、`Temporary failure resolving` 或签名错误时，应先解决网络或软件源问题。

### 3. 安装软件包

```bash
sudo apt install htop
```

APT 会先列出新增、升级和占用空间，再询问是否继续。确认内容后输入 `Y` 并回车。教学命令不默认添加 `-y`，让初学者先看清 APT 准备修改什么。

### 4. 验证安装结果

```bash
# 查看 Shell 最终找到的程序路径。
command -v htop

# 查看程序版本。
htop --version

# 查看软件包是否已登记为安装状态。
apt list --installed htop
```

安装成功的判断应同时包含：APT 没有报错、程序路径存在、程序能输出版本。只看到下载结束不能证明安装完整。

## 第 2 组操作：更新已经安装的软件

```bash
# 获取软件源中的最新软件包索引。
sudo apt update

# 只读查看哪些包可以升级。
apt list --upgradable

# 升级当前 Ubuntu 发行版内可以正常升级的软件包。
sudo apt upgrade
```

`apt upgrade` 只更新 Ubuntu 24.04 当前发行版内的软件包，不会把系统升级到另一个 Ubuntu 发行版。跨发行版升级需要单独的系统升级流程。

机器人正在执行任务、编译工程或运行 ROS 节点时，不要直接开始大批量升级；先停止相关程序，并记录关键依赖版本。

## 第 3 组操作：卸载 APT 软件包

### 只移除程序，保留系统配置

```bash
sudo apt remove htop
```

`remove` = 删除软件包安装的程序文件，通常保留系统级配置，方便以后重装继续使用原配置。

### 连系统配置一起移除

```bash
sudo apt purge htop
```

`purge` = 删除程序文件及该软件包登记的系统级配置。它通常不会删除用户主目录中的个人文件，执行前仍要阅读 APT 的变更清单。

`remove` 与 `purge` 是两种卸载选择，按需求执行其中一种即可。

### 清理不再需要的自动依赖

```bash
# 先预览会删除哪些自动安装的依赖。
sudo apt autoremove --dry-run

# 确认清单无误后再执行实际清理。
sudo apt autoremove
```

`autoremove` = 清理由其他软件自动带入、现在又没有软件需要的依赖包。它不是“清理所有没用文件”，必须先看预览清单。

### 验证卸载结果

```bash
command -v htop
apt list --installed htop
```

命令路径不再出现，并且 APT 不再把它列为已安装时，卸载才完成。

## 安装和卸载本地 `.deb` 文件

从软件官网得到 `.deb` 安装包时，优先让 APT 安装，因为 APT 会同时处理依赖。

```bash
# 进入浏览器常用下载目录。
cd ~/Downloads

# 确认这里只有一个准备安装的 code_*.deb 文件。
ls code_*.deb

# ./ 表示当前目录；APT 会读取本地 deb 并处理依赖。
sudo apt install ./code_*.deb
```

不知道 `.deb` 对应的软件包名时，可以在安装前读取元信息：

```bash
dpkg-deb -f ./code_*.deb Package Version
```

卸载时使用查询得到的软件包名，而不是 `.deb` 文件名。例如软件包名为 `code`：

```bash
sudo apt remove code
```

删除下载目录里的 `.deb` 文件只会删除安装包，不会卸载已经写入系统的软件。

## APT 之外的常见安装方式

| 方式 | 怎样识别 | 查看已安装内容 | 常用卸载方式 |
| --- | --- | --- | --- |
| APT / `.deb` | 使用 `apt install` 安装 | `apt list --installed` | `sudo apt remove <包名>` |
| Snap | 使用 `snap install` 安装 | `snap list` | `sudo snap remove <名称>` |
| Python 虚拟环境 | 在项目 `.venv` 中使用 `pip` | `python -m pip list` | `python -m pip uninstall <包名>` |
| 官网脚本、`.run`、源码安装 | 安装过程直接复制文件或运行脚本 | 没有统一命令 | 查原项目卸载说明或安装记录 |

Snap 的基本命令如下，使用 `vlc` 作为可替换的软件名称示例：

```bash
snap find vlc
sudo snap install vlc
snap list
sudo snap remove vlc
```

WSL 环境不一定启用 Snap 所需的后台服务；学习阶段优先使用 APT。AppImage 通常是单个可执行文件，删除该文件会移除程序本体，但桌面快捷方式和个人配置可能仍需单独处理。

通过 `curl ... | bash`、`wget ... && source ...` 或 `.run` 文件安装的软件没有统一卸载办法。执行前应确认官方来源，并记录它改了哪些目录、软件源和 Shell 配置。

## 怎样查“这个命令属于哪个软件包”

```bash
# 先找到命令文件。
command -v python3

# 再查询哪个 deb 软件包提供了这个文件。
dpkg -S "$(command -v python3)"
```

这组命令适用于 APT 管理的文件。Snap、手工复制或虚拟环境中的程序不一定能被 `dpkg -S` 查到。

## 常见错误及处理边界

| 现象 | 直接含义 | 先检查什么 |
| --- | --- | --- |
| `Unable to locate package` | 当前索引中没有这个包名 | 包名拼写、`sudo apt update`、Ubuntu 版本和软件源 |
| `Temporary failure resolving` | DNS 无法解析软件源域名 | 网络、DNS、代理和校园网连接 |
| `Could not get lock` | 另一个 APT 或系统更新进程正在工作 | 等待现有更新结束，不要直接删除锁文件 |
| `Permission denied` | 当前用户无权修改系统目录 | 安装系统包时是否正确使用 `sudo` |
| `Unmet dependencies` | 依赖版本或安装状态冲突 | 保留完整错误，先执行 `sudo apt --fix-broken install` 并核对其变更清单 |

## 关键要点

APT 的完整主线是“更新索引 → 查询软件包 → 安装 → 验证 → 按原安装方式卸载”。同一个程序可能来自 APT、Snap、Python 环境或手工脚本，卸载前必须先确认安装来源。

## 常见误区

误区：`sudo apt update` 会把所有程序升级到最新版。

判断：`update` 更新索引，`upgrade` 才升级已安装软件包。

误区：删除下载的 `.deb` 文件等于卸载软件。

判断：`.deb` 是安装输入文件；卸载已安装软件要使用 `apt remove` 或 `apt purge`。

误区：安装了 VS Code 的 Python 插件，就能用 APT 查到 Python 环境。

判断：VS Code 插件和 Python 解释器属于不同层，详见 [VS Code 插件与编程环境的区别](../../工具分享/开发工具/VSCode/02_VSCode插件与编程环境的区别.md)。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| Ubuntu 官方：Install and manage packages | https://ubuntu.com/server/docs/how-to/software/package-management/ | 2026-07-16 | 核对 `apt update`、`install`、`remove`、`purge` 和 `upgrade` |
| Ubuntu 官方：Managing your software | https://documentation.ubuntu.com/server/tutorial/managing-software/ | 2026-07-16 | 理解 APT 软件包、依赖和 `autoremove` |
| Snap 官方入门文档 | https://snapcraft.io/docs/tutorials/get-started/ | 2026-07-16 | 查询 Snap 的查找、安装、列表和卸载命令 |

## 下一篇

继续读 [为什么机器人需要 ROS 2](../ROS与中间件/01_为什么机器人需要ROS2.md)，开始把 Linux 基础操作用于机器人软件系统。
