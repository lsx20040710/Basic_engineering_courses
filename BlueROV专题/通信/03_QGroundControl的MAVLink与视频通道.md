# QGroundControl、MAVLink 与视频流：同一根系留线上的两套数据通道

> 状态：草稿
> 顺序编号：03
> 上一篇：[水面电脑的静态 IP 配置](./02_水面电脑的静态IP配置.md)
> 下一篇：[从接线到 QGC 画面的验证流程](./04_从接线到QGC画面的验证流程.md)
> 更新时间：2026-09-24
> 适用范围：BlueROV2 R3 及更早版本的 Pixhawk/ArduSub + Raspberry Pi Companion 链路；艇载端按 Companion `0.0.31` 最终仓库默认值解释，地面站可见入口按 QGroundControl 5.1.4 Stable 核对。

## 学习目标

读完本篇后，应能说明 QGroundControl、MAVLink、MAVProxy、GStreamer 和 ArduSub 分别负责什么；能分别追踪控制/遥测的 UDP `14550` 路径和视频的 UDP `5600` 路径；能理解“推流”、广播、单播、监听和心跳，并根据“有车辆无画面”或“有画面无车辆”缩小故障范围。

## 前置知识

先读 [水面电脑的静态 IP 配置](./02_水面电脑的静态IP配置.md)。阅读本篇前应知道水面电脑 ROV 网卡和 Companion 的旧式地址配置，并能区分远端发送目标与本机监听地址。

## 本篇怎样承接上一篇

上一篇只证明 `.1` 与 `.2` 满足旧式默认网络条件。即使 `ping 192.168.2.2` 成功，QGC 仍可能没有车辆或没有视频，因为 `ping`、MAVLink 和视频使用不同协议、端口与应用进程。

本篇把共享的系留链路拆成两套应用通道：MAVLink 负责飞控消息，H.264/RTP 视频负责连续画面。下一篇再把接线、网络、QGC、遥测和视频按真实开机顺序串成一次完整操作。

![QGroundControl 中 MAVLink 与视频的独立数据路径](./images/03.3_qgc_mavlink_video_paths.svg)

| 通道 | 旧 Companion 默认网络端点 | 主要方向 | QGC 中的结果 | 是否由协议强制 |
| --- | --- | --- | --- | --- |
| MAVLink 控制与遥测 | 艇载端默认先向 `192.168.2.255:14550/UDP` 广播发现，再锁定首个回应客户端；QGC 默认监听 UDP `14550` | 双向；遥测主要从艇载端发往水面端，控制主要从水面端发往艇载端 | 车辆连接、姿态/深度/状态更新、命令与摇杆控制 | 否，`14550` 是这套实现的默认约定 |
| H.264/RTP 视频 | 艇载端单播到 `192.168.2.1:5600/UDP`；QGC 可监听 `0.0.0.0:5600` | 艇载端 → 水面端 | 视频区域出现实时画面 | 否，`5600` 是这套实现的默认约定 |

## 为什么 QGC 不能只靠 IP 地址识别所有数据

ROV 网卡收到本机能够接收的单播或广播包后，Windows 还要根据传输协议和端口把它交给正确的程序。传统 Companion 的 MAVLink 默认发往 `.255` 广播地址，视频默认发往 `.1` 单播地址；MAVLink 消息需要交给地面站通信模块，视频包需要交给视频接收与解码模块，两者的数据结构完全不同。

QGroundControl = 运行在水面电脑上的地面控制站应用。它把飞控消息显示为仪表、地图和状态，也可以把操作者命令编码成 MAVLink；同时，它还可以独立接收并显示配置匹配的视频流。

“都显示在 QGC 窗口里”只是最终界面相同，不代表网络中只有一条数据流。QGC 的车辆连接状态与视频区域应当分开观察。

## MAVLink 为什么存在，以及它怎样经过 Companion

若每种飞控状态、传感器数据和控制动作都设计一套独立格式，地面站与飞控很难稳定互操作。MAVLink 用统一消息结构描述心跳、姿态、深度、状态、参数、命令和手动控制等数据。

