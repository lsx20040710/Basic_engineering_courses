# Windows Python 环境配置

> 状态：草稿
> 篇章级别：入门篇
> 顺序编号：01
> 上一篇：[导入 VS Code 插件配置模板](../../../开发工具/VSCode/进阶篇/03_VSCode插件配置模板导入.md)
> 下一篇：[Python 零基础学习路线](../../Python/入门篇/01_Python零基础学习路线.md)
> 更新时间：2026-10-02
> 适用范围：在 Windows 本机使用 VS Code 学习 Python 基础；本篇直接使用本机 Python，不建立虚拟环境。

前面的 VS Code 教程准备好了编辑器，也解释了运行按钮需要调用真正的语言工具。现在我们来补上 Python 解释器，让一个保存在电脑上的 `.py` 文件真的运行起来。

本篇沿着“安装 Python → 选择解释器 → 运行 `hello.py`”往前走。完成后，你应能看到程序输出，并确认 VS Code 使用的是刚安装的本机 Python，而不是电脑上另一套旧环境。

## 开始前需要会什么

先完成 [VS Code 安装、基础配置与常用插件](../../../开发工具/VSCode/入门篇/01_VSCode安装配置与常用插件.md) 和 [VS Code 插件与编程环境的区别](../../../开发工具/VSCode/入门篇/02_VSCode插件与编程环境的区别.md)，知道扩展页、终端和状态栏在哪里。Profile 模板只用于整理扩展，不是安装 Python 的前置条件。

本篇使用 Windows 本地窗口。左下角如果显示 `WSL: ...`，先点击“文件 → 新建窗口”，在本地窗口完成下面步骤，不把 Windows 安装与 Ubuntu 安装混在一起。

## 先准备一套能运行的 Python

第一次练习变量、判断、循环和函数，只需要一套能稳定执行程序的解释器。这里直接使用本机 Python，不创建 `.venv`，也不要求先学 Conda；等到真实项目需要隔离版本或依赖，再读 [Conda 首次使用](../进阶篇/01_Conda首次使用.md)。

![Windows Python 学习环境组成](../images/01_windows_python_setup_flow_生成示意.png)

AI 生成教学示意，非实拍。

图中编辑器负责输入和保存文件，解释器负责执行文件。我们先安装这套工具，再让编辑器选中它，随后完成 5 个语法单元中的 10 节小课。

下载时会看到 **Python Install Manager**。它是 Python 官方提供的 Windows 安装管理工具，负责安装和管理 Python 运行时；本机真正执行源码的解释器通常叫 `python.exe`。用 `py list` 可以查看管理器找到的运行时。

安装器还可能询问是否修改 **PATH**。这是 Windows 查找命令时使用的一组目录：加入某个目录后，终端才更容易直接找到其中的程序。下面按提示选择并重新打开终端，不需要先手工编辑整张路径表。

## 第 1 步：安装 Python

本篇使用 Python 官方提供的 Python Install Manager。下面的界面图来自 Windows 安装教程，用于辨认下载、安装和配置入口；实际按钮文字、版本和提示顺序可能变化。以当前窗口中的提示为准，最后用版本和程序输出确认结果。

