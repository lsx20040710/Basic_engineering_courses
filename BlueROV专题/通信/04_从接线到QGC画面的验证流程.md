# BlueROV 从接线到出现画面的完整链路

> 状态：草稿
> 顺序编号：04
> 上一篇：[QGroundControl 的 MAVLink 与视频通道](./03_QGroundControl的MAVLink与视频通道.md)
> 下一篇：[连接与视频故障分层排查](./05_连接与视频故障分层排查.md)
> 更新时间：2026-09-24
> 适用范围：Windows 10/11 水面电脑、FXTI/Fathom-X 系留链路、旧式 Raspberry Pi Companion、Pixhawk/ArduSub，以及 QGroundControl 5.1.4。

## 学习目标

完成本篇后，应能在车辆保持未解锁的前提下，按“物理 Link → 正确网卡 → IP 与路由 → ARP 与 Ping → 艇载服务 → MAVLink → 遥测 → 视频”的顺序完成一次启动验证，并能说明每个可见结果证明了哪一段、尚未证明哪一段。

## 前置知识

先读 [QGroundControl 的 MAVLink 与视频通道](./03_QGroundControl的MAVLink与视频通道.md)，并确认已经理解：

- `192.168.2.1/24` 属于水面电脑的 ROV 专用网卡；
- `192.168.2.2/24` 属于本文范围内的艇载计算机；
- UDP `14550` 常用于 QGC 接收 MAVLink；
- UDP H.264 视频常由 QGC 在 `0.0.0.0:5600` 接收；
- `ping` 成功不能替代 MAVLink 和视频验证。

## 范围边界

本文只适用于元信息列出的旧式硬件与软件组合。外观相似的 BlueROV 可能使用不同艇载计算机、飞控、系留接口、管理服务或地面站版本；不满足本篇范围时，只复用分层方法，不直接照抄地址、端口和界面入口。

旧式 Companion 的管理页 `http://192.168.2.2:2770/` 只在当前系统确实提供该服务时检查。该页面不是 QGC 建立 MAVLink 和视频接收的前置条件，也不能代表 Pixhawk、摄像头和全部艇载服务都正常。

本篇只完成网络与画面验证，不包含摇杆校准、解锁、推进器测试、飞行模式设置、固件升级、参数恢复和网络批量重置。

## 本篇怎样承接上一篇

上一篇分别解释了 QGC、MAVLink 与视频流的职责。本篇把它们放回一次真实启动过程：每完成一步，立即观察输出并记录证据，再决定是否具备进入下一步的条件。

## 为什么必须按固定顺序验证

BlueROV 的控制、遥测和视频共享部分硬件与 IP 路径，但后半段使用不同程序和 UDP 端口。若 FXTI 没有 Link，修改 QGC 视频端口不会恢复物理链路；若 `ping` 已经成功而只有视频空白，重新填写电脑 IP 又会破坏已经成立的条件。

启动闭环 = 从安全状态开始，按数据实际经过的顺序验证每一段，并以“遥测和视频分别持续正常、车辆仍未解锁”作为结束标准。

![BlueROV 从安全接线到遥测和视频的启动验证流程](./images/03.4_bluerov_startup_validation_flow.svg)

上图是一条带停止条件的验证流程。某一步没有得到预期结果时，先记录失败所在层，再进入下一篇的对应排查分支；不要同时修改后面多层的设置。

## 开始前的安全状态

开始接线前先满足下面条件：

- 车辆处于未解锁状态，本文全程不执行 Arm、解锁、推进器测试或电机测试；
- 推进器周围没有手、线缆、工具和其他物体，不在空气中尝试转动推进器；
- 电池舱、电子舱、泄压阀和系留连接已经按对应硬件手册完成装配与密封检查；
- 水面电脑电量充足，Windows 不处于即将休眠状态；
- 已记录原来的网卡 IPv4 配置，后续需要恢复其他用途时有明确依据；
- QGC 显示或操作与本文不一致时，先确认实际版本为 `5.1.4`，不套用其他版本截图猜测按钮。

这一步的预期结果是：车辆可以安全供电，但任何网络检查都不会导致推进器动作。安全条件不满足时停止，不进入通电和软件步骤。

