# Windows Python 环境配置

> 状态：草稿  
> 顺序编号：01  
> 上一篇：[导入 VS Code 插件配置模板](../../../工具分享/开发工具/VSCode/03_VSCode插件配置模板导入.md)  
> 下一篇：[Python 零基础学习路线](../Python/01_Python零基础学习路线.md)  
> 更新时间：2026-07-28  
> 适用范围：在 Windows 本机使用 VS Code 学习 Python 基础；本篇直接使用本机 Python，不建立虚拟环境。

## 学习目标

完成本篇后，应能安装并验证 Windows 本机 Python，让 VS Code 选择这个解释器，并运行第一个 `.py` 文件。

## 前置知识

先完成 [VS Code 安装、基础配置与常用插件](../../../工具分享/开发工具/VSCode/01_VSCode安装配置与常用插件.md) 和 [VS Code 插件与编程环境的区别](../../../工具分享/开发工具/VSCode/02_VSCode插件与编程环境的区别.md)。Profile 模板只用于按场景整理扩展，不是安装 Python 的前置条件。

## 本课程为什么直接使用本机 Python

第一次学习变量、判断、循环和函数时，只需要一套能稳定运行的 Python。此时再加入虚拟环境，会让初学者同时处理“解释器、环境、激活、依赖位置”四个问题，反而遮住语言本身。

本课程采用下面的顺序：

```text
安装本机 Python
  ↓
让 VS Code 选择本机 Python
  ↓
完成 5 个 Python 语法单元中的 10 节小课
  ↓
真实项目出现依赖隔离需求后，再学习 Conda
```

![Windows Python 学习环境组成](./images/01_windows_python_setup_flow.svg)

基础课中不创建 `.venv`，也不要求先安装 Conda。后续需要同时维护多个 Python 版本或不同项目依赖时，再读 [Windows Conda 环境管理](./01.5_Windows_Conda环境管理.md)。

## 开始安装前先认识 3 个名称

Python 解释器 = 读取并执行 `.py` 源码的程序。Windows 中的解释器文件通常叫作 `python.exe`。

Python Install Manager = Python 官方在 Windows 上安装和管理 Python 运行时的工具。`py` 命令用于调用管理器或查看已经安装的运行时。

`PATH` = Windows 用来查找可执行程序的一组目录。本课程把 Python 的全局命令目录加入 `PATH`，减少后续在 PowerShell 中找不到附加命令的情况。

## 第 1 步：安装 Python

本篇使用 Python 官方当前推荐的 Python Install Manager。下面的界面图来自 2026 年的 Windows 安装教程；图中的 Python 和安装管理器版本只用于辨认界面，实际下载页可能显示更新版本。