MAVLink = 飞控、地面站和艇载计算机之间交换结构化消息的应用层协议。它可以经过串口、UDP、TCP 等不同传输方式；“使用 MAVLink”不等于“协议永远固定使用 UDP `14550`”。

MAVProxy = 在本链路中把 Pixhawk 串行通道上的 MAVLink 与网络端点相互转发的程序。它不把消息变成视频，也不负责 H.264 解码。

旧 Companion 默认路径分为两段：

```text
Pixhawk/ArduSub
↕ USB 串行通道，承载 MAVLink
Raspberry Pi 上的 MAVProxy
↕ 以太网、UDP
QGroundControl，常用监听端口 14550
```

Companion 最终默认参数包含：

设备路径 = Linux 用来标识某个设备接口的名称，这里为 `/dev/autopilot`。波特率 = 串行通道每秒传送符号的速率配置，这里的旧默认值为 `115200`；这两项属于 Pixhawk 与 Companion 之间的内部链路，不是水面电脑的 IP 设置。

```text
--master=/dev/autopilot,115200
--out=udpbcast:192.168.2.255:14550
```

这表示艇载端从 Pixhawk 取得 MAVLink 后，默认先向 `192.168.2.0/24` 的广播地址 `.255` 和 UDP 端口 `14550` 输出。水面电脑使用官方默认 `.1/24` 时位于有效客户端范围内，QGC 可以在 `14550` 等待并回应发现流量。

这里的 `udpbcast` 不是永久向全部主机广播：MAVProxy 开始时广播，收到第一个有效客户端的回应后会锁定该客户端。它解决的是“艇载端尚未预先指定某一台地面站主机”这一问题，也解释了为什么同时打开多个地面站时，不能假定每一台都会持续收到同一输出。它不表示所有网络都应使用 `.255`，也不表示可以把 `.255` 配置给网卡。

## QGC 为什么通过心跳显示“车辆已连接”

仅打开 UDP 端口不能判断对面是谁，也不能证明飞控正在工作。MAVLink 系统因此周期性发送 `HEARTBEAT` 消息，向其他组件表明自己的存在、类型和状态。

HEARTBEAT = MAVLink 组件用于宣布自身存在与基本状态的消息。QGC 收到有效车辆心跳后，才有依据建立车辆对象并显示连接状态。

```text
Pixhawk/ArduSub 产生 HEARTBEAT
→ MAVProxy 转发
→ UDP 14550 到达 QGC
→ QGC 识别系统与组件
→ 界面出现车辆并继续解析其他遥测
```

这与 `ping` 的边界不同：

| 检查 | 使用的数据 | 成功能证明 | 仍不能证明 |
| --- | --- | --- | --- |
| `ping 192.168.2.2` | ICMP Echo | `.1` 与 `.2` 之间当前 IP 往返成立 | Pixhawk、MAVProxy、MAVLink `14550`、视频正常 |
| QGC 出现车辆 | MAVLink HEARTBEAT | 飞控心跳经过转发到达 QGC | 视频 `5600` 正常、摇杆已校准、推进器允许动作 |
| QGC 遥测持续更新 | 多种 MAVLink 消息 | 对应消息能连续到达并被解析 | 反向控制命令一定到达、视频正常 |

QGC 5.1.4 的 Application Settings → Telemetry 页面可显示 MAVLink 丢包相关的 Link Status；Analyze Tools → MAVLink Inspector 可查看当前收到的消息及频率。它们比反复 `ping` 更接近“QGC 是否真正收到 MAVLink”的问题。

## 摇杆动作为什么不是原始 USB 信号穿过系留线

摇杆通常直接插在水面电脑上。Pixhawk 看不到这根 USB 线，必须由 QGC 先读取轴值和按钮，再把需要发送的控制量写成飞控理解的消息。

`MANUAL_CONTROL` = MAVLink 中用于传送手动控制轴值和按钮状态的消息之一。典型过程是：