## 第 1 阶段：先建立物理链路

### 第 1 步：连接 FXTI、系留线并给 ROV 供电

在 ROV 尚未供电时完成水面端连接：

1. 把系留线或线盘延长线插入 FXTI 的系留接口，按接口标记锁紧；
2. 使用匹配的 USB 线把 FXTI 接到 Windows 水面电脑；
3. 按车辆硬件手册给已经完成密封检查的 ROV 供电；
4. 等待 FXTI 和艇载设备建立链路。物理 Link 可能早于 Raspberry Pi 完成系统启动。

#### 可观察的预期结果

- FXTI 的 `POWER` 指示灯亮，说明水面端接口已经获得电源；
- 等待链路建立后，`LINK` 或 `LINK ACTIVE` 指示灯亮，说明水面端与艇载端 Fathom-X 已建立链路；
- Windows 出现一块已连接的以太网或 USB 以太网适配器。

#### 失败时停在哪一层

| 现象 | 当前停止层 | 已经可以优先检查什么 |
| --- | --- | --- |
| `POWER` 不亮 | 水面端供电/USB 连接 | USB 线、电脑 USB 口和 FXTI 供电 |
| `POWER` 亮，`LINK` 不亮 | Fathom-X 物理链路 | ROV 是否供电、系留接头、线盘延长线和艇载 Fathom-X 供电 |
| 两灯亮，Windows 没有新增网卡 | 水面电脑本地接口 | FXTI 内部 USB 以太网接口、USB 数据连接和 Windows 驱动识别 |

`LINK` 亮只证明物理链路已经建立，尚未证明 Windows 选对网卡、IP 正确、艇载系统完成启动或 QGC 能收到数据。此步失败时先停在物理层，不修改 `192.168.2.1`、QGC 端口、飞控固件或参数。

## 第 2 阶段：让 Windows 使用正确的 ROV 网卡

### 第 2 步：用图形界面辨认 FXTI 对应的网卡

1. 点击 Windows 开始按钮，搜索并打开“控制面板”；
2. 进入“网络和共享中心” → 左侧“更改适配器设置”；
3. 在“网络连接”窗口中观察每一块以太网、Wi-Fi 和虚拟网卡的名称与状态；
4. 找到随 FXTI USB 连接出现并变为已连接的接口。它常显示为 Realtek USB 以太网设备，但最终应以实际适配器描述和连接状态为准；
5. 无法确定时，保持车辆未解锁，只断开并重新插入一次水面电脑与 FXTI 之间的 USB 线，观察哪块接口随之消失或变为未连接。重新连接后等待 `POWER` 与 `LINK` 恢复。

#### 可观察的预期结果

能够指出一块唯一的 ROV 专用网卡，并说明它对应 FXTI；Wi-Fi 和 VPN/TUN 等虚拟网卡仍被识别为其他接口。

#### 失败时停在哪一层

- 拔插 FXTI 后没有任何接口状态变化：停在 Windows 网卡识别层；
- 多块接口同时变化，仍无法确认：记录每块接口的适配器描述和状态，不猜测着改地址；
- 只有“网络电缆被拔出”：返回第 1 步检查 `LINK` 和物理连接。

### 第 3 步：只给正确网卡设置 `192.168.2.1/24`

在“网络连接”窗口中：

1. 右键已经确认的 ROV 专用网卡 → “属性”；
2. 选中“Internet 协议版本 4（TCP/IPv4）” → “属性”；
3. 在修改前截图或抄下原配置，保留恢复依据；
4. 选择“使用下面的 IP 地址”，按下表填写；
5. 不给这块专用网卡填写网关和 DNS；
6. 点击“确定”，再关闭属性窗口。

| Windows 字段 | 本篇填写值 | 作用 |
| --- | --- | --- |
| IP 地址 | `192.168.2.1` | 水面电脑 ROV 专用网卡的地址 |
| 子网掩码 | `255.255.255.0` | `/24`，把 `192.168.2.2` 判断为同网段目标 |
| 默认网关 | 留空 | `.1` 到 `.2` 同网段直连，不经路由器 |
| 首选 DNS 服务器 | 留空 | 后续使用数字 IP，不需要名称解析 |
| 备用 DNS 服务器 | 留空 | 同上 |

