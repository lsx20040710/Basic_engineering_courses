# 导入 VS Code 插件配置模板

> 状态：草稿
> 顺序编号：03
> 上一篇：[VS Code 插件与编程环境的区别](./02_VSCode插件与编程环境的区别.md)
> 下一篇：[编程环境配置目录](../../../软件/编程基础/环境配置/README.md)
> 更新时间：2026-07-28
> 适用范围：在桌面版 VS Code 中导入任意可信来源的本地 `.code-profile`，并在创建前检查其中的扩展、设置和其他内容。

## 学习目标

读完本篇后，应能通过 VS Code 图形界面导入本地 Profile 文件，在创建前检查其中的扩展和设置，切换到新 Profile 并验证主要扩展，同时知道哪些编程环境仍需单独安装。

## 前置知识

先读 [VS Code 安装、基础配置与常用插件](./01_VSCode安装配置与常用插件.md) 和 [VS Code 插件与编程环境的区别](./02_VSCode插件与编程环境的区别.md)，知道插件只给编辑器增加功能，解释器、编译器和硬件工具链才负责真正运行或构建程序。

## 手工重复配置会遇到什么问题

同一台电脑可能先后用于 Python、C/C++ 和远程 Linux 开发。每次都从默认配置中手工安装、禁用和重新设置扩展，会产生三个问题：

- 不同场景的扩展混在一起，语言服务或界面入口可能重叠。
- 换电脑或重装 VS Code 后，很难准确恢复原来的扩展组合。
- 为了排查问题临时禁用扩展后，容易忘记恢复到哪个状态。

## Profile 导入为解决什么问题而存在

VS Code Profile（配置文件）= 一套可以单独命名、切换和关联到工作区的扩展、设置及界面配置。

`.code-profile` = VS Code 导出的 Profile 文件。它记录配置内容或内容来源，供 VS Code 创建另一套 Profile；它不是扩展安装包，也不是 Python、C++ 或其他语言的运行环境。

导入的作用是从现成模板快速建立一套独立 Profile。之后切换开发场景时切换 Profile，不必反复改动默认配置。

Profile 文件可能同时包含扩展列表、编辑器设置、代码片段和界面状态。只导入来源可信、用途明确的文件，并在创建前预览内容；文件来自他人或另一台电脑时，尤其要检查工具路径、终端设置和不认识的扩展。

## 导入前先做三项准备

1. 确认桌面版 VS Code 可以正常打开，并保持网络可用。导入文件保存在本地，但首次安装模板中的 Marketplace 扩展仍需要联网。
2. 点击顶部菜单“文件（File）→ 新建窗口（New Window）”，先打开一个没有工程文件夹的空窗口。VS Code 会把当前 Profile 与打开的文件夹或工作区关联，空窗口可以避免误把模板绑定到正在处理的工程。
3. 准备一份来源可信且与当前任务对应的 `.code-profile`。一次只导入并检查一份，避免同时建立多套无法区分用途的配置。

## 第 1 步：打开 Profiles 编辑器

在空窗口中点击顶部菜单“文件（File）→ 首选项（Preferences）→ 配置文件（Profiles）”。

![从文件菜单进入 VS Code Profiles 编辑器](./images/04_official_profiles_menu_entry.png)

上图来自 VS Code 官方文档，使用英文界面；安装简体中文语言包后，对应文字为“文件 → 首选项 → 配置文件”。

也可以点击左下角齿轮，再点击“配置文件（Profiles）”。这两个入口打开的是同一个 Profiles 编辑器。

## 第 2 步：选择导入本地 Profile

在 Profiles 编辑器中找到蓝色的“新建配置文件（New Profile）”按钮：

1. 点击按钮右侧的向下箭头。
2. 点击“导入配置文件（Import Profile...）”。

![从 New Profile 下拉菜单选择 Import Profile](./images/04_official_profiles_import_action.png)

在随后出现的导入对话框中选择本地文件入口。界面文字可能显示为“选择文件（Select File...）”；在文件选择器中找到准备好的 `.code-profile`，核对文件名后确认。

