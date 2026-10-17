# 从 Windows 使用 SSH 连接 Linux 设备：以树莓派为例

> 状态：草稿
> 篇章级别：进阶篇
> 所属分支：[应用与远程连接](./README.md)
> 顺序编号：03
> 上一篇：[SSH 是什么：为什么要用它远程连接](./02_SSH是什么与为什么使用.md)
> 下一篇：[网络学习入口](../../README.md)
> 更新时间：2026-10-17
> 适用范围：Windows 10/11 作为客户端、当前 Raspberry Pi OS 作为远程系统、两台设备位于同一局域网；树莓派入口按 2026-10-02 官方仓库核对；Windows 客户端入口沿用原查证边界。

## 用三个只读结果完成第一次连接

上一篇已经会分辨客户端、服务端和远端 Shell。现在我们从 Windows 联系同一局域网里的树莓派：先准备真实账户与地址，核对主机身份，再用 `hostname`、`whoami`、`pwd` 确认执行对象，最后退出。

成功终点不是出现密码框，而是远端三项信息符合自己的记录，并且退出后回到 Windows 提示符。没有设备也可以完成文末错误判断题；操作步骤和示例输出不是实机测试记录。

## 前置知识

先读 [SSH 是什么：为什么要用它远程连接](./02_SSH是什么与为什么使用.md)，并读过 [第一次使用 Linux 终端](../../../Linux基础/入门篇/03_第一次使用Linux终端.md) 和 [Linux 常用命令与安全操作](../../../Linux基础/入门篇/05_Linux常用命令与安全操作.md)，能识别提示符、执行只读命令并区分本地与远端。

## 命令不变，也可能停在不同阶段

同一条 `ssh 用户名@地址` 可能因为名称未解析、网络无回应、服务拒绝或账户验证失败而停止。先读完整错误，知道已经走到哪一步，才能选下一项检查；还没联系到服务时改密码，不会修复路径。

本课先在自己管理的局域网用密码认证完成最小闭环。经常登录时再学习用户密钥，不能在首次连接未成功、也没有回退入口时就关闭密码认证。

## 把占位值换成自己记录的三项信息

本课使用 `robot`、`robotpi`、`192.168.1.42` 作为教学用户名、主机名和 IPv4 地址，端口为未改过配置的 `22`。它们都不是树莓派通用默认值。

有本地终端时读取账户与地址；无屏时使用 Imager 设置记录和路由器设备列表对应。找不到明确设备地址，先查启动与联网，不扫描到一个相似数字就当作目标。

先沿图确认准备、登录和退出的次序；后面每一步都有对应的输入位置与结果。

![第一次 SSH 连接的七个步骤](../../images/02_ssh_first_connection_steps_生成示意.png)

AI 生成教学示意，非实拍。 图内账户名与 IP 地址是示例，实际使用自己创建的账户和确认的地址；主机指纹须与可信来源核对。

## 第 1 步：让电脑和树莓派接入同一局域网

树莓派与 Windows 电脑分别通过网线或 Wi-Fi 接入同一路由器。局域网连接不要求互联网可用，但路由器不能把两端放进互相隔离的访客网络。

树莓派需要已经启动进入操作系统。系统没有启动、供电异常或网络断开时，SSH 无法代替本地显示器、键盘或串口排障。

## 第 2 步：在树莓派上启用 SSH 服务

Raspberry Pi OS 默认关闭 SSH 服务。系统通常已经包含服务端软件，先按当前官方入口启用，不需要为了这一步额外安装 `openssh-server`。

### 新烧录系统：优先在 Raspberry Pi Imager 中设置

无显示器安装最容易卡在“系统启动了，但网络、账户或 SSH 没有提前配置”。写入系统前，在 Raspberry Pi Imager 中完成下面的图形设置：

1. 选择设备、操作系统和存储设备后，进入 `Customisation（自定义）`。
2. 在 `User（用户）` 中创建树莓派用户名和唯一密码；不要照抄旧教程中的固定 `pi` / `raspberry`。
3. 使用 Wi-Fi 时，在 `Wi-Fi` 中填写要连接的网络；使用网线时确认网线会接入同一局域网。
4. 进入 `Remote Access（远程访问）`，打开 `Enable SSH（启用 SSH）`。
5. 本篇选择 `Use password authentication（使用密码认证）`，确认自定义设置后写入系统。
6. 写入完成后安全移除存储设备，把它插入树莓派，接通电源并等待首次启动和联网。Imager 会把前面设置的网络、用户和 SSH 启用状态一起写入系统。