```text
操作者推动摇杆
→ Windows 把轴值交给 QGC
→ QGC 生成 MANUAL_CONTROL 等 MAVLink 消息
→ UDP/系留链路到 Companion
→ MAVProxy 转到 Pixhawk 串口
→ ArduSub 根据解锁、模式、失效保护和参数决定是否执行
```

因此，QGC 有遥测只直接证明上行的一部分消息能到达。摇杆不动作时，还要分别确认 QGC 是否读取了输入、控制消息能否下行、飞控是否允许执行；不能把所有无动作现象都归为网络断开。

## 视频为什么使用另一套发送管线

MAVLink 适合传递结构化控制与状态消息，却不承担旧 Companion 默认实时视频的连续大数据。摄像头画面需要压缩、分包、持续发送，再由 QGC 重组和解码。

GStreamer = 艇载端把视频处理步骤连接成一条管线的多媒体框架。它为旧 Companion 组织各个处理组件，本身不是一种网络协议；管线中的 H.264、RTP 和 UDP 才分别描述编码、封装和传输。

旧 Companion 默认视频管线的关键部分是：

```text
摄像头输出 H.264
→ h264parse
→ rtph264pay
→ udpsink host=192.168.2.1 port=5600
```

首次出现的几个名称分别解决不同问题：

| 名称 | 原来卡在哪里 | 它负责什么 | 本例中怎样体现 |
| --- | --- | --- | --- |
| H.264 | 原始连续像素数据量过大 | 压缩视频内容 | 摄像头或艇载处理产生 H.264 数据 |
| `h264parse` | 编码数据还需整理成下游可处理的格式 | 解析和规范 H.264 数据流 | 在发送前整理视频数据 |
| RTP | 一个视频帧可能跨多个网络包，播放还需序号和时间信息 | 把实时媒体数据进行适合传输的封装 | `rtph264pay` 把 H.264 负载封装为 RTP |
| UDP/IP | 数据需要经过网络到达指定主机与应用 | 提供目标 IP 与目标端口 | `udpsink` 发往 `.1:5600` |
| QGC 视频接收器 | 收到的包不能直接成为屏幕像素 | 监听、重组、解码与显示 | 选择 UDP H.264 并监听 `5600` |

## “推流”为什么不需要互联网

旧式视频没有等待 QGC 先下载完整文件，也没有要求访问云端服务器。艇载端只要视频服务运行，就会持续把刚产生的数据包主动发往配置好的 `.1:5600`。

推流 = 发送端在内容持续产生时，主动把编码媒体送到指定网络端点。此处的目标是同一系留局域网中的水面电脑，与上传互联网无关。

UDP 不建立 TCP 式可靠连接，也不保证每个数据报送达、按序或自动重传。它让后续新画面可以继续发送，但也意味着：发送进程“没有报错”不等于 QGC 已经收到；丢包可能造成花屏、停顿或等待后续关键帧。

## QGC 5.1.4 中应当观察哪些设置

旧 R3 教程的 QGC 截图来自更早界面，不能按图标位置逐字套用到 5.1.4。当前版本可先点击主界面的 Q 图标打开视图选择器，再进入 Application Settings；左侧设置页中与本篇直接相关的是 Comm Links、Telemetry 和 Video。

### MAVLink 接收侧

QGC 默认可以自动检测 UDP 链路，常用监听端口为 `14550`。首轮检查应先观察自动连接是否启用、是否已经存在重复手动链路以及界面是否收到消息，不必在没有证据时创建多条相同端口的连接。

| 检查字段 | 旧默认期望 | 异常例子 | 可能结果 |
| --- | --- | --- | --- |
| 传输 | UDP | 只配置串口或 TCP | 收不到 Companion 的 UDP 输出 |
| 本地监听端口 | `14550` | 改为其他端口且艇载端未同步 | 心跳到达电脑但没有对应接收端 |
| 自动连接 | UDP 自动连接启用 | 被关闭且没有手动 UDP 链路 | QGC 不自动发现车辆 |
| 消息证据 | Inspector 中有 HEARTBEAT 和其他消息 | 只有 `ping` 回复 | 尚未证明 MAVLink 到达 QGC |

### 视频接收侧