## 第 3 步：检查准备导入的内容

选中文件后，VS Code 会打开 Profile 创建表单。先核对顶部名称，再展开“内容（Contents）”中的“扩展（Extensions）”和“设置（Settings）”。

![在 Profile 创建表单中检查内容并预览](./images/04_official_profiles_content_review.png)

上图是官方 `Data Science` 模板示例，只用于说明 Contents、Preview 和 Create 的位置；实际导入时，顶部名称和扩展列表会变成所选文件的内容。

创建表单中的内容来源表示：

| 内容来源 | 实际含义 |
| --- | --- |
| 模板名称 | 对这一类内容使用 `.code-profile` 中的配置 |
| `Default` | 对这一类内容沿用 Default Profile |
| `None` | 让这一类内容保持为空 |

第一次导入不熟悉的 Profile 时，可以采用这套保守基准：

| 内容类别 | 建议来源 | 原因 |
| --- | --- | --- |
| `Extensions` | 所选模板 | 导入该场景需要的插件组合 |
| `Settings` | `Default` | 避免直接带入导出电脑上的工具路径和个人偏好 |
| `Keyboard Shortcuts`、`Tasks`、`Snippets` 等其他类别 | `Default` | 先保留自己原有的通用操作方式，需要时再单独检查模板内容 |

确认内容后先点击“预览（Preview）”。VS Code 会在一个新窗口中临时展示这套 Profile；预览不会代替最终创建。检查没有异常后，回到创建表单点击“创建（Create）”。

如果 Profiles 列表中已经有同名配置，先把新配置改成能区分的名称，例如 `C-C++-学习`。部分版本会弹出“替换（Replace）”确认；初学者直接取消并改名，不覆盖已有 Profile，尤其不要覆盖 Default Profile。

## 第 4 步：切换并确认当前 Profile

创建完成后回到 Profiles 编辑器。目标 Profile 后出现“正在使用（In use）”，说明当前窗口已经使用它。

![在 Profiles 编辑器中确认 In use 状态](./images/04_official_profiles_in_use.png)

如果新 Profile 没有显示“正在使用”，把鼠标移到它的名称上，点击“在当前窗口中使用此配置文件（Use this Profile for Current Window）”。

VS Code 会记住文件夹或工作区与 Profile 的关联。确认当前 Profile 后再打开目标工程，以后重新打开该工程时，VS Code 会尝试恢复对应 Profile。

## 第 5 步：验证扩展是否进入正确位置

Profile 创建成功只说明配置已经建立，还要检查扩展状态：

1. 点击左侧活动栏的四方块图标，打开“扩展（Extensions）”。
2. 在搜索框输入 `@installed`。
3. 核对模板场景需要的主要扩展是否显示为已安装且已启用。
4. 出现“Reload Required”或“Restart Extensions”时，点击提示中的重新加载按钮。

采用 Windows + WSL 时还要检查安装位置。左下角显示 `WSL: Ubuntu...` 后，扩展页中的开发扩展应出现在 `WSL: Ubuntu - Installed`；如果只显示“Install in WSL”，说明它目前只在 Windows 本地可用，需要再安装到 WSL。

场景专用扩展不应随意设置为“应用扩展到所有配置文件（Apply Extension to all Profiles）”，否则不同 Profile 的隔离会失效。

## 完整示例：导入 C/C++ 模板

下面使用本知识库 [插件配置目录](./插件配置/README.md) 中的 `C-C++.code-profile` 演示一次完整导入。该本地文件只作为可追踪示例；使用其他可信 `.code-profile` 时，操作顺序相同，实际扩展列表由所选文件决定。

输入、关键过程和结果如下：

