CCIE RS 方向 · SD-WAN 专题

# SD-WAN 完整学习笔记

本笔记由 **27 页**课堂手写笔记逐页整理而来（其中 13 页有内容，14 页为空白页），并在其基础上系统补全：把课堂上只画了图、只写了结论的地方，补成可以独立自学的完整知识链。目标是**不看网课，只读这份笔记就能掌握 SD-WAN 的体系、原理、配置与设计**。

-   **来源：** 课堂笔记 27 页（13 页有内容）
-   **课程：** SD-WAN 体系、原理与配置
-   **难度：** CCNP → CCIE
-   **章节：** 13 章 + 3 附录
-   **自测题：** 106 道（含解析）
-   **表格与图示：** 76 张表 · 42 段配置 · 14 张图

## 00 阅读指南、实验拓扑与地址规划

> **本章目标**
>
> 弄清这份笔记的来源、边界与标记约定；把贯穿全书的实验拓扑与地址规划一次性记牢；知道四张手绘图分别在讲什么；拿到一张全课程知识地图。

### 0.1 原始材料长什么样 （课堂笔记 P1–P27）

原始材料是一份 27 页的课堂笔记（WOLF-LAB 网络技术实验室，金弋然，2026 年 5 月 7 日 19:17 记录），标题就是《SD-WAN》。逐页看图后的结论是：

-   **有内容的页共 13 页**：P1–P7、P9–P14。
-   **空白页共 14 页**：P8、P15–P27。逐页确认过，这些页只有水印与页脚页码，没有任何正文、手写批注或拓扑，所以本笔记不从中编造内容。

有内容的页面由三种元素组成，三者都是教学信息，不能只看黑字：

-   **黑色课件文字**：定义、命令、表格，是骨架。
-   **彩色手写批注**：红字多为命令注释，绿字多为重点与易错点，蓝字多为地址与属性名，橙/紫字多为路由实例与分类。这部分往往才是考点。
-   **手绘图与官方拓扑图**：四张手绘图（P2 的 TLOC Extension 原理图、P3 的双链路 Trunk 图、P4 的分层堆叠图、P9 的控制面/数据面图）分别对应四个核心概念；官方拓扑图给出全部接口与 IP，是所有配置示例的唯一依据。

本笔记做三件事：**① 复原**——把散落在 13 页里的知识点按"体系 → 原理 → 配置 → 设计"的顺序重排；**② 补全**——把课堂只写结论的地方补成能自学的推理链（控制连接建立过程、OMP 选路完整顺序、报文封装逐层含义、模板与策略的落地命令、验证命令与期望输出）；**③ 纠错与回答留白**——对课堂示例中的不严谨之处给出正确说法，并把讲师留下的 7 个问号逐条回答。

> **标记约定**
>
> 小节标题带 （课堂笔记 P7） 的，内容直接来自原始笔记；带 （补全） 的，是整理者依据 Cisco 官方文档补充的内容；没有标记的地方是两者融合后的重写。`note err` 表示课堂示例有误或不严谨，`note warn` 表示最容易踩坑的地方，`note key` 表示必须记住的机理，`note lab` 表示实验注意事项。凡是命令语法、默认值、端口号拿不准的地方，一律标注"以设备实际输出为准"，不凭印象写。

### 0.2 怎么用这份笔记

1.  **先读第 0～2 章（基础篇）**：搞清四类设备各管什么、三张面怎么分工、VPN 0 / 512 / 10 / 20 为什么要这样分。这三章是地基。
2.  **再读第 3～8 章（原理篇）**：证书怎么让设备入网、TLOC 与 TLOC Extension 到底在延伸什么、OMP 通告哪三类路由、选路怎么比、数据面报文长什么样。原理不牢，配置只能死记。
3.  **然后读第 9～12 章（配置与设计篇）**：模板与参数、中心策略与本地策略、路由汇总与默认路由、园区接入与认证。每条命令都要能对应回原理。
4.  **每章末尾做自测题**：先自己作答再展开。能独立说清"为什么"才算学会。
5.  **附录当字典用**：附录 A 是命令与验证速查，附录 B 是课堂勘误与待解问题，附录 C 是默认值、端口、报文与术语速查。

### 0.3 覆盖范围与边界

**表 0-1　本笔记覆盖与未覆盖的内容**

| 维度 | 本笔记覆盖 | 不覆盖 |
| --- | --- | --- |
| 体系 | vManage / vBond / vSmart / vEdge 四类设备的职责；管理面、控制面、数据面三张面的分工与端口 | 控制器集群部署、vManage 集群扩容、控制器高可用与灾备 |
| 安全 | PKI 证书链、证书字段含义、证书安装命令、SSL 握手的客户端/服务端角色 | 白名单（Whitelist）部署、硬件安全模块、零接触部署 ZTP 的完整流程 |
| 路由 | TLOC、TLOC Extension、OMP 三类路由与属性、OMP 选路顺序、AD 表、报文封装 | 多区域 OMP 设计、服务链 Service Chain 的完整编排、BGP 服务路由的细节 |
| 配置 | Device / Feature / CLI 模板体系、参数三态、JSON 键值对、vEdge Feature Template 结构 | vManage 界面的逐项截图操作、变量文件的 CSV 格式细节 |
| 策略 | 中心策略三步、本地策略三步、Hub-Spoke 改 OMP 下一跳 | 应用感知路由 AAR、SLA 类、数据策略 ACL 的完整编写、流量工程全场景 |
| 园区 | POE/AP/WLC/ISE 的位置、802.1X 端口限制、集中转发与本地转发、Web 认证 LWA/CWA | WLC 与 ISE 的完整配置、无线射频规划 |

### 0.4 贯穿全书的实验拓扑 （课堂笔记 P1、P2、P5、P10、P11、P12）

同一张拓扑在笔记里出现了 6 次，所有地址、接口与配置示例都基于它。先看整体结构：

**图 0-1　SD-WAN 实验拓扑总览**

```mermaid
flowchart TB
  subgraph S100["Site-100 控制器站点"]
    VM["vManage<br/>eth1 202.100.1.101"]
    VB["vBond<br/>ge0/0 202.100.1.102"]
    VS["vSmart<br/>eth1 202.100.1.103"]
  end
  subgraph S1["Site-1 VPN 10"]
    R1["R1<br/>Lo0 10.1.255.1"]
    E11["vEdge11<br/>System IP 10.1.255.111"]
    E12["vEdge12<br/>System IP 10.1.255.112"]
  end
  subgraph S2["Site-2 VPN 10"]
    R2["R2<br/>Lo0 10.2.255.2"]
    E21["vEdge21<br/>System IP 10.2.255.121"]
    E22["vEdge22<br/>System IP 10.2.255.122"]
  end
  subgraph S3["Site-3 VPN 10"]
    R3["R3<br/>Lo0 10.3.255.3"]
    E31["vEdge31<br/>System IP 10.3.255.131"]
    E32["vEdge32<br/>System IP 10.3.255.132"]
  end
  R4["R4 MPLS<br/>Lo0 4.4.4.4"]
  R5["R5 Internet<br/>Lo0 8.8.8.8 DNS"]
  R1 --- E11
  R1 --- E12
  E11 ---|"10.1.12.0/30 与 10.1.21.0/30"| E12
  R2 --- E21
  R2 --- E22
  E21 ---|"10.2.12.0/30 与 10.2.21.0/30"| E22
  R3 --- E31
  R3 --- E32
  E31 ---|"10.3.12.0/30 与 10.3.21.0/30"| E32
  E11 ---|"101.4.11.0/30"| R4
  E21 ---|"101.4.21.0/30"| R4
  E31 ---|"101.4.31.0/30"| R4
  E12 ---|"202.5.12.0/30"| R5
  E22 ---|"202.5.22.0/30"| R5
  E32 ---|"202.5.32.0/30"| R5
  R5 ---|"G0/3 202.100.1.1"| S100
```

三个业务站点各有两台 vEdge：编号末位为 1 的接 MPLS（R4），末位为 2 的接 Internet（R5）。控制器站点 Site-100 挂在 Internet 一侧，由 R5 的 G0/3 接入 202.100.1.0/24。图中每对 vEdge 之间的两条 /30 就是 TLOC Extension 扩展链路。

> **读这张图先抓三件事**
>
> 第一，**每个站点两台 vEdge，各只接一条 WAN**——vEdge11 只有 MPLS，vEdge12 只有 Internet。之所以两台设备都能"用上"两条 WAN，靠的是站点内部的两条扩展链路（第 4 章）。第二，**控制器全部挂在 Internet 一侧**，所以带外管理网段 VPN 512 走的是另一条独立网段 172.18.6.0/24。第三，**Site-100 的三个控制器用 eth0 接带外管理、用 eth1 或 ge0/0 接业务控制网**，图中 eth0 侧的橙色圆点就是"带外管理"标记。

### 0.5 地址规划：五类网段要分清

**表 0-2　全网地址规划（逐页看图整理）**

| 网段 | 用途 | 具体地址 | 备注 |
| --- | --- | --- | --- |
| `10.X.255.X/32` | 设备标识 | R1 `10.1.255.1`、R2 `10.2.255.2`、R3 `10.3.255.3`；vEdge11 `10.1.255.111`、vEdge12 `10.1.255.112`、vEdge21 `10.2.255.121`、vEdge22 `10.2.255.122`、vEdge31 `10.3.255.131`、vEdge32 `10.3.255.132` | vEdge 的地址是 **System IP**，是 Overlay 里的设备身份，不需要在 Underlay 里可路由 |
| `10.X.X.0/24` | 站点业务网 | Site-1 `10.1.1.0/24`、Site-2 `10.2.2.0/24`、Site-3 `10.3.3.0/24` | 每站点 R 路由器接 `.1`，vEdge 侧 `.252`（奇数台）与 `.251`（偶数台） |
| `10.X.12.0/30` 与 `10.X.21.0/30` | TLOC Extension 扩展链路 | Site-1 `10.1.12.0/30`、`10.1.21.0/30`；Site-2 `10.2.12.0/30`、`10.2.21.0/30`；Site-3 `10.3.12.0/30`、`10.3.21.0/30` | 两台 vEdge 互联，每条链路 `.1` 给奇数台、`.2` 给偶数台；图中蓝色为 `.12`、绿色为 `.21` |
| `101.4.X.0/30` | MPLS 侧 WAN | `101.4.11.0/30`、`101.4.21.0/30`、`101.4.31.0/30` | vEdge 侧 `.2`，R4 侧 `.1`；绿色连线 |
| `202.5.X.0/30` | Internet 侧 WAN | `202.5.12.0/30`、`202.5.22.0/30`、`202.5.32.0/30` | vEdge 侧 `.2`，R5 侧 `.1`；黑色连线 |
| `202.100.1.0/24` | 控制器网段 | vManage `eth1 .101`、vBond `ge0/0 .102`、vSmart `eth1 .103`；R5 `G0/3 .1` | 控制器业务侧；带外侧为三台设备的 `eth0 .101/.102/.103` |
| `172.18.6.0/24` | 管理网段 VPN 512 | 各 vEdge 的 `eth0`：vEdge11 `.111`、vEdge12 `.112`、vEdge21 `.121`、vEdge22 `.122`、vEdge31 `.131`、vEdge32 `.132` | P2 底部写明"管理网段 VPN 512"，数值为 `172.18.6.0/24`；橙色连线 |

**表 0-3　每台 vEdge 的接口分工**

| 接口 | 归属 VPN | 接什么 | 为什么这样设计 |
| --- | --- | --- | --- |
| `eth0` | VPN 512 | 带外管理网 `172.18.6.0/24` | 管理流量与业务、与 Overlay 完全隔离，Overlay 故障时仍能登录设备 |
| `ge0/0` | VPN 0 | WAN 传输（vEdge1X 接 MPLS，vEdge2X 接 Internet） | VPN 0 是 Transport VPN，只有它的接口才能建隧道 |
| `ge0/1` | VPN 10 | 站点业务网 `10.X.X.0/24` | Service VPN，承载用户流量 |
| `ge0/2` | VPN 0 | 对端同站点 vEdge 的扩展链路 | TLOC Extension 接口必须在 VPN 0，否则无法延伸 TLOC |

> **易错点**
>
> 拓扑图里 vEdge 的扩展接口标的是 `ge0/2`，而 P2 的手绘图里写的是 `ge0/1.12` / `ge0/1.21`。两者不是矛盾，而是**手绘图用 `ge0/1` 泛指"两台设备之间的那条互联口"，官方拓扑图给出了真实接口号 `ge0/2`**。做实验时以拓扑图的 `ge0/2` 为准；子接口号 `.12` / `.21` 只是标签，取自对应网段的第三段数字。

### 0.6 四张手绘图分别回答什么问题

**表 0-4　手绘图索引与对应章节**

| 页码 | 手绘图内容 | 它真正在回答的问题 | 对应章节 |
| --- | --- | --- | --- |
| P2 | WAN 1 / WAN 2 两个云，中间写 TLOC Extension，两台设备各有 VPN 0、VPN 512、VPN 10、VPN 20，两条青色的 `ge0/1.12` 与 `ge0/1.21` 互联 | 一台只接了一条 WAN 的设备，怎么用上另一条 WAN | 第 4 章 |
| P3 | 两台交换机，上方 Access、下方 Trunk，R1 有 `G0/0.10` 与 `G0/0.20` 两个子接口，橙线与紫线分别代表 WAN 1 与 WAN 2 | 为什么必须用 Trunk 子接口而不是一条普通链路 | 第 4 章 |
| P4 | 自上而下的分层堆叠：两个圆 → 两组小矩形 → 红色矩形对 → 底部两个大黑框，底部还有两条交叉线 | 同一站点两台设备的冗余是按层做的，层与层之间不互通 | 第 2 章 |
| P9 | 三个色块代表三个站点，每个站点有若干黑色方块和一个标 S 的蓝色圆圈；橙线两两相连，蓝线连到 S，红粗线是一条被选中的路径 | 控制面为什么是星型、数据面为什么是全互联、路径由谁决定 | 第 1 章、第 8 章 |

### 0.7 全课程知识地图

**图 0-2　全课程知识地图**

```mermaid
flowchart LR
  A["基础篇<br/>四类设备与三张面<br/>VPN 0 512 10 20"] --> B["原理篇<br/>证书与入网<br/>TLOC 与 TLOC Extension"]
  B --> C["原理篇<br/>OMP 三类路由与属性<br/>OMP 选路与 AD"]
  C --> D["原理篇<br/>数据面封装与 BFD<br/>控制面星型与数据面全互联"]
  D --> E["配置篇<br/>模板与参数<br/>中心策略与本地策略"]
  E --> F["设计篇<br/>汇总与默认路由<br/>园区接入与认证"]
```

任何一条配置命令都能在这张图上找到它的上游原理和下游验证方法。学完一章，回头确认自己能把命令对应到原理。

本章小结

1.  原始笔记 27 页，其中 P1–P7、P9–P14 有内容，P8 与 P15–P27 为空白页。
2.  拓扑固定：三个业务站点各两台 vEdge（奇数台接 MPLS R4，偶数台接 Internet R5），控制器站点 Site-100 挂在 `202.100.1.0/24`，带外管理网为 `172.18.6.0/24`。
3.  五类网段各司其职：`10.X.255.X` 是设备标识，`10.X.X.0/24` 是业务网，`10.X.12.0/30` 与 `10.X.21.0/30` 是扩展链路，`101.4.X.0/30` 与 `202.5.X.0/30` 是两条 WAN，`202.100.1.0/24` 与 `172.18.6.0/24` 分别是控制器网与带外管理网。
4.  vEdge 四个接口的分工：`eth0` 管管理，`ge0/0` 管传输，`ge0/1` 管业务，`ge0/2` 管扩展链路。
5.  四张手绘图分别对应 TLOC Extension 原理、Trunk 子接口必要性、分层冗余、控制面与数据面拓扑。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：27 页笔记里为什么只有 13 页被整理成内容？其余页怎么处理？

P1–P7、P9–P14 有正文、手写批注或拓扑，共 13 页；P8 与 P15–P27 逐页看图确认只有水印和页脚，共 14 页。

**为什么：** 空白页不能靠猜补内容。本笔记的原则是：课堂没写的、图上看不出的，一律不编造；需要补充知识的地方明确标注"补全"并给出依据。如果你手里有另一份讲义覆盖了这些页，那部分内容才能补进来。

#### 问：为什么每台 vEdge 的 `ge0/2` 必须放在 VPN 0，而不是放在 VPN 10？

因为 `ge0/2` 是 TLOC Extension 扩展链路，它的作用是让本设备"借用"对端设备的 WAN 传输。TLOC 是传输层的概念，只有 VPN 0 里的接口才能建立隧道、才能延伸 TLOC。

**为什么：** VPN 10 是 Service VPN，接口上的流量会被加上 VPN 标签在 Overlay 里转发，不具备"直接连到某条物理 WAN"的能力。把扩展接口放进 VPN 10，TLOC Extension 根本无法工作。这是最常见的配置错误之一。

#### 问：System IP `10.1.255.111` 和业务网 `10.1.1.0/24` 都在 10 网段，会不会冲突？

不会。System IP 是 Overlay 里的设备身份标识，只在 SD-WAN 控制面里使用，不需要在 Underlay 网络里可路由；业务网 `10.1.1.0/24` 是真实可路由的用户网段。

**为什么：** 可以把 System IP 理解成"路由器的 Router-ID 的加强版"：它不参与数据转发选路，只用来唯一标识一台设备、作为 OMP 路由的 Originator 和 TLOC 的组成部分。把它规划成 `10.X.255.X` 是为了和业务网段在视觉上区分开，避免排错时看错。

#### 问：控制器站点 Site-100 为什么挂在 Internet 一侧而不是 MPLS 一侧？

拓扑里三个控制器通过 R5 的 `G0/3` 接入 `202.100.1.0/24`，也就是 Internet 云一侧。

**为什么：** 控制器必须能被所有 Edge 设备在 Underlay 上访问到，而 MPLS 云通常只连本运营商内的站点。把控制器放在 Internet 一侧，所有站点都能通过 Internet 访问控制器，实验里最省事。生产环境里通常会把控制器放在总部或数据中心，并保证有固定公网可达地址——原因在第 3 章讲控制连接方向时会说到。

#### 问：同一个站点为什么需要两台 vEdge，而不是一台设备接两条 WAN？

这是设备级冗余：两台 vEdge 各自接一条 WAN，其中一台整机故障时另一台仍能承载该站点业务。再配合 TLOC Extension，两台设备都能用上两条 WAN，于是形成 2 台设备 × 2 个颜色共 4 个 TLOC 的冗余度。

**为什么：** 如果只有一台设备接两条 WAN，设备本身是单点：设备挂了或重启，两条链路一起断。P4 的分层堆叠图画的就是这种"每层都有两台、层内互联"的冗余思路。代价是配置更复杂（要配扩展链路），收益是设备级与链路级双重冗余。

#### 问：带外管理网 `172.18.6.0/24` 走 VPN 512，它和 VPN 0、VPN 10 的根本区别是什么？

VPN 0 是 Transport VPN，负责建隧道与承载 Overlay；VPN 10 是 Service VPN，承载用户业务；VPN 512 是管理 VPN，只跑管理流量（登录、NETCONF、SNMP、日志等）。

**为什么：** 把管理流量单独放进 VPN 512 的意义是隔离：Overlay 隧道没起来时，你仍然能通过带外管理网登录设备排错；业务网被攻击或被灌满时，管理通道不受影响。这就是网络工程里"带外管理"的标准做法，和 AAA 课程里讲的带外/带内管理是同一个概念。

#### 问：P2 手绘图里 `ge0/1.12` 和拓扑图里的 `ge0/2` 不一致，以哪个为准？

以官方拓扑图的 `ge0/2` 为准。手绘图里的 `ge0/1` 是讲师随手写的"互联口"代称，重点在子接口号 `.12` 与 `.21` 上。

**为什么：** 两张图要表达的是同一件事：两台设备之间有两条扩展链路，子接口号取自对应网段的第三段（`10.1.12.0/30` 对应 `.12`，`10.1.21.0/30` 对应 `.21`）。实验里接口号必须按真实设备来，写错接口号是配不出来的。

## 01 体系总览：四类设备与三张面

> **本章目标**
>
> 说清 vManage / vBond / vSmart / vEdge 各自负责哪一张面、它们之间用什么端口建什么连接、一台 vEdge 开机后经历了哪几步才"入网"，并能读懂 P9 那张"控制面星型、数据面全互联"的手绘图。

### 1.1 传统 WAN 的三个痛点 （补全）

课堂笔记直接跳到了 SD-WAN 的组件与配置，没有讲"为什么要 SD-WAN"。补上这一段，后面所有设计才显得合理。传统企业 WAN 的三个结构性问题：

**表 1-1　传统 WAN 的痛点与 SD-WAN 的对应解法**

| 痛点 | 具体表现 | SD-WAN 的解法 |
| --- | --- | --- |
| 策略逐台配置 | 改一条选路策略要登录几十台路由器逐台敲，漏一台就出现流量黑洞 | 控制器集中定义策略，一次下发到全网；模板 + 变量让"改一处、影响全网" |
| 故障感知慢 | 链路断了要等路由协议收敛才知道；应用变慢（丢包、抖动）路由协议根本看不见 | 数据面隧道上跑 BFD，毫秒级感知；控制器可持续测量丢包/时延/抖动并据此选路 |
| 链路利用率低 | 专线贵但常年跑不满，Internet 便宜却不敢承载关键业务 | Overlay 让多条链路（专线 + Internet）同时可用，按策略与实时质量选路 |

> **一句话抓住本质**
>
> SD-WAN 的本质是**把"网络怎么连"与"业务怎么走"解耦**：Underlay（真实 IP 网络）只负责把数据包送到隧道端点，Overlay（IPsec 隧道 + OMP 路由）负责决定走哪条隧道、哪个 VPN。控制权从"每台设备各自为政"上移到"控制器集中决策"，这就是全部价值所在。

### 1.2 四类设备，各管一张面 （课堂笔记 P9、P10、P11）

P9 的手绘图里，每个站点区域中都有一个标着 **S** 的蓝色圆圈（vSmart）和若干黑色方块（vEdge）；P10/P11 的模板结构里出现了 vManage、vBond、vSmart 三个控制器。把它们整理成职责表：

**表 1-2　四类设备的职责与所属平面**

| 设备 | 所属平面 | 核心职责 | 在本实验拓扑里的位置 |
| --- | --- | --- | --- |
| **vManage**（Cisco SD-WAN Manager） | 管理面 | 图形界面、模板与变量的编排、配置下发（NETCONF）、监控与告警、策略定义与激活、软件升级 | Site-100，`eth1 202.100.1.101` |
| **vBond**（Cisco SD-WAN Validator） | 编排面 | 控制连接的"介绍人"：认证 Edge 设备、告诉它 vSmart/vManage 在哪、协助 NAT 穿越探测；本身不参与路由计算 | Site-100，`ge0/0 202.100.1.102` |
| **vSmart**（Cisco Catalyst SD-WAN Controller） | 控制面 | 运行 OMP，收集全网 TLOC 与路由，执行 OMP 选路，把最优路由与中心策略下发给 Edge | Site-100，`eth1 202.100.1.103` |
| **vEdge / cEdge**（WAN Edge） | 数据面 | 建立 IPsec 数据面隧道、跑 BFD、做业务转发、执行本地策略；cEdge 是跑 IOS XE 的硬件路由器，vEdge 是 Viptela 自己的软件/硬件 | 三个业务站点，共 6 台 |

> **记忆口诀**
>
> **vManage 管"配置"，vBond 管"介绍"，vSmart 管"路由"，vEdge 管"转发"**。四者里只有 vEdge 真正转发业务数据；vSmart 挂了，已建立的隧道不会立刻断（数据面独立），但新路由与新策略下不来；vBond 挂了，只影响新设备入网；vManage 挂了，只影响配置变更与监控。

### 1.3 三张面分别用什么连接、什么端口 （补全）

**表 1-3　控制连接、数据面隧道与管理通道**

| 连接 | 两端 | 协议与端口 | 承载什么 |
| --- | --- | --- | --- |
| 控制连接（编排） | vEdge ↔ vBond | DTLS（默认）或 TLS，UDP 基础端口 `12346` | 身份认证、控制器地址发现、NAT 探测 |
| 控制连接（路由） | vEdge ↔ vSmart | DTLS / TLS，UDP `12346` | OMP 会话：TLOC 路由、OMP 路由、Service 路由 |
| 控制连接（管理） | vEdge / vSmart / vBond ↔ vManage | DTLS / TLS，UDP `12346`；其内用 **NETCONF（SSH 会话内）** 传配置 | 配置下发、状态采集、监控 |
| 数据面隧道 | vEdge ↔ vEdge | IPsec（ESP），**同样使用基础端口 UDP `12346`**；穿越 NAT 时按 IPsec NAT-T 约定封装为 UDP 4500 | 业务流量；隧道内还跑 BFD 做存活与质量检测 |
| 管理界面 | 管理员 ↔ vManage | HTTPS `443` | Web UI；vManage 自身的 `tls-port` 默认 `23456`，以设备实际输出为准 |

> **端口跳跃**
>
> vEdge 建立控制连接时先用基础端口 `12346`；连不上会依次尝试 `12366`、`12386`、`12406`、`12426`，必要时再回到 `12346`。防火墙必须**把这 5 个端口全部放行**，只放行 12346 会导致"有时能连上有时连不上"的间歇性故障。若设备上配置了 port offset，这 5 个端口会整体加上偏移值。控制器与 vManage 一般不需要端口跳跃。排查时用 `show control local-properties` 看 **Private Port / Public Port** 两列实际取值。

> **为什么控制连接是"Edge 主动找控制器"**
>
> 控制连接永远由 Edge 发起，控制器只做监听。这带来两个工程结论：第一，**防火墙只需要在控制器一侧开入站端口**，分支站点不需要开任何入站端口；第二，**控制器必须部署在 Edge 可达的位置**（有固定地址、最好有公网可达地址），这正是本实验把 Site-100 挂在 Internet 一侧的原因。

### 1.4 一台 vEdge 开机后经历了什么 （补全）

把"设备入网"拆成可排错的步骤，是后面第 3 章讲证书、第 4 章讲 TLOC 的前提：

1.  **基础连通**：VPN 0 的 WAN 接口拿到地址，能路由到 vBond（地址可手工配置，也可用域名解析）。
2.  **找 vBond**：vEdge 用配置的 vBond 地址（或 DNS 名）向 `UDP 12346` 发起 DTLS 连接。
3.  **证书与组织名校验**：双方交换证书，校验证书链是否由同一根 CA 签发、**organization-name 是否一致**。这一关过不去，连接直接失败。
4.  **控制器发现**：vBond 告诉 vEdge "vSmart 和 vManage 分别是哪些地址"。
5.  **建控制连接**：vEdge 主动向 vSmart 建 DTLS（OMP 会话），向 vManage 建 DTLS（NETCONF）。默认情况下 vEdge 只连 **2 台 vSmart**（`max-control-connections` 默认值 2），可用 `controller-group-list` 指定优先连哪几组控制器。
6.  **配置下发**：vManage 通过 NETCONF 把模板渲染后的配置推给 vEdge。
7.  **OMP 收敛**：vEdge 把自己的 TLOC 与站点路由通告给 vSmart，同时从 vSmart 收到全网路由。
8.  **数据面建隧道**：拿到对端 TLOC 的公网地址后，vEdge 之间直接建立 IPsec 隧道，并在隧道上跑 BFD。数据面隧道**不经过控制器**。

**图 1-1　控制连接建立与数据面隧道的关系**

```mermaid
flowchart LR
  E["vEdge<br/>VPN 0 ge0/0"] -->|"1 DTLS 12346 证书与组织名"| VB["vBond<br/>控制器发现"]
  VB -->|"2 返回 vSmart 与 vManage 地址"| E
  E -->|"3 DTLS OMP 会话"| VS["vSmart<br/>路由与策略"]
  E -->|"4 DTLS NETCONF"| VM["vManage<br/>配置下发"]
  E -->|"5 IPsec 隧道加 BFD"| E2["对端 vEdge<br/>数据面直连"]
```

控制面是"Edge 找控制器"的星型结构，数据面是"Edge 找 Edge"的全互联结构。控制器不转发业务流量，只在控制面参与。

> **实验提示**
>
> 排错时按上面 8 步倒着查：先看 `show control connections` 有没有 vsmart / vmanage / vbond 三类邻居且 STATE 为 up；若只有 vbond 没有 vsmart，多半是组织名或证书问题；若三类都有但业务不通，问题在数据面（TLOC 不可达、NAT、ACL）。

### 1.5 P9 手绘图的文字解读 （课堂笔记 P9）

P9 整页只有一张手绘图，没有任何文字。图上的元素是：

-   **三个色块**：青色（左上，Site-1）、紫色（中间，Site-2）、绿色（右下，Site-3），表示三个站点。
-   **黑色方块**：站点内的 vEdge。**蓝色圆圈 S**：vSmart。
-   **橙色细线**：把站点内、站点间的方块两两相连——这是**数据面 IPsec 全互联**。
-   **蓝色线**：从每个方块连到本区域的 S，部分蓝线跨区域连到别的 S——这是**控制面连接**。
-   **红色粗线**：从青色区域的一个红色方块出发，穿过紫色区域的红色方块，到达绿色区域的红色方块，并连到 S——这是**被策略选中的实际路径**。
-   **红色箭头编号**：左下标 **1** 指向青色区域外侧的红色方块，右上标 **2** 指向绿色区域外侧的红色方块——这是路径的两端（源与目的）。

这张图要传达的三句话：

**表 1-4　P9 手绘图的三条结论**

| 图上的现象 | 结论 | 为什么这样设计 |
| --- | --- | --- |
| 蓝线只连到 S，不连到别的方块 | 控制面是**星型集中**：每台 vEdge 只和控制器建立控制连接 | 路由计算与策略决策集中在一处，Edge 数量增加时不需要维护 N² 条控制会话 |
| 橙线两两相连 | 数据面是**全互联**：任意两台 vEdge 之间可直接建隧道 | 业务流量不需要绕行控制器或中心节点，路径最短，且单条隧道故障只影响一对设备 |
| 红粗线只有一条 | 虽然全互联，但**实际走哪条隧道由策略决定** | 全互联提供"可能性"，策略决定"选择"；这就是 SD-WAN 流量工程的价值 |

> **待解问题的回答**
>
> 课堂没有写"红色路径按什么策略选出来"。答案是：**先由 vSmart 的 OMP 选路决定把哪些路由-TLOC 组合下发给 Edge（控制面选路），再由 Edge 本地按 OMP 选路规则与本地策略决定装哪几条进路由表，最后由数据策略 / 应用感知路由决定某类流量走哪条隧道**。三层依次是：OMP 选路（第 6 章）、本地策略与中心策略（第 10 章）、数据面封装与 BFD（第 7 章）。

### 1.6 验证命令与期望输出

**查看控制连接状态（vEdge 语法；cEdge 用 show sdwan 前缀）**

```
! 期望看到 vsmart / vmanage / vbond 三类邻居，STATE 为 up
vEdge11# show control connections
PEER    PEER  PEER        SITE  DOMAIN  PEER       PRIV  PEER        PUBLIC  LOCAL      PROXY   STATE
TYPE    PROT  SYSTEM IP   ID    ID      PRIVATE IP PORT PUBLIC IP   PORT    COLOR      STATE
vsmart  dtls  10.1.255.103 100   1      202.100.1.103 12346 202.100.1.103 12346  mpls     -       up
vbond   dtls  10.1.255.102 0     0      202.100.1.102 12346 202.100.1.102 12346  mpls     -       up
vmanage dtls  10.1.255.101 100   0      202.100.1.101 12346 202.100.1.101 12346  mpls     -       up
```

> **怎么读这张输出**
>
> 先看 **PEER TYPE** 是否三类齐全，再看 **STATE** 是否为 up，最后看 **LOCAL COLOR**——它告诉你这条控制连接是从哪条 WAN 发出去的。如果只有某一种颜色能连上控制器，说明另一条 WAN 到控制器的路径有问题（路由、ACL 或 MTU）。

**查看本地 TLOC 与端口属性**

```
! 期望看到每个 VPN 0 接口的 PUBLIC / PRIVATE 地址与端口
vEdge11# show control local-properties
INTERFACE  PUBLIC IPv4   PORT   PRIVATE IPv4  PORT   COLOR          ENCAP
ge0/0      101.4.11.2    12346  101.4.11.2    12346  mpls           ipsec
ge0/2.21   101.4.11.2    12346  10.1.21.1     12346  mpls           ipsec
! 关键：PUBLIC 与 PRIVATE 不同，说明中间有 NAT，端口以 PUBLIC PORT 为准
```

> **易错点**
>
> 如果 WAN 口在 NAT 后面，**Public Port 与 Private Port 会不同**，此时对端 vEdge 必须使用 Public Port 才能把流量送回来。写 ACL 或做排错时，认准 `show control local-properties` 里的 Public Port，而不是默认的 12346。

本章小结

1.  四类设备：vManage 管配置、vBond 管介绍、vSmart 管路由、vEdge 管转发；只有 vEdge 转发业务数据。
2.  控制连接由 Edge 主动发起，默认 DTLS、基础端口 UDP 12346，失败时在 12346/12366/12386/12406/12426 之间跳跃；数据面 IPsec 隧道使用同样的基础端口，穿越 NAT 时封装为 UDP 4500。
3.  设备入网八步：基础连通 → 找 vBond → 证书与组织名校验 → 控制器发现 → 建 OMP 与 NETCONF 控制连接 → 配置下发 → OMP 收敛 → 数据面建隧道并跑 BFD。
4.  vEdge 默认只连 2 台 vSmart（`max-control-connections` 默认 2），可用 `controller-group-list` 调整优先顺序。
5.  P9 手绘图：控制面星型集中、数据面全互联、实际路径由策略决定。
6.  排错入口是 `show control connections` 与 `show control local-properties`，前者看邻居类型与状态，后者看 TLOC 的公私地址与端口。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：vSmart 整机宕机，站点之间的业务会立刻中断吗？为什么？

不会立刻中断。已建立的 IPsec 数据面隧道和 BFD 会话是 Edge 之间的直连，不经过 vSmart；Edge 本地路由表里已有的 OMP 路由仍然有效。

**为什么：** 这是"控制面与数据面分离"的直接收益。但故障会逐渐显现：新的 TLOC 或新站点路由下不来、中心策略无法更新、链路质量变化无法重新选路。所以 vSmart 必须多台部署，Edge 默认连 2 台以保证冗余。

#### 问：为什么防火墙只需要在控制器一侧放开 UDP 12346 等端口，分支站点不需要开任何入站端口？

因为控制连接永远由 Edge 主动向控制器发起，控制器只监听；数据面隧道同样由两端 Edge 主动建立。

**为什么：** 这是 SD-WAN 相对传统 VPN 的一个重要工程优势：分支站点可以在 NAT 后面、不开任何入站端口。前提是控制器必须有 Edge 可达的地址，并且 NAT 设备支持 UDP 映射的维持与端口穿越（vBond 会协助探测公网地址与端口）。

#### 问：如果只放行 UDP 12346，不放行 12366/12386/12406/12426，会出现什么现象？

可能出现"有时能连上、有时连不上"的间歇性故障。vEdge 在 12346 失败后会依次跳跃到其余四个端口。

**为什么：** 端口跳跃是 vEdge 的容错机制，用来绕过中间设备对特定端口的阻断。排错时如果看到控制连接反复 up/down，或者某些设备永远停在 connect 状态，就要检查这五个端口是否全部放行，以及是否配置了 port offset。

