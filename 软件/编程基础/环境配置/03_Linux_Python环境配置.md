# Linux Python 环境检查与补齐（选修）

> 状态：草稿  
> 顺序编号：03  
> 上一篇：[在 Ubuntu 中安装、更新与卸载软件](../../Linux基础/07_在Ubuntu中安装更新与卸载软件.md)  
> 下一篇：[软件学习路线](../../00_软件学习路线.md)  
> 更新时间：2026-07-24  
> 课程性质：选修；FishROS 安装后只有 `python3` 检查失败时再读。  
> 适用范围：FishROS 安装后缺少系统 Python，或没有使用 FishROS、需要配置普通 Ubuntu Python 环境。

## 学习目标

完成本篇后，应能先验证 Ubuntu 系统 Python，只在缺项时使用 APT 补齐基础组件，让 VS Code 选择 `/usr/bin/python3`，并直接运行一个 Python 文件。本篇不建立虚拟环境。

## 前置知识

先从 [认识计算机、操作系统与 Linux](../../Linux基础/01_认识计算机操作系统与Linux.md) 开始，完成终端、路径和软件安装基础，并已经在 Windows 中完成 [Python 零基础学习路线](../Python/01_Python零基础学习路线.md)。

## 为什么这是选修

使用 FishROS 安装 ROS 2 Desktop 时，入口脚本会使用并补充系统 Python，ROS 安装流程还会安装 `colcon`、`rosdep`、`argcomplete` 等 Python 开发组件。APT 处理 ROS 软件包依赖时，通常已经把入门所需的 Linux Python 环境一起准备好了。

因此，FishROS 用户先执行本篇第 2 步的检查命令。全部成功就直接返回 ROS 2 课程，不需要重新安装；只有 `python3` 缺失、系统组件不完整，或这台 Ubuntu 没有通过 FishROS 安装 ROS 2 时，才继续完成本篇。

## 为什么 Linux 实践直接使用系统 Python

这台 Linux 系统的主要用途是机器人开发，学习代码与 ROS 2 工具需要在同一套 Linux 环境中协作。本课程直接使用系统 Python，减少“终端能导入、ROS 节点却找不到包”这类环境切换问题。

```text
Ubuntu 的 APT
  ├─ 管理 /usr/bin/python3
  ├─ 安装常用 Python 软件包
  └─ 安装 ROS 2 的 Python 组件
           ↓
VS Code 选择 /usr/bin/python3
           ↓
终端与 ROS 2 使用同一套系统 Python
```

![Linux 系统 Python 的使用边界](./images/03_linux_python_environment_boundary.svg)

直接使用不等于随意修改：不执行 `sudo pip install`，也不使用 `--break-system-packages` 强行覆盖系统包。能够由 APT 或 ROS 2 软件包提供的依赖，继续交给它们管理。

## 本篇会用到的两个名称

系统 Python = Ubuntu 随系统提供并由 APT 管理的 Python。它通常位于 `/usr/bin/python3`，许多系统工具和 ROS 2 工具会直接使用它。

APT = Ubuntu 用来安装、升级和移除系统软件包的工具。

## 第 1 步：确认当前 Linux 系统

打开 Ubuntu 终端，执行：

```bash
source /etc/os-release
echo "$PRETTY_NAME"
uname -m
```

预期看到 Ubuntu 名称和处理器架构。WSL 用户还可执行：

```bash
uname -r
```

输出中通常会出现 `microsoft` 或 `WSL`。这些命令只确认当前终端属于 Linux，避免误把 Windows PowerShell 当成 Ubuntu 终端。

## 第 2 步：先检查，缺少时再安装系统 Python

先在 Ubuntu 终端执行：

```bash
python3 --version
command -v python3
python3 -c "import sys; print(sys.executable)"
```

三条命令都成功，并且路径为 `/usr/bin/python3` 时，FishROS 已经准备好本课程所需的系统 Python，可以跳过下面的安装命令。只有命令不存在或系统组件不完整时，才执行：

```bash
sudo apt update
sudo apt install -y python3-full
```

`python3-full` 补齐 Ubuntu 提供的完整 Python 3 运行时和常用标准组件。安装完成后重新执行：

```bash
python3 --version
command -v python3
python3 -c "import sys; print(sys.executable)"
```

`command -v python3` 和 `sys.executable` 都应指向 `/usr/bin/python3`。版本号由当前 Ubuntu 发行版决定，不要求与 Windows 完全相同。

## 第 3 步：建立 Linux 练习文件夹

在 Ubuntu 终端执行：

```bash
mkdir -p ~/code/python_hello
cd ~/code/python_hello
```

`~` 表示当前 Linux 用户的主目录。Linux 练习源码放在 Linux 文件系统中，WSL 用户不要把它放进 `/mnt/c` 或其他 Windows 盘符挂载目录，以免后续 ROS 2 构建受到文件权限和性能差异影响。

## 第 4 步：让 VS Code 进入 Linux 并选择系统 Python