| 阶段 | 示例内容 |
| --- | --- |
| 输入 | `插件配置/C-C++.code-profile` |
| 内容选择 | `Extensions` 使用 `C/C++` 模板；`Settings` 和其他类别使用 `Default` |
| 创建前检查 | 展开 Extensions，确认包含 Microsoft C/C++ 与 CMake Tools；点击 Preview |
| 创建结果 | Profiles 列表出现 `C/C++`，当前窗口显示 `In use` |
| 扩展验证 | 扩展页用 `@installed` 检查主要 C/C++ 扩展 |
| 环境边界 | 即使扩展验证通过，仍要按 Windows C/C++ 环境教程安装并验证 MSVC |

这个例子中，`.code-profile` 解决的是“VS Code 该启用哪些编辑器功能”。`cl.exe` 是否存在、能否生成 `.exe`，仍由真实 C/C++ 工具链决定。

## 导入后怎样调整

切换到目标 Profile 后，在扩展页安装、禁用或卸载扩展，改动会记录到当前 Profile。调整前先在 Profiles 编辑器确认“正在使用”的名称，避免改错配置。

不再使用某个 Profile 时，在 Profiles 编辑器中点击该 Profile 右侧的更多操作按钮，再选择“删除配置文件（Delete Profile）”。删除已创建的 Profile 不会删除原始 `.code-profile` 文件。

## 达标检查

完成后应同时满足：

- Profiles 编辑器中存在目标 Profile，并显示“正在使用（In use）”。
- 扩展页的 `@installed` 结果包含该场景的主要扩展。
- Windows、WSL 或远程环境中的扩展安装位置符合代码实际运行的位置。
- 能明确说出 Profile 导入没有安装解释器、编译器、ROS 2 或设备驱动。
- 能明确说出“扩展已启用”和“项目已经具备运行环境”是两项不同的检查。

## 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| 导入后字体、终端或工具路径与预期不同 | 创建时 `Settings` 的来源决定 Profile 设置；跨电脑导入时优先使用 `Default`，再按当前系统重新配置工具路径 |
| 插件显示已安装，Python 或 C++ 仍不能运行 | Profile 只配置编辑器；继续完成对应语言环境的安装与验证 |
| ROS 2 插件在 Windows 窗口可见，进入 WSL 后不可用 | 本地与 WSL 的扩展运行位置不同；连接 WSL 后检查 `WSL: Ubuntu - Installed` |
| 导入后找不到新 Profile | 回到 Profiles 编辑器检查是否已点击 `Create`，并查看是否因同名而难以区分；出现 Replace 时先取消并改名 |
| 某个扩展没有自动安装 | 检查网络、Marketplace 是否可访问以及该扩展是否仍可用，再查看 VS Code 的扩展安装错误提示 |

## 关键要点

导入前先确认文件来源和使用场景，再检查 Contents。第一次导入不熟悉的文件时，可以只让 `Extensions` 来自模板，其余内容沿用 `Default`，减少导出电脑路径和界面偏好带来的影响。Profile 验证、扩展验证和真实编程环境验证是不同层次，必须分别完成。

## 扩展资料

| 资料 | 获取位置 | 版本/日期 | 用途 |
| --- | --- | --- | --- |
| VS Code 官方 Profiles 文档 | https://code.visualstudio.com/docs/configure/profiles | 查询日期：2026-07-28 | 核对 Profiles 编辑器、内容预览、本地 `.code-profile` 导入、切换和工作区关联；正文四张界面图均来自该页 |
| VS Code 1.92 同名覆盖更新说明 | https://code.visualstudio.com/updates/v1_92#_override-existing-profile | 1.92，查询日期：2026-07-28 | 说明 1.92 曾加入同名 Profile 覆盖能力；当前 Profiles 文档的导入主线不依赖该能力 |
| VS Code 文档图片许可 | https://github.com/microsoft/vscode-docs/blob/main/LICENSE.md | `microsoft/vscode-docs` 主分支，查询日期：2026-07-24 | 核对官方文档与图片采用的许可 |

## 下一篇

继续读 [编程环境配置目录](../../../软件/编程基础/环境配置/README.md)，为 Python 或 C/C++ 安装并验证真正负责运行、编译和调试的工具。
