# Linux Python 环境检查与补齐（选修）

> 状态：草稿
> 篇章级别：进阶篇\
> 顺序编号：03\
> 上一篇：[在 Ubuntu 中安装、更新与卸载软件](../../../Linux/入门篇/07_在Ubuntu中安装更新与卸载软件.md)\
> 下一篇：[ROS 2 节点与通信入门](../../../ROS2/入门篇/03_ROS2节点与通信入门.md)\
> 更新时间：2026-10-02\
> 课程性质：选修；FishROS 安装后只有系统 Python 检查失败时再读。\
> 适用范围：FishROS 安装后缺少系统 Python，或没有使用 FishROS、需要配置普通 Ubuntu Python 环境。

你已经在 Windows 中运行过 Python 文件。现在打开 Ubuntu，想用同样的方法写一个程序，却发现终端、VS Code 和 ROS 2 都可能在使用 Python：它们用的是同一个解释器吗？本篇先检查这一点，缺少组件时再补齐，最后用一个会报告自身运行环境的小程序验证。

沿 ROS 2 主线学习时，先完成下面的检查；检查通过就返回原来的课程，出现缺项时再按本篇补齐。

## 开始前需要会什么

你需要会保存 Python 文件、运行程序，以及辨认文件路径。这部分在 [Python 零基础学习路线](../../Python/入门篇/01_Python零基础学习路线.md) 中已经学过。Linux 操作从 [认识计算机、操作系统与 Linux](../../../Linux/入门篇/01_认识计算机操作系统与Linux.md) 开始，至少完成终端、路径和软件安装课程。

使用 WSL 时，先完成 [VS Code 连接 WSL 使用](../../../Linux/进阶篇/02.5_VSCode连接WSL使用.md)，知道怎样让 VS Code 打开 Ubuntu 中的文件。本篇以 Ubuntu 24.04 为核对环境，版本号由你的 Ubuntu 版本决定，不要求与 Windows 相同。

## 已经装了 ROS 2，还要再装 Python 吗

用 FishROS 安装 ROS 2 Desktop 时，安装入口会使用并补充系统 Python，ROS 安装流程还会安装 `colcon`、`rosdep`、`argcomplete` 等工具，APT 也会处理软件包之间的依赖。因此，这台 Ubuntu 往往已经能运行 Python 了。

接下来检查解释器能否启动、实际路径是否符合本课要求，据此判断当前代码能否在正确的环境运行。检查结果说明当前状态；若要追溯安装来源，还需查看安装记录。

打开 **Ubuntu 终端**，先执行：

```bash
source /etc/os-release
echo "$PRETTY_NAME"
uname -m
```

第一条读取系统说明，第二条显示名称，第三条显示处理器架构。看到 Ubuntu 名称，才能确认下面的 APT 命令适用于当前系统；架构可能是电脑上的 `x86_64`，也可能是设备上的 `aarch64`。WSL 用户还可以运行 `uname -r`，内核名称中通常带有 `microsoft` 或 `WSL`。不要把 Windows PowerShell 当成这里的 Ubuntu 终端。

接着执行：

```bash
python3 --version
command -v python3
python3 -c "import sys; print(sys.executable)"
```

第一条检查能否启动解释器；第二条告诉你，终端遇到 `python3` 这个名字时会找到哪个文件；第三条让正在运行的 Python 报告自身路径。`-c` 表示直接执行引号里的短代码，不必另存为文件。

如果版本正常，后两条都显示 `/usr/bin/python3`，本篇需要的系统解释器已经可用。FishROS 用户可以返回 ROS 2 课程；想进一步验证 VS Code 或练习普通 Linux Python 程序，再往下读。

如果显示的是 Conda 或其他目录，先不要重装。运行下面两条，单独检查 Ubuntu 的系统解释器：

```bash
/usr/bin/python3 --version
/usr/bin/python3 -c "import sys; print(sys.executable)"
```