#### 问：vBond 在整个体系里只做"介绍人"，为什么不能省掉？

因为 vEdge 开机时并不知道 vSmart 和 vManage 的地址，必须先问 vBond；vBond 还负责身份认证与 NAT 探测。

**为什么：** vBond 相当于"目录服务 + 认证入口"。省掉它，Edge 就得手工配置所有控制器地址，且失去自动 NAT 穿越能力。vBond 宕机只影响新设备入网，不影响已有业务，这也是它通常不需要很高规格的原因。

#### 问：控制连接里既有 OMP 又有 NETCONF，它们分别跑在哪条连接上？

OMP 跑在 vEdge 与 vSmart 之间的控制连接上；NETCONF 跑在 vEdge 与 vManage 之间的控制连接上（内嵌在 SSH 会话中，而 SSH 又在 DTLS/TLS 安全通道里）。

**为什么：** 两条连接都是 DTLS/TLS 加密的，但用途完全不同：OMP 负责路由与策略，NETCONF 负责配置下发与状态采集。把它们分开的好处是管理面与控制面互不影响——vManage 升级或重启时，OMP 会话不受影响。

#### 问：P9 手绘图里橙线两两相连、蓝线只连到 S，这两种连线为什么不能画成一样？

因为它们代表两种完全不同的关系：橙线是数据面隧道（Edge 与 Edge 全互联），蓝线是控制面连接（Edge 与控制器星型）。

**为什么：** 如果数据面也做成星型，所有业务流量都要绕行中心节点，既浪费带宽又形成单点；如果控制面也做成全互联，每台 Edge 都要和所有其他 Edge 维护控制会话，规模上去后不可承受。所以两张面的拓扑形态必然不同。

#### 问：`show control local-properties` 里 Public Port 与 Private Port 不同，说明什么？该以哪个为准？

说明该 WAN 接口前面有 NAT 设备，私网地址/端口被转换成了公网地址/端口。**以 Public Port 为准**，对端 vEdge 发流量时用的是它。

**为什么：** Private 是本设备视角，Public 是从外部网络看回来的视角。隧道两端要能互相找到，必须使用对方的公网地址与端口。这也是 NAT 场景下最常见的"隧道建不起来"原因之一。

## 02 VPN 模型：VPN 0 / 512 / 10 / 20 与分层冗余

> **本章目标**
>
> 说清 SD-WAN 的 VPN 与传统 MPLS L3VPN 的 VRF 到底哪里一样、哪里不一样；把 VPN 0、VPN 512、VPN 10、VPN 20 四个 VPN 的职责、配置结构与路由表边界讲透；读懂 P4 那张分层堆叠手绘图为什么是"按层冗余、层间隔离"；能独立写出 VPN 0 隧道接口的配置并用命令验证。

### 2.1 SD-WAN 的 VPN 与 VRF 是同一件事吗 （课堂笔记 P2）

P2 的手绘图里，每台 Edge 设备内部画了四个方框：**VPN 0 / Transport VPN**、**VPN 512 / MGMT VPN**、**Service VPN / VPN 10**、**Service VPN / VPN 20**。这四个框就是 SD-WAN 的 VPN 模型，也是后面所有配置的骨架。

先回答一个 CCNP 阶段最容易混淆的问题：SD-WAN 的 VPN 和 MPLS L3VPN 的 VRF 是不是一回事？**概念上同源，落地实现不同。**

**表 2-1　MPLS L3VPN 的 VRF 与 SD-WAN 的 VPN 对比**

| 维度 | MPLS L3VPN 的 VRF | SD-WAN 的 VPN |
| --- | --- | --- |
| 本质 | 一张独立路由表 + 一组接口 | 一张独立路由表 + 一组接口，概念相同 |
| 设备上的形态 | `ip vrf` / `vrf definition` | vEdge 用 `vpn 10`；cEdge 的 Service VPN 落地就是 VRF（`vrf definition 10`） |
| 路由怎么传 | PE 之间手工建 MP-BGP 邻居，跑 VPNv4 | Edge 只和控制器建 OMP 会话，**Edge 与 Edge 之间不用 OMP 通告任何路由** |
| 用什么区分 VPN | RD + RT + MPLS 标签栈 | VPN ID + 数据面封装里的 **Label** 字段 |
| 保留编号 | 无 | `0`（传输）与 `512`（管理）被系统保留，不能当业务 VPN 用 |
| 配置来源 | 每台 PE 手工配置 | vManage 模板渲染后通过 NETCONF 下发 |
| VPN 之间 | 默认隔离，要互通靠 RT 导入导出 | 默认隔离，互通靠策略或路由泄漏（不在本笔记范围） |

> **一句话记住**
>
> SD-WAN 的 VPN = **独立路由表 + VPN ID + 标签**。它保留了 VRF"隔离"的核心价值，但把"谁来传路由"从"PE 之间全互联的 MP-BGP"换成了"Edge 只跟控制器说话"。这正是控制面集中化的体现，也是第 8 章要讲的星型控制面的由来。

### 2.2 四个 VPN 的分工 （课堂笔记 P2、P10、P11）

**表 2-2　本实验拓扑里四个 VPN 的职责**

| VPN | 名称 | 放哪些接口 | 能否建隧道 | 路由来源 | 本实验网段 |
| --- | --- | --- | --- | --- | --- |
| `0` | Transport VPN（传输 VPN） | WAN 口 `ge0/0`、扩展链路口 `ge0/2` 及其子接口 | **能，且只有它能** | 静态路由为主，也可 DHCP；极少跑动态协议 | `101.4.11.0/30`、`202.5.12.0/30`、`10.1.12.0/30`、`10.1.21.0/30` |
| `512` | Management VPN（管理 VPN） | 带外管理口 `eth0` | 不能 | 静态路由 | `172.18.6.0/24` |
| `10` | Service VPN（业务 VPN） | 业务口 `ge0/1` | 不能 | 直连、静态、OSPF、BGP、EIGRP、IS-IS 等站点内协议，再由 OMP 通告出去 | `10.1.1.0/24`、`10.2.2.0/24`、`10.3.3.0/24` |
| `20` | Service VPN（第二个业务 VPN） | 手绘图里与 VPN 10 并列的另一个业务网 | 不能 | 同上 | 手绘图未给地址，仅用于说明"同一台设备可承载多个互相隔离的业务 VPN" |

> **最常见的配置错误**
>
> 把 `tunnel-interface` 配到了 VPN 10 或 VPN 512 的接口下面。**只有 VPN 0 的接口才允许建隧道**，配错 VPN 时命令通常能敲进去，但控制连接和数据面隧道永远不会 up。排错时第一件事就是确认隧道接口在哪个 VPN 里。

> **两张路由表的边界**
>
> VPN 0 的路由表只回答一个问题：**"怎么到达对端设备的 TLOC 地址"**，它里面不会有任何业务网段。业务网段只存在于 VPN 10 的路由表里。数据包进入 Overlay 之后，靠封装里的 VPN 标签在隧道两端之间区分"这是哪个 VPN 的流量"。所以：**Underlay 用 VPN 0 的路由表，Overlay 用 VPN 10 的路由表，两者互不混淆**。

### 2.3 VPN 0 的内部结构：tunnel-interface、color、encapsulation、allow-service （补全）

VPN 0 是四个 VPN 里唯一有"隧道"概念的，因此它的接口配置比别的 VPN 多一段 `tunnel-interface`。以本实验的 vEdge11 为例（`ge0/0` 接 MPLS，`ge0/2.12` 是借用对端 Internet 的扩展子接口）：

**vEdge11 的 VPN 0 配置（vEdge 语法；cEdge 对应 sdwan 段下的 interface）**

```
vpn 0
 interface ge0/0
  ip address 101.4.11.2/30
  tunnel-interface
   encapsulation ipsec
   color mpls
   allow-service all
  no shutdown
 !
 interface ge0/2.12
  ip address 10.1.12.1/30
  tunnel-interface
   encapsulation ipsec
   color public-internet
   tloc-extension ge0/0
  no shutdown
 !
 ip route 0.0.0.0/0 101.4.11.1
! 上面第二条是 TLOC Extension 的借用方写法，第 4 章详述
```

**表 2-3　tunnel-interface 下各参数的作用**

| 参数 | 作用 | 不写会怎样 |
| --- | --- | --- |
| `encapsulation ipsec` / `gre` | 决定这条隧道用什么封装。IPsec 是默认也是最常用的；GRE 用于需要承载组播或非 IP 流量的场景 | 没有封装就建不了数据面隧道，TLOC 不会通告 |
| `color` | 给这条 WAN 链路打一个**逻辑标签**，用来区分链路类型，并在策略里被匹配 | 必须指定；同一台设备上两个接口用同一个 color 会造成 TLOC 冲突 |
| `allow-service` | 隧道接口上的**隐式 ACL**，决定哪些服务可以从这条链路进入设备 | 默认只放行 DHCP、DNS、HTTPS、ICMP；SSH、NETCONF、SNMP、BFD、BGP、OSPF 等默认不放行 |
| `restrict` | 让这个 TLOC 只用于建立控制连接，**不承载数据面流量** | 不写则该 TLOC 正常参与数据转发 |
| `tloc-extension` | 把本接口绑定到本机某条真实 WAN 口，实现 TLOC Extension（第 4 章） | 不写就是普通接口，不产生延伸 TLOC |

> **allow-service 的默认值要记住**
>
> 根据 Cisco 官方命令参考，隧道接口上**默认开启的服务是 DHCP（v4 与 v6）、DNS、HTTPS、ICMP**；并且 **DHCP、DNS、NTP、STUN 这四项不能被关闭**。可配置的服务名包括 `all`、`bfd`、`bgp`、`dhcp`、`dns`、`https`、`icmp`、`netconf`、`ntp`、`ospf`、`sshd`、`stun`。这解释了两个现象：第一，为什么刚配好隧道就能 ping 通但 SSH 不上——SSH 默认没放行；第二，为什么 NAT 穿越能工作——STUN 不能被关闭，它正是 vBond 探测公网地址与端口的基础。

**表 2-4　color 取值与含义（官方预定义颜色）**

| color | 典型用途 | 备注 |
| --- | --- | --- |
| `mpls` | 运营商 MPLS 专线 | 本实验 vEdge1X 的 `ge0/0` 用它 |
| `public-internet` | 公网 Internet | 本实验 vEdge2X 的 `ge0/0` 用它 |
| `biz-internet` | 企业级 Internet 接入 | 官方示例里最常见的"非专线"颜色 |
| `default` | 未分类链路 | 创建颜色时的默认项 |
| `3g`、`lte` | 蜂窝备份链路 | 常用于按颜色做"主备"策略 |
| `metro-ethernet` | 城域以太网 | 点对点二层专线 |
| `private1` 至 `private6` | 自定义私有链路 | 给不便公开的专线留的命名空间 |
| `custom1`、`custom2`、`custom3` | 自定义链路 | 用颜色做策略时最容易扩展的三档 |
| `blue`、`bronze`、`gold`、`green`、`red`、`silver` | 按业务等级命名 | 官方示例里 `blue`、`gold` 常用于演示 |

> **color 不会替你做任何事**
>
> color 只是一个**标签**：它不决定封装方式，不决定加密与否，不决定 QoS，也不决定链路好坏。它唯一的作用是被 TLOC 路由携带、被策略匹配、被 `show` 命令显示。所以"把颜色改成 gold 是不是就优先走这条链路"这类想法是错的——优先与否由 OMP 选路（第 6 章）与策略（第 10 章）决定，颜色只是被比较和被匹配的对象。

### 2.4 VPN 512：带外管理为什么必须独立 （课堂笔记 P2、P5）

P2 与 P5 的拓扑图上都标了"管理网段 VPN 512"，地址是 `172.18.6.0/24`，各 vEdge 的 `eth0` 落在其中（vEdge11 是 `.111`，以此类推）。它的定位是**带外管理**：

-   **不建隧道、不参与 OMP**：VPN 512 里没有 `tunnel-interface`，也不会有 TLOC，Overlay 的任何故障都不会影响它。
-   **Overlay 起不来时仍能登录设备**：证书没装好、组织名写错、控制连接卡在 connect 状态时，你仍然能通过带外网段 SSH 上去排错。这是它存在的最大价值。
-   **承载管理类流量**：SSH、SNMP、Syslog、镜像备份等。

**VPN 512 的典型配置（vEdge 语法）**

```
vpn 512
 interface eth0
  ip address 172.18.6.111/24
  no shutdown
 !
 ip route 0.0.0.0/0 172.18.6.254
! 注意：VPN 512 里不能配 tunnel-interface，接口也不参与数据面转发
```

> **概念纠偏**
>
> 很多初学者以为"vManage 通过 VPN 512 下发配置"。**不是。**vManage 下发配置走的是 **VPN 0 上的控制连接**（DTLS/TLS 通道内的 NETCONF）。VPN 512 只在 Overlay 不可用时提供一条独立的管理通道。分清这两条路径，排错时才不会找错方向：控制连接断了要查 VPN 0；设备 SSH 不上要查 VPN 512。

### 2.5 Service VPN：VPN 10 与 VPN 20 （课堂笔记 P2、P4）

P2 手绘图底部有两条手写说明：**红线 = VPN 10，黑线 = VPN 20**，对应设备内部两个并列的 Service VPN 方框。P4 的分层堆叠图最底层画了两个大黑框，中间两条斜线交叉成 X——那两根交叉线表示**两个业务 VPN 的 LAN 互不相通**。

Service VPN 的三件事：

1.  **接口归属**：业务口（如 `ge0/1`）划进某个 VPN 后，它就只和同一个 VPN 里的其他接口互通。
2.  **路由来源**：站点内可以跑任意协议（直连、静态、OSPF、BGP、EIGRP、IS-IS），这些路由按策略重分发进 OMP，成为全网可达的 OMP 路由。
3.  **标签**：OMP 路由通告时会带一个 VPN 标签，数据面封装时写进报文的 Label 字段，对端按标签把报文送回正确的 VPN 路由表。标签由系统自动分配，不需要手工规划。

**vEdge11 的 VPN 10 与 OMP 通告配置（语法以设备实际输出为准）**

```
vpn 10
 interface ge0/1
  ip address 10.1.1.252/24
  no shutdown
 !
 router ospf 1
  area 0
   interface ge0/1
 !
! 把站点内路由放进 OMP（vEdge 在 omp 段下用 advertise；cEdge 在 sdwan omp 段或 OMP 特性模板里勾选 Advertise）
omp
 no shutdown
 advertise connected
 advertise static
 advertise ospf
```

> **VPN ID 必须全网一致**
>
> Site-1 的 VPN 10 与 Site-2 的 VPN 10 是同一个 VPN，才能互通。如果 Site-2 把业务放进 VPN 20，两边就永远不通——这是"配置都对但就是 ping 不通"的常见原因之一。排查方法：在两端分别看 `show omp routes` 的 **VPN** 列，确认前缀落在同一个 VPN ID 下。

> **业务 VPN 编号规则**
>
> VPN `0` 与 `512` 被系统保留，业务 VPN 用其他编号（常见说法是 1 至 65530 之间，具体上限与个别保留段随平台与版本不同）。编号规划建议：**把 VPN ID 与 VLAN ID、与网段第三段对齐**（例如 VPN 10 对应 VLAN 10、网段 `10.X.10.0/24`），排错时一眼就能对上。规划前请以 vManage 界面允许的取值与设备实际输出为准。

### 2.6 P4 手绘分层堆叠图的文字解读 （课堂笔记 P4）

P4 上半页是一张自上而下的"分层堆叠"手绘图，没有任何文字说明。逐层看图：

-   **第一层（最上）**：两个圆（两台路由器形态），左右各一条竖线向上（各自的 WAN 出口），两圆之间两条黑线互联。整行被紫色荧光笔框住。
-   **第二层**：左右各一组小矩形，每组两个，组内用橙色小竖线连接；两组之间用蓝线横向相连并被蓝圈圈出；整组同样被紫色框住，上下还有蓝色椭圆。
-   **第三层**：一对红色矩形，之间两条黑线互联，整行被紫色框住。
-   **第四层（最下）**：左右两个大黑框（业务 LAN），之间两条黑线；左右各一条斜线交叉成 X。

把它翻译成网络语言，就是本实验的冗余设计：

**图 2-1　P4 分层堆叠图的重画：每层两台、层内互联、层间隔离**

```mermaid
flowchart TB
  subgraph L1["第一层 WAN 传输层 VPN 0"]
    W1["vEdge11<br/>ge0/0 接 MPLS"]
    W2["vEdge12<br/>ge0/0 接 Internet"]
    W1 --- W2
  end
  subgraph L2["第二层 扩展链路层 Trunk 子接口"]
    T1["vEdge11<br/>ge0/2.12 与 ge0/2.21"]
    T2["vEdge12<br/>ge0/2.12 与 ge0/2.21"]
    T1 --- T2
  end
  subgraph L3["第三层 Service VPN 层"]
    S1["vEdge11<br/>VPN 10 与 VPN 20"]
    S2["vEdge12<br/>VPN 10 与 VPN 20"]
    S1 --- S2
  end
  subgraph L4["第四层 业务 LAN"]
    LAN1["站点业务网<br/>10.1.1.0/24"]
    LAN2["站点业务网<br/>10.1.1.0/24"]
  end
  L1 --> L2
  L2 --> L3
  L3 --> L4
```

紫色框表示"同一层里两台设备对等冗余"，蓝色圆圈表示"这一层靠横向互联实现互借"，最底层的交叉线表示"两个 Service VPN 的 LAN 互不相通"。

**表 2-5　分层堆叠图要记住的三条结论**

| 图层 | 对应概念 | 冗余方式 | 为什么这样设计 |
| --- | --- | --- | --- |
| 第一层 | VPN 0 的 WAN 传输 | 两台设备各接一条 WAN | 单条 WAN 断掉时，另一台设备的 WAN 仍然可用 |
| 第二层 | TLOC Extension 扩展链路 | 两条子接口互联（`.12` 与 `.21`） | 让两台设备互相借用对方的 WAN，把"两台设备各一条链路"变成"两台设备都能用两条链路" |
| 第三层 | Service VPN | 两台设备都承载 VPN 10 与 VPN 20 | 业务不依赖某一台设备；VPN 10 与 VPN 20 之间仍然隔离 |
| 第四层 | 业务 LAN | 两台设备都接同一个业务网段 | 用户终端可任选一台设备作为网关；两个 VPN 的 LAN 之间有交叉线表示不互通 |

> **这张图真正在回答的问题**
>
> 它回答的是**"一个站点只有两条 WAN，为什么要买两台设备"**：因为冗余是**按层做**的——传输层两台、扩展层两条、VPN 层两台、LAN 层双归属。任何一层坏掉一个元素，上层都还有另一个元素可用。反过来，层与层之间不互相兜底：扩展链路全断，两台设备就各自只剩自己的那条 WAN。

### 2.7 常见配置错误与现象 （补全）

**表 2-6　VPN 相关的典型故障对照表**

| 错误 | 现象 | 原因 | 修法 |
| --- | --- | --- | --- |
| 隧道接口配在 VPN 10 | 控制连接一直停在 connect，`show control local-properties` 里看不到该接口的 TLOC | 只有 VPN 0 的接口才能建隧道 | 把接口移回 VPN 0 |
| 同一台设备两个接口用同一个 color | TLOC 冲突，路由不稳定或其中一条隧道建不起来 | TLOC 三元组是 System IP + color + encap，color 重复会导致三元组冲突 | 给每条物理链路不同的 color |
| 两端业务 VPN ID 不一致 | 控制连接正常、隧道正常，但业务网段互相 ping 不通 | 不同 VPN ID 是不同 VPN，路由表隔离 | 统一 VPN ID |
| 没写 `allow-service`，却想从 WAN 口 SSH | 能 ping 通、隧道正常，但 SSH 被拒 | 隧道接口的隐式 ACL 默认只放行 DHCP、DNS、HTTPS、ICMP | 加 `allow-service sshd`（或 `all`） |
| 把业务网段写进 VPN 512 | 业务不通，且该网段不会被 OMP 通告 | VPN 512 不参与 OMP | 业务网段放回 Service VPN |
| 扩展链路接口放在 VPN 10 | TLOC Extension 不生效，对端借不到这条 WAN | TLOC 是传输层概念，扩展接口必须在 VPN 0 | 把 `ge0/2` 及子接口放回 VPN 0 |

### 2.8 验证命令与期望输出 （补全）

**查看本机所有 TLOC 与其所属接口（vEdge 语法）**

```
! 期望：每个 VPN 0 隧道接口一行，COLOR 与 ENCAP 两列是你配的值
vEdge11# show control local-properties
INTERFACE  PUBLIC IPv4   PORT   PRIVATE IPv4  PORT   COLOR           ENCAP
ge0/0      101.4.11.2    12346  101.4.11.2    12346  mpls            ipsec
ge0/2.12   202.5.12.2    12346  10.1.12.1     12346  public-internet ipsec
! 第二行就是 TLOC Extension 延伸出来的 TLOC：
! PRIVATE 是本端扩展链路地址，PUBLIC 是拥有那条 WAN 的对端设备地址
```

> **怎么读这张输出**
>
> 先数行数：**一行 = 一个 TLOC**。本实验每台 vEdge 应该有 2 行（自己的 WAN + 借来的 WAN）。再看 COLOR 列：它直接反映你配的 color 是否生效。最后对比 PUBLIC 与 PRIVATE：两者不同说明中间有 NAT，且延伸出来的 TLOC 的 PUBLIC 地址来自对端设备——这正是第 4 章要解释的现象。

**查看某个业务 VPN 的路由表（cEdge 语法；vEdge 写法以设备提示为准）**

```
! 期望：站点内直连与 OSPF 路由在表里，远端站点网段以 OMP 协议出现
cEdge11# show ip route vrf 10
...
O    10.1.1.0/24 [110/2] via 10.1.1.1, 00:12:41, GigabitEthernet0/0/1
C    10.1.1.252/32 is directly connected, GigabitEthernet0/0/1
! 远端站点网段的下一跳不是 IP，而是 OMP + TLOC，具体看 show sdwan omp routes
cEdge11# show sdwan omp routes vpn 10
VPN  PREFIX          FROM PEER      ID     LABEL  STATUS  TYPE     TLOC IP       COLOR  ENCAP  PREFERENCE
10   10.2.2.0/24     10.1.255.103   1      1003   C,R     OSPF     10.2.255.121  mpls   ipsec  0
10   10.2.2.0/24     10.1.255.103   1      1003   C,R     OSPF     10.2.255.122  public-internet ipsec 0
```

> **输出以实际版本为准**
>
> 上面两段是**示意输出**，列名、列顺序与状态缩写（`C,R` 表示已选与已安装）随软件版本不同而略有差异。真正要记住的是**读法**：看 VPN 列确认 VPN ID、看 FROM PEER 确认路由来自哪台控制器、看 TLOC IP 与 COLOR 确认下一跳是哪台设备的哪条链路、看 LABEL 确认数据面标签。

本章小结

1.  SD-WAN 的 VPN 与 VRF 概念同源（独立路由表 + 接口隔离），但路由传播方式完全不同：Edge 只和控制器建 OMP 会话，Edge 之间不通告路由。
2.  VPN 0 是唯一能建隧道的 VPN；VPN 512 是带外管理，不参与 OMP；VPN 10 与 VPN 20 是互相隔离的业务 VPN。
3.  隧道接口的四个关键参数：`encapsulation` 决定封装，`color` 是链路标签，`allow-service` 是隐式 ACL（默认只放行 DHCP、DNS、HTTPS、ICMP，且 DHCP、DNS、NTP、STUN 不可关闭），`restrict` 让 TLOC 只跑控制面。
4.  color 是纯标签，不决定加密、QoS 或优先级，只用于被 TLOC 携带、被策略匹配、被 `show` 显示。
5.  P4 分层堆叠图说明冗余是按层做的：传输层、扩展链路层、Service VPN 层、业务 LAN 层，每层两台设备、层内互联、层间不互相兜底。
6.  排错入口：`show control local-properties` 数 TLOC 行数与 color，`show omp routes vpn <ID>` 确认业务路由落在哪个 VPN。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：为什么只有 VPN 0 的接口才能配 `tunnel-interface`？把隧道口放进 VPN 10 会发生什么？

因为 TLOC 是传输层概念：它描述"这台设备从哪条物理 WAN 出去"，而只有 VPN 0 里的接口才直接连着 Underlay 网络。VPN 10 的接口连的是站点业务网，流量要进 Overlay 之前得先有隧道，所以它本身不能作为隧道端点。

**为什么：** 把 `tunnel-interface` 配到 VPN 10 时，命令通常能敲进去，但该接口不会产生 TLOC，控制连接和数据面隧道都不会 up。`show control local-properties` 里看不到这一行，就是最直接的证据。

#### 问：隧道接口默认放行哪些服务？哪些服务不能被关闭？为什么 STUN 不能关？

默认放行 DHCP（v4 与 v6）、DNS、HTTPS、ICMP；不能关闭的是 DHCP、DNS、NTP、STUN。

**为什么：** STUN 是 NAT 穿越的基础：vBond 借助它探测设备在 NAT 之后的公网地址与端口，写进 TLOC 路由的 Public Address 与 Public Port。关掉 STUN，NAT 后面的设备就无法被对端正确寻址，隧道必然建不起来。这解释了为什么它被设计成不可关闭。

#### 问：把某条 WAN 的 color 从 `mpls` 改成 `gold`，会不会让这条链路"更优先"？

不会。color 只是标签，不参与任何优先级计算。

**为什么：** 优先级由 OMP 选路规则（OMP preference、TLOC preference、起源类型、Origin Metric 等）与策略决定。color 的作用是被 TLOC 路由携带、被策略匹配（比如"匹配 color 为 mpls 的 TLOC 才走这条路径"）、被 `show` 命令显示。改 color 只会让依赖旧 color 的策略失效，不会改变选路结果。

#### 问：vManage 下发配置走的是 VPN 0 还是 VPN 512？VPN 512 到底有什么用？

走 VPN 0 上的控制连接（DTLS/TLS 通道内的 NETCONF）。VPN 512 是带外管理通道，用于 Overlay 不可用时登录设备、跑 SNMP 与 Syslog。

**为什么：** 把两条路径分清很关键：控制连接断了要查 VPN 0 的可达性、证书与组织名；设备 SSH 不上要查 VPN 512 的地址、路由与对端管理网段。VPN 512 不建隧道、不参与 OMP，所以它永远不受 Overlay 故障影响。

#### 问：同一台设备上两个 WAN 接口配了同一个 color，会出什么问题？

TLOC 三元组（System IP + color + encap）冲突，两个接口争抢同一个 TLOC 身份，表现为 TLOC 反复撤销与重新通告、隧道不稳定或其中一条永远建不起来。

**为什么：** TLOC 的唯一性完全依赖三元组。同一台设备的 System IP 相同、encap 通常都是 ipsec，如果 color 也相同，两个接口就无法被区分。给每条物理链路一个独立 color，是配置时必须遵守的规则。

#### 问：P4 手绘图最底层的两条交叉线表示什么？为什么不画成一条连线？

表示两个 Service VPN（VPN 10 与 VPN 20）的业务 LAN 互不相通。

**为什么：** 交叉线在网络图里表示"两条路径不互通"。同一台设备可以同时承载多个业务 VPN，它们各有独立路由表，地址可以重叠而不冲突。画成一条连线就变成了"两个 VPN 互通"，与 VPN 隔离的基本原则矛盾。

#### 问：两端设备控制连接正常、隧道正常，但业务网段 ping 不通，最先查什么？

先查两端的业务 VPN ID 是否一致，以及业务网段是否真的被通告进了 OMP。

**为什么：** 控制面正常说明 VPN 0 与证书没问题；隧道正常说明数据面可达。剩下最可能的就是 VPN 编号不一致（不同 VPN 路由表隔离）或路由没被通告。用 `show omp routes vpn <ID>` 核对 VPN 列与前缀，再看本端 VPN 内是否有对应的 OMP 路由被安装。

## 03 PKI 证书体系与设备入网

> **本章目标**
>
> 把 P1、P2、P4、P5 上零散的证书命令与手绘 PKI 树整理成完整体系：说清密钥对、根证书、个人证书三者的关系；能读懂一张 X.509 证书的字段；能讲明白"证书链是怎么一级级验证的"；说清 SSL 握手里 Client 与 Server 的角色在 SD-WAN 里分别是谁；最后掌握证书相关命令与控制连接失败时的错误码含义。

### 3.1 证书在 SD-WAN 里解决什么问题 （补全）

课堂笔记直接从命令开始讲证书，没有交代"为什么 SD-WAN 这么依赖证书"。先把动机讲清楚，后面每一句话才好理解。

SD-WAN 的控制连接是**由 Edge 主动发起、跨公网建立**的。Edge 拨向 vBond 时，vBond 必须回答两个问题：

1.  **你是不是我们公司的设备？**——靠证书链回答：你的证书是不是由我们信任的根 CA 签发的。
2.  **你是不是我们这个 Overlay 里的设备？**——靠组织名回答：证书里的组织名必须与本机配置的 `organization-name` 一致。

> **为什么不直接用预共享密钥**
>
> 预共享密钥要每台设备手工分发、轮换困难、无法吊销单个设备；证书可以把"信任"集中在根 CA 上：**只要根 CA 的私钥安全，任何设备都能被信任；一旦某台设备丢失，只需吊销它的证书，不影响其他设备**。这就是企业级方案普遍用 PKI 的原因。

### 3.2 三步走：密钥对、根证书、个人证书 （课堂笔记 P1）

P1 右上角有三条蓝色手写小字：**生产：密钥对 / 生产：根证书 / 申请：个人证书**。这正是证书体系的三步。P1 左侧两条命令分别对应第一步在不同平台上的写法：

**生成 RSA 密钥对：Linux 侧与 IOS 侧（课堂笔记 P1 原文）**

```
! vManage 底层是 Linux，用 openssl 生成密钥对（输出到文件）
vManage:~$ openssl genrsa -out ROOTCA.key 2048

! 路由器（IOS / IOS XE）用 crypto key，label 是密钥标签，modulus 是密钥长度
Router(config)# crypto key generate rsa label ROOTCA key modulus 2048
```

**表 3-1　证书体系三步与对应产物**

| 步骤 | 做什么 | 产物 | 谁来做 |
| --- | --- | --- | --- |
| 第一步 生产密钥对 | 生成一对 RSA 公私钥 | 私钥（永不离开设备）+ 公钥（随 CSR 提交） | 每台设备各自生成；根 CA 的密钥对在 CA 服务器上生成 |
| 第二步 生产根证书 | 用根私钥给根自己的公钥签名（自签），形成信任锚 | 根证书 `ROOTCA.pem` | CA 管理员（实验里用 vManage 的 openssl 或外部 CA） |
| 第三步 申请个人证书 | 设备提交 CSR，CA 用私钥签名后把证书发回 | 每台设备一张终端证书 | 设备生成 CSR → CA 签发 → 设备安装 |

> **易错点**
>
> **密钥长度不是随便写的**。课堂用的是 2048 位，属于当前可接受的最低档；生产环境建议 2048 或 3072，并按公司安全基线执行。另外，`label` 只是密钥的**名字**，不影响加密强度，但同一台设备上不能有两个同名的密钥标签，否则命令会报错或覆盖。

### 3.3 一张证书里到底有什么 （课堂笔记 P4、P5）

P4 左下与 P5 左上写了三组字段，是课堂对证书结构的提炼：

**表 3-2　课堂笔记里的三类证书字段（P4、P5 原文整理）**

| 证书类型 | 字段一 | 字段二 | 字段三 |
| --- | --- | --- | --- |
| 终端证书（设备证书） | Subject Name | Public Key | CA 的签名 |
| 中间 CA 证书 | Subject Name | Public Key | 上级 CA 的签名 |
| 根证书 | Subject Name | Public Key | 根 CA 的签名（自己签名） |

课堂只写了三个字段，但实际排错时还要看更多字段。把标准 X.509 结构补全如下：

**表 3-3　X.509 证书的完整字段与排错用途**

| 字段 | 含义 | 排错时看它做什么 |
| --- | --- | --- |
| Version | 证书版本，常见 v3 | v1 证书没有扩展字段，缺少 Key Usage 等约束 |
| Serial Number | CA 分配的唯一序列号 | 吊销列表与日志定位靠它 |
| Signature Algorithm | 签名算法，如 sha256WithRSAEncryption | 算法过旧（如 md5、sha1）会被安全策略拒绝 |
| Issuer | 签发者，即上级 CA 的 Subject | 与上级证书的 Subject 对不上就是链断了 |
| Validity：Not Before / Not After | 有效期起止 | **最常见的失败原因之一**：设备时钟不对或证书过期 |
| Subject | 主体身份，含 CN、O、OU、serialNumber 等 | SD-WAN 里要看组织名（O）是否与 `organization-name` 一致 |
| Subject Public Key Info | 主体公钥与算法 | 公钥与私钥不匹配时握手失败 |
| Extensions：Key Usage / Extended Key Usage | 密钥用途约束，如 digitalSignature、keyCertSign、serverAuth、clientAuth | CA 证书缺 keyCertSign 就不能签发下级；终端证书缺 clientAuth 可能被对端拒绝 |
| Extensions：Basic Constraints | 是否 CA、CA 路径长度 | 非 CA 证书被拿来签下级证书会被判链非法 |
| Authority Key Identifier / Subject Key Identifier | 标识签发者密钥与主体密钥 | 多张 CA 证书并存时用来准确找到签发者 |

> **三句话记住证书的本质**
>
> 第一，**证书里没有秘密**：Subject、公钥、签名都是公开的，私钥永远不出现。第二，**证书本身不加密数据**，它只回答"你是谁"和"我凭什么信你"。第三，**签名 = 用上级私钥对上级的身份与下级公钥做哈希后加密**，任何人用上级的公钥都能验证，所以证书无法伪造。

### 3.4 P4 手绘 PKI 树的文字解读 （课堂笔记 P4）

P4 右下角画了一棵 PKI 树：**ROOT CA** 在顶端，向下分出左、右两个 **CA**；左侧 CA 再分出三个 CA；右侧是一条链 CA → CA → **CER**（椭圆表示终端设备证书）。

**图 3-1　P4 手绘 PKI 树的重画：多级 CA 与终端证书**

```mermaid
flowchart TB
  ROOT["ROOT CA<br/>自签 信任锚"]
  L1["二级 CA A"]
  R1["二级 CA B"]
  L2A["三级 CA A1"]
  L2B["三级 CA A2"]
  L2C["三级 CA A3"]
  R2["三级 CA B1"]
  CER["CER<br/>终端设备证书"]
  ROOT --> L1
  ROOT --> R1
  L1 --> L2A
  L1 --> L2B
  L1 --> L2C
  R1 --> R2
  R2 --> CER
```

椭圆 CER 是终端证书，圆形是各级 CA。左侧的"一个 CA 分三个 CA"表示同一层级可以按区域或业务分片签发；右侧的链表示证书可以有多级中间 CA。

**表 3-4　多级 CA 结构的三个工程理由**

| 设计 | 好处 | 代价 |
| --- | --- | --- |
| 根 CA 离线保存 | 根私钥只在签发中间 CA 时使用，泄露风险最低 | 根 CA 轮换或更新要重新签发中间 CA |
| 按区域或业务设中间 CA | 某个区域 CA 出问题只需吊销该 CA 签发的证书；签发策略可以分级 | 证书链变长，设备上要装的链文件更多 |
| 终端证书由最末级 CA 签发 | 设备只信任根即可，链由握手时逐级带上 | 任一级证书过期都会让整条链失效，必须有证书到期巡检 |

