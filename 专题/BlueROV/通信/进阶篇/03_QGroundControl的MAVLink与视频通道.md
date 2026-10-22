# QGroundControl、MAVLink 与视频流：同一根系留线上的两套数据通道

> 状态：草稿
> 篇章级别：进阶篇
> 基础复习：[拓扑与地址配置](../入门篇/02_水面电脑的静态IP配置.md)
> 顺序编号：03
> 上一篇：[水面电脑的静态 IP 配置](../入门篇/02_水面电脑的静态IP配置.md)
> 下一篇：[从接线到 QGC 画面的验证流程](./04_从接线到QGC画面的验证流程.md)
> 更新时间：2026-10-02
> 适用范围：BlueROV2 R3 及更早版本的 Pixhawk/ArduSub + Raspberry Pi Companion 链路；艇载端按 Companion `0.0.31` 最终仓库默认值解释，地面站可见入口按 QGroundControl 5.1.4 Stable 核对。

## 一个窗口里的车辆和画面，分别来自哪条流

上一课已经对齐水面 `.1/24` 与艇载 `.2/24`。现在 QGC 可能先出现车辆，稍后才有画面，也可能只有其中一个。本篇沿同一根线上的两类内容分别追踪：MAVLink 的心跳与遥测、H.264/RTP 的连续视频，然后解释它们为什么要独立验证。

## 前置知识

先读 [水面电脑的静态 IP 配置](../入门篇/02_水面电脑的静态IP配置.md)。阅读本篇前应知道水面电脑 ROV 网卡和 Companion 的旧式地址配置，并能区分远端发送目标与本机监听地址。

## 先把端口放在各自处理路径上

图中两条路径共享以太网，但产生和解释内容的程序不同。看它们在 Pi 与 QGC 处如何分开，不把“同一窗口”当成“同一种消息”。

![QGroundControl 中 MAVLink 与视频的独立数据路径](../images/03.3_qgc_mavlink_video_paths_生成示意.png)

AI 生成教学示意，非实拍。

旧默认 MAVProxy 先发 `.255:14550/UDP` 做广播发现，再锁定首个回应客户端；视频则直接单播 `.1:5600/UDP`。这些值来自旧实现配置，不由 MAVLink、UDP 或 H.264 强制。

## 端口分流以后，内容还要按不同规则解释

Windows 收到能本地交付的单播或广播包，再按 UDP 端口找到接收入口，并执行相应策略。MAVLink 是结构化飞控消息，视频包是压缩媒体，解析规则不同；QGC 用不同模块处理它们。

QGroundControl 是水面应用，能显示飞控状态、生成操作者命令，也能独立接收配置匹配的视频。它不是网卡驱动，也不是运行在 Pixhawk 上的 ArduSub。Pi 上的 MAVProxy 则转发飞控消息，不负责把它变成视频。

## 飞控消息先走串行通道，再转成网络输出

MAVLink 用约定消息描述心跳、姿态、深度、状态、参数和命令，使飞控与地面站能够理解同一内容。它是应用层协议，可以走串口、UDP 或 TCP，不等于某个固定端口。

旧 Companion 的参数把两段连接串起来：

```text
--master=/dev/autopilot,115200
--out=udpbcast:192.168.2.255:14550
```

第一行从名为 `/dev/autopilot` 的设备接口取得飞控串行数据，`115200` 是其速率配置，不是 Windows 的网卡参数；第二行经 UDP 输出到 `/24` 子网广播地址。

`udpbcast` 先广播，收到第一个有效客户端回应后锁定该客户端。这方便未预先指定地面站地址的发现，也意味着多个地面站不能都假定会持续得到同一输出。`.255` 是广播，不是 Pi 的另一个主机地址。

## 心跳比 Ping 更靠近车辆，但仍不是全部验证

MAVLink 组件周期发 `HEARTBEAT` 宣布存在与基本状态。有效车辆心跳从 ArduSub 经 USB、MAVProxy 与 UDP 到 QGC 后，QGC 才有依据识别车辆。打开接收端口只是准备，不能自己产生这份车辆证据。

持续姿态、状态等消息进一步说明对应遥测在更新。Ping 只取得 Pi 的 ICMP 往返，不证明飞控连接；有车辆与遥测又只证明消息路径的一部分，不证明反向控制或视频。

在 QGC 5.1.4 的 `Application Settings → Telemetry` 可看链路状态，在 `Analyze Tools → MAVLink Inspector` 可看消息及更新频率。后文验证课会沿图形入口查这些对象。

官方 Inspector 原图可以帮你找消息名、频率和右侧 Count，不需要为了看变化而解锁车辆。

![QGC 消息检查器的消息与频率区域](../images/官方_QGC_消息检查器.jpg)

左侧列表包含 HEARTBEAT，右侧当前选中的是 ATTITUDE，Count 是这项消息的计数。图来自其他车辆，频率和姿态都不是 BlueROV 标准或本课实测；实际观察应在两个时刻确认本车辆消息持续更新，静态截图本身不证明持续性。

## 操作输入要由 QGC 转成飞控消息

摇杆接在水面电脑，QGC 读取轴和按钮，再组织成 `MANUAL_CONTROL` 等 MAVLink 消息。消息沿反向网络路径到 MAVProxy，再经串行接口到 ArduSub。