不要修改仍用于互联网的 Wi-Fi。Wi-Fi 可以继续使用 DHCP 获取自己的地址、网关和 DNS；两块网卡的配置相互独立。

#### 可观察的预期结果

打开该网卡“状态” → “详细信息”，或在 PowerShell 中运行 `ipconfig /all`，应在正确的适配器下看到：

```text
IPv4 地址：   192.168.2.1
子网掩码：    255.255.255.0
默认网关：    本接口为空
```

#### 失败时停在哪一层

- 地址仍为 `169.254.x.x`：静态设置没有应用到当前接口，或查看的是另一块网卡；
- `192.168.2.1` 出现在已断开的旧网卡下：地址配置对象选错；
- 当前网卡已经使用 `192.168.2.2`：与艇载计算机常用地址冲突，不继续测试；
- Wi-Fi 被改成 `.1/24`：恢复 Wi-Fi 原配置，再给真正的 ROV 网卡设置地址。

这些现象停在本机接口配置层。此时尚未验证系留链路另一端的 IP，不启动固件或参数修复。

### 第 4 步：用只读命令验证路由、ARP 和 Ping

点击开始按钮，搜索并打开 PowerShell。下面的命令只读取或探测网络状态，不修改网卡、路由和防火墙。

先确认地址位于正确接口：

```powershell
ipconfig /all
```

再查看 `192.168.2.0/24` 指向的接口：

```powershell
Get-NetRoute -AddressFamily IPv4 -DestinationPrefix "192.168.2.0/24" |
    Format-Table DestinationPrefix, NextHop, InterfaceAlias, RouteMetric
```

预期结果是 `192.168.2.0/24` 指向刚才确认的 ROV 专用网卡。直连路由的 `NextHop` 可能显示 `0.0.0.0`，这里表示目标在本地链路上，不是要访问的远程地址。

随后向艇载计算机发送四次 ICMP 请求：

```powershell
ping -n 4 192.168.2.2
```

最后查看正确接口下的 ARP 缓存：

```powershell
arp -a -N 192.168.2.1
```

#### 可观察的预期结果

- 路由表把 `192.168.2.0/24` 指向 ROV 专用网卡；
- `ping` 收到来自 `192.168.2.2` 的回复；
- `arp -a -N 192.168.2.1` 在该接口下显示 `192.168.2.2` 对应的动态 MAC 地址。

#### 失败时停在哪一层

| 现象 | 当前停止层 | 当前结果没有证明什么 |
| --- | --- | --- |
| 没有 `.2/24` 直连路由，或接口指错 | Windows 地址/路由 | 数据会从预期 ROV 网卡发出 |
| 尝试通信后仍没有 `.2` 的 ARP 映射 | 本地链路到艇载接口 | 艇载端已启动并使用 `.2` |
| 有 `.2` 的 ARP 映射，但 `ping` 超时 | ICMP/艇载响应 | ICMP 一定放行；上层应用一定失败 |
| `ping` 回复来自 `.2` | IP 往返已经成立 | MAVLink、视频和具体端口正常 |

本篇定义的旧式 Companion 通常应回应 `ping`。没有得到预期回复时，先转入下一篇的物理、接口和 IP 分支，不用 QGC 的“无车辆”重复证明同一故障。

## 第 3 阶段：分别验证艇载服务、MAVLink 和视频

### 第 5 步：按当前系统确认旧式 Companion 管理页

只有已经确认当前艇载系统提供旧式 Companion 管理服务时，才执行本步：

1. 打开浏览器；
2. 点击地址栏，完整输入 `http://192.168.2.2:2770/`，不要把地址输入搜索框；
3. 等待页面加载，只读取软件版本和服务状态，不点击更新、重启、重置或恢复按钮。

#### 可观察的预期结果

管理页可以打开，页面内容来自 `192.168.2.2:2770`。这为“IP 路径 + 对端 TCP 2770 服务 + 浏览器访问”提供证据。

#### 失败时停在哪一层

