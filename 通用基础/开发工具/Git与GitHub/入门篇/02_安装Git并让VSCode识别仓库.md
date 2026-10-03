# 安装 Git，并让 VS Code 识别仓库

> 状态：草稿
> 篇章级别：入门篇
> 顺序编号：02
> 上一篇：[Git 与 GitHub 分别做什么](./01_Git与GitHub分别做什么.md)
> 下一篇：[在 VS Code 中完成第一次提交](./03_在VSCode中完成第一次提交.md)
> 更新时间：2026-10-03
> 适用范围：Windows 10 / Windows 11，本地 VS Code 与 Git for Windows；WSL、原生 Linux 的 Git 环境不在本篇操作主线中。

## 参考科普视频

[《给傻子的Git教程》](https://www.bilibili.com/video/BV1Hkr7YYEh8?vd_source=1258722847d668ee38ba5fdfaaa3d11b) 是本系列的视频参考。本篇先准备 Git 程序和本地仓库，后续日常操作沿用 VS Code 的图形界面。

上一篇分清了 Git、VS Code 和 GitHub 的职责。现在回到电脑：VS Code 能编辑笔记，但它还需要找到 Git，才能替你记录版本。

本篇依次完成安装、检查作者信息和初始化一个空文件夹。最后你应能看到 VS Code 已识别这个本地仓库；第一份文件与第一次提交留给下一篇。不需要现在登录 GitHub。

## 开始前需要会什么

先读 [Git 与 GitHub 分别做什么](./01_Git与GitHub分别做什么.md)，并确认能按 [VS Code 入门课](../../VSCode/入门篇/01_VSCode安装配置与常用插件.md) 打开文件夹和“终端 → 新建终端”。下面使用普通的 Windows 本地窗口；左下角不应显示正在连接 `WSL: Ubuntu` 或远程主机。

已有 Git 时，先做第二节的版本检查，通过后直接继续配置检查。这里的终端用于确认程序与填写首次配置；提交、查看历史和联网同步仍走图形入口。

## 下载适合 Windows 的 Git 安装器

1. 在浏览器打开 [Git 官方 Windows 下载页](https://git-scm.com/downloads/win)，从页面链接下载 Git for Windows 的常规安装器，名称通常含 `Setup`。本课选择安装版；便携版的路径配置不同。
2. 根据电脑架构选择 x64 或 ARM64。常见 Intel/AMD Windows 电脑使用 x64；不确定时，打开 Windows“开始 → 设置 → 系统 → 关于”，查看“系统类型”。安装包的具体版本号以官网当前提供的为准。
3. 打开下载的安装器，阅读许可，选择安装目录，再继续向导。安装器支持时，可按自己的磁盘空间选择目录；不要安装后直接拖动程序文件夹。

多数选项先保留安装器推荐值。下面两个页面与本系列直接有关，值得停下来辨认：

| 安装页面 | 本课选择 | 为什么这样选 |
| --- | --- | --- |
| 选择 Git 的默认编辑器 | 已安装 VS Code 时，选择 `Use Visual Studio Code as Git's default editor` | Git 需要打开文字编辑器时，使用已经熟悉的窗口；源代码管理中的提交说明仍可直接填在输入框里 |
| `Adjusting your PATH environment` | `Git from the command line and also from 3rd-party software` | 让 PowerShell 和 VS Code 等程序能够找到 Git |

这两项文字已经按 Git for Windows 官方安装器源文核对。PATH 是系统寻找可执行程序时使用的一组目录；这里让安装器负责添加相应入口。先采用表中的推荐选项即可，不需要手动把全部 Git 工具目录加入 PATH。

后续关于 Git Credential Manager 的选择保留推荐配置。它可以在第五篇的 GitHub 登录过程中帮助管理凭据。其他选项先沿用推荐值，完成安装后关闭并重新打开 VS Code，让新窗口取得更新后的程序查找路径。

## 确认这个 Windows 窗口能找到 Git

在重新打开的 VS Code 中，点击顶部“终端（Terminal）→ 新建终端（New Terminal）”。本课用 Windows PowerShell；如果终端标签显示 Bash 或 WSL，点击终端右上角加号旁的下拉箭头，选择 PowerShell 打开一个新的终端。

在提示符后输入下面这一行，按回车：

```powershell
git --version
```

预期输出类似：

```text
git version 2.x.y.windows.z
```

其中的 `x`、`y`、`z` 表示版本号会不同，不要把这行预期输出当成命令输入。你实际应看到完整的数字版本。能显示版本，说明这个终端已经找到了可运行的 Git；还需在后面的源代码管理界面确认 VS Code 也能使用它。

如果提示“无法将 git 项识别为 cmdlet”等找不到命令的错误，先确认已经完成安装，并完全关闭后重开 VS Code 和终端。仍失败时，回看安装向导的 PATH 选择，或在安装目录确认存在 `cmd\git.exe`。此时先解决“找不到程序”，不用注册 GitHub，也不用为它安装 Python 扩展。

## 给提交填写作者姓名和邮箱

提交历史会显示作者。Git 用配置中的姓名和邮箱填这份信息；它们是作者标记，不是登录 GitHub 的账号密码。

先在刚才的 PowerShell 终端逐条输入：

```powershell
git config --global --get user.name
git config --global --get user.email
```

命令只查询当前 Windows 用户的全局设置。已有符合自己意愿的姓名和邮箱，就保留它们；没有输出通常表示该项尚未设置。不同仓库也可以另外设置作者，不过本课的新练习库先沿用这份全局配置。

需要设置或更正时，逐条输入下面两行，并把引号中的内容换成你希望使用的作者姓名和邮箱：

```powershell
git config --global user.name "你的作者姓名"
git config --global user.email "你的提交邮箱"
```

双引号保留，示例里的中文占位文字要替换。`--global` 表示作为当前系统用户的默认设置；它不会自动登录 GitHub，也不会改写已经存在的旧提交。成功时通常没有额外输出，接着再次执行前面的两条查询，核对实际保存的值。

若以后要把提交发布到 GitHub，希望隐藏个人邮箱，可先在自己的 GitHub 网页“Settings → Emails”查看平台提供的 `noreply` 邮箱，再把完整地址用于这项设置。尚未注册 GitHub 时也能先学习本地提交；第五篇发布前再核对邮箱。推送会共享提交中的作者信息，事后改配置只影响新提交。

## 打开独立的练习文件夹

我们用一个只有文本文件的仓库练习，不借用你现有的课程资料或代码工程。

1. 打开 Windows 文件资源管理器，在自己的学习资料目录中新建文件夹 `git-practice`。例如，可以放在 `D:\Learning\git-practice`，盘符和上级目录按自己的电脑选择。
2. 确认它是一个独立的空文件夹，没有放在其他 Git 仓库里面。已有项目的 `.git` 常常是隐藏的；拿不准时，选择一个与现有项目并列的新位置。
3. 回到 VS Code，点击“文件（File）→ 打开文件夹（Open Folder）”，选择刚才的 `git-practice`。
4. 左侧资源管理器顶部应显示 `git-practice`。如果提示是否信任，确认这是你自己创建的练习文件夹，再选择信任。

本课打开的是仓库根目录，后续文件都在其中创建。不要只打开一个文本文件，也不要把包含多个项目的共同父目录当作练习仓库。

## 从源代码管理界面初始化

点击左侧活动栏中像线条分叉的图标，打开“源代码管理（Source Control）”。在空文件夹里，选择“初始化仓库（Initialize Repository）”。

先在下面的官方截图中找左侧红框里的分叉图标，再找上方的蓝色初始化按钮：

![VS Code 官方源代码管理页面中的初始化仓库入口](../images/03_official_initialize_repository.png)

上方 `Initialize Repository` 建立本地仓库，下方 `Publish to GitHub` 则会进入远端发布流程。本课先点击上方按钮。图中打开的是官方示例 `agent-bikeshare`，本课窗口应是自己创建的 `git-practice`，无需为了匹配图片更改文件夹名。

完成后，Git 在这个文件夹中建立本地仓库记录。Windows 文件资源管理器开启“查看 → 显示 → 隐藏的项目”后，可以看见 `.git`；它不必出现在 VS Code 的文件列表里。现在仓库还没有文件、没有提交，也没有上传任何东西。

源代码管理页不再把这个文件夹当作尚未初始化的普通目录，说明 VS Code 已识别本地仓库。不同版本可能显示“发布分支”或“发布到 GitHub”等后续入口；本课先不点击，下一篇先记录本地版本。

若找不到初始化按钮，先核对当前确实打开了空的 `git-practice` 文件夹。已经能看到别的仓库名或改动列表时，检查是不是误开了已有仓库。图形入口仍未出现，可选用“查看（View）→ 命令面板（Command Palette）”，输入 `Git: Initialize Repository`，核对目标目录后执行。

初始化后的分支名可能是 `main`，也可能是 `master`，取决于本机配置。它是当前修改所处的分支名称，后续本课记录版本时沿用实际名称即可；分支的创建与切换属于后面的进阶课，不为统一名字先增加一次重命名操作。

## 版本能查到，源代码管理却提示找不到 Git

这时已有证据说明终端能运行 Git，要继续检查 VS Code 采用的路径。可以从源代码管理页顶部“更多操作（…）→ 显示 Git 输出（Show Git Output）”查看它找到的可执行文件和错误。找不到这个菜单时，点击“查看 → 输出（Output）”，在输出面板的通道下拉框选择 `Git`。

若输出显示路径不存在，而你已经知道安装器实际安装在哪里，再打开左下角齿轮“设置”，搜索 `git.path`。需要填写完整路径时，可点击设置页的“在 settings.json 中编辑（Edit in settings.json）”，在现有对象中添加或修改对应设置。假设 Git 实际安装在下面的位置，条目写为：

```json
"git.path": "C:\\Program Files\\Git\\cmd\\git.exe"
```

这是一条设置项示例，不是完整 JSON 文件；与已有设置并列时要保留正确的逗号。把路径换成已确认存在的 `git.exe`，JSON 中的反斜杠写成 `\\`，然后保存并重开 VS Code。安装目录不同就不能照抄示例；正常自动检测成功时，也不用额外指定这个设置。

## 小练习：这些反馈分别证明了什么

按本篇完成检查后，阅读下面三份给定现象，选择下一项检查。题目不要求重复安装软件。

1. `git --version` 显示数字版本，源代码管理仍提示找不到 Git。下一步应核对哪一份输出？
2. `user.name` 和 `user.email` 已能查到，但你从未登录 GitHub。这是否影响下一篇的本地提交？
3. 点击初始化后，目录里出现 `.git`，网页上却没有新仓库。初始化是否失败？

### 参考结果与解释

1. 查看 VS Code 的 Git 输出，核对它尝试调用的程序路径，并确认当前是 Windows 本地窗口。终端成功不能代替编辑器的调用检查。
2. 不影响。作者配置用于本地提交；GitHub 登录将在发布与同步远端时使用。
3. 不能据此认定失败。初始化创建本地仓库，网页上的远端仓库要到第五篇发布时才创建。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| Git for Windows | https://gitforwindows.org/ | 2026-10-03 | Windows Git 发行版入口；实际下载从正文的 Git 官网链接进入 |
| Git for Windows 官方安装器源文 | https://github.com/git-for-windows/build-extra/blob/main/installer/install.iss | 2026-10-03 | 已读取 `main` 源文核对默认编辑器和 PATH 选项文字；未在 Windows 执行安装向导 |
| VS Code 官方 Git 快速入门 | https://code.visualstudio.com/docs/sourcecontrol/quickstart | 2026-10-03 | 通过 `microsoft/vscode-docs@35e82eeecd596e95917037b296b1c83fb4a6be64` 核对安装、作者配置和初始化 |
| VS Code 官方 Git 排障 | https://code.visualstudio.com/docs/sourcecontrol/troubleshooting | 2026-10-03 | 通过同一固定提交核对程序检测、Git 输出和 `git.path` |
| Microsoft / VS Code 官方初始化截图 | [原图固定版本](https://github.com/microsoft/vscode-docs/blob/35e82eeecd596e95917037b296b1c83fb4a6be64/docs/sourcecontrol/images/quickstart/initialize-repository.png) | 2026-10-03 | 实际下载并打开核对分叉图标、初始化和发布按钮；署名 Microsoft，许可见 [CC BY 3.0 US 声明](https://github.com/microsoft/vscode-docs/blob/35e82eeecd596e95917037b296b1c83fb4a6be64/LICENSE.md) |

## 下一篇

继续读 [在 VS Code 中完成第一次提交](./03_在VSCode中完成第一次提交.md)。下一篇会创建笔记，比较“更改”和“暂存的更改”，最后在本地历史中找到第一次提交。