飞控是否执行还取决于校准、使能、模式、解锁、失效保护和功能映射。有上行遥测不保证下行命令；看到画面也不证明任何控制条件。本课不需要解锁或转动推进器。

## 像素需要压缩与媒体封装，不放进心跳

旧默认摄像头链路产生 H.264，GStreamer 将处理组件连成管线：

```text
摄像头的 H.264 → h264parse → rtph264pay
→ udpsink host=192.168.2.1 port=5600
→ QGC 重组、解码和显示
```

H.264 是压缩格式；`h264parse` 整理编码流；`rtph264pay` 用 RTP 给媒体数据封装序号与时间等信息；`udpsink` 按 host 与 port 发送。GStreamer 是执行这些步骤的框架，不是网络协议。

接收端必须匹配 H.264/RTP over UDP，不能只让端口号相同。视频源切到 RTSP 或其他协议时，需要按相应协议提供内容；接收旧默认流时，应选择与之匹配的视频源。

## 发送持续进行，接收成功另找证据

推流是内容一边产生、发送方一边主动送往指定端点，目标就是同一系留网中的 `.1`。不需要上传云端，也不等待完整文件结束。

UDP 不进行 TCP 式握手，不保证交付与顺序。发送端没有报错不能证明 QGC 收到，丢失参考数据还可能影响后续帧。接收侧的格式匹配与连续新画面才是视频成功依据。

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

看官方视频源下拉图，重点是被高亮的 UDP h.264 Video Stream，与 RTSP 等选项分别列出。

![QGC 官方文档中的视频源选项](../images/官方_QGC_视频源.jpg)

这张早期截图仍保留在 v5.1.4 官方仓库，用来辨认源类型。它显示 UDP Port 时代的局部界面，不是 5.1.4 完整 Video 页，也未展示 UDP URL；当前页面按本课版本源文核对 `0.0.0.0:5600`，不要照旧截图寻找不存在的同名字段。

本文只解释传统 Companion 的固定 UDP 视频链路；其他艇载系统的发现和传输方式应按对应系统资料重新确认。

## 两个可见结果，留下两份验证记录

飞控启动、MAVProxy 接到消息后，心跳可能先让 QGC 出现车辆；摄像头与视频接收器完成另一组初始化后，画面才出现。两者先后没有固定保证，测试应分别记录心跳连续性、其他遥测更新与视频变化。

有遥测无画面时，优先看摄像头、视频服务、目标 `.1:5600`、接收格式和解码；有画面无车辆时，转到 Pixhawk USB、MAVProxy 与 `14550`。不要把一条成功结果复制成另一条成功。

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
- 本篇 QGC 可见入口按 5.1.4 Stable 文档核对；通用 UDP 自动连接和 UDP H.264 接收仍存在，但 Blue Robotics 归档资料曾把 `v4.2.3` 列为其最后推荐版本。Companion `0.0.31` 与 QGC 5.1.4 的实艇兼容性及 ArduSub 专用配置功能，仍需在对应设备上逐项验证。
- `14550`、`5600`、`.1`、`.2` 和 `.255` 是本文旧 Companion 默认链路的实现值，不是 MAVLink、UDP、H.264 或 RTP 协议强制值。
- QGC 显示车辆证明收到了可识别的 MAVLink 心跳；它不证明反向控制、视频、摇杆校准或推进器安全条件全部正常。
- 看到视频证明视频包能够到达并被解码；它不证明 Pixhawk、MAVProxy 或 ArduSub 正常。

## 小练习：广播发现以后，谁继续收到

1. 旧 MAVProxy 开始向 `.255:14550` 广播，两台地面站中 A 先回应。能否推断 B 仍持续收到这一路输出？
2. 电脑用了 `.3/24`，视频仍单播 `.1:5600`，但 QGC 出现车辆。这两项是否矛盾？
3. 有持续 `HEARTBEAT` 和画面，是否可以认定摇杆、下行命令和飞控允许执行全部正常？

### 参考结果与解释

1. 不能。`udpbcast` 按首个有效回应锁定客户端，最初广播不等于永久广播。
2. 不矛盾。MAVLink 发现与视频单播目标不同，视频不会随发现自动换到 `.3`。
3. 不可以。两个上行结果不能代替 QGC 输入、下行传递和飞控状态检查，本课仍保持未解锁。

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
| [QGroundControl v5.1.4 固定版文档和图片](https://github.com/mavlink/qgroundcontrol/tree/4568b585648e8c6065cca6c650b52731c1d3baa3/docs) | 固定提交 `4568b585648e8c6065cca6c650b52731c1d3baa3`，2026-10-02 获取；图片 CC BY 4.0 | 核对 UI、Comm Links、Video、Telemetry、Inspector；视频原图为早期局部界面，Inspector 为其他车辆 |

## 下一篇

下一篇学习 [从接线到 QGC 画面的验证流程](./04_从接线到QGC画面的验证流程.md)，把本篇分开的 MAVLink 与视频通道重新放回“接线 → 地址 → QGC → 车辆 → 画面”的实际启动顺序，并为每一步写出预期结果。