- `ping` 也失败：仍停在更低的物理、地址或 IP 可达性层；
- `ping` 成功，但页面打不开：停在 TCP `2770`、艇载管理服务或浏览器访问层；
- 当前系统本来不提供该服务：把本步记为“不适用”，不能据此判定网络失败。

管理页成功不等于 Pixhawk 已与 Companion 交换 MAVLink，也不等于摄像头正在向 QGC 推流。即使此可选页面失败，只要低层网络证据已经成立，也应把 QGC 两条 UDP 通道作为独立对象继续验证。

### 第 6 步：让 QGC 5.1.4 准备接收 MAVLink

1. 从 Windows 开始菜单或已确认的快捷方式打开 QGroundControl 5.1.4；
2. 保持车辆未解锁，不进入 Arm、Motor Test 或参数恢复操作；
3. 点击左上角 QGroundControl 应用菜单图标 → “Application Settings（应用设置）” → “Comm Links（通信链路）”；
4. 确认 UDP 自动连接处于启用状态。默认旧式链路由 QGC 在本地 UDP `14550` 接收，不需要先重复新建多个手动 UDP 链路；
5. 回到主界面并等待艇载端持续发送 MAVLink 心跳。

需要确认本地端口时，可以在 QGC 保持运行的情况下打开 PowerShell，执行只读命令：

```powershell
$mavlinkEndpoint = Get-NetUDPEndpoint |
    Where-Object LocalPort -eq 14550
$mavlinkEndpoint |
    Format-Table LocalAddress, LocalPort, OwningProcess
$mavlinkEndpoint | ForEach-Object {
    Get-Process -Id $_.OwningProcess |
        Format-Table Id, ProcessName
}
```

第一张表只说明本机存在 UDP 端点；必须用第二张表把 `OwningProcess` 对应到 QGroundControl 进程，才能称为 QGC 的接收端点。

#### 可观察的预期结果

- Windows 出现 UDP `14550` 本地端点，且端点所有者确认为 QGroundControl；
- QGC 收到有效 MAVLink 心跳后创建车辆，界面不再停留在“没有车辆”的状态；
- QGC 开始接收参数和状态信息，连接不会反复消失、重建。

#### 失败时停在哪一层

| 现象 | 当前停止层 |
| --- | --- |
| QGC 运行后没有由 QGroundControl 持有的 UDP `14550` 端点 | QGC 自动连接、通信链路或本地端口占用 |
| QGC 的 `14550` 端点已确认，但始终没有车辆 | MAVLink 数据到达、防火墙、Companion 转发或 Pixhawk 内部连接 |
| 车辆出现后又反复断开 | MAVLink 连续性、链路质量或艇载转发状态 |

本步只确认 QGC 是否准备接收以及是否收到心跳，不通过关闭全部 Windows 防火墙来试错。具体规则和数据到达情况放在下一篇分层检查。

### 第 7 步：在 QGC 中设置 UDP H.264 视频接收

1. 点击左上角 QGroundControl 应用菜单图标 → “Application Settings（应用设置）” → “Video（视频）”；
2. 把 `Video Source（视频源）` 设为 `UDP h.264`；
3. 把 `UDP URL` 填为 `0.0.0.0:5600`；
4. 返回 `Fly View`，等待 QGC 建立视频接收与解码流程。

`0.0.0.0:5600` 表示 QGC 在水面电脑的所有本地 IPv4 接口上等待 UDP `5600` 视频，不表示艇载计算机应把视频发向地址 `0.0.0.0`。艇载视频发送端的目标应是水面电脑可达地址 `192.168.2.1:5600`。

需要确认本地端点时，在 QGC 保持运行并返回 Fly View 后执行：

```powershell
$videoEndpoint = Get-NetUDPEndpoint |
    Where-Object LocalPort -eq 5600
$videoEndpoint |
    Format-Table LocalAddress, LocalPort, OwningProcess
$videoEndpoint | ForEach-Object {
    Get-Process -Id $_.OwningProcess |
        Format-Table Id, ProcessName
}
```

同样需要确认端点所有者是 QGroundControl；其他进程占用 `5600` 不能证明 QGC 已准备接收视频。

#### 可观察的预期结果