它们成功，说明系统 Python 存在，只是终端默认找到的是另一个解释器。后面的练习可以明确使用 `/usr/bin/python3`。不用为匹配教程去改系统软链接或全局 PATH；若需要退出某个已激活环境，按该环境原有的方法退出后再检查。

## 为什么本篇选择系统 Python

假设 VS Code 用一个解释器安装了依赖，而 ROS 2 节点由另一个解释器启动，前者能导入模块，后者仍可能报找不到。路径不同，是我们首先要区分的条件。

Ubuntu 由 APT 管理的系统 Python 通常位于 `/usr/bin/python3`，不少系统工具和通过 APT 安装的 ROS 2 Python 工具都依赖它。本篇让练习程序也使用这个解释器，减少刚开始就切换环境的负担；本篇不建立虚拟环境。

![Linux 系统 Python 的使用边界](../images/03_linux_python_environment_boundary_生成示意.png)

AI 生成教学示意，非实拍。

图中解释器与软件包都交给 Ubuntu 的包管理工具 APT 管理，VS Code 负责选择它来运行代码。这个选择适合当前的 Ubuntu 与 ROS 2 入门路线，并不表示所有 Python 项目都必须使用系统环境。

如果 `/usr/bin/python3` 确实缺失，或者需要补齐 Ubuntu 提供的标准运行组件，再执行：

```bash
sudo apt update
sudo apt install python3-full
```

先读 APT 列出的安装、升级和移除计划，再确认。`python3-full` 提供完整的 Python 3 运行时及标准组件，不会替你安装所有第三方库。安装后重新运行前面的路径检查；若 APT 报错，按 [Ubuntu 软件安装课](../../../Linux/入门篇/07_在Ubuntu中安装更新与卸载软件.md) 检查软件源和错误信息，不绕过包管理器覆盖系统文件。

## 让 VS Code 打开这台 Linux 中的文件

解释器存在了，还需要让编辑器在同一个系统里工作。原生 Ubuntu 用户在 Ubuntu 中打开 VS Code；WSL 用户在 Windows 打开 VS Code，再从左下角远程连接入口连接到实际使用的 Ubuntu，例如 `WSL: Ubuntu-24.04`。连接方法见前置课程。

点击“文件（File）→ 打开文件夹（Open Folder）”，在 Linux 的主文件夹中新建 `code`，再在其中新建 `python_hello`，打开这个练习文件夹。如果文件夹已存在且有其他内容，就选一个新的练习名称，不覆盖已有文件。在左侧资源管理器中新建 `hello.py`。

也可以在 Ubuntu 终端建立同样的目录：

```bash
mkdir -p ~/code/python_hello
cd ~/code/python_hello
```

`~` 是当前 Linux 用户的主目录。WSL 的练习建议放在这里，便于后续 Linux 权限与 ROS 2 构建操作。放在 `/mnt/c` 并不必然使 Python 无法运行，但 Windows 挂载目录的性能和权限行为可能与 Linux 文件系统不同。

打开左侧扩展页，找到 Microsoft 发布的 **Python** 扩展（标识 `ms-python.python`）。WSL 用户确认它安装在当前 WSL 环境中，原生 Ubuntu 用户安装到当前 Ubuntu。扩展提供编辑和运行入口，解释器仍是前面检查过的程序。

打开 `hello.py`，点击右下角状态栏的 Python 信息，选择 `/usr/bin/python3`。若列表没有列出它，点“Enter interpreter path…（输入解释器路径）”，指定已经检查存在的 `/usr/bin/python3`。

![点击 VS Code 状态栏中的 Python 解释器](../images/02_python_status_bar_click_annotated.png)

这张保留的实拍图来自另一个 WSL / ROS 项目，只借用箭头指向的状态栏入口，不需要创建图中的项目。

![VS Code 官方解释器选择列表](../images/02_official_selected_python_interpreter.png)

官方图中有 Windows 的 `Python313.exe` 和 `.venv`；这里用来辨认选择列表和输入路径的入口。本课选择的是 Linux 的 `/usr/bin/python3`，不要照抄图中的 Windows 路径。

## 用程序报告它到底在哪里运行

