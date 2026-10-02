# STM32CubeMX 与 VS Code 开发环境搭建

> 状态：草稿
> 顺序编号：01
> 上一篇：[STM32 控制板学习入口](./README.md)
> 下一篇：GPIO、定时器、PWM 和通信接口课程当前待补；完成本文后先回到 [STM32 控制板学习入口](./README.md) 查看现有资料
> 更新时间：2026-10-02
> 适用范围：64 位 Windows 10 或 Windows 11；本篇保留 2026-07-28 核对的 STM32CubeIDE for Visual Studio Code 3.10.0（3.x）编写，其他主版本需要重新核对 ST 官方文档。

## 先让空工程走完编译和调试

你已经能在电脑上编译 C/C++，现在想让程序在 STM32 控制板上运行。直接点击普通 C++ 的运行按钮还不够：电脑和控制板使用不同的处理器，生成的程序也需要通过调试探针送到板上。

我们先不写点灯逻辑，只用 CubeMX 建立一个最小工程，检查它能否编译，再在有控制板时检查下载和暂停。这样，后来加入自己的代码时，就能把环境问题与程序问题分开。没有控制板也可以完成编译部分，调试部分留待有设备时验证。

## 前置知识

- 已经安装 [VS Code](../../../工具分享/开发工具/VSCode/01_VSCode安装配置与常用插件.md)。
- 能看懂 C/C++ 的变量、判断、循环和函数；还没学过时先进入 [C/C++ 学习入口](../../../软件/编程基础/C_C++/README.md)。
- 准备一块 STM32 控制板。Nucleo、Discovery 等开发板可能已经带有板载 ST-LINK；其他控制板通常需要外置 ST-LINK，具体以开发板资料为准。只有编译工程时可以暂时不连接控制板。

## 程序从编辑器到控制板，要经过谁

先看下面的图，沿着“生成工程 → 编译 → 下载与调试”读。每一步的结果会成为下一步的输入。

![STM32CubeMX 与 VS Code 开发流程](./images/01_stm32_cubemx_vscode_workflow.svg)

STM32CubeMX 先根据所选芯片、引脚和时钟生成初始化代码，以及告诉构建工具怎样组织文件的 CMake 工程。VS Code 让你阅读和修改这些文件；官方 STM32 扩展把工程设置、构建和调试入口接到这个窗口里。

点击构建后，CMake 按工程规则组织文件，GNU Tools for STM32 把源码编译、链接成适合目标芯片的固件。它与 Windows 语法课的 `cl.exe` 面向不同目标，不能因为两边都接受 C 代码就互换。构建结果中的 `.elf` 同时携带机器指令和调试信息。

固件生成后，ST-LINK 才把电脑和控制板连起来，完成下载、暂停和查看状态。因此，编译不需要连接板子；能生成 `.elf` 也还没有证明 USB、驱动、SWD 和目标供电已经正常。

## 先确认教程与扩展属于同一代

本篇保留原先核对过的 STM32CubeIDE for Visual Studio Code 3.10.0（3.x）路线，不把它称为当前最新版本。3.x 使用 Bundle Manager View 管理工具组件；旧 2.x 教程中的一体化 `STM32CubeCLT` 安装步骤不能直接混入。

本次无法重新访问 ST 文档，因此下列界面和安装范围继续以文末的历史查证日期为边界。使用其他主版本时先核对 ST 对应版本说明；已有 2.x 项目按迁移说明处理，不为了跟随本课就先卸载旧工具。

## 第一步：安装 STM32CubeMX