1. 在 Windows 中打开 VS Code，点击左侧活动栏的四方块“扩展（Extensions）”图标。
2. WSL 用户搜索并安装 Microsoft 发布的 `WSL` 扩展；原生 Ubuntu 用户跳过此项。
3. WSL 用户点击 VS Code 左下角蓝色远程连接区域，选择“Connect to WSL（连接到 WSL）”。
4. 点击顶部菜单“文件（File）→ 打开文件夹（Open Folder）”，打开 `~/code/python_hello`。
5. 新建并打开 `hello.py`，点击右下角状态栏中的 Python 解释器。
6. 选择路径为 `/usr/bin/python3` 的解释器。

![点击 VS Code 状态栏中的 Python 解释器](./images/02_python_status_bar_click_annotated.png)

![VS Code 官方解释器选择列表](./images/02_official_selected_python_interpreter.png)

WSL 用户的左下角应显示类似 `WSL: Ubuntu`，右下角 Python 解释器应为 `/usr/bin/python3`。上面的官方解释器图片用于辨认入口，最终仍以终端输出的 `sys.executable` 为准。

## 第 5 步：运行最小程序

在 `hello.py` 中输入完整示例：

```python
# 验证 VS Code、终端与系统 Python 指向同一个解释器。
import platform
import sys

print("Hello, Python on Linux")
print(f"系统：{platform.system()}")
print(f"解释器：{sys.executable}")
```

逐行解释：

- `platform` 用来读取当前操作系统名称。
- `sys` 用来读取正在执行源码的解释器路径。
- 三条输出分别验证程序、Linux 系统和 `/usr/bin/python3`。

点击编辑器右上角三角形“Run Python File in Terminal”，或在终端执行：

![VS Code 编辑器右上角的 Run Python File 按钮](./images/02_official_python_run_button.png)

```bash
python3 hello.py
```

预期输出包含 `Linux` 和 `/usr/bin/python3`。

自己修改：增加一行 `print("准备学习 ROS 2")`，保存后重新运行。新文字出现且解释器路径不变，说明 Linux Python 运行链路正常。

## 第 6 步：安装依赖时遵守系统边界

先用 APT 搜索 Ubuntu 已经打包的软件：

```bash
apt search python3-numpy
apt search python3-serial
```

确认包名后可安装：

```bash
sudo apt install -y python3-numpy python3-serial
```

验证导入：

```bash
python3 -c "import numpy; print(numpy.__version__)"
python3 -c "import serial; print(serial.__version__)"
```

ROS 2 项目需要的包优先通过对应的 `ros-<发行版>-...` 软件包或项目自己的依赖清单安装。基础路线不向系统 Python 全局执行 `pip install`；这样能保持 APT、ROS 2 与 Python 依赖关系可追踪。

## 最终验收

```bash
python3 --version
command -v python3
python3 -c "import sys; print(sys.executable)"
cd ~/code/python_hello
python3 hello.py
```

全部命令成功，解释器为 `/usr/bin/python3`，VS Code 也选择同一路径，表示 Linux Python 实践环境已经配置完成。

## 常见误区

误区：Windows 已经安装 Python，WSL 可以直接使用同一个 `python.exe`。

判断：Windows 与 WSL 是两套运行环境；Ubuntu 使用自己的 `/usr/bin/python3`。

误区：直接使用系统 Python，就可以用 `sudo pip install` 修改所有包。

判断：系统 Python 由 APT 和 ROS 2 共同依赖；本课程使用 APT 或 ROS 软件包安装依赖，避免绕过系统包管理器。

误区：使用 FishROS 后，还必须先完整执行本篇才能学习 ROS 2。

判断：FishROS 已经顺便准备主要开发环境；先执行三条系统 Python 检查，全部通过就跳过本篇，只在缺项时继续补齐。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| Ubuntu 软件包管理说明 | https://documentation.ubuntu.com/server/how-to/software/package-management/ | 2026-07-17 | 核对 APT 更新、安装和搜索方法 |
| Python 官方 Unix 使用说明 | https://docs.python.org/3/using/unix.html | 2026-07-17 | 核对 Linux 中 Python 解释器的基本用法 |
| VS Code 官方 WSL 教程 | https://code.visualstudio.com/docs/remote/wsl-tutorial | 2026-07-17 | 核对 WSL 连接与打开 Linux 文件夹 |
| FishROS 入口与 ROS 安装源码 | https://github.com/fishros/install/tree/561560f732482c32a87f0d144606183d3e35b3eb | 2026-07-18 | 核对系统 Python、colcon、argcomplete 和 rosdep 的安装逻辑 |

## 下一篇

回到 [软件学习路线](../../00_软件学习路线.md) 继续 ROS 2 主线。只有 FishROS 安装后的 C/C++ 工具检查出现缺项，或需要开发普通 Linux C/C++ 项目时，才选修 [Linux C 和 C++ 环境检查与补齐](./04_Linux_C和C++环境配置.md)。
