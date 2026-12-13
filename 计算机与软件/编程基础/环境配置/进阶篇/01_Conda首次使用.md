# Windows Conda 环境管理

> 状态：草稿
> 篇章级别：进阶篇
> 顺序编号：01.5
> 上一篇：[Python 入门：模块调用](../../Python/入门篇/01.3.2_模块与异常复用并处理失败.md)
> 下一篇：[Conda 环境分享与清理（按需）](./02_Conda环境分享与清理.md)
> 更新时间：2026-10-02
> 适用范围：已经用 Windows 本机 Python 完成基础语法，开始安装 NumPy、PySerial、视觉库或运行不同项目；初学语法阶段可以暂时跳过。

前面的 Python 小课已经能用本机解释器运行。现在你准备给一个数据处理项目安装 NumPy，却又希望保留原来能运行的环境；以后另一个项目还可能要求不同的 Python 或软件包版本。怎样让这些安装各有自己的地方？

本篇会为这个项目建立一个独立环境，装入 NumPy，让 VS Code 使用它；需要分享时，再到下一篇保存依赖清单。Python 的语法仍然沿用前面的知识。

## 开始前需要会什么

先完成 [Windows Python 环境配置](../入门篇/01_Windows_Python环境配置.md) 和 [Python 入门的模块调用](../../Python/入门篇/01.3.2_模块与异常复用并处理失败.md)，会打开项目文件夹、保存 `.py` 文件、选择解释器并运行程序。

本篇是选修。如果你还在练习变量、循环或回调，继续用本机 Python 即可。使用第三方包本身也不意味着必须安装 Conda；当你需要隔离版本、保护已经能运行的项目时，再学习这里的首次使用；分享清单另读环境分享与清理。

## 把新项目的安装放到另一个地方

假设项目 A 已经能运行，项目 B 的说明又要求另一版 Python 或 NumPy。若两者一直共用同一套安装，给 B 调整版本时，就可能改变 A 使用的软件。麻烦来自共用安装，而不是你写了两份 `.py` 文件。

Conda 可以建立另一个目录，在里面准备独立的 Python 和软件包。这一组由 Conda 管理的文件叫作一个**环境**。两个项目分别使用自己的环境，就可以保留不同的版本。源代码仍放在平常的项目文件夹里，不必搬进环境目录。

我们还需要告诉终端“接下来使用哪一个环境”。Conda 的激活操作会调整当前终端查找命令的位置，并执行环境所需的设置，让这里输入的 `python` 使用选中的环境。它不会把所有已打开的终端和 VS Code 同时切换过去，后面还要分别核对。

要获得 Conda，本篇安装 **Miniconda**：它只预装 Conda、Python 和少量基础包，需要什么再安装什么。另一种 **Anaconda Distribution** 还预装许多数据科学包和 Navigator 图形管理工具，体积更大；本课用不上这些预装内容。

安装后会有一个叫 `base` 的基础环境，Conda 自己就在那里运行。本课程把项目依赖放入另建的环境，保留 `base` 用来管理它们。

先看流程图中三个位置：安装器提供管理工具，项目环境存放 Python 和软件包，编辑器负责选择用哪套 Python 运行文件。

![Windows 中 Conda 的作用和使用流程](../images/01.5_windows_conda_flow_生成示意.png)

AI 生成教学示意，非实拍。

图中的 `robot-learning` 是本篇准备创建的环境名。箭头表示操作顺序；从 Anaconda Prompt 走到 VS Code 时，仍需要在编辑器中单独选择解释器。

## 下载安装器，保留原来的本机 Python

