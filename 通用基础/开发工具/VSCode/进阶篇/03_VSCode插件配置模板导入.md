# 导入 VS Code 插件配置模板

> 状态：草稿
> 篇章级别：进阶篇
> 顺序编号：03
> 上一篇：[VS Code 插件与编程环境的区别](../入门篇/02_VSCode插件与编程环境的区别.md)
> 下一篇：[编程环境配置目录](../../../编程基础/环境配置/README.md)
> 更新时间：2026-10-02
> 适用范围：在桌面版 VS Code 中导入任意可信来源的本地 `.code-profile`，并在创建前检查其中的扩展、设置和其他内容。

上一篇里，我们已经分清编辑器扩展和真正的编程环境。如果你只学习一种语言，保持默认配置就够了；等到 Python、C/C++、远程开发要使用不同的扩展组合时，每次手工启用和禁用就容易改错。

本篇解决这个切换问题：从一份本地配置文件建立新的 Profile，先检查内容，再预览、创建和验证。完成后，你应能确认当前窗口使用哪套扩展，并知道真实语言工具仍需另行安装。

## 开始前需要会什么

先完成 [VS Code 安装、基础配置与常用插件](../入门篇/01_VSCode安装配置与常用插件.md) 和 [VS Code 插件与编程环境的区别](../入门篇/02_VSCode插件与编程环境的区别.md)，知道扩展页、设置页和本地/WSL 窗口的区别。导入模板是选修，不是开始语言课程的必经步骤。

## 把一套编辑器配置保存起来

设想你已经整理好适合 C/C++ 学习的扩展。如果换电脑后逐个搜索安装，就可能漏掉某个扩展，或者把原来的个人路径一起照搬。VS Code 的 **Profile（配置文件）** 可以把扩展、用户设置、代码片段和界面状态等内容按场景保存，并与工作区关联。

把 Profile 导出到本地，通常会得到后缀为 `.code-profile` 的文件。它记录配置内容，供另一处 VS Code 建立 Profile；真正的扩展仍可能需要联网下载安装，Python、编译器和设备工具链也不包含在里面。

因此，导入不是选中文件后直接完成：还要决定哪些内容沿用模板、哪些沿用自己的默认配置，确认后再创建。文件来自其他电脑时，要特别检查工具路径、终端设置和不认识的扩展，这些内容会影响之后的实际使用。

## 本篇示例：建立一套 C/C++ 学习配置

下面使用 [插件配置目录](../插件配置/README.md) 中的 [C-C++.code-profile](../插件配置/C-C++.code-profile) 作为完整示例。先把文件保存到自己能找到的位置；如果通过浏览器打开后看到配置文本，应使用浏览器保存或仓库文件的下载入口，保留 `.code-profile` 后缀，不要另存成网页。

我们的目标是：让 `Extensions` 来自这个模板，其他设置先沿用 `Default`，创建一套名为 `C-C++-学习` 的 Profile。预期其中能找到 Microsoft C/C++ 和 CMake Tools；MSVC 仍要在后面的环境课安装。下面每一步都围绕这个目标检查。

该文件包含的扩展可能比语法入门需要的更多。当前示例文件中，C/C++ 扩展标记为预发布，一些通用扩展标记为应用于所有 Profile。你可以在预览中核对这些选项，再根据当前学习需要调整；换用其他可信模板时，实际内容以所选文件为准。

## 导入前先做三项准备

1. 确认桌面版 VS Code 可以正常打开，并保持网络可用。导入文件保存在本地，但首次安装模板中的 Marketplace 扩展仍需要联网。
2. 点击顶部菜单“文件（File）→ 新建窗口（New Window）”，先打开一个没有工程文件夹的空窗口。VS Code 会把当前 Profile 与打开的文件夹或工作区关联，空窗口可以避免误把模板绑定到正在处理的工程。
3. 确认示例 `C-C++.code-profile` 已保存好。使用自己的模板时，先确认来源和用途；一次只检查一份，便于分清哪套内容将被导入。