- QGC 的视频源显示为 UDP H.264；
- 本地接收地址与端口为 `0.0.0.0:5600`；
- Windows 可以看到相应 UDP 本地端点，且端点所有者确认为 QGroundControl；
- Fly View 视频区域出现来自艇载摄像头的连续画面。

#### 失败时停在哪一层

| 现象 | 当前停止层 |
| --- | --- |
| 没有由 QGroundControl 持有的 UDP `5600` 端点 | QGC 视频源、URL、端口占用或视频接收初始化 |
| QGC 的 `5600` 端点已确认，但始终没有画面 | 艇载视频发送、目标地址/端口、防火墙或数据未到达 |
| 已有数据迹象但画面黑屏、花屏或无法解码 | H.264 数据、QGC 解码器或图形渲染 |
| 能显示但持续卡顿 | 带宽、丢包、抖动、解码负载或链路质量 |

这一步失败时不重新设置已经通过验证的 `.1/24`，也不把固件升级或恢复参数放入视频接收主流程。

### 第 8 步：把心跳、遥测和视频分开确认

仅看到 QGC 窗口或一张静止画面不够。使用下面三个互不替代的成功证据。

#### 确认 MAVLink 心跳

车辆出现在 QGC 后，点击左上角应用菜单 → “Analyze Tools（分析工具）” → “MAVLink Inspector”。列表中应持续出现 `HEARTBEAT`，更新频率和消息计数应继续变化。

`HEARTBEAT` 持续更新证明 QGC 正在收到车辆的 MAVLink 存活消息。它不证明所有传感器值正确，也不证明视频存在。

#### 确认遥测

继续观察 MAVLink Inspector 或 Fly View 的仪表。除 `HEARTBEAT` 外，应持续出现车辆实际配置发送的状态或姿态消息，例如 `SYS_STATUS`、`ATTITUDE` 等；具体消息集合以当前 ArduSub 配置为准。

遥测值持续刷新证明 MAVLink 通道承载的不只是一次车辆发现。验证期间不需要解锁，也不需要转动推进器。

#### 确认视频

观察 Fly View 中的画面是否连续更新。需要确认不是停留在旧帧时，可以在摄像头视野内移动一个测试标志，同时让人员、手和物体始终远离推进器。

画面连续变化证明视频发送、UDP `5600` 接收和 QGC 解码显示在当前时段共同成立。它仍不证明 MAVLink 控制与遥测正常。

| 观察对象 | 成功证据 | 不能替代的检查 |
| --- | --- | --- |
| 心跳 | `HEARTBEAT` 持续更新，QGC 保持车辆连接 | 其他遥测内容、视频 |
| 遥测 | 状态或姿态消息持续刷新 | 视频、推进器实际控制 |
| 视频 | Fly View 画面连续变化 | MAVLink 心跳、控制命令 |

## 完整示例：一次从断电到出现画面的闭环

下面记录一组教学成功结果，不代表已经对读者设备实测：

| 顺序 | 操作输入 | 可观察输出 | 得到的结论 |
| --- | --- | --- | --- |
| 1 | FXTI 接入电脑、系留接头锁紧、ROV 按手册供电 | `POWER` 和 `LINK ACTIVE` 亮 | 水面端供电与 Fathom-X 物理 Link 成立 |
| 2 | 在网络连接窗口辨认 USB 以太网接口 | 拔插 FXTI 时只有目标接口变化 | 已找到真正的 ROV 专用网卡 |
| 3 | 给该接口设置 `.1/24`，网关与 DNS 留空 | 正确接口显示 `192.168.2.1/24` | 本机地址条件成立 |
| 4 | 查路由、`ping .2`、查看 ARP | 路由指向目标网卡，`.2` 回复并出现动态 MAC | 本地链路与 IPv4 往返成立 |
| 5 | 打开 `http://192.168.2.2:2770/` | 当前旧式系统提供的页面加载 | 对端 TCP 管理服务可达 |
| 6 | 启动 QGC 并检查 UDP `14550` | QGC 创建车辆，`HEARTBEAT` 持续更新 | MAVLink 心跳链路成立 |
| 7 | 查看状态或姿态消息 | 多类遥测持续刷新 | MAVLink 遥测连续成立 |
| 8 | 设置 UDP H.264 `0.0.0.0:5600` | Fly View 出现连续画面 | 视频发送、接收与解码链路成立 |