> **链不完整的典型症状**
>
> 设备上只装了根证书、没装中间 CA 证书时，握手会失败，表现为控制连接建立不起来。`show control local-properties` 里 `root-ca-chain-status` 不是 Installed 就是最直接的证据。修法是把完整证书链一起安装（见 3.7）。

### 3.5 证书链是怎么一级级验证的 （课堂笔记 P5）

P5 左侧把"上级 CA 证书 → 根证书"的字段列了一遍，暗示的是**验证是从下往上逐级进行的**。完整流程如下：

1.  **拿到对端证书与链**：握手时对端出示终端证书，并附上中间 CA 证书链。
2.  **验证第一级**：用中间 CA 的公钥验证终端证书上的签名，确认"这张终端证书确实是这个中间 CA 签的"。
3.  **验证第二级**：用上级 CA 的公钥验证中间 CA 证书上的签名，逐级向上。
4.  **到达信任锚**：根证书是自己签自己的，本机已把它作为"根证书链"装在本地，验证到此结束。**根证书不需要再验证签名，它本身就是信任的起点。**
5.  **附加检查**：有效期是否包含当前时间、Basic Constraints 与 Key Usage 是否合法、证书是否被吊销（SD-WAN 里通常不做在线 CRL/OCSP 查询，以设备实际行为为准）、组织名是否与本机一致。

**图 3-2　证书链逐级验证的方向**

```mermaid
flowchart LR
  DEV["终端证书<br/>Subject 与 Public Key<br/>中间 CA 的签名"] -->|"用中间 CA 公钥验签"| CA1["中间 CA 证书<br/>根 CA 的签名"]
  CA1 -->|"用根 CA 公钥验签"| ROOT["根证书<br/>自签 信任锚"]
  ROOT -->|"本地已安装 不再向上"| TRUST["信任成立<br/>再校验有效期与组织名"]
```

验证方向是自下而上：每一级都靠上一级的公钥验证签名，直到抵达本地已安装的根证书。

> **课堂留白的补答**
>
> 课堂只写了字段，没有写"验证方向"与"根证书为什么不用验证"。答案是：**根证书的签名是自己做的，验证它等于用它的公钥验证它自己的签名，没有意义**。信任的来源不是"根证书自己证明自己"，而是"你手工把根证书装进了设备的根证书链"——这一步就是信任锚的建立。所以**安装根证书这一步本身就是安全边界**：装错了根，就等于信任了错误的整个体系。

### 3.6 SSL 握手里的 Client 与 Server 是谁 （课堂笔记 P5）

P5 右上角画了一个椭圆，里面写着 **CER**，旁边是 **SSL 加密**，再往右是 **发起方（Client）** 与 **响应方（Server）**。课堂在这里停下了，没有说"谁是 Client"。答案由第 1 章的结论直接推出：

**表 3-5　SD-WAN 各类连接中的 Client 与 Server 角色**

| 连接 | Client（发起方） | Server（响应方） | 谁出示证书 |
| --- | --- | --- | --- |
| 控制连接（Edge 到 vBond / vSmart / vManage） | **Edge** | 控制器 | 双方都出示并互相校验，Server 侧证书由 Client 校验 |
| 数据面 IPsec 隧道 | 无固定角色 | 无固定角色 | 两端对等，各自用对方的 TLOC 与密钥材料建 SA |
| 管理员访问 vManage Web 界面 | 浏览器 | vManage（HTTPS 443） | vManage 出示证书 |

> **为什么"Client 与 Server"这个区分很重要**
>
> 因为它决定了**防火墙在哪一侧开入站端口**。控制连接永远由 Edge 发起，所以分支站点不需要任何入站端口，只有控制器侧要放行 UDP 12346 及其跳跃端口。数据面隧道两端对等，但同样由各自主动向对方的 TLOC 地址发起，所以 NAT 后面的设备也能建隧道。

> **DTLS 与 TLS 的差别**
>
> 控制连接默认用 **DTLS**（UDP 上的 TLS），因为控制流量要穿越各种 NAT 与防火墙，UDP 更容易穿透；也可以改成 TLS（TCP），但要保证两端一致——`show control local-properties` 里的 `protocol` 与 `tls-port` 两行就是看这个的。协议不匹配是控制连接建不起来的常见原因之一。

### 3.7 证书相关命令与期望输出 （课堂笔记 P2） （补全）

**查看与安装根证书链（课堂笔记 P2 原文 + 补全）**

```
! 查看根证书（P2 原文）
vEdge11# show certificate root-ca-cert

! 卸载根证书链（P2 原文，慎用：卸载后所有控制连接会断）
vEdge11# request root-cert-chain uninstall

! 安装根证书链（P2 原文，路径按实际存放位置填写）
vEdge11# request root-cert-chain install home/admin/ROOTCA.pem

! 补全：其余证书相关命令（cEdge 用 show sdwan certificate 前缀）
vEdge11# show certificate installed
vEdge11# show certificate validity
vEdge11# show certificate serial
vEdge11# show certificate signing-request
```

> **实验提示**
>
> 做实验时最省事的顺序是：**先在控制器上生成根证书并下发到 vManage，再把根证书链装到每台 Edge，最后才给 Edge 装个人证书**。反过来做（先装个人证书）虽然证书本身没问题，但控制连接会因为找不到信任锚而失败。`request root-cert-chain install` 的路径是**设备本地路径**，不是 vManage 上的路径，文件要先用 SCP 之类的方式传到设备上，具体路径以设备实际提示为准。

**用 show control local-properties 确认证书状态（示意输出）**

```
vEdge11# show control local-properties
personality vedge
organization-name vIPtela Inc Regression
certificate-status Installed
root-ca-chain-status Installed
certificate-validity Valid
certificate-not-valid-before Sep 06 22:39:01 2026 GMT
certificate-not-valid-after  Sep 06 22:39:01 2027 GMT
dns-name vbond.cisco.com
site-id 1
domain-id 1
protocol dtls
tls-port 0
system-ip 10.1.255.111
chassis-num/unique-id 66cb2a8b-2eeb-479b-83d0-0682b64d8190
serial-num 12345718
port-hopped TRUE
number-vbond-peers 2
```

> **这六行是证书排错的第一现场**
>
> 看 `certificate-status` 是否为 Installed、`root-ca-chain-status` 是否为 Installed、`certificate-validity` 是否为 Valid、有效期是否覆盖当前时间、`organization-name` 是否与控制器一致、`protocol` 是否与对端一致。这六项全对，证书侧基本可以排除；任何一项不对，就不要去查网络。

### 3.8 控制连接失败的错误码怎么读 （补全）

控制连接建不起来时，最有价值的命令不是 `show control connections`（它只告诉你现在是什么状态），而是 `show control connections-history`：它记录了每一次尝试的**状态与错误码**。

**查看控制连接历史与错误码（示意输出）**

```
vEdge11# show control connections-history
PEER     PEER  PEER          SITE  DOMAIN  PEER PRIVATE  PEER PUBLIC   LOCAL       REMOTE      REPEAT
TYPE     PROT  SYSTEM IP     ID    ID      IP      PORT  IP     PORT  COLOR       COLOR       ERROR   COUNT
vbond    dtls  0.0.0.0       0     0       202.100.1.102 12346 202.100.1.102 12346 mpls   default     DCONFAIL 10407
vsmart   dtls  10.1.255.103  100   1       202.100.1.103 12346 202.100.1.103 12346 mpls   default     VM_TMO   2
```

**表 3-6　常见控制连接错误码与排查方向**

| 错误码 | 含义 | 典型原因 | 先查什么 |
| --- | --- | --- | --- |
| `DCONFAIL` | DTLS 连接失败 | 防火墙丢包、下一跳不可达、默认网关不在路由表、端口未放行、大包或分片被丢弃 | `show ip route vpn 0`、ping 默认网关与 vBond、tcpdump 看大包是否到达 |
| `DISTLOC` | TLOC 被禁用 | 手工 clear 控制连接、修改了 color、修改了 System IP 或 system 段其他参数 | 是否刚改过配置；`show control local-properties` 看 TLOC 是否 up |
| `BDSGVERFL` | Board ID 签名校验失败 | 设备序列号或唯一标识不被 vBond 认可，常见于白名单未同步 | 对比 `show control local-properties` 与 vBond 上的 `show orchestrator valid-vedges` |
| `LISFD` | 监听套接字错误 | 传输地址重复、DTLS 与 TLS 端口不匹配、防火墙端口未开 | 是否有重复 IP；两端 `protocol` 是否一致 |
| `VM_TMO` | 对端超时 | 到控制器的可达性中断 | 路由、ACL、链路是否抖动 |
| `DISCVBD`、`SYSIPCHNG` | 瞬时状态：vBond 重新发现、System IP 变更 | 正常的重收敛过程 | 若持续出现，检查是否反复改配置或链路反复 flap |

> **课堂没写但必须知道的前提**
>
> 课堂笔记没有提"时间"。**证书校验对时间极其敏感**：Cisco 官方控制连接排错文档明确要求先确认 `show clock` 的时间落在 vBond 证书的有效期内，否则证书会被判为无效。实验环境里 vEdge 用的是 NTP，一旦 NTP 不通，设备时钟漂移就会出现"证书明明没过期却验证失败"的现象。排查证书问题前，**先看时间**。

本章小结

1.  证书体系三步：生产密钥对 → 生产根证书（自签）→ 申请个人证书（CSR 签发）。
2.  证书三要素：Subject Name、Public Key、上级 CA 的签名；根证书的签名是自己做的，因此它本身就是信任锚。
3.  验证方向自下而上：终端证书靠中间 CA 公钥验签，中间 CA 靠根 CA 公钥验签，到本地已安装的根证书为止；之后还要校验有效期、密钥用途与组织名。
4.  控制连接里 Edge 是 Client、控制器是 Server；数据面隧道两端对等，没有 Client 与 Server 之分。
5.  排错先看 `show control local-properties` 的证书六项与 `show clock`，再看 `show control connections-history` 的错误码。
6.  最常见的四类失败：证书未安装或链不完整、组织名不一致、时间不在有效期内、DTLS 与 TLS 协议不匹配。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：根证书的签名是自己做的，那它凭什么被信任？

因为它不是靠签名被信任的，而是靠"你手工把它装进了设备的根证书链"。这一步就是信任锚的建立。

**为什么：** 用根证书的公钥验证根证书自己的签名在密码学上没有意义。信任的起点永远是"本地已安装的根证书"。所以安装根证书本身就是安全边界：装错根，就等于信任了错误的整个体系。

#### 问：设备证书明明没过期，控制连接却报证书验证失败，最先查什么？

先查设备时钟：`show clock` 的时间必须落在对端证书的有效期内。

**为什么：** 证书有效性判断依据的是本机当前时间。时钟漂移（常见于 NTP 不通）会让一张完全有效的证书被判为"尚未生效"或"已过期"。Cisco 官方排错文档把时钟列为控制连接排错的前提条件之一。

#### 问：为什么组织名必须全网一致且区分大小写？

因为组织名是"是否属于同一个 Overlay"的判据：证书里的组织名必须与设备配置的 `organization-name` 完全一致，且 Cisco 官方明确说明该名字**区分大小写**。

**为什么：** 证书链只能证明"你是我信任的 CA 签的"，不能证明"你是我这个网络的设备"。组织名补上了这一环。写错一个大小写字母，就会出现"证书正常但控制连接永远停在 connect"的现象。

#### 问：控制连接里谁是 Client、谁是 Server？这个区分有什么工程意义？

Edge 是 Client（发起方），控制器是 Server（响应方）。意义是：防火墙只需要在控制器一侧开入站端口，分支站点不需要开任何入站端口。

**为什么：** 这直接决定了部署形态：分支可以躲在 NAT 后面，控制器必须有 Edge 可达的地址。数据面隧道两端对等，没有固定角色，同样由各自主动向对方 TLOC 发起。

#### 问：`show control connections-history` 里看到 `DCONFAIL`，应该按什么顺序排查？

按"路由 → 端口 → 报文大小"的顺序：先 `show ip route vpn 0` 确认到 vBond 的路由与下一跳，再确认 UDP 12346 及其跳跃端口在控制器与路径上放行，最后用 tcpdump 看大包或分片是否被丢弃。

**为什么：** DCONFAIL 的官方成因是防火墙或连通性问题：下一跳不可达、默认网关不在 RIB、DTLS 端口未开。其中"小包能通、大包被丢"最隐蔽，表现为连接反复尝试却始终失败。

#### 问：为什么企业 PKI 要做成多级 CA，而不是直接用根 CA 签所有设备证书？

为了让根私钥可以离线保存，并让签发与吊销可以分级、分区域进行。

**为什么：** 根私钥只在签发中间 CA 时使用，泄露风险最低；某个区域 CA 出问题只需吊销它签发的证书。代价是证书链变长、每台设备要装完整链，并且任一级证书过期都会让整条链失效，必须做证书到期巡检。

#### 问：`certificate-status` 是 Installed 但 `root-ca-chain-status` 不是 Installed，能建控制连接吗？

不能。个人证书装上了但根证书链没装，设备找不到信任锚，无法验证对端证书，也无法让对端验证自己。

**为什么：** 验证链必须走到本地已安装的根证书为止。缺链时握手在证书校验阶段失败，表现为控制连接始终建不起来。用 `request root-cert-chain install` 装上完整链即可。

## 04 TLOC 与 TLOC Extension

> **本章目标**
>
> 说清 TLOC 到底是什么、为什么用 System IP 而不是接口地址来标识它；把 P7 列出的 TLOC 路由属性逐条讲明白；用 P6 的四个 TLOC 实例算清"每台设备为什么有两个 TLOC"；彻底搞懂 TLOC Extension 在延伸什么、为什么必须用 Trunk 子接口、L2 与 L3 两种实现分别怎么配；最后能用命令验证延伸出来的 TLOC 是否正确。

### 4.1 TLOC：隧道的"门牌号" （课堂笔记 P6）

P6 右下角只有两行手写定义：**TLOC：用来标识隧道终端**、**怎么去往哪台设备**。这两句话是对的，但太短。展开来说：

-   **TLOC = Transport LOCator**，即"传输定位符"。它回答的问题是：**"要到达这台设备的这条隧道，隧道端点在哪里、属于哪种链路、用什么封装"**。
-   它的身份由一个**三元组**唯一确定：**System IP + Color + Encapsulation**。三元组里任何一项不同，就是另一个 TLOC。
-   TLOC 是 OMP 路由域里**唯一对底层网络可见的实体**，它必须在 Underlay 里可路由；OMP 路由的下一跳就是 TLOC（相当于 BGP 的 NEXT\_HOP）。

> **为什么用 System IP 而不是接口 IP**
>
> Cisco 官方给出的理由很直接：**接口 IP 会变**——可能被 DHCP 分配、可能换板卡、可能被运营商改地址。用一个固定的 System IP 来标识 TLOC，就能保证"无论物理地址怎么变，隧道端点都能被稳定识别"。这也解释了第 0 章为什么要求把 System IP 规划成 `10.X.255.X` 并全网唯一：它不需要在 Underlay 可路由，但必须在 Overlay 里唯一。

**表 4-1　TLOC 三元组的三个组成部分**

| 组成 | 取值 | 谁配置 | 排错时看什么 |
| --- | --- | --- | --- |
| System IP | 设备身份，如 `10.1.255.111` | `system` 段下的 `system-ip` | 全网唯一；改了会触发 TLOC 重建（`DISTLOC`） |
| Color | 预定义颜色，如 `mpls`、`public-internet` | VPN 0 隧道接口下的 `color` | 同设备不同接口不能重复；延伸 TLOC 继承被延伸 WAN 的颜色 |
| Encapsulation | `ipsec` 或 `gre` | VPN 0 隧道接口下的 `encapsulation` | 两端必须一致才能建隧道 |

### 4.2 TLOC 路由携带哪些属性 （课堂笔记 P6、P7）

P6 底部与 P7 顶部列出了 TLOC Route 的属性清单，是本章最重要的表格之一。逐条解释并补全课堂省略的项：

**表 4-2　TLOC 路由属性（课堂 P7 原文 + 补全）**

| 属性 | 含义 | 为什么需要它 |
| --- | --- | --- |
| Private Address | NAT **之前**的接口地址 | 两端在同一运营商网内时可直接用私网地址建隧道 |
| Private Port | NAT 之前的端口号 | 与 Private Address 配对使用 |
| Public Address | NAT **之后**的地址 | 对端在公网一侧，必须用公网地址才能把包送回来 |
| Public Port | NAT 之后的端口号 | 与 Public Address 配对使用；NAT 场景下常与 Private Port 不同 |
| Color | 区分广域网链路类型 | 策略匹配与选路的依据 |
| Encap Type | 封装方式（IPsec 或 GRE） | 对端据此决定怎么封装 |
| Encap SPI | IPsec SA 的 SPI | 标识安全关联，对端据此查找 SA |
| Encap Encrypt | IPsec 加密算法 | 两端算法必须一致 |
| Encap Auth | IPsec 哈希（认证）算法 | 两端算法必须一致 |
| Site ID | 属于哪个站点 | 策略按站点匹配；也用于选路的同站点比较 |
| Preference | 优先级，**越大越优** | TLOC 选路的第一比较项 |
| Weight | 负载权重，优先级相同时按比例分担 | 实现按比例的流量分担 |
| Tag | 自定义属性 | 控制策略里用来匹配一组 TLOC |
| Carrier （补全） | 运营商类型标识，通常表示公有或私有传输 | 官方属性之一，用于按运营商做策略 |

> **Preference 与 Weight 别搞混**
>
> **Preference 决定"先选谁"，Weight 决定"并列时怎么分"**。Preference 不同时 Weight 根本不参与比较；Preference 相同才按 Weight 分担流量。课堂笔记在 P7 的选路口诀里只写了 Preference 与 Weight，没有强调这个先后关系，做策略时最容易在这里出错。

### 4.3 四个 TLOC 实例：每台设备为什么有两个 TLOC （课堂笔记 P6）

P6 上半页写了四个 TLOC 实例：vEdge11 两个、vEdge12 两个。把它们整理成表（字段顺序按课堂原样）：

**表 4-3　P6 的四个 TLOC 实例**

| 设备 | Color | Encap | Public Address | Private Address | 这个 TLOC 的物理来源 |
| --- | --- | --- | --- | --- | --- |
| vEdge11 | MPLS | IPsec | `101.4.11.2` | `101.4.11.2` | 自己的 `ge0/0`，直连 R4 |
| vEdge11 | Public-Internet | IPsec | `202.5.12.2` | `10.1.12.1` | **借用 vEdge12 的 Internet**，经 `ge0/2.12` 扩展链路 |
| vEdge12 | Public-Internet | IPsec | `202.5.12.2` | `202.5.12.2` | 自己的 `ge0/0`，直连 R5 |
| vEdge12 | MPLS | IPsec | `10.1.21.2` （课堂写法） | `10.1.21.2` | **借用 vEdge11 的 MPLS**，经 `ge0/2.21` 扩展链路 |

> **课堂示例勘误**
>
> 第四行的 **Public Address 写成 `10.1.21.2` 是笔误**，正确值应为 `101.4.11.2`。判断依据是第二行给出的对称关系：vEdge11 借用 Internet 时，Public Address 用的是**拥有那条 WAN 的 vEdge12 的 WAN 地址 `202.5.12.2`**，Private Address 才是本端扩展链路地址 `10.1.12.1`。因此 vEdge12 借用 MPLS 时，Public Address 必须是**拥有 MPLS 的 vEdge11 的 WAN 地址 `101.4.11.2`**，Private Address 才是本端扩展链路地址 `10.1.21.2`。课堂把两列写成了同一个私网地址，破坏了"Public 指向真实出口"这一规则。

> **延伸 TLOC 的三条规则（务必背下来）**
>
> 第一，**Private Address = 本端扩展链路接口的地址**（本地视角）。第二，**Public Address = 拥有那条真实 WAN 的设备的 WAN 地址**（对端视角，流量最终从那里出网）。第三，**Color 与 Encap 继承被延伸的那条 WAN**，不要自己另起颜色。这三条规则在 L2 与 L3 两种实现下完全相同，差别只在配置命令。

> **为什么这样设计**
>
> 把 Public Address 指向真实出口，是为了**让对端直接与真实出口建隧道**：vEdge11 借用的 Internet TLOC 对外呈现的是 vEdge12 的 `202.5.12.2`，远端设备把包发到这个地址，vEdge12 收到后再通过扩展链路转给 vEdge11。对端不需要知道"扩展链路"的存在——**TLOC Extension 对全网是透明的**，这是它最重要的性质。

### 4.4 P2 手绘图：TLOC Extension 到底在延伸什么 （课堂笔记 P2）

P2 下半页的手绘图是整份笔记里信息量最大的一张。逐个元素解读：

-   **两个云**：左侧橙色 **WAN 1**、右侧紫色 **WAN 2**，中间写着黑字 **TLOC Extension**。
-   **两台设备**：左 **Edge-1**、右 **Edge-2**（黄色底）。每台设备内部有一个蓝框 **VPN 0 / Transport VPN**，`ge0/0` 接各自的 WAN（Edge-1 接 WAN 1 橙线，Edge-2 接 WAN 2 紫线）。
-   **两条青色高亮的互联**：`ge0/1.12 ↔ ge0/1.12`（橙线，上方绿字 TLOC Extension）与 `ge0/1.21 ↔ ge0/1.21`（紫线，下方绿字 TLOC Extension）。
-   **两条手绘虚线**：Edge-1 的橙色流量进 `ge0/0` 后，沿橙色虚线到 `ge0/1.12`，再由对端 Edge-2 从 `ge0/0` 出到 WAN 2；紫色虚线对称。
-   **下方三个框**：灰线 `eth0`、紫框 **VPN 512 / MGMT VPN**、红框 **Service VPN / VPN 10**、黑框 **Service VPN / VPN 20**；中间还有一条 `ge0/1 ↔ ge0/1` 的黑色互连线。
-   **底部手写**：红线 = VPN 10，黑线 = VPN 20。

**图 4-1　P2 手绘图的重画：两条扩展链路与两条 WAN**

```mermaid
flowchart LR
  WAN1["WAN 1 云<br/>MPLS R4"]
  WAN2["WAN 2 云<br/>Internet R5"]
  subgraph E1["Edge-1 vEdge11"]
    A0["VPN 0<br/>ge0/0 101.4.11.2"]
    A12["扩展子接口<br/>ge0/2.12 10.1.12.1"]
    A21["扩展子接口<br/>ge0/2.21 10.1.21.1"]
    A10["Service VPN 10<br/>ge0/1"]
  end
  subgraph E2["Edge-2 vEdge12"]
    B0["VPN 0<br/>ge0/0 202.5.12.2"]
    B12["扩展子接口<br/>ge0/2.12 10.1.12.2"]
    B21["扩展子接口<br/>ge0/2.21 10.1.21.2"]
    B10["Service VPN 10<br/>ge0/1"]
  end
  A0 ---|"直连"| WAN1
  B0 ---|"直连"| WAN2
  A12 ---|"扩展链路 借用 WAN 2"| B12
  A21 ---|"扩展链路 借用 WAN 1"| B21
  A10 --- B10
```

扩展链路 `.12` 承载"Edge-1 借用 WAN 2"的流量，扩展链路 `.21` 承载"Edge-2 借用 WAN 1"的流量。两条链路方向相反、颜色相反，因此必须分开。

> **回答课堂留白：为什么必须是两条扩展链路**
>
> 因为**借用是双向的，而且每条扩展链路只能承载"借用某一侧 WAN"的那一种颜色**。`.12` 这条链路上跑的是"从 Edge-1 出发、最终从 WAN 2 出网"的流量，它延伸出来的 TLOC 颜色是 WAN 2 的颜色；`.21` 反过来。如果只用一条链路，要么两台设备只能单向借用，要么两种颜色的流量混在一条链路里无法区分（TLOC 三元组要求颜色唯一）。所以本实验的拓扑里，每对 vEdge 之间是**两条 /30 子接口**，不是一条。

### 4.5 P3 手绘图：为什么必须用 Trunk 子接口 （课堂笔记 P3）

P3 整页只有一张图：左右两台交换机，上方标 **Access**（高亮），下方两条 **Trunk**（高亮）；左交换机接 R1 的 `G0/0.10`（紫底子接口）与 `G0/0.20`（粉底子接口）；R1 与 R2 之间一条黑线；橙色线（WAN 1）从 R1 的 `G0/0.10` 进入，穿过 Trunk 到右交换机再上行到 WAN 2；紫色线（WAN 2）从 R2 进入，穿过 Trunk 到左交换机再上行到 WAN 1；蓝框圈出"横穿两台交换机之间的那段 Trunk"，那正是 TLOC Extension 的承载链路。

这张图要说明的是**物理链路只有一条，却要承载两种颜色的流量**：

**表 4-4　Access 与 Trunk 在 TLOC Extension 场景下的取舍**

| 方案 | 能不能用 | 原因 |
| --- | --- | --- |
| 一条 Access 链路 | 不能 | Access 口只能属于一个 VLAN，无法区分"借用哪条 WAN"的两种流量 |
| 两条独立物理链路 | 可以，但浪费 | 能区分颜色，但多占一对接口，且布线成本高 |
| 一条 Trunk + 两个子接口 | **推荐** | 一条物理链路承载两条逻辑链路，VLAN 号与颜色一一对应，配置最省 |

> **VLAN 号不一致不是错误**
>
> P2 的手绘图用子接口号 `.12` 与 `.21`（取自网段 `10.1.12.0/30` 与 `10.1.21.0/30` 的第三段），P3 的手绘图用 `.10` 与 `.20`（取自 VLAN 10 与 VLAN 20）。**子接口号只是标签，两端必须一致即可，与颜色没有强制对应关系**。本笔记统一按拓扑图的实际网段使用 `.12` 与 `.21`；如果你在真机上用 `.10` 与 `.20`，只要两端配对正确，效果完全一样。

> **MTU 要减 4 字节**
>
> 子接口带 802.1Q 标签，会多占 4 字节。官方示例在配置扩展子接口时把 MTU 调小（例如从 1500 调到 1496），就是为了避免大包在扩展链路上被分片或丢弃。实验里如果出现"小包通、大包不通"，先查 MTU。

### 4.6 L2 与 L3 两种实现的配置 （补全）

Cisco 官方给出两种 TLOC Extension 实现方式，适用场景与命令完全不同：

**表 4-5　L2 与 L3 TLOC Extension 对比**

| 维度 | L2 方式 | L3 方式 |
| --- | --- | --- |
| 中间设备 | 同一物理站点内的另一台 SD-WAN 路由器（或二层交换机） | 一台具备三层能力的路由器，可连接非 SD-WAN 设备 |
| 承载方式 | 直连子接口（同网段 /30） | **必须走 GRE 隧道** |
| 需要路由协议吗 | 不需要，扩展链路是直连网段 | 需要，官方示例用 BGP 在两台设备与中间路由器之间互通 |
| 借用方命令 | 扩展子接口下 `tloc-extension <本机 WAN 口>` | 扩展子接口的 `tunnel-interface` 下配 `tloc-extension-gre-to <对端接口 IP>`，颜色与对端本地颜色一致 |
| 拥有方命令 | 对称配置即可 | 扩展子接口下 `tloc-extension-gre-from <对端 IP> xconnect <本机 WAN 口>`，该接口**不开 tunnel-interface** |
| 典型用途 | 本实验这种"同站点两台设备互借 WAN" | 跨三层网络借用，或与非 SD-WAN 设备对接 |

**L2 方式：vEdge11 借用 vEdge12 的 Internet（vEdge 语法）**

```
! vEdge11：扩展子接口在 VPN 0，tloc-extension 指向本机真实 WAN 口 ge0/0
vpn 0
 interface ge0/2.12
  ip address 10.1.12.1/30
  mtu 1496
  tunnel-interface
   encapsulation ipsec
   color public-internet
   tloc-extension ge0/0
  no shutdown
! 注意：tloc-extension 的参数是本机接 WAN 的物理口，不是对端接口
```

**L3 方式：借用方与拥有方的关键命令（cEdge 语法，地址取自官方示例）**

```
! 借用方 cEdge-01：扩展子接口开隧道，颜色与对端本地颜色一致，指向对端接口 IP
sdwan
 interface GigabitEthernet0/0/6.50
  tunnel-interface
   encapsulation ipsec
   color blue
   tloc-extension-gre-to 192.168.51.2

! 拥有方 cEdge-02：扩展子接口不开隧道，指定对端 IP 与本机出口 WAN 口
sdwan
 interface TenGigabitEthernet0/0/6.51
  tloc-extension-gre-from 192.168.50.2 xconnect TenGigabitEthernet0/0/0
```

> **三个容易配错的点**
>
> 第一，L2 方式下 `tloc-extension` 的参数是**本机接 WAN 的接口**，不是对端接口，也不是扩展子接口自己。第二，L3 方式下**拥有方的扩展子接口不能开 `tunnel-interface`**，官方示例里明确写了 Tunnel 必须关闭。第三，L3 方式下借用方的 `color` 必须与拥有方本地颜色**相同**，否则延伸出来的 TLOC 颜色对不上，策略会匹配不到。

### 4.7 验证命令与期望输出 （补全）

**确认延伸 TLOC 是否生成（示意输出）**

```
vEdge11# show control local-properties
INTERFACE   PUBLIC IPv4   PORT   PRIVATE IPv4  PORT   COLOR            ENCAP
ge0/0       101.4.11.2    12346  101.4.11.2    12346  mpls             ipsec
ge0/2.12    202.5.12.2    12346  10.1.12.1     12346  public-internet  ipsec
! 第二行就是借来的 TLOC：PUBLIC 是 vEdge12 的 WAN 地址，PRIVATE 是本端扩展链路地址
```

**查看控制连接从哪些颜色发出（示意输出）**

```
vEdge11# show control connections
PEER     PEER  PEER          SITE  DOMAIN  PEER PRIVATE  PORT   PEER PUBLIC   PORT   LOCAL COLOR      STATE
TYPE     PROT  SYSTEM IP     ID    ID      IP                  IP
vsmart   dtls  10.1.255.103  100   1       202.100.1.103 12346 202.100.1.103 12346  mpls            up
vsmart   dtls  10.1.255.103  100   1       202.100.1.103 12346 202.100.1.103 12346  public-internet up
vbond    dtls  0.0.0.0       0     0       202.100.1.102 12346 202.100.1.102 12346  mpls            up
vmanage  dtls  10.1.255.101  100   0       202.100.1.101 12346 202.100.1.101 12346  public-internet up
```

> **怎么判断 TLOC Extension 成功**
>
> 三个现象同时出现才算成功：**① `show control local-properties` 里多出一行，PUBLIC 与 PRIVATE 不同；② `show control connections` 里 LOCAL COLOR 列出现了借来的那个颜色；③ `show omp tlocs` 里能看到本机两个 TLOC 都被通告出去**。只有其中一两个现象，说明配置只完成了一半（常见是 `tloc-extension` 指向了错误接口，或扩展子接口没开 `tunnel-interface`）。

**表 4-6　TLOC Extension 常见故障对照**

| 现象 | 可能原因 | 验证方法 |
| --- | --- | --- |
| 延伸 TLOC 没生成 | `tloc-extension` 指向了错误接口，或扩展子接口不在 VPN 0 | `show control local-properties` 数行数 |
| 延伸 TLOC 生成了但隧道建不起来 | 两端 encap 不一致、颜色不匹配、MTU 过大被丢 | `show bfd sessions` 看状态；ping 大包验证 MTU |
| 控制连接只有一种颜色 | 借来的 WAN 到控制器不可达，或该 TLOC 被 `restrict` | 从扩展链路 ping 控制器地址；检查 `restrict` |
| L3 方式完全不生效 | 拥有方扩展子接口误开了 `tunnel-interface`；或中间路由没通 | 对照官方示例逐行核对；先让两端扩展子接口互 ping |
| 大包不通、小包通 | 子接口 MTU 未减 4 字节，或路径 MTU 小于封装后长度 | 用带 DF 的大包 ping 扩展链路与对端 WAN 地址 |

本章小结

1.  TLOC = System IP + Color + Encap 三元组，是 OMP 路由的下一跳，也是唯一对 Underlay 可见的实体；用 System IP 是因为接口地址会变。
2.  TLOC 路由属性里最关键的是 Private 与 Public 两组地址与端口：前者是 NAT 前视角，后者是 NAT 后视角，对端用 Public 那一组来寻址。
3.  延伸 TLOC 三规则：Private = 本端扩展链路地址；Public = 拥有该 WAN 的设备 WAN 地址；Color 与 Encap 继承被延伸的 WAN。
4.  课堂 P6 第四个 TLOC 的 Public Address 写成 `10.1.21.2` 是笔误，应为 `101.4.11.2`。
5.  必须两条扩展链路，是因为借用是双向的，且每条链路只能承载一种颜色；一条 Trunk 两个子接口是性价比最高的做法。
6.  L2 用 `tloc-extension` 指向本机 WAN 口；L3 必须走 GRE，借用方用 `tloc-extension-gre-to`，拥有方用 `tloc-extension-gre-from ... xconnect ...` 且不开隧道。
7.  验证三件套：`show control local-properties` 看延伸 TLOC、`show control connections` 看 LOCAL COLOR、`show omp tlocs` 看是否通告出去。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：TLOC 为什么要用 System IP 标识，而不是直接用 WAN 接口地址？

因为接口地址会变：可能被 DHCP 分配、可能换板卡、可能被运营商改地址。用固定的 System IP 标识隧道端点，端点才能被稳定识别。

**为什么：** 这是 Cisco 官方给出的理由。它带来一个推论：System IP 只在 Overlay 内唯一即可，不需要在 Underlay 可路由；但一旦修改 System IP，会触发 TLOC 重建（控制连接历史里出现 `DISTLOC`）。

#### 问：vEdge12 借用 vEdge11 的 MPLS 时，它的 TLOC 的 Public Address 应该是哪个地址？为什么？

应该是 `101.4.11.2`，即拥有 MPLS 那条 WAN 的 vEdge11 的 WAN 地址。

**为什么：** 延伸 TLOC 的 Public Address 指向真实出口，流量最终从那里出网。对端设备只需要知道"把包发到 101.4.11.2"，vEdge11 收到后再经扩展链路转给 vEdge12——TLOC Extension 对全网透明。课堂 P6 把它写成 `10.1.21.2`（本端扩展链路地址）是笔误。

#### 问：为什么同一站点两台设备之间要配两条扩展链路，不能只配一条？

因为借用是双向的，而且每条扩展链路只能承载一种颜色的流量。

**为什么：** TLOC 三元组要求颜色唯一，一条链路上混跑两种颜色就无法区分延伸出来的是哪个 TLOC。所以 `.12` 承载"借用 WAN 2"的流量、`.21` 承载"借用 WAN 1"的流量，方向相反、颜色相反。

#### 问：为什么扩展链路要用 Trunk 子接口，而不是一条普通 Access 链路？

因为一条物理链路上要承载两种颜色的流量，Access 口只能属于一个 VLAN，无法区分。

**为什么：** Trunk 加两个子接口，相当于在一条物理链路上做出两条逻辑链路，VLAN 号与颜色一一对应，是最省接口的做法。注意子接口带 802.1Q 标签，MTU 要相应减 4 字节。

#### 问：L2 方式下 `tloc-extension` 的参数该写哪个接口？L3 方式下拥有方为什么不能开 `tunnel-interface`？

L2 方式写**本机接 WAN 的物理口**（例如 `ge0/0`）；L3 方式下拥有方的扩展子接口不能开隧道，官方示例里明确要求 Tunnel 关闭，只配 `tloc-extension-gre-from ... xconnect ...`。