1. 打开 [STM32CubeMX 官方页面](https://www.st.com/en/development-tools/stm32cubemx.html)。
2. 找到软件下载区域，在 Windows 版本一行点击 `Get Software`。
3. 解压下载包，双击 `SetupSTM32CubeMX-版本号-Win.exe`。
4. 安装向导询问安装范围时，个人电脑选择 `Install for me only` 即可。
5. 完成安装并启动 STM32CubeMX。

第一次选择某个 STM32 系列时，CubeMX 可能提示下载对应的 MCU Firmware Package。这个软件包包含该系列芯片的启动文件、ST 提供的外设操作代码和示例，按提示安装即可。

完成标志：STM32CubeMX 能正常打开，并能进入芯片或开发板选择页面。

## 第二步（可选）：扩展较多时创建独立的 VS Code Profile

Profile = VS Code 中一套独立的扩展和设置组合。

ST 当前安装页没有把专用 Profile 列为必需步骤；首次安装且当前扩展较少时，可以直接继续下一步。

普通 C/C++ 与 STM32 扩展已经出现功能重叠时，再按下面的方式隔离：

1. 点击 VS Code 左下角齿轮 →“配置文件（Profiles）”→“新建配置文件（New Profile）”。
2. 选择“空配置文件（Empty Profile）”，名称填写 `STM32 开发`。
3. 在新 Profile 中只安装本篇需要的 STM32 扩展。

只有创建了专用 Profile 时，才需要确认当前窗口已经切换到它；不要把 STM32 扩展应用到所有 Profile。

## 第三步：安装 ST 官方扩展包

1. 点击 VS Code 左侧活动栏中的四方块“扩展”图标。
2. 在搜索框输入下面的扩展标识：

   ```text
   @id:stmicroelectronics.stm32-vscode-extension
   ```

3. 确认扩展名称是 `STM32CubeIDE for Visual Studio Code`，发布者是 `STMicroelectronics`。
4. 点击 `Install`。这是扩展包，初学阶段不需要逐个安装列表里的子扩展。

![ST 官方 STM32CubeIDE for Visual Studio Code 扩展安装页](./images/02_official_extension_install.webp)

先看图中的扩展名称和发布者，再比较自己搜索到的结果；这些文字比图标外观更适合确认官方扩展。截图属于原文记录的版本，不据此推断当前商店版本。

扩展安装完成后，VS Code 左侧活动栏会出现 STM32 入口。当前扩展使用 `clangd` 处理代码索引；如果当前窗口同时启用了 Microsoft `C/C++` 扩展并出现功能重叠，再在 STM32 工作区或专用 Profile 中禁用它。

完成标志：左侧能看到 STM32 图标，点击后能看到 `STM32CUBE KEY ACTIONS` 和 `STM32CUBE RESOURCES`。

## 第四步：让扩展准备编译工具

Bundle Manager View = STM32 扩展内部用于下载、更新和选择编译、构建、调试工具的页面。

1. 点击左侧 STM32 蝴蝶图标。
2. 打开 Bundle Manager View。
3. 等待工具列表刷新；扩展要求安装工具时，选择推荐项并点击 `Install`。
4. 确认当前项目需要的 CMake、GNU Tools for STM32 和调试工具显示为已安装；看到 `Not installed` 时先完成安装，`Update available` 只表示已有更新，不代表当前工具失效。
5. 安装结束后关闭当前 VS Code 窗口并重新打开。熟悉命令面板后，也可以执行 `Developer: Reload Window`。

初学阶段使用扩展推荐版本，不要为了追求“最新版”手动混装另一套 Arm 编译器。已有项目明确规定工具版本时，再按项目要求锁定对应 Bundle。

## 第五步：安装 ST-LINK USB 驱动

当前版本仍需要用户手动安装调试探针驱动，因为安装过程需要管理员权限。

1. 点击左侧 STM32 图标。
2. 在 `STM32CUBE RESOURCES` 中点击 `ST-Link USB Drivers`。
3. 按安装程序提示完成驱动安装。
4. 重新插拔 ST-LINK 或控制板。

![STM32 扩展中的 ST-LINK USB 驱动入口](./images/03_official_stlink_driver.webp)

图里要找的是 STM32 资源区的驱动链接。打开它是准备 Windows 与探针之间的 USB 通信，不是安装目标芯片的编译器。

只有编译代码时不需要 ST-LINK；下载程序和调试时必须保证驱动、USB 线和硬件连接正常。

## 第六步：用 STM32CubeMX 生成 CMake 工程

### 选择芯片或开发板

1. 打开 STM32CubeMX，点击 `File` → `New Project`。
2. 使用 ST 官方 Nucleo 或 Discovery 开发板时，可以按开发板型号选择 `Board`（开发板）。
3. 使用第三方核心板或自制板时，读取芯片表面的完整型号，按 `MCU/MPU`（芯片）选择目标。
4. 点击 `Start Project`。

不要只凭“STM32F4”这类系列名称选择芯片。封装、Flash 容量和引脚数量不同时，生成的启动文件和链接配置也会不同。

### 做最小配置

第一次只建立能编译的空工程：

1. 在 `Pinout & Configuration` 中打开 `System Core` → `SYS`。
2. 把 `Debug` 设为 `Serial Wire`，保留 ST-LINK 使用的 SWD 调试引脚。SWD = 电脑通过 ST-LINK 下载程序和调试芯片时使用的连接接口。
3. 暂时不配置 LED、定时器或串口，先验证环境。

### 生成 CMake 工程

1. 点击顶部 `Project Manager`。
2. 填写项目名，例如 `First_STM32_Project`。
3. 选择一个容易找到的项目目录，例如 `D:\STM32Projects`。
4. 在 `Toolchain / IDE` 中选择 `CMake`。
5. 点击 `Generate Code`。

![STM32CubeMX 中选择 CMake 作为 Toolchain/IDE](./images/04_official_cubemx_cmake.webp)

图中的 `F407_Test` 和 `C:\Temp` 是官方截图里的示例值。实际操作继续使用自己填写的项目名和目录，不要为了与截图相同而修改路径。

完成标志：项目目录中能看到 `.ioc` 文件、`CMakeLists.txt`、`Core` 和 `Drivers` 等内容。

## 第七步：在 VS Code 中识别工程

### 先找到真正的工程根目录

一个代码仓库中可能同时放着上位机、STM32 固件、文档和其他工具。打开仓库顶层后，VS Code 资源管理器虽然能看到里面的 STM32 源码，但这不表示 STM32 扩展已经把嵌套目录识别成工程。扩展需要以实际工程目录作为工作区上下文，才能确定 CMake 预设、构建目标和代码索引。

工程根目录 = 直接包含该工程构建入口文件的目录。当前 CMake 路线至少要在这一层直接看到 `CMakeLists.txt`；本篇由 CubeMX 新生成的工程还会在同一层看到 `.ioc`。已有的纯 CMake STM32 工程可能没有 `.ioc`，因此不要把 `.ioc` 当成所有工程的必需文件。

本篇新工程应按下面的层级打开：

```text
D:\STM32Projects
└─ First_STM32_Project       ← 在 VS Code 中打开这一层
   ├─ First_STM32_Project.ioc
   ├─ CMakeLists.txt
   ├─ Core
   └─ Drivers
```

不要打开 `D:\STM32Projects` 这个共同父目录，也不要只打开 `Core`、`Src` 等源码子目录。判断标准不是“能不能在资源管理器中找到 `CMakeLists.txt`”，而是“`CMakeLists.txt` 是否直接位于当前工作区文件夹的根部”。

### 用图形界面打开并识别工程

1. 在 VS Code 顶部点击“文件（File）” → “打开文件夹（Open Folder）”。

![从文件菜单打开工程文件夹](./images/05_official_open_project_folder.webp)

图中 File 菜单提供 Open Folder 入口。点击后仍要自己选择直接包含 CMakeLists.txt 的那层文件夹，菜单打开成功还没有完成工程识别。

2. 在文件选择器中选中实际 STM32 工程根目录，再点击“选择文件夹”。
3. 打开后查看左侧资源管理器，确认根部直接显示该工程的 `CMakeLists.txt`；本篇新工程还应直接显示 `.ioc`。目录选错时，点击“文件 → 关闭文件夹”，再重新打开正确目录。
4. VS Code 询问 CMake 预设时选择 `Debug`。预设 = 提前保存好的一组构建设置；`Debug` 便于后续暂停程序和查看变量。
5. 点击左侧 STM32 蝴蝶图标。
6. 点击 `Discover STM32Cube project`；扩展发现工程后会进入 Setup 设置页。

![让 STM32 扩展识别 CubeMX 生成的工程](./images/05_official_discover_project.webp)

看 STM32 面板中的 Discover 入口；它负责查找当前工作区里的工程。先检查工作区根目录，再使用这个入口，不能用反复点击代替目录核对。

在随后出现的 Setup 设置页中：

1. 核对 `Board / Device` 是否与 CubeMX 工程一致。
2. 第一次学习选择 `GCC` 工具链。
3. 选择实际要导入的 `Project`。
4. 点击 `Save and close`。

![选择芯片、GCC 工具链和工程目标](./images/06_official_project_setup.webp)

把图中的器件、工具链与工程选择分别对照 CubeMX 的配置。保存是将这组选项用于当前工程，不是自动确认它们与实物一致。

图中的 `STM32F407G-DISC1` 和 `F407_Test` 只是官方示例。实际选择必须与自己的控制板、芯片型号和 CubeMX 工程一致。

保存后等待 CMake 配置结束，并等待状态栏中的 clangd 索引完成。clangd = STM32 扩展使用的 C/C++ 代码索引工具；工程识别和 CMake 配置完成后，它才能根据工程的包含路径、宏和编译选项解析代码。

### 验证定义跳转

1. 打开 `Core/Src/main.c`。
2. 把光标放在 `HAL_Init` 上，右键点击“转到定义（Go to Definition）”；熟悉后也可以按 `F12`。
3. 编辑器应打开 `HAL_Init` 的实现位置。第一次建立索引时需要等待片刻；状态栏仍显示索引进行中时，不要立即把等待状态判断为故障。

完成标志：STM32 面板已经识别当前工程，CMake 为 `Debug` 预设完成配置，clangd 索引结束后可以从 `main.c` 跳转到已调用函数的定义。

### 可选补充：仓库中嵌套的 STM32 工程应打开哪一层

一个机器人代码仓库可能同时包含上位机、固件和文档。仓库顶层负责组织多个部分，但不一定就是 STM32 工程根目录：

```text
Robot_Project                    ← 共同仓库顶层
├─ Desktop_App
├─ Documents
└─ Firmware
   └─ STM32_Controller           ← 应打开的 STM32 工程根目录
      ├─ CMakeLists.txt
      └─ Controller.ioc
```

开发 STM32 固件时，点击“文件 → 打开文件夹”，直接选择示例中的 `Firmware/STM32_Controller`。只打开共同仓库顶层时，源码虽然可见，STM32 扩展仍可能无法把嵌套目录识别为工程。

需要同时查看仓库其他目录时，可以点击“文件 → 将文件夹添加到工作区”，把 STM32 工程根目录作为一个独立工作区文件夹加入，再保存 `.code-workspace`。只打开共同父目录，不等于已经把嵌套的 STM32 工程根目录加入工作区。

## 第八步：完成第一次编译

1. 点击左侧 CMake 图标。
2. 确认当前配置是 `Debug`，工程目标是刚导入的 STM32 工程。
3. 点击 CMake 视图中的 `Build` 按钮。
4. 在输出面板中查看编译和链接过程。

必须区分两个结果：

- 配置成功 = CMake 已经生成构建规则；
- 编译成功 = 编译器和链接器已经生成 `.elf` 文件。

Build 会先把各个源文件翻译成中间结果，再把它们组合成最终固件。`.elf` = 同时包含 STM32 机器指令和调试信息的构建结果。

只有看到构建结束且没有 `error`，并在构建输出目录中生成 `.elf`，才算第一次编译成功。出现警告时也要阅读其具体内容，不把“有输出”直接当成成功。

## 第九步：检查下载与调试入口

先确认控制板使用哪一种连接方式：

| 连接方式 | 连接要点 |
| --- | --- |
| 板载 ST-LINK | Nucleo、Discovery 等开发板通常直接使用板上标有 ST-LINK 的 USB 接口，不需要另外连接 SWD 线；仍应以开发板手册为准 |
| 外置 ST-LINK | 按控制板和探针手册核对 `SWDIO`、`SWCLK`、`GND`、目标供电或电压参考，按需连接 `NRST`；不同探针的插针顺序可能不同，不能只凭位置照抄 |

使用外置 ST-LINK 时，先确认控制板允许由哪里供电。控制板已经独立供电时，不要再从探针重复供电；不要把 `5 V` 接到标为 `3.3 V` 的引脚。

1. 按上表对应方式连接电脑、ST-LINK 和控制板，并给控制板正确供电。
2. 确认前一步已经成功生成 `.elf`。
3. 点击左侧“运行和调试”图标，它的外观是三角形叠加小甲虫。
4. 点击蓝色 `Run and Debug` 按钮。
5. VS Code 询问调试探针时选择 ST-LINK。

第一次连接时如果 STM32 面板提示更新 ST-LINK 固件，按提示完成更新后重新连接。能进入调试界面、停在 `main()` 附近并看到变量面板，说明开发平台的基本链路已经打通。

## 常见问题

| 现象 | 先检查什么 |
| --- | --- |
| 左侧没有 STM32 图标 | 官方扩展包是否在当前窗口启用；使用专用 Profile 时再确认是否切换到了正确 Profile |
| 源码能看到，但 `F12` 不能跳转定义 | 当前工作区文件夹是否就是实际 STM32 工程根目录；确认根部直接显示 `CMakeLists.txt`，再检查 Discover / Setup、CMake 配置和 clangd 索引状态 |
| `Discover STM32Cube project` 找不到工程或没有进入 Setup | 当前工作区根部是否直接包含该工程的 `CMakeLists.txt`；CubeMX 工程再检查同层 `.ioc` |
| 找不到 CMake 或 ARM 编译器 | 打开 Bundle Manager View，检查推荐工具是否完成安装，再重新加载窗口 |
| 编译命令中出现 `cl.exe` | 项目误用了 Windows 编译器；重新执行 STM32 工程设置并选择 GCC 工具链 |
| CMake 配置完成但没有 `.elf` | 只完成了配置；继续点击 `Build` 并查看第一条实际编译或链接错误 |
| 编译成功但无法连接控制板 | 检查 ST-LINK USB 驱动、固件、USB 数据线、供电和 SWD 接线 |
| 普通 C/C++ 的运行入口或 STM32 工具互相影响 | 先确认扩展冲突；确有冲突时再用独立 Profile 隔离，Profile 不能代替工程根目录检查 |

## 编译成功和调试成功分开记录

结束时记录两个结果。第一个是正确芯片的 CMake 工程已完成配置和 Build，并在输出目录生成 `.elf`；第二个是连接实际控制板后，ST-LINK 能启动调试、在 `main()` 附近暂停并显示调试面板。

没有控制板时只记录第一个结果。定义跳转成功说明语言服务理解了工程，但不能代替编译；调试面板出现却连接失败，也不能记成下载成功。后面增加外设时，再沿用这两个检查点区分工程与硬件问题。

## 小练习：文件看得见，为什么还找不到工程

下面是给定目录，不需要实际创建或修改：

```text
STM32Projects/
└─ First_STM32_Project/
   ├─ CMakeLists.txt
   ├─ First_STM32_Project.ioc
   └─ Core/
```

1. 在 VS Code 打开 `STM32Projects`，能看到里面的源码，但 Discover 找不到工程。应改为打开哪一层，依据是什么？
2. CMake 已配置完成，却没有 `.elf`。接下来应点击 Build，还是先重装 ST-LINK 驱动？
3. Build 成功而 ST-LINK 无法连接，是否说明程序仍未编译？下一组检查属于哪一段？

### 参考结果与解释

1. 打开 `First_STM32_Project`，因为它直接包含构建入口 `CMakeLists.txt`；本例的 `.ioc` 也在这一层。能在子目录看见源码不能代替工程根目录上下文。
2. 先 Build。配置只生成构建规则，编译和链接才产生 `.elf`，探针驱动不参与这一步。
3. 不能这样判断。构建已经取得成功证据，下一步检查 USB 数据线、探针驱动与固件、目标供电和按手册连接的 SWD。

## 扩展资料与图片来源

| 资料 | 版本/查询日期 | 用途 |
| --- | --- | --- |
| [STM32CubeMX 官方页面](https://www.st.com/en/development-tools/stm32cubemx.html) | 2026-07-23 | 下载入口和工具职责 |
| [STM32CubeMX 6.18.0 在线文档](https://dev.st.com/stm32cube-docs/stm32cubemx/6.18.0/en/index.html) | 2026-07-23 | Windows 安装与工程生成步骤 |
| [STM32CubeIDE for Visual Studio Code 官方扩展页](https://marketplace.visualstudio.com/items?itemName=stmicroelectronics.stm32-vscode-extension) | 2026-07-28 | 核对扩展名称、发布者、3.x 架构、Bundle Manager View、扩展标识和 clangd 索引职责 |
| [ST 官方安装说明](https://dev.st.com/stm32cube-docs/stm32cubeide-vscode/latest/en/docs/markup/getting_started/installation.html) | latest，查询于 2026-07-28 | 扩展安装和 ST-LINK 驱动；本地图片 02、03 来源 |
| [ST 官方首次创建工程说明](https://dev.st.com/stm32cube-docs/stm32cubeide-vscode/latest/en/docs/markup/getting_started/first_project_creation.html) | latest，查询于 2026-07-28 | CubeMX 选择 CMake、打开工程根目录、Discover 和项目设置；本地图片 04—06 来源 |
| [VS Code 官方 Profiles 文档](https://code.visualstudio.com/docs/configure/profiles) | 查询于 2026-07-28 | 核对可选的空 Profile 创建、切换和扩展隔离方式 |
| [ST 官方工作区说明](https://dev.st.com/stm32cube-docs/stm32cubeide-vscode/latest/en/docs/markup/workspace_and_extension_workflow/workspace_overview.html) | latest，查询于 2026-07-24 | 核对工程根目录必须进入工作区上下文，以及单工程和多工程工作区的区别 |
| [ST 官方 CMake 说明](https://dev.st.com/stm32cube-docs/stm32cubeide-vscode/latest/en/docs/markup/basic_concepts/cmake.html) | latest，查询于 2026-07-24 | 核对工程根部 CMake 文件、预设和生成区文件的职责 |
| [ST 官方构建说明](https://dev.st.com/stm32cube-docs/stm32cubeide-vscode/latest/en/docs/markup/development/build.html) | latest，查询于 2026-07-23 | CMake 视图中的 Build 入口和构建输出 |
| [ST 官方调试说明](https://dev.st.com/stm32cube-docs/stm32cubeide-vscode/latest/en/docs/markup/development/debug.html) | latest，查询于 2026-07-23 | 首次构建后的 Run and Debug 与 ST-LINK 选择 |
| [UM3512 Rev 2 安装手册](https://www.st.com/resource/en/user_manual/um3512-stm32cubeide-for-visual-studio-code-installation-guide-stmicroelectronics.pdf) | 2026-03 | 系统要求、扩展组成和探针驱动 |

## 下一步

当前目录尚未形成 GPIO、定时器、PWM 和通信接口的连续 Markdown 课程。完成本文后先回到 [STM32 控制板学习入口](./README.md) 查看现有资料；后续课程补齐后，再按实际任务继续学习。