完整因果链如下：

```text
安全未解锁
→ FXTI 与 Fathom-X 建立 Link
→ Windows 找到正确网卡并使用 192.168.2.1/24
→ 数据经该接口到达 192.168.2.2
→ Companion 转发 Pixhawk/ArduSub 的 MAVLink 到 UDP 14550
→ QGC 收到心跳并持续显示遥测
→ Companion 向 192.168.2.1:5600 发送视频
→ QGC 在 0.0.0.0:5600 接收、解码并显示画面
```

## 完整成功标准

一次启动只有同时满足下面条件，才算完成本文闭环：

- 车辆全程保持未解锁，没有执行推进器测试；
- FXTI 的 `POWER` 和 `LINK`/`LINK ACTIVE` 保持正常；
- 已通过图形界面确认真正的 ROV 专用网卡；
- 该接口为 `192.168.2.1/24`，默认网关和 DNS 留空，Wi-Fi 原配置未被替换；
- `192.168.2.0/24` 路由指向该接口，`.2` 的 ARP 映射和 `ping` 回复符合预期；
- 旧式 Companion 管理页在当前系统提供时可以只读访问；
- QGC 使用 UDP `14550` 收到持续 `HEARTBEAT`，车辆连接稳定；
- 除心跳外的实际遥测消息持续刷新；
- QGC 使用 UDP H.264 `0.0.0.0:5600` 显示连续视频；
- 连续观察至少 60 秒，没有反复掉线、画面冻结或明显数据中断。

管理页、MAVLink 与视频是三个不同成功点。可选管理页不适用时，应记录系统范围依据；MAVLink 和视频仍必须各自获得直接证据。

## 常见误区

误区：FXTI 的 Link 灯亮，说明 QGC 一定能连接。

判断：Link 只证明物理链路；IP、路由、艇载服务、UDP 端口和应用仍需逐层验证。

误区：把 Wi-Fi 改成 `192.168.2.1` 也能完成设置。

判断：`.1/24` 必须配置到连接 FXTI 的 ROV 专用网卡；Wi-Fi 保留自己的网络职责。

误区：直连配置必须把 `192.168.2.1` 再填进默认网关和 DNS。

判断：`.1` 是水面电脑自己的接口地址；同网段数字地址直连不需要这两个字段。

误区：管理页能打开，说明 Pixhawk、MAVLink 和视频都正常。

判断：该结果只覆盖 IP 路径和一个 TCP 管理服务，后续数据通道仍需分别验证。

误区：`ping` 成功，UDP `14550` 和 `5600` 就一定能收到数据。

判断：`ping` 使用 ICMP；QGC 的 UDP 监听、发送端、防火墙和应用处理均未被它验证。

误区：艇载端应把视频发送给 `0.0.0.0:5600`。

判断：`0.0.0.0` 是 QGC 本地绑定全部 IPv4 接口的写法；艇载端目标应是可达的水面电脑地址。

误区：连接失败时先升级固件、恢复参数或关闭全部防火墙。

判断：这些操作同时改变大量条件。先按本篇记录失败层，再对已证实原因做最小修正。

## 小练习

1. `POWER` 亮而 `LINK` 不亮时，为什么不应先修改 QGC 视频端口？
2. `.2` 能 `ping` 通，但 QGC 没有车辆。已经证明了哪些层，下一检查点是什么？
3. QGC 已持续显示遥测，但没有视频。为什么不应重新设置 `.1/24`？
4. 管理页打不开但 `ping` 成功时，故障边界应放在哪一层？这个可选服务是否必然阻止 QGC 验证？
5. QGC 有画面但 MAVLink Inspector 没有持续心跳，能否认定整套连接成功？

### 参考判断