1. 打开 [Python 官方下载页](https://www.python.org/downloads/)。在页面上方找到“Download the latest version for Windows”，点击黄色的“Download Python install manager”按钮。

![Python 官方下载页中的 Install Manager 下载按钮](./images/01_python_install_manager_download.png)

2. 点击 Windows 任务栏上的文件夹图标，打开“下载（Downloads）”文件夹。双击名称类似 `python-manager-版本号.msix` 的文件。
3. 安装窗口出现后，先确认发布者是“Python Software Foundation”，保留左下角“Launch when ready”勾选状态，再点击“Install Python”。

![Windows 中的 Python Install Manager 安装按钮](./images/01_python_install_manager_start.png)

4. 安装器随后打开终端配置窗口。看到下面这行提示时，输入小写字母 `y`，再按 Enter：

```text
Add commands directory to your PATH now? [y/N]
```

![在配置窗口中确认把 Python 命令目录加入 PATH](./images/01_python_add_to_path.png)

这里必须主动输入 `y`。`[y/N]` 中的大写 `N` 表示默认选择是“不添加”；直接按 Enter 会跳过这一步。Python 官方说明，`python` 和 `py` 本身不一定依赖这个目录；本课程仍统一选择添加，因为这也能让带版本号的命令（例如 `python3.14.exe`）和以后安装的全局工具更容易被终端找到。加入成功后，窗口会显示 `PATH has been updated`，新的 `PATH` 要在重新打开终端后才会生效。

5. 接着看到 `Install CPython now? [Y/n]` 时，直接按 Enter，或者输入 `y` 后按 Enter。大写 `Y` 表示这里的默认选择是“安装”。

![确认安装当前稳定版 CPython](./images/01_python_confirm_cpython.png)

CPython = Python 官方维护的标准 Python 实现，也是本课程需要安装的解释器。等待下载和安装完成，不要提前关闭窗口。

6. 最后看到 `View online help? [y/N]` 时，直接按 Enter 选择默认的 `N`，然后关闭安装窗口。

![Python 安装完成后的帮助提示](./images/01_python_install_finished.png)

7. 关闭此前已经打开的 PowerShell 和 VS Code，再重新打开 PowerShell。旧窗口不会自动读取刚修改的 `PATH`。

如果安装后没有自动出现配置窗口，点击 Windows 任务栏“开始”按钮，在搜索框输入 `Python install manager` 并打开它。若配置窗口中没有询问是否安装 CPython，可在新的 PowerShell 中执行：

```powershell
py install 3
```

达标检查：安装过程没有红色错误，已经确认把命令目录加入 `PATH`，并且关闭后重新打开了 PowerShell。

## 第 2 步：验证本机解释器

在新 PowerShell 中执行：

```powershell
python --version
py list
where.exe python
python -m pip --version
```

| 检查 | 正确结果 |
| --- | --- |
| `python --version` | 显示 Python 3 版本 |
| `py list` | 至少列出一个已安装的 Python 运行时 |
| `where.exe python` | 显示 Windows 找到的 Python 入口 |
| `python -m pip --version` | 显示 pip 版本和所属 Python 路径 |

这四条命令分别检查解释器、管理器记录、Windows 命令查找结果和软件包工具。版本号会随安装日期变化，本篇不固定补丁版本。

## 第 3 步：建立第一个练习文件夹

1. 打开文件资源管理器，进入自己的 Windows 用户文件夹，新建 `Code\python_hello` 文件夹；完整路径类似 `C:\Users\<Windows用户名>\Code\python_hello`。
2. 打开 VS Code，点击顶部菜单“文件（File）→ 打开文件夹（Open Folder）”。
3. 选择刚创建的 `python_hello`，点击“选择文件夹”。
4. 在左侧资源管理器点击“新建文件”图标，输入 `hello.py`。

![VS Code 资源管理器中的新建文件按钮](./images/02_official_python_new_file.png)

项目文件夹 = 存放一组相关源码和资料的目录。现在只有一个文件，但从文件夹开始练习，后续添加多个文件时不需要改变操作习惯。

## 第 4 步：让 VS Code 选择本机 Python

1. 打开 `hello.py`。
2. 查看 VS Code 右下角状态栏，点击 Python 版本或解释器路径。
3. 在解释器列表中选择刚安装的本机 Python 3。
4. 避开路径中含有 `.venv`、`conda` 或其他旧环境名称的选项。

![点击 VS Code 状态栏中的 Python 解释器](./images/02_python_status_bar_click_annotated.png)

![VS Code 官方解释器选择列表](./images/02_official_selected_python_interpreter.png)

点击顶部菜单“终端（Terminal）→ 新建终端（New Terminal）”，执行：

```powershell
python -c "import sys; print(sys.executable)"
```

输出路径应与第 2 步 `where.exe python` 找到的本机 Python 相符。解释器选择列表可能显示版本号和完整路径；判断重点是它属于本机安装，而不是某个虚拟环境。

## 第 5 步：运行第一个程序

在 `hello.py` 中输入完整示例：

```python
# 输出文字并显示当前实际使用的解释器路径。
import sys

print("Hello, Python on Windows")
print(f"当前解释器：{sys.executable}")
```

逐行解释：

- `import sys` 导入 Python 自带的系统功能模块。
- 第一条 `print()` 输出问候语。
- 第二条 `print()` 显示实际执行程序的 Python 路径，用于排除 VS Code 选错解释器的问题。

保存后，点击编辑器右上角三角形“Run Python File in Terminal”。也可以在 VS Code 终端执行：

![VS Code 编辑器右上角的 Run Python File 按钮](./images/02_official_python_run_button.png)

```powershell
python .\hello.py
```

预期输出包含 `Hello, Python on Windows` 和本机 `python.exe` 路径。

自己修改：把第一条输出改成 `My first Python program`，保存并再次运行。终端出现新文字，说明你修改的源码已经被本机 Python 执行。

## 最终验收

```powershell
python --version
python -c "import sys; print(sys.executable)"
python -m pip --version
python .\hello.py
```

四条命令全部成功，VS Code 状态栏选择的解释器与 `sys.executable` 相符，并且路径不属于 `.venv` 或 Conda，表示 Windows Python 基础学习环境已经配置完成。

## 常见误区

误区：安装 Python 插件后就能运行 Python。

判断：插件只提供编辑和运行入口，实际执行源码的是单独安装的 Python 解释器。

误区：学习第一行 Python 代码前必须创建虚拟环境。

判断：本课程的 10 节语法小课直接使用本机 Python；出现真实项目依赖隔离需求后再学习 Conda。

误区：Windows 中应优先使用 `python3` 命令。

判断：本课程在 Windows 中统一使用 `python`，进入 Ubuntu 后再使用 `python3`。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| Python 官方 Windows 下载页 | https://www.python.org/downloads/windows/ | 2026-07-28 | 核对当前稳定版、Python Install Manager 和 Windows 安装文件 |
| Python 官方 Windows 使用说明 | https://docs.python.org/3/using/windows.html | 2026-07-28 | 核对 Python Install Manager、`PATH` 提示和 `py install` |
| Ozeki Windows Python 安装教程 | https://ozeki-ai-gateway.com/p_9309-how-to-install-python-on-windows.html | 2026-07-18 | 第 1 步的 Install Manager、`PATH` 与 CPython 安装界面图来源 |
| VS Code 官方 Python 教程 | https://code.visualstudio.com/docs/python/python-tutorial | 2026-07-28 | 核对解释器选择和运行按钮 |
| VS Code 官方 Python 教程源文件与原图 | https://github.com/microsoft/vscode-docs/blob/main/docs/python/python-tutorial.md | 2026-07-17 | 获取新建文件与运行按钮的官方界面原图 |
| VS Code 官方 Python 环境文档 | https://code.visualstudio.com/docs/python/environments | 2026-07-28 | 核对解释器列表和状态栏入口 |

## 下一篇

继续读 [Python 零基础学习路线](../Python/01_Python零基础学习路线.md)，从第一个真实问题开始学习语法。完成 10 节基础小课、需要管理真实项目依赖时，再读 [Windows Conda 环境管理](./01.5_Windows_Conda环境管理.md)。
