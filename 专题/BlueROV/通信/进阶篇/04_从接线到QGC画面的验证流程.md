# BlueROV 从接线到出现画面的完整链路

> 状态：草稿
> 篇章级别：进阶篇
> 顺序编号：04
> 上一篇：[QGroundControl 的 MAVLink 与视频通道](./03_QGroundControl的MAVLink与视频通道.md)
> 下一篇：[连接与视频故障分层排查](./05_连接与视频故障分层排查.md)
> 更新时间：2026-10-02
> 适用范围：Windows 10/11 水面电脑、FXTI/Fathom-X 系留链路、旧式 Raspberry Pi Companion、Pixhawk/ArduSub，以及 QGroundControl 5.1.4。

## 每走一段，就取得这段自己的结果

上一篇已把 MAVLink 与视频分开，现在按实际启动顺序把它们接起来。我们先确认 Link 和正确网卡，再读地址与路径，最后分别观察心跳、遥测和连续画面。全程保持未解锁，不做推进器测试。

某项失败时记录操作、完整现象与已经正常的部分，再转下一篇对应分支；成功不是“QGC 已打开”，而是两条应用通道在当前观察时段各有直接证据。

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

## 顺序是为了知道下一步已有哪个条件

Link 没建立时，视频端口不会修复接头；已有持续遥测却只有视频黑屏时，则可把细查集中到视频分支。下面图按共享部分到独立应用排列，某步未达预期就先定位，不必把更后面的设置全部改一遍。

![BlueROV 从安全接线到遥测和视频的启动验证流程](../images/03.4_bluerov_startup_validation_flow_生成示意.png)

AI 生成教学示意，非实拍。 上方链路省略两端系留接口和供电，仅表示通信关系，实际接线回看物理拓扑一课。

Ping 与管理页不是所有平台的强制门槛；本课旧 Companion 通常回应 Ping，网页也只在实际提供时作为独立检查。ICMP 被禁止但规定应用成功时，应如实分别记录，不能把前面的通用分层方法变成死板串行阻断。

## 开始前的安全状态

开始接线前先满足下面条件：

- 车辆处于未解锁状态，本文全程不执行 Arm、解锁、推进器测试或电机测试；
- 推进器周围没有手、线缆、工具和其他物体，不在空气中尝试转动推进器；
- 电池舱、电子舱、泄压阀和系留连接已经按对应硬件手册完成装配与密封检查；
- 水面电脑电量充足，Windows 不处于即将休眠状态；
- 已记录原来的网卡 IPv4 配置，后续需要恢复其他用途时有明确依据；
- QGC 显示或操作与本文不一致时，先确认实际版本为 `5.1.4`，不套用其他版本截图猜测按钮。

这一步的预期结果是：车辆可以安全供电，但任何网络检查都不会导致推进器动作。安全条件不满足时停止，不进入通电和软件步骤。

## 先连线，再等 Link 与系统启动

ROV 尚未供电时，按硬件手册接好系留或线盘延长线，锁紧标记接口；用匹配的数据 USB 线把 FXTI 接到 Windows。完成装配与安全条件后，再按手册给车辆供电。

先观察水面 POWER，再观察 LINK 或 LINK ACTIVE，随后看 Windows 是否识别以太网适配器。POWER 支持水面接口已供电，Link 支持系留两端建立链路；它们可能早于 Pi 完成启动，不能立刻要求网页出现。

POWER 不亮，检查 USB 与供电；POWER 亮但 Link 未建立，检查艇载端供电、系留接头、延长线和对应接口。两灯正常却没有网卡，则检查电脑端 USB 数据连接与驱动识别。先让这些对象对应，不通过改 IP 或飞控参数处理物理失败。

## 找到当前 FXTI 接口，把地址读回到这一块

在开始菜单搜索“控制面板”，进入“网络和共享中心 → 更改适配器设置”。看各适配器状态与描述，确认哪个随 FXTI 接入出现或变为已连接。确需辨认且允许短暂中断时，只对电脑端 USB 做一次受控拔插，等 Link 恢复；不要猜“以太网 2”必然是哪台设备。

右键这块 ROV 网卡 → 属性 → Internet 协议版本 4（TCP/IPv4）→ 属性。先记录原来的自动或手动状态及数值，选择使用下面的地址：

```text
IP 地址：192.168.2.1
子网掩码：255.255.255.0
默认网关、首选 DNS、备用 DNS：留空
```

先对照微软原图中右侧的手动地址选项和 IP、Subnet mask、Default gateway、DNS 四组字段。

![Windows 经典 IPv4 属性的共同字段](../images/官方_Windows_IPv4属性.png)