在 Application Settings → Video 中，旧 Companion 默认链路应对应 UDP H.264 视频源，监听地址通常为 `0.0.0.0:5600`。

`0.0.0.0:5600` 在接收端表示“在本机全部 IPv4 接口的 UDP `5600` 等待数据”。它不是艇载端的远程目标地址；艇载端仍应把流发往水面电脑真实可达的 `192.168.2.1:5600`。

| 检查字段 | 旧默认期望 | 异常例子 | 可能结果 |
| --- | --- | --- | --- |
| 视频源 | UDP H.264 | RTSP、WebRTC、TCP-MPEG2 等其他来源 | 接收器等待另一种协议或格式 |
| 本地监听 | `0.0.0.0:5600` | `0.0.0.0:5601` | 艇载流与接收端口不匹配 |
| 艇载目标 | `192.168.2.1:5600` | 仍指向旧地址或错误主机 | 即使 `.2` 可 Ping，视频也到不了当前电脑 |
| 编码与封装 | H.264/RTP over UDP | 发送内容采用其他编码或封装 | 可能收到包但无法解码成画面 |

本文只解释传统 Companion 的固定 UDP 视频链路；其他艇载系统的发现和传输方式应按对应系统资料重新确认。

## 完整示例：开机后车辆和画面为什么分两次出现

已知输入：

```text
水面电脑 ROV 网卡：192.168.2.1/24
Companion：          192.168.2.2/24
MAVLink 默认输出：   192.168.2.255:14550/UDP
视频默认输出：       192.168.2.1:5600/UDP
QGC：                5.1.4，UDP 自动连接与 UDP H.264 接收按默认值配置
```

关键过程：

1. Pixhawk 启动 ArduSub并产生 HEARTBEAT 与遥测；
2. MAVProxy 从 USB 串口取得 MAVLink，先向 `.255:14550` 广播发现，收到 QGC 的首个回应后锁定该客户端；
3. QGC 的 UDP 接收端得到心跳，创建车辆对象并更新仪表；
4. 操作者推动已配置的摇杆时，QGC 将控制量写成 MAVLink 消息，经相反方向送回 ArduSub；
5. 摄像头持续输出画面，GStreamer 整理 H.264、封装 RTP并单播到 `.1:5600`；
6. QGC 的视频接收器在 `0.0.0.0:5600` 收包、重组、解码和显示。

期望输出包含两个彼此独立的可见结果：QGC 出现车辆遥测，视频区域出现连续画面。

若第 3 步成功、第 6 步失败，应保留已经正常的 IP 与 MAVLink 配置，检查摄像头、GStreamer、视频目标、UDP `5600`、防火墙与解码。若第 6 步成功、第 3 步失败，则优先检查 Pixhawk USB、MAVProxy、UDP `14550` 与 QGC 的 MAVLink 接收。

## 现象怎样对应到数据路径

| 现象 | 已经成立的部分 | 尚未成立或仍需检查 | 不应首先改什么 |
| --- | --- | --- | --- |
| `ping .2` 成功，QGC 无车辆、无画面 | IP/ICMP 往返 | Pixhawk/MAVProxy/`14550` 与摄像头/GStreamer/`5600` 两条应用路径 | 已核对正确的 `.1/24` |
| QGC 有车辆和遥测，视频黑屏 | MAVLink 心跳与部分遥测路径 | 摄像头、视频服务、单播目标 `.1`、UDP `5600`、QGC 视频配置和解码 | 飞控固件与 MAVLink 端口 |
| QGC 有视频，无车辆 | 视频发送、接收和解码路径 | Pixhawk USB、ArduSub、MAVProxy、UDP `14550`、QGC 自动连接 | 摄像头和视频端口 |
| 车辆曾连接，随后遥测冻结 | 曾收到有效 MAVLink | 当前链路质量、MAVProxy、Pixhawk连接、QGC 丢包与心跳连续性 | 无证据地重设视频源 |
| 有 UDP `5600` 数据但无画面 | 包已到达相应接口或监听端 | RTP/H.264 匹配、解码器、硬件加速、渲染 | 物理系留线作为唯一原因 |
| 遥测与视频正常，摇杆不动作 | 两条上行路径基本工作 | QGC 是否读取摇杆、下行 MAVLink、校准、解锁、模式和失效保护 | 摄像头与视频配置 |