**为什么：** L2 的语义是"把这条扩展链路绑定到本机哪条真实 WAN"，所以参数是本机 WAN 口。L3 的拥有方是"提供出口的一方"，它只需要把收到的 GRE 流量交叉连接到真实 WAN 口；再开隧道会形成双重封装与 TLOC 冲突。

#### 问：TLOC 的 Preference 与 Weight 有什么区别？

Preference 决定"先选谁"，越大越优；Weight 决定"并列时按什么比例分担"，只在 Preference 相同时才参与比较。

**为什么：** 这是最容易配错的一对属性：以为改 Weight 就能改变主备关系，实际上只要 Preference 不同，Weight 完全不起作用。

#### 问：怎么用命令确认 TLOC Extension 真的生效了？

三个现象同时出现：`show control local-properties` 多出一行且 PUBLIC 与 PRIVATE 不同；`show control connections` 的 LOCAL COLOR 列出现借来的颜色；`show omp tlocs` 里本机两个 TLOC 都被通告。

**为什么：** 只看其中一个现象容易误判。例如延伸 TLOC 生成了但控制连接只用一种颜色，说明借来的 WAN 到控制器不可达或该 TLOC 被 `restrict`，数据面仍然用不上它。

## 05 OMP：三类路由与属性

> **本章目标**
>
> 说清 OMP 是什么、跑在哪里、谁和谁建立会话；把 TLOC Route、OMP Route、Service Route 三类路由的区别与用途讲透；逐条解释 P7 列出的 OMP 路由属性；读懂 P6 那个"一个前缀两个下一跳"的路由实例；掌握路由从站点协议进入 OMP 的规则、vSmart 的水平分割行为，以及 `show omp` 系列命令怎么读。

### 5.1 OMP 是什么、跑在哪里 （课堂笔记 P6）

P6 底部写着：**OMP：Overlay Management Protocol，AD：250**。两句话给了名字与默认管理距离，还差"它跑在哪里"。补全如下：

-   **OMP 是 SD-WAN 的控制面路由协议**，负责在 Overlay 里分发 TLOC 与业务前缀。它跑在 **Edge 与 vSmart 之间的控制连接**里（DTLS/TLS 通道之上），不单独占用端口。
-   **会话只有一种形态**：Edge 与控制器之间。Cisco 官方明确说明：**Edge 之间不使用 OMP 或任何其他方式互相通告路由**，OMP 会话只用于交换控制面流量，不承载业务数据。
-   **AD 250**：OMP 路由被安装进路由表时使用的管理距离。它比 OSPF（110）、EIGRP（90）大得多，意味着**站点内协议优先于 OMP**——这正是"站点内有直连或 IGP 路由时不走 Overlay"的原因。

> **一句话抓住 OMP 的定位**
>
> OMP 之于 SD-WAN，**大致相当于 MP-BGP 之于 MPLS L3VPN**：它负责把"路由 + 下一跳（TLOC）"送到全网。但它比 BGP 更"集中"——只有控制器是路由反射中心，Edge 之间完全不建会话，所以规模上去后控制面开销是线性而不是平方级。

### 5.2 三类路由：TLOC Route、OMP Route、Service Route （课堂笔记 P5、P6）

P5 底部给了两行定义：**TLOC 路由：标识 Edge 在哪**、**OMP 路由：标识用户的路由在哪，Edge 后面**。P6 底部补了第三类 **Service Route**。三类路由的分工如下：

**表 5-1　OMP 通告的三类路由**

| 类型 | 回答什么问题 | 关键字段 | 谁产生 | 类比 |
| --- | --- | --- | --- | --- |
| **TLOC Route** | 这台 Edge 的隧道端点在哪里 | System IP、Color、Encap、Private 与 Public 地址与端口、Preference、Weight、Site ID、Tag、Carrier | 每台 Edge 通告自己的每个 TLOC | 相当于"下一跳本身" |
| **OMP Route**（vRoute） | 某个网段在哪台 Edge 后面 | VPN、前缀、TLOC（下一跳）、Label、Originator、Origin、Preference、Site ID、Tag、VRF | Edge 把站点内路由重分发进 OMP | 相当于 BGP 的前缀 NLRI + NEXT\_HOP |
| **Service Route** | 某项服务（防火墙、IPS 等）在哪里 | 服务类型、服务实例与所在 VPN | 提供服务的设备 | 相当于"服务目录"，用于服务链 |

> **关键概念：OMP 路由是"路由 + TLOC"的元组**
>
> Cisco 官方把 OMP 路由称为 **vRoute**，并强调它是**由路由与对应 TLOC 组成的元组（route-TLOC tuple）**。同一个前缀如果有 3 个可达的 TLOC，就是 3 个元组、3 条 OMP 路由。这一点在第 6 章讲 ECMP 与 `send-path-limit` 时是核心前提：**选路选的不是"哪个前缀"，而是"哪个前缀配哪个 TLOC"**。

> **TLOC Route 与 OMP Route 的依赖关系**
>
> OMP 路由的下一跳是 TLOC，但**TLOC 是否可达由数据面的 BFD 会话决定**（第 7 章）。如果某个 TLOC 的 BFD 会话 down 了，指向它的 OMP 路由即使还在 OMP 表里，也不会被安装进路由表。这就是为什么"OMP 表里有路由但业务不通"是常见现象——问题不在路由，而在隧道。

### 5.3 OMP Route 携带的属性 （课堂笔记 P7）

P7 右上列出了 OMP Route 的属性清单，逐条解释并补全官方属性：

**表 5-2　OMP 路由属性（课堂 P7 原文 + 官方补全）**

| 属性 | 含义 | 用途与注意点 |
| --- | --- | --- |
| VPN | VPN ID，属于哪个 VPN | 两端 VPN ID 必须一致才能互通 |
| TLOC | OMP 的下一跳，由 System IP + Color + Encap 组成 | 选路时真正被比较的对象 |
| Label | Overlay 封装时携带的标签 | 数据面用来区分 VPN，由系统自动分配，无需手工规划 |
| Originator | 起源设备，即"哪个 Edge 把这条路由放进 OMP 的" | 选路最后几步的决胜项；官方定义是"路由被学到的那台设备的 OMP 标识" |
| Origin Protocol | 起源协议（Connected、Static、OSPF、BGP、EIGRP、IS-IS 等） | 选路时按固定顺序比较 |
| Origin Metric | 放进 OMP 之前的度量值 | 越小越优；相当于 BGP 的 MED 思路 |
| Site ID | 起源站点 | 策略匹配与选路中"同站点比较"的依据 |
| Domain ID | 区域 ID，类似 OSPF 的 Area | 多区域设计用；本实验只有一个域 |
| Preference | 优先级，**越大越优**，默认 0 | 控制面选路最常用的手工调节手段 |
| Tag | 自定义属性 | 控制策略里用来匹配一组路由 |
| AS Path | 用于服务 BGP | 只在 BGP 相关场景有意义 |
| Community | 用于服务 BGP | 同上 |
| System IP （补全） | 起源该路由的 OMP 发言者 System IP | 官方属性；与 Originator 配合用于优化通告与选路 |
| VRF （补全） | 路由所属的 VRF 或网段 | cEdge 上对应 `vrf definition` |

> **Preference 默认是 0**
>
> 课堂在 P7 的选路顺序里写"比较 OMP Preference 越大越优"，但没有说默认值。**默认 Preference 为 0**，所以"什么都不配"时所有路由的 Preference 相同，比较会落到后面的起源类型与度量上。想用 Preference 做主备，必须**显式把某条调高**（例如 100），而不是指望默认值起作用。

### 5.4 读懂 P6 的 OMP Route 实例 （课堂笔记 P6）

P6 中间的橙色字块是课堂给出的 OMP 路由实例：

**P6 的 OMP Route 实例（课堂原文）**

```
OMP Route:
  10.1.255.1/32   via 10.1.255.111
                  via 10.1.255.112
  10.1.1.0/24     via 10.1.255.111
                  via 10.1.255.112
```

这张图要说明的是**"一个前缀、两个下一跳"**：

-   `10.1.255.1/32` 是 R1 的 Loopback，`10.1.1.0/24` 是 Site-1 的业务网。两者都位于 Site-1。
-   `via 10.1.255.111` 与 `via 10.1.255.112` 是两个 TLOC 的 System IP，分别代表 vEdge11 与 vEdge12。
-   所以这两条前缀各自有 **2 个 route-TLOC 元组**。注意：**每个元组还要再乘以该设备的 TLOC 数量**——vEdge11 有 mpls 与 public-internet 两个 TLOC，所以同一个前缀实际最多有 2 台设备 × 2 个 TLOC = 4 个元组。

> **算一笔账：为什么 vSmart 可能学到 8 个元组**
>
> Cisco 官方文档给出的例子是：一台 vEdge 最多有 4 个 TLOC，默认会把每个 route-TLOC 元组都通告给 vSmart；**如果一个站点有两台 vEdge，vSmart 对同一个前缀就可能学到 8 个元组**。这直接引出第 6 章的两个参数：`send-path-limit`（默认 4）限制"我最多通告几条"，`ecmp-limit`（默认 4）限制"我最多装几条"。这两个默认值 4 正好卡在"两台设备各两条链路"的场景上，是设计上的默认值而不是巧合。

### 5.5 路由怎么进 OMP、vSmart 又怎么处理 （补全）

**表 5-3　站点内路由进入 OMP 的规则**

| 环节 | 规则 | 配置位置 |
| --- | --- | --- |
| 可通告的来源 | 直连、静态、BGP、EIGRP、LISP、OSPF（域内、域间、外部）、OSPFv3、IS-IS | OMP 特性模板（全局）或 VPN 特性模板（按 VPN） |
| 是否全部通告 | 不是，由用户策略决定是否重分发以及是否过滤 | 重分发策略、路由策略 |
| AS Path 与 Community | 重分发时**不支持**通过 route map 设置 AS path prepend 等；要在 BGP 邻居的出向策略上做 | BGP 邻居出向 route map |
| 递归查找 | 官方说明：**不支持对 Service VPN 路由做基于 OMP 的递归查找**（IOS XE 17.12.1a 起明确不支持） | 无 |
| vSmart 的行为 | 收集全网 TLOC 与路由，执行 OMP 选路，把最优的若干条下发给 Edge；**不会把路由回传给它的起源站点**（水平分割） | vSmart 自身，无需配置 |
| Edge 的行为 | 收到后同样执行 OMP 选路，决定哪些进路由表、装几条（`ecmp-limit`） | Edge 的 OMP 配置 |

> **水平分割为什么重要**
>
> vSmart **不会把路由回传给它起源的站点**。这带来两个结论：第一，Site-1 的 vEdge 不会从 vSmart 收到 Site-1 自己的网段（它本地就有），避免环路与无谓的选路；第二，**如果某个站点只靠 OMP 学到自己的路由，一定是配置出了问题**（例如站点内协议没重分发进 OMP，只能绕一圈从控制器拿回来）。

**表 5-4　OMP 常见参数与默认值（以设备实际输出为准）**

| 参数 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| `send-path-limit` | 4 | 1 至 16 | 向对端通告的等价路由条数上限 |
| `ecmp-limit` | 4 | 1 至 16 | 本地路由表最多安装几条等价 OMP 路由 |
| `send-backup-paths` | 默认关闭 | — | 是否把备份路径也一并通告 |
| `graceful-restart` | 默认开启 | — | 会话中断期间保留路由并标为 STALE |
| `graceful-restart-timer` | 43200 秒（12 小时） | 1 至 604800 秒（7 天） | 保留 STALE 路由的时长；**由对端驱动**，即本端按对端配置的定时器等待 |
| `timers holdtime` | 60 秒 | — | 多久收不到对端报文就关闭 OMP 会话 |
| `timers advertisement-interval` | 1 秒 | — | 路由更新通告间隔 |

> **graceful-restart-timer 是"对端驱动"的**
>
> 官方说明：WAN Edge 等待的是 **vSmart 上配置的定时器**到期后才删除 STALE 路由，vSmart 等待的是 Edge 上配置的定时器。也就是说，**两端配不同值时，各自按对方的值行事**。这在排错时很关键：控制面长时间保留一堆 STALE 路由，往往是对端定时器配得很大，而不是本机的问题。

### 5.6 验证命令与期望输出 （补全）

**查看 OMP 邻居（示意输出；cEdge 用 show sdwan omp peers）**

```
vEdge11# show omp peers
PEER             TYPE    DOMAIN ID    SITE ID    STATE    UPTIME      R-I-S
10.1.255.103     vsmart  1            100        up       0:03:12:41  2/2/0
! R-I-S 三列：Received / Installed / Sent 的路由数
```

> **R-I-S 怎么读**
>
> **Received** 是从该邻居收到的路由数，**Installed** 是本机选路后真正装进路由表的条数，**Sent** 是本机通告给该邻居的条数。三个数放在一起就能判断问题出在哪一段：Received 为 0 说明没收到（对端没通告或会话异常）；Received 很大但 Installed 为 0 说明选路或 TLOC 可达性有问题；Sent 为 0 说明本机没有把站点路由放进 OMP。

**查看 OMP 路由与 TLOC（示意输出）**

```
vEdge11# show omp routes
VPN  PREFIX         FROM PEER     ID  LABEL  STATUS  TYPE   TLOC IP       COLOR            ENCAP  PREFERENCE
10   10.1.1.0/24    10.1.255.103  1   1001   C,R     OSPF   10.1.255.111  mpls             ipsec  0
10   10.1.1.0/24    10.1.255.103  1   1001   C,R     OSPF   10.1.255.111  public-internet  ipsec  0
10   10.2.2.0/24    10.1.255.103  1   1003   C,R     OSPF   10.2.255.121  mpls             ipsec  0

vEdge11# show omp tlocs
FAMILY  TLOC IP       COLOR            ENCAP  FROM PEER     STATUS  KEY   PUBLIC IP    PORT   PRIVATE IP   PORT
ipv4    10.1.255.111  mpls             ipsec  10.1.255.103  C,R     1     101.4.11.2   12346  101.4.11.2   12346
ipv4    10.1.255.112  public-internet  ipsec  10.1.255.103  C,R     1     202.5.12.2   12346  202.5.12.2   12346
```

**表 5-5　OMP 路由状态列 STATUS 的常见取值**

| 标记 | 含义 | 排错提示 |
| --- | --- | --- |
| `C` | Chosen，已被本机选为最优 | 没有 C 说明这条没被选中，去看选路顺序 |
| `R` | Resolved，TLOC 已在数据面解析可达 | 有 C 无 R，多半是 BFD 会话没起来 |
| `I` | Installed，已装进路由表 | 受 `ecmp-limit` 限制，装满后多余的不会带 I |
| `S` | Stale，graceful restart 期间保留的旧路由 | 大量 S 说明控制面曾中断或定时器过长 |

> **实验提示**
>
> 验证"路由是否进了 OMP"的最快路径是：**先在源站点看 `show omp routes` 里有没有该前缀（Sent 是否非零），再到远端站点看有没有收到**。两端都看不到，就是没通告；源端有、远端没有，查控制器与策略；远端有但没装，查 TLOC 可达性与选路。

本章小结

1.  OMP 跑在 Edge 与 vSmart 的控制连接上，AD 默认 250；Edge 之间不通过 OMP 交换任何路由。
2.  三类路由：TLOC Route 标识隧道端点，OMP Route 标识网段在哪台 Edge 后面，Service Route 标识服务位置。
3.  OMP 路由是"前缀 + TLOC"的元组，同一前缀有多个可达 TLOC 就是多条路由。
4.  OMP 路由属性里，选路真正用到的是 TLOC、Preference、Origin Protocol、Origin Metric、Site ID、Originator；Label 用于数据面区分 VPN。
5.  vSmart 做选路并下发最优的若干条，且不把路由回传起源站点（水平分割）。
6.  `send-path-limit` 与 `ecmp-limit` 默认都是 4；`graceful-restart-timer` 默认 12 小时且由对端驱动。
7.  排错入口：`show omp peers` 看 R-I-S 三列，`show omp routes` 看 STATUS 与 TLOC，`show omp tlocs` 看公私地址与端口。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：OMP 会话是建在哪些设备之间的？为什么 Edge 之间不建 OMP 会话？

只建在 Edge 与 vSmart 控制器之间。Edge 之间不建会话，也不用任何其他方式互相通告路由。

**为什么：** 这是控制面集中化的核心：路由计算与策略只在控制器上做，Edge 数量增加时控制面开销是线性增长而不是平方级。数据面隧道是 Edge 之间直连的，所以业务转发完全不依赖控制器。

#### 问："OMP 路由是 route-TLOC 元组"这句话对选路有什么实际影响？

选路选的不是"哪个前缀"，而是"哪个前缀配哪个 TLOC"。同一个前缀配 3 个 TLOC 就是 3 条路由，会被分别比较、分别安装。

**为什么：** 这解释了 `send-path-limit` 与 `ecmp-limit` 的意义：它们限制的是元组数量而不是前缀数量。也解释了为什么一个站点两台设备、每台两个 TLOC 时，vSmart 对同一前缀最多可能学到 8 个元组。

#### 问：OMP 路由的 AD 是 250，这个数值意味着什么？

意味着站点内协议优先于 OMP：OSPF（110）、EIGRP（90）、直连（0）都比 OMP 优。

**为什么：** 这样设计是为了让"站点内可达"永远优先走站点内路径，只有站点外才走 Overlay。如果把 OMP 的 AD 改小，站点内流量可能被错误地绕进 Overlay。

#### 问：`show omp peers` 里 R-I-S 三列分别是什么？Received 大但 Installed 为 0 说明什么？

R 是收到的路由数，I 是装进路由表的条数，S 是通告给该邻居的条数。Received 大而 Installed 为 0，说明路由收到了但没被选中或 TLOC 不可达。

**为什么：** 最常见的原因是 TLOC 的 BFD 会话没起来（数据面不可达），路由因此不会被解析安装；其次是选路比较中输给了其他元组，或 `ecmp-limit` 已装满。

#### 问：vSmart 会把 Site-1 的网段路由再发回给 Site-1 的 vEdge 吗？为什么？

不会。vSmart 不把路由回传给它的起源站点，这是水平分割行为。

**为什么：** Site-1 的 vEdge 本地就有这些网段，回传只会造成无谓的选路甚至环路。如果发现某站点只能从控制器学回自己的路由，说明站点内路由没有被正确重分发进 OMP。

#### 问：`graceful-restart-timer` 默认 12 小时，它由谁决定？

由对端决定：Edge 等待 vSmart 上配置的定时器到期，vSmart 等待 Edge 上配置的定时器到期。

**为什么：** 官方明确说明该定时器是"peer driven"。排错时如果控制面长时间保留大量 STALE 路由，应该去查对端配置的定时器，而不是改本机。

#### 问：为什么"OMP 表里有路由但业务不通"是常见现象？该查什么？

因为 OMP 路由的下一跳是 TLOC，而 TLOC 是否可达由数据面 BFD 会话决定。BFD 没起来时，路由在 OMP 表里可见但不会被解析安装。

**为什么：** 用 `show omp routes` 看 STATUS 是否有 R（有 C 无 R 就是这种情况），再用 `show bfd sessions` 确认隧道状态。问题通常在数据面：NAT、MTU、ACL 或颜色与封装不匹配。

## 06 OMP 选路、AD 表与 ECMP

> **本章目标**
>
> 把 P6 的 12 行 AD 表逐行讲明白；把 P7 那 9 条 OMP 选路口诀补成官方完整顺序并指出课堂写错的一条；说清 vSmart 与 Edge 选路的差别、第 9 条"多条都能优化"到底意味着什么；掌握 `send-path-limit` 与 `ecmp-limit` 如何共同决定 ECMP 条数；能用命令验证选路结果。

### 6.1 P6 的 AD 表：管理距离是"谁说了算" （课堂笔记 P6）

P6 右侧有一张 12 行的表，列的是各种路由来源的管理距离（Administrative Distance，AD）。原样抄录并逐行解释：

**表 6-1　路由来源与管理距离（P6 原文 + 逐行解读）**

| 路由来源 | AD | 什么时候会出现 | 在本实验里的位置 |
| --- | --- | --- | --- |
| Connected | 0 | 接口配置了地址且 up | vEdge 的 `ge0/1`、R1 的 `G0/0` 等 |
| Static | 1 | 手工配置的静态路由 | VPN 0 里的 `ip route 0.0.0.0/0 101.4.11.1` |
| EIGRP (Agg) | 5 | EIGRP 汇总路由 | 本实验未使用 |
| EBGP | 20 | 外部 BGP 邻居学到的路由 | 站点与运营商之间跑 BGP 时会出现 |
| EIGRP (D) | 90 | EIGRP 域内路由 | 本实验未使用 |
| OSPF | 110 | OSPF 域内路由 | 站点内 vEdge 与 R 路由器之间（第 11、12 章） |
| IS-IS | 115 | IS-IS 路由 | 本实验未使用 |
| RIP | 120 | RIP 路由 | 本实验未使用 |
| EIGRP (D EX) | 170 | EIGRP 外部路由（重分发进来） | 第 11 章讲"双 1 注入"时会看到 OE2 之类的外部路由 |
| IBGP | 200 | 内部 BGP 邻居学到的路由 | 本实验未使用 |
| **OMP** | **250** | 从 OMP 学到的 Overlay 路由 | 站点之间的路由全部来自这里 |
| Static \* (DHCP) | 254 | 通过 DHCP 下发的默认路由（带 `*` 标记） | WAN 口用 DHCP 拿地址时自动生成 |

> **AD 的作用只有一句话**
>
> 当**同一个前缀**被多种来源同时学到时，**AD 小的进路由表**。注意比较的对象是"同一个前缀"：AD 不是用来在不同前缀之间做选择的，也不是用来决定 Overlay 内部走哪条隧道的。它只在"路由表这一层"起作用。

> **为什么 OMP 要设成 250**
>
> 250 几乎是最不优先的一档（只比 DHCP 下发的默认路由 254 好一点）。这样做的目的是：**只要站点内协议（直连、静态、OSPF、EIGRP、BGP）知道某个网段，就永远不绕 Overlay**。举例：Site-1 的 vEdge11 本地直连 `10.1.1.0/24`，同时 OMP 也可能从 vSmart 收到这条路由（正常不会，水平分割），即使收到也因为 AD 0 小于 250 而不采用。反过来，如果把 OMP 的 AD 改小，站点内流量可能被错误地送进隧道，绕一圈才回来。

> **AD 在 OMP 选路里还有第二个用途**
>
> AD 除了决定路由表安装，在 **OMP 最佳路径选择**里也参与比较（官方顺序第 3 步）。但这一步有个重要限制：**它只在"同一条路由来自同一台 Edge 设备"时比较，并且该 AD 是本地的、不随路由通告出去**。换句话说，AD 是"本机视角"的值，不能用来影响别的设备。排错时如果发现某台 Edge 选了一条"看起来不该选"的路由，先确认是不是 AD 在本地起了作用。

### 6.2 TLOC Route 的选路：只有两项 （课堂笔记 P7）

P7 的口诀把 TLOC 路由的选路写成两行：**Preference 优先级（高的优先）**、**Weight 负载权重（优先级一样时按比例分担）**。这两行是对的，而且顺序不能颠倒：

**图 6-1　TLOC 选路的两级比较**

```mermaid
flowchart LR
  A["同一个前缀<br/>多个可达 TLOC"] --> B{"比较 TLOC Preference<br/>越大越优"}
  B -->|"分出胜负"| C["胜者独得流量"]
  B -->|"完全相同"| D{"比较 Weight<br/>按比例分担"}
  D --> E["多条并列<br/>按 Weight 比例分流量"]
```

Preference 是"先选谁"，Weight 是"并列时怎么分"。Preference 不同时 Weight 完全不参与比较，这是策略设计里最容易搞错的地方。

> **怎么用这两项做主备**
>
> 典型做法是给主链路的 TLOC 配更高的 Preference（例如 MPLS 配 100、Internet 配 0），这样正常情况下流量只走 MPLS；MPLS 的 BFD 会话 down 之后，Preference 高的 TLOC 不可达，流量自动落到 Internet。若想要"两条都跑、按 2:1 分担"，则**把 Preference 设成相同、用 Weight 区分比例**。两种需求对应两种配法，不能混用。

### 6.3 OMP Route 选路：课堂 9 条与官方完整顺序 （课堂笔记 P7） （补全）

P7 的下半页是整份笔记最重要的口诀，课堂写了 9 条（1 条 TLOC 选路已在上节讲）。先原样列出，再逐条与 Cisco 官方的完整最佳路径顺序对照：

**表 6-2　课堂 9 条选路口诀与官方完整顺序对照**

| 顺序 | 课堂 P7 原文 | 官方顺序 | 差异与说明 |
| --- | --- | --- | --- |
| 0 | （课堂未写） | ACTIVE 路由优于 STALE 路由 | （补全） STALE 是 graceful restart 期间保留的旧路由，任何情况下都不如 ACTIVE |
| 1 | OMP 路由是否可用（TLOC 可达吗），类似 BGP 优化 | TLOC 必须在数据面可达（BFD 会话 up） | 一致。不可达的 TLOC 对应的元组直接出局，后面的比较都不做 |
| 2 | 如果来自同一台 Viptela 设备，比较管理距离 AD，越小越优 | 同一条路由来自同一台 Edge 时，比 AD 越小越优（本地有效、不通告） | 一致，但课堂没写"同一台 Edge"这个前提，也没写 AD 不通告 |
| 3 | 比较 OMP Preference，越大越优 | OMP Preference 越大越优（默认 0） | 一致，官方补了默认值 0 |
| 4 | （Edge Only）比较 TLOC Preference，越大越优 | TLOC Preference 越大越优（仅 Edge） | 一致。vSmart 上不做这一步 |
| 5 | 比较起源类型：直连 > 静态 > EBGP > OSPF Intra > OSPF Inter > OSPF EX > IBGP > Unknown | Connected > Static > EIGRP Summary > BGP External > EIGRP Internal > OSPF intra > OSPF inter > IS-IS L1 > EIGRP External > OSPF external（Type 1 优于 Type 2）> IS-IS L2 > BGP Internal > Unknown | 课堂是**简化版**，漏掉了 EIGRP Summary、IS-IS L1 与 L2、EIGRP External，以及 OSPF external 内部 Type 1 优于 Type 2 的细分 |
| 6 | 比较 Origin Metric，越小越优 | Origin Metric 越小越优 | 一致 |
| 7 | （Edge Only）比较 Router-ID，**越大越优** | 比较 **System IP，最小者优** | （勘误） 方向相反，见下方说明 |
| 8 | （Edge Only）比较 TLOC Private Address，越大越优 | 同一 site-id 内比较 TLOC 私有地址 | 官方两篇文档在此处方向表述不一致，实测以设备输出为准（见下方说明） |
| 9 | （vSmart Only）从不同的 Site 收到相同的前缀，并且所有属性不分上下，多条前缀都能优化 | vSmart 上优先 Edge 来源；同属性时多条并列下发 | 课堂只写了结论，没解释与 Edge 侧的关系，见 6.4 |
| 10 | （课堂未写） | 应用出向控制策略 | （补全） 中心策略可以改写下一跳或过滤（第 10 章） |
| 11 | （课堂未写） | 受 `send-path-limit` 限制，只通告前若干条 | （补全） 见 6.5 |

> **课堂第 7 条勘误：Router-ID 是越小越优，不是越大越优**
>
> P7 写的是"（Edge Only）比较 Router-ID，越大越优"。Cisco 官方最佳路径文档给出的第 9 步是**比较起源设备的 System IP，最小者优**。这是 OSPF 与 BGP 都采用的惯例——Router-ID 小者优（例如 BGP 的 `router-id`、OSPF 的 DR 选举中 Router-ID 大者优是例外，因为那是选举不是选路）。本笔记按官方顺序修正为**System IP 最小者优**。如果你在实验里观察到的结果与官方文档不一致，以 `show omp routes` 的实际 STATUS 标记为准。

> **TLOC 私有地址的方向：官方文档自相矛盾**
>
> 关于"同一 site-id 内比较 TLOC 私有地址"这一步，Cisco 的两篇文档表述不一致：一处写最小者优，另一处写最大者优。课堂写的是"越大越优"。**本笔记不替官方下结论**：这一项只在前面所有属性都完全相同、且是同一站点内的多个 TLOC 时才用到，实际网络里极少走到这一步。做实验时用 `show omp routes` 观察实际被标记为 `C` 的那一条，以设备输出为准。

> **起源类型顺序怎么记**
>
> 记住三个锚点就够用：**直连第一、静态第二、Unknown 最后**；中间按"域内优于域间、域间优于外部、协议本身的口碑"排列（EIGRP 域内 90 优于 OSPF 110 优于 IS-IS 115，外部路由一律靠后，BGP 内部 200 排在最末）。完整顺序写全的原因是：**同一条前缀同时被两种协议重分发进 OMP 时（例如既是 OSPF intra 又是 EIGRP external），这一步直接决定胜负**。

### 6.4 vSmart 与 Edge 选路的关系：回答课堂第 9 条的留白 （补全）

课堂第 9 条写的是"（vSmart Only）从不同的 Site 收到相同的前缀，并且所有属性不分上下，多条前缀（路由）都能优化"。这条是整段口诀里最容易被误解的一句。它包含三层意思：

1.  **vSmart 是路由反射中心，它要同时为所有 Edge 服务**。同一个前缀从 Site-1 和 Site-2 各来一条时，vSmart 不能只留一条——因为 Site-3 的 Edge 可能两条都用得上。所以当所有属性都分不出高下时，vSmart 会把**多条并列的路由都保留并下发给 Edge**（条数受 `send-path-limit` 限制）。
2.  **Edge 收到多条后自己再选一次**。Edge 侧的选路包含 vSmart 不做的步骤（TLOC Preference、System IP、TLOC 私有地址），所以**最终装进路由表的条数由 Edge 决定**，受 `ecmp-limit` 限制。
3.  所以完整的链路是：**起源 Edge 通告 → vSmart 选路并下发（send-path-limit）→ 接收 Edge 再选路并安装（ecmp-limit）**。两步各有一个上限参数，两步的选路规则不完全相同。

**图 6-2　选路的两段式流程**

```mermaid
flowchart LR
  E1["起源 Edge<br/>通告前缀与 TLOC"] --> VS["vSmart<br/>OMP 选路<br/>受 send-path-limit 限制"]
  VS --> E2["接收 Edge<br/>OMP 再选路<br/>受 ecmp-limit 限制"]
  E2 --> R["路由表<br/>安装若干条等价路由"]
```

vSmart 的选路比 Edge 少几步（不做 TLOC Preference、System IP、TLOC 私有地址比较），因为它要面向全网保留尽可能多的可选路径；Edge 才做最终的"装哪几条"决策。

> **vSmart 上"优先 Edge 来源"是什么意思**
>
> 官方顺序第 8 步是"vSmart 上优先来自 Edge 的路由"。vSmart 之间也会互相通告路由（多台 vSmart 场景），也可能从别处学到同一个前缀。规则是：**直接来自 Edge 的路由优先于来自其他 vSmart 的路由**，避免路由在控制器之间绕圈。这在单台 vSmart 的实验里看不到，多控制器部署时才会遇到。

> **易错点：vSmart 选出来的"最优"不等于 Edge 装进去的"唯一"**
>
> 很多同学以为 vSmart 选出一条最优、Edge 就只装一条。实际上**两者都是"多条"**：vSmart 可以下发多条（默认最多 4 条），Edge 也可以安装多条（默认最多 4 条）。真正的 ECMP 效果来自这两步的叠加。

### 6.5 send-path-limit 与 ecmp-limit：ECMP 条数怎么算 （补全）

第 5 章已经给出两个参数的默认值，这里把它们放进"一个站点两台 vEdge"的具体场景里算一遍：

**表 6-3　send-path-limit 与 ecmp-limit 对比**

| 参数 | 默认值 | 范围 | 配置在哪 | 限制的是什么 |
| --- | --- | --- | --- | --- |
| `send-path-limit` | 4 | 1 至 16 | OMP 模板（Edge 与 vSmart 都有） | 本机**向对端通告**的等价路由条数上限 |
| `ecmp-limit` | 4 | 1 至 16 | OMP 模板（Edge 侧） | 本机**装进路由表**的等价 OMP 路由条数上限 |
| `send-backup-paths` | 默认关闭 | — | OMP 模板 | 是否把非最优的备份路径也一并通告 |

> **默认值请以设备输出为准**
>
> 两个参数的默认值在不同软件版本与平台（vEdge 与 cEdge）上可能不同。**请以你设备上 `show omp` 或 `show running-config omp` 的实际输出为准**，不要把笔记里的数字当成绝对结论。

> **算一笔账：本实验 Site-1 的 10.1.1.0/24 最多有几个元组**
>
> Site-1 有两台 vEdge（11 与 12），通过 TLOC Extension 各自拥有 2 个 TLOC（mpls 与 public-internet）。因此同一个前缀 `10.1.1.0/24` 在全网看来有 **2 台设备 × 2 个 TLOC = 4 个 route-TLOC 元组**。vEdge11 通告时受 `send-path-limit 4` 限制，恰好能把这 4 个元组都通告出去；远端 Edge 收到后受 `ecmp-limit 4` 限制，也恰好能装 4 条。**默认值 4 就是为"两台设备各两条链路"这种最典型场景设计的**。如果你的站点是 3 台设备各 2 条链路，元组数变成 6，就必须显式调大这两个参数，否则多出来的路径会被丢弃（表现为"明明有路却不通"）。

**表 6-4　ECMP 条数不匹配时的典型现象**

| 现象 | 可能原因 | 怎么确认 |
| --- | --- | --- |
| 远端只学到部分路径，链路利用率不均 | 起源侧 `send-path-limit` 小于实际元组数 | 在起源 Edge 看 `show omp peers` 的 Sent 列，与理论元组数对比 |
| OMP 表里有 6 条但路由表只有 4 条 | 接收侧 `ecmp-limit` 太小 | `show omp routes` 里带 `I` 标记的条数就是装进路由表的条数 |
| 主链路断了流量全部丢失 | 只通告了最优路径，没开 `send-backup-paths` | 看 `show omp routes` 里是否存在非 `C` 的备份条目 |
| 改了 `ecmp-limit` 不生效 | 配置没下发到设备，或改在了 vSmart 上 | `show running-config omp` 确认本机实际取值 |

### 6.6 验证命令与期望输出 （补全）

**查看 OMP 路由的选路状态与原因（示意输出）**

```
vEdge21# show omp routes vpn 10
VPN  PREFIX        FROM PEER     ID  LABEL  STATUS  TYPE   TLOC IP       COLOR            ENCAP  PREFERENCE  METRIC
10   10.1.1.0/24   10.1.255.103  1   1001   C,R,I   OSPF   10.1.255.111  mpls             ipsec  0           20
10   10.1.1.0/24   10.1.255.103  1   1001   C,R,I   OSPF   10.1.255.111  public-internet  ipsec  0           20
10   10.1.1.0/24   10.1.255.103  1   1001   C,R,I   OSPF   10.1.255.112  mpls             ipsec  0           20
10   10.1.1.0/24   10.1.255.103  1   1001   R       OSPF   10.1.255.112  public-internet  ipsec  0           20
! 四条元组都可达（R），前三条被选中并安装（C 与 I），第四条因为 ecmp-limit 已满而未安装
```