原图左侧是 Hyper-V 虚拟适配器，地址为 `192.168.100.10`，还填了网关和 DNS。这里只借字段位置，实际修改自己已经确认的 FXTI 网卡，按本课填写 `.1/24` 并留空网关与 DNS；不要照图改虚拟网卡或复制数字。

点击确定保存。Wi-Fi 保持自己的配置，有线这里只做同子网数字地址通信。打开该接口的“状态 → 详细信息”，或在 PowerShell 读配置：

```powershell
ipconfig /all
```

在实际 FXTI 适配器下找到 `.1` 和掩码，不是在整段输出里搜到一次就算完成。仍为 `169.254` 时，查设置是否应用及是否看错接口；`.1` 留在断开的旧 USB 网卡时，先定位配置对象；本接口若用了 `.2`，则与默认 Pi 地址冲突。误改 Wi-Fi 时按原记录恢复。

### 数字正确后，还要读实际出口

下面命令读取 `/24` 直连路线：

```powershell
Get-NetRoute -AddressFamily IPv4 -DestinationPrefix "192.168.2.0/24" |
    Format-Table DestinationPrefix, NextHop, InterfaceAlias, RouteMetric
```

它应指向已确认接口，NextHop 为 `0.0.0.0` 时表示本地交付，不是远端目标。不过，只找到 `/24` 不能排除更具体的 TUN 路线，再读取实际目标选择：

```powershell
Test-NetConnection 192.168.2.2 -DiagnoseRouting |
    Format-List RemoteAddress, SelectedSourceAddress,
        OutgoingInterfaceIndex, SelectedNetRoute
```

选中源地址应为 `.1`、接口应为 FXTI 对应网卡。不符时查更具体路线和同前缀的有效代价，按 [多网卡排障](../../../../通用基础/网络基础/进阶篇/路由与联网/01_两张网卡、路由与防火墙.md) 关联接口编号。

再探测并读相应接口的 ARP：

```powershell
ping -n 4 192.168.2.2
arp -a -N 192.168.2.1
```

收到目标回显，并在正确接口取得 `.2 → MAC`，支持当前路径的邻居发现与 ICMP 往返。ARP 可能是缓存，超时也可能是响应策略；两项要一起看。无映射时回查 Link、启动、地址和选路；有映射仍超时则继续区分 ICMP 与应用响应，不凭超时认定线坏。

## 网页、车辆和画面，各拿一份证据

确认当前艇载系统提供旧管理服务时，在浏览器地址栏输入 `http://192.168.2.2:2770/`。只读版本与服务状态，不点击升级或恢复。页面正常支持 Pi 的 HTTP 服务和相关路径，不证明飞控或摄像头；不提供该服务的系统记为不适用。Ping 正常而页打不开时，单独查 TCP `2770`、网页服务和浏览器，不阻断独立的 QGC 通道验证。

下面归档原图用于识别旧管理页的菜单和 Ethernet Configuration 区域，先看地址栏 `:2770/network`，再看 Current IP。

![旧 Companion 管理页中的网络状态](../images/官方_旧Companion_网络页面.png)

图中版本为 `0.0.15-38-gc2b04f2`，早于本课默认配置所依据的 `0.0.31`；Wi-Fi Connected、Internet Status 和界面数值都属于官方旧现场。它不是你的联网结果，不要点击图中的配置或重启按钮来匹配画面。

### 让 QGC 准备接收，再看有没有心跳

打开 QGC 5.1.4，点击左上应用 Q 菜单 → Application Settings → Comm Links，确认 UDP 自动连接处于预期状态。旧默认用本地 `14550`，不要重复创建多条同端口手动链路。菜单与已安装版本不同先核对版本。

保持 QGC 运行，在 PowerShell 读取端点并确认进程：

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

没有端点先查接收配置；属于其他程序先查占用；属于 QGC 才说明它准备了入口，仍未证明收到心跳。车辆出现后，进入 Q 菜单 → Analyze Tools → MAVLink Inspector，观察 `HEARTBEAT` 是否持续更新，再看 `SYS_STATUS`、`ATTITUDE` 等实际发送的消息。消息集合与频率依车辆配置，不能照抄另一设备数值。

官方 Inspector 原图可以帮你找消息名、频率和右侧 Count，不需要为了看变化而解锁车辆。

![QGC 消息检查器的消息与频率区域](../images/官方_QGC_消息检查器.jpg)

左侧列表包含 HEARTBEAT，右侧当前选中的是 ATTITUDE，Count 是这项消息的计数。图来自其他车辆，频率和姿态都不是 BlueROV 标准或本课实测；实际观察应在两个时刻确认本车辆消息持续更新，静态截图本身不证明持续性。

端点存在但无车辆，沿 Pixhawk、USB、MAVProxy、发送与系统交付调查；车辆反复出现消失，则记录心跳连续性与链路波动，不改视频源来修复这一项。