## 证据与版本边界

- Companion `0.0.31` 是旧软件的最终稳定版本，现已停止维护；仓库默认文件能证明出厂/默认设计，不能证明某台设备没有被修改。
- Blue Robotics 的旧 R3 设置页仍可用于确认拓扑和默认地址，但其 QGC 截图与菜单属于旧版界面。
- 本篇 QGC 可见入口按 5.1.4 Stable 文档核对；通用 UDP 自动连接和 UDP H.264 接收仍存在，但 Blue Robotics 归档资料曾把 `v4.2.3` 列为其最后推荐版本。本文不据此宣称 Companion `0.0.31` 与 QGC 5.1.4 的全部 ArduSub 专用配置功能已经在当前实艇验证。
- `14550`、`5600`、`.1`、`.2` 和 `.255` 是本文旧 Companion 默认链路的实现值，不是 MAVLink、UDP、H.264 或 RTP 协议强制值。
- QGC 显示车辆证明收到了可识别的 MAVLink 心跳；它不证明反向控制、视频、摇杆校准或推进器安全条件全部正常。
- 看到视频证明视频包能够到达并被解码；它不证明 Pixhawk、MAVProxy 或 ArduSub 正常。

## 常见误区

误区：MAVLink 就是 UDP `14550`。

判断：MAVLink 是应用层消息协议，可以经过串口、UDP 或 TCP；`14550` 是本文旧式地面站链路的默认端口。

误区：视频通过 MAVLink 随遥测一起到达 QGC。

判断：旧 Companion 默认视频经过独立的 GStreamer、RTP、UDP `5600` 管线。

误区：QGC 显示 Connected 就证明摄像头和摇杆都正常。

判断：车辆连接主要由 MAVLink 心跳建立；视频接收和手动控制还各有独立条件。

误区：艇载端应把视频发送到 `0.0.0.0:5600`。

判断：`0.0.0.0` 是水面接收程序的本地监听写法；旧默认发送目标是水面电脑的实际地址 `.1:5600`。

误区：把 QGC 视频源切换成 RTSP 或 WebRTC 可以修复旧 Companion 默认流。

判断：旧默认是 H.264/RTP over UDP；接收协议必须与发送端当前实现一致。

误区：UDP 发送端没有报错，就证明 QGC 已收到每个包。

判断：UDP 不进行 TCP 式握手，也不保证交付、顺序或自动重传；必须在接收端或抓包证据中确认。

误区：`192.168.2.255` 是 Companion 的第二个地址。

判断：在 `/24` 中它是广播地址；Companion 主机地址仍是 `.2`。

## 达标检查

- 能用一句话分别定义 QGC、MAVLink、MAVProxy、GStreamer 和 ArduSub；
- 能从 Pixhawk 到 QGC 追踪 HEARTBEAT，并解释它与 `ping` 的差别；
- 能从 QGC 摇杆到 ArduSub 追踪一条手动控制消息；
- 能从摄像头到 QGC 追踪 H.264、RTP、UDP 与解码过程；
- 能解释 `.255:14550` 的广播与 `.1:5600` 的单播差别；
- 能解释 QGC 的 `0.0.0.0:5600` 为什么是监听地址而不是远端目标；
- 能把“有遥测无视频”和“有视频无遥测”定位到两条不同应用路径；
- 能明确说明默认端口属于旧 Companion 配置，不属于协议强制要求。

## 扩展资料