先看官方图里的 User 页，Username 旁是远端账户，不是主机名称。

![Imager 创建账户的官方界面](../../images/官方_Imager_账户设置.png)

图中的 `jay` 只是官方示例，你仍使用自己设置并记录的用户名。密码框的遮挡字符说明它在保存账户凭据，不应照图推测密码。

接着看 Remote access 页右侧的 Enable SSH 开关：

![Imager SSH 开关与认证方式](../../images/官方_Imager_SSH认证.png)

图中开关尚未开启，下方选项呈灰色。实际操作要先开启，再选择 Use password authentication，这才与本课密码登录步骤一致；原图不是启用完成的结果。

用户名和密码属于树莓派上的 Linux 账户。后面 SSH 登录使用这组信息，不使用 Windows PIN、Wi-Fi 密码或路由器管理密码。

### 已进入树莓派桌面：使用图形入口

1. 点击桌面左上角的树莓派图标。
2. 依次选择 `Preferences（首选项）` → `Control Centre（控制中心）`。
3. 在左侧打开 `Interfaces（接口）`，把 `SSH` 开关设为开启。
4. 确认 SSH 为开启，点击 `OK` 保存（不同界面可能显示 `Close`）；仅在系统提示需要时重启，不把重启作为每次启用的必要步骤。

下面官方菜单图用于辨认 Preferences 下的 Control Centre。

![树莓派桌面控制中心的菜单入口](../../images/官方_ControlCentre_菜单.png)

它展示从左上角树莓派图标展开的两级菜单。进入后再找 Interfaces 与 SSH；这张图没有展示 SSH 已开启，不能代替开关结果。桌面布局自定义后按对应应用名称查找。

### 可选终端入口

已经能在树莓派本机打开终端时，也可以运行：

```bash
sudo raspi-config
```

依次选择 `Interface Options`（部分版本显示 `Interfacing Options`）→ `SSH` → `Yes` → `OK` → `Finish`，按文字识别，不依赖菜单编号。图形入口和终端入口完成的是同一项设置，选择一种即可。

## 第 3 步：记录真实用户名和地址

有本地终端和完全无屏的树莓派，获取账户与地址的方法不同。

### 有显示器或本地终端

在树莓派本机终端执行三个只读命令：

```bash
whoami
hostname
hostname -I
```

下面是示例输出：

```text
robot
robotpi
192.168.1.42
```

- `whoami` 给出当前登录的真实用户名。
- `hostname` 给出设备主机名，可以先尝试使用 `robotpi.local` 连接。
- `hostname -I` 给出树莓派当前使用的地址，可能返回多个结果；不要把只代表本机的 `127.0.0.1` 当成远程连接地址。出现多个 IPv4 地址时，到路由器已连接设备列表中核对哪一个属于这台树莓派；无法核对时不要猜。

### 全新无屏树莓派

1. 用户名和主机名使用 Raspberry Pi Imager 中自己设置并记录的值。
2. 打开自家路由器的已连接设备列表，根据唯一主机名、设备厂商或自己记录的网卡信息找到树莓派，再记录列表中的局域网 IPv4 地址。路由器界面不同，具体入口以该路由器说明书为准。
3. 已确认局域网支持名称解析时，可以先尝试 `<主机名>.local`；连接失败时改用路由器列表中确认的 IPv4 地址。

`.local` 主机名依赖局域网名称解析条件，失败不等于 SSH 服务故障。完全找不到设备地址时，先检查树莓派是否成功接入网络；必要时临时连接显示器和键盘，不猜测地址。

DHCP = 路由器自动为接入设备分配网络地址的机制。DHCP 分配的地址以后可能改变，这不影响第一次连接；需要长期使用固定入口时，可以再按路由器说明设置 DHCP 地址保留。

## 第 4 步：确认 Windows 有 SSH 客户端

1. 点击 Windows 开始按钮。
2. 搜索并打开 `PowerShell` 或 `Windows Terminal`。
3. 输入：