> **怎么读 STATUS 这四个字母**
>
> `C` 是 Chosen（本机认为最优）、`R` 是 Resolved（TLOC 在数据面可达）、`I` 是 Installed（已装进路由表）、`S` 是 Stale（graceful restart 期间保留）。**判断选路是否正常的标准是：理想的元组应该同时带 C、R、I**。有 C 无 R 说明 TLOC 不可达（BFD 没起来）；有 R 无 C 说明它在比较中输了；有 C 有 R 无 I 说明 `ecmp-limit` 已经装满或被策略过滤。

**查看路由表里实际装了几条（示意输出）**

```
vEdge21# show ip route vpn 10 10.1.1.0/24
Protocol  Prefix            Next Hop         Interface       Protocol Label  Tenant ID
omp       10.1.1.0/24       10.1.255.111     mpls            1001            0
omp       10.1.1.0/24       10.1.255.111     public-internet 1001            0
omp       10.1.1.0/24       10.1.255.112     mpls            1001            0
! 三条等价路由 = ECMP，流量按设备逐包或逐流分担
```

> **实验提示**
>
> 验证 ECMP 最直接的办法是**在远端用 `show ip route vpn 10` 数行数**，再用带源地址的连续 ping 观察是否真的走了多条路径（在中间设备上看接口计数）。如果 OMP 表里有很多条而路由表只有一条，不要急着怀疑选路规则，先看 `ecmp-limit` 的实际取值。

本章小结

1.  AD 决定"同一前缀多种来源时谁进路由表"；OMP 的 AD 是 250，只比 DHCP 下发的默认路由 254 好，因此站点内协议永远优先于 Overlay。
2.  TLOC 选路只有两项：Preference 决定先选谁，Weight 只在 Preference 相同时按比例分担。
3.  OMP 路由选路的官方顺序比课堂 9 条更完整：多了 ACTIVE 优于 STALE、出向控制策略、send-path-limit 三步，起源类型顺序也更细。
4.  课堂第 7 条"Router-ID 越大越优"与官方相反，官方是 System IP 最小者优；TLOC 私有地址的方向官方文档自相矛盾，以设备输出为准。
5.  选路是两段式：vSmart 选路并下发（受 send-path-limit 限制），Edge 再选路并安装（受 ecmp-limit 限制）。
6.  默认值 4 正好对应"两台设备 × 两条链路 = 4 个元组"的典型场景；元组数超过 4 必须显式调大两个参数。
7.  验证看 `show omp routes` 的 STATUS 四字母：理想状态是同时带 C、R、I。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：OMP 的 AD 是 250，如果把它改成 50 会发生什么？

站点内流量可能被错误地送进 Overlay 隧道，绕一圈才回到本地；站点内协议（OSPF、EIGRP、BGP）学到的同一前缀将不再优先。

**为什么：** AD 小的进路由表。OMP 设成 250 是为了保证"站点内可达永远优先走站点内路径"。改成 50 后它比 OSPF（110）、EIGRP（90）都优先，站点内路由可能被 Overlay 路由覆盖，形成次优路径甚至环路。

#### 问：TLOC 的 Preference 和 Weight 都改了，哪个决定主备？

Preference 决定主备；Weight 只在 Preference 完全相同时才决定分担比例。

**为什么：** 选路是两级比较：先比 Preference，分出胜负就结束；只有 Preference 相同才进入 Weight 比较。想做主备就改 Preference，想做按比例负载就保持 Preference 相同、改 Weight。混用会导致"配了 Weight 却没效果"。

#### 问：课堂第 7 条写"Router-ID 越大越优"，官方是怎么说的？

官方最佳路径顺序里对应的步骤是"比较起源设备的 System IP，最小者优"，方向与课堂相反。

**为什么：** 这与 OSPF、BGP 的惯例一致（Router-ID 小者优）。课堂这句是笔误。实际验证以 `show omp routes` 中被标记为 `C` 的条目为准。

#### 问：课堂第 9 条"vSmart Only 多条都能优化"是什么意思？Edge 会不会也装多条？

意思是 vSmart 在属性分不出高下时会把多条并列路由都保留并下发给 Edge；Edge 收到后自己再选一次，同样可以安装多条。

**为什么：** vSmart 要面向全网所有 Edge 服务，不能只留一条；最终装几条由 Edge 的 `ecmp-limit` 决定。所以 ECMP 是"vSmart 下发多条 + Edge 安装多条"两段叠加的结果。

#### 问：一个站点有 3 台 vEdge、每台 2 个 TLOC，默认参数下会出现什么问题？

同一个前缀会有 6 个元组，而 `send-path-limit` 与 `ecmp-limit` 默认都是 4，多出来的 2 条会被丢弃，表现为部分路径用不上、链路利用率不均。

**为什么：** 默认值 4 是按"两台设备各两条链路"设计的。超过这个规模必须显式调大两个参数（范围 1 至 16），并确认对端也调大了，否则只有一端调大没有效果。

#### 问：`show omp routes` 里某条路由有 C 有 R 却没有 I，可能是什么原因？

最常见是 `ecmp-limit` 已经装满，这条被挤在门外；其次是被策略过滤。

**为什么：** C 表示本机选它为最优，R 表示 TLOC 数据面可达，I 表示真正装进路由表。有 C 有 R 说明选路和可达性都没问题，问题在"安装条数"这一层。用 `show running-config omp` 确认 `ecmp-limit` 实际取值，再对比 OMP 表里的总条数。

#### 问：为什么起源类型顺序里 OSPF external 还要再分 Type 1 与 Type 2？

因为两者度量计算方式不同：Type 1 的度量包含到 ASBR 的开销，Type 2 只用外部开销。选路时 Type 1 优于 Type 2。

**为什么：** 第 11 章讲"双 1 注入"时，注入的默认路由就是 OE2（外部类型 2）。如果同一条前缀同时存在 OE1 与 OE2，按官方顺序 OE1 胜出。记住这一点，排查"为什么默认路由没生效"时才不会搞错方向。

## 07 数据面：报文封装与 BFD

> **本章目标**
>
> 把 P7 右侧那张报文封装图逐层拆开，讲清每一层是谁加的、为什么要有 UDP 4500、Label 到底解决什么问题；说清数据面隧道是怎么从"知道对端 TLOC"走到"能通业务"的；掌握 BFD 的作用、默认参数与会话数量算法；会用 `show bfd sessions` 读懂每一列并定位故障。

### 7.1 P7 的报文封装图：六个方块逐层解读 （课堂笔记 P7）

P7 右侧画了一排彩色方块，从左到右是：

**P7 报文封装图（课堂原文）**

```
| ip | udp 4500 | esp | Label | ip | data |
```

这六个方块从外到内正好是**一个业务包穿过 SD-WAN Overlay 时的完整样子**。逐层看：

**表 7-1　数据面封装各层的含义**

| 层 | 颜色（课堂原图） | 是谁加的 | 作用 | 排错时看什么 |
| --- | --- | --- | --- | --- |
| 外层 `ip` | 白 | 发送端 vEdge | Underlay 路由用的真实 IP 头，源目是**两端 TLOC 的公网地址** | 抓包看源目 IP 是否是 `show control local-properties` 里的 PUBLIC 地址 |
| `udp 4500` | 蓝 | 发送端 vEdge | NAT 穿越用的封装端口（IPsec NAT-T 约定） | 中间防火墙是否放行 UDP 4500；NAT 映射是否超时 |
| `esp` | 蓝 | 发送端 vEdge | IPsec 的加密与完整性保护，业务数据在这里已经不可见 | 两端加密与哈希算法是否一致；SPI 是否协商成功 |
| `Label` | 橙 | 发送端 vEdge | **Overlay 标签**，在数据面区分这是哪个 VPN 的流量 | 两端 VPN ID 是否一致；`show omp routes` 里的 LABEL 列 |
| 内层 `ip` | 紫 | 原始业务包 | 用户真实的 IP 头，源目是**业务网段地址** | 业务网段是否正确、是否与对端重叠 |
| `data` | 紫 | 原始业务包 | 用户载荷 | — |

> **这张图最重要的两句话**
>
> 第一，**外层 IP 用的是 TLOC 的公网地址，内层 IP 用的是业务网段地址**——这就是"Overlay 与 Underlay 解耦"的物理体现：中间运营商只看得到外层头，完全不知道里面跑的是什么业务。第二，**Label 是数据面区分 VPN 的唯一依据**：同一个隧道里可以同时跑 VPN 10 与 VPN 20 的流量，靠标签区分，对端收到后按标签送进对应的 Service VPN。

> **为什么会有 UDP 4500 这一层**
>
> IPsec 的原始封装是"IP 协议号 50（ESP）"，它没有端口概念，**过不了 NAT**（NAT 设备无法为没有端口的协议建立映射）。NAT-T 的做法是把 ESP 包再套一层 UDP，目的端口固定为 **4500**，这样 NAT 设备就能像处理普通 UDP 一样为它建立映射。本实验里 R5 扮演 Internet 一侧，如果中间有 NAT 设备，抓包就会看到这一层；**如果两端都在公网上、没有 NAT，这一层可能不出现**，直接是 `ip | esp | Label | ip | data`。以实际抓包为准。

> **课堂图上没画的两层**
>
> 课堂只画了六个方块，实际抓包时还会看到 **ESP 的尾部与 ICV（完整性校验值）**，以及 IPsec 的 IV（初始化向量）。它们不影响理解原理，但会影响**封装开销的计算**——这也是下一节 MTU 问题的来源。

### 7.2 数据面隧道是怎么建起来的 （补全）

课堂笔记直接给了封装结果，没有写"隧道怎么建起来"。这条链路是排错时的主线，补全如下：

1.  **拿到对端 TLOC**：vEdge 从 vSmart 收到 OMP 路由，路由的下一跳就是 TLOC（System IP + Color + Encap），TLOC 路由里带着对端的公网地址与端口。
2.  **协商 IPsec SA**：两端用 TLOC 的公网地址互相发起 IPsec 协商，建立安全关联。**Encap 必须是同一种**（都是 ipsec 或都是 gre），否则协商失败。
3.  **起 BFD 会话**：隧道建立后，两端在隧道内跑 BFD，周期性发 Hello 检测存活与质量。**BFD 会话 up，TLOC 才算"数据面可达"**——这是第 6 章选路第 1 步"TLOC 是否可达"的判定依据。
4.  **OMP 路由被解析安装**：TLOC 可达之后，指向它的 OMP 路由从"有 C 无 R"变成"有 C 有 R"，然后装进路由表（带 `I`）。
5.  **业务转发**：业务包按路由表匹配到某个 TLOC，套上外层 IP、UDP 4500、ESP、Label 送出去。

**图 7-1　从"知道对端"到"业务能通"的五步**

```mermaid
flowchart LR
  A["OMP 路由<br/>下一跳是 TLOC"] --> B["IPsec 协商<br/>两端 Encap 必须一致"]
  B --> C["BFD 会话 up<br/>TLOC 数据面可达"]
  C --> D["OMP 路由被解析<br/>状态带 R 与 I"]
  D --> E["业务包封装转发<br/>ip udp4500 esp Label ip data"]
```

任何一步卡住，业务都不通。排错时按顺序倒推：业务不通 → 路由表有没有装（I）→ OMP 状态有没有 R → BFD 会话在不在 → IPsec 协商有没有成功。

> **为什么"OMP 表里有路由但业务不通"**
>
> 这是最常见的现象，原因就在上面这条链路：**路由的下一跳是 TLOC，而 TLOC 是否可用由 BFD 决定**。只要 BFD 没起来，路由就停在"有 C 无 R"的状态，不会被安装。所以遇到业务不通，**先看 `show bfd sessions`，而不是先怀疑路由**。

### 7.3 BFD：为什么是它、跑在哪、默认参数 （补全）

BFD（Bidirectional Forwarding Detection，双向转发检测）是一个**轻量级、快速故障检测协议**。SD-WAN 把它跑在每一条数据面隧道里，原因有两条：

-   **毫秒级感知**：传统路由协议要靠 Hello 超时（OSPF 默认 40 秒、BGP 默认 180 秒）才发现邻居挂了；BFD 的默认发送间隔是 1000 毫秒、检测倍数 7，最坏 7 秒就能判定 down，而且可以调到 100 毫秒级别。
-   **它还能测质量**：SD-WAN 的 BFD 报文里携带丢包、时延、抖动的统计，控制器据此做应用感知路由（AAR）与 SLA 选路。传统 BFD 只做"活没活"的检测。

**表 7-2　BFD 默认参数（官方配置指南口径，以设备实际输出为准）**

| 参数 | 默认值 | 可调范围 | 含义与调优建议 |
| --- | --- | --- | --- |
| Hello 间隔 | 1000 毫秒 | 100 至 300000 毫秒 | 多久发一个 BFD Hello。调小更灵敏，但 CPU 与带宽开销上升 |
| 检测倍数（multiplier） | 7 | 1 至 60 | 连续丢失多少个 Hello 判定会话 down。判定时间 = 间隔 × 倍数 |
| AAR 轮询间隔 | 600000 毫秒 | — | 应用感知路由多久采集一次质量数据 |
| AAR 乘数 | 6 | — | 连续多少次超阈值才触发路径切换，避免抖动 |
| DSCP | 48 | — | BFD 报文在 Underlay 上的优先级标记，保证检测报文不被业务挤掉 |
| PMTUD | 默认开启 | — | 路径 MTU 发现，自动探测隧道可承载的最大包长 |
| 期望隧道 MTU | 1472 | — | 官方默认期望值；**有效 MTU 约 1468**，差值来自封装开销 |

> **MTU 是本实验最容易踩的坑**
>
> 业务包加上外层 IP、UDP、ESP、Label 之后会变大。官方默认期望隧道 MTU 是 1472、有效约 1468，**意味着一个 1500 字节的普通业务包在隧道里会被分片或丢弃**。PMTUD 默认开启会自动探测，但中间设备若把 ICMP 封死，PMTUD 就会失效，表现为"小包通、大包不通、网页打不开但 ping 正常"。排查这类问题用带 DF 位的大包 ping（`ping 10.2.2.1 size 1472 df-bit`，具体语法以设备为准）。

### 7.4 BFD 会话数量怎么算、颜色怎么配对 （补全）

每条数据面隧道对应一个 BFD 会话。会话数取决于**两端 TLOC 的个数**，与颜色是否相同无关：

-   本实验共 6 台 vEdge，每台通过 TLOC Extension 拥有 **2 个 TLOC**（mpls 与 public-internet），全网共 12 个 TLOC。
-   任意两台设备之间要建 **2 × 2 = 4 条隧道**，即 4 个 BFD 会话。
-   一台 vEdge 要与另外 5 台设备建隧道，所以**每台设备有 5 × 4 = 20 个 BFD 会话**，全网共 6 × 20 ÷ 2 = 60 条隧道。

> **颜色不同时也能建隧道**
>
> 数据面隧道**不要求两端颜色相同**。`show bfd sessions` 的输出里同时有 **SRC COLOR** 与 **DST COLOR** 两列，官方样例里就是 `blue` 对 `gold`。颜色是策略匹配与选路的依据，不是建隧道的条件；真正必须一致的是 **Encap**。

> **什么时候会主动减少隧道**
>
> 隧道数随设备数与 TLOC 数线性增长，规模大时是资源开销。可以通过策略限制哪些 TLOC 之间建隧道（例如 Hub-Spoke 场景下只允许 Spoke 与 Hub 建隧道），第 10 章讲策略时会回到这个话题。

### 7.5 验证命令与期望输出 （补全）

**查看 BFD 会话（列名按官方样例；实际列顺序以设备输出为准）**

```
vEdge11# show bfd sessions
SYSTEM IP   SITE ID  STATE  SRC COLOR        DST COLOR        SOURCE IP     DEST IP       PORT   ENCAP  DETECT MULT  TX INTERVAL  UPTIME      TRANSITIONS
10.1.255.112 1       up     public-internet  public-internet  10.1.12.1     202.5.12.2    12346  ipsec  7             1000         0:02:11:05  1
10.1.255.112 1       up     mpls             mpls             10.1.21.1     101.4.11.2    12386  ipsec  7             1000         0:02:11:02  1
10.2.255.121 2       up     mpls             mpls             101.4.11.2    101.4.21.2    12346  ipsec  7             1000         0:01:59:44  0
10.2.255.121 2       up     public-internet  mpls             10.1.12.1     101.4.21.2    12346  ipsec  7             1000         0:01:59:40  2
! 期望：STATE 全为 up；SRC COLOR 与 DST COLOR 可以不同；PORT 可能是 12346 也可能跳跃到 12386
```

> **逐列怎么读**
>
> **SYSTEM IP 与 SITE ID** 定位对端是谁、在哪个站点；**STATE** 是 up 还是 down，是最关键的一列；**SRC COLOR 与 DST COLOR** 告诉你这条隧道是本端哪个 TLOC 对对端哪个 TLOC；**SOURCE IP 与 DEST IP** 是隧道两端地址——注意 SOURCE 可能是**扩展链路地址**（如 `10.1.12.1`），说明这条隧道走的是 TLOC Extension；**PORT** 是实际使用的 UDP 端口，可能是 12346，也可能跳跃到 12386 等；**ENCAP** 是 ipsec 或 gre；**DETECT MULT 与 TX INTERVAL** 就是上一节的检测倍数与发送间隔；**UPTIME** 是会话已持续时间；**TRANSITIONS** 是会话状态翻转次数——**这一列持续增长说明隧道在反复 flap**，是排查链路抖动的第一线索。

**查看 IPsec 安全关联与隧道统计（vEdge 语法；cEdge 用 show sdwan 前缀）**

```
vEdge11# show ipsec ike sessions
! 期望：每个对端 TLOC 都有对应的 IKE 会话，状态为 up

vEdge11# show ipsec sa
! 期望：能看到 SPI、加密算法与认证算法，与对端一致

vEdge11# show bfd sessions detail
! 期望：能看到丢包、时延、抖动的统计值，用于 AAR 与 SLA 判断
```

**表 7-3　数据面常见故障对照**

| 现象 | 先查什么 | 常见原因 |
| --- | --- | --- |
| BFD 会话全 down | `show control local-properties` 看 TLOC 是否生成 | 隧道接口没开 `tunnel-interface`、没有 color 或 encap |
| 只有部分颜色 up | 从该颜色对应的地址 ping 对端公网地址 | 某条 WAN 路由不可达、ACL 拦截、MTU 被丢 |
| STATE 反复 up/down，TRANSITIONS 持续增长 | 链路质量与 MTU | 丢包、MTU 不足、端口跳跃被防火墙部分阻断 |
| BFD up 但业务不通 | 路由表与 VPN ID | 两端 VPN ID 不一致、Label 不匹配、业务网段重叠 |
| 小包通、大包不通 | 带 DF 的大包 ping | MTU 不足、PMTUD 被中间设备阻断 |
| 穿过 NAT 时隧道建不起来 | 抓包看 UDP 4500 是否到达 | NAT 映射超时、防火墙未放行 4500、对称 NAT 未被 vBond 探测到 |

本章小结

1.  封装六层：外层 IP（TLOC 公网地址）、UDP 4500（NAT 穿越）、ESP（加密）、Label（区分 VPN）、内层 IP 与 data（原始业务包）。
2.  UDP 4500 是 NAT-T 的产物；两端都在公网、没有 NAT 时可能不出现这一层，以抓包为准。
3.  隧道建立五步：拿到对端 TLOC → IPsec 协商 → BFD up → OMP 路由被解析安装 → 业务封装转发。
4.  BFD 默认 Hello 1000 毫秒、检测倍数 7、DSCP 48、PMTUD 开启，期望隧道 MTU 1472、有效约 1468。
5.  隧道数 = 两端 TLOC 数相乘；颜色不同也能建隧道，必须一致的是 Encap。
6.  `show bfd sessions` 里最关键的三列是 STATE、SOURCE IP（判断是否走扩展链路）、TRANSITIONS（判断是否 flap）。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：封装图里外层 IP 和内层 IP 的源目地址分别是什么？

外层 IP 的源目是两端 TLOC 的**公网地址**（Underlay 视角），内层 IP 的源目是**业务网段地址**（用户视角）。

**为什么：** 这是 Overlay 与 Underlay 解耦的物理体现：运营商只看得到外层头，不知道里面跑什么业务；业务侧只看得到内层头，不知道中间走了哪条隧道。

#### 问：为什么报文里会有一层 UDP 4500？什么时候不会出现？

UDP 4500 是 IPsec NAT-T 的约定：ESP 本身没有端口，过不了 NAT，所以套一层 UDP 让 NAT 能建立映射。两端都在公网、中间没有 NAT 时，这一层可能不出现。

**为什么：** NAT-T 是 IPsec 的标准做法（RFC 3948）。判断依据是抓包：如果外层是 `ip | esp | ...`，说明没有走 NAT-T；如果是 `ip | udp 4500 | esp | ...`，说明中间有 NAT。

#### 问：Label 这一层到底解决什么问题？没有它会怎样？

Label 在数据面区分 VPN：同一个隧道里可以同时跑 VPN 10 与 VPN 20 的流量，对端按标签把包送进对应的 Service VPN。

**为什么：** 如果没有标签，对端收到包后无法判断它属于哪个 VPN，只能靠内层地址猜——而不同 VPN 的地址是可以重叠的。标签由系统自动分配，无需手工规划，在 `show omp routes` 的 LABEL 列能看到。

#### 问：本实验 6 台 vEdge、每台 2 个 TLOC，一台设备上有多少个 BFD 会话？

每台设备要与另外 5 台建隧道，每对设备之间 2 × 2 = 4 条隧道，所以每台设备有 5 × 4 = 20 个 BFD 会话；全网共 60 条隧道。

**为什么：** 会话数只与两端 TLOC 个数有关，与颜色是否相同无关。规模变大时隧道数线性增长，需要用策略限制哪些 TLOC 之间建隧道。

#### 问：`show bfd sessions` 里 TRANSITIONS 列持续增长说明什么？

说明这条隧道在反复 up/down，也就是 flap。

**为什么：** 常见原因是链路丢包、MTU 不足（只丢大包但 BFD Hello 也受影响）、防火墙只放行了部分端口（端口跳跃时好时坏）。结合 SOURCE IP 判断是否走扩展链路，再对那条链路做质量测试。

#### 问：BFD 默认 Hello 1000 毫秒、倍数 7，最坏多久判定 down？调到 100 毫秒有什么代价？

最坏 7 秒判定 down。调到 100 毫秒后约 0.7 秒就能判定，但 CPU 与带宽开销上升，且对链路抖动更敏感。

**为什么：** 判定时间 = 发送间隔 × 检测倍数。调小能更快切换路径，但 BFD 报文数量增加十倍，在高丢包链路上可能误判。生产环境一般只在关键链路上调小。

#### 问："小包通、大包不通"最可能是什么原因？怎么验证？

最可能是隧道 MTU 不足：业务包加上封装后超过路径 MTU 被丢弃或分片。验证用带 DF 位的大包 ping，逐步调大包长找到临界值。

**为什么：** 官方默认期望隧道 MTU 1472、有效约 1468。PMTUD 默认开启能自动探测，但如果中间设备把 ICMP 封死，PMTUD 失效，就会出现"ping 正常但网页打不开"的典型现象。

## 08 控制面星型与数据面全互联

> **本章目标**
>
> 从"拓扑形态"的角度重新读一遍 P9 那张手绘图；算清控制面星型与数据面全互联在规模上的差别；彻底回答课堂留白"红色路径由什么策略选出来"；掌握控制器宕机时各平面的表现，以及 `max-control-connections` 与 `controller-group` 这两个冗余参数怎么用。

### 8.1 P9 手绘图的三层信息 （课堂笔记 P9）

第 1 章已经按"连线类型"解读过这张图。这里换一个角度：把图上的三种连线看成**三张叠加在同一个物理网络上的逻辑网**。

**表 8-1　P9 手绘图上的三张逻辑网**

| 图上的连线 | 对应的网 | 谁和谁连 | 由谁决定 |
| --- | --- | --- | --- |
| 蓝色线 | 控制面网 | 每个黑色方块连到本区域的蓝色圆圈 S（vSmart），部分蓝线跨区域连到别的 S | 设备配置里的 vBond 地址与控制器列表，自动建立 |
| 橙色细线 | 数据面网 | 所有黑色方块两两相连 | OMP 把 TLOC 通告给全网后，两端自动协商建立 |
| 红色粗线 | 策略选中的实际路径 | 从青色区域的红色方块经紫色区域到绿色区域的红色方块，并连到 S | OMP 选路 + 中心策略 + 本地策略共同决定 |

> **三张网的关系**
>
> **控制面网决定"有哪些路可选"，数据面网提供"所有可能的隧道"，策略网决定"实际走哪一条"**。图上红色粗线只有一条，但橙色细线有很多条——这正是 SD-WAN 的核心价值：**全互联提供可能性，策略决定选择**。理解了这一点，后面第 9、10 章讲模板与策略时才不会觉得抽象。

### 8.2 为什么控制面必须是星型：算一笔规模账 （补全）

课堂只画了"蓝线连到 S"，没有解释为什么不能像橙线那样两两相连。用数字说话：

**表 8-2　控制面两种拓扑的会话数量对比**

| Edge 数量 | 星型（每台连控制器） | 全互联（两两建会话） | 差距 |
| --- | --- | --- | --- |
| 6 台（本实验） | 6 条控制连接 | 6 × 5 ÷ 2 = 15 条 | 2.5 倍 |
| 100 台 | 100 条 | 100 × 99 ÷ 2 = 4950 条 | 约 50 倍 |
| 1000 台 | 1000 条 | 1000 × 999 ÷ 2 = 499500 条 | 约 500 倍 |

差距是平方级的。更重要的是**路由计算的一致性**：如果 Edge 之间互相通告路由，每台设备都要独立计算全网路由，策略要逐台下发，任何一台配置不一致就会出现流量黑洞。星型结构把路由计算与策略决策集中到 vSmart，**全网只有一个"大脑"**，策略只需定义一次、激活一次。

> **但数据面为什么反而要全互联**
>
> 因为数据面承载的是**真实业务流量**，它关心的是路径长度与带宽，而不是会话数量。如果数据面也做成星型，所有业务都要绕行中心节点：既浪费带宽、时延变高，又让中心节点成为单点与瓶颈。所以两张面的拓扑形态必然不同——**控制面要集中，数据面要直连**。

### 8.3 数据面全互联的代价与什么时候要收敛 （补全）

全互联不是没有代价的。按第 7 章的算法，隧道数 = 每对设备的 TLOC 数相乘：

**表 8-3　隧道数量随规模增长（假设每台设备 2 个 TLOC）**

| Edge 数量 | 设备对数 | 隧道总数 | 每台设备的会话数 |
| --- | --- | --- | --- |
| 6 | 15 | 60 | 20 |
| 50 | 1225 | 4900 | 196 |
| 200 | 19900 | 79600 | 796 |

每台设备要维护的 BFD 会话数随规模线性增长，到几百个时 CPU 与内存开销就不可忽视了。因此生产设计里有三种常见收敛方式：

-   **Hub-Spoke**：分支只与总部建隧道，分支之间不直接建。隧道数从平方级降到线性级，代价是分支互访要绕总部（第 10 章）。
-   **分区域 / 多域**：按区域划分 OMP 域，域内全互联、域间只与边界设备建隧道。
-   **按需建隧道**：通过策略限制只有需要互访的站点之间才建隧道。

> **课堂图上为什么画成全互联**
>
> 本实验只有 6 台设备，全互联最简单，也最能体现"Overlay 任意两点可达"。**不要把实验拓扑直接搬到生产**：真实网络里超过几十个站点就要考虑收敛方案，否则 BFD 会话与 IPsec SA 会吃掉大量资源。

### 8.4 回答课堂留白：红色路径到底由什么选出来 （补全）

P9 图上画了一条红色粗线，但没写它按什么策略选出来。答案是**三层决策依次生效**，缺一不可：

**表 8-4　路径决策的三个层次**

| 层次 | 在哪做 | 决定什么 | 对应章节 |
| --- | --- | --- | --- |
| ① OMP 选路 | vSmart 下发 + Edge 本地再选 | 哪些 route-TLOC 元组进入路由表（可以多条） | 第 6 章 |
| ② 中心策略（控制策略） | vSmart 上定义并激活 | 改写 OMP 路由的下一跳、过滤路由、限制哪些 TLOC 之间建隧道 | 第 10 章 |
| ③ 本地策略与数据策略 | Edge 本地 | 在已安装的多条路由之间，按应用、源目、颜色、质量选具体走哪条隧道 | 第 10 章 |

**图 8-1　一个业务包从源到目的经过的三次决策**

```mermaid
flowchart LR
  P["业务包<br/>源 Site-1 目的 Site-3"] --> A["① OMP 选路<br/>决定候选 TLOC 集合"]
  A --> B["② 中心策略<br/>改下一跳或过滤"]
  B --> C["③ 本地与数据策略<br/>按应用与质量选隧道"]
  C --> D["封装转发<br/>走红色路径"]
```

三层的关系是"逐层收窄"：OMP 给出候选集合，中心策略在控制面收窄或改写，本地策略在数据面做最终选择。任何一层配置变化都会改变红色路径。

> **用一句话记住三层的分工**
>
> **OMP 说"有哪些路能走"，中心策略说"允许走哪些路、下一跳指向谁"，本地策略说"这个包具体走哪条"**。P9 那条红色粗线就是这三层共同作用的结果。图上红线的两端标了 **1** 与 **2**，那是源与目的；中间经过紫色区域的红色方块，说明这条路径**经过了某个中间站点**——这正是 Hub-Spoke 或服务链场景的典型画法。

### 8.5 控制器宕机时各平面的表现 （补全）

课堂没有写"控制器挂了会怎样"，这是面试与排错的高频问题。三类控制器的影响完全不同：

**表 8-5　控制器故障对各平面的影响**

| 故障设备 | 数据面 | 控制面 | 管理面 | 恢复方式 |
| --- | --- | --- | --- | --- |
| **vSmart 宕机** | 已建立的隧道与 BFD 不受影响，业务继续转发 | OMP 会话断开；Edge 保留已有路由，**graceful restart 期间标为 STALE 并保留至定时器到期**；新路由与策略下不来 | 不受影响 | Edge 自动连到另一台 vSmart（默认最多连 2 台） |
| **vManage 宕机** | 不受影响 | 不受影响 | 无法下发配置、无法查看监控、无法激活新策略 | 恢复 vManage 后自动重连，配置变更需重新推送 |
| **vBond 宕机** | 不受影响 | 已入网设备不受影响 | 不受影响 | **新设备无法入网**；恢复后新设备正常入网 |
| 全部控制器宕机 | 业务在 graceful restart 定时器内继续转发 | 路由不再更新，新站点不可达 | 不可用 | 控制器恢复后 OMP 重新收敛 |

> **graceful restart 是"业务不中断"的关键**
>
> OMP 默认开启 graceful restart，`graceful-restart-timer` 默认 **43200 秒（12 小时）**。控制连接中断期间，Edge 把已有 OMP 路由标记为 STALE 并继续使用，直到定时器到期才删除。这段时间里**已建立的业务不受影响**——这就是"控制面与数据面分离"的实际收益。注意该定时器是**对端驱动**的：Edge 等的是 vSmart 上配的值，vSmart 等的是 Edge 上配的值。

> **但别把它当成万能保险**
>
> graceful restart 只保护**已有路由**。这段时间里：新增站点不可达、链路质量变化无法重新选路、中心策略无法更新、证书过期无法续期。所以控制器必须多台部署，Edge 默认连 2 台 vSmart。

### 8.6 冗余参数：max-control-connections 与 controller-group （补全）

**表 8-6　控制连接冗余相关参数**

| 参数 | 默认值 | 含义 | 怎么用 |
| --- | --- | --- | --- |
| `max-control-connections` | 2 | 本机最多同时建立几条到 vSmart 的控制连接 | 有 3 台以上 vSmart 时，可调大以获得更多冗余；调大后 OMP 路由数也会增加 |
| `controller-group-id` | 0 | 控制器所属的组编号 | 在 vSmart 上配置，标识它属于哪一组 |
| `controller-group-list` | 无 | Edge 优先连接哪些组的控制器 | 多控制器部署时控制"这台 Edge 连哪几台 vSmart"，实现就近接入与负载分担 |
| `max-omp-sessions` | — | 本机最多建立几条 OMP 会话 | 以设备实际输出为准 |

> **实验提示**
>
> 本实验只有 1 台 vSmart，所以 `max-control-connections` 设成 2 也只会连上 1 条。验证方式：`show control connections` 数 vsmart 类型的行数。做冗余实验时需要部署第二台 vSmart，并注意**两台 vSmart 之间会自动建立 OMP 会话互相同步路由**（官方选路顺序里"vSmart 上优先 Edge 来源"那一步就是为这种场景准备的）。

### 8.7 验证命令与期望输出 （补全）

**确认控制面星型与数据面全互联（示意输出）**

```
! 控制面：期望只有 vsmart vmanage vbond 三类邻居，STATE 为 up
vEdge11# show control connections
PEER     PEER  PEER          SITE  DOMAIN  PEER PRIVATE  PORT   PEER PUBLIC   PORT   LOCAL COLOR      STATE
TYPE     PROT  SYSTEM IP     ID    ID      IP                  IP
vsmart   dtls  10.1.255.103  100   1       202.100.1.103 12346 202.100.1.103 12346  mpls            up
vbond    dtls  0.0.0.0       0     0       202.100.1.102 12346 202.100.1.102 12346  mpls            up
vmanage  dtls  10.1.255.101  100   0       202.100.1.101 12346 202.100.1.101 12346  mpls            up

! 数据面：期望对端是全部 5 台设备 × 4 条隧道 = 20 个会话，STATE 为 up
vEdge11# show bfd sessions | count up
20

! OMP：期望 R-I-S 三列都有数值，Received 与 Installed 不为 0
vEdge11# show omp peers
PEER             TYPE    DOMAIN ID    SITE ID    STATE    UPTIME      R-I-S
10.1.255.103     vsmart  1            100        up       0:03:12:41  24/8/4
```

> **用这三个命令判断"两张面是否健康"**
>
> `show control connections` 看控制面星型是否完整（三类邻居齐全且 up）；`show bfd sessions` 数行数看数据面全互联是否到位（本实验应为 20）；`show omp peers` 看 R-I-S 三列判断路由收发是否正常。**三个命令分别对应 P9 图上的蓝线、橙线与 S 圆圈**，合起来就是整张图的运行状态。

本章小结

1.  P9 图上是三张叠加的逻辑网：蓝线是控制面星型、橙线是数据面全互联、红粗线是策略选中的实际路径。
2.  控制面必须星型：会话数是线性而非平方级，且全网只有一个路由计算与策略决策中心。
3.  数据面必须直连：业务关心路径长度与带宽；规模大时用 Hub-Spoke、分区域、按需建隧道收敛。
4.  红色路径由三层决定：OMP 选路给候选集合，中心策略改写或过滤，本地与数据策略做最终选择。
5.  vSmart 宕机不影响已建立的隧道；graceful restart 默认保留 STALE 路由 43200 秒，且该定时器由对端驱动。
6.  `max-control-connections` 默认 2；多控制器时用 `controller-group-id` 与 `controller-group-list` 控制接入哪几台。
7.  验证三件套：`show control connections`、`show bfd sessions`、`show omp peers`，分别对应图上的蓝线、橙线与 S。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：为什么控制面不能做成全互联，而数据面可以？

控制面会话数按平方级增长（1000 台设备约 50 万条），且全网需要统一的路由计算与策略决策；数据面承载真实业务，关心路径长度与带宽，必须直连。

**为什么：** 两张面的需求相反：控制面要"集中"，数据面要"最短路径"。星型控制面让策略只定义一次、激活一次；全互联数据面让业务不绕行中心节点，中心也不会成为瓶颈与单点。