1. `POWER` 只证明已供电，`LINK` 不亮表示物理或链路层尚未建立；视频端口位于更后的应用层，修改它不会修复接头、系留或两端接口。
2. 已证明当前选中路径上的同网段邻居发现与 ICMP 往返成立；下一步应确认 QGC 是否持有 UDP `14550` 端点，并沿 Companion/MAVProxy、Pixhawk 和 `HEARTBEAT` 检查 MAVLink。
3. 持续遥测已经证明 ROV 网卡、IP 路径和 MAVLink 通道的一部分稳定工作；应保留 `.1/24`，转查摄像头、视频发送目标、UDP `5600`、防火墙、封装与解码。
4. 故障已缩小到 TCP `2770`、艇载管理服务或浏览器访问层。该页面是可选检查点，不是 QGC 接收 MAVLink 与视频的必然前置条件。
5. 不能。画面只验证视频通道；没有持续心跳表示 MAVLink 通道尚未得到成功证据。

## 达标检查

- 能从未解锁状态开始，按物理层到应用层完成全部步骤；
- 每一步都能说出一个可观察的预期结果和对应失败层；
- 能用图形界面找出 FXTI 对应网卡，并只给该接口设置 `.1/24`；
- 能用只读命令证明路由、ARP 和 `ping` 的结果；
- 能在 QGC 5.1.4 中分别确认 UDP `14550`、心跳、持续遥测与 UDP H.264 `5600` 视频；
- 不会把管理页、`ping`、遥测或视频中的任一成功现象扩大成整条链路已经成功。

## 扩展资料

| 资料 | 获取位置 | 版本/查询日期 | 用途 |
| --- | --- | --- | --- |
| Blue Robotics：BlueROV2 Software Setup（R3 and Older） | https://bluerobotics.com/learn/bluerov2-software-setup-r3-and-older/ | 旧式 Companion/QGC 路线，2026-09-11 查询 | 核对 Windows `192.168.2.1/24`、QGC 自动连接和传统链路范围 |
| Blue Robotics：BlueROV2 R3 Assembly Guide | https://bluerobotics.com/learn/bluerov2-assembly-r3-version/ | R3，2026-09-11 查询 | 核对 R3 水面端应按 FXTI 指南连接，以及车辆装配范围 |
| Blue Robotics：Fathom-X Tether Interface | https://bluerobotics.com/store/comm-control-power/tether-interface/fathom-x-tether-interface-board-set-copy/ | 2026-09-11 查询 | 核对 Fathom-X 延伸以太网、供电和 Link/Data 指示职责 |
| ArduSub：Companion Computer Software（归档） | https://www.ardusub.com/introduction/required-software/companion-computer-software.html | 旧式系统，2026-09-11 查询 | 核对旧式 Companion 转发 MAVLink、推送视频及 `:2770` 管理入口；不用于其他系统 |
| QGroundControl：v5.1.4 Release | https://github.com/mavlink/qgroundcontrol/releases/tag/v5.1.4 | v5.1.4 | 固定本文采用的 QGC 软件版本边界 |
| QGroundControl User Guide：Comm Links | https://docs.qgroundcontrol.com/Stable_V5.1/en/qgc-user-guide/settings_view/comm_links.html | Stable v5.1，2026-09-11 查询 | 核对 UDP 自动连接与通信链路设置职责；界面以本机 5.1.4 为准 |
| QGroundControl User Guide：Video | https://docs.qgroundcontrol.com/Stable_V5.1/en/qgc-user-guide/settings_view/video.html | Stable v5.1，2026-09-11 查询 | 核对 UDP H.264 和 `0.0.0.0:5600` 视频接收设置 |
| QGroundControl User Guide：MAVLink Inspector | https://docs.qgroundcontrol.com/Stable_V5.1/en/qgc-user-guide/analyze_view/mavlink_inspector.html | Stable v5.1，2026-09-11 查询 | 核对通过消息列表和更新频率确认持续 MAVLink 接收的方法 |
| Microsoft Learn：`Get-NetRoute` | https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netroute | 2026-09-11 查询 | 核对 Windows 路由表只读查询 |
| Microsoft Learn：`Get-NetUDPEndpoint` | https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netudpendpoint | 2026-09-11 查询 | 核对 Windows UDP 本地端点只读查询 |

## 下一篇

下一篇：[连接与视频故障分层排查](./05_连接与视频故障分层排查.md)。它将从本篇记录下来的失败层出发，分别处理全断、无 MAVLink、有遥测无视频和画面卡顿，不重复执行已经通过验证的步骤。