在 `hello.py` 中输入并保存：

```python
# 验证 VS Code、终端与系统 Python 指向同一个解释器。
import platform
import sys

print("Hello, Python on Linux")
print(f"系统：{platform.system()}")
print(f"解释器：{sys.executable}")
```

第一行输出帮助我们确认这个文件运行了。`platform.system()` 读取当前操作系统名称，`sys.executable` 读取实际执行代码的解释器路径；它们放在输出里，就能把“好像选对了”变成可比较的结果。

保存后，点击编辑器右上角三角形 **Run Python File in Terminal（在终端中运行 Python 文件）**。

![VS Code 编辑器右上角的 Run Python File 按钮](../images/02_official_python_run_button.png)

这张官方图中的程序与本课不同，只用于认按钮。标签页上的白点表示尚未保存；运行本课程序前先保存自己的 `hello.py`。

预期输出为：

```text
Hello, Python on Linux
系统：Linux
解释器：/usr/bin/python3
```

再打开 VS Code 的终端，确认位于 `~/code/python_hello`，用明确的解释器路径运行同一个文件：

```bash
/usr/bin/python3 hello.py
```

![Ubuntu 中检查解释器并运行 hello.py 的真实终端](../images/03_actual_linux_python.png)

这是 Ubuntu 24.04 容器中实际执行的终端截图，展示路径检查与同一份示例的输出；它没有验证你的 VS Code 设置。比较自己点按钮和输入命令得到的两组结果：系统名与解释器路径都一致，就能确认这两次在 Linux 使用了同一个解释器。

选好 VS Code 的解释器，不一定会改变已经打开的终端环境。如果按钮输出正确，而 `python3 hello.py` 使用另一个路径，就回看 `command -v python3`；暂时用 `/usr/bin/python3 hello.py` 可以明确运行目标。只有默认路径也已核对一致时，才把它简写成 `python3 hello.py`。

## 程序需要额外的库时怎么办

上面的程序只用了 Python 自带的模块。如果以后需要计算数组的 NumPy，或需要串口库，就先查询 Ubuntu 是否提供对应软件包：

```bash
apt search python3-numpy
apt search python3-serial
```

按实际需要选择安装，不必为了完成本课把两者都装上。例如只需要串口库时：

```bash
sudo apt install python3-serial
/usr/bin/python3 -c "import serial; print(serial.__version__)"
```

若需要 NumPy，则安装并验证另一项：

```bash
sudo apt install python3-numpy
/usr/bin/python3 -c "import numpy; print(numpy.__version__)"
```

注意，APT 包名 `python3-serial` 和代码里的模块名 `serial` 不同。使用同一个 `/usr/bin/python3` 验证，才能知道依赖是否能被当前程序导入。版本数字由 Ubuntu 提供的软件包决定，不要求与你看到的某张截图相同。

ROS 2 项目的依赖优先按项目清单安装，或使用对应发行版的 `ros-<发行版>-...` 包，例如 Jazzy 的包名前缀是 `ros-jazzy-`。不要把别的发行版包名直接替换进自己的环境。

如果系统环境的 `pip install` 提示 `externally-managed-environment`，它是在提醒你这套环境由系统包管理器维护。不要执行 `sudo pip install`，也不要加 `--break-system-packages` 强行绕过。当前路线优先用 APT 或 ROS 软件包；系统源没有所需库时，另行评估项目的环境方案，不在这节课里改动系统 Python。

## 没有得到预期结果，先区分哪一项失败

| 看到的现象 | 已经说明什么 | 下一项检查 |
| --- | --- | --- |
| `python3: command not found` | 终端没有找到这个名字 | 用 `/usr/bin/python3 --version` 区分默认查找问题与系统解释器缺失 |
| `can't open file` / `No such file or directory` 指向 `hello.py` | 解释器启动了，但没找到指定文件 | 看 VS Code 文件名和保存状态，再用 `pwd`、`ls` 检查终端目录；不用重装 Python |
| 输出不是 `Linux`，或路径是 `python.exe` | 这次运行没有使用本课的 Linux 解释器 | 核对 VS Code 的 WSL 连接和运行命令 |
| `ModuleNotFoundError` | 当前解释器没有找到所写的模块 | 先核对 `sys.executable` 与模块拼写，再检查对应 APT 包；不是所有此类错误都需要重装 |