#### 问：P9 图上那条红色粗线是怎么选出来的？

由三层决策共同决定：OMP 选路给出候选的 route-TLOC 集合，中心策略在控制面改写下一跳或过滤，本地策略与数据策略在数据面按应用、源目、颜色、质量选具体隧道。

**为什么：** 课堂没写这一点，是本笔记补上的。理解三层的分工很重要：排查"流量走错了路"时，要先判断问题出在哪一层——路由表里就没有这条路径是 OMP 或中心策略的问题，路由表里有但包走了另一条是本地策略的问题。

#### 问：vSmart 整机宕机，站点之间的业务会立刻断吗？会持续多久？

不会立刻断。已建立的 IPsec 隧道与 BFD 会话是 Edge 之间的直连，不经过 vSmart；OMP 默认开启 graceful restart，Edge 把已有路由标为 STALE 并继续使用，默认保留 43200 秒。

**为什么：** 但这段时间里新站点不可达、无法重新选路、策略无法更新。所以控制器必须多台部署，Edge 默认连 2 台 vSmart。注意 graceful restart 定时器由对端驱动，Edge 等的是 vSmart 上配的值。

#### 问：vBond 宕机对现网业务有什么影响？

对已入网设备没有影响；**新设备无法入网**，因为它开机时不知道 vSmart 与 vManage 的地址，必须先问 vBond。

**为什么：** vBond 是"目录服务 + 认证入口"，还负责 NAT 探测。它不参与路由计算也不转发业务，所以宕机只影响新设备上线。这也是 vBond 通常不需要很高规格的原因。

#### 问：本实验每台 vEdge 应该有多少个 BFD 会话？怎么验证数据面全互联是否到位？

每台设备与另外 5 台各建 2 × 2 = 4 条隧道，共 20 个 BFD 会话。用 `show bfd sessions` 数 up 的行数验证。

**为什么：** 会话数由两端 TLOC 个数相乘决定，与颜色是否相同无关。如果数量少于 20，说明有 TLOC 没生成（扩展链路配错）或某些隧道没建起来（路由不可达、MTU、ACL）。

#### 问：`max-control-connections` 默认是 2，本实验只有 1 台 vSmart，会看到几条控制连接？

只会看到 1 条 vsmart 连接，因为只有 1 台可连。

**为什么：** 该参数是上限而不是目标值。多控制器部署时调大它可以获得更多冗余，但同时 OMP 路由数量也会增加（每台 vSmart 都会下发一遍），需要权衡控制面开销。配合 `controller-group-list` 可以让不同 Edge 连接不同的控制器组。

## 09 模板体系与参数三态

> **本章目标**
>
> 把 P10 与 P11 讲到的四种模板理成体系，说清"总装与零件"的关系；理解 Global、Device Specific、Default 三个参数状态分别在什么场景用；看懂课堂那个 JSON 键值对例子；能对照 vEdge Feature Template 的结构图说出每一块对应设备的哪段配置；知道模板从定义到落地的完整流程与验证方法。

### 9.1 四种模板：总装与零件 （课堂笔记 P10）

P10 中左列出了四种模板名称，中右写了三句关系：**"配置模板"：通用配置**、**设备配置：通用配置 + 个性配置**、**Device Template：总装、Feature Template：零件**。把这三句和四个名词对上号，模板体系就清楚了：

**表 9-1　四种模板的定位**

| 模板类型 | 课堂定位 | 解决什么问题 | 什么时候用 |
| --- | --- | --- | --- |
| **Feature Template**（功能模板） | 零件 | 描述**一块功能**的完整配置，例如 System、AAA、VPN 0 的某个接口、BGP、OSPF | 所有场景的基础。一块功能一个模板，可以被多个设备模板复用 |
| **Device Template**（设备模板） | 总装 | 把若干功能模板组装成**一台设备的完整配置** | 同型号、同角色的设备共用一个设备模板 |
| **From Feature Template** | 通过打包功能模板 | 设备模板的一种构建方式：**由功能模板打包而成** | 绝大多数场景都选这种，可维护性最好 |
| **CLI Template**（命令模板） | 命令模板 | 直接写**命令行文本**，不做结构化拆分 | 迁移老设备配置、或功能模板不支持的特殊配置 |

> **用一句话记住整个体系**
>
> **Feature Template 是零件，Device Template 是总装，设备配置 = 总装渲染后的通用配置 + 每台设备自己的个性配置**。"个性配置"从哪来？来自下文的 Device Specific 变量。所以"模板"本身不直接等于某台设备的配置，**它是一份带变量槽位的配置蓝图**。

**图 9-1　模板如何变成一台设备的配置**

```mermaid
flowchart LR
  F1["Feature Template<br/>System"] --> D["Device Template<br/>总装"]
  F2["Feature Template<br/>AAA"] --> D
  F3["Feature Template<br/>VPN 0 接口"] --> D
  F4["Feature Template<br/>VPN 10 接口"] --> D
  D --> R["渲染<br/>填入设备变量"]
  V["设备变量<br/>System IP Site ID 地址"] --> R
  R --> C["该设备的最终配置<br/>通过 NETCONF 下发"]
```

同一个设备模板可以关联给多台设备，差异全部由变量提供。这就是"改一处、影响全网"与"每台设备只填自己的值"能同时成立的原因。

> **CLI 模板是把双刃剑**
>
> CLI 模板写起来最快，但**它绕过了结构化校验**：写错命令不会在 vManage 上报错，而是下发到设备后才失败；而且它无法用变量做细粒度控制（只能整体替换）。建议只在功能模板确实不支持时才用，并且**在 CLI 模板里尽量不用全局常量**，否则所有设备会被写成同一个值。

### 9.2 vManage 的模板结构长什么样 （课堂笔记 P10）

P10 下中列出了 vManage 的模板结构（注意这是**控制器自己的配置结构**，不是 vEdge 的）：

**P10 的 vManage 模板结构（课堂原文）**

```
vManage:
  System
  AAA
  VPN 0
    Interface eth1
  VPN 512
    Interface eth0
```

逐块解读：

-   **System**：设备身份相关参数——System IP、Site ID、Organization Name、控制器地址等。vManage 自己的 System IP 是 `10.1.255.101`。
-   **AAA**：本地用户、认证与授权方式。第 3 章讲证书时提到过，控制器之间靠证书互相识别，管理用户靠 AAA。
-   **VPN 0**：传输 VPN，`eth1` 接业务控制网 `202.100.1.0/24`（本实验中 vManage 的 `eth1` 是 `.101`）。控制连接从这条接口出去。
-   **VPN 512**：带外管理 VPN，`eth0` 接带外管理网。

> **控制器与 Edge 的模板结构几乎一样**
>
> 控制器和 vEdge 都用同一套 VPN 模型（VPN 0 传输、VPN 512 管理），只是控制器没有 Service VPN、也没有 TLOC Extension 接口。**这意味着你学过的 VPN 0 / VPN 512 知识可以直接用在控制器上**，排错时也按同一套思路：控制连接走 VPN 0，SSH 登录走 VPN 512。

### 9.3 参数三态：Global、Device Specific、Default （课堂笔记 P10、P11）

P10 底部与 P11 顶部是同一张三行表，这是模板体系里最实用的一张表：

**表 9-2　模板参数的三个状态（P10 原文 + 解读）**

| 状态 | 课堂原文 | 含义 | 典型例子 | 用错会怎样 |
| --- | --- | --- | --- | --- |
| **Global** | 只要关联这个模板，就使用相同的值（常量） | 所有设备共用同一个固定值 | Organization Name、Domain ID、OSPF 进程号、BFD 参数 | 把 System IP 设成 Global → 所有设备 System IP 相同，**全网身份冲突** |
| **Device Specific** | 每台设备可以使用不同的值（变量） | 模板里只留一个变量名，每台设备各自填值 | System IP、Site ID、接口 IP 地址、主机名 | 该用变量却用常量 → 每台设备要各做一个模板，失去模板的意义 |
| **Default** | 不配置，使用缺省值（默认） | 这一项不写入配置，由设备默认值生效 | 不需要改的协议参数、不需要的可选功能 | 该用 Default 却填了值 → 配置冗余，升级后可能与新默认值冲突 |

> **判断某个参数该用哪种状态的两个问题**
>
> 第一问：**全网所有设备这个值都一样吗？**一样用 Global，不一样用 Device Specific。第二问：**不改它会不会有问题？**不会就用 Default。举个具体例子：Organization Name 必须全网一致且与证书匹配 → Global；System IP 每台不同 → Device Specific；某个接口的 MTU 你没打算改 → Default。**把变量留给真正会变的参数，是模板设计的基本功**。

> **最容易犯的错：把地址类参数设成 Global**
>
> System IP、Site ID、接口 IP、主机名这四类参数**必须是 Device Specific**。一旦误设成 Global，所有设备拿到同一个值，最直接的后果是 System IP 冲突导致控制连接反复重建（`show control connections-history` 里会出现 `DISTLOC` 或 `SYSIPCHNG`）。下发后如果发现全网设备身份相同，先回滚模板再逐台修正，**不要在设备上手工改 System IP**——手工改会被下一次模板推送覆盖。

### 9.4 Key、Value 与 Key Value Pair （课堂笔记 P11）

P11 上部写了三行：**Key：键**、**Value：值**、**Key Value Pair：键值对**，紧接着给了一个 JSON 例子：

**P11 的键值对示例（课堂原文）**

```
{Interface Name : "GigabitEthernet0/0", IPv4 Address : "192.168.1.1/24", Interface Status : "no shutdown"}
```

**表 9-3　逐项解读这个键值对示例**

| Key（键） | Value（值） | 对应到设备配置的哪一行 | 该用哪种参数状态 |
| --- | --- | --- | --- |
| Interface Name | `GigabitEthernet0/0` | 接口名，决定配置写进哪个接口 | Device Specific（不同设备接口名可能不同） |
| IPv4 Address | `192.168.1.1/24` | `ip address 192.168.1.1/24` | Device Specific（每台设备地址不同） |
| Interface Status | `no shutdown` | `no shutdown` | Global（所有设备都要启用） |

> **键值对是模板的"最小单位"**
>
> 模板里的每一个可配置项都是一个键值对：**键是字段名，值是要写进配置的内容**。所以"接口名称 + 地址 + 状态"这三个键值对合起来，就渲染出设备上的一段接口配置。理解了这一点，vManage 界面上的各种输入框就都不可怕了——它们本质上都只是键值对的编辑器。

> **注意 Interface Status 的值是一个字符串**
>
> 示例里写的是 `"no shutdown"` 而不是布尔值 true/false。**这说明模板渲染是"按值原样写入配置"**，不做语义转换。好处是直观，坏处是**写错了不会报错**：把 `no shutdown` 写成 `shutdown`，模板校验照样通过，下发后接口直接 down。**下发前务必核对变量值**。

### 9.5 vEdge Feature Template 的完整结构 （课堂笔记 P11）

P11 右侧列出了 vEdge 的功能模板结构，其中两个接口被**青色高亮**、一个被**绿色高亮**。原样列出：

**P11 的 vEdge Feature Template 结构（课堂原文）**

```
vEdge Feature Template:
  System
  AAA
  VPN 0
    Interface ge0/2
    Interface INET Tunnel          ! 青色高亮
    Interface MPLS Tunnel          ! 青色高亮
    Interface TLOC-Extension       ! 绿色高亮
  BGP
  VPN 512
    Interface eth0
  VPN 10
    Interface ge0/1
  OSPF
```

逐块对应到本实验 vEdge11 的实际配置：

**表 9-4　功能模板结构与本实验 vEdge11 的对应关系**

| 模板块 | 对应设备配置 | 本实验里的具体内容 | 备注 |
| --- | --- | --- | --- |
| System | `system` 段 | `system-ip 10.1.255.111`、`site-id 1`、`organization-name`、`vbond 202.100.1.102` | 入网前提（第 3 章） |
| AAA | `aaa` 段 | 本地用户与认证方式 | 与 AAA 课程内容一致 |
| VPN 0 → Interface ge0/2 | VPN 0 下的扩展子接口 | `ge0/2.12` 与 `ge0/2.21`，配 `tloc-extension` | TLOC Extension 专用（第 4 章） |
| VPN 0 → Interface INET Tunnel | Internet 侧隧道接口 | 借用对端 Internet 的那个 TLOC（`public-internet`） | **青色高亮**：模板里把它单独命名，说明两种颜色各用一个模板 |
| VPN 0 → Interface MPLS Tunnel | MPLS 侧隧道接口 | `ge0/0`，`color mpls` | **青色高亮**：与 INET 成对，便于分别做模板 |
| VPN 0 → Interface TLOC-Extension | 扩展链路模板 | 扩展子接口的通用部分（MTU、tloc-extension 指向） | **绿色高亮**：它与前两个不同，是"跨颜色的共用部分" |
| BGP | `router bgp` 段 | 本实验未使用（若站点与运营商跑 BGP 则需要） | 模板里有但可以留空 |
| VPN 512 → Interface eth0 | 带外管理口 | `eth0 172.18.6.111/24` | 管理用（第 2 章） |
| VPN 10 → Interface ge0/1 | 业务网接口 | `ge0/1 10.1.1.252/24` | Service VPN（第 2 章） |
| OSPF | `router ospf` 段 | 站点内与 R1 跑 OSPF | 第 11、12 章 |

> **为什么把隧道接口拆成三个模板**
>
> 课堂用青色与绿色高亮这三行，是在提示**模板的拆分粒度**：MPLS 隧道与 Internet 隧道颜色不同、参数不同，所以各用一个功能模板；TLOC Extension 是另一类配置（扩展子接口 + `tloc-extension`），单独一个模板。**拆得越合理，被复用的机会越多**：本实验 6 台 vEdge 中，所有末位为 1 的设备可以共用 MPLS Tunnel 模板，末位为 2 的共用 INET Tunnel 模板，只有地址变量不同。

> **实验提示**
>
> 做模板实验时建议**先只做一个功能模板（例如 System）并关联一台设备**，确认下发成功、控制连接没断，再逐步加其他模板。一次性把所有模板做完再推送，一旦配置有误，可能导致设备失联——**此时只能靠 VPN 512 带外管理网救回**（第 2 章讲过它的价值）。

### 9.6 模板从定义到落地：流程与验证 （补全）

课堂只写了模板的结构，没有写"怎么把它推到设备上"。完整流程：

1.  **定义功能模板**：在 vManage 上按功能块创建，逐项填键值对，需要差异化的项选 Device Specific。
2.  **组装设备模板**：新建 Device Template，选择 From Feature Template，把功能模板拖进去。
3.  **关联设备**：把设备模板关联给具体设备，此时 vManage 会要求填写所有 Device Specific 变量的值。
4.  **推送配置**：vManage 通过 **NETCONF**（跑在 DTLS/TLS 控制连接里）把渲染后的配置推给设备。
5.  **设备生效**：设备应用配置后，可能触发 TLOC 重建、控制连接重建（例如改了 System IP 或 color）。

**验证模板是否下发成功（vEdge 语法；cEdge 用 show sdwan running-config）**

```
! 期望：能看到模板渲染后的完整配置，变量位置是本设备的实际值
vEdge11# show running-config

! 期望：system-ip 与 site-id 是本设备独有值，不是别的设备的值
vEdge11# show running-config system
system
 host-name vEdge11
 system-ip 10.1.255.111
 site-id 1
 organization-name vIPtela Inc Regression
 vbond 202.100.1.102
!

! 期望：推送后控制连接仍然全部 up，没有出现 DISTLOC 或 SYSIPCHNG
vEdge11# show control connections
vEdge11# show control connections-history
```

**表 9-5　模板下发常见问题**

| 现象 | 可能原因 | 怎么确认 |
| --- | --- | --- |
| 推送后设备失联 | 变量值填错（地址、管理网关、隧道参数） | 从 VPN 512 带外网 SSH 上去看 `show running-config` |
| 所有设备 System IP 相同 | System IP 被误设成 Global | `show running-config system` 对比两台设备 |
| 配置没生效 | 模板没关联到设备，或推送失败 | 在 vManage 上看设备配置状态与失败原因 |
| 改了模板但设备没变 | 模板改了但没有重新推送 | 对比 vManage 上的模板版本与设备实际配置 |
| 接口状态异常 | Interface Status 的值写成了 `shutdown` | `show interface` 看接口是否 administratively down |

本章小结

1.  四种模板：Feature Template 是零件，Device Template 是总装，From Feature Template 是总装的构建方式，CLI Template 直接写命令行。
2.  设备配置 = 模板渲染后的通用配置 + 每台设备的个性配置，个性配置来自 Device Specific 变量。
3.  参数三态：Global 全网同值、Device Specific 每台不同、Default 不配置用缺省值；System IP、Site ID、接口地址必须是 Device Specific。
4.  键值对是模板的最小单位：键是字段名，值原样写入配置，写错不会报错。
5.  vEdge 功能模板结构里，INET Tunnel 与 MPLS Tunnel 按颜色分开，TLOC Extension 单独成块，便于 6 台设备复用。
6.  下发走 NETCONF；验证看 `show running-config` 与 `show control connections-history`。

### 本章自测

*先自己作答，再展开看解析。*

#### 问："Device Template 是总装、Feature Template 是零件"，这句话怎么理解？

Feature Template 描述一块功能的完整配置（System、AAA、某个 VPN 的某个接口等），Device Template 把若干功能模板组装成一台设备的完整配置。

**为什么：** 这样拆的好处是复用：同一个功能模板可以被多个设备模板引用，改一处零件，所有引用它的总装都会变。设备模板本身并不等于某台设备的配置，它还要填入变量才渲染成最终配置。

#### 问：System IP 该用哪种参数状态？设错了会有什么现象？

必须是 Device Specific。误设成 Global 会导致所有设备拿到同一个 System IP，全网身份冲突，控制连接反复重建。

**为什么：** System IP 是 Overlay 里的设备身份，也是 TLOC 三元组的组成部分。冲突时 `show control connections-history` 里会出现 `DISTLOC` 或 `SYSIPCHNG`。修正方式是回滚模板再逐台下发，**不要在设备上手工改**，因为会被下一次推送覆盖。

#### 问：什么参数适合用 Default？用 Default 有什么好处？

不需要改的可选参数适合用 Default，例如某个协议的默认定时器、不需要的功能。

**为什么：** 用 Default 的好处是配置干净、升级后能与新默认值保持一致。如果明明不需要改却显式填了值，配置会冗余，软件升级后默认值变化时你的显式值反而会挡住新行为。

#### 问：课堂 JSON 例子里 Interface Status 的值是 `"no shutdown"`，这说明模板渲染是怎么工作的？有什么风险？

说明模板渲染是"按值原样写入配置"，不做语义转换。风险是写错不会报错：把 `no shutdown` 写成 `shutdown`，模板校验照样通过，下发后接口直接 down。

**为什么：** 所以下发前必须逐项核对变量值。这也是"先做一个模板、关联一台设备验证"这种做法的原因。

#### 问：为什么 vEdge 的 VPN 0 里要把 INET Tunnel、MPLS Tunnel、TLOC-Extension 拆成三个功能模板？

因为三者参数不同、复用范围不同：两条隧道颜色不同所以各用一个模板，TLOC Extension 是跨颜色的共用部分单独成块。

**为什么：** 本实验 6 台 vEdge 中，末位为 1 的设备共用 MPLS Tunnel 模板、末位为 2 的共用 INET Tunnel 模板，只有地址变量不同。拆得越合理，复用机会越多，模板总数越少。

#### 问：CLI 模板和功能模板各适合什么场景？为什么不推荐大量使用 CLI 模板？

CLI 模板适合迁移老配置或功能模板不支持的特殊配置。不推荐大量使用，因为它绕过结构化校验，错误只在设备上暴露，且无法用变量做细粒度控制。

**为什么：** 功能模板有字段校验、默认值与变量能力，可维护性更好。CLI 模板写错命令不会在 vManage 报错，而是下发后才失败；且它容易把全局常量写死，导致所有设备被写成同一个值。

#### 问：模板推送后设备失联了，怎么救？

通过 VPN 512 带外管理网（`eth0`，本实验是 `172.18.6.0/24`）SSH 登录设备，查看 `show running-config` 找出错误的变量值并修正。

**为什么：** 这正是 VPN 512 独立存在的价值：Overlay 与控制连接故障时仍能登录设备。如果带外也不通，就只能靠控制台线或重装。所以做模板实验时，务必先确认带外管理网可用。

## 10 策略：中心策略与本地策略

> **本章目标**
>
> 把 P11 与 P12 写到的两套"三步"策略流程讲清楚，说明每一步为什么不能省；说清中心策略与本地策略在部署位置、影响范围、落地方式上的差别；彻底回答课堂留白"Hub-Spoke 场景下 OMP 下一跳怎么改"；掌握策略落地后的验证方法。

### 10.1 SD-WAN 的策略分两类 （课堂笔记 P11）

P11 底部只有两行定义：**中心策略：部署在 vSmart 上，影响整个 SD-WAN 拓扑**；P12 接着写**本地策略：部署在 Edge 本地，只影响单个 Edge**。这两句话是本章的骨架，补全成对照表：

**表 10-1　中心策略与本地策略对比**

| 维度 | 中心策略 | 本地策略 |
| --- | --- | --- |
| 部署位置 | vSmart 控制器 | Edge 设备本地 |
| 影响范围 | 整个 SD-WAN 拓扑（可按站点、VPN 限定） | 只影响本台 Edge |
| 作用对象 | **控制面**：OMP 路由与 TLOC（改下一跳、过滤、限制建隧道） | **数据面与本机路由**：本地路由策略、本地数据策略（ACL 类的流量处理） |
| 落地方式 | 在 vManage 上定义 → 在 vSmart 上激活，vSmart 通过 OMP 下发给 Edge | 在 vManage 上定义 → 关联到 Device Template → 在 Feature Template 里调用 |
| 典型用途 | Hub-Spoke 拓扑、路由过滤、下一跳改写、全网应用感知路由 | 单台设备的特殊路由需求、本地 ACL、单站点的流量处理 |
| 生效时机 | 激活后随 OMP 路由下发，Edge 收到即生效 | 随模板推送生效 |

> **一句话记住区别**
>
> **中心策略改的是"路由本身"（在控制面，影响全网怎么选路），本地策略改的是"这台设备怎么处理流量"（在数据面，只影响自己）**。要实现"全网流量都绕总部"用中心策略；要实现"这台设备禁止访问某个网段"用本地策略。

### 10.2 中心策略三步 （课堂笔记 P11、P12）

P11 底部与 P12 顶部连起来是完整的三步：

**中心策略三步（课堂原文）**

```
中心策略：部署在 vSmart 上，影响整个 SD-WAN 拓扑
  Step 1：将 vSmart 纳管，通过 vManage 推送配置模板
  Step 2：定义一套中心策略
  Step 3：在 vSmart 上激活中心策略
```

逐步解释"为什么必须是这三步"：

**表 10-2　中心策略三步的含义**

| 步骤 | 做什么 | 为什么不能省 |
| --- | --- | --- |
| Step 1：纳管 vSmart 并推送模板 | 让 vSmart 本身先被 vManage 管理，拿到基础配置（System、AAA、VPN 0 等） | vSmart 没被纳管就无法接收策略，也无法与 Edge 建立 OMP 会话。**策略是下发给"已被纳管的 vSmart"的** |
| Step 2：定义中心策略 | 在 vManage 上创建策略、填写列表（站点、VPN、TLOC、前缀）与规则 | 策略定义只是"写在纸上"，不激活就不生效。定义与激活分开，是为了让多套策略可以预先准备好、按需切换 |
| Step 3：在 vSmart 上激活 | 把定义好的策略应用到 vSmart，vSmart 随 OMP 下发给 Edge | **激活才生效**。一条策略可以定义多份、只激活一份，实现策略版本管理与灰度 |

> **策略定义与激活分离的工程意义**
>
> 这是 SD-WAN 运维里最重要的习惯：**先定义、验证、再激活**。因为中心策略一旦激活，会立刻影响全网选路；如果写错（例如把不该过滤的路由过滤掉），可能导致大面积业务中断。建议做法是**先用少量站点做试点，激活后观察 `show omp routes`，确认无误再扩大范围**。

> **中心策略的常见构件**
>
> 定义中心策略时通常要先建"列表"再写"规则"。常见列表包括**站点列表、VPN 列表、TLOC 列表、前缀列表**；常见策略包括**控制策略**（改下一跳、过滤路由）、**数据策略**（流量分类与处理）与**应用感知路由策略**（按丢包时延抖动选路）。**具体名称与语法在不同软件版本上略有差异，以 vManage 界面与版本文档为准**。

### 10.3 本地策略三步 （课堂笔记 P12）

**本地策略三步（课堂原文）**

```
本地策略：部署在 Edge 本地，只影响单个 Edge
  Step 1：定义一套本地策略
  Step 2：将本地策略关联到 Device Template
  Step 3：在 Feature Template 调用
```

这三步与中心策略最大的不同在**落地方式**：中心策略是"在 vSmart 上激活"，本地策略是"通过模板推给设备"。逐条解释：

1.  **定义本地策略**：在 vManage 上创建策略对象（本地路由策略、本地数据策略等）。
2.  **关联到 Device Template**：把策略挂到设备模板上，这样所有使用该模板的设备都会带上这份策略。
3.  **在 Feature Template 里调用**：在具体的功能模板（例如 VPN 10 的 OSPF 模板、或 VPN 0 的接口模板）里引用它，策略才真正作用到对应的协议或接口上。

> **为什么本地策略要"关联模板 + 在功能模板调用"两步**
>
> 关联模板解决"哪些设备带这份策略"，在功能模板里调用解决"策略作用在哪个协议或接口上"。**同一份本地策略可以在不同功能模板里被调用多次**，实现"一份策略、多处生效"。这也解释了为什么只做关联不做调用时策略不生效——这是本地策略最常见的"配了没反应"原因。

**表 10-3　两套三步的对照**

| 步骤 | 中心策略 | 本地策略 |
| --- | --- | --- |
| Step 1 | 纳管 vSmart 并推送模板 | 定义本地策略 |
| Step 2 | 定义中心策略 | 关联到 Device Template |
| Step 3 | 在 vSmart 上激活 | 在 Feature Template 里调用 |
| 关键动作 | **激活** | **模板推送** |
| 生效范围 | 全网（可限定站点与 VPN） | 关联该模板的设备 |

### 10.4 回答课堂留白：Hub-Spoke 为什么要改 OMP 下一跳、怎么改 （课堂笔记 P12） （补全）

P12 右侧只写了三行：**Hub Spoke**、**OMP 路由：要改下一跳**。既没说为什么，也没说怎么改。先说为什么：

> **不改下一跳，Hub-Spoke 就实现不了**
>
> SD-WAN 默认是**全互联**：每个 Spoke 的 TLOC 被通告给全网，其他 Spoke 收到后会在**两个 Spoke 之间直接建隧道**，流量直接从 Spoke 到 Spoke，绕过了 Hub。要强制"所有分支互访必须经过总部"，必须做两件事：**① 让 Spoke 学到的远端路由的下一跳指向 Hub 的 TLOC；② 阻止 Spoke 之间建立数据面隧道**。前者就是课堂说的"改 OMP 下一跳"。

**表 10-4　Hub-Spoke 的两个动作**

| 动作 | 在哪做 | 效果 | 不做会怎样 |
| --- | --- | --- | --- |
| 改 OMP 下一跳 | 中心策略的控制策略：匹配 Spoke 站点收到的路由，把下一跳设为 Hub 的 TLOC 列表 | Spoke 的路由表里，远端网段的下一跳是 Hub | Spoke 之间直接建隧道互访，Hub 形同虚设 |
| 限制隧道建立 | 中心策略里过滤 Spoke 之间的 TLOC 路由，或用 TLOC 列表限定可建隧道的对象 | Spoke 只与 Hub 有数据面隧道 | 隧道仍然全互联，资源浪费且策略可能失效 |

改下一跳的具体做法（示意语法，**以 vManage 界面与版本文档为准**）：

**控制策略改写下一跳（vEdge 语法示意）**

```
! 第一步：定义列表（站点列表与 TLOC 列表）
policy
 lists
  site-list SPOKES
   site-id 2
   site-id 3
  !
  tloc-list HUB_TLOCs
   tloc 10.1.255.111 color mpls encap ipsec
   tloc 10.1.255.112 color public-internet encap ipsec
  !
 !
 ! 第二步：写控制策略，匹配 Spoke 的路由并把下一跳指向 Hub
 control-policy HUB-SPOKE
  sequence 1
   match route
    site-list SPOKES
   !
   action accept
    set
     tloc-list HUB_TLOCs
    !
   !
  !
  default-action accept
 !
! 第三步：在 vSmart 上把策略应用到 Spoke 站点
apply-policy
 site-list SPOKES
  control-policy HUB-SPOKE out
 !
```

> **这段配置要读懂三点**
>
> 第一，**`match route` 匹配的是路由的起源站点**，用 `site-list` 限定只处理 Spoke 起源的路由；第二，**`set tloc-list` 就是"改下一跳"**——把路由的 TLOC（下一跳）替换成 Hub 的 TLOC 列表；第三，**`default-action accept` 必须写**，否则没匹配到的路由会被默认丢弃，导致全网路由丢失。**不同软件版本的语法与策略结构可能不同，务必以官方文档与 vManage 界面为准**，本段只用于理解原理。

**图 10-1　改下一跳前后的路径差异**

```mermaid
flowchart LR
  subgraph BEFORE["改下一跳之前 全互联"]
    S1A["Spoke-1"] --- S2A["Spoke-2"]
    S1A --- HA["Hub"]
    S2A --- HA
  end
  subgraph AFTER["改下一跳之后 Hub-Spoke"]
    S1B["Spoke-1"] --- HB["Hub"]
    S2B["Spoke-2"] --- HB
  end
```

改下一跳后，Spoke-1 去 Spoke-2 的流量在路由表里指向 Hub，于是走 Hub 中转；配合限制 Spoke 之间建隧道，就形成真正的 Hub-Spoke 拓扑。

> **实验提示**
>
> 验证 Hub-Spoke 是否成功，看三处：**① Spoke 上 `show omp routes` 里远端网段的 TLOC IP 是否变成了 Hub 的 System IP；② Spoke 上 `show bfd sessions` 是否只剩与 Hub 的会话；③ `show ip route vpn 10` 里远端网段的下一跳是否是 Hub 的 TLOC**。三条同时成立才算真正生效。

### 10.5 策略生效后的验证命令 （补全）

**验证策略是否生效（vEdge 语法；cEdge 用 show sdwan 前缀）**

```
! 期望：能看到从 vSmart 下发的策略内容（中心策略）
vEdge21# show policy from-vsmart

! 期望：能看到本机配置的本地策略
vEdge21# show running-config policy

! 期望：远端网段的下一跳已被改写为 Hub 的 System IP
vEdge21# show omp routes vpn 10
VPN  PREFIX        FROM PEER     ID  LABEL  STATUS  TYPE   TLOC IP       COLOR            ENCAP  PREFERENCE
10   10.3.3.0/24   10.1.255.103  1   1005   C,R,I   OSPF   10.1.255.111  mpls             ipsec  0

! 期望：BFD 会话只剩与 Hub 的，没有与其他 Spoke 的
vEdge21# show bfd sessions
```

**表 10-5　策略相关常见故障**

| 现象 | 可能原因 | 怎么确认 |
| --- | --- | --- |
| 中心策略配了但没生效 | 只定义没激活；或激活了但没应用到站点 | `show policy from-vsmart` 看 Edge 是否收到策略 |
| 本地策略配了但没生效 | 只关联了模板，没在 Feature Template 里调用 | `show running-config policy` 看策略是否在设备上 |
| 激活策略后全网路由消失 | 漏写 `default-action accept`，未匹配的路由被丢弃 | 看 `show omp routes` 是否只剩被显式放行的路由 |
| Hub-Spoke 仍然全互联 | 只改了下一跳，没限制 Spoke 之间建隧道 | `show bfd sessions` 看是否仍有 Spoke 间会话 |
| 改下一跳后业务不通 | Hub 上没有到目的网段的路由，或 Hub 侧策略把路由过滤掉了 | 在 Hub 上看 `show omp routes` 与 `show ip route vpn 10` |

本章小结

1.  中心策略部署在 vSmart、影响全网、在控制面改路由；本地策略部署在 Edge、只影响本机、在数据面处理流量。
2.  中心策略三步：纳管 vSmart 并推模板 → 定义策略 → 在 vSmart 上激活；定义与激活分离，便于试点与回滚。
3.  本地策略三步：定义 → 关联 Device Template → 在 Feature Template 里调用；只关联不调用是最常见的"配了没反应"原因。
4.  Hub-Spoke 必须改 OMP 下一跳：把 Spoke 收到的远端路由的 TLOC 换成 Hub 的 TLOC 列表，并限制 Spoke 之间建隧道。
5.  写控制策略时 `default-action accept` 不能漏，否则未匹配路由被丢弃会导致全网路由消失。
6.  验证三处：`show policy from-vsmart`、`show omp routes` 的 TLOC IP、`show bfd sessions` 的会话对象。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：中心策略和本地策略在部署位置与生效方式上有什么本质区别？

中心策略部署在 vSmart、影响全网、在控制面改路由，通过"在 vSmart 上激活"生效并随 OMP 下发；本地策略部署在 Edge、只影响本机、在数据面处理流量，通过"关联 Device Template 并在 Feature Template 里调用"随模板推送生效。

**为什么：** 一句话：中心策略改"路由本身"，本地策略改"这台设备怎么处理流量"。要全网绕总部用中心策略，要单台设备禁访某网段用本地策略。

#### 问：中心策略为什么要把"定义"和"激活"分成两步？

因为激活会立刻影响全网选路。定义与激活分离，可以预先准备多套策略、按需切换，也能先小范围试点再全面启用。

**为什么：** 这是运维安全的需要：写错的中心策略一旦激活可能导致大面积业务中断。推荐做法是先少量站点试点，激活后观察 `show omp routes`，确认无误再扩大范围。

#### 问：本地策略三步里，为什么"关联模板"之后还要"在 Feature Template 里调用"？

关联模板解决"哪些设备带这份策略"，在功能模板里调用解决"策略作用在哪个协议或接口上"。只关联不调用时策略不会生效。

**为什么：** 这是本地策略最常见的"配了没反应"原因。同一份本地策略可以在不同功能模板里被调用多次，实现一份策略多处生效。用 `show running-config policy` 可以确认策略是否真的在设备上。

#### 问：为什么 Hub-Spoke 必须改 OMP 下一跳？

因为 SD-WAN 默认全互联：Spoke 的 TLOC 被通告给全网后，其他 Spoke 会在两个 Spoke 之间直接建隧道，流量不经过 Hub。把 Spoke 收到的远端路由的下一跳改成 Hub 的 TLOC，才能强制流量绕总部。

**为什么：** 只改下一跳还不够，还要限制 Spoke 之间建隧道（过滤 TLOC 路由或用 TLOC 列表限定），否则隧道仍然全互联，资源浪费且策略可能失效。验证时看 `show bfd sessions` 是否只剩与 Hub 的会话。

#### 问：写控制策略时漏掉 `default-action accept` 会发生什么？

没被任何序列匹配到的路由会被默认丢弃，可能导致全网路由消失、业务大面积中断。

**为什么：** 策略的匹配是"逐条序列匹配，命中即执行动作"，未命中时落到默认动作。如果默认动作是拒绝，所有没显式放行的路由都会消失。所以写控制策略时必须显式写默认动作，并清楚自己放行与拒绝了什么。

#### 问：怎么用命令确认中心策略真的下发到了 Edge？