### 视频使用另一个接收器

在 Application Settings → Video，把 Source 设为 `UDP h.264`，UDP URL 设为 `0.0.0.0:5600`，返回 Fly View。这里是本地全部 IPv4 接口的绑定；发送端目标仍为实际水面 `.1:5600`。

看官方视频源下拉图，重点是被高亮的 UDP h.264 Video Stream，与 RTSP 等选项分别列出。

![QGC 官方文档中的视频源选项](../images/官方_QGC_视频源.jpg)

这张早期截图仍保留在 v5.1.4 官方仓库，用来辨认源类型。它显示 UDP Port 时代的局部界面，不是 5.1.4 完整 Video 页，也未展示 UDP URL；当前页面按本课版本源文核对 `0.0.0.0:5600`，不要照旧截图寻找不存在的同名字段。

再独立读取视频端点：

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

本机无相应入口时查视频源、URL、占用和初始化；入口属于 QGC 却无画面，先确认艇载摄像头、视频进程、目标与数据到达。已取得相应数据仍不能解码时，再查 H.264/RTP 匹配、解码与渲染；卡顿则转性能分支。

最后观察至少 60 秒，分别记录心跳、其他遥测和连续新画面。可在镜头视野移动测试标志确认不是旧帧，但人员和物体远离推进器，保持未解锁。这个时段的成功只证明当前观察范围，不宣称全部传感器或控制功能已实测。

## 留下的是逐项记录，不是一句“都正常”

可以按下面顺序写结果：供电与 Link → 当前 FXTI 接口 → `.1/24` 与实际目标路线 → ARP/Ping → 可选管理页 → QGC 端点及持续心跳 → 其他遥测 → 连续视频。

比如“管理页可打开，心跳持续，但视频未出现”，已经给出了下一篇的视频分支入口。不要把前两项成功删掉，也不要把最后一项失败改写成整条网络全断。

## 完整成功标准

一次启动只有同时满足下面条件，才算完成本文闭环：

- 车辆全程保持未解锁，没有执行推进器测试；
- FXTI 的 `POWER` 和 `LINK`/`LINK ACTIVE` 保持正常；
- 已通过图形界面确认真正的 ROV 专用网卡；
- 该接口为 `192.168.2.1/24`，默认网关和 DNS 留空，Wi-Fi 原配置未被替换；
- 到 `.2` 实际选中的源地址与出口正确，ARP/Ping 按旧默认预期取得证据；若 ICMP 被禁止则记录边界，以规定应用另证 IP 路径；
- 旧式 Companion 管理页在当前系统提供时可以只读访问；
- QGC 使用 UDP `14550` 收到持续 `HEARTBEAT`，车辆连接稳定；
- 除心跳外的实际遥测消息持续刷新；
- QGC 使用 UDP H.264 `0.0.0.0:5600` 显示连续视频；
- 连续观察至少 60 秒，没有反复掉线、画面冻结或明显数据中断。

管理页、MAVLink 与视频是三个不同成功点。可选管理页不适用时，应记录系统范围依据；MAVLink 和视频仍必须各自获得直接证据。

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
| [Microsoft：经典 IPv4 属性原图与说明](https://github.com/MicrosoftDocs/azure-docs/blob/f866371628be66e7d922bfe58ee00941d91aada0/articles/dev-box/how-to-connect-dev-box-virtual-switch.md) | 固定提交 `f866371628be66e7d922bfe58ee00941d91aada0`，2026-10-02 获取；CC BY 4.0 | 原图 tcpip-config.png，仅借字段，Hyper-V、地址、网关及 DNS 与本例不同 |
| [Blue Robotics 归档 Companion 网络页面](https://github.com/bluerobotics/ardusub-gitbook/blob/d44d266b4130c1dc5d512be7f50cd5282f8935bc/reference/companion/network.md) | 固定提交 `d44d266b4130c1dc5d512be7f50cd5282f8935bc`，2026-10-02 获取 | 原图 Network.png 为 0.0.15 时代，辨认管理页；不代替 0.0.31 实机状态 |
| [QGroundControl v5.1.4 固定版文档和图片](https://github.com/mavlink/qgroundcontrol/tree/4568b585648e8c6065cca6c650b52731c1d3baa3/docs) | 固定提交 `4568b585648e8c6065cca6c650b52731c1d3baa3`，2026-10-02 获取；图片 CC BY 4.0 | 核对 UI、Comm Links、Video、Telemetry、Inspector；视频原图为早期局部界面，Inspector 为其他车辆 |

## 下一篇

下一篇：[连接与视频故障分层排查](./05_连接与视频故障分层排查.md)。它将从本篇记录下来的失败层出发，分别处理全断、无 MAVLink、有遥测无视频和画面卡顿，不重复执行已经通过验证的步骤。