## 第 1 步：打开 Profiles 编辑器

在空窗口中点击顶部菜单“文件（File）→ 首选项（Preferences）→ 配置文件（Profiles）”。

![从文件菜单进入 VS Code Profiles 编辑器](../images/04_official_profiles_menu_entry.png)

上图来自 VS Code 官方文档，使用英文界面；安装简体中文语言包后，对应文字为“文件 → 首选项 → 配置文件”。

也可以点击左下角齿轮，再点击“配置文件（Profiles）”。这两个入口打开的是同一个 Profiles 编辑器。

## 第 2 步：选择导入本地 Profile

在 Profiles 编辑器中找到蓝色的“新建配置文件（New Profile）”按钮：

1. 点击按钮右侧的向下箭头。
2. 点击“导入配置文件（Import Profile...）”。

![从 New Profile 下拉菜单选择 Import Profile](../images/04_official_profiles_import_action.png)

在随后出现的导入对话框中选择本地文件入口。界面文字可能显示为“选择文件（Select File...）”；在文件选择器中找到保存的 `C-C++.code-profile`，核对文件名后确认。预期打开创建表单，而不是立即完成新 Profile 的创建。

## 第 3 步：检查准备导入的内容

选中文件后，VS Code 会打开 Profile 创建表单。本例先把顶部名称设为 `C-C++-学习`，再展开“内容（Contents）”中的“扩展（Extensions）”和“设置（Settings）”。在扩展内容里检查 Microsoft C/C++ 与 CMake Tools；在设置内容里检查是否包含其他电脑上的路径。

![在 Profile 创建表单中检查内容并预览](../images/04_official_profiles_content_review.png)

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

本例让 `Extensions` 使用所选模板，`Settings` 和其他类别使用 `Default`。注意，`Default` 表示使用默认 Profile 中的内容，不表示“清空全部设置”；想让某类内容保持为空，应选择 `None`。

确认选择后点击“预览（Preview）”。VS Code 会在新窗口中临时使用这套 Profile。查看扩展页，确认列表符合刚才的选择；预览不代表最终创建，检查后回到创建表单点击“创建（Create）”。如果扩展尚未下载完成，先看安装状态，不要把暂时缺少扩展当成源码的问题。

如果 Profiles 列表中已经有同名配置，先把新配置改成能区分的名称，例如 `C-C++-学习-2`。部分版本会弹出“替换（Replace）”确认；初学者直接取消并改名，不覆盖已有 Profile，尤其不要覆盖 Default Profile。

## 第 4 步：切换并确认当前 Profile

创建完成后回到 Profiles 编辑器，找到 `C-C++-学习`。它后面出现“正在使用（In use）”，才说明当前窗口已经切换到我们刚创建的配置。

![在 Profiles 编辑器中确认 In use 状态](../images/04_official_profiles_in_use.png)

如果新 Profile 没有显示“正在使用”，把鼠标移到它的名称上，点击“在当前窗口中使用此配置文件（Use this Profile for Current Window）”。

VS Code 会记住文件夹或工作区与 Profile 的关联。打开练习文件夹后，再确认一次 `In use`；如果那个文件夹已经关联另一套 Profile，打开时可能切回原有配置。要让它使用本例配置，就在这个文件夹的窗口里切换到 `C-C++-学习`。以后重新打开该文件夹时，VS Code 会恢复所关联的 Profile。

## 第 5 步：验证扩展是否进入正确位置

Profile 创建成功只说明配置已经建立，还要检查扩展状态：

1. 点击左侧活动栏的四方块图标，打开“扩展（Extensions）”。
2. 在搜索框输入 `@installed`。
3. 核对模板场景需要的主要扩展是否显示为已安装且已启用。
4. 出现“Reload Required”或“Restart Extensions”时，点击提示中的重新加载按钮。