## 小练习

先独立判断或操作，再看后面的参考结果。操作都在自己的练习文件中进行，不修改系统设置。

1. **判断是否需要补装。** 某台 Ubuntu 的 `command -v python3` 显示 `/home/demo/miniconda3/bin/python3`，但 `/usr/bin/python3 --version` 能正常显示版本。这个结果能说明系统 Python 缺失吗？要运行本课的 `hello.py`，可以输入什么命令？
2. **验证你改的是当前文件。** 在 VS Code 的 `hello.py` 末尾增加 `print("准备学习 ROS 2")`，保存后分别用运行按钮和终端运行。比较新增文字与解释器路径。完成后可删除新增的一行，保存并再运行一次恢复原例。
3. **选择下一项检查。** 你已经用 APT 安装 `python3-serial`，但运行 `import python3_serial` 仍报 `ModuleNotFoundError`。先检查模块名称还是重装系统 Python？用本课的方法写出一次有效的导入检查。

### 参考结果与解释

1. 不能据此判断缺失：系统解释器的直接调用已经成功，默认名字却找到了 Conda。可在练习目录执行 `/usr/bin/python3 hello.py`，无需替换系统软链接。
2. 两次都应多一行 `准备学习 ROS 2`，系统仍为 `Linux`，解释器仍为 `/usr/bin/python3`。新增行没出现，先看是否保存、是否运行了这个文件；路径不同则比较的是两个环境，按上面的路径检查排查。
3. 先检查名称。软件包叫 `python3-serial`，导入名叫 `serial`；执行 `/usr/bin/python3 -c "import serial; print(serial.__version__)"`。若这条仍失败，再核对包是否装在当前 Ubuntu 中和解释器路径。

## 到这里怎样判断完成了

如果你只是补齐系统解释器，直接路径调用能显示版本就可以回到原课程。若你做了完整练习，则还应确认：保存的 `hello.py` 能运行，按钮和终端都输出 `Linux` 与 `/usr/bin/python3`，修改后能看到新增文字。第三方库只在需要时验证，不作为本课必装项目。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| Ubuntu 软件包管理说明 | https://documentation.ubuntu.com/server/how-to/software/package-management/ | 2026-10-02 | APT 更新、安装与搜索；本课包名在 Ubuntu 24.04 中核对 |
| Python 官方 Unix 使用说明 | https://docs.python.org/3/using/unix.html | 2026-10-02 | Linux 中解释器的启动方法；本次核对 Python 3.12 对应源文 |
| VS Code 官方 WSL 教程 | https://code.visualstudio.com/docs/remote/wsl-tutorial | 2026-10-02 | 连接 WSL 与打开 Linux 文件夹 |
| VS Code Python 环境说明 | https://code.visualstudio.com/docs/python/environments | 2026-10-02 | 选择解释器与运行、终端环境的关系；本课仅使用系统解释器 |
| Python 系统环境保护规范 | https://packaging.python.org/en/latest/specifications/externally-managed-environments/ | 2026-10-02 | `externally-managed-environment` 的含义与系统包管理边界 |
| FishROS 入口与 ROS 安装源码 | https://github.com/fishros/install/tree/561560f732482c32a87f0d144606183d3e35b3eb | 2026-10-02 | 核对系统 Python、colcon、argcomplete 和 rosdep 的安装逻辑 |

## 下一篇

环境检查通过后，继续读 [ROS 2 节点与通信入门](../../../ROS2/入门篇/03_ROS2节点与通信入门.md)。只有 FishROS 安装后的 C/C++ 工具检查出现缺项，或需要开发普通 Linux C/C++ 项目时，才选修 [Linux C 和 C++ 环境检查与补齐](./04_Linux_C和C++环境配置.md)。