在 Edge 上执行 `show policy from-vsmart`，能看到从 vSmart 下发的策略内容；再用 `show omp routes` 看下一跳是否被改写、`show bfd sessions` 看隧道对象是否被限制。

**为什么：** 三者分别验证"策略到没到"、"路由改没改"、"隧道限没限"。只看到策略下发不代表效果正确，还要看路由与隧道的实际状态。

#### 问：为什么课堂把"OMP 路由要改下一跳"写在 Hub-Spoke 旁边，而不是写在中心策略三步旁边？

因为"改下一跳"不是策略的通用步骤，而是 Hub-Spoke 这个具体场景的需求：中心策略三步是流程，Hub-Spoke 是这套流程要实现的目标之一。

**为什么：** 课堂笔记是按"是什么"和"用来做什么"两行分开写的。理解时要把它们接起来：改下一跳是中心策略里的一个控制策略动作，Hub-Spoke 是它的典型应用场景。

## 11 路由汇总、默认路由与注入防护

> **本章目标**
>
> 说清 P13 顶部"传统双向重分布"与"OMP 汇总"的对比，讲透地址规划与汇总为什么必须配套；读懂 P13 那张手绘拓扑里每个元素；解释"双 1"路由注入为什么变成 OE2、为什么能抢走流量、怎么防；弄清 `passive-interface` 到底防住了什么；掌握汇总与默认路由的验证方法。

### 11.1 传统做法与 SD-WAN 做法：同一件事，两种承载 （课堂笔记 P13）

P13 顶部把两种做法并列写在一起：

**P13 顶部的两组两条（课堂原文）**

```
传统网络做 IGP 和 BGP 双向重分布：
  1、站点的 IP 地址设计合理（10.X.0.0/16）
  2、每个站点 BGP 汇总到 /16

SD-WAN 可以向 OMP 通告的路由做汇总：
  1、站点的 IP 地址设计合理（10.X.0.0/16）
  2、每个站点 OMP 汇总到 /16
```

> **两组的第 1 条完全一样，这是重点**
>
> **汇总的前提永远是地址规划**。本实验的地址是按 `10.X.0.0/16` 规划的：Site-1 用 `10.1.0.0/16`、Site-2 用 `10.2.0.0/16`、Site-3 用 `10.3.0.0/16`，每个站点内部的业务网、扩展链路、设备标识都落在自己的 /16 里。**只有这样才能一条 `/16` 汇总代表整个站点**。如果地址是乱序分配的（例如 Site-1 用了 `10.1.1.0/24` 和 `192.168.5.0/24`），汇总就无从下手。

**表 11-1　传统 BGP 汇总与 OMP 汇总对比**

| 维度 | 传统 IGP 加 BGP 双向重分布 | SD-WAN OMP 汇总 |
| --- | --- | --- |
| 汇总在哪做 | 每台路由器的 BGP 进程里 | Edge 设备的 OMP 里，按 VPN 通告 |
| 需要双向重分布吗 | 需要，IGP 与 BGP 互相重分发，**容易产生环路与次优路径** | 不需要。站点路由直接进 OMP，Overlay 内部不存在两种协议互相喂路由 |
| 汇总条目 | 每个站点一条 `/16` | 每个站点一条 `/16`（同样按 VPN 区分） |
| 配置复杂度 | 高：路由策略、前缀列表、AS 路径都要考虑 | 低：在 VPN 的 OMP 段下配一条汇总即可 |
| 风险 | 重分布环路、路由黑洞、策略不一致 | 汇总点故障会丢失整个站点的明细 |

> **SD-WAN 汇总的最大优势**
>
> **省掉了双向重分布**。传统网络之所以要双向重分布，是因为 IGP 负责站内、BGP 负责站间，两套协议必须互相喂路由才能互通；SD-WAN 里站点路由直接进 OMP、OMP 路由直接进站点路由表，**只有一次"进"和一次"出"，中间没有两种协议互相灌路由**，因此从结构上消除了重分布环路这一类经典故障。

### 11.2 OMP 汇总怎么配、有哪些坑 （补全）

课堂只写了"每个站点 OMP 汇总到 /16"，没有给命令。配置位置与思路如下（**命令以设备实际提示为准**，vEdge 与 cEdge 的语法不同）：

**在 VPN 的 OMP 段下做汇总（vEdge 语法示意）**

```
! 在 Site-1 的 vEdge11 与 vEdge12 上都做，汇总成一条 /16
vpn 10
 omp
  advertise connected
  advertise ospf
  aggregate 10.1.0.0/16
! 注意：汇总在 VPN 内做，不同 VPN 的汇总互相独立
```

> **汇总的三个坑**
>
> 第一，**汇总点必须有两台设备都做**（本实验每站点两台 vEdge），否则一台故障时另一台通告的是明细或没有汇总，远端会看到路由不一致。第二，**汇总后明细路由是否还通告要确认**——如果明细也被通告，远端会同时看到 `/16` 与 `/24`，汇总就白做了（明细更具体，会被优先选中）。第三，**汇总点故障会让整个站点不可达**，因为远端只有这一条 `/16`，明细已经被抑制。这三点决定了汇总适合"站点内部地址稳定、站点之间互访为主"的场景。

**表 11-2　本实验地址规划与汇总的对应关系**

| 站点 | 站点汇总 | 汇总包含的明细 |
| --- | --- | --- |
| Site-1 | `10.1.0.0/16` | `10.1.1.0/24` 业务网、`10.1.12.0/30` 与 `10.1.21.0/30` 扩展链路、`10.1.255.1/32` 与 `10.1.255.111/32` 设备标识 |
| Site-2 | `10.2.0.0/16` | `10.2.2.0/24`、`10.2.12.0/30`、`10.2.21.0/30`、`10.2.255.x` |
| Site-3 | `10.3.0.0/16` | `10.3.3.0/24`、`10.3.12.0/30`、`10.3.21.0/30`、`10.3.255.x` |

### 11.3 P13 手绘拓扑：谁在发默认路由、谁在被攻击 （课堂笔记 P13）

P13 中部有一张云内的手绘图，元素是：**顶部两个圆**（两台出口设备），每个圆下方各有一个**橙色向下箭头**，标注 `0.0.0.0/0`；**中部两个紫框**，中间有箭头相连；**下方两个框**；**右下角一个红色框**（异常或被攻击点）。图中部另有两行静态路由：

**P13 中部的两条静态路由（课堂原文）**

```
ip route 0.0.0.0/0 202.100.1.1
ip route 0.0.0.0/1 202.100.1.1
```

这张图要讲的是**默认路由的来源与被抢走的过程**：

-   **顶部两个圆**＝两台出口设备（本实验里对应站点内两台 vEdge），各向下游发一条 `0.0.0.0/0`，这是正常的默认路由来源。
-   **中部两个紫框**＝中间设备（站点内路由器或核心交换机），它们收到两条默认路由后做选路，中间箭头表示它们互相传递。
-   **下方两个框**＝下游设备或用户网段。
-   **右下角红色框**＝**异常点**：有人在这台设备上做了"双 1"注入，用两条更具体的 `/1` 把默认路由流量抢过来。

> **课堂那两行静态路由有个容易看漏的地方**
>
> 课堂写了 `0.0.0.0/0` 与 `0.0.0.0/1` 两条，都指向 `202.100.1.1`（控制器网段里 R5 的 `G0/3`）。**但只有一条 `0.0.0.0/1` 只能覆盖一半地址空间**（`0.0.0.0` 至 `127.255.255.255`），另一半 `128.0.0.0` 至 `255.255.255.255` 仍然走 `/0`。要"用更具体的路由覆盖全部地址空间"，必须配**两条 `/1`**：`0.0.0.0/1` 与 `128.0.0.0/1`——这正是下一节"双 1"注入的原理。**如果你的目的是在出口设备上把流量都指向某个下一跳，漏掉 `128.0.0.0/1` 会导致一半流量走别的路**。

### 11.4 "双 1"路由注入：为什么是 OE2、为什么能抢走流量 （课堂笔记 P13）

P13 右侧给了完整的注入配置，左下角写出了三条结果路由：

**"双 1"路由注入攻击的配置（课堂原文）**

```
"双 1"路由注入攻击
ip route 0.0.0.0 128.0.0.0 null 0
ip route 128.0.0.0 128.0.0.0 null 0
router ospf 1
 redistribute static subnets
```

**注入后在其他设备上看到的结果（课堂原文）**

```
OE2 0.0.0.0/0
OE2 0.0.0.0/1
OE2 128.0.0.0/1
```

**表 11-3　逐条解读注入过程**

| 配置行 | 含义 | 为什么这样写 |
| --- | --- | --- |
| `ip route 0.0.0.0 128.0.0.0 null 0` | 静态路由 `0.0.0.0/1`，下一跳是 **null 0** | 掩码 `128.0.0.0` 等于 `/1`；下一跳指向 null 0 表示**直接丢弃**，这是"黑洞路由"的经典写法 |
| `ip route 128.0.0.0 128.0.0.0 null 0` | 静态路由 `128.0.0.0/1`，同样指向 null 0 | 两条 `/1` 合起来**覆盖全部 IPv4 地址空间** |
| `redistribute static subnets` | 把静态路由重分发进 OSPF | **必须带 `subnets`**，否则只有主类网络会被重分发，`/1` 这种超网根本进不来 |

> **为什么结果是 OE2**
>
> OSPF 里重分发进来的路由一律是**外部路由**：种子度量默认是 20、类型默认是 **E2**（外部类型 2）。E2 的度量只取外部开销，**不累加到 ASBR 的内部开销**，所以无论注入点离你多远，看起来"都一样好"。这正是注入能成功的关键之一：**OE2 之间比较只看外部度量，容易出现"远处的注入路由与近处的正常路由不分高下"的情况**。

> **为什么两条 /1 能抢走默认路由的流量**
>
> 因为**最长前缀匹配**：`0.0.0.0/1` 与 `128.0.0.0/1` 比 `0.0.0.0/0` 更具体。路由器选路时**先比前缀长度，再比度量**，所以即使 `/0` 是 OSPF 域内路由、度量更小，只要 `/1` 在路由表里，**所有目的地址都会被 `/1` 命中**。结果就是流量全部被送进 null 0——业务全断，而且看起来"路由表里还有默认路由"，非常具有迷惑性。

> **为什么这是安全问题而不只是故障**
>
> "双 1 注入"是**典型的路由注入攻击**：攻击者在网络里接入一台设备（或拿到一台接入设备的权限），用两条黑洞路由把全网流量吸走，实现**拒绝服务**；如果把 null 0 换成攻击者自己的地址，就变成**流量劫持**（中间人）。它的三个特征值得记住：**① 用两条 `/1` 覆盖全空间；② 重分发进 IGP 让全网学到；③ 靠最长前缀匹配抢流量**。防御思路对应这三点：不让非法设备建邻居、不随便重分发静态、对关键路由做过滤。

### 11.5 passive-interface 防住了什么 （课堂笔记 P13）

P13 右侧另一段配置是：

**OSPF passive-interface 配置（课堂原文）**

```
interface vlan 10
 ip ospf 1 area 0
router ospf 1
 passive-interface vlan 10
```

> **两行配置各做什么**
>
> `interface vlan 10` 下的 `ip ospf 1 area 0` 表示**把 VLAN 10 的网段宣告进 OSPF 区域 0**（路由要通告出去）；`passive-interface vlan 10` 表示**这个接口不发 OSPF Hello、不建邻居**。两者配合的效果是：**网段照样被通告，但这个接口上不会有 OSPF 邻居**——这是"用户网段只需要被通告、不需要跑协议"的标准做法。

**表 11-4　passive-interface 的作用与局限**

| 它能防住 | 它防不住 | 原因 |
| --- | --- | --- |
| 非法设备在用户 VLAN 上与本机建立 OSPF 邻居 | 已经建立邻居的接口上的路由注入 | passive 只在指定接口上生效 |
| 用户 VLAN 上出现 OSPF Hello 报文（减少攻击面） | 其他协议或二层攻击 | 它只管 OSPF |
| OSPF 邻居过多消耗 CPU | 重分发配置错误导致的内部注入 | 注入源在本机时与邻居无关 |
| 路由被意外学习 | 已经进路由表的错误路由 | 需要配合路由过滤 |

> **passive-interface 不是万能的**
>
> 它只防住**"有人在我这个接口上冒充 OSPF 邻居"**这一种情况。完整的防御需要组合拳：**① 用户网段一律 passive-interface；② 不要随便 `redistribute static`，必须重分发时用 route-map 过滤；③ 关键接口开 OSPF 认证；④ 对学到的路由做前缀长度与来源过滤**。第 ④ 点尤其重要：**一条 `/1` 的路由本身就值得怀疑**，可以在边界上直接过滤掉超短前缀。

> **实验提示**
>
> 复现"双 1 注入"时，建议**只在一台边缘设备上做，并先断掉业务**，因为它会让整个站点的出网流量进黑洞。做完立刻 `no redistribute static` 与删除两条静态路由恢复。验证现象：在其他设备上 `show ip route ospf` 会看到 `O E2 0.0.0.0/1` 与 `O E2 128.0.0.0/1`，此时 **ping 任何公网地址都会失败**，但 `show ip route` 里默认路由 `O*E2 0.0.0.0/0` 还在——这正是它最迷惑人的地方。

### 11.6 验证命令与期望输出 （补全）

**验证汇总、默认路由与注入（vEdge 与 IOS 语法）**

```
! 期望：远端只看到 10.1.0.0/16 一条汇总，没有 10.1.1.0/24 明细
vEdge21# show omp routes vpn 10
VPN  PREFIX        FROM PEER     ID  LABEL  STATUS  TYPE      TLOC IP       COLOR  ENCAP  PREFERENCE
10   10.1.0.0/16   10.1.255.103  1   1001   C,R,I   Aggregate  10.1.255.111  mpls   ipsec  0

! 期望：正常情况下只有一条默认路由；被注入后会出现两条 /1 的 OE2
R1# show ip route ospf
O*E2  0.0.0.0/0 [110/20] via 10.1.1.252, 00:00:12, GigabitEthernet0/0
O E2  0.0.0.0/1 [110/20] via 10.1.1.251, 00:00:05, GigabitEthernet0/0
O E2  128.0.0.0/1 [110/20] via 10.1.1.251, 00:00:05, GigabitEthernet0/0
! 出现 /1 就说明有人做了双 1 注入，立刻排查

! 期望：VLAN 10 上没有 OSPF 邻居，但网段仍在 OSPF 里
R1# show ip ospf interface vlan 10
! 输出里应显示 No Hellos (Passive interface)
R1# show ip ospf neighbor
! 期望：邻居列表里没有来自 VLAN 10 的邻居
```

本章小结

1.  汇总的前提是地址规划：本实验按 `10.X.0.0/16` 分配，每个站点可以汇总成一条 `/16`。
2.  SD-WAN 汇总比传统双向重分布简单，核心优势是从结构上消除了两种协议互相灌路由带来的环路风险。
3.  汇总的三个坑：两台设备都要做、明细是否仍被通告、汇总点故障会让整个站点不可达。
4.  "双 1"注入用两条 `/1` 覆盖全部地址空间，靠最长前缀匹配抢走默认路由流量；重分发进 OSPF 后是 OE2。
5.  只有一条 `0.0.0.0/1` 只能覆盖一半地址空间，必须配 `128.0.0.0/1` 才完整。
6.  `passive-interface` 让网段继续被通告但不在该接口建邻居；它只防"冒充邻居"，完整防御还需要认证、过滤与谨慎重分发。
7.  验证：远端看 `show omp routes` 是否只有汇总、`show ip route ospf` 是否出现可疑的 `/1`、`show ip ospf interface` 是否标为 passive。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：为什么"站点的 IP 地址设计合理"是汇总的前提？

因为汇总只能用一条前缀代表一段连续地址。如果站点内部地址乱序分配，就无法用一条 `/16` 覆盖整个站点。

**为什么：** 本实验按 `10.X.0.0/16` 规划，每个站点的业务网、扩展链路、设备标识都落在自己的 /16 里，所以一条 `/16` 就能代表整个站点。地址规划做不好，后面所有汇总与策略都会很痛苦。

#### 问：SD-WAN 做 OMP 汇总相比传统 IGP 加 BGP 双向重分布，最大的好处是什么？

省掉了双向重分布，站点路由直接进 OMP、OMP 路由直接进路由表，从结构上消除了两种协议互相灌路由带来的环路与次优路径。

**为什么：** 传统网络之所以要双向重分布，是因为 IGP 管站内、BGP 管站间，两套协议必须互相喂路由。SD-WAN 只有一次"进"和一次"出"，配置复杂度与故障面都小得多。

#### 问：为什么两条 `/1` 能抢走 `0.0.0.0/0` 的流量？

因为路由器先比前缀长度再比度量：`0.0.0.0/1` 与 `128.0.0.0/1` 比 `/0` 更具体，所有目的地址都会先命中 `/1`。

**为什么：** 即使 `/0` 是域内路由、度量更小也没用——最长前缀匹配优先于度量比较。注入者把下一跳指向 null 0 就是拒绝服务，换成自己的地址就是流量劫持。

#### 问：注入的路由为什么显示为 OE2？E2 有什么特点？

因为 OSPF 里重分发进来的路由一律是外部路由，默认类型 E2、种子度量 20。E2 的度量只取外部开销，不累加到 ASBR 的内部开销。

**为什么：** 这意味着无论注入点离你多远，看起来"都一样好"，所以远处的注入路由可能与近处的正常路由不分高下。第 6 章讲 OMP 起源类型顺序时提到 OSPF external 内部 Type 1 优于 Type 2，原理相同。

#### 问：`redistribute static` 后面为什么要加 `subnets`？

不加 `subnets` 时只重分发主类网络，`/1` 这种超网根本进不了 OSPF，注入就不成立。

**为什么：** 这是 OSPF 重分发的经典细节。`subnets` 让子网与超网都能被重分发。做防护时反过来用这个知识点：只要不随便加 `subnets`，就能减少一大类意外注入。

#### 问：`passive-interface` 能防住什么？防不住什么？

能防住非法设备在该接口上与本机建立 OSPF 邻居，减少攻击面与 CPU 开销；防不住已建邻居接口上的注入，也防不住本机重分发配置错误造成的注入。

**为什么：** 完整防御需要组合：用户网段 passive、谨慎重分发并用 route-map 过滤、关键接口开认证、对超短前缀做过滤。`show ip ospf interface` 可以确认接口是否真的被标为 passive。

#### 问：被"双 1"注入后，`show ip route` 里默认路由还在，为什么业务全断？

因为两条 `/1` 更具体，所有目的地址都先命中 `/1`，被送进 null 0 丢弃；`/0` 虽然还在路由表里但永远不会被用到。

**为什么：** 这是它最迷惑人的地方，也是排错的关键：看到默认路由存在不能说明出网正常。**排查出网故障时必须检查是否存在比 `/0` 更具体的可疑路由**，尤其是 `/1`、`/2` 这类超短前缀。

## 12 Service VPN 内的园区接入：POE、AP、WLC 与 ISE

> **本章目标**
>
> 把 P14 那张手绘拓扑逐个元素讲清楚；说清 POE 交换机为什么必须下连 AP；理解集中转发与本地转发在端口形态上的差别；弄懂 802.1X 为什么做在 Access 口；区分 LWA 与 CWA 两种 Web 认证；掌握 ISE 用 Loopback 通告的用意，并纠正课堂图上的一处标注矛盾；最后把这一整套放回 SD-WAN 的 Service VPN 里看。

### 12.1 P14 手绘拓扑：逐个元素解读 （课堂笔记 P14）

P14 整页是一张手绘图加几段文字。图上的元素是：左侧 **WLC** 方框与 **ISE** 方框（ISE 下方标注 `10.2.252.11/24`）；中间 **CSW**（核心交换机）与 **ASW**（接入交换机）；右上 **AP**（圆圈里一台设备）；左下一台笔记本连 ASW；紫色线条与箭头从 AP 区域引出；右侧还有一个紫色矩形（另一台终端或 AP）。左上角写着 **POE 交换机 下连 AP**。

**图 12-1　P14 手绘图的重画：园区接入的典型层次**

```mermaid
flowchart LR
  WLC["WLC<br/>无线控制器"] --- CSW["CSW<br/>核心交换机"]
  ISE["ISE<br/>认证服务器"] --- CSW
  CSW --- ASW["ASW<br/>接入交换机 POE"]
  ASW --- AP["AP<br/>无线接入点"]
  ASW --- PC["笔记本<br/>有线终端"]
  AP -.->|"无线用户流量"| WLC
```

WLC 与 ISE 接在核心交换机一侧，AP 与有线终端接在接入交换机一侧。图上的紫色线条表示无线用户流量从 AP 回到 WLC 的路径。

> **这张图在 SD-WAN 里的位置**
>
> 整张图都发生在 **Service VPN（VPN 10）内部**：CSW、ASW、WLC、ISE 都是站点内的设备，通过 vEdge 的 `ge0/1` 接入 VPN 10。**它们之间不涉及 Overlay 隧道**——除非某个站点没有 WLC/ISE，需要跨站点去用总部的认证服务器，这时认证流量才会穿过隧道。这个区分很重要：**园区接入是站点内的事，SD-WAN 负责的是站点之间**。

### 12.2 POE 交换机下连 AP：供电与端口形态 （课堂笔记 P14）

左上角那句"POE 交换机 下连 AP"看似简单，但包含两个要点：

-   **AP 靠网线供电**。AP 通常部署在天花板上，没有电源插座，必须由交换机通过以太网线供电（PoE）。常见标准是 802.3af（约 15W）、802.3at（约 30W）、802.3bt（更高），**具体功率以 AP 型号与交换机实际输出为准**。选型时要确认交换机的 PoE 预算够不够带满所有 AP。
-   **下连 AP 的端口形态取决于转发方式**：集中转发用 Access 口、本地转发用 Trunk 口，这正是 12.3 要讲的内容。

> **实验提示**
>
> AP 起不来的常见原因里，**PoE 功率不足**排在前三：交换机端口没开 PoE、整机 PoE 预算用完、网线质量差导致供电衰减。排查顺序是：**先看交换机端口的 PoE 状态，再看 AP 能否拿到 IP，最后看 CAPWAP 能否连上 WLC**。

### 12.3 集中转发与本地转发：端口形态的差别 （课堂笔记 P14）

P14 中部两行是本章最需要记住的对照：

**表 12-1　集中转发与本地转发（P14 原文 + 解读）**

| 转发方式 | 课堂原文 | AP 侧端口形态 | 业务流量怎么走 | 适用场景 |
| --- | --- | --- | --- | --- |
| **集中转发** | Access 管理 VLAN | AP 接 **Access 口**，管理 VLAN 就是该 Access 口所属的 VLAN | 无线用户的业务流量**经隧道回到 WLC**，由 WLC 集中转发 | 需要集中做策略、流量审计、漫游控制 |
| **本地转发** | Trunk，Native 管理 VLAN | AP 接 **Trunk 口**，管理 VLAN 走 **Native VLAN**（不打标签） | 无线用户的业务流量**在 AP 本地直接桥接到交换机**，不进 WLC 隧道 | 流量大、要求低时延、WLC 带宽或位置受限 |

> **为什么端口形态不一样**
>
> 集中转发时 AP 只需要把流量原样送回 WLC，业务 VLAN 的划分由 WLC 决定，**交换机不需要知道业务 VLAN**，所以一个 Access 口就够了。本地转发时 AP 要在本地把不同 SSID 的流量放进不同 VLAN，**交换机必须能区分这些 VLAN**，所以 AP 端口必须是 Trunk；而 AP 自己的管理流量不能被打标签（AP 启动时还没有 VLAN 配置能力），因此**管理 VLAN 用 Native VLAN**——这就是"Trunk，Native 管理 VLAN"这七个字的全部含义。

> **Native VLAN 的两个坑**
>
> 第一，**交换机与 AP 两侧的 Native VLAN 必须一致**，不一致会导致 AP 拿不到 IP 地址或管理流量不通。第二，**Native VLAN 不打标签**，所以它与安全策略相关：把管理 VLAN 放在 Native VLAN 上意味着这层流量没有 VLAN 标签保护，**建议配合端口安全与 DHCP snooping 一起用**（以交换机实际支持为准）。

### 12.4 802.1X 为什么做在 Access 口 （课堂笔记 P14）

P14 右上两行：**Access 可以做 802.1X 认证**、**Trunk 口不可以做 802.1X 认证**。这是工程实践的结论，原因有两条：

1.  **EAPOL 报文不带 VLAN 标签**。802.1X 的认证报文（EAPOL）在链路上是未打标签的二层帧，交换机需要明确知道"这个端口后面只有一个终端"才能把认证请求与端口一一对应。Trunk 口承载多个 VLAN，交换机无法判断认证请求属于哪个 VLAN，也无法确定认证通过后该把哪个 VLAN 分配给终端。
2.  **Trunk 口后面通常不是单个终端**。Trunk 一般用来连接交换机、AP 或服务器，一个端口后面有多个设备。802.1X 的经典模型是"一个端口一个终端"，多设备场景需要多主机模式等扩展功能，配置复杂且行为因平台而异。

> **把课堂结论当"工程默认"而不是"物理定律"**
>
> 严格说，部分平台支持在 Trunk 口上做认证（例如认证通过后再分配 VLAN、或配合多主机模式），但**行为、支持范围与配置方式在不同厂商和版本上差异很大**。**工程实践与课堂结论一致：面向终端的 802.1X 认证做在 Access 口**。如果你确实需要在 Trunk 上认证，务必查该平台的官方文档，不要照搬 Access 口的配置。

> **802.1X 在 SD-WAN 里要注意什么**
>
> 802.1X 的认证请求要送到 ISE。**如果 ISE 在本站点内，流量不出隧道；如果 ISE 在总部，认证流量要穿过 Overlay**。后者有两个风险：**① 隧道没起来时终端无法认证，连带业务也起不来；② 认证服务器不可达会造成大面积终端无法上线**。设计上建议：**关键站点本地部署 ISE（或保证到 ISE 有带外可达路径），并为认证流量准备冗余路径**。

### 12.5 Web 认证：LWA 与 CWA （课堂笔记 P14）

P14 右中两行：**Web 认证**下面分 **本地 Web 认证（LWA）** 与 **集中 Web 认证（CWA）**。两者都是"用户打开浏览器、输入账号密码"的认证方式，差别在**认证页面与认证逻辑在哪里**：

**表 12-2　LWA 与 CWA 对比**

| 维度 | 本地 Web 认证 LWA | 集中 Web 认证 CWA |
| --- | --- | --- |
| 认证页面在哪 | 本地的交换机或控制器上 | 中心的认证服务器（ISE）上 |
| 账号校验由谁做 | 本地设备查本地用户库或后端服务器 | ISE 统一校验 |
| 典型触发 | 端口或 VLAN 触发，用户访问任意网页被重定向到本地页面 | 通常先由 802.1X 或 MAB 放行并拿到 IP，再由 ISE 下发重定向到门户页面 |
| 策略统一性 | 每台设备各自配置，容易不一致 | 集中定义，全网一致 |
| 适用场景 | 访客网络、小规模场景 | 企业统一接入策略、访客管理、需要集中审计 |

> **一句话区分**
>
> **LWA 是"设备自己当认证服务器"，CWA 是"设备只负责把用户引到 ISE"**。选择依据是规模与统一性要求：只有一两台接入设备时 LWA 省事；全网统一策略、需要审计与访客管理时选 CWA。**具体支持情况以设备与 ISE 版本为准**。

### 12.6 ISE 用 Loopback 通告：配置与课堂图上的标注矛盾 （课堂笔记 P14）

P14 给了一段配置：

**ISE 侧用 Loopback 通告进 OSPF（课堂原文）**

```
interface loopback 10
 ip address 10.2.252.11 255.255.255.255
 ip ospf 1 area 0
```

> **为什么要用 Loopback**
>
> Loopback 接口**永远不会 down**（除非手工关闭），用它做认证服务器的地址可以保证：**无论 ISE 的哪个物理网口故障，其他设备仍然能用同一个地址找到它**。再加上掩码是 `255.255.255.255`（`/32`），OSPF 通告出去的是一条精确的主机路由，**不会与其他网段汇总冲突**。这是"关键服务器用 Loopback 加 /32 通告"的标准做法，与 AAA 课程里讲的服务器地址规划思路一致。

> **课堂图上的标注矛盾**
>
> P14 手绘图里 ISE 方框下方标注的是 **`10.2.252.11/24`**，而右侧配置里 Loopback 10 的掩码是 **`255.255.255.255`（`/32`）**。两者矛盾：**Loopback 接口用 `/32` 是标准做法**，手绘图上的 `/24` 标注应是笔误（或标注的是所在网段而不是接口掩码）。**以配置为准：Loopback 10 的地址是 `10.2.252.11/32`**。这个区别在排错时有实际影响：如果按 `/24` 去理解，会以为这条路由代表整个 `10.2.252.0/24` 网段，而实际上它只是一条主机路由。

> **实验提示**
>
> 验证 Loopback 通告是否成功：在其他设备上执行 `show ip route ospf`，期望看到 `O 10.2.252.11/32` 这条主机路由。如果看不到，检查 **① Loopback 接口是否 up（默认 up，手工 shutdown 会 down）；② `ip ospf 1 area 0` 是否配在该接口下；③ OSPF 邻居是否建立**。

### 12.7 放回 SD-WAN：园区接入与 Overlay 的关系 （补全）

**表 12-3　园区接入各组件与 SD-WAN 的关系**

| 组件 | 在哪个 VPN | 与 Overlay 的关系 | 设计注意点 |
| --- | --- | --- | --- |
| CSW 核心交换机 | VPN 10（Service VPN） | 站点内设备，不参与 Overlay | 与 vEdge 的 `ge0/1` 互联，跑 OSPF 或静态路由 |
| ASW 接入交换机 | VPN 10 | 站点内设备 | 下连 AP 与终端，端口形态取决于转发方式 |
| AP | VPN 10 | 站点内设备 | 需要 POE；管理 VLAN 与业务 VLAN 的划分由转发方式决定 |
| WLC | VPN 10 | 站点内设备；若在总部则跨 Overlay | 集中转发时业务流量要回到 WLC，跨站点会占用隧道带宽 |
| ISE | VPN 10 | 站点内设备；若在总部则跨 Overlay | 用 Loopback `/32` 通告；跨站点时要保证隧道可用与冗余 |

> **跨站点部署 WLC 与 ISE 的三个风险**
>
> 第一，**集中转发会把无线业务流量拉回总部**，大量占用隧道带宽且增加时延，跨站点时更建议本地转发。第二，**认证流量依赖 Overlay**：隧道没起来时终端无法认证，业务也起不来，形成"没有网络就没有认证、没有认证就没有网络"的循环。第三，**DHCP 与 DNS 也可能跨站点**，任何一个依赖不可用都会让终端起不来。**结论：关键站点的认证与地址分配服务尽量本地化，或至少准备带外可达的备份路径**。

**园区接入相关验证命令（IOS 语法，以设备实际输出为准）**

```
! 期望：能看到 O 10.2.252.11/32 主机路由
R2# show ip route ospf

! 期望：Loopback 10 状态为 up，OSPF 已加入该接口
R2# show ip ospf interface loopback 10

! 期望：能看到 802.1X 会话状态与认证结果
ASW# show authentication sessions
ASW# show dot1x all

! 期望：AP 能拿到 IP、能连上 WLC（命令以平台为准）
ASW# show power inline
```

本章小结

1.  P14 的整张图都发生在 Service VPN（VPN 10）内部，园区接入是站点内的事，SD-WAN 负责的是站点之间。
2.  AP 靠 POE 供电；下连 AP 的端口形态由转发方式决定：集中转发用 Access 口，本地转发用 Trunk 口加 Native 管理 VLAN。
3.  802.1X 做在 Access 口，因为 EAPOL 不带 VLAN 标签且 Trunk 口后面通常不是单个终端；部分平台支持 Trunk 认证，但行为因平台而异。
4.  LWA 是设备自己当认证服务器，CWA 是设备把用户引到 ISE 集中认证。
5.  ISE 用 Loopback `/32` 通告，保证地址稳定且不与汇总冲突；课堂图上标注的 `/24` 与配置矛盾，以 `/32` 为准。
6.  WLC 与 ISE 跨站点部署有三个风险：集中转发占隧道带宽、认证依赖 Overlay 造成循环、DHCP 与 DNS 依赖。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：为什么本地转发时 AP 端口必须是 Trunk，而且管理 VLAN 要用 Native VLAN？

因为本地转发时 AP 要在本地把不同 SSID 的流量放进不同 VLAN，交换机必须能区分这些 VLAN，所以端口必须是 Trunk；而 AP 启动时还没有 VLAN 配置能力，管理流量不能被打标签，所以管理 VLAN 用 Native VLAN。

**为什么：** 集中转发时业务 VLAN 由 WLC 决定，交换机不需要知道，一个 Access 口就够了。这就是"集中转发 Access 管理 VLAN、本地转发 Trunk Native 管理 VLAN"的全部含义。两端 Native VLAN 不一致会导致 AP 拿不到 IP。

#### 问：802.1X 为什么做在 Access 口而不是 Trunk 口？

因为 EAPOL 报文不带 VLAN 标签，交换机需要明确知道"这个端口后面只有一个终端"才能把认证请求与端口对应；Trunk 口承载多个 VLAN 且后面通常有多个设备，无法确定认证请求属于哪个 VLAN。

**为什么：** 这是工程默认做法。严格说部分平台支持 Trunk 上认证（认证后分配 VLAN、多主机模式），但行为与支持范围因平台而异，需要查官方文档，不能照搬 Access 口的配置。

#### 问：集中转发和本地转发在业务流量路径上有什么本质区别？

集中转发时无线用户的业务流量经隧道回到 WLC，由 WLC 集中转发；本地转发时业务流量在 AP 本地直接桥接到交换机，不进 WLC 隧道。

**为什么：** 集中转发便于集中做策略、审计与漫游控制，但会占用 WLC 与隧道带宽、增加时延；本地转发适合流量大、要求低时延的场景。若 WLC 在总部且跨 Overlay，集中转发会把大量无线业务流量拉回总部，应优先考虑本地转发。

#### 问：LWA 与 CWA 有什么区别？

LWA 是本地 Web 认证，认证页面与校验逻辑在本地设备上；CWA 是集中 Web 认证，设备只负责把用户重定向到 ISE 的门户页面，由 ISE 统一校验。

**为什么：** 选择依据是规模与统一性：一两台接入设备时 LWA 省事；全网统一策略、需要审计与访客管理时选 CWA。CWA 通常先由 802.1X 或 MAB 放行拿到 IP，再由 ISE 下发重定向。

#### 问：ISE 为什么用 Loopback 加 `/32` 通告？课堂图上标注的 `/24` 有什么问题？

Loopback 永远不 down，用它做认证服务器地址可以保证任何物理网口故障时其他设备仍能用同一地址找到它；`/32` 通告的是精确主机路由，不会与汇总冲突。课堂图上标注的 `10.2.252.11/24` 与配置里的 `255.255.255.255` 矛盾，以 `/32` 为准。

**为什么：** 按 `/24` 理解会以为这条路由代表整个 `10.2.252.0/24` 网段，实际它只是一条主机路由。排错时看 `show ip route ospf` 应显示 `O 10.2.252.11/32`。

#### 问：把 WLC 与 ISE 部署在总部、让分支站点跨 Overlay 使用，有哪些风险？

三个风险：集中转发会把无线业务流量拉回总部占用隧道带宽并增加时延；认证流量依赖 Overlay，隧道没起来时终端无法认证形成循环；DHCP 与 DNS 也可能跨站点，任一依赖不可用都会让终端起不来。