采用 Windows + WSL 时还要检查安装位置。左下角显示 `WSL: Ubuntu...` 后，扩展页中的开发扩展应出现在 `WSL: Ubuntu - Installed`；如果只显示“Install in WSL”，说明它目前只在 Windows 本地可用，需要再安装到 WSL。

如果希望某个扩展只在当前场景可用，不要把它设为“应用扩展到所有配置文件（Apply Extension to all Profiles）”。这个选项会让该扩展在其他 Profile 也可用，不会让所有其他设置一起共享。示例文件已有若干通用扩展使用这一选项；需要仅在本例配置启用时，在对应扩展的齿轮菜单中取消它并核对其他 Profile。

## 用示例结果检查有没有完成

回到这次导入任务，应该看到以下结果。这里是验收依据，不是已经替你在电脑上执行的记录。

| 检查位置 | 本例的预期结果 | 不符合时回查哪里 |
| --- | --- | --- |
| Profiles 列表 | 存在 `C-C++-学习` | 是否只是点击 Preview，尚未 Create |
| 当前 Profile | 目标名称旁显示 `In use` | 是否打开了已关联另一套 Profile 的文件夹 |
| Extensions | Microsoft C/C++ 和 CMake Tools 可用 | 内容来源、下载进度、扩展启用状态 |
| Settings | 按创建表单选择沿用 Default | 是否误选模板或 None；默认配置本身是否含个人路径 |
| 使用 WSL 时 | Linux 开发扩展安装在 WSL 侧 | 是否只安装在本地 Windows |
| 真实环境 | 仍须按环境课验证 MSVC 等工具 | Profile 导入没有安装编译器 |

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

## 小练习：导入到哪一步才算完成

根据前面的 Profile 导入过程判断，不需要重复导入一遍。

1. 点击 `Preview` 后出现新窗口，但还没有点击 `Create`。此时能否确认已建立可长期切换的 Profile？接下来应查什么？
2. 目标 Profile 显示 `In use`，C/C++ 扩展也已启用。这能否证明 `cl.exe` 已安装、程序可以编译？
3. 若扩展只在 Windows 本地显示已安装，而当前窗口左下角显示 `WSL: Ubuntu...`，还需要核对什么？

### 参考结果与解释

1. 不能。预览用于临时查看；回到创建表单完成 `Create`，再核对列表中的名称和 `In use`。
2. 不能。Profile 整理编辑器配置，不安装工具链；编译环境另按所选路线检查。
3. 核对开发扩展是否已安装到 `WSL: Ubuntu - Installed`，以及 Linux 中的实际语言环境。一个正确的扩展名称，不能代替安装位置检查。

以后改动或删除 Profile 前，仍要先确认当前名称，避免处理错另一套配置。

## 扩展资料

| 资料 | 获取位置 | 版本/日期 | 用途 |
| --- | --- | --- | --- |
| VS Code 官方 Profiles 文档 | https://code.visualstudio.com/docs/configure/profiles | 查询日期：2026-10-01 | 通过官方文档仓库源文复核 Profiles 编辑器、内容预览、本地导入、切换和工作区关联；正文四张界面图均来自该页 |
| VS Code 1.92 同名覆盖更新说明 | https://code.visualstudio.com/updates/v1_92#_override-existing-profile | 1.92，查询日期：2026-07-28 | 说明 1.92 曾加入同名 Profile 覆盖能力；当前 Profiles 文档的导入主线不依赖该能力 |
| VS Code 文档图片许可 | https://github.com/microsoft/vscode-docs/blob/main/LICENSE.md | `microsoft/vscode-docs` 主分支，查询日期：2026-07-24 | 核对官方文档与图片采用的许可 |

## 下一篇

继续读 [编程环境配置目录](../../../编程基础/环境配置/README.md)，为 Python 或 C/C++ 安装并验证真正负责运行、编译和调试的工具。