1. 打开 [Python 官方下载页](https://www.python.org/downloads/)。在页面上方找到“Download the latest version for Windows”，点击黄色的“Download Python install manager”按钮。

![Python 官方下载页中的 Install Manager 下载按钮](../images/01_python_install_manager_download.png)

2. 点击 Windows 任务栏上的文件夹图标，打开“下载（Downloads）”文件夹。双击名称类似 `python-manager-版本号.msix` 的文件。
3. 安装窗口出现后，先确认发布者是“Python Software Foundation”，保留左下角“Launch when ready”勾选状态，再点击“Install Python”。

![Windows 中的 Python Install Manager 安装按钮](../images/01_python_install_manager_start.png)

4. 安装后若出现终端配置窗口，并看到下面这行提示，输入小写字母 `y`，再按 Enter：

```text
Add commands directory to your PATH now? [y/N]
```

![在配置窗口中确认把 Python 命令目录加入 PATH](../images/01_python_add_to_path.png)

这里必须主动输入 `y`。`[y/N]` 中的大写 `N` 表示默认选择是“不添加”；直接按 Enter 会跳过这一步。Python 官方说明，`python` 和 `py` 本身不一定依赖这个目录；本课程仍统一选择添加，因为这也能让带版本号的命令（例如 `python3.14.exe`）更容易被终端找到。以后软件包提供的附加命令可能还有各自的目录，需要时再按对应工具说明处理。加入成功后，窗口会显示 `PATH has been updated`，新的 `PATH` 要在重新打开终端后才会生效。

5. 若看到 `Install CPython now? [Y/n]`，直接按 Enter，或者输入 `y` 后按 Enter。大写 `Y` 表示默认选择是“安装”。这里的 CPython 是 Python 官方维护的标准实现，也是本课要用的解释器。

![确认安装当前稳定版 CPython](../images/01_python_confirm_cpython.png)

等待解释器下载和安装完成，不要提前关闭窗口。

6. 若最后出现 `View online help? [y/N]`，可以直接按 Enter 选择默认的 `N`，再关闭配置窗口。它只询问是否打开在线帮助，不决定解释器是否安装。

![Python 安装完成后的帮助提示](../images/01_python_install_finished.png)

7. 关闭此前已经打开的 PowerShell 和 VS Code，再重新打开 PowerShell。旧窗口不会自动读取刚修改的 `PATH`。

如果安装后没有出现相同的配置窗口，不必为了追上截图反复安装。点击 Windows“开始”按钮，搜索并打开 PowerShell，执行 `py list`。若没有已安装的 Python 3 运行时，再执行：

```powershell
py install 3
```

如果 `py list` 被当成打开名为 `list` 的脚本，可能是旧版 Python Launcher 占用了 `py`；改用 `pymanager list` 查看新管理器记录，安装命令对应为 `pymanager install 3`。不要只凭这个错误就删除已有项目环境。

本步完成标志是管理器已安装、Python 3 运行时已准备好，并且重新打开了 PowerShell。接下来通过命令确认，而不是仅凭安装窗口消失判断成功。

## 第 2 步：验证本机解释器

点击 Windows“开始”，搜索并打开新的 PowerShell。下面四条命令一次输入一条，每条按 Enter 后查看结果：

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
| `where.exe python` | 显示 Windows 查找到的命令入口；可能是管理器别名，并非实际解释器文件 |
| `python -m pip --version` | 显示 pip 版本和所属 Python 路径 |

这四条命令分别检查解释器、管理器记录、命令入口和软件包工具。`where.exe` 是 Windows 的命令查找工具；它显示的可能是别名或转发入口，不能直接拿这个路径判断实际运行了哪份解释器。版本号会随安装日期变化，本篇不固定补丁版本。

若 `python` 找不到或打开商店，先重开 PowerShell，再核对管理器安装和 Windows“设置 → 应用 → 高级应用设置 → 应用执行别名”中的 Python 入口。若 `py list` 使用的是旧 Launcher，按上一步用 `pymanager list` 检查。若 pip 检查失败，先保留完整错误并确认当前解释器，暂时不要安装第三方库；本课示例只使用 Python 自带功能。

## 第 3 步：建立第一个练习文件夹

1. 打开文件资源管理器，进入自己的 Windows 用户文件夹，新建 `Code\python_hello` 文件夹；完整路径类似 `C:\Users\<Windows用户名>\Code\python_hello`。
2. 打开 VS Code，点击顶部菜单“文件（File）→ 打开文件夹（Open Folder）”。
3. 选择刚创建的 `python_hello`，点击“选择文件夹”。
4. 在左侧资源管理器点击“新建文件”图标，输入 `hello.py`。

![VS Code 资源管理器中的新建文件按钮](../images/02_official_python_new_file.png)

新建后先对照文件列表和编辑器标签，确认两处都出现了刚输入的文件名：

![VS Code 官方截图中已创建的 hello.py 与打开的标签页](../images/01_official_python_file_created.png)

左侧红框中的 `hello.py` 是文件，右侧红框是它的编辑区。标签上的白点表示还有未保存的修改，输入代码后记得保存。图中的 `.venv` 属于官方示例；本篇继续使用本机解释器，不创建这个文件夹。

这个存放相关源码和资料的目录，就是本次的项目文件夹。这里的用户名和目录由你自己创建，不需要和示例完全相同；从文件夹开始，后面新增课程文件时仍可使用相同操作。

## 第 4 步：让 VS Code 选择本机 Python

1. 打开 `hello.py`。
2. 查看 VS Code 右下角状态栏，点击 Python 版本或解释器路径。
3. 在解释器列表中选择刚安装的本机 Python 3。
4. 避开路径中含有 `.venv`、`conda` 或其他旧环境名称的选项。

![点击 VS Code 状态栏中的 Python 解释器](../images/02_python_status_bar_click_annotated.png)

![VS Code 官方解释器选择列表](../images/02_official_selected_python_interpreter.png)

点击顶部菜单“终端（Terminal）→ 新建终端（New Terminal）”，执行：

```powershell
python -c "import sys; print(sys.executable)"
```

这里的 `-c` 让解释器执行引号中的短代码，`sys.executable` 显示实际运行的解释器路径。现在只把它作为环境诊断命令使用，语法课再逐步介绍代码。

检查这个实际路径与 VS Code 所选解释器是否对应，不要求它与 `where.exe python` 的命令入口完全相同。旧终端可能保留此前的环境；选择解释器后关闭旧终端，再新建终端检查。若仍不一致，先使用下步的“Run Python File in Terminal”运行 `hello.py`，根据程序自己显示的路径确认运行按钮使用的解释器。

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

保存后，点击编辑器右上角三角形“Run Python File in Terminal”。预期下方终端显示问候语和实际解释器路径。

![VS Code 编辑器右上角的 Run Python File 按钮](../images/02_official_python_run_button.png)

运行后，先辨认终端里哪些文字是输出。下面官方截图使用了另一段问候程序：

![VS Code 官方真实终端中的启动命令、程序输出和返回的提示符](../images/01_official_python_terminal_output.png)

中间单独的 `Roll a dice!` 才是程序输出。上面的长路径是启动命令，下面再次出现 `PS C:\hello>` 表示这次执行结束。本篇应看到的是自己的问候语和解释器路径；图中的 `.venv` 和 `C:\hello` 不需要照抄，也不能据它们替你判断选对了环境。

熟悉图形入口后，也可以在已经打开 `python_hello` 文件夹的 VS Code 终端执行：

```powershell
python .\hello.py
```

`.\hello.py` 表示当前目录里的 `hello.py`。如果报“找不到文件”，先检查终端是否位于这个文件夹、文件是否已保存；不要把目录问题当成解释器安装失败。

预期输出包含 `Hello, Python on Windows` 和本机 `python.exe` 路径。

自己修改：把第一条输出改成 `My first Python program`，保存并再次运行。终端出现新文字，说明你修改的源码已经被本机 Python 执行。

## 最终验收

在 `python_hello` 文件夹的新 PowerShell 终端中逐条执行：

```powershell
python --version
python -c "import sys; print(sys.executable)"
python -m pip --version
python .\hello.py
```

四条命令全部成功，VS Code 状态栏选择的解释器与 `sys.executable` 相符，并且路径不属于 `.venv` 或 Conda，表示 Windows Python 基础学习环境已经配置完成。

## 小练习：认出实际运行的解释器

保留已经跑通的 `hello.py`，不另装 Python，也不建立虚拟环境。

1. 在 VS Code 中运行它，记下 `sys.executable` 显示的路径；在同一练习文件夹的终端输入本篇验收用的 `python -c "import sys; print(sys.executable)"`。两处结果分别是谁的路径？若不同，先查什么？
2. 假设 `where.exe python` 显示命令别名位置，而程序输出另一个实际解释器路径。只凭这两段文字不同，能否认定安装失败？

### 参考结果与解释

1. 前者是运行按钮实际使用的解释器，后者是这个终端的 `python` 实际使用的解释器。不同就先核对 VS Code 选择及终端环境，选择后关闭旧终端再新建，并重新读回；不直接重装。
2. 不能。命令入口可能是别名或转发入口，`sys.executable` 才是这次执行所用路径。基础课确认本机解释器能运行即可，Conda、虚拟环境和 Ubuntu 留到相应需要出现时。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| Python 官方 Windows 下载页 | https://www.python.org/downloads/windows/ | 2026-07-28 | 核对当前稳定版、Python Install Manager 和 Windows 安装文件 |
| Python 官方 Windows 使用说明 | https://docs.python.org/3/using/windows.html | 2026-10-01 | 核对 Python Install Manager、`PATH` 提示和 `py install` |
| Ozeki Windows Python 安装教程 | https://ozeki-ai-gateway.com/p_9309-how-to-install-python-on-windows.html | 2026-07-18 | 第 1 步的 Install Manager、`PATH` 与 CPython 安装界面图来源 |
| VS Code 官方 Python 教程 | https://code.visualstudio.com/docs/python/python-tutorial | 2026-07-28 | 核对解释器选择和运行按钮 |
| VS Code 官方 Python 教程源文件与原图 | https://github.com/microsoft/vscode-docs/blob/main/docs/python/python-tutorial.md | 2026-07-17 | 获取新建文件与运行按钮的官方界面原图 |
| VS Code 官方 Python 环境文档 | https://code.visualstudio.com/docs/python/environments | 2026-10-01 | 核对解释器列表和状态栏入口 |
| Microsoft / VS Code Python 教程真实配图 | 来源页：[Python 教程](https://code.visualstudio.com/docs/python/python-tutorial)；原图：[创建后的文件](https://github.com/microsoft/vscode-docs/blob/b8a4313cf7a13ae864d0a064cb8a24c1ee50dfd7/docs/python/images/tutorial/hello-py-file-created.png)、[终端输出](https://github.com/microsoft/vscode-docs/blob/b8a4313cf7a13ae864d0a064cb8a24c1ee50dfd7/docs/python/images/tutorial/output-in-terminal.png) | 固定提交 `b8a4313`，2026-10-01 获取；原图未改动 | 辨认文件与编辑区、启动命令与程序输出；署名 Microsoft，文档许可见 [CC BY 3.0 US 声明](https://github.com/microsoft/vscode-docs/blob/b8a4313cf7a13ae864d0a064cb8a24c1ee50dfd7/LICENSE.md) |

## 下一篇

继续读 [Python 零基础学习路线](../../Python/入门篇/01_Python零基础学习路线.md)，从第一个真实问题开始学习语法。完成 10 节基础小课、需要管理真实项目依赖时，再读 [Conda 首次使用](../进阶篇/01_Conda首次使用.md)。