**为什么：** 设计上建议关键站点的认证与地址分配服务本地化，或至少准备带外可达的备份路径。跨站点时优先考虑本地转发以减轻隧道压力。

#### 问：P14 整张手绘图在 SD-WAN 里属于哪个 VPN？它与 Overlay 是什么关系？

整张图都属于 Service VPN（VPN 10）：CSW、ASW、WLC、ISE、AP 都是站点内设备，通过 vEdge 的 `ge0/1` 接入 VPN 10，不参与 Overlay 隧道。

**为什么：** 园区接入是站点内的事，SD-WAN 负责的是站点之间。只有当某站点没有 WLC 或 ISE、需要跨站点使用总部服务时，认证与控制流量才会穿过隧道——这正是需要考虑可靠性与带宽的地方。

## A 命令与验证速查

> **本章目标**
>
> 把全书用到的命令按主题收成一页速查表，每条都写明期望输出与怎么读；排错时按"控制面 → 证书 → OMP → TLOC → 数据面 → 策略 → 园区"的顺序查表。

### A.1 控制面与入网 （补全）

**表 A-1　控制连接相关命令**

| 命令（vEdge 语法） | 期望输出 | 怎么读 |
| --- | --- | --- |
| `show control connections` | vsmart / vbond / vmanage 三类邻居，STATE 为 up | 缺哪一类就查哪一段；LOCAL COLOR 说明从哪条 WAN 发出 |
| `show control connections-history` | 历史尝试记录与 ERROR 列 | 控制连接建不起来时最有价值的命令，看错误码（DCONFAIL、DISTLOC、VM\_TMO 等） |
| `show control local-properties` | 每个 VPN 0 接口的 PUBLIC 与 PRIVATE 地址与端口、证书状态、system-ip、site-id | PUBLIC 与 PRIVATE 不同说明有 NAT；certificate-status 与 root-ca-chain-status 必须都是 Installed |
| `show control summary` | 各类控制连接的建立数量 | 快速判断"连上了几台" |
| `show clock` | 当前时间 | 证书校验对时间敏感，排查证书问题前先看时间 |

> **cEdge 的命令前缀**
>
> 跑 IOS XE 的 cEdge 上，SD-WAN 相关命令统一加 `show sdwan` 前缀，例如 `show sdwan control connections`、`show sdwan omp peers`、`show sdwan bfd sessions`。**以设备实际提示为准**。

### A.2 证书 （课堂笔记 P2）

**表 A-2　证书相关命令**

| 命令 | 用途 | 注意 |
| --- | --- | --- |
| `show certificate installed` | 查看已安装的设备证书 | cEdge 用 `show sdwan certificate installed` |
| `show certificate root-ca-cert` | 查看根证书 | P2 原文命令 |
| `show certificate serial` | 查看证书序列号 | 与白名单、vBond 侧记录对比 |
| `show certificate signing-request` | 查看待签发的证书请求 | 生成个人证书时使用 |
| `show certificate validity` | 查看有效期 | 结合 `show clock` 判断是否过期 |
| `request root-cert-chain install <路径>` | 安装根证书链 | 路径是**设备本地路径**，不是 vManage 上的路径 |
| `request root-cert-chain uninstall` | 卸载根证书链 | 慎用：卸载后所有控制连接会断 |
| `request certificate install` | 安装个人证书 | cEdge 用 `request platform software sdwan certificate install` |

### A.3 OMP 与 TLOC （补全）

**表 A-3　OMP 与 TLOC 相关命令**

| 命令 | 期望输出 | 怎么读 |
| --- | --- | --- |
| `show omp peers` | PEER、TYPE、STATE、UPTIME 与 R-I-S 三列 | R 收到、I 安装、S 通告；Received 大而 Installed 为 0 说明选路或 TLOC 可达性有问题 |
| `show omp routes` | VPN、PREFIX、LABEL、STATUS、TYPE、TLOC IP、COLOR、ENCAP、PREFERENCE | STATUS 里的 C、R、I、S 四个字母是关键 |
| `show omp routes vpn <id>` | 只显示某个 VPN 的路由 | 排错时缩小范围 |
| `show omp tlocs` | TLOC IP、COLOR、ENCAP、PUBLIC 与 PRIVATE 地址与端口 | 确认 TLOC 是否被通告、公私地址是否符合预期 |
| `show omp summary` | OMP 会话与路由的整体统计 | 快速判断 OMP 是否正常 |
| `show running-config omp` | OMP 的实际配置 | 确认 `send-path-limit` 与 `ecmp-limit` 的实际取值 |
| `show ip route vpn <id>` | 该 VPN 的路由表 | 数 omp 类型路由的行数就是实际安装条数 |

### A.4 数据面与 BFD （补全）

**表 A-4　数据面相关命令**

| 命令 | 期望输出 | 怎么读 |
| --- | --- | --- |
| `show bfd sessions` | SYSTEM IP、SITE ID、STATE、SRC COLOR、DST COLOR、SOURCE IP、DEST IP、PORT、ENCAP、检测倍数、发送间隔、UPTIME、TRANSITIONS | STATE 是否 up；SOURCE IP 是扩展链路地址说明走 TLOC Extension；TRANSITIONS 持续增长说明 flap |
| `show bfd sessions detail` | 丢包、时延、抖动统计 | 用于判断链路质量与 AAR 行为 |
| `show ipsec ike sessions` | 每个对端 TLOC 的 IKE 会话 | 状态为 up 才可能建隧道 |
| `show ipsec sa` | SPI、加密算法、认证算法 | 两端算法必须一致 |
| 带 DF 位的大包 ping | 逐步调大包长，找到不通的临界值 | 定位 MTU 问题；语法以设备为准 |

### A.5 策略与园区 （补全）

**表 A-5　策略与园区接入相关命令**

| 命令 | 期望输出 | 怎么读 |
| --- | --- | --- |
| `show policy from-vsmart` | 从 vSmart 下发的中心策略内容 | 中心策略配了没生效时先看这里 |
| `show running-config policy` | 本机配置的本地策略 | 本地策略配了没生效时看这里 |
| `show ip route ospf` | OSPF 路由表 | 出现 `/1` 这类超短前缀要立刻排查注入；Loopback 应显示为 `/32` 主机路由 |
| `show ip ospf interface <接口>` | 接口的 OSPF 参数 | 确认是否标为 passive |
| `show ip ospf neighbor` | OSPF 邻居列表 | passive 接口上不应出现邻居 |
| `show authentication sessions` | 802.1X 会话与认证结果 | 园区认证排错入口，以平台实际命令为准 |
| `show power inline` | 各端口 PoE 供电状态 | AP 起不来时先看 PoE |

### A.6 排错顺序：一条固定路径 （补全）

**表 A-6　按现象选择第一个命令**

| 现象 | 第一个命令 | 接着看什么 |
| --- | --- | --- |
| 设备入不了网 | `show control connections-history` | 错误码 → `show control local-properties` 的证书状态与组织名 → `show clock` |
| 控制连接反复 up/down | `show control connections-history` | 是否出现 DISTLOC、SYSIPCHNG；是否刚改过配置 |
| OMP 路由没收到 | `show omp peers` | R-I-S 三列；源端 `show omp routes` 确认是否通告 |
| OMP 有路由但业务不通 | `show bfd sessions` | TLOC 是否可达；再看 `show omp routes` 的 STATUS 有没有 R |
| 部分路径用不上 | `show running-config omp` | `send-path-limit` 与 `ecmp-limit` 是否小于实际元组数 |
| 小包通大包不通 | 带 DF 位的大包 ping | MTU；PMTUD 是否被中间设备阻断 |
| 策略配了没生效 | `show policy from-vsmart` | 中心策略看是否下发；本地策略看 `show running-config policy` |
| 出网流量全断但默认路由还在 | `show ip route ospf` | 是否存在 `/1` 等超短前缀（双 1 注入） |

本章小结

1.  控制面三件套：`show control connections`、`show control connections-history`、`show control local-properties`。
2.  OMP 三件套：`show omp peers`、`show omp routes`、`show omp tlocs`。
3.  数据面看 `show bfd sessions`：STATE、SOURCE IP、TRANSITIONS 是最关键的三列。
4.  cEdge 的 SD-WAN 命令统一加 `show sdwan` 前缀。
5.  排错按固定顺序：控制面 → 证书 → OMP → TLOC → 数据面 → 策略 → 园区。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：控制连接建不起来，第一个该看的命令是什么？

`show control connections-history`，它记录每次尝试的状态与错误码。

**为什么：** `show control connections` 只告诉你现在是什么状态，history 才告诉你为什么失败。错误码如 DCONFAIL、DISTLOC、VM\_TMO 直接指向排查方向。

#### 问："OMP 表里有路由但业务不通"，第一反应该查什么？

查 `show bfd sessions`，确认 TLOC 在数据面是否可达。

**为什么：** OMP 路由的下一跳是 TLOC，TLOC 是否可用由 BFD 决定。BFD 没起来时路由停在"有 C 无 R"，不会被安装。所以先看数据面，而不是先怀疑路由。

#### 问：`show omp routes` 的 STATUS 列四个字母分别是什么？

C 是 Chosen（本机选为最优）、R 是 Resolved（TLOC 数据面可达）、I 是 Installed（已装进路由表）、S 是 Stale（graceful restart 期间保留）。

**为什么：** 理想状态是同时带 C、R、I。有 C 无 R 说明 BFD 没起来；有 R 无 C 说明比较输了；有 C 有 R 无 I 说明 `ecmp-limit` 装满或被策略过滤。

#### 问：cEdge 上要看 OMP 邻居，命令怎么写？

`show sdwan omp peers`，SD-WAN 相关命令统一加 `show sdwan` 前缀。

**为什么：** vEdge 与 cEdge 的命令体系不同：vEdge 直接用 `show omp peers`，cEdge 跑 IOS XE，需要前缀。查文档或问设备时先确认平台。

#### 问：出网流量全断但默认路由还在，该查什么？

查 `show ip route ospf`，看是否存在 `/1` 这类超短前缀。

**为什么：** "双 1"注入用两条 `/1` 覆盖全部地址空间，靠最长前缀匹配抢走流量。默认路由虽然还在，但永远不会被命中。这是它最迷惑人的地方。

## B 课堂勘误与待解问题

> **本章目标**
>
> 把整理过程中发现的课堂不严谨之处集中列出，每条给出正确说法与依据；把讲师留下的 7 个问号逐条回答并指向对应章节；说明哪些页读不出内容以及本笔记如何处理。

### B.1 勘误与不严谨清单 （课堂笔记 P2、P3、P6、P7、P13、P14）

**表 B-1　课堂笔记勘误与不严谨之处**

| 页码 | 课堂原文 | 问题 | 正确说法 | 对应章节 |
| --- | --- | --- | --- | --- |
| P6 | vEdge12 的 MPLS TLOC：Public Address `10.1.21.2`，Private Address `10.1.21.2` | **笔误**：两列写成同一个私网地址，破坏了"Public 指向真实出口"的规则 | Public Address 应为 **`101.4.11.2`**（拥有 MPLS 的 vEdge11 的 WAN 地址），Private Address 才是 `10.1.21.2`（本端扩展链路地址） | 第 4 章 |
| P7 | （Edge Only）比较 Router-ID，**越大越优** | **方向相反**：官方最佳路径顺序里是 System IP **最小者优** | 按官方修正为 System IP 最小者优；与 OSPF、BGP 的惯例一致。实测以 `show omp routes` 的 STATUS 为准 | 第 6 章 |
| P7 | 起源类型：直连 > 静态 > EBGP > OSPF Intra > OSPF Inter > OSPF EX > IBGP > Unknown | **简化版**：漏掉 EIGRP Summary、EIGRP Internal、IS-IS L1 与 L2、EIGRP External，以及 OSPF external 内部 Type 1 优于 Type 2 | 完整顺序：Connected > Static > EIGRP Summary > BGP External > EIGRP Internal > OSPF intra > OSPF inter > IS-IS L1 > EIGRP External > OSPF external（Type 1 优于 Type 2）> IS-IS L2 > BGP Internal > Unknown | 第 6 章 |
| P7 | （Edge Only）比较 TLOC Private Address，越大越优 | **官方文档自相矛盾**：一处写最小者优，另一处写最大者优 | 本笔记不下结论；该项只在前面所有属性都相同且同站点多 TLOC 时才用到，实测以设备输出为准 | 第 6 章 |
| P14 | 手绘图上 ISE 标注 `10.2.252.11/24` | **与配置矛盾**：右侧配置里 Loopback 10 的掩码是 `255.255.255.255` | 以配置为准：Loopback 10 是 `10.2.252.11/32`。按 `/24` 理解会误以为它代表整个网段 | 第 12 章 |
| P13 | `ip route 0.0.0.0/0 202.100.1.1` 与 `ip route 0.0.0.0/1 202.100.1.1` | **覆盖不全**：只有一条 `0.0.0.0/1` 只能覆盖 `0.0.0.0` 至 `127.255.255.255` | 要用更具体的路由覆盖全部地址空间，必须配**两条 `/1`**：`0.0.0.0/1` 与 `128.0.0.0/1`（这正是"双 1"注入的原理） | 第 11 章 |
| P2、P3 | P2 用子接口 `ge0/1.12` 与 `ge0/1.21`，P3 用 `G0/0.10` 与 `G0/0.20` | **不是错误，是记法差异**：手绘图用接口号泛指"互联口"，子接口号只是标签 | 以拓扑图的实际接口 `ge0/2` 为准；子接口号两端一致即可，与颜色无强制对应关系 | 第 0、4 章 |
| P10、P11 | vManage 的 VPN 0 用 `eth1`，vEdge 用 `ge0/x` | **不是错误**：不同设备型号的接口命名不同 | 控制器与 Edge 的 VPN 模型相同（VPN 0 传输、VPN 512 管理），只是接口名不同 | 第 9 章 |

> **怎么用这张表**
>
> 勘误分两类：**真正的错误**（P6 的 Public Address、P7 的 Router-ID 方向、P14 的掩码）与**简化或记法差异**（起源类型顺序、子接口号、接口命名）。前者必须改，后者要知道完整版是什么、以哪个为准。**本笔记对"官方文档本身自相矛盾"的项（TLOC 私有地址方向）不下结论，只说明现象并给出验证方法**。

### B.2 讲师留下的 7 个问号逐条回答 （补全）

**表 B-2　待解问题与回答索引**

| 编号 | 页码 | 问题 | 回答要点 | 详见 |
| --- | --- | --- | --- | --- |
| 1 | P2、P3 | 为什么 TLOC Extension 需要两条扩展链路？子接口 VLAN 号如何对应颜色与网段？ | 借用是双向的，且每条扩展链路只能承载一种颜色；TLOC 三元组要求颜色唯一，所以必须两条。子接口号只是标签，两端一致即可 | 第 4 章 |
| 2 | P6 | vEdge12 的 MPLS TLOC 的 Public Address 与 vEdge11 借用 `202.5.12.2` 不对称，是否笔误？ | 是笔误，正确值是 `101.4.11.2`。延伸 TLOC 的 Public Address 指向真实出口，Private 才是本端扩展链路地址 | 第 4 章、附录 B.1 |
| 3 | P7 | 第 9 条（vSmart Only）与 Edge 侧选路是什么关系？"同一台 Viptela 设备"以外的比较顺序是什么？ | vSmart 在属性不分高下时保留多条并下发（受 send-path-limit 限制），Edge 再选一次并安装（受 ecmp-limit 限制）。官方完整顺序比课堂多三步，起源类型也更细 | 第 6 章 |
| 4 | P9 | 图上那条红色路径由什么策略选出来？ | 三层决策：OMP 选路给候选集合 → 中心策略改写下一跳或过滤 → 本地策略与数据策略选具体隧道 | 第 8 章 |
| 5 | P12 | Hub-Spoke 场景下 OMP 下一跳具体怎么改？ | 在中心策略的控制策略里，匹配 Spoke 站点起源的路由，用 `set tloc-list` 把下一跳指向 Hub 的 TLOC 列表；并限制 Spoke 之间建隧道。别漏 `default-action accept` | 第 10 章 |
| 6 | P13 | "双 1"注入为什么是 OE2？passive-interface 与防御是什么关系？ | 重分发进 OSPF 的路由默认是外部类型 E2、种子度量 20，度量只取外部开销。passive-interface 只防"在该接口上冒充邻居"，完整防御还需谨慎重分发、认证与前缀过滤 | 第 11 章 |
| 7 | P14 | ISE 与 WLC 在 SD-WAN 中的位置？认证流量跨 Overlay 的可靠性怎么设计？ | 都在 Service VPN（VPN 10）内，属站点内设备。跨站点部署有三个风险：集中转发占隧道带宽、认证依赖 Overlay 形成循环、DHCP 与 DNS 依赖。建议关键服务本地化或准备带外备份路径 | 第 12 章 |

### B.3 读不出的页码与处理方式 （课堂笔记 P8、P15–P27）

原始笔记共 27 页，逐页看图后的结论是：

-   **有内容的页共 13 页**：P1–P7、P9–P14。全部内容（黑字课件、彩色手写批注、手绘图、官方拓扑图）都已整理进本笔记。
-   **空白页共 14 页**：P8、P15–P27。逐页确认过，这些页**只有水印与页脚页码**，没有任何正文、手写批注或拓扑。它们不是"读不出"，而是**确实没有内容**。

> **处理原则**
>
> 本笔记**不从空白页编造内容**。所有超出课堂原文的知识点都以 （补全） 标注，并在页脚列出依据的官方文档。如果你手里有另一份讲义覆盖了这些页，那部分内容才能补进来。

### B.4 本笔记对"拿不准"内容的处理 （补全）

**表 B-3　拿不准的内容与处理方式**

| 内容 | 不确定的原因 | 本笔记的处理 |
| --- | --- | --- |
| TLOC 私有地址比较方向 | 官方两篇文档表述相反 | 不下结论，说明现象，给出 `show omp routes` 验证方法 |
| `ecmp-limit` 默认值 | 不同版本与平台可能不同 | 写默认值 4，并明确要求以 `show running-config omp` 实际输出为准 |
| 控制策略语法 | 不同软件版本策略结构不同 | 给示意语法并注明"以 vManage 界面与版本文档为准"，只用于理解原理 |
| OMP 汇总命令 | vEdge 与 cEdge 语法不同 | 给 vEdge 示意并注明以设备实际提示为准 |
| 802.1X 在 Trunk 上的支持 | 各平台行为差异大 | 按课堂结论讲工程默认做法，并说明部分平台支持、需查官方文档 |
| PoE 功率标准 | 随 AP 型号变化 | 只给量级（约 15W、约 30W），明确以设备实际输出为准 |
| UDP 4500 是否出现 | 取决于路径上是否有 NAT | 说明两种封装形态，以实际抓包为准 |

本章小结

1.  真正的错误有三条：P6 的 Public Address、P7 的 Router-ID 方向、P14 的 ISE 掩码。
2.  简化或记法差异有五条：起源类型顺序、TLOC 私有地址方向、子接口号、接口命名、P13 的 `/1` 覆盖不全。
3.  讲师留下的 7 个问号全部已回答，对应章节见 B.2 表。
4.  空白页是 P8 与 P15–P27 共 14 页，确认无内容，本笔记不从中编造。
5.  对官方文档自相矛盾或版本差异的内容，本笔记只说明现象并给出验证方法，不下结论。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：课堂笔记里一共有几条真正的错误？分别是什么？

三条：P6 的 vEdge12 MPLS TLOC Public Address 应为 `101.4.11.2`；P7 的"Router-ID 越大越优"方向相反，官方是 System IP 最小者优；P14 的 ISE 标注 `/24` 与 Loopback `/32` 配置矛盾。

**为什么：** 其余几条属于简化或记法差异（起源类型顺序、子接口号、接口命名、`/1` 覆盖不全），不算错但要知道完整版是什么。

#### 问：为什么本笔记对"TLOC 私有地址比较方向"不下结论？

因为 Cisco 的两篇官方文档在这一步的表述互相矛盾：一处写最小者优，另一处写最大者优。

**为什么：** 整理者不替官方下结论，只说明现象并给出验证方法：看 `show omp routes` 里实际被标记为 `C` 的条目。这一步只在前面所有属性都相同且同站点多 TLOC 时才用到，实际很少走到。

#### 问：P8 与 P15–P27 这些页是"读不出"还是"没有内容"？

是确实没有内容：逐页看图确认这些页只有水印与页脚页码，没有正文、手写批注或拓扑。

**为什么：** 本笔记不从空白页编造内容，所有超出课堂原文的知识点都标注为"补全"并给出依据。

#### 问：Hub-Spoke 改下一跳时最容易漏掉什么？

最容易漏掉 `default-action accept`，导致未匹配的路由被默认丢弃，全网路由消失。

**为什么：** 策略匹配是逐条序列匹配，命中即执行动作，未命中时落到默认动作。另外只改下一跳不够，还要限制 Spoke 之间建隧道，否则隧道仍然全互联。

#### 问：为什么 P13 那两条静态路由里只写一条 `0.0.0.0/1` 是不够的？

因为 `0.0.0.0/1` 只覆盖 `0.0.0.0` 至 `127.255.255.255`，另一半地址空间仍走 `/0`。必须配 `0.0.0.0/1` 与 `128.0.0.0/1` 两条才能覆盖全部地址空间。

**为什么：** 这正是"双 1"注入的原理：两条 `/1` 比 `/0` 更具体，靠最长前缀匹配抢走全部流量。

## C 默认值、端口、报文与术语速查

> **本章目标**
>
> 把全书出现的端口、默认值、报文封装与术语收成一页字典；遇到"这个参数默认是多少""这个端口是干什么的""这个缩写是什么"时直接查这里，不必翻正文。

### C.1 端口速查 （补全）

**表 C-1　SD-WAN 常用端口**

| 端口 | 协议 | 用途 | 备注 |
| --- | --- | --- | --- |
| `12346` | UDP | 控制连接与数据面隧道的**基础端口** | vEdge 建立控制连接时先用它 |
| `12366`、`12386`、`12406`、`12426` | UDP | 端口跳跃时依次尝试的端口 | **防火墙必须全部放行**，只放行 12346 会出现间歇性故障 |
| `4500` | UDP | IPsec NAT-T 封装端口 | 穿越 NAT 时出现；无 NAT 时可能不出现 |
| `443` | TCP | vManage 的 Web 界面（HTTPS） | 管理员访问 |
| `23456` | TCP | vManage 的 `tls-port` 默认值 | 以设备实际输出为准 |
| （无独立端口） | — | NETCONF 跑在 DTLS/TLS 控制连接内的 SSH 会话里 | 不单独占用端口 |

> **port offset**
>
> 如果设备上配置了 port offset，上面 5 个端口会**整体加上偏移值**。写防火墙策略前，先在设备上用 `show control local-properties` 看 **Private Port 与 Public Port** 的实际取值。

### C.2 OMP 与 TLOC 默认值 （补全）

**表 C-2　OMP 参数默认值（以设备实际输出为准）**

| 参数 | 默认值 | 范围 | 作用 |
| --- | --- | --- | --- |
| OMP 的 AD | 250 | — | OMP 路由安装进路由表时的管理距离 |
| `send-path-limit` | 4 | 1 至 16 | 向对端通告的等价路由条数上限 |
| `ecmp-limit` | 4 | 1 至 16 | 本地路由表最多安装几条等价 OMP 路由 |
| `send-backup-paths` | 默认关闭 | — | 是否把备份路径也一并通告 |
| `graceful-restart` | 默认开启 | — | 会话中断期间保留路由并标为 STALE |
| `graceful-restart-timer` | 43200 秒（12 小时） | 1 至 604800 秒 | 保留 STALE 路由的时长，**由对端驱动** |
| `timers holdtime` | 60 秒 | — | 多久收不到对端报文就关闭 OMP 会话 |
| `timers advertisement-interval` | 1 秒 | — | 路由更新通告间隔 |
| OMP Preference | 0 | — | 越大越优；默认相同所以要显式调高才起作用 |
| `max-control-connections` | 2 | — | 本机最多建立几条到 vSmart 的控制连接 |

### C.3 BFD 默认值 （补全）

**表 C-3　BFD 默认参数（官方配置指南口径，以设备实际输出为准）**

| 参数 | 默认值 | 范围 | 含义 |
| --- | --- | --- | --- |
| Hello 间隔 | 1000 毫秒 | 100 至 300000 毫秒 | 多久发一个 BFD Hello |
| 检测倍数 | 7 | 1 至 60 | 连续丢失多少个 Hello 判定 down |
| AAR 轮询间隔 | 600000 毫秒 | — | 应用感知路由多久采集一次质量数据 |
| AAR 乘数 | 6 | — | 连续多少次超阈值才触发路径切换 |
| DSCP | 48 | — | BFD 报文在 Underlay 上的优先级标记 |
| PMTUD | 默认开启 | — | 路径 MTU 发现 |
| 期望隧道 MTU | 1472（有效约 1468） | — | 差值来自封装开销 |

### C.4 隧道接口服务与颜色 （补全）

**表 C-4　allow-service 的默认与可配置项**

| 项目 | 内容 |
| --- | --- |
| 默认放行 | DHCP（v4 与 v6）、DNS、HTTPS、ICMP |
| **不可关闭** | DHCP、DNS、NTP、STUN（STUN 是 NAT 探测的基础） |
| 可配置的服务名 | `all`、`bfd`、`bgp`、`dhcp`、`dns`、`https`、`icmp`、`netconf`、`ntp`、`ospf`、`sshd`、`stun` |
| 默认不放行 | SSH、NETCONF、SNMP、BFD、BGP、OSPF 等 |

**表 C-5　官方预定义 color 取值**

| 类别 | 取值 | 典型用途 |
| --- | --- | --- |
| 专线类 | `mpls`、`metro-ethernet` | 运营商专线、二层专线 |
| 互联网类 | `public-internet`、`biz-internet` | 公网与企业级互联网接入 |
| 蜂窝类 | `3g`、`lte` | 备份链路 |
| 自定义类 | `private1` 至 `private6`、`custom1`、`custom2`、`custom3` | 不便公开的专线、按策略分档 |
| 等级类 | `blue`、`bronze`、`gold`、`green`、`red`、`silver` | 按业务等级命名 |
| 默认类 | `default` | 未分类链路 |

> **color 只是标签**
>
> color 不决定封装、不决定加密、不决定 QoS，也不决定链路好坏。它唯一的作用是**被 TLOC 路由携带、被策略匹配、被 `show` 命令显示**。把颜色改成 gold 并不会让这条链路变优先——优先与否由 OMP 选路与策略决定。

### C.5 报文封装速查 （课堂笔记 P7）

**数据面封装（课堂原文）**

```
| ip | udp 4500 | esp | Label | ip | data |
```

**表 C-6　封装各层速查**

| 层 | 内容 | 关键点 |
| --- | --- | --- |
| 外层 IP | 两端 TLOC 的公网地址 | Underlay 视角；中间运营商只看得到这一层 |
| UDP 4500 | NAT-T 封装 | 有 NAT 时出现；无 NAT 时可能没有 |
| ESP | IPsec 加密与完整性保护 | 抓包时还会看到 ESP 尾部、ICV 与 IV |
| Label | Overlay 标签 | 数据面区分 VPN 的唯一依据，系统自动分配 |
| 内层 IP 与 data | 原始业务包 | 源目是业务网段地址 |

### C.6 术语表 （补全）

TLOC（Transport LOCator）

传输定位符，标识一个隧道端点。由 System IP、Color、Encapsulation 三元组唯一确定，是 OMP 路由的下一跳。

TLOC Extension

让一台只接了一条 WAN 的设备"借用"同站点另一台设备的 WAN，从而获得第二个 TLOC。L2 用 `tloc-extension`，L3 必须走 GRE。

OMP（Overlay Management Protocol）

SD-WAN 的控制面路由协议，跑在 Edge 与 vSmart 之间的控制连接上，AD 默认 250。Edge 之间不使用 OMP 交换路由。

vRoute

OMP 路由的官方称呼，强调它是由"路由 + TLOC"组成的元组（route-TLOC tuple）。

System IP

设备在 Overlay 里的身份标识，全网唯一，不需要在 Underlay 可路由。TLOC 三元组的组成部分。

Color

给 WAN 链路打的逻辑标签，用于策略匹配与选路。它不决定封装、加密或 QoS。

BFD（Bidirectional Forwarding Detection）

双向转发检测，跑在每条数据面隧道里，用于快速故障检测与链路质量测量。TLOC 是否可达由它决定。

AD（Administrative Distance）

管理距离。同一个前缀被多种来源学到时，AD 小的进路由表。OMP 为 250。

STALE 路由

graceful restart 期间保留的旧路由，标记为 S。OMP 选路时 ACTIVE 永远优于 STALE。

AAR（Application-Aware Routing）

应用感知路由，根据丢包、时延、抖动等质量数据为应用选择路径。

LWA / CWA

本地 Web 认证与集中 Web 认证。前者由本地设备做认证，后者由 ISE 集中做认证。

集中转发 / 本地转发

无线业务流量由 WLC 集中转发，或在 AP 本地直接桥接。对应 AP 端口形态分别是 Access 与 Trunk（Native 管理 VLAN）。

本章小结

1.  端口：基础端口 12346，跳跃端口 12366、12386、12406、12426 必须全部放行；NAT 穿越用 UDP 4500。
2.  OMP 关键默认值：AD 250、send-path-limit 4、ecmp-limit 4、graceful-restart-timer 43200 秒且由对端驱动。
3.  BFD 关键默认值：Hello 1000 毫秒、检测倍数 7、DSCP 48、PMTUD 开启、期望隧道 MTU 1472。
4.  allow-service 默认只放行 DHCP、DNS、HTTPS、ICMP；DHCP、DNS、NTP、STUN 不可关闭。
5.  封装六层：外层 IP、UDP 4500、ESP、Label、内层 IP、data。
6.  所有默认值都请以设备实际输出为准，不同版本与平台可能不同。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：防火墙只放行 UDP 12346 会出什么问题？

可能出现"有时能连上、有时连不上"的间歇性故障，因为 vEdge 在 12346 失败后会依次尝试 12366、12386、12406、12426。

**为什么：** 端口跳跃是 vEdge 的容错机制，用来绕过中间设备对特定端口的阻断。若配置了 port offset，这 5 个端口会整体偏移，务必用 `show control local-properties` 确认实际取值。

#### 问：隧道接口上默认放行哪些服务？哪些不能关闭？

默认放行 DHCP（v4 与 v6）、DNS、HTTPS、ICMP；DHCP、DNS、NTP、STUN 这四项不能被关闭。

**为什么：** STUN 不能关闭是因为它是 vBond 探测公网地址与端口、实现 NAT 穿越的基础。这也解释了为什么刚配好隧道能 ping 通但 SSH 不上——SSH 默认没放行。

#### 问：graceful-restart-timer 默认多久？由谁决定？

默认 43200 秒（12 小时），范围 1 至 604800 秒；由对端驱动——Edge 等 vSmart 上配的值，vSmart 等 Edge 上配的值。

**为什么：** 排错时如果控制面长时间保留大量 STALE 路由，应该去查对端配置的定时器，而不是改本机。

#### 问：期望隧道 MTU 1472、有效约 1468，差值从哪来？

差值来自封装开销：外层 IP、UDP、ESP、Label 等各层都会占用字节。

**为什么：** 这意味着一个 1500 字节的普通业务包在隧道里会被分片或丢弃。PMTUD 默认开启能自动探测，但中间设备封死 ICMP 时 PMTUD 失效，表现为"小包通、大包不通"。

#### 问：Label 这一层在数据面起什么作用？

Label 在数据面区分 VPN：同一个隧道里可以同时跑多个 VPN 的流量，对端按标签把包送进对应的 Service VPN。

**为什么：** 没有标签就无法区分 VPN，因为不同 VPN 的地址可以重叠。Label 由系统自动分配，无需手工规划，在 `show omp routes` 的 LABEL 列能看到。

#### 问：把 WAN 口的 color 改成 gold，这条链路会变优先吗？

不会。color 只是标签，不决定封装、加密、QoS 或链路好坏。

**为什么：** 它唯一的作用是被 TLOC 路由携带、被策略匹配、被 `show` 命令显示。优先与否由 OMP 选路（Preference、起源类型、度量等）与策略决定。

## 来源

1.  WOLF-LAB 网络技术实验室，《SD-WAN》课堂笔记（27 页，2026-05-07，金弋然）。本笔记的骨架、实验拓扑、手绘图与全部课堂原文来源；其中 P1–P7、P9–P14 有内容，P8 与 P15–P27 为空白页。
    用户上传文档 · SD-WAN.pdf
2.  Cisco SD-WAN Onboarding Guide — Ports Used by Edge Devices（控制连接基础端口 UDP 12346、端口跳跃 12366/12386/12406/12426、数据面隧道端口与 NAT-T UDP 4500）。
    [https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/firewall-ports-for-deployments/ports-used-by-edge-devices.html](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/firewall-ports-for-deployments/ports-used-by-edge-devices.html)
3.  Cisco SD-WAN Routing Configuration Guide — OMP Route Advertisements（OMP 路由与 TLOC 路由的属性清单、route-TLOC 元组、水平分割与 OMP 参数）。
    [https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/OMP-routing-protocol-ref/omp-route-advertisements.html](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/OMP-routing-protocol-ref/omp-route-advertisements.html)
4.  Cisco 文档 217479 — OMP Best Path Selection Peculiarities and Analysis（OMP 最佳路径完整顺序、ACTIVE 与 STALE、System IP 与 TLOC 私有地址比较、send-path-limit）。
    [https://www.cisco.com/c/en/us/support/docs/routers/sd-wan/217479-omp-best-path-selection-peculiarities-an.html](https://www.cisco.com/c/en/us/support/docs/routers/sd-wan/217479-omp-best-path-selection-peculiarities-an.html)
5.  Cisco 文档 220333 — Configure Layer 3 TLOC Extension（tloc-extension-gre-to 与 tloc-extension-gre-from xconnect 的用法、拥有方接口不开隧道）。
    [https://www.cisco.com/c/en/us/support/docs/routers/sd-wan/220333-configure-layer-3-tloc-extension.html](https://www.cisco.com/c/en/us/support/docs/routers/sd-wan/220333-configure-layer-3-tloc-extension.html)
6.  Cisco SD-WAN Routing Configuration Guide — Configure BFD Using a Configuration Group（BFD 默认 Hello 间隔、检测倍数、AAR 轮询间隔与乘数、DSCP、PMTUD 与期望隧道 MTU）。
    [https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/bfd/configure-bfd-using-a-configuration-group.html](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/bfd/configure-bfd-using-a-configuration-group.html)
7.  Cisco 文档 214509 — Troubleshoot Control Connections（控制连接前提、错误码 DCONFAIL、DISTLOC、BDSGVERFL、LISFD、VM\_TMO、DISCVBD、SYSIPCHNG 与证书、时间要求）。
    [https://www.cisco.com/c/en/us/support/docs/routers/sd-wan/214509-troubleshoot-control-connections.html](https://www.cisco.com/c/en/us/support/docs/routers/sd-wan/214509-troubleshoot-control-connections.html)

笔记中的配置示例、拓扑与手绘图解读均取自课堂笔记；标注为"补全"的段落由整理者依据上述 Cisco 官方文档补充，仅供学习参考。命令语法、默认值与端口在不同的软件版本与平台（vEdge 与 cEdge）之间可能存在差异，生产环境请以实际设备版本与官方文档为准。标注为"勘误"的地方是课堂示例中的不严谨或笔误，正确说法已在正文中给出。