| 资料 | 获取位置 | 版本/查询日期 | 用途 |
| --- | --- | --- | --- |
| QGroundControl v5.1.4 Release | https://github.com/mavlink/qgroundcontrol/releases/tag/v5.1.4 | v5.1.4，2026-08-30 发布 | 标明本篇采用的当前 QGC Stable 界面版本边界 |
| QGroundControl：User Interface | https://docs.qgroundcontrol.com/Stable_V5.1/en/qgc-user-guide/getting_started/ui_overview.html | Stable 5.1，查询于 2026-09-11 | 核对 Q 图标、视图选择器与 Application Settings 入口 |
| QGroundControl：Comm Links | https://docs.qgroundcontrol.com/Stable_V5.1/en/qgc-user-guide/settings_view/comm_links.html | Stable 5.1，查询于 2026-09-11 | 核对 UDP 自动连接、监听端口和手动链路字段 |
| QGroundControl：Telemetry | https://docs.qgroundcontrol.com/Stable_V5.1/en/qgc-user-guide/settings_view/telemetry.html | Stable 5.1，查询于 2026-09-11 | 核对 MAVLink 心跳与 Link Status 等可见状态 |
| QGroundControl：Video | https://docs.qgroundcontrol.com/Stable_V5.1/en/qgc-user-guide/settings_view/video.html | Stable 5.1，查询于 2026-09-11 | 核对 UDP H.264 视频源与默认 `0.0.0.0:5600` |
| QGroundControl：MAVLink Inspector | https://docs.qgroundcontrol.com/Stable_V5.1/en/qgc-user-guide/analyze_view/mavlink_inspector.html | Stable 5.1，查询于 2026-09-11 | 核对实时消息、组件与更新频率的观察入口 |
| Blue Robotics：Companion 默认 MAVProxy 参数 | https://github.com/bluerobotics/companion/blob/master/params/mavproxy.param.default | Companion 最终仓库状态，查询于 2026-09-11 | 核对 `/dev/autopilot,115200`、MAVLink 2 与 `udpbcast:192.168.2.255:14550` |
| MAVProxy：Startup Options | https://ardupilot.org/mavproxy/docs/getting_started/starting.html | 查询于 2026-09-11 | 核对 `udpbcast` 先广播、再锁定首个回应客户端的行为 |
| Blue Robotics：Companion 默认 GStreamer 参数 | https://github.com/bluerobotics/companion/blob/master/params/gstreamer2.param.default | Companion 最终仓库状态，查询于 2026-09-11 | 核对 `h264parse`、`rtph264pay` 和 `.1:5600` 单播目标 |
| MAVLink：Protocol Overview | https://mavlink.io/en/about/overview.html | 查询于 2026-09-11 | 核对 MAVLink 的消息协议定位与传输边界 |
| MAVLink：Heartbeat Protocol | https://mavlink.io/en/services/heartbeat.html | 查询于 2026-09-11 | 核对组件心跳与连接发现的用途 |
| MAVLink：Manual Control Protocol | https://mavlink.io/en/services/manual_control.html | 查询于 2026-09-11 | 核对 QGC 与 ArduSub 使用 `MANUAL_CONTROL` 传送手动输入的路径 |
| GStreamer：RTP H.264 Payloader | https://gstreamer.freedesktop.org/documentation/rtp/rtph264pay.html | 查询于 2026-09-11 | 核对 H.264 数据的 RTP 负载封装职责 |
| GStreamer：UDP Sink | https://gstreamer.freedesktop.org/documentation/udp/udpsink.html | 查询于 2026-09-11 | 核对按 host 和 port 主动发送 UDP 数据的职责 |
| IETF RFC 768：User Datagram Protocol | https://www.rfc-editor.org/info/rfc768/ | 1980-08 | 核对 UDP 不保证交付和重复保护的协议边界 |
| Blue Robotics 归档：Installing QGroundControl | https://github.com/bluerobotics/ardusub-gitbook/blob/master/quick-start/installing-qgc.md | 旧指南，查询于 2026-09-11 | 记录 Blue Robotics 最后推荐 QGC v4.2.3 的历史兼容性边界 |

## 下一篇

下一篇学习 [从接线到 QGC 画面的验证流程](./04_从接线到QGC画面的验证流程.md)，把本篇分开的 MAVLink 与视频通道重新放回“接线 → 地址 → QGC → 车辆 → 画面”的实际启动顺序，并为每一步写出预期结果。