```powershell
ssh -V
```

出现类似下面的版本信息，说明客户端可以使用：

```text
OpenSSH_for_Windows_<版本信息>
```

如果提示无法识别 `ssh`，使用图形入口安装：开始菜单 → 搜索“可选功能” → 打开可选功能设置 → 选择“查看功能”或“添加可选功能” → 搜索并安装 `OpenSSH Client`。Windows 版本不同会显示“查看功能”或“添加功能”，安装后重新打开 PowerShell 再执行 `ssh -V`。

这里只需要安装客户端。Windows 电脑主动连接树莓派，不需要为了本篇在 Windows 上启用 `OpenSSH Server`。

## 第 5 步：从 Windows 发起连接

优先使用刚才记录的明确 IPv4 地址：

```powershell
ssh robot@192.168.1.42
```

确认局域网支持 `.local` 名称解析后，也可以使用主机名：

```powershell
ssh robot@robotpi.local
```

命令中的 `robot` 和地址都要替换。本篇使用默认端口 `22`，不修改服务端端口，也不添加 `-p` 参数。

## 第 6 步：第一次连接先核对主机指纹

第一次连接某台设备时，客户端可能显示：

```text
The authenticity of host '192.168.1.42' can't be established.
ED25519 key fingerprint is SHA256:<远程设备主机指纹>.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

这一步在确认“对面是不是目标树莓派”，还没有验证登录用户。连接前已知地址来自自己的设备，也应在条件允许时核对指纹。

### 有本地终端或其他可信入口

如果提示中的类型是 `ED25519`，在树莓派本机终端查看对应指纹：

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

两边的 `SHA256:...` 完全一致后，在 Windows 提示中输入 `yes`。提示的密钥类型不是 `ED25519` 时，需要核对对应类型的主机密钥，不能拿不同类型的指纹比较。

### 全新无屏设备没有独立指纹入口

首次信任 = 没有第二条可信通道可供比较时，先确认地址来源和网络环境，再接受第一次看到的主机密钥，并把它作为以后连接的比较基准。

先用 Raspberry Pi Imager 中设置的唯一主机名、路由器设备列表和自己管理的可信局域网确认地址确实属于这台树莓派，再接受首次指纹。需要严格独立核对时，临时连接显示器和键盘，或使用已经建立的可信管理入口查看指纹；地址归属也无法确认时停止连接。

`known_hosts` = SSH 客户端保存已确认主机密钥的本机记录。接受后，客户端会把主机密钥写入这份记录，以后正常连接同一设备通常不再重复询问。

## 第 7 步：输入远程账户密码并做只读验证

接下来会出现密码提示：

```text
robot@192.168.1.42's password:
```

输入树莓派上 `robot` 账户的密码并按回车。终端不会显示字符、圆点或星号，这是正常现象；输入错误时重新连接或按提示重试，不要改用其他类型的密码。

登录成功后，提示符会变成类似：

```text
robot@robotpi:~ $
```

依次执行三条只读命令：

```bash
hostname
whoami
pwd
```

示例结果应分别对应远程主机名、远程用户名和远程家目录：

```text
robotpi
robot
/home/robot
```

这三条命令由树莓派执行。看到结果后输入：

```bash
exit
```

出现连接关闭信息并重新看到 `PS C:\...>`，表示 SSH 会话已结束，树莓派仍在运行。

## 三项结果要与预期设备记录对应

`ssh -V` 只证明本地客户端可用，SSH 开关打开只证明服务设置完成，Ping 有回应只证明一次探测。只有经过主机与用户认证、进入远端 Shell，并得到目标主机、用户和家目录结果，才能记录登录成功。

提示符常能帮助识别位置，但可以被修改，因此不要只凭它的外观推断身份。把三项只读结果与自己创建的账户和设备记录对应，再退出回到本地。

## 先读错误指向哪一步，再改变条件

若显示 `Could not resolve hostname`，客户端还没把名称变成地址；核对拼写和 `.local` 条件，改用可信来源记录的数字 IP。数字成功就把名称问题单独记录，不再重配已经可用的网络。

`Connection timed out` 表示等待期间没有取得连接回应，先看地址归属、系统启动、网络隔离和路径策略。`Connection refused` 表示收到拒绝，一般优先检查 SSH 是否启用及端口；拒绝也可能由中间策略设备返回，不能只凭一句话认定整台目标正常。

`Permission denied` 已进入认证阶段，先核对远端用户名、账户密码或密钥及服务允许方式。密码输入不显示字符是正常现象，不要因此替换成 Windows PIN。

`REMOTE HOST IDENTIFICATION HAS CHANGED!` 是主机密钥与旧记录不符，可能因系统重装、地址换了设备或冒充。先通过本地或可信入口核对新指纹，确认原因后才移除对应旧记录：

```powershell
ssh-keygen -R 192.168.1.42
```

这个命令在 Windows 处理已确认失效的主机记录，地址要替换；使用过主机名还要核对相应记录。原因不明时保留警告，不用清空全部 known_hosts 来继续。

## 最低安全边界

VPN = 在现有网络上建立受保护的私有网络连接，使获准设备通过受控路径通信。

Raspberry Pi Connect = 树莓派官方提供的远程桌面和远程终端服务。

- 第一次练习限定在自己管理的局域网；跨互联网访问优先使用受控 VPN 或 Raspberry Pi Connect，不把路由器端口映射作为入门步骤。
- 使用自己创建的用户名和唯一密码，不沿用旧教程中的固定默认账户。
- 经常使用时再学习公钥认证；私钥只保留在可信客户端，不能发送给别人或复制到树莓派。
- 修改认证设置前保留可用的本地入口；只有在另一个终端实际验证密钥登录成功后，才考虑关闭密码认证。
- SSH 登录不会自动获得管理员权限，执行 `sudo` 仍受远程账户权限控制。

## 小练习：错误停在哪一步

下面是三份给定记录，不需要制造真实故障：A 为 `Connection timed out`，B 为 `Permission denied`，C 为数字 IP 登录成功但 `.local` 显示 `Could not resolve hostname`。

1. 哪份优先查账户？哪份优先查地址与网络路径？
2. C 是否需要重装 SSH？先查什么？
3. 可选实操：在已成功的会话执行三项只读命令并 `exit`。记录哪台设备、哪个账户、哪个目录，以及返回的本地提示符；不执行安装或删除。

### 参考结果与解释

1. B 查认证，A 查连接回应与路径；到达阶段不同，改密码不能代替网络检查。
2. 不需要。数字地址已证明 SSH 登录可用，先查主机名拼写与局域网名称解析条件。
3. 结果应与目标记录一致；`exit` 后恢复本地窗口，远端继续运行。没有设备用题目完成核心判断即可。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| Raspberry Pi 官方：远程访问 | https://www.raspberrypi.com/documentation/computers/remote-access.html | 2026-08-08 | 核对 SSH 默认状态、连接命令、远程终端与远程桌面的区别 |
| Raspberry Pi 官方：系统配置 | https://www.raspberrypi.com/documentation/computers/configuration.html | 2026-08-08 | 核对 Control Centre 和 `raspi-config` 的当前 SSH 入口 |
| Raspberry Pi 官方：安装与无屏设置 | https://www.raspberrypi.com/documentation/computers/getting-started.html | 2026-08-08 | 核对 Imager 的用户、网络和 Remote Access 设置 |
| Microsoft：OpenSSH for Windows 概述 | https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-overview | 2026-08-08 | 核对 Windows 中的客户端—服务端结构与组件 |
| Microsoft：安装 OpenSSH | https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse | 2026-08-08 | 核对 Windows 可选功能中的 OpenSSH Client 安装入口 |
| [Raspberry Pi 官方 Imager 与 SSH 源文](https://github.com/raspberrypi/documentation/tree/e47af6c2998fa5a6195ccc5dc4b8f1561f212584/documentation/asciidoc/computers) | 固定提交 `e47af6c2998fa5a6195ccc5dc4b8f1561f212584`，2026-10-02 获取；图片 CC BY-SA 4.0 | 核对 User、Remote Access、Control Centre 和 SSH 启用；原图位置见模块配图维护记录 |

## 下一篇

SSH 入门专题到此结束。回到 [网络学习入口](../../README.md)，继续选择按需排障或其他网络应用；Linux 与 ROS 2 学习入口见 [软件学习路线](../../../../学习路线/软件学习路线.md)。