1. 打开 [Miniconda 官方 Windows 图形安装教程](https://www.anaconda.com/docs/getting-started/miniconda/install/windows-gui-install)，从其中的下载入口进入 [Anaconda 下载页](https://www.anaconda.com/download)。
2. 找到 **Miniconda**，选择适用于自己 Windows 处理器架构的图形安装器。普通 Intel、AMD 的 64 位 Windows 电脑对应 `Windows 64-bit Graphical Installer`；ARM 电脑应先核对当前官方支持，不能只凭“都是 Windows”选同一个文件。
3. 下载完成后，打开 Windows 文件资源管理器的“下载”文件夹，双击 `.exe` 安装器。

下载页的布局和文件版本号会变化，认准官网域名、Miniconda 名称、Windows 与架构。本篇不要求下载截图中那一旧版本。

安装窗口里先点击 `Next`，阅读许可条款，接受后点击 `I Agree`。来到安装对象页面，选择 `Just Me`，也就是只为当前 Windows 用户安装，再点击 `Next`。

![Miniconda 安装器中的 Just Me 选项](../images/01.5_miniconda_just_me.png)

图中选中的是 `Just Me (recommended)`；另一项 `All Users` 是给所有用户安装，需要管理员权限。这里使用前者。三张安装图来自 PHREEQCRM 教学资料，窗口显示 `py311_23.5.2-0`，用于辨认选项，当前安装器文字可能略有变化。

接着保持安装器给出的默认目录，点击 `Next`。这一页决定的是 Miniconda 放在哪里，不是项目源码保存在哪里。

![Miniconda 安装目录选择窗口](../images/01.5_miniconda_install_location.png)

图中的 `C:\Users\schar\miniconda3` 属于截图作者，你应保留自己安装器提供的路径，不输入这个用户名。

到附加选项页面时，重点辨认下面两项；当前版本若没有出现，就继续向导：

| 选项中的关键文字 | 本课程怎样选、为什么 |
| --- | --- |
| `Add Miniconda3 to my PATH environment variable` | 不勾选。通过专用终端使用 Conda，避免改变其他终端原来查找 Python 的方式 |
| `Register Miniconda3 as my default Python` | 不勾选。前面已经装好了本机 Python，本课改用明确选择环境的方式 |

先看截图中复选框的位置，再按上表设置：**图里的默认 Python 项已勾选，本课程应把它取消。**

![Miniconda 附加安装选项原图，默认 Python 项需要按正文取消](../images/01.5_miniconda_advanced_options.png)

`Create start menu shortcuts` 用于创建开始菜单入口，保持启用；其他选项按当前安装器默认值处理。确认前面两项未选中后点击 `Install`，等待完成，再按向导退出。

## 创建环境，再确认终端使用了它

点击 Windows“开始”，搜索并打开 **Anaconda Prompt**。本篇命令在这个以命令提示符为基础的窗口中输入；不要先拿普通 PowerShell 找不到 `conda` 的结果判断安装失败。Miniconda 不加入全局 PATH 时，普通终端可能尚未设置 Conda 入口。

窗口开头通常会有 `(base)`。逐条输入以下命令，每条输入后按回车：

```bat
conda --version
conda info --envs
conda list
```

第一条应显示 Conda 版本，第二条列出环境名称和路径，第三条列出当前环境里的软件包。版本号和包数以实际安装为准。如果在 Anaconda Prompt 里第一条也提示无法识别命令，先确认打开的是安装器创建的入口、安装是否完成，而不是反复修改项目代码。

现在创建名为 `robot-learning` 的环境：

```bat
conda create --name robot-learning python
```

`create` 要求创建环境，`--name` 后面是给它起的名字，最后的 `python` 表示要在里面安装 Python。Conda 会列出准备安装的包；看到 `Proceed ([y]/n)?` 时核对环境名与目标目录，输入 `y` 后按回车。若先出现软件源服务条款提示，阅读并决定是否接受，再继续。

本例没有指定版本，让 Conda 按当前软件源选择可用的 Python。真实项目要求 Python 3.12 时，创建命令中的 `python` 才改成 `python=3.12`；这只是版本约束的写法，不是所有项目都要安装 3.12。

创建完成还没有自动进入它。接着执行：

```bat
conda activate robot-learning
python --version
where.exe python
python -c "import sys; print(sys.executable)"
```

提示符通常应变成 `(robot-learning)`。`where.exe python` 列出这个终端能找到的 Python 命令位置，可能有多条；最后一条命令直接让正在运行的 Python 打印自己的路径。`-c` 表示执行引号中的短代码，`sys.executable` 就是这次执行所用的解释器位置。

最后一条的**预期路径示例**是：

```text
C:\Users\你的用户名\miniconda3\envs\robot-learning\python.exe
```

实际安装目录可以不同，拿它与 `conda info --envs` 中 `robot-learning` 的路径比较。环境名只是提示，实际解释器路径才让我们确认这次确实用了它。

## 给这个环境装入 NumPy

环境里已经有 Python，但尚未主动安装本篇需要的 NumPy。它是常用的数值计算软件包，这里只验证能否导入，不提前学习它的计算接口。

继续在已经激活 `robot-learning` 的 Anaconda Prompt 中执行：

```bat
conda install numpy
```

核对安装计划指向 `robot-learning`，在确认提示处输入 `y`。完成后执行：

```bat
python -c "import numpy; print(numpy.__version__)"
```

预期会输出一个 NumPy 版本号。结合刚才的解释器路径，这说明这套 Python 能导入 NumPy；它没有证明电脑上每一套 Python 都装有 NumPy。

本课程优先用 `conda install` 安装 Conda 软件源提供的包。如果项目规定某个包只能通过 pip 安装，先确认目标环境，再使用它的 `python -m pip install 包名`，把“包名”换成项目要求，不要照抄占位文字。这种写法让当前 Python 调用 pip，减少用错另一套 pip 的机会。如果提示 `No module named pip`，先在当前环境执行 `conda install pip`。

混用时先完成 Conda 安装，再补 pip 包，不在 `base` 中安装项目依赖，也不加 `--user`。后续若还要调整 Conda 依赖，优先按清单新建环境核对，避免在同一环境里来回改变两种工具各自管理的安装。本篇只装 NumPy，暂时不需要 pip。

## 终端已经选对，VS Code 也选对了吗

Anaconda Prompt 的成功只证明那个窗口使用了正确的环境。VS Code 可能仍然记着基础课的本机解释器，所以还要告诉它这次项目用哪一个。

1. 在文件资源管理器中，进入自己的用户文件夹，在 `Code` 下新建 `conda_demo` 文件夹。源码放在这里，不放入 Miniconda 的 `envs`。
2. 打开 VS Code，点击顶部“文件（File）→ 打开文件夹（Open Folder）”，选择 `conda_demo`。
3. 在左侧资源管理器点击“新建文件”图标，创建 `check_env.py`，打开它。
4. 点击右下角状态栏中的 Python 版本或解释器信息。

![点击 VS Code 右下角状态栏中的 Python 解释器入口](../images/02_python_status_bar_click_annotated.png)

这张原有截图使用 WSL Ubuntu，并打开了 ROS 示例，本篇只借用共同的状态栏入口；这里仍在 Windows 本机操作，不连接 WSL，也不创建图中的工程。点击后看环境列表，选择名称含 `robot-learning`、路径与刚才实际解释器对应的选项。

![VS Code 官方 Python 解释器选择列表](../images/02_official_selected_python_interpreter.png)

官方图里的红框标出本机 `Global` 解释器，上面的 `base` 是它发现的 Conda 基础环境；两者都不是本篇要选的 `robot-learning`。这里借用列表入口，不照抄它的选择。若列表没有 `robot-learning`，选择“输入解释器路径（Enter interpreter path）→ 查找（Find）”，在文件选择窗口中找到刚才 `sys.executable` 显示的 `python.exe`，再确认选择。

在 `check_env.py` 中输入并保存：

```python
import sys

print(f"实际解释器：{sys.executable}")

import numpy

print(f"NumPy 版本：{numpy.__version__}")
```

使用前面 Python 环境课教过的编辑区右上角“运行 Python 文件（Run Python File in Terminal）”按钮运行。预期第一行指向 `robot-learning` 的 Python，第二行显示 NumPy 版本。这才把“编辑器已选择”与“程序确实这样运行”连起来。

接着关闭旧终端：点击下方终端面板中的垃圾桶图标，再点击顶部“终端（Terminal）→ 新建终端（New Terminal）”。在新终端中执行：

```bat
python -c "import sys; print(sys.executable)"
python -c "import numpy; print(numpy.__version__)"
```

这里也应使用同一套解释器并导入成功。扩展的自动激活受终端类型和设置影响，不能只凭状态栏推断。如果按钮运行正确，手动输入 `python` 却显示另一套路径，先处理终端环境，不重复安装 NumPy。

若新终端能识别 `conda`，执行 `conda activate robot-learning`，再重新检查。如果它不能识别，或 PowerShell 的激活脚本被阻止，可以先回到已经可用的 Anaconda Prompt 继续终端操作；不要为此全局放宽脚本策略。需要在这里运行同一个文件时，输入下面命令，按自己创建的目录替换路径：

```bat
cd /d "C:\Users\你的用户名\Code\conda_demo"
conda activate robot-learning
python check_env.py
```

`cd /d` 在这个命令提示符窗口中切换盘符和目录。源码位置与环境位置可以不同，切换文件夹不会替你激活环境。

### 导入失败时，根据路径决定下一步

若程序停在 `import numpy`，最后显示 `ModuleNotFoundError: No module named 'numpy'`，先看前面已经打印的“实际解释器”路径：

- 路径属于基础课的本机 Python：先重新选择 `robot-learning`，再运行同一文件。刚才的安装只发生在 Conda 环境里。
- 路径确实属于 `robot-learning`：回到 Anaconda Prompt 激活它，用 `conda list numpy` 检查记录，再用本篇导入命令复查。确认没有安装记录时才补装；若包在列表中却仍失败，保留完整错误继续查，不把所有导入问题都认作缺包。

需要检索时，组合 Windows、实际 Python 与 Conda 版本，以及完整错误文字，优先核对官方资料的适用条件。这比只搜索“Python 不能用”更容易找到同一问题。

## 退出今天的工作，保留明天要用的环境

结束时，在已激活的 Anaconda Prompt 中执行：

```bat
conda deactivate
```

它只退出当前环境，通常回到 `base`，不会删除 Python、NumPy 或源码。明天打开 Anaconda Prompt，先用 `conda info --envs` 看已有环境，再执行 `conda activate robot-learning`。需要查看其中的软件包时用 `conda list`，不必每天重新创建。

环境隔离需要占用磁盘，也需要记住项目与环境的对应关系。按实际版本需要划分即可，不必为每个语法练习都建一个环境；Conda 也没有引入另一种 Python 语法。

分享项目或确定要删除环境时，可选读 [Conda 环境分享与清理](./02_Conda环境分享与清理.md)；首次使用先保留已经验证的环境。

## 小练习：安装成功了，为什么编辑器还报错

以下是用于判断的示例记录，不要求制造真实故障。假设其他设置保持不变：

```text
Anaconda Prompt 中：
实际解释器：C:\Users\Student\miniconda3\envs\robot-learning\python.exe
NumPy 版本：2.x（用来表示某个实际版本，不是固定输出）

VS Code 运行 check_env.py：
实际解释器：C:\Users\Student\AppData\Local\Python\pythoncore-3.14-64\python.exe
ModuleNotFoundError: No module named 'numpy'
```

1. 这组证据是否支持“NumPy 安装在 `robot-learning` 中并能导入”？VS Code 失败后，第一步应改哪一处，随后用什么结果判断是否改对？
2. 在 Anaconda Prompt 输入 `conda deactivate` 后，环境列表仍有 `robot-learning`。这是退出失败了吗？明天继续用它应输入什么？

### 参考结果与判断依据

1. 支持。前一窗口的实际解释器指向 `robot-learning`，并且导入成功；后一窗口用了本机 Python。先在 VS Code 状态栏改选 `robot-learning` 的解释器，重新运行 `check_env.py`，核对实际路径和 NumPy 版本。若还要手动输入命令，再单独检查新终端，不能靠反复安装猜测。
2. 不是。退出只改变当前终端使用哪个环境，不删除环境文件。明天用 `conda activate robot-learning`；只有确定不用时才使用删除命令。

若实际做了第一题的解释器切换，结束后让 `conda_demo` 保持选择 `robot-learning`；回到原来的基础语法文件夹时，按基础环境课选择本机解释器。本练习不需要删除环境或重复安装。

## 扩展资料

| 资料 | 获取位置与版本 | 用途 |
| --- | --- | --- |
| Conda 官方安装选择说明 | [文档](https://docs.conda.io/projects/conda/en/stable/user-guide/install/)；本次核对 [官方源文](https://github.com/conda/conda/blob/0c764ef8a4b61549b1885f6928a3da868444bc1f/docs/source/user-guide/install/index.rst)，2026-10-02 | Miniconda 与 Anaconda Distribution 的范围 |
| Miniconda Windows 图形安装教程 | [官方入口](https://www.anaconda.com/docs/getting-started/miniconda/install/windows-gui-install)，原查询 2026-07-28；本次核对 [Conda 官方 Windows 安装源文](https://github.com/conda/conda/blob/0c764ef8a4b61549b1885f6928a3da868444bc1f/docs/source/user-guide/install/windows.rst)，2026-10-02 | 安装方式、专用终端及验证；不把旧截图当作最新版布局 |
| Conda 官方环境管理文档 | [文档](https://docs.conda.io/projects/conda/en/stable/user-guide/tasks/manage-environments.html)；[固定源文](https://github.com/conda/conda/blob/0c764ef8a4b61549b1885f6928a3da868444bc1f/docs/source/user-guide/tasks/manage-environments.rst)，2026-10-02 | 创建、激活、pip 配合、导出范围与删除 |
| Microsoft / VS Code Python 环境说明 | [官方源文](https://github.com/microsoft/vscode-docs/blob/c642b585b02a55cbc28508a56c927d34262fded6/docs/python/environments.md)，2026-10-02 | 状态栏选择解释器与终端激活的区别 |
| PHREEQCRM / phreeqc-dev 安装截图 | [来源页](https://github.com/phreeqc-dev/phreeqcrm/blob/7dce5130f62f025b7231ffeeb048a0ab56d970b8/swig/python/miniconda-jupyter-notebook-readme.md)；原图 [安装对象](https://github.com/phreeqc-dev/phreeqcrm/blob/7dce5130f62f025b7231ffeeb048a0ab56d970b8/swig/python/images/miniconda-2.png)、[安装目录](https://github.com/phreeqc-dev/phreeqcrm/blob/7dce5130f62f025b7231ffeeb048a0ab56d970b8/swig/python/images/miniconda-3.png)、[附加选项](https://github.com/phreeqc-dev/phreeqcrm/blob/7dce5130f62f025b7231ffeeb048a0ab56d970b8/swig/python/images/miniconda-4.png)；2026-10-02 获取，原图未改动 | Windows 安装器 `py311_23.5.2-0` 的真实界面；版权与仓库许可声明见 [LICENSE](https://github.com/phreeqc-dev/phreeqcrm/blob/7dce5130f62f025b7231ffeeb048a0ab56d970b8/LICENSE)，界面标识归各权利人 |

## 下一篇

现在已经能把一个项目交给独立环境运行。需要分享或清理时继续读 [Conda 环境分享与清理](./02_Conda环境分享与清理.md)，也可以回到[编程环境配置](../README.md)选择其他环境。在 Ubuntu 上学 ROS 2 时，先用 [FishROS 安装桌面版](../../../ROS2/入门篇/02.5_使用FishROS安装ROS2.md)。课程使用 APT 管理的系统 `/usr/bin/python3`，不用复制 Windows Conda 环境。检查发现缺项时，再看 [Linux Python 环境检查与补齐](./03_Linux_Python环境配置.md)。
