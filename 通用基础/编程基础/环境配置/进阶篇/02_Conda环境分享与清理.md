# Conda 环境分享与清理

> 状态：草稿
> 篇章级别：进阶篇
> 上一篇：[Conda 首次使用](./01_Conda首次使用.md)
> 下一篇：[环境配置入口](../README.md)
> 更新时间：2026-10-02
> 适用范围：已创建并验证 robot-learning 环境，理解激活与退出；需要分享依赖或移除不再使用的环境时选读。

先完成 [Conda 首次使用](./01_Conda首次使用.md)，准备其中的 `conda_demo` 源码目录和 `check_env.py`。不需要分享或清理时可以暂时跳过。

## 别人也要运行时，交给他什么

只分享 `.py` 文件，对方并不知道要安装哪些第三方包。我们可以把主动安装过的依赖写进一个文本文件，让 Conda 按这个清单创建环境。

在 Anaconda Prompt 中重新激活 `robot-learning`，进入刚才的 `conda_demo` 文件夹：

```bat
conda activate robot-learning
cd /d "C:\Users\你的用户名\Code\conda_demo"
conda env export --from-history > environment.yml
```

仍需替换为自己的目录。`--from-history` 只导出 Conda 历史中主动请求的依赖，例如本例的 Python 和 NumPy；不会把所有间接依赖逐一列出。`>` 把命令输出保存为当前目录里的 `environment.yml`，如果已经有同名文件会覆盖，执行前先确认是否要保留旧清单。

回到 VS Code 左侧文件列表，打开新出现的 `environment.yml`。它用缩进组织名称、软件源和依赖等内容，称为 YAML 文件。查看其中的 `name` 是否为 `robot-learning`，`dependencies` 是否包含 Python 与 NumPy；具体版本写法和软件源以实际导出为准。

分享前还要看是否有 `prefix:` 一行：它记录本机环境的绝对路径，对方不应照用你的用户目录。删除这一整行并保存，让对方按环境名创建。

把清单与项目源码一起分享。对方安装好 Conda，在 Anaconda Prompt 中进入收到的清单所在文件夹，执行：

```bat
conda env create --file environment.yml
conda activate robot-learning
```

创建前用 `conda info --envs` 检查是否已有这个名字；若重名，先在清单的 `name:` 后换一个未用名称，再用新名称激活，不删除已有环境来凑示例。完成后仍要运行 `check_env.py` 核对路径、导入及项目结果。

这份简洁清单便于表达“需要哪些包”，**不保证重建出完全相同的版本和行为**：未限定版本会重新选择，不同系统也可能有不同可用包。`--from-history` 还不会自动纳入 pip 安装的包。若确实使用过 pip，要另行整理这部分依赖；不带该选项的 `conda env export` 可以包含 Conda 和 pip 包，但完整导出也可能带入平台相关依赖。需要严格复现时应再学习版本约束与锁定，本篇不把一次导出当成这一保证。

## 确定不用了，才删除环境

临时停止用 `deactivate`。只有确定不再需要某套 Python 和依赖时，才删除对应环境；本篇已经跑通的 `robot-learning` 可以继续保留。

若以后确实要删除它，先在 Anaconda Prompt 中执行 `conda info --envs` 核对名称与路径，退出目标环境，再执行：

```bat
conda deactivate
conda remove --name robot-learning --all
```

`--all` 要求删除目标环境中的全部软件包和环境本身。确认删除后，再用 `conda info --envs` 检查它是否已不在列表中。删除后要再次使用，就需要重建环境并安装依赖；它不会因为下一次 `activate` 自动回来。源码应始终存放在独立的项目文件夹里，而不是依赖环境目录保存。

## 小练习：清单与删除的边界

1. 本例主动用 Conda 安装 Python 和 NumPy，后来还用 pip 安装了一个包。只分享 `--from-history` 导出的清单，是否已经把这个 pip 包也交代给对方？

2. 只是今天不用环境，应该退出还是删除？如果确实删除，源码应放在哪类目录？

### 参考结果与解释

1. 没有。这个选项整理的是 Conda 主动请求的历史，不自动记录 pip 依赖，需要另行整理。即使只有 Conda 包，清单也不等于完全相同版本的保证。

2. 暂时不用执行 `conda deactivate`；确定不再需要才删除。源码放在独立项目目录，不依赖环境目录保存。

## 扩展资料

| 资料 | 获取位置与版本 | 用途 |
| --- | --- | --- |
| Conda 官方安装选择说明 | [文档](https://docs.conda.io/projects/conda/en/stable/user-guide/install/)；本次核对 [官方源文](https://github.com/conda/conda/blob/0c764ef8a4b61549b1885f6928a3da868444bc1f/docs/source/user-guide/install/index.rst)，2026-10-02 | Miniconda 与 Anaconda Distribution 的范围 |
| Miniconda Windows 图形安装教程 | [官方入口](https://www.anaconda.com/docs/getting-started/miniconda/install/windows-gui-install)，原查询 2026-07-28；本次核对 [Conda 官方 Windows 安装源文](https://github.com/conda/conda/blob/0c764ef8a4b61549b1885f6928a3da868444bc1f/docs/source/user-guide/install/windows.rst)，2026-10-02 | 安装方式、专用终端及验证；不把旧截图当作最新版布局 |
| Conda 官方环境管理文档 | [文档](https://docs.conda.io/projects/conda/en/stable/user-guide/tasks/manage-environments.html)；[固定源文](https://github.com/conda/conda/blob/0c764ef8a4b61549b1885f6928a3da868444bc1f/docs/source/user-guide/tasks/manage-environments.rst)，2026-10-02 | 创建、激活、pip 配合、导出范围与删除 |
| Microsoft / VS Code Python 环境说明 | [官方源文](https://github.com/microsoft/vscode-docs/blob/c642b585b02a55cbc28508a56c927d34262fded6/docs/python/environments.md)，2026-10-02 | 状态栏选择解释器与终端激活的区别 |
| PHREEQCRM / phreeqc-dev 安装截图 | [来源页](https://github.com/phreeqc-dev/phreeqcrm/blob/7dce5130f62f025b7231ffeeb048a0ab56d970b8/swig/python/miniconda-jupyter-notebook-readme.md)；原图 [安装对象](https://github.com/phreeqc-dev/phreeqcrm/blob/7dce5130f62f025b7231ffeeb048a0ab56d970b8/swig/python/images/miniconda-2.png)、[安装目录](https://github.com/phreeqc-dev/phreeqcrm/blob/7dce5130f62f025b7231ffeeb048a0ab56d970b8/swig/python/images/miniconda-3.png)、[附加选项](https://github.com/phreeqc-dev/phreeqcrm/blob/7dce5130f62f025b7231ffeeb048a0ab56d970b8/swig/python/images/miniconda-4.png)；2026-10-02 获取，原图未改动 | Windows 安装器 `py311_23.5.2-0` 的真实界面；版权与仓库许可声明见 [LICENSE](https://github.com/phreeqc-dev/phreeqcrm/blob/7dce5130f62f025b7231ffeeb048a0ab56d970b8/LICENSE)，界面标识归各权利人 |

## 返回与继续

环境选择和导入不清楚时回 [Conda 首次使用](./01_Conda首次使用.md)，其他环境任务见 [配置入口](../README.md)。
