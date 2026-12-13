CCIE Security / RS 方向 · IPSec 专题 第 2 讲

# IPSec-2 完整学习笔记

本笔记由 **25 页**课堂笔记逐页整理而来，补全了讲师省略的报文格式、默认值、对比表与协商流程，共 **14** 章 + **3** 个附录、**110** 道带解析的自测题。

-   **来源：** 课堂笔记 25 页
-   **课程：** IPSec 系列第 2 讲（GRE / DMVPN / VRF）
-   **难度：** CCNP → CCIE
-   **章节：** 14 章 + 3 附录
-   **自测题：** 110 道（含解析）
-   **表格：** 71 张
-   **代码块：** 64 个
-   **图示：** 9 张

## 00 阅读指南与本讲地图

> **本章目标**
>
> 搞清楚这一讲在 IPSec 系列里的位置、它要解决什么问题、整份笔记怎么用。先读完本章，你后面每一章都会知道自己站在知识链的哪一环。

### 0.1 本讲在 IPSec 系列中的位置 （课堂笔记 P1）

本讲是 IPSec 系列课程的第 2 讲。第 1 讲（详见 IPSec-1 笔记）讲的是**IPSec 本身**：密码学基础、IPSec 框架（AH/ESP、传输模式与隧道模式）、IKE 两个阶段的协商过程、手工配置 SA、用 Crypto Map 自动协商、SA 生命周期与排错。

第 1 讲结束时，你能做到的是：**两台固定 IP 的路由器之间，建立一条加密隧道，互通两个网段**。但真实的企业网络马上会提出三个第 1 讲完全没回答的问题——这就是本讲的开篇三问：

**表 0-1　讲师开篇提出的三个需求（课堂笔记 P1）**

| 需求 | 直觉做法 | 为什么做不到 | GRE 的回答 |
| --- | --- | --- | --- |
| 站点与站点之间想要运行 IGP（OSPF/EIGRP） | 在物理口上宣告网段 | IGP 邻居必须**匹配到接口**；公网口是运营商的，你不可能在上面跑自己的 IGP | 造一个**独立的 Tunnel 接口**，在 Tunnel 口上跑 IGP |
| 站点之间想要跑组播（PIM、HSRP、DHCP 中继） | 在物理口上开启 PIM | Internet 是 NBMA 网络，**不支持组播**，组播包出不去 | 把组播/广播**封装在单播包内**穿越 NBMA |
| 针对 VPN 流量做 QoS | 在公网口上挂 Policy-Map | IPSec 封装发生在 QoS 分类**之前**（封装优先于 WFQ/LLQ/WRED），分类器只能看到密文 | 在 Tunnel 口上挂 Policy-Map，匹配的是**封装前的内层流量** |

> **一句话总纲**
>
> 本讲的主线是：**GRE 解决"能不能跑路由协议/组播/QoS"，IPSec 解决"安不安全"，DMVPN 解决"多站点怎么省隧道、怎么 ZTP、怎么 Spoke 直连"，VRF 解决"分支站点怎么被管控、怎么多租户"**。四件事层层递进，缺一不可。

### 0.2 本讲知识地图

整讲 25 页笔记可以重排成下面这张地图。你在学任何一章之前，先看一眼它在地图上的位置：

**图 0-1　本讲知识链：从 GRE 到 VRF**

```mermaid
flowchart TD
  Q["三个需求<br/>IGP 组播 QoS"] --> GRE["GRE 基础<br/>协议号 47 封装格式 MTU keepalive"]
  GRE --> ORDER["封装顺序<br/>先 GRE 后 IPSec 还是反过来"]
  ORDER --> PROT["三种保护方式<br/>Crypto Map Profile Smart Default"]
  PROT --> VTI["VTI<br/>SVTI 与 DVTI"]
  VTI --> DMVPN["DMVPN 架构<br/>NBMA 与 NHRP 与四组件"]
  DMVPN --> P1["第一阶段<br/>Hub mGRE Spoke 点到点"]
  P1 --> P2["第二阶段<br/>Spoke mGRE 路由下一跳"]
  P2 --> P3["第三阶段<br/>NHRP 重定向与捷径切换"]
  P3 --> OPS["运行维护<br/>验证 排错 throttle 组播放大"]
  OPS --> VRF["网络虚拟化<br/>VLAN 与 VRF"]
  VRF --> FVRF["FVRF<br/>公网接口进 VRF"]
  FVRF --> IVRF["IVRF<br/>隧道接口进 VRF 多租户"]
```

上半部分是"技术原理与配置"，下半部分是"运维与进阶"。任何一章学不动时，回到这张图看看它前后的依赖。

### 0.3 章节导航

**表 0-2　章节与课堂笔记页码对照**

| 章 | 标题 | 对应课堂笔记 | 类型 |
| --- | --- | --- | --- |
| 00 | 阅读指南与本讲地图 | P1 概览 | 导航 |
| 01 | GRE 基础：需求、报文格式与基础配置 | P1、P2、P3 | 原理 + 配置 |
| 02 | GRE 与 IPSec 的封装顺序与感兴趣流 | P4、P5 | 原理 |
| 03 | 三种保护方式：Crypto Map、Profile 与 Smart Default | P6 | 配置 |
| 04 | VTI：SVTI 与 DVTI | P7、P8 | 配置 |
| 05 | DMVPN 架构：NBMA、NHRP 与实验拓扑 | P8、P9、P10 | 原理 |
| 06 | DMVPN 演进：从 GRE over IPSec 到第三阶段 | P10、P11 | 原理 |
| 07 | 第一阶段：配置、注册流程与验证 | P12、P13 | 配置 + 验证 |
| 08 | 第二阶段：Spoke 直连与路由协议调整 | P13、P14、P15 | 配置 |
| 09 | 第三阶段：NHRP 重定向与捷径切换 | P16、P17 | 进阶 |
| 10 | 运行维护：验证、排错、throttle 与组播放大 | P14、P15、P17 | 运维 |
| 11 | 网络虚拟化与 VRF | P17、P18、P19、P20 | 进阶 |
| 12 | FVRF：公网接口进 VRF | P20、P21、P22、P25 | 进阶 |
| 13 | IVRF：隧道接口进 VRF 与多租户 | P23、P24 | 进阶 |
| 附录 A | 完整实验配置脚本 | 全讲 | 工具 |
| 附录 B | 命令、默认值与参数速查 | 全讲 | 工具 |
| 附录 C | CCIE 考点清单与学习路线 | 全讲 | 工具 |

### 0.4 四个实验拓扑

本讲共出现四张拓扑图，后面各章都会反复用到，建议先记住它们的关系：

**表 0-3　四个实验拓扑及其用途**

| 拓扑 | 出现页 | 设备与地址 | 用途 |
| --- | --- | --- | --- |
| GRE 两点拓扑 | P1、P2、P5 | R3—R1（10.1.13.0/24），R1 公网 202.100.1.1，R2 公网 61.128.1.2，Tunnel 10.1.12.0/24 | 讲 GRE 基础、Crypto Map、Profile、SVTI |
| DMVPN 三站点拓扑 | P9、P14、P20、P23 | 总部 R1/R4、Internet 三 VLAN（202/61/172）、分支一 R2/R5、分支二 R3/R6，隧道网段 10.1.123.0/24 | 讲三个阶段的 DMVPN 与 FVRF/IVRF |
| VRF Trunk 拓扑 | P19 | R5 子接口 G0/0.10~.40（192.168.10~40.254），接 SW1 四个 VLAN，R1~R4 为对端 | 讲 VRF 的配置与验证 |
| IVRF 双 VRF 双隧道 | P23、P24 | 同一台路由器上 IVRF（Tunnel0，key 123，10.1.123.0/24）与 IVRF2（Tunnel1，key 234，10.1.234.0/24） | 讲多租户与共享加密 |

> **实验提示**
>
> 建议按"GRE 两点 → DMVPN 三站点 → VRF → FVRF → IVRF"的顺序搭实验。DMVPN 的三个阶段**共用同一套拓扑**，只是 tunnel 模式和 NHRP 命令不同，逐阶段改造最省时间。

### 0.5 笔记的标记约定

课堂笔记用颜色区分配置块，本笔记沿用这套约定，并在代码块里用注释还原：

-   **蓝色**：ISAKMP/IKE 相关命令（policy、key、keyring）；
-   **绿色**：IPSec transform-set 相关；
-   **橙色**：crypto ipsec profile 相关；
-   **黑色**：接口与 tunnel 命令；
-   **红色**：讲师手写批注，本笔记统一放进 `note` 框，并注明"课堂笔记原文"。

本笔记的正文还使用了四种提示框：`关键点`（必须记住的结论）、`易错点`（考试和排错最常踩的坑）、`课堂示例勘误`（笔记里写错或不严谨的地方）、`实验提示`（怎么做实验、去哪看结果）。

> **课堂笔记原文**
>
> 笔记 P1 右侧写的是"Internet是一个NBMA的网络 / 支持单播 / 不支持组播"。这句话是整个 DMVPN 章节的地基：正因为 Internet 是 NBMA，GRE 才要把组播封装成单播，NHRP 才需要做"地址到 NBMA 地址"的解析。

### 0.6 怎么用这份笔记

1.  **先读原理章**（01、02、05、06）。这四章讲"为什么"，不读懂它们，后面的配置命令只能死记。
2.  **再动手配置**（03、04、07、08、09）。每章都给了完整配置与验证命令，照着敲一遍，用 `show` 命令对照期望输出。
3.  **最后做运维与进阶**（10～13）。这部分是 CCIE 拉分的地方：排错思路、throttle 调优、VRF 隔离。
4.  **每章末尾先做自测题**，再展开答案。答不上来的，回到对应小节重读。

> **易错点**
>
> 本讲命令量很大，但**真正决定你会不会的是三个词**：`tunnel mode`（gre ip / gre multipoint / ipsec ipv4）、`tunnel vrf`（封装后查哪个路由表）、`ip nhrp nhs / map / redirect / shortcut`。把这三组命令的语义分清，DMVPN 的所有变体都能推出来。

本章小结

1.  本讲承接 IPSec-1：第 1 讲解决"两点加密互通"，本讲解决"IGP/组播/QoS、多站点、ZTP、Spoke 直连、分支管控"。
2.  主线是 GRE → 封装顺序 → 三种保护方式 → VTI → DMVPN 三阶段 → 运维 → VRF/FVRF/IVRF。
3.  四张实验拓扑贯穿全讲，DMVPN 三阶段共用一套拓扑。
4.  颜色约定：蓝 IKE、绿 transform-set、橙 profile、黑接口、红色为讲师批注。
5.  Internet 是 NBMA 网络（支持单播、不支持组播）是 DMVPN 一切设计的出发点。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：为什么"在公网口上跑 IGP"这条路上不通，而必须引入 GRE？

因为 IGP 邻居关系必须建立在**接口**上（`network` 宣告要匹配接口地址，邻居靠接口的 Hello 包建立）。公网口是运营商的，你既不能在上面跑自己的 IGP，也没有对端设备愿意与你建立邻居。GRE 造出一个**独立的 Tunnel 接口**，两端 Tunnel 口互为邻居，IGP 就有了落点。

**为什么：** 课堂笔记原文："宣告网段（需要匹配到接口）→ 如果有一个独立的接口运行IGP就好了"。这正是 GRE 存在的第一个理由。

#### 问：为什么 GRE 能让组播穿过 Internet？

GRE 把内层的组播/广播包**整体封装进一个外层单播 IP 包**（外层源目都是公网单播地址）。Internet 上的路由器只看到单播包，按普通路由转发，组播就"搭便车"过去了。到达对端后剥掉外层头，内层组播恢复原样。

**为什么：** 笔记 P1 写明："Internet是一个NBMA的网络 / 支持单播 / 不支持组播"，而 GRE 特性里写"可以把 组播/广播 封装在单播包内穿越NBMA网络"。

#### 问：为什么 QoS 必须在 Tunnel 口上做，而不能在公网口上做？

因为 **IPSec 封装优先于 WFQ/LLQ/WRED**：报文先被加密封装，再进入 QoS 队列。公网口上看到的已经是密文，分类器无法区分内层业务。Tunnel 口上匹配的是封装前的内层流量，分类才准确。

**为什么：** 笔记 P1 第 3 问："需要有接口调用策略（IPSec封装优先于WFQ、LLQ、WRED）→ 如果有一个独立的接口调用Policy-Map就好了"。

#### 问：DMVPN 的四个组件里，哪些是必选、哪些是可选？

必选：**mGRE** 与 **NHRP**；可选：**IPSec** 与 **IGP**。

**为什么：** 笔记 P10 原文："DMVPN的四个组件：必选：mGRE、NHRP；可选：IPSec、IGP"。mGRE 提供多点隧道，NHRP 提供地址解析，这两样缺一不可；IPSec 提供安全，IGP 提供路由，都可以按需取舍。

#### 问：本讲讲的 DMVPN 三个阶段，划分依据是什么？

划分依据是**Spoke 之间如何直接通信**：第一阶段 Spoke 访问 Spoke **必须经过 Hub**；第二阶段 Spoke 用 mGRE 并**靠调整路由协议下一跳**实现直连；第三阶段靠 **NHRP 重定向 + 捷径切换**实现直连。

**为什么：** 笔记 P10/P11 原文对比：第一阶段"Spoke访问Spoke必须经过Hub"；第二阶段"通过调整路由协议的下一跳实现Spoke直接访问Spoke"（原文有删除线）；第三阶段"通过NHRP重定向和捷径切换实现Spoke直接访问Spoke"。

## 01 GRE 基础：需求、报文格式与基础配置

> **本章目标**
>
> 讲清 GRE 到底封装了什么、头部每个字段什么意思、为什么 MTU 会变成 1476、keepalive 与 tunnel up/down 的关系，并能用 `show interface Tunnel` 读懂每一条输出。

### 1.1 GRE 是什么 （课堂笔记 P1、P3）

**GRE（Generic Routing Encapsulation，通用路由封装）**是一种**三层隧道封装技术**：把一个完整的 IP 报文当作载荷，外面再套一层新的 IP 头，中间夹一个 GRE 头。它**不加密**，只负责"搬运"。

笔记给出的定义性描述有六条，每一条都对应一个考点：

**表 1-1　GRE 六条特性与考点**

| 课堂笔记原文 | 含义与考点 |
| --- | --- |
| 基于 IP，协议号 47 | GRE 直接封装在 IP 之上，IP 头 Protocol 字段填 **47**。抓包时看到 `proto=47` 就是 GRE；写 ACL 匹配 GRE 要用 `permit gre` |
| Tunnel 口的 CDP 默认关闭 | 隧道口不参与邻居发现，避免把隧道端点的链路信息泄露给对端 |
| 默认不协商（没有管理协议），只要 tunnel destination 有路由，即显示为 up | GRE 是**无状态**的：两端从不互相打招呼，**line protocol 的 up 只代表"本端认为目的可达"**，不代表对端真的存在。这是 GRE 最经典的排错陷阱 |
| 可以人为添加 keepalive | 用 `keepalive` 让隧道口周期性地探测对端，对端无响应就把 tunnel 置 down，从而让 IGP 感知链路故障 |
| 可以把 组播/广播 封装在单播包内穿越 NBMA 网络 | 这是 GRE 相对 IPSec 的最大价值：**IPSec 的感兴趣流只能匹配单播**，GRE 却能承载组播与广播 |
| 不要把 Tunnel Source 放进 IGP！！！ | 红色三连强调。若把 tunnel source 所在网段宣告进跑在隧道上的 IGP，会造成**递归路由**：隧道目的地的路由是从隧道里学来的，隧道自己又依赖这条路由，结果隧道反复 up/down |

> **关键点**
>
> 把"默认不协商"记牢：`show interface Tunnel0` 显示 `up/up` 只说明**本机有到 tunnel destination 的路由**。对端可以根本不存在，隧道照样 up。要验证真连通，必须 `ping` 隧道地址或看 IGP 邻居。

### 1.2 GRE 报文格式：4 字节头与 flag 位 （课堂笔记 P2）

笔记 P2 只写了"flag位：标识某个功能是否开启"。补全 GRE 头部（RFC 2784 基础头 + RFC 2890 扩展）：

**表 1-2　GRE 头部字段（4 字节固定头 + 可选扩展）**

| 字段 | 长度 | 含义 |
| --- | --- | --- |
| C（Checksum Present） | 1 bit | 置 1 表示后面带 Checksum 与 Offset 字段（共 4 字节）。思科默认**不**开启 |
| K（Key Present） | 1 bit | 置 1 表示带 Key 字段（4 字节），用来区分同源同目的的多条隧道 |
| S（Sequence Number Present） | 1 bit | 置 1 表示带 Sequence Number（4 字节），用于保序 |
| Reserved | 9 bit | 保留，必须为 0 |
| Version | 3 bit | 版本号，GRE 为 **0**；PPTP 用 1，L2TP/增强型 GRE（EoMPLS）用 3 |
| Protocol Type | 2 字节 | 内层协议号，**IPv4 = 0x0800**，IPv6 = 0x86DD，PPP = 0x880B，透明以太网桥接 = 0x6558 |
| Checksum + Offset | 4 字节（可选） | 仅当 C=1 时存在 |
| Key | 4 字节（可选） | 仅当 K=1 时存在，对应 `tunnel key` |
| Sequence Number | 4 字节（可选） | 仅当 S=1 时存在 |

因此一条**最简单的 GRE 头只有 4 字节**：2 字节标志与版本 + 2 字节协议类型。带 `tunnel key` 时变成 8 字节。

> **易错点**
>
> GRE 的 Key 字段与 IPSec 的 Key 毫无关系，也**不是**加密密钥，它只是一个 32 位标识，用于在同一个源目 IP 对之间区分多条隧道。本讲 P23 的 IVRF 双隧道就是靠 `tunnel key 123` / `tunnel key 234` 区分。

### 1.3 封装前后报文长什么样 （课堂笔记 P1、P2）

笔记 P1 给了五行报文，是理解"外层负责路由、内层负责业务"的最佳材料。逐行解读：

**表 1-3　五行报文示例的解读**

| 笔记原文报文 | 内层含义 | 说明 |
| --- | --- | --- |
| `sip 202.100.1.1 dip 61.128.1.2 | GRE | sip 10.1.12.1 dip 10.1.12.2 | icmp echo` | 隧道口互访 | 内层源目是 Tunnel 口地址，外层是公网地址。这是最基本的"隧道通了" |
| `... | GRE | sip 172.16.1.1 dip 172.16.2.2 | icmp echo` | R1 内网 ↔ R2 内网 | 内层源目是两侧站点的 Loopback，说明**路由已经把内网流量送进了隧道** |
| `... | GRE | sip 172.16.3.3 dip 172.16.2.2 | icmp echo` | R3 内网 ↔ R2 内网 | R3 与 R1 在同一站点，流量先到 R1 再进隧道——隧道对站点内是透明的 |
| `... | GRE | sip 10.1.12.1 dip 255.255.255.255 | icmp echo` | 受限广播 | 广播也能穿越 Internet，因为**外层是单播**。这是 GRE 能跑 DHCP 中继、HSRP 的原因 |
| `... | GRE | sip 10.1.12.1 dip 224.0.0.5 | icmp echo` | OSPF 组播 | 224.0.0.5 是 AllSPFRouters。OSPF Hello 靠它建立邻居，**没有 GRE 就跨不了 NBMA** |

P2 另有两行被红色手绘圈出的报文，讲的是**回程的解封装**：

**笔记 P2 红圈内的两行报文：封装与解封装**

```
! 封装后（在 Internet 上看到的包）
| sip: 202.100.1.1 dip: 61.128.1.2 | gre | sip: 61.128.1.2 dip: 202.100.1.1 | data |

! 剥掉外层 IP 头与 GRE 头后（对端 R2 实际收到的包）
| sip: 61.128.1.2 dip: 202.100.1.1 | data |
```

红色箭头从第二行指向左侧，意思是"把外层头去掉，就得到原始包"。要点是：**外层地址在隧道两端互换，内层地址才是业务地址**。中间设备只认外层。

### 1.4 MTU：1476 + 24 是怎么来的 （课堂笔记 P2）

笔记写的是"IP MTU 1500 / 1476 + 24"。展开算一遍：

**表 1-4　GRE 封装的字节开销**

| 部分 | 字节 | 说明 |
| --- | --- | --- |
| 原始 IP 报文上限 | 1500 | 以太网 MTU |
| 新 IP 头 | 20 | 外层 IP 头（无选项） |
| GRE 头 | 4 | 无 Checksum/Key/Sequence 的最小头 |
| 合计开销 | 24 | 所以内层可用 MTU = 1500 − 24 = **1476** |

这带来三个必须知道的后果：

-   **Tunnel 口 MTU 默认 1476**（思科会自动按外层 MTU 扣掉 24）。可在接口下用 `mtu 1400` 手动调小，给后续 IPSec 封装留余量——本讲后面 GRE over IPSec 会再叠加 ESP 开销（约 36～74 字节），所以实战里常把 tunnel MTU 设成 1400 甚至 1380。
-   **分片与 DF 位**：如果内层报文带 DF=1 且超过外层 MTU，路由器会丢弃并回 ICMP Fragmentation Needed。若中间路径过滤了 ICMP，就会出现"小包通、大包不通"的经典故障。
-   **TCP MSS**：可在 tunnel 口配置 `ip tcp adjust-mss 1360`，让 TCP 握手阶段就协商出不会被分片的大小，这是最省事的解法。

> **实验提示**
>
> 验证 MTU 的办法：`ping 10.1.12.2 source 172.16.1.1 size 1476` 应该通，`size 1477` 应该不通（默认 DF 置位）。如果 `1477` 也通，说明外层 MTU 不是 1500，或者中间路径更大。

### 1.5 点到点 GRE 与多点 GRE （课堂笔记 P2）

笔记用了一个很好的类比：**点到点 GRE 像机场小地铁，多点 GRE 像城市地铁**。小地铁只有两站，一对一、线路固定；城市地铁有很多站，任意两站之间都能直达，靠的是"线路图"而不是"专车"。

**表 1-5　点到点 GRE 与多点 GRE 对比**

| 维度 | 点到点 GRE（`tunnel mode gre ip`） | 多点 GRE（`tunnel mode gre multipoint`） |
| --- | --- | --- |
| 必须配的 | `tunnel source` + `tunnel destination` | 只有 `tunnel source`，**不配 destination** |
| 对端怎么找 | 静态写死 | 靠 **NHRP** 动态解析 |
| 一端能连几个对端 | 1 个 | 多个 |
| 新增站点 | 两端都要改配置 | Hub 不用改，Spoke 自己做注册（ZTP） |
| 本讲用在哪 | GRE 基础实验、DMVPN 第一阶段的 Spoke | DMVPN 的 Hub，以及第二/第三阶段的 Spoke |

### 1.6 基础配置与 keepalive （课堂笔记 P3）

**R1 的 GRE 基础配置（课堂笔记 P3）**

```
! R1：公网口 202.100.1.1，对端 R2 公网 61.128.1.2
interface Tunnel0
 no shutdown
 tunnel mode gre ip
 tunnel source 202.100.1.1
 tunnel destination 61.128.1.2
 ip address 10.1.12.1 255.255.255.0
 keepalive 5   ! 人为添加keepalive（默认10）
```

**R2 的 GRE 基础配置（课堂笔记 P3）**

```
! R2：公网口 61.128.1.2，对端 R1 公网 202.100.1.1
interface Tunnel0
 no shutdown
 tunnel mode gre ip
 tunnel source 61.128.1.2
 tunnel destination 202.100.1.1
 ip address 10.1.12.2 255.255.255.0
 keepalive 5   ! 人为添加keepalive（默认10）
```

逐条解释：

-   `tunnel mode gre ip`：默认就是它，写不写都行；`ip` 表示内层承载 IPv4。要跑 IPv6 用 `tunnel mode gre ipv6`。
-   `tunnel source` / `tunnel destination`：**必须成对互指**——R1 的 destination 就是 R2 的 source。**顺序不能颠倒**，否则隧道 up 但流量不通。
-   `ip address`：隧道口的地址，两端必须在**同一网段**（10.1.12.0/24），否则路由学不到。
-   `keepalive 5`：每 5 秒发一个探测，连续 3 次无应答就置 down（默认 10 秒）。keepalive 只在**点到点**隧道上生效，mGRE 不支持。

> **易错点**
>
> keepalive 是**单端生效**的：只要一端配置，就会向对端发探测；两端都配就是互相探测。对端若没有配置 keepalive，它收到探测后依然会回复，所以一般两端都配一致的值。

### 1.7 验证命令与期望输出

**GRE 隧道状态与参数验证**

```
R1# show ip interface brief | include Tunnel
Tunnel0      10.1.12.1     YES manual up   up

R1# show interface Tunnel0
Tunnel0 is up, line protocol is up
  Hardware is Tunnel
  Internet address is 10.1.12.1/24
  MTU 17916 bytes, BW 100 Kbit/sec, DLY 50000 usec
  Tunnel source 202.100.1.1 (GigabitEthernet0/1), destination 61.128.1.2
  Tunnel protocol/transport GRE/IP
  Tunnel TTL inheritance, transport address configured
  Tunnel transport MTU 1476 bytes
  Tunnel transmit bandwidth 8000 (kbps)
  Tunnel receive bandwidth 8000 (kbps)
  Keepalive set (5 sec), retries 3
  ...
```

怎么读这几行：

**表 1-6　`show interface Tunnel0` 关键行解读**

| 输出行 | 说明 | 排错用途 |
| --- | --- | --- |
| `Tunnel0 is up, line protocol is up` | 接口已 `no shutdown` 且**本机**有到 destination 的路由 | 不 up 先查 destination 是否可达 |
| `Tunnel source ... , destination ...` | 外层源目。括号里的接口名表示 source 解析到了哪个物理口 | 源目写反、对端地址写错都能一眼看出 |
| `Tunnel protocol/transport GRE/IP` | 内层协议 GRE、外层承载 IP | 若是 `GRE/Multipoint` 说明是 mGRE |
| `Tunnel transport MTU 1476 bytes` | 外层链路的可用 MTU（已扣除 GRE 24 字节） | 大包不通时看这里 |
| `Keepalive set (5 sec), retries 3` | keepalive 间隔与重试次数 | 确认 keepalive 是否按预期生效 |

**连通性验证：隧道地址与内网地址**

```
! 第一步：隧道口互访，验证封装与解封装
R1# ping 10.1.12.2 source 10.1.12.1
!!!!!

! 第二步：内网互访，验证路由是否把流量送进隧道
R1# ping 172.16.2.2 source 172.16.1.1
!!!!!

! 第三步：确认路由表里隧道网段与内网网段的出接口
R1# show ip route 172.16.2.0
Routing entry for 172.16.2.0/24
  Known via "eigrp 90", distance 90, metric 30720
  Redistributed via eigrp 90
  Last update from 10.1.12.2 on Tunnel0, 00:01:12 ago
  Routing Descriptor Blocks:
  * 10.1.12.2, from 10.1.12.2, 00:01:12 ago, via Tunnel0
```

> **关键点**
>
> 排错顺序是固定的：**先 ping 隧道地址，再 ping 内网地址**。前者不通是 GRE/公网问题，后者不通是路由问题。这个"分段二分法"在后面 DMVPN 与 VRF 排错中同样适用。

### 1.8 排错三件套：邻居、接口、进程 （课堂笔记 P2）

笔记 P2 右侧手写了三个词：**邻居 / 接口 / 进程**。这是本讲所有排错的通用框架：

**表 1-7　排错三件套在 GRE 场景下的展开**

| 层次 | 要检查什么 | 命令 |
| --- | --- | --- |
| 邻居 | 对端公网地址是否可达；IGP 邻居是否建立 | `ping` 公网地址、`show ip eigrp neighbors`、`show ip ospf neighbor` |
| 接口 | tunnel source/destination 是否互指、MTU、keepalive、tunnel mode | `show interface Tunnel0`、`show run interface Tunnel0` |
| 进程 | IGP 进程是否宣告了隧道网段与内网网段；network 是否匹配到接口 | `show run | section router`、`show ip protocols` |

> **易错点**
>
> 最常见的三个 GRE 故障：① `tunnel destination` 写错或无路由 → 接口 down；② 两端 `ip address` 不在同一网段 → 邻居建不起来；③ 把 tunnel source 网段宣告进了 IGP → 递归路由，隧道反复 flap。碰到第三种，`show interface Tunnel0` 会看到 `up/down` 与 `Routing recursion` 相关日志。

本章小结

1.  GRE 是三层封装技术，IP 协议号 47，最小头 4 字节，不加密、无状态、不协商。
2.  GRE 的价值是提供"独立接口"，让 IGP、组播、QoS 有落点；代价是 24 字节开销（MTU 1476）。
3.  外层地址负责在 Internet 上路由，内层地址是业务地址；组播/广播靠"外层单播"穿越 NBMA。
4.  `tunnel mode gre ip` 是点到点，`gre multipoint` 是多点（配 NHRP 用）。
5.  keepalive 默认 10 秒 3 次重试，只在点到点隧道生效。
6.  排错三件套：邻居 / 接口 / 进程；先 ping 隧道地址再 ping 内网地址。
7.  不要把 tunnel source 放进 IGP，会递归路由导致隧道 flap。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：GRE 的 IP 协议号是多少？用 ACL 怎么匹配 GRE 流量？

协议号 **47**。ACL 用 `permit gre host A host B`（`gre` 是 protocol 关键字，等价于 protocol 47）。

**为什么：** 笔记 P1/P3 原文"基于IP，协议号47"；P6 的 Crypto Map 感兴趣流正是 `permit gre host 202.100.1.1 host 61.128.1.2`。

#### 问：为什么 `show interface Tunnel0` 显示 up/up 却可能 ping 不通对端？

因为 GRE **无状态、默认不协商**。line protocol up 只表示**本机有到 tunnel destination 的路由**，并不代表对端存在或配置正确。对端可能根本没配 tunnel、source/destination 写反、或对端没有回程路由。

**为什么：** 笔记 P1 原文"默认不协商（没有管理协议），只要tunnel destination有路由，即显示为up"。

#### 问：Tunnel 口默认 MTU 为什么是 1476？

1500 − 20（新 IP 头）− 4（GRE 头）= **1476**。如果隧道还叠加 IPSec（ESP 约 36～74 字节），就要用 `mtu 1400` 之类手动调小。

**为什么：** 笔记 P2 原文"IP MTU 1500 / 1476 + 24"，24 = 20 + 4。

#### 问：keepalive 的默认值是多少？它解决了什么问题？

默认 10 秒间隔、3 次重试（笔记写"默认10"）。它解决的是**GRE 无状态**导致的问题：没有 keepalive 时，对端挂掉隧道口仍然 up，IGP 会继续把流量黑洞进去；keepalive 探测失败后 tunnel 被置 down，IGP 能及时收敛。

**为什么：** 笔记 P3 在两台设备的 `keepalive 5` 旁批注"//人为添加keepalive（默认10）"。

#### 问：为什么不能把 tunnel source 所在网段宣告进跑在隧道上的 IGP？

会造成**递归路由**：隧道目的地的可达性依赖隧道本身，而隧道又靠 IGP 学到的路由来建立，形成循环，结果隧道反复 up/down。正确做法是**公网（underlay）路由与内网（overlay）路由分离**：公网靠静态或 BGP/运营商，IGP 只跑内网。

**为什么：** 笔记 P1/P3 用红色三连强调"不要把Tunnel Source放进IGP！！！"。

#### 问：点到点 GRE 与多点 GRE 在配置上的核心差别是什么？

点到点必须配 `tunnel destination`（一对一，静态写死）；多点**不配 destination**，对端地址靠 NHRP 动态解析（`ip nhrp map` / `ip nhrp nhs`）。

**为什么：** 笔记 P2 类比"点到点GRE：类似机场小地铁 / 多点GRE：类似城市地铁"；P12 起 Spoke 第一阶段用 `tunnel mode gre ip`，第二阶段改成 `gre multipoint`。

#### 问：GRE 头部里 K 位（Key）置 1 时多几个字节？它有什么用？

多 4 字节（GRE 头从 4 变成 8 字节）。Key 是一个 32 位标识，用来在**同一个源目 IP 对之间区分多条隧道**，本讲 IVRF 双隧道用 `tunnel key 123` 与 `tunnel key 234` 区分。

**为什么：** 笔记 P2"flag位：标识某个功能是否开启"；P23 批注"tunnel key 123 //用来区分隧道（如果有多个）"。

## 02 GRE 与 IPSec 的封装顺序与感兴趣流

> **本章目标**
>
> 彻底搞懂"先封装 GRE 再封装 IPSec"与"先封装 IPSec 再封装 GRE"的差别：谁多一层公网 IP、crypto map 该挂在哪里、感兴趣流怎么写、为什么组播在第二种方案里协商不了。这一章决定你后面所有配置的正确性。

### 2.1 为什么要把 GRE 和 IPSec 绑在一起 （课堂笔记 P4）

笔记 P4 右栏用两种颜色写了两句话，这正是组合的理由：

-   **紫色：用 IPSec 保护数据的安全性**——GRE 是明文，Internet 上任何人都能看到内层地址与内容；
-   **绿色：用 GRE 对路由功能做支持**——IPSec 的感兴趣流只能匹配单播，跑不了 IGP 邻居、组播与广播。

两者是**互补**而不是替代关系：GRE 负责"能跑路由协议"，IPSec 负责"不被偷看"。理解了这一点，后面的封装顺序之争就变成了一道算术题。

### 2.2 三种基础封装长什么样 （课堂笔记 P4）

**表 2-1　原始包与三种基础封装**

| 形态 | 报文结构 | 说明 |
| --- | --- | --- |
| 原始数据包 | `| ip | data |` | 业务报文，还没有隧道 |
| 封装 GRE | `| ip | gre | ip | data |` | 外层新 IP 头 + 4 字节 GRE 头 + 原始包 |
| 封装 IPSec（隧道模式） | `| ip | esp | ip | data |` | 新增一整个 IP 头，**外层 IP 头与内层 IP 头都在** |
| 封装 IPSec（传输模式） | `| ip | esp | data |` | **不新增 IP 头**，ESP 插在原 IP 头与载荷之间 |

> **关键点**
>
> 传输模式与隧道模式的唯一本质差别：**隧道模式多一个 IP 头（20 字节）**。因此只要外层已经有一个"隧道 IP 头"（比如 GRE 的外层头），再套隧道模式就一定出现**两层公网 IP**——这就是笔记批注"两层公网IP开销太大"的来源。

### 2.3 四种组合逐个算开销 （课堂笔记 P4、P7）

把"先 GRE 后 IPSec"与"先 IPSec 后 GRE"分别配上"隧道/传输"两种模式，得到四种组合。笔记对每一种都给了红色或绿色批注：

**表 2-2　四种封装组合与笔记批注**

| 组合 | 报文结构 | 笔记批注 | 是否推荐 |
| --- | --- | --- | --- |
| 先 GRE，后 ESP 隧道模式 | `| ip | esp | gre | ip | data |` | 红色：两层公网IP开销太大 | 不推荐 |
| 先 ESP 隧道模式，后 GRE | `| ip | gre | ip | esp | data |` | 红色：两层公网IP开销太大 | 不推荐 |
| 先 GRE，后 ESP 传输模式 | `| ip | esp | gre | ip | data |` | 绿色：只有一层公网IP，是必要开销 | **推荐** |
| 先 ESP 传输模式，后 GRE | `| ip | gre | ip | esp | data |` | 绿色：只有一层公网IP，是必要开销；**红色：感兴趣流需要匹配真实流量，组播感兴趣流无法协商，广播感兴趣流无法协商** | 不推荐 |

为什么前两种会有两层公网 IP？因为隧道模式会新增一个 IP 头，而 GRE 本身也新增一个 IP 头，两者叠加就是两层。第 3、4 种用传输模式，ESP 不再新增 IP 头，所以只剩 GRE 的那一层。

第 4 种虽然开销也小，但被笔记否掉了，原因是**感兴趣流**：这种方案里加密发生在 GRE 之前，IPSec 面对的是"真实业务流量"，而 IPSec SA 的选择器（源目 IP + 协议 + 端口）**只能匹配单播**，组播（224.0.0.0/4）与广播（255.255.255.255）无法作为感兴趣流协商，于是 GRE 想承载的组播/广播反而保护不了——自相矛盾。

> **结论**
>
> 标准做法是**先封装 GRE，后封装 ESP 传输模式**：`| ip | esp | gre | ip | data |`。加密的对象是 GRE 报文本身，感兴趣流写 `permit gre host 源公网 host 目的公网`，与内层业务完全无关，所以**组播、广播、IGP 都能被加密保护**，而且只有一层公网 IP。

### 2.4 字节级开销估算

笔记只写了"开销太大/必要开销"，这里把数字补出来（**典型值，具体以设备实际输出为准**）：

**表 2-3　各封装环节的字节开销（典型值）**

| 环节 | 字节 | 备注 |
| --- | --- | --- |
| GRE 头（无 key/checksum/seq） | 4 | 带 `tunnel key` 时 +4 |
| GRE 新增的 IP 头 | 20 | 无 IP 选项 |
| ESP 头（SPI + Sequence） | 8 | 固定 |
| IV（初始化向量） | 8～16 | AES-CBC 为 16，3DES 为 8，AES-GCM 为 8 |
| 填充 + Pad Length + Next Header | 2～18 | 按分组长度对齐，AES 需对齐到 16 |
| ICV（完整性校验值） | 12～16 | HMAC-SHA1/MD5 为 12，HMAC-SHA256 与 GCM-16 为 16 |
| ESP 隧道模式额外 IP 头 | 20 | 传输模式没有这一项 |

把典型组合加起来：**GRE over IPSec（传输模式，AES-CBC + SHA1）≈ 24（GRE）+ 8 + 16 + 2～18 + 12 ≈ 62～78 字节**；若用隧道模式再加 20 字节。1500 的链路上留给内层的空间只有 1400 左右——这解释了为什么实战里常把 tunnel MTU 设成 1400、并配合 `ip tcp adjust-mss`。

> **实验提示**
>
> 不确定开销时，用 ping 试探：`ping 10.1.12.2 source 10.1.12.1 size 1400` 能通而 `size 1450` 不通，说明外层剩余空间就在 1400～1450 之间。注意 ping 的 payload 还要加 8 字节 ICMP 头和 20 字节 IP 头。

### 2.5 crypto map 调用在哪里、感兴趣流怎么写 （课堂笔记 P5）

笔记 P5 用了两个问答把这件事说清楚了：

**表 2-4　两种顺序的 crypto map 位置与感兴趣流**

| 封装顺序 | crypto map 调用位置 | 感兴趣流 | 讲师留下的问号 |
| --- | --- | --- | --- |
| 先封装 GRE，后封装 ESP | **公网接口**（如 Gi0/1） | `tunnel source` 与 `tunnel destination` 之间的 **GRE 流量** | 无 |
| 先封装 ESP，后封装 GRE | **tunnel 口** | **真实流量** | 笔记原文："组播怎么办？广播怎么办？" |

第二个问号的答案笔记在 P4 已经给了：**组播感兴趣流无法协商，广播感兴趣流无法协商**。原因在于 IPSec 的 SA 选择器由"源 IP + 目的 IP + 协议 + 端口"构成，组播与广播地址不属于可协商的流，因此无法建立对应的 SA。

> **课堂示例勘误**
>
> 笔记 P4/P7 把"先封装 GRE，后封装 ESP 隧道模式"与"先封装 GRE，后封装 ESP 传输模式"的报文结构都写成了 `| ip | esp | gre | ip | data |`，两种模式写成了同一个字符串。按定义，隧道模式应当多一个内层 IP 头，正确写法是：**隧道模式 `| ip | esp | ip | gre | ip | data |`**、**传输模式 `| ip | esp | gre | ip | data |`**。笔记前文的右栏列表是写对的，只有"开销评价"那四行把两者混用了——不影响结论（隧道模式确实开销大），但记忆时要按右栏的写法。

### 2.6 配置一个 GRE over IPSec 的五个步骤 （课堂笔记 P5）

笔记 P5 左栏列了五个词，这就是完整流程：

1.  **一阶段策略**：`crypto isakmp policy`（认证、加密、哈希、DH 组）+ 预共享密钥；
2.  **二阶段策略**：`crypto ipsec transform-set`（ESP 算法 + 模式）；
3.  **感兴趣流**：ACL，匹配 `gre` 协议的两端公网地址；
4.  **定义 crypto map**：`crypto map CMAP 10 ipsec-isakmp` + `match address` + `set peer` + `set transform-set`；
5.  **调用 crypto map**：在**公网接口**下 `crypto map CMAP`。

对应的报文形态就是 `| ip | esp | gre | ip | data |`：内网流量进 tunnel → GRE 封装 → 匹配 crypto map 感兴趣流 → ESP 加密 → 从公网口发出。

### 2.7 VTI：把 GRE 头也省掉 （课堂笔记 P4、P7）

笔记 P4 末尾引入了 VTI：

> **课堂笔记原文**
>
> "VTI封装（Virtual Tunnel Interface）：使用GRE引擎，但是没有封装GRE头部（思科私有协议）"，报文写成 `| ip | esp | ip | data |`，绿色批注"只有一层公网IP，是必要开销，省略了GRE头部，进一步节省了开销"。

怎么理解"使用 GRE 引擎但没有 GRE 头"？VTI 复用 GRE 的隧道框架（tunnel source/destination、Tunnel 接口、路由指向 Tunnel 口），但**封装时不再插入 GRE 头**，直接把原始 IP 包交给 IPSec 隧道模式加密。结果是：

-   省掉 4～8 字节 GRE 头；
-   仍然保留"独立 Tunnel 接口"，所以 IGP 与 QoS 依然有落点；
-   加密由 `tunnel protection ipsec profile` 自动完成，**不需要写感兴趣流 ACL**（VTI 只能配 IPSec profile，不能配 crypto map）。

> **易错点**
>
> VTI 是**思科私有**实现，标准 GRE（RFC 2784/2890）没有这个"无 GRE 头"的模式。跨厂商互通时不要指望 VTI 能对端互通，此时应回到 GRE over IPSec。

### 2.8 三种方案的报文与开销总表

**表 2-5　Crypto Map / GRE over IPSec / VTI 的报文与特性对比**

| 方案 | 报文 | 公网 IP 层数 | 能跑 IGP/组播 | 感兴趣流 |
| --- | --- | --- | --- | --- |
| 纯 IPSec（Crypto Map，隧道模式） | `| ip | esp | ip | data |` | 2 | 否 | 需手工写 ACL |
| GRE over IPSec（传输模式） | `| ip | esp | gre | ip | data |` | 1 | **是** | 匹配 GRE（协议 47） |
| GRE over IPSec（隧道模式） | `| ip | esp | ip | gre | ip | data |` | 2 | 是 | 匹配 GRE（协议 47） |
| SVTI（VTI） | `| ip | esp | ip | data |` | 1 | **是** | 自动，无需 ACL |

> **关键点**
>
> 这张表是本章的落点：**要跑路由协议就必须有 GRE 或 VTI；要在 Internet 上安全就必须有 IPSec；两者结合时优先选"传输模式 + GRE"或直接用 VTI**。

本章小结

1.  GRE 提供路由/组播支持，IPSec 提供安全，二者互补而非替代。
2.  隧道模式比传输模式多一个 20 字节 IP 头；叠加 GRE 会出现两层公网 IP。
3.  推荐"先 GRE、后 ESP 传输模式"：一层公网 IP，感兴趣流匹配 GRE，组播广播都能保护。
4.  先 ESP 后 GRE 时 crypto map 挂 tunnel 口，感兴趣流是真实流量，组播/广播无法协商。
5.  配置五步：一阶段策略 → 二阶段策略 → 感兴趣流 → 定义 crypto map → 调用 crypto map。
6.  VTI 用 GRE 引擎但省掉 GRE 头，只能配 IPSec profile，思科私有。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：为什么"先 GRE 后 ESP 隧道模式"会有两层公网 IP？

因为 GRE 本身新增一个外层 IP 头（20 字节），而 ESP **隧道模式**又会再新增一个 IP 头（20 字节）。两者叠加，链路上就出现两层公网 IP，报文结构是 `| ip | esp | ip | gre | ip | data |`。

**为什么：** 笔记 P4 红色批注"两层公网IP开销太大"；传输模式不新增 IP 头，所以只有一层。

#### 问：GRE over IPSec 的感兴趣流应该怎么写？为什么？

写 `permit gre host 本端公网IP host 对端公网IP`，即匹配 **tunnel source 与 tunnel destination 之间的 GRE 流量**（协议号 47）。因为加密发生在 GRE 之后，IPSec 面对的是 GRE 报文，与内层业务无关。

**为什么：** 笔记 P5 原文"感兴趣流：tunnel source与tunnel destination之间的GRE流量"；P6 的配置正是 `permit gre host 202.100.1.1 host 61.128.1.2`。

#### 问：先封装 ESP、后封装 GRE 时，crypto map 挂在哪个接口？会有什么问题？

挂在 **tunnel 口**，感兴趣流是**真实业务流量**。问题是组播与广播无法作为感兴趣流协商（IPSec 选择器只匹配单播），而这恰恰是引入 GRE 的目的，自相矛盾。

**为什么：** 笔记 P5 原文"tunnel口 / 感兴趣流：真实流量，组播怎么办？广播怎么办？"；P4 批注"组播感兴趣流无法协商，广播感兴趣流无法协商"。

#### 问：VTI 为什么比 GRE over IPSec 更省开销？它能配 crypto map 吗？

VTI 使用 GRE 引擎但**不封装 GRE 头**，报文是 `| ip | esp | ip | data |`，比 GRE over IPSec 少 4～8 字节。VTI **只能用 IPSec profile**（`tunnel protection ipsec profile`），不能配 crypto map，也不需要写感兴趣流 ACL。

**为什么：** 笔记 P4 原文"使用GRE引擎，但是没有封装GRE头部（思科私有协议）"；P6/P7 标题写明"配置SVTI（只能用ipsec profile配置）"。

#### 问：隧道模式与传输模式在报文结构上的唯一差别是什么？

隧道模式**新增一个 IP 头**（`| ip | esp | ip | data |`），传输模式**不新增 IP 头**（`| ip | esp | data |`）。隧道模式的好处是隐藏了内层地址，常用于网关对网关；传输模式省 20 字节，常用于已经有一层隧道头的场景（如 GRE over IPSec）。

**为什么：** 笔记 P4 左栏四行报文对照；第 1 讲已讲过两种模式的差异，详见 IPSec-1 笔记。

#### 问：配置一个 GRE over IPSec 的五个步骤是什么？

① 一阶段策略（`crypto isakmp policy` + 预共享密钥）；② 二阶段策略（`crypto ipsec transform-set`，选 `mode transport`）；③ 感兴趣流（ACL 匹配 GRE）；④ 定义 crypto map（`match address` / `set peer` / `set transform-set`）；⑤ 在**公网接口**调用 crypto map。

**为什么：** 笔记 P5 左栏五个词：一阶段策略 / 二阶段策略 / 感兴趣流 / 定义crypto map / 调用crypto map。

#### 问：为什么实战中常把 tunnel MTU 设成 1400 而不是用默认的 1476？

因为隧道里还要叠加 IPSec 的 ESP 开销（ESP 头 8 + IV 8～16 + 填充 2～18 + ICV 12～16，典型 38～53 字节），1476 + 40 左右就超过 1500 了。设成 1400 可以给 ESP 留出余量，避免分片与 PMTUD 黑洞。

**为什么：** 笔记 P2 只算了 GRE 的 24 字节；叠加 IPSec 后的开销是本笔记补充的计算，具体数值以设备实际输出为准。

## 03 三种保护方式：Crypto Map、Profile 与 Smart Default

> **本章目标**
>
> 把同一张 GRE 两点拓扑用三种方式保护起来，理解每种方式的配置差异、适用场景与验证方法，并记住预共享密钥新旧两种语法的细节差别。

### 3.1 实验环境 （课堂笔记 P1、P5）

**表 3-1　GRE 两点拓扑的地址规划**

| 设备 | 内网 | 公网口 | Tunnel0 |
| --- | --- | --- | --- |
| R1 | Lo0 172.16.1.1/24 | Gi0/1 202.100.1.1/24 | 10.1.12.1/24 |
| R2 | Lo0 172.16.2.2/24 | Gi0/0 61.128.1.2/24 | 10.1.12.2/24 |
| R3 | Lo0 172.16.3.3/24 | —（与 R1 同站点，10.1.13.0/24 互联） | — |
| Internet（交换机） | — | Gi0/1 .10（202.100.1.0/24）、Gi0/0 .10（61.128.1.0/24） | — |

**图 3-1　GRE 两点实验拓扑**

```mermaid
flowchart LR
  R3["R3<br/>Lo0 172.16.3.3"] --- R1["R1<br/>公网 202.100.1.1"]
  R1 --- NET["Internet<br/>202.100.1.0/24 与 61.128.1.0/24"]
  NET --- R2["R2<br/>公网 61.128.1.2"]
  R1 -. "Tunnel0 10.1.12.1" .- R2
```

紫色虚线是 GRE 隧道，两端 Tunnel 口地址分别是 10.1.12.1 与 10.1.12.2；R3 与 R1 同站点，用来演示"站点内设备也能穿过隧道"。

### 3.2 方式一：Crypto Map（课堂笔记 P6）

Crypto Map 是第 1 讲讲过的经典方式（详见 IPSec-1 笔记），本讲把它用在 GRE 上：**crypto map 挂在公网口，感兴趣流匹配 GRE**。

**R1：通过 Crypto Map 配置（课堂笔记 P6）**

```
! 一阶段策略（蓝色）
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key cisco address 61.128.1.2

! 二阶段策略（绿色）：注意 mode transport
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

! 感兴趣流（橙色）：匹配 GRE，即 tunnel source 到 tunnel destination
ip access-list extended VPN
 permit gre host 202.100.1.1 host 61.128.1.2

! 定义 crypto map（紫色）
crypto map CMAP 10 ipsec-isakmp
 match address VPN
 set peer 61.128.1.2
 set transform-set TS

! 调用 crypto map：挂在公网接口
interface GigabitEthernet0/1
 crypto map CMAP

! 隧道本身（洋红）
interface Tunnel0
 ip address 10.1.12.1 255.255.255.0
 tunnel source 202.100.1.1
 tunnel destination 61.128.1.2
```

**R2：通过 Crypto Map 配置（课堂笔记 P6）**

```
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key cisco address 202.100.1.1

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

ip access-list extended VPN
 permit gre host 61.128.1.2 host 202.100.1.1

crypto map CMAP 10 ipsec-isakmp
 match address VPN
 set peer 202.100.1.1
 set transform-set TS

interface GigabitEthernet0/1
 crypto map CMAP

interface Tunnel0
 ip address 10.1.12.2 255.255.255.0
 tunnel source 61.128.1.2
 tunnel destination 202.100.1.1
```

> **易错点**
>
> ① 感兴趣流两端要**镜像对称**（R1 写 202.100.1.1→61.128.1.2，R2 写 61.128.1.2→202.100.1.1），写成一样会导致 SA 协商失败；② `mode transport` 必须写，不写默认是隧道模式，会多一层公网 IP；③ crypto map 挂错接口（挂在 tunnel 口）会让感兴趣流匹配真实流量，组播立即失效。

### 3.3 方式二：IPSec Profile + tunnel protection（课堂笔记 P6）

IPSec Profile 是**专门为隧道设计的**：它不再需要感兴趣流 ACL，而是把"哪些流量要加密"交给隧道接口本身决定——**从 Tunnel 口出来的报文全部加密**。

**R1：通过 IPSec Profile 配置（课堂笔记 P6）**

```
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key cisco address 61.128.1.2

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

! profile 只引用 transform-set，不写 peer、不写 ACL
crypto ipsec profile IPSEC-P
 set transform-set TS

interface Tunnel0
 ip address 10.1.12.1 255.255.255.0
 tunnel source 202.100.1.1
 tunnel destination 61.128.1.2
 ! 一条命令完成保护：隧道口发出的报文全部加密
 tunnel protection ipsec profile IPSEC-P
```

R2 只需把 peer、source/destination 对调，profile 与 transform-set 完全相同。

> **关键点**
>
> `tunnel protection` 的语义是"**这个隧道口的流量由该 profile 保护**"，它隐含了三件事：① 对端地址取自 `tunnel destination`（所以 profile 里不写 peer）；② 感兴趣流是隧道口发出的全部流量（所以不写 ACL）；③ 封装顺序是"先 GRE 后 IPSec"（因为 protection 挂在隧道上，GRE 封装发生在前）。

### 3.4 方式三：Smart Default（课堂笔记 P6）

笔记给了一个"偷懒配置"，只写了一条 `crypto isakmp key`，然后直接在隧道上用**内置的 default profile**：

**R1：偷懒配置（Smart Default）**

```
crypto isakmp key cisco address 61.128.1.2

interface Tunnel0
 ip address 10.1.12.1 255.255.255.0
 tunnel source 202.100.1.1
 tunnel destination 61.128.1.2
 ! 直接使用 IOS 内置的 default profile，无需自定义 transform-set
 tunnel protection ipsec profile default
```

为什么能这么写？因为 IOS 自带一个名为 `default` 的 IPSec profile，它引用了系统内置的默认 transform-set（**具体算法以设备实际输出为准**，可用 `show crypto ipsec profile default` 与 `show crypto ipsec transform-set` 查看）。这在快速验证隧道连通性时非常方便，但生产环境建议显式定义 transform-set，避免算法不合规。

> **易错点**
>
> Smart Default 省掉的不只是 transform-set，还有 `crypto isakmp policy`——此时一阶段使用设备默认策略（预共享密钥认证、默认加密/哈希/DH 组）。两端默认策略必须能匹配上，否则 ISAKMP 协商失败。

### 3.5 预共享密钥的两种语法 （课堂笔记 P6）

**表 3-2　共享密钥老格式与新格式**

| 语法 | 配置 | 特点 |
| --- | --- | --- |
| 老格式（全局） | `crypto isakmp key cisco address 202.100.1.1` | 一条命令写完，简单；但**无法区分 VRF**，FVRF 场景下会失效 |
| 新格式（keyring） | `crypto keyring KR` + `pre-shared-key address 202.100.1.1 key cisco` | 可命名、可带 `vrf` 参数、可在 profile 中引用，是 FVRF/IVRF 的**必需**写法 |

笔记特意列出了两条命令的 `?` 帮助，讲的是**密码里能不能带空格**这个细节：

**两种语法的参数帮助（课堂笔记 P6）**

```
R1(config)# crypto isakmp key ?
  0     Specifies an UNENCRYPTED password will follow
  6     Specifies an ENCRYPTED password will follow
  WORD  The UNENCRYPTED (cleartext) user password
! 批注：//空格不敏感 —— WORD 类型按空格分词，密码内部空格会被截断

R1(conf-keyring)# pre-shared-key address 61.128.1.2 key ?
  0     Specifies an UNENCRYPTED password will follow
  6     Specifies an ENCRYPTED password will follow
  LINE  The UNENCRYPTED (cleartext) user password
! 批注：//空格敏感，密码后面不要带空格 —— LINE 类型把整行当作密码
```

> **课堂示例勘误**
>
> 笔记把两条命令的差异写成"WORD 空格不敏感 / LINE 空格敏感"。更准确的表述是：`WORD` 是**单个词**，遇到空格就结束，所以**密码里不能有空格**（写了会被截断）；`LINE` 是**整行**，可以把空格包含进去，但正因为它会吃掉后面所有字符，**密码后面绝不能有多余空格或注释**，否则空格会成为密码的一部分，导致两端密钥不一致、ISAKMP 认证失败。

### 3.6 三种方式对比

**表 3-3　Crypto Map / IPSec Profile / Smart Default 对比**

| 维度 | Crypto Map | IPSec Profile | Smart Default |
| --- | --- | --- | --- |
| 保护对象 | 由 ACL 定义的一组流量 | 某个 Tunnel 口的全部流量 | 某个 Tunnel 口的全部流量 |
| 需要写 ACL | 是 | 否 | 否 |
| 需要写 peer | 是（`set peer`） | 否（取自 `tunnel destination`） | 否 |
| 调用位置 | 物理接口（公网口） | Tunnel 接口 | Tunnel 接口 |
| 能否多隧道共享 | 一条 crypto map 可被多接口调用 | 需加 `shared` 关键字 | 同上 |
| 适用场景 | 纯 IPSec、保护非隧道流量 | GRE over IPSec、DMVPN、VTI | 快速实验验证 |

> **关键点**
>
> 本讲后面所有章节（DMVPN、FVRF、IVRF）用的都是 **IPSec Profile + tunnel protection**。把 Crypto Map 的五个步骤记住即可，它主要出现在"保护非隧道流量"的场景。

### 3.7 验证命令与期望输出

**三个层次的状态检查**

```
! ① 一阶段（ISAKMP）：看到 QM_IDLE 说明 IKE SA 建立成功
R1# show crypto isakmp sa
IPv4 Crypto ISAKMP SA
dst             src             state          conn-id status
61.128.1.2      202.100.1.1     QM_IDLE           1001 ACTIVE

! ② 二阶段（IPSec SA）：看到 Transport 与正确的 SPI
R1# show crypto ipsec sa
interface: GigabitEthernet0/1
    Crypto map tag: CMAP, local addr 202.100.1.1
   protected vrf: (none)
   local  ident (addr/mask/prot/port): (202.100.1.1/255.255.255.255/47/0)
   remote ident (addr/mask/prot/port): (61.128.1.2/255.255.255.255/47/0)
   current_peer 61.128.1.2 port 500
     PERMIT, flags={origin_is_acl,}
    #pkts encaps: 120, #pkts encrypt: 120, #pkts digest: 120
    #pkts decaps: 118, #pkts decrypt: 118, #pkts verify: 118
     local crypto endpt.: 202.100.1.1, remote crypto endpt.: 61.128.1.2
     plaintext mtu 1438, path mtu 1500, ip mtu 1500, ip mtu idb GigabitEthernet0/1
     inbound esp sas:
      spi: 0x9A3B2C1D(2712542237)
        transform: esp-aes esp-sha-hmac ,
        in use settings ={Transport, }
        conn id: 2001, flow_id: SW:1, sibling_flags 80000040, crypto map: CMAP
        sa timing: remaining key lifetime (k/sec): (4607999/3592)
     outbound esp sas:
      spi: 0x4F2A1B8C(1327489932)
        transform: esp-aes esp-sha-hmac ,
        in use settings ={Transport, }
        ...
```

怎么读输出：

-   `state QM_IDLE`：IKE 第一阶段完成且第二阶段（Quick Mode）已协商完，是**正常工作的状态**；若看到 `MM_NO_STATE` 或 `NEGOTIATING`，说明还在协商或失败。
-   `local ident ... /47/0`：**47 就是 GRE**，证明感兴趣流匹配的是 GRE 流量而不是内网网段。
-   `in use settings ={Transport, }`：确认用的是传输模式。
-   `#pkts encaps / #pkts decaps`：收发计数。若只有 encaps 没有 decaps，说明**对端没收到或没回**（检查对端 ACL、对端路由）。
-   `plaintext mtu 1438`：明文 MTU，即加密后能塞进 1500 的最大明文长度，可用来反推开销。

**Profile 方式下的状态检查**

```
! Profile 方式下没有 crypto map tag，取而代之的是 tunnel protection
R1# show crypto ipsec sa interface Tunnel0
interface: Tunnel0
    Crypto map tag: (none), local addr 202.100.1.1
   protected vrf: (none)
   local  ident (addr/mask/prot/port): (202.100.1.1/255.255.255.255/47/0)
   remote ident (addr/mask/prot/port): (61.128.1.2/255.255.255.255/47/0)
   ...

! 确认隧道口上挂了保护
R1# show running-config interface Tunnel0
interface Tunnel0
 ip address 10.1.12.1 255.255.255.0
 tunnel source 202.100.1.1
 tunnel destination 61.128.1.2
 tunnel protection ipsec profile IPSEC-P
```

> **实验提示**
>
> 排错时按这个顺序看：① `show crypto isakmp sa`（一阶段）；② `show crypto ipsec sa`（二阶段与计数）；③ `show crypto session`（会话总览，含 UP/ACTIVE 状态）；④ `ping` 隧道地址触发流量。注意 IPSec SA 是**流量触发**的，没流量时 `show crypto ipsec sa` 里可能没有 SA，先 ping 一下再看。

本章小结

1.  Crypto Map：ACL 定感兴趣流、`set peer` 定对端、挂在公网口。
2.  IPSec Profile：只引用 transform-set，`tunnel protection` 挂在隧道口，自动保护全部隧道流量。
3.  Smart Default：`tunnel protection ipsec profile default`，用内置 profile 快速验证。
4.  共享密钥老格式写全局，新格式用 keyring；keyring 可带 `vrf`，是 FVRF/IVRF 的前提。
5.  WORD 与 LINE 的差别决定了密码里能不能带空格，LINE 后面不能有尾随空格。
6.  验证三件套：`show crypto isakmp sa`、`show crypto ipsec sa`、`show crypto session`。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：IPSec Profile 为什么不写 `set peer` 也不写 ACL？

因为 `tunnel protection` 隐含了这两个信息：对端地址取自 `tunnel destination`，感兴趣流是**从该 Tunnel 口发出的全部流量**。所以 profile 里只需要 `set transform-set`。

**为什么：** 笔记 P6 的 profile 配置只有两行：`crypto ipsec profile IPSEC-P` 与 `set transform-set TS`，peer 与 ACL 都在 crypto map 方案里才出现。

#### 问：三种方式里，哪一种必须把 crypto map 挂在公网接口上？为什么？

Crypto Map 方式。因为它保护的是"由 ACL 定义的一组流量"，而这组流量是**GRE 封装之后**的报文，从公网口发出，所以在公网口上匹配与加密。IPSec Profile 方式保护的是"隧道口的流量"，所以挂在隧道口。

**为什么：** 笔记 P5 的问答："先封装GRE，后封装ESP，crypto map调用在哪里？→ 公网接口"。

#### 问：`show crypto ipsec sa` 里 `local ident .../47/0` 的 47 说明了什么？

说明感兴趣流匹配的是 **GRE 协议（IP 协议号 47）**，即 tunnel source 到 tunnel destination 的 GRE 流量，而不是内层业务网段。若这里显示的是内网网段，说明 ACL 写错了或 crypto map 挂错了位置。

**为什么：** 笔记 P6 的 ACL 正是 `permit gre host 202.100.1.1 host 61.128.1.2`。

#### 问：为什么 FVRF 场景必须用 keyring 而不是老格式的 `crypto isakmp key`？

因为 FVRF 场景下 ISAKMP 报文要在 FVRF 里查路由，必须用 `crypto keyring KR vrf FVRF` 把密钥与 VRF 绑定；老格式的全局密钥没有 VRF 上下文，协商时找不到对应密钥。

**为什么：** 笔记 P21 的 FVRF 配置写的是 `crypto keyring KR vrf FVRF` + `pre-shared-key address 0.0.0.0 key CCIE!nfr4`；P24 的 IVRF 场景则不带 vrf（因为 IVRF 的公网口在 Global）。

#### 问：`pre-shared-key ... key` 后面为什么绝对不能带空格？

因为该参数类型是 `LINE`（整行），它会把命令行剩余部分全部当作密码。密码后面多一个空格，空格就成为密码的一部分，两端不一致导致 ISAKMP 认证失败。

**为什么：** 笔记 P6 批注："//空格敏感，密码后面不要带空格"。

#### 问：Smart Default 的 `tunnel protection ipsec profile default` 省掉了哪些配置？有什么风险？

省掉了自定义 `crypto ipsec transform-set`、`crypto ipsec profile` 以及 `crypto isakmp policy`（使用设备默认策略）。风险是算法与策略不可控、不一定符合企业合规要求，两端默认策略不一致时还会协商失败。适合实验快速验证，不适合生产。

**为什么：** 笔记 P6 标题写"偷懒配置（Smart Default）"，配置里只有一条 key 与一条 `tunnel protection ipsec profile default`。

#### 问：`show crypto isakmp sa` 里看到 QM\_IDLE 意味着什么？

意味着 IKE 第一阶段（主模式/激进模式）与第二阶段（快速模式）都已协商完成，IKE SA 处于可用状态，IPSec SA 通常也已建立。若是 `MM_NO_STATE`、`NEGOTIATING` 或 `DOWN`，则说明协商未完成或失败。

**为什么：** 第 1 讲已讲过 IKE 两个阶段与状态机，详见 IPSec-1 笔记；本讲重点是把它用在 GRE 隧道上。

## 04 VTI：SVTI 与 DVTI

> **本章目标**
>
> 理解 VTI 为什么存在、SVTI 怎么配、DVTI 的 Virtual-Template 与 Virtual-Access 各干什么，并能说清 VTI 与 GRE over IPSec 的取舍。

### 4.1 VTI 解决什么问题 （课堂笔记 P4、P7）

第 02 章算过开销：GRE over IPSec 的报文是 `| ip | esp | gre | ip | data |`，GRE 头白占 4～8 字节。VTI 的思路是：**保留隧道口的全部好处（能跑 IGP、能挂 QoS），但不再插 GRE 头**。

> **课堂笔记原文**
>
> "VTI封装（Virtual Tunnel Interface）：使用GRE引擎，但是没有封装GRE头部（思科私有协议）"，报文 `| ip | esp | ip | data |`，绿色批注"只有一层公网IP，是必要开销，省略了GRE头部，进一步节省了开销"。

"使用 GRE 引擎"的含义是：VTI 复用了 Tunnel 接口的整套机制——`tunnel source`、`tunnel destination`、路由可以指向 Tunnel 口、`show interface Tunnel` 的输出格式都和 GRE 一样。区别只在**封装动作**：不插 GRE 头，直接把原始 IP 包交给 IPSec 隧道模式。

> **易错点**
>
> VTI 是**思科私有**，标准 GRE（RFC 2784/2890）里没有这个模式。需要与第三方设备互通时，只能回到 GRE over IPSec。

### 4.2 SVTI 配置（课堂笔记 P6、P7）

笔记 P6 标题写得很清楚：**"配置SVTI（只能用ipsec profile配置）"**。原因是 VTI 的加密由隧道口自身完成，没有"公网口上的 ACL 匹配"这个环节，自然也就没有 crypto map 的位置。

**R1：SVTI 完整配置（课堂笔记 P6、P7）**

```
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key cisco address 61.128.1.2

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

crypto ipsec profile IPSEC-P
 set transform-set TS

interface Tunnel0
 ! 关键命令：把隧道模式从 gre ip 改成 ipsec ipv4
 tunnel mode ipsec ipv4   ! //配置为VTI
 ip address 10.1.12.1 255.255.255.0
 tunnel source 202.100.1.1
 tunnel destination 61.128.1.2
 tunnel protection ipsec profile IPSEC-P
```

R2 只需把 `tunnel source` 与 `tunnel destination` 对调，其余完全一致。

> **关键点**
>
> SVTI 与 GRE over IPSec 的配置差别**只有一行**：`tunnel mode ipsec ipv4` 代替 `tunnel mode gre ip`。其他命令（ip address、tunnel source/destination、tunnel protection）一字不差。这也解释了为什么很多人配错——忘了改 mode，隧道就还是 GRE。

### 4.3 SVTI 的自动协商特性 （课堂笔记 P7）

> **课堂笔记原文**
>
> "SVTI：Static VTI，把Tunnel接口配置为VTI，SVTI无需流量触发即可自动协商"。

这句需要展开：普通 crypto map 的 IPSec SA 是**流量触发**的——没有流量匹配感兴趣流，就没有 SA，第一包会被丢弃。SVTI 因为隧道口始终存在且对端地址固定，**隧道 up 时就会主动发起 IKE 协商**，SA 提前建好，流量来了直接加密。

**表 4-1　SA 建立时机对比**

| 方式 | SA 何时建立 | 第一包命运 |
| --- | --- | --- |
| Crypto Map | 有流量匹配感兴趣流时才触发 | 可能被丢弃（需重传） |
| IPSec Profile + GRE | 有流量从隧道口发出时触发 | 同上 |
| SVTI | **隧道 up 即自动协商** | 不丢包 |
| DVTI | 远端发起连接、克隆 Virtual-Access 时 | 不丢包 |

### 4.4 DVTI：模板与克隆接口 （课堂笔记 P7）

笔记 P7 用四句话讲清了 DVTI 的工作模型：

**表 4-2　DVTI 的四个关键概念（课堂笔记 P7 原文）**

| 笔记原文 | 解释 |
| --- | --- |
| DVTI：Dynamic VTI，配置一个 Virtual-Template 接口 | 中心侧只配一个**模板**，不针对每个分支单独建隧道口 |
| Virtual-Template 接口本身不处理流量 | 模板只是"配置母版"，**不参与转发**，所以它不会 up，也不会出现在邻居表里 |
| 根据 Virtual-Template 接口的配置按需克隆得到 Virtual-Access 接口 | 每个远端连上来时，IOS 从模板**克隆**一个 Virtual-Access 接口，编号自动分配 |
| Virtual-Access 接口不能独立配置，专门用于转发流量（Virtual Access 接口作为 DVTI） | 克隆出来的接口**不能手工改配置**，它的所有参数都来自模板，只负责转发 |

笔记最后用括号补了一句总结：**Virtual-Template 负责配置，Virtual-Access 负责处理流量**。这个分工与拨号时代的 `virtual-template` + `virtual-access` 完全一致，只是承载换成了 IPSec。

**图 4-1　DVTI 的模板克隆模型**

```mermaid
flowchart LR
  T["Virtual-Template1<br/>只保存配置 不转发"] --> A1["Virtual-Access1<br/>分支一 转发流量"]
  T --> A2["Virtual-Access2<br/>分支二 转发流量"]
  T --> A3["Virtual-Access3<br/>分支三 转发流量"]
  A1 --- B1["Branch 1"]
  A2 --- B2["Branch 2"]
  A3 --- B3["Branch 3"]
```

模板只有一个，克隆出的 Virtual-Access 与远端分支一一对应，数量随分支数自动伸缩。

**DVTI 中心侧参考配置（本笔记补充，命令以设备实际支持为准）**

```
! 用 ISAKMP profile 把"匹配到的远端"与 Virtual-Template 绑定
crypto isakmp profile DVTI-P
 match identity address 0.0.0.0 0.0.0.0
 virtual-template 1

! 模板：配置母版，本身不转发
interface Virtual-Template1
 ip unnumbered Loopback0
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile IPSEC-P
```

> **实验提示**
>
> DVTI 的价值是**中心侧配置与分支数量解耦**：加分支不用改中心配置。这与 DMVPN 的"Hub 不用改"目标一致，但 DVTI 是**点对点**的（每个分支一个 Virtual-Access），分支之间互访仍要绕中心；DMVPN 用 mGRE + NHRP 实现了真正的任意两点直连。所以本讲后半段讲 DMVPN 而不是 DVTI。

### 4.5 三种隧道技术对比

**表 4-3　GRE over IPSec / SVTI / DVTI 对比**

| 维度 | GRE over IPSec | SVTI | DVTI |
| --- | --- | --- | --- |
| 隧道头 | 有 GRE 头（4～8 字节） | 无 | 无 |
| 对端 | 静态 `tunnel destination` | 静态 `tunnel destination` | 由远端发起，动态 |
| 中心侧接口数 | 每对端一个 Tunnel | 每对端一个 Tunnel | **一个模板 + N 个克隆** |
| 能跑 IGP/组播 | 是 | 是 | 是 |
| 厂商互通 | 标准，可互通 | 思科私有 | 思科私有 |
| 本讲用途 | GRE 基础、DMVPN | 两点固定隧道 | 仅概念，本讲未深入 |

### 4.6 验证命令与期望输出

**SVTI 状态验证**

```
! ① 隧道模式：应该是 IPSEC/IP，而不是 GRE/IP
R1# show interface Tunnel0 | include Tunnel protocol
  Tunnel protocol/transport IPSEC/IP

! ② 隧道源目
R1# show interface Tunnel0 | include Tunnel source
  Tunnel source 202.100.1.1 (GigabitEthernet0/1), destination 61.128.1.2

! ③ IKE 与 IPSec SA（SVTI 会自动协商，无流量也应能看到）
R1# show crypto isakmp sa
IPv4 Crypto ISAKMP SA
dst             src             state          conn-id status
61.128.1.2      202.100.1.1     QM_IDLE           1001 ACTIVE

! ④ DVTI 场景下查看克隆出来的接口
R1# show interfaces virtual-access
Virtual-Access1 is up, line protocol is up
  Hardware is Virtual Access interface
  ...
```

> **关键点**
>
> 判断隧道是 GRE 还是 VTI，**只看一行**：`show interface Tunnel0 | include Tunnel protocol`，`GRE/IP` 是 GRE，`IPSEC/IP` 是 VTI。这一行在排错时比看配置还快。

### 4.7 课堂笔记 P8：星形拓扑页

笔记 P8 整页只有一行文字"星形拓扑"，其余为空白——导出页里没有图形内容（很可能是讲师在白板上画了星形拓扑，或该页的图形对象未导出）。

从上下文看，这一页是 DMVPN 的引子：**星形（Hub-Spoke）拓扑**即一个中心节点对多个分支节点，分支之间默认不直接通信。它是 DMVPN 的基础形态，下一章 P9 给出具体实验拓扑。理解星形拓扑的三个痛点，就理解了 DMVPN 为什么要演进：

-   **中心单点**：所有流量绕中心，中心带宽与性能成为瓶颈；
-   **配置耦合**：传统做法每加一个分支就要在中心加一条隧道配置；
-   **绕行时延**：两个相邻分支的流量要绕到中心再回来。

本章小结

1.  VTI 使用 GRE 引擎但不封装 GRE 头，报文 `| ip | esp | ip | data |`，思科私有。
2.  SVTI 配置与 GRE over IPSec 只差一行：`tunnel mode ipsec ipv4`。
3.  SVTI 隧道 up 即自动协商 SA，不依赖流量触发。
4.  DVTI = Virtual-Template（只存配置、不转发）+ Virtual-Access（克隆出来转发、不可独立配置）。
5.  DVTI 仍是点对点，分支互访要绕中心；真正的任意两点直连靠 DMVPN。
6.  判断隧道类型看 `Tunnel protocol/transport`：GRE/IP 还是 IPSEC/IP。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：SVTI 与 GRE over IPSec 在配置上只差哪一行？

只差 `tunnel mode`：SVTI 用 `tunnel mode ipsec ipv4`，GRE over IPSec 用 `tunnel mode gre ip`（默认）。其余的 `ip address`、`tunnel source`、`tunnel destination`、`tunnel protection ipsec profile` 完全相同。

**为什么：** 笔记 P7 在 `tunnel mode ipsec ipv4` 旁批注"//配置为VTI"，而同一段配置的其他行与 P6 的 GRE+Profile 配置一字不差。

#### 问：为什么 VTI 只能配 IPSec profile，不能配 crypto map？

因为 crypto map 的工作方式是"在某个物理接口上用 ACL 匹配感兴趣流"，而 VTI 的加密对象是**隧道口发出的全部流量**，不需要 ACL 也没有独立的物理口匹配点。所以只能用 `tunnel protection ipsec profile`。

**为什么：** 笔记 P6 标题："配置SVTI（只能用ipsec profile配置）"。

#### 问：Virtual-Template 与 Virtual-Access 各自负责什么？

Virtual-Template **只保存配置，本身不处理流量**；远端连上来时 IOS 按模板克隆出 Virtual-Access 接口，Virtual-Access **不能独立配置，专门用于转发流量**。即"模板负责配置，克隆接口负责处理流量"。

**为什么：** 笔记 P7 原文四句话，最后括号总结"（Virtual-Template负责配置，Virtual-Access负责处理流量）"。

#### 问：SVTI "无需流量触发即可自动协商" 相比 crypto map 有什么好处？

SA 提前建好，业务首包不会被丢弃。crypto map 是流量触发的，第一包匹配到感兴趣流后才开始协商，协商期间报文被丢弃（应用层重传能救回来，但会增加时延）。

**为什么：** 笔记 P7 原文"SVTI无需流量触发即可自动协商"。

#### 问：怎么用一条命令判断隧道是 GRE 还是 VTI？

`show interface Tunnel0 | include Tunnel protocol`：输出 `Tunnel protocol/transport GRE/IP` 是 GRE（mGRE 显示为 GRE/Multipoint），输出 `IPSEC/IP` 是 VTI。

**为什么：** 这是本笔记补充的验证方法；GRE 的 `GRE/IP` 来自第 01 章的 `show interface Tunnel0` 输出样例。

#### 问：DVTI 既然能"加分支不改中心配置"，为什么本讲还要讲 DMVPN？

因为 DVTI 是**点对点**的：每个分支克隆一个 Virtual-Access，分支之间互访仍要绕中心，且中心要为每个分支维护一个接口。DMVPN 用 mGRE + NHRP 让**任意两点都能直接建隧道**，并且中心侧只有一个 mGRE 接口，这才是多分支场景的正解。

**为什么：** 笔记 P7 只把 DVTI 讲成概念，P10 起全部转向 DMVPN；DMVPN 的第一阶段就是"Hub 用 mGRE、Spoke 用点到点 GRE"。

## 05 DMVPN 架构：NBMA、NHRP 与实验拓扑

> **本章目标**
>
> 理解 DMVPN 的三个地基——Internet 是 NBMA 网络、NHRP 做"地址到 NBMA 地址"的解析、四个组件的必选与可选——并把本讲的三站点实验拓扑背下来。

### 5.1 为什么会有 DMVPN （课堂笔记 P8、P10）

上一章说过，星形（Hub-Spoke）拓扑有三个痛点：中心单点、配置耦合、绕行时延。企业分支可能有几十上百个，如果每个分支都和总部建一条点到点 GRE，配置量与隧道数量都会失控。DMVPN（Dynamic Multipoint VPN）就是为解决这件事而生：**中心只配一个多点隧道接口，新增分支零配置（ZTP），分支之间还能按需直接通信**。

> **课堂笔记原文**
>
> P10："DMVPN的四个组件：必选：mGRE、NHRP；可选：IPSec、IGP"。

### 5.2 Internet 是 NBMA 网络 （课堂笔记 P1、P10）

> **课堂笔记原文**
>
> P1 右栏："Internet是一个NBMA的网络 / 支持单播 / 不支持组播"；P10 再次强调"Internet是一个NBMA的网络"。

**NBMA（Non-Broadcast Multi-Access，非广播多路访问）**指的是：多个节点接在同一张逻辑网络上，可以两两通信，但**没有广播/组播能力**。Internet 正是如此——任何两个公网 IP 都能通，但 255.255.255.255 和 224.0.0.5 发不出去。

NBMA 给路由协议带来两个麻烦：

-   **邻居发现失效**：OSPF/EIGRP 靠组播 Hello 找邻居，NBMA 上收不到，必须手工指定邻居或改网络类型；
-   **下一跳不可达**：路由协议学到"下一跳是 10.1.123.3"，但要把它变成真正的数据包，必须知道 10.1.123.3 在公网上对应哪个 IP。

GRE 解决了第一个麻烦（把组播封装成单播），**NHRP 解决第二个**。

### 5.3 NHRP：把地址解析成 NBMA 地址 （课堂笔记 P10）

> **课堂笔记原文**
>
> "NHRP：把地址解析成NBMA地址"（"地址"与"NBMA地址"被红色高亮）；"ARP：把IP解析成MAC"。

这个类比是理解 NHRP 的钥匙：

**表 5-1　ARP 与 NHRP 的对应关系**

| 协议 | 解析什么 | 映射表 | 谁维护 |
| --- | --- | --- | --- |
| ARP | IP → MAC | ARP 表 | 本机按需广播学习 |
| NHRP | **隧道地址（overlay）→ NBMA 地址（underlay）** | NHRP 映射表 | NHS（Hub）集中维护，Spoke 注册 |

NHRP 的三个角色与四类报文：

-   **NHS（Next Hop Server）**：一般是 Hub，负责接收注册、维护映射表、响应解析请求；
-   **NHC（Next Hop Client）**：一般是 Spoke，启动时向 NHS 注册自己；
-   **注册类报文**：Spoke 把自己"隧道地址 ↔ 公网地址"告诉 NHS；
-   **解析类报文**：某台设备想知道某个隧道地址对应的公网地址时，向 NHS 发解析请求。

> **实验提示**
>
> NHRP 走的是**自己的协议号 54**（IP 协议号），直接封装在 IP 上，源目是**公网地址**。如果中间有 ACL 或防火墙，要放行 protocol 54 以及 UDP 500/4500。写 ACL 时可用 `permit 54 any any`。

**表 5-2　NHRP 常用命令（课堂笔记 P12～P21 汇总）**

| 命令 | 作用 | 哪一端配 |
| --- | --- | --- |
| `ip nhrp network-id 123` | 标识一个 NHRP 网络，**两端必须一致**（笔记批注"两端得一致"） | Hub 与 Spoke |
| `ip nhrp nhs 10.1.123.1` | 指定 NHS 的**隧道地址**（笔记批注"配置10.1.123.1为NHS"） | Spoke |
| `ip nhrp map 10.1.123.1 202.100.1.1` | 静态单播映射：隧道地址 → 公网地址（笔记批注"R1（NHS）的NHRP单播映射"） | Spoke |
| `ip nhrp map multicast 202.100.1.1` | 静态组播映射：组播发给谁（笔记批注"组播映射（组播发给谁）"） | Spoke |
| `ip nhrp map multicast dynamic` | 动态组播映射：谁注册就转发给谁（笔记批注"配置动态组播映射（谁找我注册就发给谁）"） | Hub |
| `ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast` | 三合一：NHS + 单播映射 + 组播映射（笔记批注"三合一命令"） | Spoke（第三阶段与 FVRF/IVRF 常用） |
| `ip nhrp redirect` | 开启 NHRP 重定向（第三阶段，Hub 侧） | Hub |
| `ip nhrp shortcut` | 开启捷径切换（第三阶段，Spoke 侧） | Spoke |

> **易错点**
>
> `ip nhrp nhs` 后面跟的是**隧道地址**（10.1.123.1），而 `ip nhrp map` 的第一个参数也是隧道地址、第二个参数才是公网地址。记法：**NHS 用 overlay 地址，map 是 overlay→underlay**。写反了 NHRP 注册会失败。

### 5.4 四个组件 （课堂笔记 P10）

**表 5-3　DMVPN 四组件**

| 组件 | 必选/可选 | 解决什么 | 不配会怎样 |
| --- | --- | --- | --- |
| **mGRE** | 必选 | 一个隧道口连多个对端，省隧道、省配置 | 退化成点到点 GRE，每分支一条隧道 |
| **NHRP** | 必选 | 隧道地址 ↔ 公网地址解析，支撑 ZTP 与 Spoke 直连 | 无法动态建邻居，Spoke 加不进来 |
| **IPSec** | 可选 | 加密与完整性 | 流量明文，但 DMVPN 仍能跑 |
| **IGP** | 可选 | 动态交换路由（也可用 BGP、静态） | 只能靠静态路由或 BGP 传路由 |

"可选"的含义要理解准确：**IPSec 不配，DMVPN 依然是 DMVPN**（只是不安全）；**IGP 不配，可以用 BGP 或静态路由**。但 mGRE 与 NHRP 缺一不可——这是 DMVPN 的定义性特征。

### 5.5 实验拓扑详解 （课堂笔记 P9）

笔记 P9 的拓扑是本讲后半段所有实验的舞台，先把地址规划背下来：

**图 5-1　DMVPN 三站点实验拓扑（课堂笔记 P9）**

```mermaid
flowchart TB
  subgraph HQ["Headquarter 总部"]
    R4["R4<br/>Lo0 10.1.4.4"]
    R1["R1 Hub<br/>Lo0 10.1.1.1<br/>Tu0 10.1.123.1"]
    R4 --- R1
  end
  subgraph NET["Internet 交换机"]
    SW["三 VLAN<br/>202 61 172"]
  end
  subgraph B1["Branch 1 分支一"]
    R2["R2 Spoke<br/>Lo0 10.1.2.2<br/>Tu0 10.1.123.2"]
    R5["R5<br/>Lo0 10.1.5.5"]
    R2 --- R5
  end
  subgraph B2["Branch 2 分支二"]
    R3["R3 Spoke<br/>Lo0 10.1.3.3<br/>Tu0 10.1.123.3"]
    R6["R6<br/>Lo0 10.1.6.6"]
    R3 --- R6
  end
  R1 --- SW
  SW --- R2
  SW --- R3
  R1 -. "10.1.123.0/24" .- R2
  R1 -. "10.1.123.0/24" .- R3
  R2 -. "Spoke 直连 第三阶段" .- R3
```

橙色虚线在笔记中代表 GRE over IPSec 隧道，三台路由器的 Tunnel0 同处 10.1.123.0/24；R2↔R3 的直连隧道在第一阶段不存在，第二、三阶段才按需建立。

**表 5-4　DMVPN 实验拓扑地址规划**

| 设备 | 角色 | Loopback | 内网互联 | 公网口与网段 | Tunnel0 |
| --- | --- | --- | --- | --- | --- |
| R4 | 总部内网 | 10.1.4.4/24 | Gi0/1 .4 ↔ R1，10.0.14.0/24 | — | — |
| R1 | **Hub / NHS** | 10.1.1.1/24 | Gi0/1 .1，10.0.14.0/24 | Gi0/0 .1，202.100.1.0/24（VLAN 202） | 10.1.123.1/24 |
| R5 | 分支一内网 | 10.1.5.5/24 | Gi0/1 .5 ↔ R2，10.0.25.0/24 | — | — |
| R2 | **Spoke / NHC** | 10.1.2.2/24 | Gi0/1 .2，10.0.25.0/24 | Gi0/0 .2，61.128.1.0/24（VLAN 61） | 10.1.123.2/24 |
| R6 | 分支二内网 | 10.1.6.6/24 | Gi0/1 .6 ↔ R3，10.0.36.0/24 | — | — |
| R3 | **Spoke / NHC** | 10.1.3.3/24 | Gi0/1 .3，10.0.36.0/24 | Gi0/0 .3，172.9.1.0/24（VLAN 172） | 10.1.123.3/24 |
| Internet 交换机 | 模拟公网 | — | — | Gi0/0 .10（VLAN 202）、Gi0/1 .10（VLAN 61）、Gi0/2 .10（VLAN 172） | — |

> **关键点**
>
> 这个拓扑的设计意图是**每个站点用不同的公网网段**（202.100.1.0/24、61.128.1.0/24、172.9.1.0/24），这样才能演示"NHRP 把隧道地址解析成不同的 NBMA 地址"。三台隧道设备同处 10.1.123.0/24，是 overlay；R4/R5/R6 是各站点的内网设备，用来验证"内网流量能否穿过隧道"。

### 5.6 mGRE 接口的三条铁律

**表 5-5　mGRE 接口配置铁律**

| 铁律 | 命令 | 原因 |
| --- | --- | --- |
| 只配 source，不配 destination | `tunnel source 202.100.1.1` | 对端可能是任意多个，destination 交给 NHRP 解析 |
| 模式必须是 multipoint | `tunnel mode gre multipoint` | 否则只能连一个对端 |
| 必须有 NHRP network-id | `ip nhrp network-id 123` | 没有它 NHRP 不工作，隧道等同于废口 |

另外，mGRE 接口**不支持 keepalive**（笔记在 P3 配 keepalive 的都是点到点 GRE）。mGRE 的可达性靠 NHRP 与 IGP 邻居状态来判断。

### 5.7 验证命令与期望输出

**NHRP 与 DMVPN 状态检查**

```
! ① Hub 上看 NHRP 映射表：每个 Spoke 一条动态映射
R1# show ip nhrp
10.1.123.2/32 via 10.1.123.2
  Tunnel0 created 00:02:15, expire 01:57:45
  Type: dynamic, Flags: registered
  NBMA address: 61.128.1.2
10.1.123.3/32 via 10.1.123.3
  Tunnel0 created 00:01:40, expire 01:58:20
  Type: dynamic, Flags: registered
  NBMA address: 172.9.1.3

! ② Spoke 上看 NHS 注册状态
R2# show ip nhrp nhs
NHS 10.1.123.1
  Interface Tunnel0
    NHS State: RE  (Registered Expecting)

! ③ DMVPN 总览（本笔记补充的常用命令）
R1# show dmvpn
Legend: Attrb --> S - Static, D - Dynamic, I - Incomplete
        N - NATed, L - Local, X - No Socket
        # Ent --> Number of NHRP entries with same NBMA peer

Type:Spoke, Locl Nbma Addr:61.128.1.2, Nbma Addr:61.128.1.2
Type:Spoke, Locl Nbma Addr:172.9.1.3, Nbma Addr:172.9.1.3
```

怎么读：

-   `Type: dynamic, Flags: registered`：说明这是 Spoke **主动注册**上来的动态映射，Hub 没有手工配置；
-   `NBMA address: 61.128.1.2`：解析结果，即 Spoke 的公网地址；
-   `expire 01:57:45`：注册有效期，Spoke 会周期性刷新；
-   `NHS State: RE`（Registered Expecting）表示注册成功；
-   `show dmvpn` 里的 `Type:Spoke` 表示对端是 Spoke，`Type:Hub` 表示对端是 Hub。

> **实验提示**
>
> 排错顺序：① `show ip nhrp`（映射有没有）；② `show ip nhrp nhs`（注册状态）；③ `ping` 隧道地址（通不通）；④ `show ip eigrp neighbors` / `show ip ospf neighbor`（IGP 邻居）。NHRP 不通时先查公网路由与 network-id 是否两端一致。

本章小结

1.  Internet 是 NBMA：支持单播、不支持组播，这是 GRE 与 NHRP 存在的理由。
2.  NHRP 做"隧道地址 → NBMA 地址"解析，相当于 overlay 世界的 ARP。
3.  NHS（Hub）维护映射表，NHC（Spoke）注册；network-id 两端必须一致。
4.  DMVPN 四组件：mGRE 与 NHRP 必选，IPSec 与 IGP 可选。
5.  mGRE 只配 source、模式 multipoint、不支持 keepalive。
6.  三站点拓扑：总部 R1（202.100.1.1）、分支一 R2（61.128.1.2）、分支二 R3（172.9.1.3），隧道网段 10.1.123.0/24。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：NHRP 解析的是什么到什么？和 ARP 有什么区别？

NHRP 把**隧道地址（overlay 地址，如 10.1.123.3）解析成 NBMA 地址（underlay 公网地址，如 172.9.1.3）**。ARP 是把 IP 解析成 MAC。类比关系是：ARP 解决"局域网里下一跳的物理地址"，NHRP 解决"NBMA 网络里下一跳的公网地址"。

**为什么：** 笔记 P10 原文"NHRP：把地址解析成NBMA地址；ARP：把IP解析成MAC"。

#### 问：DMVPN 的四个组件里哪两个必选？为什么？

必选是 **mGRE 与 NHRP**。mGRE 让一个隧道口能连多个对端，NHRP 提供地址解析与动态注册，二者缺一，DMVPN 的"多点 + ZTP"就不成立。IPSec（安全）与 IGP（路由）都可按需取舍。

**为什么：** 笔记 P10 原文"必选：mGRE、NHRP；可选：IPSec、IGP"。

#### 问：mGRE 接口为什么不能配 `tunnel destination`？

因为 mGRE 要同时连多个对端，对端地址不固定，destination 交给 NHRP 动态解析。配了 destination 就退化成点到点隧道，失去多点能力。

**为什么：** 笔记 P12/P13 的 Hub 配置只有 `tunnel source 202.100.1.1`，而 Spoke 第一阶段的点到点 GRE 才配 `tunnel destination 202.100.1.1`。

#### 问：`ip nhrp nhs` 后面跟的是什么地址？`ip nhrp map` 的两个参数分别是什么？

`ip nhrp nhs 10.1.123.1` 跟的是 NHS 的**隧道地址**；`ip nhrp map 10.1.123.1 202.100.1.1` 第一个参数是隧道地址、第二个参数是对应的公网（NBMA）地址。记法：NHS 用 overlay 地址，map 是 overlay→underlab 的映射。

**为什么：** 笔记 P12/P13 批注："//配置10.1.123.1为NHS"、"//R1（NHS）的NHRP单播映射"。

#### 问：为什么 `ip nhrp network-id` 两端必须一致？

它用来标识一个 NHRP 网络。Hub 与 Spoke 的 network-id 不同，Spoke 的注册报文会被 Hub 认为不属于同一个 NHRP 网络而丢弃，映射表建不起来。

**为什么：** 笔记 P12/P13 批注："//NHRP的Network ID（两端得一致）"。

#### 问：`show ip nhrp` 里 `Type: dynamic, Flags: registered` 说明了什么？

说明这条映射是 **Spoke 主动注册**上来的（动态），Hub 侧没有手工配置；`NBMA address` 就是解析出的对端公网地址，`expire` 是注册有效期。

**为什么：** 这是本笔记补充的输出解读，命令本身是 NHRP 的标准验证命令，具体字段以设备实际输出为准。

#### 问：本讲实验拓扑里三个站点分别用哪个公网网段？为什么要这样设计？

总部 202.100.1.0/24（R1 Gi0/0 .1）、分支一 61.128.1.0/24（R2 Gi0/0 .2）、分支二 172.9.1.0/24（R3 Gi0/0 .3）。三个站点用不同网段，才能演示"NHRP 把不同的隧道地址解析成不同的 NBMA 地址"；若公网地址相同，NHRP 映射就失去意义。

**为什么：** 笔记 P9 拓扑图标注：VLAN 202 = 202.100.1.0/24、VLAN 61 = 61.128.1.0/24、VLAN 172 = 172.9.1.0/24。

## 06 DMVPN 演进：从 GRE over IPSec 到第三阶段

> **本章目标**
>
> 把笔记 P10、P11 的五种形态串成一条演进线，说清每一阶段"解决了什么、牺牲了什么"，并掌握 NHRP 重定向与捷径切换的工作过程。

### 6.1 五种形态一张表 （课堂笔记 P10、P11）

**表 6-1　从 GRE over IPSec 到 DMVPN 第三阶段**

| 形态 | Hub 侧 | Spoke 侧 | 动态地址 | ZTP | Spoke 互访 |
| --- | --- | --- | --- | --- | --- |
| GRE over IPSec（不动态，不多点） | 点到点 GRE | 点到点 GRE | 否 | 否 | 需额外隧道 |
| 静态 mGRE over IPSec（不动态，多点） | **mGRE** | 点到点 GRE | 否（需静态 NBMA） | **否** | 绕 Hub |
| 第一阶段（动态，多点） | mGRE | 点到点 GRE | **是** | **是** | 必须经过 Hub |
| 第二阶段（动态，多点） | mGRE | **mGRE** | 是 | 是 | 直连（靠路由下一跳） |
| 第三阶段（动态，多点） | mGRE | mGRE | 是 | 是 | 直连（靠 NHRP 重定向与捷径切换） |

这条演进线的主轴是三件事：**能不能用动态公网地址（动态）、一个隧道口能不能连多个对端（多点）、Spoke 之间能不能直连**。

### 6.2 GRE over IPSec：不动态、不多点 （课堂笔记 P10）

> **课堂笔记原文**
>
> "GRE over IPSec（不动态，不多点）：两端站点使用点到点GRE连接"，红色批注"如果要连接多个站点，需要部署多个GRE隧道"。

这是最原始的形态：两两之间各建一条点到点 GRE。N 个站点全互联需要 **N(N−1)/2** 条隧道，每个站点要配 N−1 个 Tunnel 接口。分支数量一多，配置量与性能开销都无法接受。

> **易错点**
>
> 很多人以为"多点"只是省接口，其实它同时解决了**配置耦合**（新站点要不要改老站点配置）与**隧道数量**（是 N² 还是 N）两个问题。

### 6.3 静态 mGRE over IPSec：多点但不动态 （课堂笔记 P10）

> **课堂笔记原文**
>
> "静态mGRE over IPSec（不动态，多点）：Hub站点使用mGRE，Spoke站点使用点到点GRE"，绿色批注"Hub和Spoke上都只需要部署一个GRE隧道，减少了性能的开销"，红色批注"Spoke需要使用静态NBMA地址""添加Spoke时，需要修改Hub端的配置（无法实现ZTP）"。

改进点：Hub 用 mGRE，**Hub 上只需要一个隧道口**，性能开销从 N 条隧道降到 1 条。遗留问题：

-   **Spoke 必须用静态公网地址**：Hub 要手工为每个 Spoke 写 NHRP 映射，动态拨号（DHCP）场景用不了；
-   **加 Spoke 要改 Hub 配置**：违反 ZTP（Zero Touch Provisioning，零接触部署），运维成本高。

> **关键点**
>
> ZTP 的含义是"新设备上电、插上网线、拿到地址就能自动上线，不需要人工去改中心配置"。DMVPN 第一阶段起才真正实现 ZTP——这正是"动态"两个字的商业价值。

### 6.4 第一阶段：动态多点，Spoke 互访必须过 Hub （课堂笔记 P10）

> **课堂笔记原文**
>
> "DMVPN发展的第一阶段（动态，多点）：Hub站点使用mGRE，Spoke站点使用点到点GRE"，绿色批注"Hub和Spoke上都只需要部署一个GRE隧道""Spoke可以使用动态NBMA地址""添加Spoke时，无需修改Hub端的配置（可以实现ZTP）""可以做路由汇总"，红色批注"Spoke访问Spoke必须经过Hub""组播流量放大严重（GRE外层IP是单播，通过复制的方式转发组播包）"。

第一阶段把"动态"补上了：Spoke 主动向 Hub 注册，Hub 不用为它写任何配置，Spoke 用 DHCP 拨号也能上线。**但 Spoke 之间是两条独立的点到点 GRE**，它们之间没有直接的隧道，所以 R2 访问 R3 必须 R2 → Hub → R3 绕行。

好处是：**Hub 上可以做路由汇总**——因为所有 Spoke 的路由下一跳都指向 Hub，汇总路由（下一跳 = Hub）完全符合转发路径，不会产生次优路径。

### 6.5 第二阶段：靠调整路由下一跳实现直连 （课堂笔记 P11）

> **课堂笔记原文**
>
> "DMVPN发展的第二阶段（动态，多点）：Hub站点使用mGRE，Spoke站点使用mGRE，通过~~调整路由协议的下一跳~~（原文有黄色删除线）实现Spoke直接访问Spoke"，绿色批注"Hub和Spoke上都只需要部署一个GRE隧道""Spoke可以使用动态NBMA地址""添加Spoke时，无需修改Hub端的配置（可以实现ZTP）""Spoke访问Spoke无需经过Hub"，红色批注"无法在Hub上做路由汇总（汇总路由的下一跳指向Hub）""组播流量放大严重"。

第二阶段把 Spoke 也改成 mGRE，于是任意两个 Spoke 之间**物理上具备**直接建隧道的能力。剩下的问题是：路由怎么让流量直接走对端？答案是**让 Spoke 学到的路由下一跳指向对端 Spoke 而不是 Hub**（笔记 P13、P17 的"调整路由"段落：EIGRP 关闭水平分割 + 关闭 next-hop-self；OSPF 改广播网络类型 + Spoke 放弃 DR）。

代价是**无法在 Hub 上做路由汇总**：汇总路由的下一跳必然是 Hub，Spoke 收到汇总路由后会把流量发给 Hub，直连能力就被浪费了。所以第二阶段要么全网明细路由（路由表膨胀），要么放弃直连。

### 6.6 第三阶段：NHRP 重定向与捷径切换 （课堂笔记 P11）

> **课堂笔记原文**
>
> "DMVPN发展的第三阶段（动态，多点）：Hub站点使用mGRE，Spoke站点使用mGRE，通过~~NHRP~~（原文有黄色删除线）NHRP重定向和捷径切换实现Spoke直接访问Spoke"，绿色批注除包含第二阶段全部优点外，额外有"可以在Hub上做路由汇总（汇总路由的下一跳指向Hub）""针对组播流量可以实现DMVPN的层次化部署"。

第三阶段把"直连"从路由面搬到了**数据面**：路由仍然可以汇总（下一跳指向 Hub），但 NHRP 会在转发时"截胡"，把流量直接送给对端 Spoke。这就是它能同时拥有"汇总"和"直连"的原因。

笔记 P11 给了两条定义，逐字展开：

**表 6-2　NHRP 重定向与捷径切换（课堂笔记 P11 原文）**

| 机制 | 笔记原文 | 触发条件与作用 |
| --- | --- | --- |
| NHRP 重定向（Hub 侧） | "拥有相同NHRP Network-ID的GRE隧道流量从同一个接口进出即可触发""告知流量发起方，有更优的路径" | Hub 发现某个 mGRE 报文**从同一个接口进、又从同一个接口出**（说明流量其实不必绕 Hub），就给发起方发一个重定向报文，告诉他有更优路径 |
| NHRP 捷径切换（Spoke 侧） | "收到NHRP重定向后触发""尝试解析目的地址的NBMA" | Spoke 收到重定向后，向 NHS 发起解析请求，拿到**目的地址对应的 NBMA 地址**，然后建立直连隧道 |

> **关键点**
>
> "同一个接口进出"是重定向的触发条件，也是理解第三阶段的钥匙：因为 Hub 的 mGRE 接口既是入接口也是出接口，凡是 Hub 转发给另一个 Spoke 的流量，必然满足这个条件。**第一阶段 Spoke 用点到点 GRE，进出不是同一接口，所以永远触发不了**。

### 6.7 手绘拓扑的文字解读 （课堂笔记 P11）

笔记 P11 的拓扑图上画了四种颜色的箭头，它们完整描述了一次 Spoke 直连的建立过程：

**表 6-3　P11 手绘箭头的含义**

| 颜色与形状 | 路径 | 含义 |
| --- | --- | --- |
| 绿色箭头 | R2 → R1 → R3 | **第一包**：R2 要访问 R3 的 10.1.3.3，路由下一跳是 Hub，于是流量先到 R1，再由 R1 转给 R3 |
| 青色箭头（从 Hub 发回） | R1 → R2、R1 → R3 | **NHRP 重定向报文**：R1 发现流量从同一个 mGRE 接口进出，通知 R2 "有更优路径" |
| 青色圆圈 | 圈住 R3 的 Lo0 `10.1.3.3/24` | **要解析的目的地址**：捷径切换要问的就是"10.1.3.3 的 NBMA 地址是多少" |
| 红色箭头（横向） | R2 ↔ R3 | **直连隧道建立后的后续流量**：不再经过 Hub |

把整个过程串起来：

1.  R2 要访问 10.1.3.3，查路由，下一跳是 Hub（R1），**第一包走绿色路径**；
2.  R1 发现该报文从 Tunnel0 进、又从 Tunnel0 出，触发 **NHRP 重定向**，向 R2 发出青色箭头所示的通知；
3.  R2 收到重定向，触发**捷径切换**，向 NHS 请求解析 10.1.3.3 的 NBMA 地址；
4.  解析结果为 172.9.1.3（R3 的公网地址），R2 与 R3 **建立直连 GRE/IPSec 隧道**（需 NHRP 映射与 IKE 协商）；
5.  后续流量走**红色横向路径**，不再绕 Hub。

> **实验提示**
>
> 验证这个过程：① 在 R2 上 `ping 10.1.3.3 source 10.1.2.2`（第一包可能丢）；② 立刻在 R1 上 `show ip nhrp`，能看到 R3 的映射被 R2 查询过；③ 在 R2 上 `show dmvpn detail`，能看到新增一条对 R3 的动态条目；④ `traceroute 10.1.3.3` 确认路径只剩一跳（直连）。

### 6.8 三阶段详细对比 （课堂笔记 P10、P11）

**表 6-4　DMVPN 三阶段逐项对比（笔记红绿批注汇总）**

| 特性 | 第一阶段 | 第二阶段 | 第三阶段 |
| --- | --- | --- | --- |
| Hub 隧道 | mGRE | mGRE | mGRE |
| Spoke 隧道 | 点到点 GRE | mGRE | mGRE |
| 只部署一个 GRE 隧道 | 是 | 是 | 是 |
| Spoke 可用动态 NBMA 地址 | 是 | 是 | 是 |
| 加 Spoke 无需改 Hub（ZTP） | 是 | 是 | 是 |
| Spoke 互访无需经过 Hub | **否**（红色） | 是 | 是 |
| Hub 上可做路由汇总 | 是 | **否**（红色） | **是**（绿色） |
| 组播流量放大严重 | **是**（红色） | **是**（红色） | 可用层次化部署缓解 |
| 实现直连的机制 | — | 调整路由协议下一跳 | NHRP 重定向 + 捷径切换 |
| 关键命令 | Hub `ip nhrp map multicast dynamic` | Spoke 加 `ip nhrp map` / `map multicast` | Hub `ip nhrp redirect`，Spoke `ip nhrp shortcut` |

### 6.9 组播流量放大与层次化 DMVPN （课堂笔记 P10、P11、P15）

笔记两次强调"组播流量放大严重（GRE外层IP是单播，通过复制的方式转发组播包）"。原理：

-   mGRE 的外层是**单播**，一个组播包要送给 N 个 Spoke，Hub 必须**复制 N 份**分别封装；
-   所以 Hub 的出方向流量 = N × 入方向流量，Spoke 越多放大越严重；
-   第一、第二阶段都有这个问题，第三阶段靠**层次化 DMVPN**缓解。

笔记 P15 的手绘图展示了层次化：拓扑下方新增四台手绘路由器 R11、R12、R13、R14，紫色线从 Branch 1 侧连到 R11、R12，绿色线从 Branch 2 侧连到 R13、R14，**一条红色粗线从 R11 直接画到 R14**，右侧红框写着"DMVPN的层次化部署"。

**图 6-1　层次化 DMVPN：Spoke 兼任下一级 Hub**

```mermaid
flowchart TB
  HUB["总部 Hub R1"]
  subgraph B1["Branch 1"]
    R2["R2 Spoke 兼任二级 Hub"]
    R11["R11 下级 Spoke"]
    R12["R12 下级 Spoke"]
    R2 --- R11
    R2 --- R12
  end
  subgraph B2["Branch 2"]
    R3["R3 Spoke 兼任二级 Hub"]
    R13["R13 下级 Spoke"]
    R14["R14 下级 Spoke"]
    R3 --- R13
    R3 --- R14
  end
  HUB --- R2
  HUB --- R3
  R11 -. "跨层流量 需要层次化设计" .- R14
```

笔记 P15 中紫色线是 Branch 1 侧的二级连接，绿色线是 Branch 2 侧的二级连接，红色粗线是 R11↔R14 的跨层流量——层次化部署要解决的就是这类流量与组播放大问题。

层次化的收益是**把组播复制从总部下放到分支**：总部只复制到各分支的二级 Hub，二级 Hub 再复制给自己的下级 Spoke，总部的放大倍数从"全网 Spoke 数"降到"分支数"。笔记 P11 把这一条写成第三阶段的绿色优点："针对组播流量可以实现DMVPN的层次化部署"。

> **关键点**
>
> 选型口诀：**分支少、只要互通 → 第一阶段；分支多、要直连且能接受明细路由 → 第二阶段；要直连又要汇总、还要组播 → 第三阶段**。生产环境绝大多数选第三阶段。

本章小结

1.  演进主线：动态公网地址、隧道数量、Spoke 直连能力。
2.  静态 mGRE 解决了隧道数量，但 Spoke 必须静态地址、加 Spoke 要改 Hub。
3.  第一阶段实现 ZTP 与动态地址，但 Spoke 互访必须过 Hub；可在 Hub 做汇总。
4.  第二阶段 Spoke 也用 mGRE，靠调整路由下一跳直连，代价是无法汇总。
5.  第三阶段靠 NHRP 重定向（Hub 触发）与捷径切换（Spoke 触发），同时拥有直连与汇总。
6.  重定向的触发条件是"同一接口进出"，第一阶段 Spoke 用点到点 GRE 无法触发。
7.  组播放大源于外层单播复制，第三阶段用层次化 DMVPN 缓解。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：静态 mGRE over IPSec 与第一阶段的核心差别是什么？

差别在**动态**：静态 mGRE 的 Spoke 必须用**静态 NBMA 地址**，且**加 Spoke 要改 Hub 配置**（无法 ZTP）；第一阶段 Spoke 可用**动态地址**并主动注册，加 Spoke **无需改 Hub**（可 ZTP）。两者 Hub 侧都是 mGRE + 一个隧道口。

**为什么：** 笔记 P10 的红绿批注：静态 mGRE"Spoke需要使用静态NBMA地址""添加Spoke时，需要修改Hub端的配置（无法实现ZTP）"；第一阶段"Spoke可以使用动态NBMA地址""添加Spoke时，无需修改Hub端的配置（可以实现ZTP）"。

#### 问：为什么第二阶段无法在 Hub 上做路由汇总，第三阶段却可以？

第二阶段的直连靠**路由下一跳指向对端 Spoke**，若 Hub 汇总，汇总路由下一跳是 Hub，Spoke 会把流量发给 Hub，直连失效。第三阶段的直连靠 **NHRP 数据面截胡**，路由仍可汇总（下一跳指向 Hub），但 NHRP 会在转发时把流量直接送到对端。

**为什么：** 笔记 P11 红色批注"无法在Hub上做路由汇总（汇总路由的下一跳指向Hub）"；第三阶段绿色批注"可以在Hub上做路由汇总（汇总路由的下一跳指向Hub）"。

#### 问：NHRP 重定向的触发条件是什么？第一阶段能触发吗？

触发条件是**拥有相同 NHRP Network-ID 的 GRE 隧道流量从同一个接口进出**。第一阶段 Spoke 用点到点 GRE，Spoke 之间的流量进出不是同一个接口，Hub 不会触发重定向。

**为什么：** 笔记 P11 原文："NHRP重定向：拥有相同NHRP Network-ID的GRE隧道流量从同一个接口进出即可触发；告知流量发起方，有更优的路径"。

#### 问：捷径切换做了什么？它需要向谁请求？

捷径切换在 Spoke 收到 NHRP 重定向后触发，作用是**尝试解析目的地址的 NBMA 地址**（例如把 10.1.3.3 解析成 172.9.1.3）。请求发给 NHS（Hub），拿到结果后与对端 Spoke 建立直连隧道。

**为什么：** 笔记 P11 原文："NHRP捷径切换：收到NHRP重定向后触发；尝试解析目的地址的NBMA"；拓扑图上青色圆圈圈住 R3 的 Lo0 10.1.3.3。

#### 问：组播流量放大为什么是 mGRE 的固有问题？

因为 mGRE 的外层 IP 是**单播**，Hub 要把一个组播包送给 N 个 Spoke，就必须复制 N 份分别封装，出方向流量是入方向的 N 倍。第一、第二阶段都有这个问题，第三阶段用层次化部署把复制下放到二级 Hub 来缓解。

**为什么：** 笔记 P10/P11 红色批注"组播流量放大严重（GRE外层IP是单播，通过复制的方式转发组播包）"；P15 手绘"DMVPN的层次化部署"。

#### 问：第三阶段比第二阶段多了哪两条命令？分别配在哪一端？

Hub 加 `ip nhrp redirect`（开启 NHRP 重定向），Spoke 加 `ip nhrp shortcut`（开启捷径切换）。笔记在 P17 明确批注："//开启NHRP重定向"在 R1，"//开启捷径切换"在 R2/R3。

**为什么：** 笔记 P17 的第三阶段配置里，R1 有 `ip nhrp redirect`，R2/R3 有 `ip nhrp shortcut`；第二阶段（P13）两者都没有。

#### 问：N 个站点用点到点 GRE 全互联需要多少条隧道？DMVPN 用几个？

点到点全互联需要 **N(N−1)/2** 条隧道，每个站点配 N−1 个 Tunnel 接口。DMVPN 每个站点只需**一个** mGRE 隧道口（Hub 与 Spoke 都是），隧道总数降到 N 条量级。

**为什么：** 笔记 P10 红色批注"如果要连接多个站点，需要部署多个GRE隧道"；绿色批注"Hub和Spoke上都只需要部署一个GRE隧道，减少了性能的开销"。

## 07 第一阶段：配置、注册流程与验证

> **本章目标**
>
> 把第一阶段 DMVPN 的三台设备配置完整敲出来，理解每一条 NHRP 命令的作用与 NHRP 注册的完整流程，并能用 `show ip nhrp` 与 `traceroute` 验证"Spoke 互访必须过 Hub"。

### 7.1 第一阶段的角色分工 （课堂笔记 P12）

**表 7-1　第一阶段三台设备的角色与隧道模式**

| 设备 | 角色 | 隧道模式 | NHRP 角色 | 关键 NHRP 命令 |
| --- | --- | --- | --- | --- |
| R1 | Hub | `tunnel mode gre multipoint` | NHS | `ip nhrp network-id 123` + `ip nhrp map multicast dynamic` |
| R2 | Spoke | `tunnel mode gre ip`（点到点） | NHC | `ip nhrp network-id 123` + `ip nhrp nhs 10.1.123.1` |
| R3 | Spoke | `tunnel mode gre ip`（点到点） | NHC | 同 R2 |

> **关键点**
>
> 第一阶段 Spoke 是**点到点 GRE**，所以它**必须配 `tunnel destination`**（指向 Hub 的公网地址）；Hub 是 mGRE，**不配 destination**。这个不对称是识别第一阶段配置的最快方法。

### 7.2 Hub（R1）完整配置 （课堂笔记 P12）

**R1 Hub：第一阶段完整配置（课堂笔记 P12）**

```
! ===== 加密部分 =====
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
! 0.0.0.0 表示接受任意对端（笔记中黄色高亮）
crypto isakmp key CCIE!nfr4 address 0.0.0.0

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

crypto ipsec profile IPSEC-P
 set transform-set TS

! ===== 隧道与 NHRP =====
interface Tunnel0
 tunnel mode gre multipoint        ! //Tunnel类型为mGRE
 tunnel source 202.100.1.1
 tunnel protection ipsec profile IPSEC-P
 ip nhrp network-id 123              ! //NHRP的Network ID（两端得一致）
 ip nhrp map multicast dynamic       ! //配置动态组播映射（谁找我注册就发给谁）
 ip address 10.1.123.1 255.255.255.0
```

逐条解读 Hub 的关键命令：

-   `crypto isakmp key ... address 0.0.0.0`：Hub 面对**任意公网地址的 Spoke**，不可能逐个写密钥，所以用 `0.0.0.0` 表示"任何对端都用这个密钥"。**Spoke 侧必须写具体地址**（`address 202.100.1.1`），否则 Spoke 不知道该把密钥给谁。
-   `tunnel mode gre multipoint`：一个隧道口对多个 Spoke。
-   `ip nhrp map multicast dynamic`：Hub 的组播映射用**动态**——"谁找我注册，组播就转发给谁"。这是第一阶段 Hub 唯一需要的 NHRP 映射命令，Hub **不需要** `ip nhrp map` 静态映射。
-   `mode transport`：传输模式，只有一层公网 IP（见第 02 章）。

> **易错点**
>
> Hub 上**不要**配 `ip nhrp nhs`（Hub 自己就是 NHS），也**不要**配静态 `ip nhrp map`（Spoke 地址可能是动态的，静态映射会失效）。

### 7.3 Spoke（R2 / R3）完整配置 （课堂笔记 P12、P13）

**R2 Spoke：第一阶段完整配置（课堂笔记 P12）**

```
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
! Spoke 侧写具体对端地址
crypto isakmp key CCIE!nfr4 address 202.100.1.1

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

crypto ipsec profile IPSEC-P
 set transform-set TS

interface Tunnel0
 tunnel mode gre ip                  ! 点到点 GRE
 tunnel source GigabitEthernet0/0     ! //兼容动态公网地址
 tunnel destination 202.100.1.1
 tunnel protection ipsec profile IPSEC-P
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1               ! //配置10.1.123.1为NHS
 ip address 10.1.123.2 255.255.255.0
```

R3 与 R2 结构完全相同，只有三处不同：`crypto isakmp key ... address 202.100.1.1`（同为 Hub 地址）、`tunnel destination 202.100.1.1`（同为 Hub）、`ip address 10.1.123.3 255.255.255.0`。

> **关键点**
>
> `tunnel source GigabitEthernet0/0` 用**接口名**而不是 IP 地址，笔记批注写的是"//兼容动态公网地址"。原因：Spoke 的公网口可能是 DHCP 拨号，地址会变；写接口名时，隧道源地址会**自动跟随接口地址变化**，不需要人工改配置。这是实现 ZTP 的关键细节之一。

> **易错点**
>
> Spoke 用接口名做 source 时，**tunnel destination 必须写 IP**（对端 Hub 的公网地址是固定的）。如果 Hub 的公网地址也是动态的，就只能靠 DDNS + 域名解析，本讲不涉及。

### 7.4 NHRP 注册流程（补充）

笔记只给了命令，没有画注册流程。这里把第一阶段 Spoke 上线的完整过程补出来：

1.  Spoke 的 Tunnel0 `no shutdown` 后，检测到 `tunnel destination` 有路由，接口变为 up；
2.  Spoke 根据 `ip nhrp nhs 10.1.123.1`，向 NHS 发送 **NHRP 注册请求**，请求里带自己的隧道地址（10.1.123.2）与公网地址（61.128.1.2）；
3.  Hub 收到后在自己的 NHRP 映射表里建立一条**动态映射**（Type: dynamic, Flags: registered），并回复注册应答；
4.  Hub 的 `ip nhrp map multicast dynamic` 生效：从此 Hub 把组播（OSPF/EIGRP Hello）转发给这个 Spoke；
5.  IGP 邻居建立，路由开始交换；
6.  Spoke 周期性重新注册（`expire` 倒计时），保证映射不过期。

> **实验提示**
>
> 注册失败最常见的三个原因：① `network-id` 两端不一致；② Spoke 到 Hub 公网地址不通（`ping 202.100.1.1` 验证）；③ IPSec 协商失败导致 NHRP 报文被丢弃（先看 `show crypto isakmp sa`）。NHRP 走 IP 协议号 54，中间设备要放行。

### 7.5 第一阶段的路由怎么走

第一阶段 Spoke 之间没有直接隧道，所以 R2 访问 R3 的 10.1.3.3 时：

**图 7-1　第一阶段 Spoke 互访路径**

```mermaid
flowchart LR
  R2["R2 Spoke<br/>10.1.123.2"] --> R1["R1 Hub<br/>10.1.123.1"]
  R1 --> R3["R3 Spoke<br/>10.1.123.3"]
  R2 -. "没有直接隧道" .- R3
```

第一阶段 Spoke 之间的流量必须经过 Hub，路径是 R2 → R1 → R3，Hub 既是路由下一跳也是隧道中转点。

**表 7-2　第一阶段的路由设计**

| 项 | 做法 | 原因 |
| --- | --- | --- |
| IGP | EIGRP 或 OSPF 跑在 Tunnel0 上 | 把各站点内网路由传到全网 |
| Hub 汇总 | **可以**在 Hub 上做路由汇总 | 所有 Spoke 路由下一跳都是 Hub，汇总不会产生次优路径 |
| Spoke 路由下一跳 | 指向 Hub | Spoke 之间没有直接隧道，只能交给 Hub |
| EIGRP 特殊配置 | Hub 上 `no split-horizon` | 否则 Hub 从 Tunnel0 学到的路由不会再从 Tunnel0 发出去，Spoke 之间学不到路由 |
| OSPF 特殊配置 | Hub/Spoke 改成 broadcast 网络类型 | 默认的点到点网络类型在 mGRE 上邻居建不起来（详见第 08 章） |

### 7.6 验证命令与期望输出

**Hub 侧验证 NHRP 注册与隧道状态**

```
! ① Hub 映射表：应看到两个 dynamic + registered
R1# show ip nhrp
10.1.123.2/32 via 10.1.123.2
  Tunnel0 created 00:01:05, expire 01:58:55
  Type: dynamic, Flags: registered
  NBMA address: 61.128.1.2
10.1.123.3/32 via 10.1.123.3
  Tunnel0 created 00:00:48, expire 01:59:12
  Type: dynamic, Flags: registered
  NBMA address: 172.9.1.3

! ② 隧道接口状态
R1# show interface Tunnel0 | include Tunnel
  Tunnel source 202.100.1.1 (GigabitEthernet0/0), destination unknown
  Tunnel protocol/transport GRE/Multipoint
  Tunnel transport MTU 1476 bytes

! ③ 确认对端 Spoke 已上线
R1# show dmvpn
Type:Spoke, Locl Nbma Addr:61.128.1.2, Nbma Addr:61.128.1.2
Type:Spoke, Locl Nbma Addr:172.9.1.3, Nbma Addr:172.9.1.3
```

> **关键点**
>
> Hub 的 `show interface Tunnel0` 会显示 `destination unknown`——这**不是错误**，因为 mGRE 不配 destination。真正要看的是 `Tunnel protocol/transport GRE/Multipoint`，它证明这是 mGRE 接口。

**Spoke 侧验证与路径验证**

```
! ① Spoke 注册状态
R2# show ip nhrp nhs
NHS 10.1.123.1
  Interface Tunnel0
    NHS State: RE  (Registered Expecting)

! ② Spoke 学到的路由：下一跳应是 Hub 的隧道地址
R2# show ip route 10.1.3.0
Routing entry for 10.1.3.0/24
  Known via "eigrp 90", distance 90, metric 30720
  Last update from 10.1.123.1 on Tunnel0, 00:02:11 ago
  Routing Descriptor Blocks:
  * 10.1.123.1, from 10.1.123.1, 00:02:11 ago, via Tunnel0

! ③ 路径验证：两跳，第一跳是 Hub
R2# traceroute 10.1.3.3
Type escape sequence to abort.
Tracing the route to 10.1.3.3
  1 10.1.123.1 8 msec 4 msec 4 msec
  2 10.1.123.3 12 msec *  8 msec
```

> **实验提示**
>
> `traceroute` 是区分三个阶段最直观的工具：**两跳（经过 Hub）= 第一阶段；一跳（直达对端 Spoke）= 第二/第三阶段**。做完第 08、09 章的实验后，再用同样的命令对比，差异一目了然。

### 7.7 第一阶段常见错误

**表 7-3　第一阶段故障排查表**

| 现象 | 可能原因 | 检查命令 |
| --- | --- | --- |
| Hub 上 `show ip nhrp` 空 | Spoke 未注册：network-id 不一致 / 公网不通 / IPSec 未建立 | `show ip nhrp nhs`（Spoke 侧）、`ping 202.100.1.1`、`show crypto isakmp sa` |
| Spoke 隧道 down | `tunnel destination` 无路由或写错 | `show ip route 202.100.1.1`、`show interface Tunnel0` |
| NHRP 注册成功但 IGP 邻居建不起来 | Hub 缺组播映射 / OSPF 网络类型不对 / EIGRP 水平分割未关 | `show ip eigrp neighbors`、`show ip ospf neighbor`、`show run interface Tunnel0` |
| Spoke 之间 ping 不通 | 路由没学到（Hub 水平分割） | Hub 上 `show run | section router eigrp` 看 `no split-horizon` |
| 大包不通、小包通 | MTU / 分片 | `ping ... size 1400`、`show interface Tunnel0 | include MTU` |

本章小结

1.  第一阶段 = Hub mGRE（不配 destination）+ Spoke 点到点 GRE（必须配 destination）。
2.  Hub 密钥写 `address 0.0.0.0`，Spoke 写 Hub 的具体公网地址。
3.  Hub 只需 `ip nhrp map multicast dynamic`，Spoke 只需 `ip nhrp nhs`。
4.  Spoke 的 `tunnel source` 用接口名，是为了兼容动态公网地址（ZTP）。
5.  NHRP 注册：Spoke 主动注册 → Hub 建动态映射 → 组播映射生效 → IGP 邻居建立。
6.  第一阶段 Spoke 互访必须过 Hub，`traceroute` 显示两跳。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：为什么 Hub 的预共享密钥写 `address 0.0.0.0`，而 Spoke 写具体地址？

Hub 面对任意多个公网地址可能变化的 Spoke，无法逐个写密钥，用 `0.0.0.0` 表示"任何对端都用这个密钥"。Spoke 只与 Hub 通信，对端地址固定，写 `address 202.100.1.1` 更安全、更明确。

**为什么：** 笔记 P12 中 R1 的 `crypto isakmp key CCIE!nfr4 address 0.0.0.0` 里 0.0.0.0 被黄色高亮；R2/R3 写的是 `address 202.100.1.1`。

#### 问：Spoke 的 `tunnel source` 为什么用接口名而不用 IP？

为了**兼容动态公网地址**：Spoke 公网口可能是 DHCP 拨号，地址会变。写接口名时隧道源地址自动跟随接口地址变化，无需人工修改配置，这是实现 ZTP 的关键细节。

**为什么：** 笔记 P12/P13 批注："tunnel source GigabitEthernet0/0 //兼容动态公网地址"。

#### 问：Hub 上的 `ip nhrp map multicast dynamic` 是做什么的？为什么不用静态？

它让 Hub 把组播（OSPF/EIGRP Hello 等）**转发给所有注册上来的 Spoke**。用 dynamic 是因为 Spoke 的公网地址可能是动态的，Hub 无法预先写死；"谁找我注册就发给谁"正是它的语义。

**为什么：** 笔记 P12 批注："//配置动态组播映射（谁找我注册就发给谁）"。

#### 问：第一阶段 Hub 的 `show interface Tunnel0` 显示 `destination unknown` 是故障吗？

不是。mGRE 接口不配置 `tunnel destination`，对端由 NHRP 动态解析，所以显示 unknown 是正常的。判断是否正常应看 `Tunnel protocol/transport GRE/Multipoint` 与 `show ip nhrp` 里有没有动态映射。

**为什么：** 这是本笔记补充的输出解读；mGRE 不配 destination 见笔记 P12 的 Hub 配置。

#### 问：Spoke 之间 `traceroute` 显示两跳，说明什么？

说明流量**经过 Hub**（第一跳是 Hub 的隧道地址 10.1.123.1，第二跳才是对端 Spoke），这是第一阶段的特征。第二、第三阶段建立直连后，同一命令应只显示一跳。

**为什么：** 笔记 P10 红色批注"Spoke访问Spoke必须经过Hub"；这是本笔记补充的验证方法。

#### 问：Hub 上为什么不需要配 `ip nhrp nhs` 和静态 `ip nhrp map`？

Hub 自己就是 NHS，不需要指向别人；Spoke 的公网地址可能是动态的，静态映射会失效，所以只用动态注册 + 动态组播映射即可。

**为什么：** 笔记 P12/P13 中 R1 的 NHRP 配置只有 `network-id` 与 `map multicast dynamic`，R2/R3 才有 `nhs` 与 `map`。

#### 问：Spoke 已注册但 IGP 邻居建不起来，按什么顺序排查？

① Hub 是否有 `ip nhrp map multicast dynamic`（组播能否到 Spoke）；② OSPF 是否改成 broadcast 网络类型、EIGRP 是否关闭水平分割；③ 用 `show ip eigrp neighbors` / `show ip ospf neighbor` 确认邻居状态；④ 确认两端 `network` 宣告匹配到 Tunnel 口。

**为什么：** 笔记 P13/P14 的"调整路由"段落与排错提示"EIGRP排错：邻居 / 接口 / 进程；OSPF排错：邻居 / 接口 / 进程"。

## 08 第二阶段：Spoke 直连与路由协议调整

> **本章目标**
>
> 把 Spoke 改成 mGRE 并加上静态 NHRP 映射，理解"调整路由下一跳"到底在调什么，掌握 EIGRP 的水平分割/第三方下一跳与 OSPF 网络类型选择。

### 8.1 第二阶段与第一阶段的三处差异 （课堂笔记 P13）

**表 8-1　第二阶段相对第一阶段的变化**

| 位置 | 第一阶段 | 第二阶段 |
| --- | --- | --- |
| Spoke 隧道模式 | `tunnel mode gre ip` | **`tunnel mode gre multipoint`** |
| Spoke 的 destination | `tunnel destination 202.100.1.1` | **删除**（改由 NHRP 解析） |
| Spoke 的 NHRP 映射 | 只有 `ip nhrp nhs` | 增加 `ip nhrp map 10.1.123.1 202.100.1.1` 与 `ip nhrp map multicast 202.100.1.1` |

> **关键点**
>
> 为什么 Spoke 变成 mGRE 后要加静态映射？因为 mGRE 不配 destination，Spoke 就没有"去往 Hub 的封装目标"；`ip nhrp map` 正好补上这一环——它告诉 Spoke"隧道地址 10.1.123.1 对应公网 202.100.1.1"。`ip nhrp map multicast` 则告诉 Spoke"组播发给 Hub 的公网地址"。

### 8.2 第二阶段完整配置 （课堂笔记 P13）

**R1 Hub：第二阶段配置（课堂笔记 P13）**

```
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key CCIE!nfr4 address 0.0.0.0

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

crypto ipsec profile IPSEC-P
 set transform-set TS

interface Tunnel0
 tunnel mode gre multipoint        ! //Tunnel类型为mGRE
 tunnel source 202.100.1.1
 tunnel protection ipsec profile IPSEC-P
 ip nhrp network-id 123              ! //NHRP的Network ID（两端得一致）
 ip nhrp map multicast dynamic       ! //配置动态组播映射（谁找我注册就发给谁）
 ip address 10.1.123.1 255.255.255.0
```

**R2 Spoke：第二阶段配置（课堂笔记 P13）**

```
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key CCIE!nfr4 address 0.0.0.0

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

crypto ipsec profile IPSEC-P
 set transform-set TS

interface Tunnel0
 tunnel mode gre multipoint        ! 改成 mGRE
 tunnel source GigabitEthernet0/0     ! //兼容动态公网地址
 tunnel protection ipsec profile IPSEC-P
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1               ! //配置10.1.123.1为NHS
 ip nhrp map 10.1.123.1 202.100.1.1     ! //R1（NHS）的NHRP单播映射
 ip nhrp map multicast 202.100.1.1      ! //组播映射（组播发给谁）
 ip address 10.1.123.2 255.255.255.0
```

R3 与 R2 同构，只有 `ip address 10.1.123.3 255.255.255.0` 不同。

> **易错点**
>
> Spoke 的密钥在第二阶段笔记里写成了 `address 0.0.0.0`（第一阶段写的是 Hub 的具体地址）。两种写法都能工作，但 `0.0.0.0` 意味着 Spoke 会接受任意对端的密钥协商——在 Spoke 直连场景下这是必要的（对端 Spoke 的公网地址也是动态的），代价是密钥匹配面变宽。

### 8.3 "调整路由"到底在调什么 （课堂笔记 P13、P14）

> **课堂笔记原文**
>
> "调整路由：让Spoke站点的路由由下一跳指向对端Spoke（不要指向Hub）"。

这句话是第二阶段的灵魂。默认情况下，IGP 会让 Spoke 学到的路由**下一跳指向 Hub**（因为路由是从 Hub 学来的），于是流量仍然绕 Hub。要让它指向对端 Spoke，必须动路由协议的三个开关：

**表 8-2　让 Spoke 路由下一跳指向对端 Spoke 的三个开关**

| 协议 | 开关 | 不改会怎样 |
| --- | --- | --- |
| EIGRP | Hub 关闭水平分割（`no split-horizon`） | Hub 从 Tunnel0 学到的路由不会再从 Tunnel0 发出去，Spoke 之间学不到路由 |
| EIGRP | Hub 关闭 next-hop-self（`no next-hop-self`） | Hub 把路由发给 Spoke 时会把下一跳改成自己，流量仍然绕 Hub |
| OSPF | 改网络类型为 broadcast + Spoke 放弃 DR | 邻居建不起来，或 DR 选到 Spoke 导致全网 LSA 同步异常 |

### 8.4 EIGRP：水平分割与第三方下一跳 （课堂笔记 P13）

笔记给了两条定义，逐字展开：

**表 8-3　水平分割与第三方下一跳（课堂笔记 P13 原文）**

| 概念 | 笔记定义 | 在 DMVPN 里的后果 |
| --- | --- | --- |
| 水平分割 | "同一个接口收到的路由，不会从同一个接口发出" | Hub 的 Tunnel0 既是收路由的接口也是发路由的接口，默认情况下 Spoke 之间互相学不到路由 |
| 第三方下一跳 | "从同网段邻居收到的路由，如果发送给其他同网段邻居，下一跳不变" | 开启后，Hub 把 R3 的路由发给 R2 时**保持下一跳为 R3**，R2 就能直接封装给 R3 |

> **课堂示例勘误**
>
> 笔记写"EIGRP：默认关闭"，容易误读为"EIGRP 默认关闭水平分割"。准确说法是：**EIGRP 默认开启水平分割、默认关闭第三方下一跳**（即默认会把下一跳改成自己，也就是 next-hop-self 行为）。所以第二阶段需要同时做两件事：`no split-horizon` 关闭水平分割，`no next-hop-self` 开启第三方下一跳。笔记的"EIGRP：默认关闭"指的是**第三方下一跳默认关闭**。

**Hub 关闭水平分割与开启第三方下一跳（两种语法）**

```
! ===== 命名进程格式（EIGRP Named Mode）=====
router eigrp CCIE
 address-family ipv4 unicast autonomous-system 90
  af-interface Tunnel0
   no split-horizon          ! //关闭水平分割（命名进程格式）
   no next-hop-self          ! //开启第三方下一跳（命名进程格式）
   exit-af-interface

! ===== 数字进程格式（Classic EIGRP）=====
interface Tunnel0
 no ip split-horizon eigrp 90    ! //关闭水平分割（数字进程格式）
 no ip next-hop-self eigrp 90    ! //开启第三方下一跳（数字进程格式）
```

> **关键点**
>
> 两种语法**不要混用**：命名进程下 `af-interface Tunnel0` 里配的是不带 `ip` 前缀的 `no split-horizon` / `no next-hop-self`；数字进程下是在接口里配 `no ip split-horizon eigrp 90` / `no ip next-hop-self eigrp 90`，必须带 AS 号。写错地方命令会直接报错。

### 8.5 OSPF：网络类型选择与 DR 选举 （课堂笔记 P14、P15）

笔记 P14 给出第二阶段 OSPF 的两步：

**第二阶段 OSPF 配置（课堂笔记 P14）**

```
! ① Hub 与 Spoke 都改成广播网络类型
interface Tunnel0
 ip ospf network broadcast       ! //修改网络类型为广播（Hub、Spoke）

! ② Spoke 放弃 DR 选举
interface Tunnel0
 ip ospf priority 0             ! //优先级为0，放弃DR选举
```

> **关键点**
>
> 为什么必须让 Hub 当 DR？因为广播网络类型下要选 DR/BDR，DR 负责与其他所有路由器交换 LSA。若 Spoke 当上 DR，它需要与每个其他 Spoke 建立 FULL 邻接，**而 Spoke 之间此时并没有直接隧道**，邻接建不起来，全网 LSA 同步就会出问题。所以 Spoke 一律 `priority 0`，把 DR 让给 Hub。

笔记 P15 给出了完整的 OSPF 网络类型对比表（第二阶段高亮"广播（MA）"）：

**表 8-4　OSPF 网络类型对比（课堂笔记 P15 原文表格 + 补充说明）**

| OSPF 网络类型 | Hello/Dead | DR/BDR | /32 路由 | 手动指定邻居 | 适用说明 |
| --- | --- | --- | --- | --- | --- |
| **广播（MA）** | 10/40 | Yes | NO | NO | **第二阶段选它**：DR=Hub，Spoke 下一跳天然指向对端 Spoke |
| NBMA | 30/120 | Yes | NO | Yes | 需手工 `neighbor`，DMVPN 上不常用 |
| 点到点 | 10/40 | NO | NO | NO | mGRE 上邻居建不起来（无组播映射时） |
| 点到多点 | 30/120 | NO | Yes | NO | **第三阶段选它**：会生成 /32 主机路由 |
| 点到多点非广播 | 30/120 | NO | Yes | Yes | 需手工指定邻居 |
| Loopback | — | — | — | — | Loopback 口默认是 /32，不参与本表比较 |

四个列的含义补全：

-   **Hello/Dead**：默认 Hello 间隔与 Dead 间隔（秒）；
-   **DR/BDR**：该网络类型是否选举 DR/BDR；
-   **/32 路由**：是否会把邻居接口地址以 **/32 主机路由**形式放进路由表（点到多点与点到多点非广播会）；
-   **手动指定邻居**：是否必须用 `neighbor` 命令手工指定（NBMA 与点到多点非广播需要）。

> **易错点**
>
> 为什么第二阶段不选点到多点？因为 P2MP 会为每个邻居生成 /32 路由，并且**不会选举 DR**，路由下一跳会被改成 Hub（因为 OSPF 在 P2MP 下把路由的下一跳设为通告者），Spoke 直连就失效了。所以第二阶段必须选 broadcast。

### 8.6 手绘拓扑 ①②③ 的含义 （课堂笔记 P14）

笔记 P14 的 DMVPN 拓扑上画了三条青色箭头：

**表 8-5　P14 拓扑手绘箭头解读**

| 箭头 | 路径 | 含义 |
| --- | --- | --- |
| ① | Branch 1 → R1 | 第一阶段：R2 的流量必须先交给 Hub |
| ② | R1 → Branch 2 | 第一阶段：Hub 再转发给 R3 |
| ③ | R2 → R3（横向） | 第二/第三阶段：Spoke 之间**直接转发**，不再经过 Hub |

笔记还在拓扑下方写了一句"同步LSDB，通过SPF计算路由"——这是 OSPF 在广播网络类型下由 DR 统一同步 LSA 的过程，也是第二阶段 Spoke 之间能互相学到路由的前提。

### 8.7 验证命令与期望输出

**第二阶段验证：下一跳是否指向对端 Spoke**

```
! ① EIGRP 场景：R2 学到的 R3 路由，下一跳应是 10.1.123.3 而不是 10.1.123.1
R2# show ip route 10.1.3.0
Routing entry for 10.1.3.0/24
  Known via "eigrp 90", distance 90, metric 30720
  Last update from 10.1.123.3 on Tunnel0, 00:00:52 ago
  Routing Descriptor Blocks:
  * 10.1.123.3, from 10.1.123.1, 00:00:52 ago, via Tunnel0

! ② OSPF 场景：同样检查下一跳
R2# show ip ospf rib 10.1.3.0
10.1.3.0/24, Intra, cost 20, area 0
    via 10.1.123.3, Tunnel0

! ③ 路径验证：应只有一跳
R2# traceroute 10.1.3.3
  1 10.1.123.3 12 msec 8 msec 8 msec

! ④ 确认 Spoke 之间建立了 NHRP 映射（第二阶段靠静态 map + 动态注册）
R2# show ip nhrp
10.1.123.1/32 via 10.1.123.1
  Tunnel0 created 00:05:12, never expire
  Type: static, Flags: used
  NBMA address: 202.100.1.1
10.1.123.3/32 via 10.1.123.3
  Tunnel0 created 00:00:20, expire 01:59:40
  Type: dynamic, Flags: registered
  NBMA address: 172.9.1.3
```

> **关键点**
>
> 判断第二阶段是否成功的唯一标准：**R2 去往 R3 网段的路由，下一跳是 10.1.123.3（对端 Spoke）而不是 10.1.123.1（Hub）**。只要下一跳还是 Hub，说明 `no next-hop-self` 或 OSPF 网络类型没生效，流量仍会绕 Hub。

> **实验提示**
>
> 排错顺序：① `show ip route` 看下一跳；② `show ip eigrp neighbors` / `show ip ospf neighbor` 确认邻居；③ `show ip nhrp` 确认映射；④ `traceroute` 确认实际路径。EIGRP 场景若下一跳是 Hub，检查 Hub 上 `no next-hop-self` 是否配在 `af-interface Tunnel0` 里。

本章小结

1.  第二阶段 = Spoke 也改 mGRE + 删 destination + 加静态 map 与组播映射。
2.  核心目标是让 Spoke 路由的下一跳指向对端 Spoke。
3.  EIGRP 需要同时关闭水平分割与 next-hop-self（两种语法不要混用）。
4.  OSPF 第二阶段选 broadcast 网络类型，Spoke 一律 priority 0 让出 DR。
5.  广播网络类型 Hello/Dead 10/40、选 DR/BDR、不生成 /32 路由、不需手工指定邻居。
6.  验证标准：路由下一跳是对端 Spoke 隧道地址，traceroute 只有一跳。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：Spoke 改成 mGRE 后，为什么要加 `ip nhrp map` 与 `ip nhrp map multicast`？

因为 mGRE 不配 `tunnel destination`，Spoke 失去了"去往 Hub 的封装目标"。`ip nhrp map 10.1.123.1 202.100.1.1` 补上单播映射（隧道地址→公网地址），`ip nhrp map multicast 202.100.1.1` 补上组播映射（组播发给谁）。

**为什么：** 笔记 P13 批注："//R1（NHS）的NHRP单播映射"与"//组播映射（组播发给谁）"。

#### 问：什么是水平分割？在 DMVPN 里不关会怎样？

水平分割指"同一个接口收到的路由，不会从同一个接口发出"。DMVPN 里 Hub 的 Tunnel0 既是收路由接口也是发路由接口，不关的话 Hub 从 R3 学到的路由不会再从 Tunnel0 发给 R2，Spoke 之间互相学不到路由。

**为什么：** 笔记 P13 原文定义与"Hub关闭水平分割"配置。

#### 问：什么是第三方下一跳？EIGRP 默认是开还是关？

第三方下一跳指"从同网段邻居收到的路由，如果发送给其他同网段邻居，下一跳不变"。EIGRP **默认关闭**第三方下一跳（即默认 next-hop-self，会把下一跳改成自己），所以要用 `no next-hop-self` 开启它。

**为什么：** 笔记 P13 原文定义 + "EIGRP：默认关闭"（指第三方下一跳默认关闭），这是本笔记校正后的表述。

#### 问：命名进程与数字进程下关闭水平分割的命令分别是什么？

命名进程：`router eigrp CCIE` → `address-family ipv4 unicast autonomous-system 90` → `af-interface Tunnel0` → `no split-horizon`。数字进程：`interface Tunnel0` → `no ip split-horizon eigrp 90`。

**为什么：** 笔记 P13 两种格式并列给出，批注分别写"（命名进程格式）"与"（数字进程格式）"。

#### 问：第二阶段 OSPF 为什么选 broadcast 网络类型，Spoke 还要 priority 0？

广播网络类型要选 DR，Spoke 放弃 DR 才能确保 Hub 成为 DR（Spoke 之间没有直接隧道，Spoke 当 DR 会导致邻接建不起来）。同时 broadcast 下路由下一跳天然指向对端 Spoke，正是第二阶段想要的。

**为什么：** 笔记 P14 两步配置与批注"//优先级为0，放弃DR选举"；P15 表格高亮"广播（MA）"行。

#### 问：点到多点网络类型会生成什么特殊路由？第二阶段为什么不用它？

点到多点会为邻居生成 **/32 主机路由**。第二阶段不用它，因为 P2MP 不选举 DR，路由下一跳会被设为通告者（Hub），Spoke 直连失效；第三阶段才用 P2MP。

**为什么：** 笔记 P15/P16 表格中"点到多点"行的 /32 路由列是 Yes；第三阶段（P17）明确写"选择网络类型点到多点"。

#### 问：怎么验证第二阶段已经生效？

看路由下一跳：`show ip route 10.1.3.0` 的下一跳应是 **10.1.123.3（对端 Spoke）**而不是 10.1.123.1（Hub）；再用 `traceroute 10.1.3.3` 确认只有一跳。

**为什么：** 笔记 P13 的目标是"让Spoke站点的路由由下一跳指向对端Spoke（不要指向Hub）"；验证方法是本笔记补充的。

## 09 第三阶段：NHRP 重定向与捷径切换

> **本章目标**
>
> 掌握第三阶段的两条新增命令、EIGRP 关闭水平分割与路由汇总的取舍、OSPF 改点到多点网络类型，并理解为什么第三阶段能同时拥有"Spoke 直连"和"Hub 汇总"。

### 9.1 第三阶段的两条新增命令 （课堂笔记 P17）

**表 9-1　第三阶段相对第二阶段的新增命令**

| 位置 | 命令 | 笔记批注 | 作用 |
| --- | --- | --- | --- |
| Hub（R1） | `ip nhrp redirect` | "//开启NHRP重定向" | 发现同一 mGRE 接口进出的流量时，向发起方发重定向 |
| Spoke（R2/R3） | `ip nhrp shortcut` | "//开启捷径切换" | 收到重定向后，解析目的地址的 NBMA 并建立直连 |

> **关键点**
>
> 这两条命令**必须成对出现**：只有 Hub 开重定向、Spoke 开捷径切换，直连才能建立。漏配任何一条，结果就是"路由下一跳指向 Hub，流量永远绕行"——而且不会报错，只是性能差。

### 9.2 第三阶段完整配置 （课堂笔记 P16、P17）

**R1 Hub：第三阶段配置（课堂笔记 P16、P17）**

```
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key CCIE!nfr4 address 0.0.0.0

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

crypto ipsec profile IPSEC-P
 set transform-set TS

interface Tunnel0
 tunnel mode gre multipoint        ! //Tunnel类型为mGRE
 tunnel source 202.100.1.1
 tunnel protection ipsec profile IPSEC-P
 ip nhrp network-id 123              ! //NHRP的Network ID（两端得一致）
 ip nhrp map multicast dynamic       ! //配置动态组播映射
 ip nhrp redirect                   ! //开启NHRP重定向  ← 第三阶段新增
 ip address 10.1.123.1 255.255.255.0
```

**R2 Spoke：第三阶段配置（课堂笔记 P17）**

```
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key CCIE!nfr4 address 0.0.0.0

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

crypto ipsec profile IPSEC-P
 set transform-set TS

interface Tunnel0
 tunnel mode gre multipoint
 tunnel source GigabitEthernet0/0     ! //兼容动态公网地址
 tunnel protection ipsec profile IPSEC-P
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1               ! //配置10.1.123.1为NHS
 ip nhrp map 10.1.123.1 202.100.1.1     ! //R1（NHS）的NHRP单播映射
 ip nhrp map multicast 202.100.1.1      ! //组播映射（组播发给谁）
 ip nhrp shortcut                   ! //开启捷径切换  ← 第三阶段新增
 ip address 10.1.123.2 255.255.255.0
```

R3 与 R2 同构，只有 `ip address 10.1.123.3 255.255.255.0` 不同。

### 9.3 第三阶段的路由调整：关闭水平分割 或 汇总 （课堂笔记 P17）

> **课堂笔记原文**
>
> "调整路由：让Spoke站点的路由由下一跳指向对端Spoke（不要指向Hub）"；EIGRP 部分写"Hub: 关闭水平分割 or 汇总路由"。

注意笔记在第三阶段把第二阶段的两个动作改成了**二选一**：

**表 9-2　第三阶段 EIGRP 的两种做法**

| 做法 | 配置 | 效果 | 代价 |
| --- | --- | --- | --- |
| 关闭水平分割 | `no split-horizon`（命名）或 `no ip split-horizon eigrp 90`（数字） | Spoke 学到明细路由，下一跳可指向对端 Spoke | 路由表膨胀，Hub 不能汇总 |
| 路由汇总 | `summary-address X.X.X.X/X`（命名）或 `ip summary-address eigrp 90 X.X.X.X/X`（数字） | Spoke 只学汇总路由，**路由表极小** | 依赖 NHRP 捷径切换实现直连；汇总会抑制明细路由 |

**EIGRP 路由汇总的两种语法（课堂笔记 P17）**

```
! ===== 命名进程格式 =====
router eigrp CCIE
 address-family ipv4 unicast autonomous-system 90
  af-interface Tunnel0
   summary-address 10.1.0.0 255.255.0.0   ! //路由汇总（命名进程格式）
   exit-af-interface

! ===== 数字进程格式 =====
interface Tunnel0
 ip summary-address eigrp 90 10.1.0.0 255.255.0.0  ! //路由汇总（数字进程格式）
```

> **易错点**
>
> 在 Hub 上做汇总后，Spoke 只知道"10.1.0.0/16 下一跳是 Hub"。此时 Spoke 访问对端 Spoke 的流量**仍然先发给 Hub**，靠 Hub 的 NHRP 重定向触发捷径切换，之后才走直连。所以**第一包一定绕 Hub**，这是第三阶段的正常现象，不是故障。

### 9.4 OSPF：改点到多点 （课堂笔记 P16、P17）

**第三阶段 OSPF 配置（课堂笔记 P17）**

```
! Hub 与 Spoke 都要改
interface Tunnel0
 ip ospf network point-to-multipoint   ! //修改网络类型为P2MP（Hub、Spoke）
```

笔记 P16 把同一张表放了两遍，分别标注第二阶段与第三阶段的高亮行，这是本讲最重要的一张对比：

**表 9-3　第二阶段与第三阶段的 OSPF 网络类型选择**

| OSPF 网络类型 | Hello/Dead | DR/BDR | /32 路由 | 手动指定邻居 | 第二阶段 | 第三阶段 |
| --- | --- | --- | --- | --- | --- | --- |
| **广播（MA）** | 10/40 | Yes | NO | NO | **选中** | — |
| NBMA | 30/120 | Yes | NO | Yes | — | — |
| 点到点 | 10/40 | NO | NO | NO | — | — |
| **点到多点** | 30/120 | NO | Yes | NO | — | **选中** |
| 点到多点非广播 | 30/120 | NO | Yes | Yes | — | — |
| Loopback | — | — | — | — | — | — |

> **关键点**
>
> 为什么第三阶段改用 P2MP？① P2MP **不选举 DR**，省掉 DR/BDR 选举与邻接问题；② P2MP 会为每个邻居生成 **/32 主机路由**，这些 /32 路由让 Spoke 能准确知道"对端 Spoke 的隧道地址怎么走"；③ 第三阶段直连靠 NHRP 数据面，路由下一跳指向 Hub 也没关系，所以不再需要 broadcast 的"天然下一跳"特性。

> **易错点**
>
> P2MP 的 Hello/Dead 是 **30/120**，比 broadcast 的 10/40 慢。收敛变慢是选择 P2MP 的代价，必要时可用 `ip ospf hello-interval` / `ip ospf dead-interval` 手动调快（两端必须一致）。

### 9.5 为什么第三阶段能同时汇总与直连 （课堂笔记 P11、P17）

把三件事放在一起对比，就能看清本质：

**表 9-4　三阶段"汇总 vs 直连"的取舍**

| 阶段 | 直连机制 | 路由下一跳 | 能否汇总 | 为什么 |
| --- | --- | --- | --- | --- |
| 第一阶段 | 无（必须过 Hub） | Hub | 能 | 所有流量本来就过 Hub，汇总不产生次优路径 |
| 第二阶段 | **路由面**：下一跳指向对端 Spoke | 对端 Spoke | **不能** | 汇总路由下一跳是 Hub，会覆盖明细路由，直连失效 |
| 第三阶段 | **数据面**：NHRP 重定向 + 捷径切换 | Hub（可汇总） | **能** | NHRP 在转发时截胡，把流量直接送到对端 Spoke |

用一句话总结：**第二阶段靠路由"说服"流量走直连，所以路由必须明细；第三阶段靠 NHRP"截胡"流量，所以路由可以汇总**。这就是第三阶段在生产环境更受欢迎的根本原因。

### 9.6 层次化 DMVPN 与组播 （课堂笔记 P11、P15）

笔记把"针对组播流量可以实现DMVPN的层次化部署"列为第三阶段的绿色优点。层次化的做法是：**让分支的 Spoke 兼任下一级 Hub**，下挂更小的分支。笔记 P15 的手绘图里，R11、R12 挂在 Branch 1 下，R13、R14 挂在 Branch 2 下，红色粗线 R11↔R14 表示跨层流量。

**表 9-5　层次化 DMVPN 解决的问题**

| 问题 | 单层 DMVPN | 层次化 DMVPN |
| --- | --- | --- |
| 组播放大 | 总部要复制 N 份（N = 全网 Spoke 数） | 总部只复制到分支数，二级 Hub 再复制给下级 |
| NHRP 映射表规模 | 总部保存全网映射 | 分级保存，每级只管自己的下级 |
| 跨层流量 | 无此概念 | 需要设计层级间的 NHRP 与路由策略 |

> **实验提示**
>
> 层次化 DMVPN 是本讲只提了一句的进阶方向（笔记 P15 手绘、P11 绿色批注），没有给出配置。真正落地时要注意：每一级 Hub 都要配 `ip nhrp redirect`，下级 Spoke 要把自己的 NHS 指向二级 Hub；跨层流量（红色粗线）需要额外的 NHRP 解析策略。

### 9.7 验证命令与期望输出

**第三阶段验证：重定向与捷径切换是否生效**

```
! ① 触发前：R2 只有 Hub 的映射
R2# show ip nhrp
10.1.123.1/32 via 10.1.123.1
  Tunnel0 created 00:03:20, never expire
  Type: static, Flags: used
  NBMA address: 202.100.1.1

! ② 触发流量（R2 访问 R3 的内网）
R2# ping 10.1.3.3 source 10.1.2.2
!!!!!

! ③ 触发后：出现对 R3 的动态映射，Flags 里带 shortcut 痕迹
R2# show ip nhrp
10.1.123.1/32 via 10.1.123.1
  Type: static, Flags: used
  NBMA address: 202.100.1.1
10.1.123.3/32 via 10.1.123.3
  Tunnel0 created 00:00:05, expire 01:59:55
  Type: dynamic, Flags: registered nhop
  NBMA address: 172.9.1.3

! ④ 路径已变成一跳
R2# traceroute 10.1.3.3
  1 10.1.123.3 8 msec 8 msec 4 msec

! ⑤ DMVPN 总览（本笔记补充）
R2# show dmvpn detail
Type:Hub, NBMA Address:202.100.1.1
  Tunnel0, NHRP Peers: 1
  # Ent  Peer NBMA Addr  Peer Tunnel Add  State  Up/Down  Attrb
  1     202.100.1.1     10.1.123.1        UP     00:03:25  S
Type:Spoke, NBMA Address:172.9.1.3
  # Ent  Peer NBMA Addr  Peer Tunnel Add  State  Up/Down  Attrb
  1     172.9.1.3       10.1.123.3        UP     00:00:05  D
```

> **关键点**
>
> 验证第三阶段的三个证据：① `show ip nhrp` 里出现对端 Spoke 的**动态映射**（Flags 里常带 `nhop`）；② `traceroute` 从两跳变成**一跳**；③ `show dmvpn detail` 里出现 `Attrb = D`（Dynamic）的对端 Spoke 条目。

本章小结

1.  第三阶段新增两条命令：Hub `ip nhrp redirect`、Spoke `ip nhrp shortcut`，必须成对配置。
2.  EIGRP 第三阶段可"关闭水平分割"或"路由汇总"二选一，后者更省路由表。
3.  路由汇总的两种语法：命名进程在 `af-interface` 里用 `summary-address`，数字进程在接口里用 `ip summary-address eigrp AS`。
4.  OSPF 第三阶段改点到多点：不选 DR、生成 /32 路由、Hello/Dead 30/120。
5.  第三阶段能同时汇总与直连，因为直连靠 NHRP 数据面截胡而不是路由下一跳。
6.  层次化 DMVPN 通过让 Spoke 兼任二级 Hub，缓解组播放大与映射表规模问题。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：第三阶段相对第二阶段多了哪两条命令？配在哪一端？

Hub 上 `ip nhrp redirect`（开启 NHRP 重定向），Spoke 上 `ip nhrp shortcut`（开启捷径切换）。两者必须成对配置，漏配任何一条都不会报错，只是流量永远绕 Hub。

**为什么：** 笔记 P17 批注：R1 的 `ip nhrp redirect //开启NHRP重定向`，R2/R3 的 `ip nhrp shortcut //开启捷径切换`。

#### 问：第三阶段 EIGRP 的"关闭水平分割 or 汇总路由"是什么意思？

二选一：要么在 Hub 上 `no split-horizon` 让 Spoke 学明细路由（下一跳指向对端 Spoke），要么在 Hub 上做 `summary-address` 汇总（Spoke 只学汇总路由，直连靠 NHRP 捷径切换）。后者路由表更小，是生产推荐。

**为什么：** 笔记 P17 原文"Hub: 关闭水平分割 or 汇总路由"，并分别给出两种语法的配置。

#### 问：第三阶段 OSPF 用什么网络类型？它有什么特点？

用**点到多点（point-to-multipoint）**：Hello/Dead 30/120、**不选举 DR/BDR**、会为邻居生成 **/32 主机路由**、不需要手工指定邻居。命令是 `ip ospf network point-to-multipoint`，Hub 与 Spoke 都要配。

**为什么：** 笔记 P16 的第三阶段表格高亮"点到多点"行；P17 配置批注"//修改网络类型为P2MP（Hub、Spoke）"。

#### 问：为什么第三阶段可以在 Hub 上做路由汇总，第二阶段不行？

第二阶段直连靠路由下一跳指向对端 Spoke，汇总路由（下一跳 Hub）会覆盖明细路由，直连失效。第三阶段直连靠 NHRP 数据面截胡，路由下一跳是 Hub 也没关系，NHRP 会在转发时把流量直接送到对端。

**为什么：** 笔记 P11 红色批注"无法在Hub上做路由汇总（汇总路由的下一跳指向Hub）"与绿色批注"可以在Hub上做路由汇总（汇总路由的下一跳指向Hub）"。

#### 问：在 Hub 上做了汇总后，Spoke 访问对端 Spoke 的第一包会怎么走？

第一包**仍然绕 Hub**（因为 Spoke 只有汇总路由，下一跳是 Hub）。Hub 发现流量从同一个 mGRE 接口进出后发出 NHRP 重定向，Spoke 触发捷径切换并解析对端 NBMA 地址，之后的流量才走直连。所以第一包绕行是正常现象。

**为什么：** 这是本笔记补充的推理，依据笔记 P11 的 NHRP 重定向与捷径切换定义。

#### 问：怎么验证第三阶段的捷径切换已经生效？

① `show ip nhrp` 出现对端 Spoke 的**动态映射**；② `traceroute` 从两跳变成**一跳**；③ `show dmvpn detail` 里出现属性为 Dynamic 的对端 Spoke 条目。

**为什么：** 这是本笔记补充的验证方法；命令本身是 NHRP/DMVPN 的标准验证命令，具体字段以设备实际输出为准。

#### 问：层次化 DMVPN 解决什么问题？笔记里怎么画的？

解决**组播流量放大**与 NHRP 映射表规模问题：让 Spoke 兼任二级 Hub，把组播复制从总部下放到分支。笔记 P15 手绘图中 R11/R12 挂在 Branch 1 下、R13/R14 挂在 Branch 2 下，红色粗线 R11↔R14 表示跨层流量，红框写着"DMVPN的层次化部署"。

**为什么：** 笔记 P11 绿色批注"针对组播流量可以实现DMVPN的层次化部署"；P15 手绘图。

## 10 运行维护：验证、排错、throttle 与组播放大

> **本章目标**
>
> 把前九章的配置串成一套可执行的排错流程，掌握 SPF/LSA throttle 的三个参数与调优思路，理解组播放大的量化影响，并补上笔记里只提了一句的"正则表达式元字符"。

### 10.1 排错总框架：邻居 / 接口 / 进程 （课堂笔记 P2、P14）

> **课堂笔记原文**
>
> P2 右侧手写"邻居 / 接口 / 进程"；P14 写"EIGRP排错：邻居 / 接口 / 进程""OSPF排错：邻居 / 接口 / 进程"。

这套框架在 DMVPN 场景下要展开成五个层次，从下往上查：

**表 10-1　DMVPN 分层排错表**

| 层次 | 要确认的事 | 命令 | 异常时看什么 |
| --- | --- | --- | --- |
| ① 公网可达 | Spoke 能 ping 通 Hub 的公网地址 | `ping 202.100.1.1`、`show ip route 202.100.1.0` | 公网路由、ACL、MTU |
| ② 加密 | IKE 与 IPSec SA 建立 | `show crypto isakmp sa`、`show crypto ipsec sa`、`show crypto session` | 密钥、policy、transform-set 是否两端一致 |
| ③ NHRP | Spoke 注册成功、映射存在 | `show ip nhrp`、`show ip nhrp nhs` | network-id、NHS 地址、协议号 54 是否被过滤 |
| ④ IGP 邻居 | EIGRP/OSPF 邻居建立 | `show ip eigrp neighbors`、`show ip ospf neighbor` | 组播映射、网络类型、水平分割、DR 选举 |
| ⑤ 路由与数据面 | 路由下一跳正确、流量真的走直连 | `show ip route`、`traceroute`、`show dmvpn detail` | next-hop-self、汇总、捷径切换是否生效 |

> **关键点**
>
> 排错铁律：**永远从最底层查起**。90% 的"DMVPN 不通"其实是公网不通或 NHRP 没注册，而不是路由协议问题。先确认 `show ip nhrp` 有映射，再谈 IGP。

### 10.2 常用验证命令速查

**DMVPN 运维最常用的五条命令**

```
! ① 一眼看全局：谁在线、是 Hub 还是 Spoke、属性静态还是动态
R1# show dmvpn

! ② NHRP 映射与注册状态
R1# show ip nhrp
R2# show ip nhrp nhs

! ③ 加密状态
R1# show crypto isakmp sa
R1# show crypto ipsec sa

! ④ IGP 邻居与路由
R2# show ip eigrp neighbors
R2# show ip ospf neighbor
R2# show ip route 10.1.3.0

! ⑤ 实际路径
R2# traceroute 10.1.3.3
```

> **易错点**
>
> IPSec SA 与 NHRP 映射都**有老化时间**：长时间没有流量，SA 可能消失、动态映射会 expire。排错前先 `ping` 触发一次流量，否则你会看到"明明配置对却不工作"的假象。

### 10.3 SPF 与 LSA throttle （课堂笔记 P14）

笔记 P14 在拓扑下方写了"同步LSDB，通过SPF计算路由"，然后给出两条调优命令，这是本讲少见的"性能调优"内容：

**SPF 与 LSA throttle 配置（课堂笔记 P14）**

```
Router(config-router)# timers throttle spf 5000 10000 20000
! //收到LSA后间隔5000毫秒开始运行SPF计算路由
! //同一条LSA，10000毫秒后允许再计算一次（防止链路翻动导致拓扑抖动）（最小值）
! //链路每翻动一次，计算间隔要相应延长，最长超过20000毫秒（最大值）

Router(config-router)# timers throttle lsa 0 5000 10000
! //本地拓扑发生变更后间隔0毫秒发送LSA（开始通告）
! //如果链路持续翻动，同一条LSA，5000毫秒后允许再次发送（最小值）
! //链路每翻动一次，这条LSA的发送间隔要相应延长，最长超过10000毫秒（最大值）
```

三个参数的含义（笔记批注已经写得很清楚，这里做结构化整理）：

**表 10-2　throttle 三个参数的含义**

| 参数 | SPF 命令 | LSA 命令 | 含义 |
| --- | --- | --- | --- |
| 第 1 个 | 5000 | 0 | **初始延迟**：事件发生后等多久才第一次动作。SPF 等 5 秒（等 LSA 收齐再算，避免反复计算）；LSA 立刻发（0 毫秒） |
| 第 2 个 | 10000 | 5000 | **最小间隔（holdtime）**：同一条 LSA 触发后，至少隔多久才允许再动作一次 |
| 第 3 个 | 20000 | 10000 | **最大间隔（maxwait）**：链路持续翻动时，间隔按指数退避增长，但不超过这个上限 |

为什么要 throttle？**防止链路翻动导致拓扑抖动**。设想一条链路每秒 up/down 一次：没有 throttle 时，OSPF 每秒做一次 SPF，全网 CPU 被吃光，路由表反复改写，流量大规模丢包。throttle 的做法是"第一次立刻响应，之后越抖越慢"，用收敛速度换稳定性。

> **实验提示**
>
> 笔记给的是调整后的值，**设备默认值请用 `show ip ospf` 查看**，以实际输出为准。调优原则：① 初始延迟别太大，否则故障后收敛慢；② 最大间隔别太大，否则最后一次翻动后要等很久才恢复；③ 调整时两端不必一致，但同一区域内的行为会互相影响。

> **易错点**
>
> `timers throttle lsa` 后面还可以加 `all` 或具体 LSA 类型（如 `timers throttle lsa all 0 5000 10000`）。只写 `timers throttle lsa` 时，IOS 会提示需要跟类型参数；笔记里的写法是省略形式，实际配置时以设备提示为准。

### 10.4 组播流量放大：量化理解 （课堂笔记 P10、P11、P15）

笔记两次写"组播流量放大严重（GRE外层IP是单播，通过复制的方式转发组播包）"。把这句话量化：

**表 10-3　组播放大倍数估算**

| 场景 | Hub 入方向 | Hub 出方向 | 放大倍数 |
| --- | --- | --- | --- |
| 10 个 Spoke，单组播流 | 1 份 | 10 份 | 10 倍 |
| 100 个 Spoke，单组播流 | 1 份 | 100 份 | 100 倍 |
| 层次化（10 个分支，每分支 10 个下级） | 1 份 | 总部 10 份，每个分支再 10 份 | 总部只有 10 倍 |

缓解手段（按代价从低到高）：

1.  **减少组播源与流量**：只对必要的组播组做转发，用 PIM 剪枝；
2.  **层次化 DMVPN**：让 Spoke 兼任二级 Hub，把复制下放（笔记 P15 手绘）；
3.  **第三阶段的 NHRP 捷径切换**：组播流量可以走 Spoke 之间的直连隧道，不必全经 Hub。

### 10.5 典型故障案例

**表 10-4　DMVPN 典型故障与处理**

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| Spoke 隧道 up 但 `show ip nhrp` 空 | network-id 不一致 / 公网不通 / 协议 54 被过滤 | 统一 network-id、`ping` 公网、放行 protocol 54 |
| NHRP 注册成功但 IGP 邻居建不起来 | 缺组播映射 / OSPF 网络类型不对 | Hub 配 `ip nhrp map multicast dynamic`，Spoke 配 `map multicast`；检查 `ip ospf network` |
| Spoke 互访不通（第一阶段） | Hub 未关闭水平分割，Spoke 之间学不到路由 | Hub 上 `no split-horizon` |
| 第二阶段配完仍然绕 Hub | next-hop-self 未关 / OSPF 用了 P2MP | Hub 上 `no next-hop-self`；OSPF 改 broadcast + Spoke priority 0 |
| 第三阶段第一包绕 Hub、之后才直连 | **正常现象**（汇总路由下一跳是 Hub） | 无需处理；确认 `show ip nhrp` 已出现对端动态映射 |
| 小包通、大包不通 | MTU/分片 | 调小 tunnel MTU、配 `ip tcp adjust-mss` |
| 隧道反复 up/down | 递归路由（把 tunnel source 宣告进了 IGP） | 把公网网段从 IGP 中移除，改用静态/BGP |

### 10.6 补全：正则表达式元字符 （课堂笔记 P17）

> **课堂笔记原文**
>
> P17 底部只写了"正则表达式：元字符"一行，没有展开。这是讲师留下的待补内容。

正则表达式在网络设备上主要用于**路由过滤**（BGP 的 AS-PATH、community 匹配，以及 route-map 的部分条件）。常用元字符：

**表 10-5　常用正则表达式元字符（补充）**

| 元字符 | 含义 | 典型用法 |
| --- | --- | --- |
| `.` | 匹配任意单个字符 | `_100_` 之外的基础匹配 |
| `*` | 匹配前面的字符 0 次或多次 | `.*` 表示匹配任意内容 |
| `+` | 匹配前面的字符 1 次或多次 | 较少用 |
| `^` | 匹配行首 | `^$` 匹配本地起源（空 AS-PATH） |
| `$` | 匹配行尾 | `_100$` 表示 AS-PATH 以 100 结尾 |
| `_` | 匹配边界（逗号、空格、开头、结尾） | `_100_` 表示 AS-PATH 中包含 100 |
| `[]` | 字符集合 | `[0-9]` 匹配一个数字 |
| `|` | 或 | `^100$|^200$` |
| `\` | 转义 | 匹配元字符本身时使用 |

**正则表达式在路由过滤中的典型用法（补充示例）**

```
! 匹配本地起源的路由（AS-PATH 为空）
ip as-path access-list 1 permit ^$

! 匹配 AS-PATH 中包含 65001 的路由
ip as-path access-list 2 permit _65001_

! 匹配从 AS 65001 起源的路由（路径以 65001 结尾）
ip as-path access-list 3 permit _65001$
```

> **实验提示**
>
> 正则表达式与本讲的 DMVPN 没有直接关系，它是路由过滤专题的引子（讲师在 P17 顺手提了一句）。如果你的目标是 CCIE，建议单独花时间练 AS-PATH 正则，因为它在 BGP 章节是高频考点。

本章小结

1.  排错五层：公网可达 → 加密 → NHRP → IGP 邻居 → 路由与数据面，永远从下往上查。
2.  核心验证命令：`show dmvpn`、`show ip nhrp`、`show crypto isakmp sa`、`show ip route`、`traceroute`。
3.  SA 与 NHRP 映射会老化，排错前先 ping 触发流量。
4.  throttle 三个参数：初始延迟、最小间隔、最大间隔，用收敛速度换稳定性。
5.  组播放大倍数等于 Spoke 数量，层次化 DMVPN 与第三阶段直连可缓解。
6.  笔记 P17 的"正则表达式元字符"属于路由过滤专题，本章补充了常用元字符表。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：DMVPN 排错应该按什么顺序？

从下往上：① 公网可达（ping Hub 公网地址）；② 加密（`show crypto isakmp sa`）；③ NHRP（`show ip nhrp`、`show ip nhrp nhs`）；④ IGP 邻居（`show ip eigrp neighbors` / `show ip ospf neighbor`）；⑤ 路由与数据面（`show ip route`、`traceroute`）。

**为什么：** 笔记 P2/P14 的"邻居 / 接口 / 进程"框架，加上 DMVPN 的层次化展开，是本笔记补充的完整流程。

#### 问：`timers throttle spf 5000 10000 20000` 三个参数分别是什么？

① 5000：收到 LSA 后间隔 5 秒才开始 SPF 计算（等 LSA 收齐）；② 10000：同一条 LSA 触发后至少隔 10 秒才允许再算一次（最小间隔）；③ 20000：链路持续翻动时间隔按指数增长，但最长不超过 20 秒（最大间隔）。

**为什么：** 笔记 P14 的三条批注原文。

#### 问：为什么要做 SPF/LSA throttle？

防止链路翻动导致**拓扑抖动**：链路反复 up/down 时，OSPF 会反复做 SPF 计算、改写路由表，CPU 被吃光且流量大规模丢包。throttle 用"第一次立刻响应、之后越抖越慢"的方式，用收敛速度换稳定性。

**为什么：** 笔记 P14 批注"防止链路翻动导致拓扑抖动"；原理展开是本笔记补充的。

#### 问：`timers throttle lsa` 的第一个参数为什么是 0？

因为本地拓扑发生变更后要**立刻通告**（0 毫秒延迟），让邻居尽快收到 LSA；第二个参数 5000 是"同一条 LSA 至少隔 5 秒才能再发一次"，第三个参数 10000 是持续翻动时的最大间隔。

**为什么：** 笔记 P14 批注"//本地拓扑发生变更后间隔0毫秒发送LSA（开始通告）"。

#### 问：组播流量放大的倍数怎么估算？有哪些缓解手段？

放大倍数等于 Spoke 数量：Hub 入方向 1 份，出方向 N 份。缓解手段：① 减少组播源与流量（只转发必要组播组）；② 层次化 DMVPN（让 Spoke 兼任二级 Hub，把复制下放）；③ 第三阶段 NHRP 捷径切换让组播走 Spoke 直连。

**为什么：** 笔记 P10/P11 红色批注"组播流量放大严重（GRE外层IP是单播，通过复制的方式转发组播包）"；P15 手绘层次化部署。

#### 问：为什么排错前要先 ping 一次？

因为 IPSec SA 与 NHRP 动态映射都**有老化时间**：长时间没有流量，SA 可能消失、动态映射会 expire。排错前先 ping 触发流量，否则会看到"配置都对却不工作"的假象。

**为什么：** 这是本笔记补充的运维经验；NHRP 映射的 `expire` 倒计时见 `show ip nhrp` 输出。

#### 问：正则表达式里 `^$` 与 `_65001_` 分别匹配什么？

`^$` 匹配**空字符串**，在 AS-PATH 里表示本地起源的路由；`_65001_` 匹配 AS-PATH 中**包含 65001** 的路由（下划线是边界符）。

**为什么：** 这是本笔记对笔记 P17"正则表达式：元字符"的补充。

## 11 网络虚拟化与 VRF

> **本章目标**
>
> 理解 VLAN 与 VRF 分别虚拟了哪一层、VRF 的"独立路由平面"到底独立了什么，能独立完成 VRF 的创建、接口关联与验证，并看懂笔记 P20 手绘的"业务流量与加密路径"示意图。

### 11.1 需求起点：分支站点需要被管控 （课堂笔记 P18）

笔记 P18 在 DMVPN 拓扑下方写了一句"分支站点需要受到管控"。这句话是 VRF 章节的起点：DMVPN 让分支能通了，但企业还要求**生产网与办公网隔离、不同租户互不可见、管理流量与业务流量分开**。这些都不是加密能解决的，而是**路由平面隔离**的问题。

### 11.2 网络虚拟化：二层与三层 （课堂笔记 P18）

**表 11-1　VLAN 与 VRF 的对比（课堂笔记 P18 原文）**

| 维度 | VLAN | VRF |
| --- | --- | --- |
| 笔记原文 | "二层：VLAN，在交换机上虚拟出多个二层网络""通过数据帧封装的VLAN-Tag来区分" | "三层：VRF，在路由器上虚拟出多个三层网络""通过新建独立的路由平面（各种表项，例如路由表）" |
| 虚拟的对象 | 二层广播域 | 三层路由平面（路由表、邻居表、转发表） |
| 区分依据 | 数据帧里的 VLAN-Tag | 每个 VRF 独立的一套表项 |
| 典型设备 | 交换机 | 路由器 |
| 隔离效果 | 同一交换机上不同 VLAN 二层不通 | 同一路由器上不同 VRF 三层不通 |

> **关键点**
>
> VRF 的本质是"**在一台路由器上虚拟出多台路由器**"。每台"虚拟路由器"有自己独立的路由表、ARP 表、CEF 表、路由协议进程，彼此互不可见。

### 11.3 三个路由表 （课堂笔记 P18）

笔记 P18 的手绘图里，R5 圆柱体内画了 VRF A（绿色）与 VRF B（蓝色）两个"虚拟路由器"，旁边写：

> **课堂笔记原文**
>
> "三个路由表：R5 Global 路由表 / VRF A 路由表 / VRF B 路由表"；"路由器的接口需要关联其中一个路由平面（要么属于Global，要么属于VRF）"；"默认情况下，接口属于Global"。

**图 11-1　一台路由器上的三个路由平面**

```mermaid
flowchart TB
  R5["R5 物理路由器"]
  subgraph P["三个独立路由平面"]
    G["Global 路由表<br/>默认归属"]
    A["VRF A 路由表"]
    B["VRF B 路由表"]
  end
  R5 --- G
  R5 --- A
  R5 --- B
  G -. "接口默认属于它" .- GE["Gi0/0 主接口"]
  A -. "ip vrf forwarding A" .- I1["Gi0/0.10 与 Gi0/0.20"]
  B -. "ip vrf forwarding B" .- I2["Gi0/0.30 与 Gi0/0.40"]
```

笔记 P19 的实验里，Vlan10 与 Vlan20 的子接口归属 VRF A（绿），Vlan30 与 Vlan40 的子接口归属 VRF B（蓝），主接口与未关联的接口仍在 Global。

### 11.4 VRF Lite 与完全体 VRF （课堂笔记 P18）

**表 11-2　VRF Lite 与完全体 VRF**

| 类型 | 笔记原文 | 说明 |
| --- | --- | --- |
| VRF Lite | "VRF Lite：单纯做路由平面隔离" | 只在本地隔离，**不携带标签**，不参与 MPLS VPN 的路由传递 |
| 完全体 VRF | "（完全体）VRF：MPLS-VPN会用到" | 配合 MPLS LDP/MP-BGP，通过 **VRF 标签**在运营商网络里传递路由，实现跨设备的多租户 |

本讲的 FVRF 与 IVRF 都属于 **VRF Lite**——它们只在本地做路由平面隔离，不涉及 MPLS。

### 11.5 管理 VRF （课堂笔记 P18）

> **课堂笔记原文**
>
> "带外管理口有用独立的VRF：管理VRF天生自带，无法编辑，无法删除"；"`vrf Management`"；"`vrf MGMT`"。

很多企业设备出厂就带一个**管理 VRF**（不同厂商/型号名字不同，常见 `Management` 或 `MGMT`），带外管理口（Console、独立管理以太网口）被放进这个 VRF。这样即使业务 VRF 配置错误或路由环路，**管理通道仍然可达**，这是运维的最后一道保险。

> **易错点**
>
> 管理 VRF **不能删除也不能编辑**（笔记原文）。不要试图用 `no vrf definition MGMT` 去删它，也不要把业务接口放进管理 VRF——那会让业务流量与带外管理混在一起。

### 11.6 VRF 实验拓扑 （课堂笔记 P19）

笔记 P19 的拓扑：R5 的 G0/0 以 **Trunk** 接到交换机 SW1，SW1 上划分四个 VLAN，各接一台路由器 R1～R4。R5 用四个子接口分别终结四个 VLAN，并按颜色把前两个放进 VRF A、后两个放进 VRF B。

**表 11-3　VRF 实验地址与归属（课堂笔记 P19）**

| VLAN | 颜色 | 对端设备 | 对端地址 | R5 子接口 | R5 地址 | 归属 VRF |
| --- | --- | --- | --- | --- | --- | --- |
| Vlan 10 | 红 | R1 | 192.168.10.1/24 | G0/0.10 | 192.168.10.254/24 | **VRF A** |
| Vlan 20 | 深蓝 | R2 | 192.168.20.1/24 | G0/0.20 | 192.168.20.254/24 | **VRF A** |
| Vlan 30 | 青 | R3 | 192.168.30.1/24 | G0/0.30 | 192.168.30.254/24 | **VRF B** |
| Vlan 40 | 橙 | R4 | 192.168.40.1/24 | G0/0.40 | 192.168.40.254/24 | **VRF B** |

> **关键点**
>
> 这个实验要验证三件事：① VRF A 内部 R1 与 R2 能通（同 VRF）；② VRF A 与 VRF B 之间不通（隔离）；③ 用 `ping vrf` 才能从指定 VRF 发包。拓扑里连线颜色与 VLAN 一一对应，看颜色就能判断归属。

### 11.7 R5 完整配置 （课堂笔记 P19）

**R5：创建 VRF 并关联子接口（课堂笔记 P19）**

```
! 创建 VRF（名字本地有效）
ip vrf A      ! //创建VRF A
ip vrf B      ! //创建VRF B

interface GigabitEthernet0/0
 no shutdown

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip vrf forwarding A     ! //接口关联VRF A（不再属于Global）
 ip address 192.168.10.254 255.255.255.0

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip vrf forwarding A     ! //接口关联VRF A（不再属于Global）
 ip address 192.168.20.254 255.255.255.0

interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip vrf forwarding B     ! //接口关联VRF B（不再属于Global）
 ip address 192.168.30.254 255.255.255.0

interface GigabitEthernet0/0.40
 encapsulation dot1Q 40
 ip vrf forwarding B     ! //接口关联VRF B（不再属于Global）
 ip address 192.168.40.254 255.255.255.0
```

> **易错点**
>
> `ip vrf forwarding` 会**清掉接口上原有的 IP 地址**。所以必须**先关联 VRF、再配 IP**（笔记里的顺序正是如此）。如果先配了 IP 再关联，IP 会被删除，接口就没有地址了。

**表 11-4　两种 VRF 语法**

| 语法 | 创建 | 关联接口 | 说明 |
| --- | --- | --- | --- |
| 旧语法（笔记使用） | `ip vrf A` | `ip vrf forwarding A` | IOS 早期版本，配置简洁 |
| 新语法（推荐） | `vrf definition A` + `address-family ipv4` | `vrf forwarding A` | 支持 IPv4/IPv6 双栈，命令结构化 |

> **实验提示**
>
> 本讲笔记全程使用旧语法 `ip vrf` / `ip vrf forwarding`，考试时按笔记写即可。但在实际设备（较新 IOS）上，两种语法都能用；用新语法时记得在 `vrf definition` 下 `address-family ipv4` 激活 IPv4，否则接口关联后仍不工作。

### 11.8 验证命令与期望输出 （课堂笔记 P19、P20）

**VRF 验证命令（课堂笔记 P19、P20）**

```
! ① 查看 Global 路由表（只有主接口与未关联的接口）
R5# sh ip route              ! //查看Global 路由表

! ② 查看指定 VRF 的路由表
R5# sh ip route vrf A        ! //查看VRF A的路由表
R5# sh ip route vrf B        ! //查看VRF B的路由表

! ③ 用 Global 发包（会失败，因为 192.168.10.1 在 VRF A 里）
R5# ping 192.168.10.1        ! //使用Global 发送ping包

! ④ 指定 VRF 发包（成功）
R5# ping vrf A 192.168.10.1  ! //使用VRF A发送ping包
R5# ping vrf B 192.168.10.1  ! //使用VRF B发送ping包

! ⑤ 查看 VRF 概况
R5# show vrf                 ! //查看VRF
```

期望输出要点：

-   `sh ip route`（Global）里**看不到** 192.168.10.0/24、192.168.20.0/24、192.168.30.0/24、192.168.40.0/24 这四个网段；
-   `sh ip route vrf A` 里只有 192.168.10.0/24 与 192.168.20.0/24；
-   `sh ip route vrf B` 里只有 192.168.30.0/24 与 192.168.40.0/24；
-   `ping 192.168.10.1`（Global）**失败**——路由表里没有该网段；
-   `ping vrf A 192.168.10.1` **成功**；`ping vrf B 192.168.10.1` 失败。

**VRF 概况与路由表样例（字段以设备实际输出为准）**

```
R5# show vrf
  Name             Default RD            Interfaces
  A                not set               Gi0/0.10
                                        Gi0/0.20
  B                not set               Gi0/0.30
                                        Gi0/0.40

R5# show ip route vrf A
Routing Table: A
C    192.168.10.0/24 is directly connected, GigabitEthernet0/0.10
L    192.168.10.254/32 is directly connected, GigabitEthernet0/0.10
C    192.168.20.0/24 is directly connected, GigabitEthernet0/0.20
L    192.168.20.254/32 is directly connected, GigabitEthernet0/0.20
```

> **关键点**
>
> 注意 `show ip route vrf A` 的第一行会显示 `Routing Table: A`——这是判断"你正在看哪个路由平面"的标志。排错时如果忘了加 `vrf`，你看到的是 Global 表，会误以为路由丢了。

### 11.9 手绘图解读：业务流量与加密路径 （课堂笔记 P20）

笔记 P20 上半页有两张手绘图，是理解 FVRF/IVRF 的钥匙：

**表 11-5　P20 两张手绘图的内容**

| 图 | 画了什么 | 要表达什么 |
| --- | --- | --- |
| 左图 | 云（Internet）右侧接一台路由器；云下方是分支路由器，连到交换机，交换机下挂 3 台 PC；**紫色线**标出"分支路由器 ↔ 云边路由器"的公网链路 | 分支站点的典型结构：内网 PC → 交换机 → 分支路由器 → 公网链路 → 运营商 |
| 右图 | 同一拓扑，**绿色箭头**画出 PC → 交换机 → 分支路由器 → 云的流量路径；分支路由器与云之间画了一个**红色方框**；两端有**青色短线**标记 | 绿色是业务流量；红色方框代表"加密点/安全设备"；青色短线是 IPSec 端点。业务流量要进 VRF，但加密隧道建立在公网链路上——**隧道口与公网口必然落在不同路由平面** |

这张图解释了为什么本讲要讲两种 VRF 方案：

-   **业务流量（绿色）**走内网路由平面；
-   **加密后的报文（红色方框之后）**必须按公网路由发出；
-   而 `tunnel source` 是公网口、`tunnel destination` 是公网地址——**一个接口必须同时服务两个平面**，这就需要一个"隧道接口与公网接口分属不同 VRF"的机制：

> **课堂笔记原文**
>
> "下面两个接口放在不同的路由表：Tunnel口、公网接口；方案一（FVRF）：公网接口属于VRF；方案二（IVRF）：Tunnel口属于VRF；共同点：Tunnel口需要和其他内部接口属于同一个路由平面"。

本章小结

1.  VLAN 虚拟二层广播域（靠 VLAN-Tag），VRF 虚拟三层路由平面（靠独立表项）。
2.  一台路由器上可以有 Global + 多个 VRF 路由表；接口必须归属其中一个，默认属于 Global。
3.  VRF Lite 只做本地隔离；完全体 VRF 配合 MPLS VPN 使用。
4.  管理 VRF（Management/MGMT）天生自带，不可编辑、不可删除。
5.  `ip vrf forwarding` 会清掉接口 IP，必须先关联再配地址。
6.  验证要带 `vrf`：`sh ip route vrf A`、`ping vrf A x.x.x.x`、`show vrf`。
7.  隧道口与公网口必然分属不同平面，这是 FVRF 与 IVRF 存在的理由。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：VLAN 与 VRF 分别虚拟了哪一层？区分依据是什么？

VLAN 虚拟**二层广播域**，靠数据帧里的 VLAN-Tag 区分；VRF 虚拟**三层路由平面**，靠每个 VRF 独立的一套路由表/邻居表/转发表区分。

**为什么：** 笔记 P18 原文："二层：VLAN，在交换机上虚拟出多个二层网络；通过数据帧封装的VLAN-Tag来区分""三层：VRF，在路由器上虚拟出多个三层网络；通过新建独立的路由平面（各种表项，例如路由表）"。

#### 问：接口默认属于哪个路由平面？关联 VRF 后会发生什么副作用？

默认属于 **Global**。执行 `ip vrf forwarding A` 后接口不再属于 Global，并且**接口上原有的 IP 地址会被清掉**，必须重新配置。

**为什么：** 笔记 P18 原文"默认情况下，接口属于Global"；P19 批注"//接口关联VRF A（不再属于Global）"，且配置顺序是先 `ip vrf forwarding` 再 `ip address`。

#### 问：为什么在 R5 上 `ping 192.168.10.1` 会失败，必须写 `ping vrf A`？

因为 192.168.10.0/24 在 **VRF A 的路由表**里，Global 路由表里没有这个网段，默认 ping 走 Global 查表，找不到路由所以失败。写 `ping vrf A` 才指定从 VRF A 的路由平面发包。

**为什么：** 笔记 P19/P20 的四条命令批注："//使用Global 发送ping包""//使用VRF A发送ping包""//使用VRF B发送ping包"。

#### 问：管理 VRF 有什么特点？为什么不能删？

管理 VRF（`vrf Management` / `vrf MGMT`）**天生自带、无法编辑、无法删除**，带外管理口被放进这个 VRF，保证业务配置出错时管理通道仍然可达。

**为什么：** 笔记 P18 原文："带外管理口有用独立的VRF：管理VRF天生自带，无法编辑，无法删除"。

#### 问：VRF Lite 与完全体 VRF 的区别是什么？

VRF Lite **只做本地路由平面隔离**，不携带标签；完全体 VRF 配合 **MPLS VPN** 使用，通过标签在运营商网络里传递路由，实现跨设备多租户。本讲的 FVRF/IVRF 都属于 VRF Lite。

**为什么：** 笔记 P18 原文："VRF Lite：单纯做路由平面隔离""（完全体）VRF：MPLS-VPN会用到"。

#### 问：笔记 P20 的手绘图里，绿色箭头、红色方框、青色短线分别代表什么？

绿色箭头是**业务流量**路径（PC → 交换机 → 分支路由器 → 云）；红色方框代表**加密点/安全设备**；青色短线是 **IPSec 端点**。它要表达的是：业务流量在内网平面，加密隧道建在公网链路上，隧道口与公网口必然分属不同路由平面。

**为什么：** 笔记 P20 两张手绘图 + 底部文字"下面两个接口放在不同的路由表：Tunnel口、公网接口"。

#### 问：FVRF 与 IVRF 两种方案分别把哪个接口放进 VRF？共同点是什么？

FVRF 把**公网接口**放进 VRF；IVRF 把**Tunnel 接口**放进 VRF。共同点是**Tunnel 口需要和其他内部接口属于同一个路由平面**（否则内网路由到不了隧道）。

**为什么：** 笔记 P17/P20 原文："方案一（FVRF）：公网接口属于VRF""方案二（IVRF）：Tunnel口属于VRF""共同点：Tunnel口需要和其他内部接口属于同一个路由平面"。

## 12 FVRF：公网接口进 VRF

> **本章目标**
>
> 掌握 FVRF（Front Door VRF）的配置与原理，理解 `tunnel vrf` 与 `crypto keyring ... vrf` 这两条关键命令，并回答笔记里讲师留下却没解答的"NAT 与 PBR 执行顺序"问题。

### 12.1 FVRF 是什么 （课堂笔记 P20、P21）

> **课堂笔记原文**
>
> "方案一（FVRF）：公网接口属于VRF"；"共同点：Tunnel口需要和其他内部接口属于同一个路由平面"。

**FVRF（Front Door VRF，前门 VRF）**的思路是：**把"去往 Internet 的大门"单独放进一个 VRF**，而内网业务与 Tunnel 口仍然留在 Global（或另一个业务 VRF）。

**图 12-1　FVRF 的路由平面划分**

```mermaid
flowchart TB
  subgraph F["FVRF 路由平面"]
    PUB["公网接口 Gi0/0<br/>202.100.1.1 或 DHCP"]
    ROUTE["VRF 静态路由<br/>0.0.0.0/0 到 202.100.1.10"]
    PUB --- ROUTE
  end
  subgraph G["Global 路由平面"]
    TUN["Tunnel0<br/>10.1.123.1/24"]
    INSIDE["内网接口与 Loopback"]
    TUN --- INSIDE
  end
  TUN -. "tunnel vrf FVRF<br/>封装后查 FVRF 路由表" .- PUB
```

笔记 P20 的 DMVPN 拓扑上，粉色圆圈圈出 R1/R2/R3 的 Ge0/0 公网口——它们就是要放进 FVRF 的接口。

**表 12-1　FVRF 的分工**

| 对象 | 属于哪个平面 | 负责什么 |
| --- | --- | --- |
| 公网接口（Gi0/0） | **FVRF** | 承载外层 IP 头，负责"封装后的报文怎么发出去" |
| FVRF 的静态路由 | FVRF | 告诉外层报文下一跳是谁（默认路由指向运营商） |
| Tunnel 口 | Global（或业务 VRF） | 承载内层业务，跑 IGP 与 QoS |
| 内网接口 | Global（或业务 VRF） | 与 Tunnel 口**必须同平面** |

> **关键点**
>
> 为什么"内网接口必须与 Tunnel 口同平面"？因为内网流量要先查路由表被送进 Tunnel 口，如果两者不在同一平面，路由表里根本没有那条"去往对端内网、下一跳 Tunnel0"的路由，流量永远进不了隧道。

### 12.2 R1 Hub 的 FVRF 配置 （课堂笔记 P21）

**R1 Hub：FVRF 完整配置（课堂笔记 P21）**

```
! ① 创建 VRF（名字本地有效，两端不必相同）
ip vrf FVRF                       ! //VRF名字本地有效

! ② 公网接口放进 FVRF
interface GigabitEthernet0/0
 ip vrf forwarding FVRF          ! //关联VRF
 ip address 202.100.1.1 255.255.255.0
 no shutdown

! ③ 为 VRF 单独添加默认路由
ip route vrf FVRF 0.0.0.0 0.0.0.0 202.100.1.10   ! //为VRF添加静态路由

! ④ 隧道口留在 Global，用 tunnel vrf 指向 FVRF
interface Tunnel0
 tunnel source 202.100.1.1
 tunnel mode gre multipoint
 tunnel vrf FVRF                 ! //封装好的包，查VRF路由表发出
 ip address 10.1.123.1 255.255.255.0
 ip nhrp network-id 123
 ip nhrp map multicast dynamic
 ip nhrp redirect
```

> **关键点**
>
> `tunnel vrf FVRF` 是 FVRF 方案的核心。笔记批注："**//封装好的包，查VRF路由表发出**"。它的语义是：**内层报文按 Global 路由表被送进隧道 → GRE 封装 → 封装后的外层报文改用 FVRF 路由表查路由发出**。这就是"前门"的含义——隧道入口在 Global，出口在前门 VRF。

### 12.3 R2 / R3 Spoke 的 FVRF 配置 （课堂笔记 P21）

**R2 Spoke：FVRF 完整配置（课堂笔记 P21）**

```
ip vrf FVRF                       ! //VRF名字本地有效

interface GigabitEthernet0/0
 ip vrf forwarding FVRF          ! //关联VRF
 ip address dhcp                  ! 分支用 DHCP 拿公网地址
 no shutdown

interface Tunnel0
 tunnel source GigabitEthernet0/0  ! 用接口名，兼容动态地址
 tunnel mode gre multipoint
 tunnel vrf FVRF                 ! //封装好的包，查VRF路由表发出
 ip address 10.1.123.2 255.255.255.0
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1
 ip nhrp map 10.1.123.1 202.100.1.1
 ip nhrp map multicast 202.100.1.1
 ip nhrp shortcut
```

**R3 Spoke：用三合一命令简化 NHRP（课堂笔记 P21）**

```
ip vrf FVRF                       ! //VRF名字本地有效
interface GigabitEthernet0/0
 ip vrf forwarding FVRF          ! //关联VRF
 ip address dhcp
 no shutdown

interface Tunnel0
 tunnel source GigabitEthernet0/0
 tunnel mode gre multipoint
 tunnel vrf FVRF
 ip address 10.1.123.3 255.255.255.0
 ip nhrp network-id 123
 ! 三合一：NHS + 单播映射 + 组播映射
 ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast   ! //三合一命令
 ip nhrp shortcut
```

**表 12-2　三条命令与三条 NHRP 命令的等价关系**

| 三合一命令 | 等价于 |
| --- | --- |
| `ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast` | `ip nhrp nhs 10.1.123.1` |
| `ip nhrp map 10.1.123.1 202.100.1.1` |
| `ip nhrp map multicast 202.100.1.1` |

> **实验提示**
>
> 三合一命令是笔记 P21 给出的简化写法（批注"//三合一命令"），在第三阶段、FVRF、IVRF 配置中反复出现。它只是把三条命令压成一行，语义完全相同，写哪种都行。

### 12.4 FVRF 场景的加密配置 （课堂笔记 P21）

**R1/R2/R3：FVRF 场景的加密配置（课堂笔记 P21）**

```
crypto isakmp policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2

! ★ FVRF 场景 keyring 必须带 vrf 参数
crypto keyring KR vrf FVRF
 pre-shared-key address 0.0.0.0 key CCIE!nfr4

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

crypto ipsec profile IPSEC-P
 set transform-set TS

interface Tunnel0
 tunnel protection ipsec profile IPSEC-P
```

> **易错点**
>
> FVRF 场景**不能用**老格式的 `crypto isakmp key ... address 0.0.0.0`。因为 ISAKMP 协商报文要走 FVRF 的路由表，密钥必须绑定到同一个 VRF 上下文，所以必须写 `crypto keyring KR vrf FVRF`。这是 FVRF 最常见的失败原因。

### 12.5 FVRF 的访问公网问题与 NAT/PBR 方案 （课堂笔记 P22、P25）

笔记 P22 的标题是"解决FVRF访问公网的问题（郭修版）"，P25 又重复了一遍。先说清楚问题是什么：**公网接口进了 FVRF 后，Global 里的业务流量（例如访问 Internet 的 Web 请求）就找不到出口了**——因为默认路由在 FVRF 里，不在 Global 里。

**解决 FVRF 访问公网：Global 路由 + PBR + NAT（课堂笔记 P22）**

```
! ① Global 静态路由：下一跳在 VRF 里，所以必须带出接口
ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0 202.100.1.10
! //Global静态路由，如果下一跳在VRF，需要带接口

! ② PBR：让报文去查 Global 路由表
route-map PBR permit 10
 set global                  ! //定义一个PBR  //查询 Global 路由表

! ③ 在公网接口上调用 PBR，同时做 NAT
interface GigabitEthernet0/0
 ip vrf forwarding FVRF
 ip policy route-map PBR     ! //如果接口调用PBR
 ip nat outside              ! //定义NAT outside接口

! ④ 内网接口与隧道口作为 NAT inside
interface range GigabitEthernet0/1,Tunnel0
 ip nat inside               ! //定义NAT inside接口

! ⑤ NAT 感兴趣流与 PAT
ip access-list standard NAT
 permit 10.0.0.0 0.255.255.255    ! //定义NAT感兴趣流
ip nat inside source list NAT interface GigabitEthernet0/0 overload
! //配置PAT
```

逐条解释这个方案为什么能工作：

-   **Global 静态路由带接口**：下一跳 202.100.1.10 在 FVRF 里，Global 路由表查不到它，必须同时写出接口 `GigabitEthernet0/0`，让路由器"先定接口、再定下一跳"。笔记批注："//Global静态路由，如果下一跳在VRF，需要带接口"。
-   **`route-map ... set global`**：PBR 的 `set global` 让报文**改查 Global 路由表**（而不是 VRF 表），于是能命中上面那条静态路由。
-   **NAT**：Global 里的私网地址（10.0.0.0/8）出公网时必须转换成公网地址，用 `overload` 做 PAT。

> **讲师留下的问号与解答**
>
> 笔记 P22 原文："有一个别的问题，假设说nat里面不配置vrf用route-map来分流2个VRF，是nat生效之后再执行route-map?"
> **解答**：顺序是**PBR 先于 NAT**。IOS 的报文处理顺序大致是：入接口 → **策略路由（PBR）** → 常规路由决策 → 出接口 → **NAT 转换（inside source 在出方向）**。也就是说 `set global` 决定的是"查哪个路由表"，发生在路由决策阶段；NAT 的源地址转换发生在报文出接口时，晚于 PBR。所以"先 PBR 分流，再 NAT 转换"。
> **注意**：不同 IOS 版本、不同 NAT 类型（inside source / outside source）细节可能有差异，落地时建议用小包测试 + `show ip nat translations` 与 `show route-map` 验证实际行为。

### 12.6 企业网的两种部署模型 （课堂笔记 P22）

> **课堂笔记原文**
>
> "企业网：办公网：Hub隧道在Global，Spoke隧道在VRF；生产网：Hub隧道在VRF，Spoke隧道在VRF"。

**表 12-3　办公网与生产网的 VRF 部署模型**

| 网络 | Hub 隧道 | Spoke 隧道 | 设计意图 |
| --- | --- | --- | --- |
| 办公网 | Global | VRF | Hub 侧不做隔离（运维简单），只在分支侧把办公流量放进 VRF，便于分支做策略 |
| 生产网 | VRF | VRF | 端到端隔离，生产流量在 Hub 与 Spoke 都进 VRF，**全局不可见**，安全性最高 |

> **关键点**
>
> 注意"办公网"这种混合模型的一个坑：Hub 隧道在 Global、Spoke 隧道在 VRF 时，**两端的隧道口不在同一个路由平面**，路由无法直接互通，必须借助 `tunnel vrf`、静态路由或重分发把两个平面"接"起来。生产网两端同在 VRF 反而更简单（都进同一个 VRF）。

### 12.7 验证命令与期望输出

**FVRF 场景的验证**

```
! ① 确认公网接口在 FVRF 里，且 FVRF 有默认路由
R1# show ip route vrf FVRF
Routing Table: FVRF
S*    0.0.0.0/0 [1/0] via 202.100.1.10
C     202.100.1.0/24 is directly connected, GigabitEthernet0/0

! ② 确认隧道口在 Global，且 tunnel vrf 已生效
R1# show ip route
C     10.1.123.0/24 is directly connected, Tunnel0
C     10.0.14.0/24 is directly connected, GigabitEthernet0/1

! ③ NHRP 与加密状态
R1# show ip nhrp
R1# show crypto isakmp sa

! ④ NAT 转换表（验证 PBR + PAT 是否生效）
R1# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
icmp 202.100.1.1:3     10.1.1.1:3         8.8.8.8:3          8.8.8.8:3
```

> **实验提示**
>
> FVRF 排错三步：① `show ip route vrf FVRF` 确认公网口与默认路由都在；② `show ip route` 确认隧道口在 Global；③ `show crypto isakmp sa` 确认 keyring 带 `vrf FVRF` 后 IKE 能建立。最常见的错误是 keyring 忘了带 vrf。

本章小结

1.  FVRF 把公网接口放进 VRF，Tunnel 口留在 Global（或业务 VRF）。
2.  核心命令 `tunnel vrf FVRF`：封装后的报文查 FVRF 路由表发出。
3.  加密必须用 `crypto keyring KR vrf FVRF`，老格式的全局密钥会失败。
4.  Spoke 可用 `ip nhrp nhs ... nbma ... multicast` 三合一命令简化配置。
5.  FVRF 访问公网靠"Global 静态路由（带接口）+ PBR set global + NAT PAT"。
6.  PBR 先于 NAT 执行：set global 决定查哪个路由表，NAT 在出方向转换源地址。
7.  企业网模型：办公网 Hub 隧道在 Global、Spoke 在 VRF；生产网两端都在 VRF。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：`tunnel vrf FVRF` 这条命令到底做了什么？

它规定：**封装好的（外层）报文查 FVRF 路由表发出**。内层业务报文仍按 Global 路由表被送进隧道，GRE 封装之后的外层报文改用 FVRF 的路由表查路由。这是"前门 VRF"的核心机制。

**为什么：** 笔记 P21 批注原文："tunnel vrf FVRF //封装好的包，查VRF路由表发出"。

#### 问：为什么 FVRF 场景必须用 `crypto keyring KR vrf FVRF`？

因为 ISAKMP 协商报文要走 FVRF 的路由表，密钥必须绑定到同一个 VRF 上下文。老格式的全局 `crypto isakmp key` 没有 VRF 上下文，协商时找不到密钥。

**为什么：** 笔记 P21 的 FVRF 加密配置写的是 `crypto keyring KR vrf FVRF`；而 P24 的 IVRF 场景 keyring 不带 vrf（因为 IVRF 的公网口在 Global）。

#### 问：FVRF 方案里，Global 静态路由为什么要写成 `ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0 202.100.1.10`（带接口）？

因为下一跳 202.100.1.10 属于 FVRF，Global 路由表里查不到这个地址。只写下一跳时路由器无法解析（不知道从哪个接口出去），必须同时指定出接口。

**为什么：** 笔记 P22 批注："//Global静态路由，如果下一跳在VRF，需要带接口"。

#### 问：`route-map ... set global` 的作用是什么？

它让命中该 route-map 的报文**改查 Global 路由表**（而不是 VRF 路由表），从而能命中 Global 里那条"带接口的默认路由"，解决 FVRF 下业务流量出不去的问题。

**为什么：** 笔记 P22 批注："set global //定义一个PBR //查询 Global 路由表"。

#### 问：讲师留下的问号：NAT 与 route-map 哪个先执行？

**PBR 先执行，NAT 后执行**。IOS 报文处理顺序大致是：入接口 → PBR（策略路由）→ 路由决策 → 出接口 → NAT 转换。PBR 的 `set global` 在路由决策阶段决定查哪个路由表，NAT 的源地址转换发生在出方向。不同 IOS 版本与 NAT 类型细节可能有差异，建议用 `show ip nat translations` 与小包测试验证。

**为什么：** 笔记 P22 原文问号："是nat生效之后再执行route-map?"；解答是本笔记补充的。

#### 问：三合一命令 `ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast` 等价于哪三条命令？

等价于 `ip nhrp nhs 10.1.123.1` + `ip nhrp map 10.1.123.1 202.100.1.1` + `ip nhrp map multicast 202.100.1.1`。

**为什么：** 笔记 P21 批注："ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast //三合一命令"。

#### 问：办公网与生产网两种部署模型的差别是什么？

办公网：**Hub 隧道在 Global、Spoke 隧道在 VRF**（混合模型，两端不在同一平面，需要 `tunnel vrf` 或静态路由衔接）；生产网：**Hub 与 Spoke 的隧道都在 VRF**（端到端隔离，安全性最高）。

**为什么：** 笔记 P22 原文："办公网：Hub隧道在Global，Spoke隧道在VRF""生产网：Hub隧道在VRF，Spoke隧道在VRF"。

## 13 IVRF：隧道接口进 VRF 与多租户

> **本章目标**
>
> 掌握 IVRF（Internal VRF）的完整配置，理解"隧道口进 VRF、公网口留 Global"的分工，弄清 `tunnel key` 与 `tunnel protection ... shared` 各自解决什么问题，并能独立搭出一台路由器上双 VRF 双隧道的多租户模型。

### 13.1 IVRF 是什么 （课堂笔记 P17、P23）

> **课堂笔记原文**
>
> "方案二（IVRF）：Tunnel口属于VRF"；"共同点：Tunnel口需要和其他内部接口属于同一个路由平面"；P23 标题："IVRF：多租户场景"。

**IVRF（Internal VRF，内部 VRF）**与 FVRF 正好相反：**隧道口与内网接口放进 VRF，公网接口留在 Global**。这样每个租户（业务）有自己独立的隧道与路由平面，而"出 Internet 的大门"只有一扇，共享同一个公网接口与同一套加密配置。

**图 13-1　IVRF 多租户：一台路由器两个 VRF 两条隧道**

```mermaid
flowchart TB
  subgraph G["Global 路由平面"]
    PUB["公网接口 Gi0/0<br/>202.100.1.1"]
    KEY["crypto keyring KR<br/>不带 vrf"]
    PUB --- KEY
  end
  subgraph V1["VRF IVRF 租户一"]
    L0["Loopback0 10.1.1.1"]
    G1["Gi0/1 10.0.14.1"]
    T0["Tunnel0 key 123<br/>10.1.123.1/24"]
    EIGRP["EIGRP AS 90 vrf IVRF"]
    L0 --- EIGRP
    G1 --- EIGRP
    T0 --- EIGRP
  end
  subgraph V2["VRF IVRF2 租户二"]
    L1["Loopback1 10.1.11.11"]
    T1["Tunnel1 key 234<br/>10.1.234.1/24"]
    OSPF["OSPF 1 vrf IVRF2"]
    L1 --- OSPF
    T1 --- OSPF
  end
  PUB -. "tunnel source Gi0/0<br/>共享同一个物理口" .- T0
  PUB -. "tunnel source Gi0/0" .- T1
```

两个 VRF 各跑各的路由协议（IVRF 跑 EIGRP，IVRF2 跑 OSPF），各有一条 mGRE 隧道，靠 `tunnel key` 区分，靠 `tunnel protection ... shared` 共享同一个 IPSec profile。

### 13.2 R1：双 VRF 双隧道完整配置 （课堂笔记 P23、P24）

**R1：IVRF（EIGRP）配置（课堂笔记 P23）**

```
! ===== 租户一：IVRF，跑 EIGRP =====
ip vrf IVRF

interface Loopback0
 ip vrf forwarding IVRF
 ip address 10.1.1.1 255.255.255.0

interface GigabitEthernet0/1
 ip vrf forwarding IVRF
 ip address 10.0.14.1 255.255.255.0
 no shutdown

! EIGRP 也要绑定 VRF（命名进程 + address-family vrf）
router eigrp CCIE
 address-family ipv4 unicast vrf IVRF autonomous-system 90
  network 10.0.14.0 0.0.0.255
  network 10.1.1.0 0.0.0.255

interface Tunnel0
 ip vrf forwarding IVRF          ! //关联VRF
 tunnel source GigabitEthernet0/0   ! //共享加密要求用接口作为源
 tunnel mode gre multipoint
 tunnel key 123                    ! //用来区分隧道（如果有多个）
 ip address 10.1.123.1 255.255.255.0
 ip nhrp network-id 123
 ip nhrp map multicast dynamic
 ip nhrp redirect
```

**R1：IVRF2（OSPF）配置（课堂笔记 P23、P24）**

```
! ===== 租户二：IVRF2，跑 OSPF =====
ip vrf IVRF2

router ospf 1 vrf IVRF2
 router-id 10.1.11.11
 default-information originate

interface Loopback1
 ip vrf forwarding IVRF2         ! //关联VRF
 ip address 10.1.11.11 255.255.255.0
 ip ospf network point-to-point
 ip ospf 1 area 0

interface Tunnel1
 ip vrf forwarding IVRF2
 tunnel source GigabitEthernet0/0   ! //共享加密要求用接口作为源
 tunnel mode gre multipoint
 tunnel key 234                    ! //用来区分隧道（如果有多个）
 ip address 10.1.234.1 255.255.255.0
 ip nhrp network-id 234
 ip nhrp map multicast dynamic
 ip nhrp redirect
 ip ospf network point-to-multipoint
 ip ospf 1 area 0
```

### 13.3 R2：双 VRF 双隧道配置 （课堂笔记 P23、P24）

**R2：IVRF 与 IVRF2 配置（课堂笔记 P23、P24）**

```
! ===== 租户一：IVRF（EIGRP）=====
ip vrf IVRF
interface Loopback0
 ip vrf forwarding IVRF
 ip address 10.1.2.2 255.255.255.0
interface GigabitEthernet0/1
 ip vrf forwarding IVRF
 ip address 10.0.25.2 255.255.255.0
 no shutdown

router eigrp CCIE
 address-family ipv4 unicast vrf IVRF autonomous-system 90
  network 10.0.25.0 0.0.0.255
  network 10.1.2.0 0.0.0.255

interface Tunnel0
 ip vrf forwarding IVRF          ! //关联VRF
 tunnel source GigabitEthernet0/0   ! //共享加密要求用接口作为源
 tunnel mode gre multipoint
 tunnel key 123                    ! //用来区分隧道（如果有多个）
 ip address 10.1.123.2 255.255.255.0
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast
 ip nhrp shortcut

! ===== 租户二：IVRF2（OSPF）=====
ip vrf IVRF2
router ospf 1 vrf IVRF2
 router-id 10.1.22.22
interface Loopback1
 ip vrf forwarding IVRF2
 ip address 10.1.22.22 255.255.255.0
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Tunnel1
 ip vrf forwarding IVRF2
 tunnel source GigabitEthernet0/0
 tunnel mode gre multipoint
 tunnel key 234
 ip address 10.1.234.2 255.255.255.0
 ip nhrp network-id 234
 ip nhrp nhs 10.1.234.1 nbma 202.100.1.1 multicast
 ip nhrp shortcut
 ip ospf network point-to-multipoint
 ip ospf 1 area 0
```

> **课堂示例勘误**
>
> 笔记 P23 中 R2 的 Tunnel0 地址写成了 `ip address 10.1.123.3 255.255.255.0`，但按前文（P12/P13）三台设备的规划，**R1 = 10.1.123.1、R2 = 10.1.123.2、R3 = 10.1.123.3**。R2 与 R3 同为 10.1.123.3 会造成地址冲突、NHRP 注册与 EIGRP 邻居都会出问题。本笔记按 10.1.123.2 给出正确配置。

### 13.4 三条关键命令的原理

**表 13-1　IVRF 的三条关键命令**

| 命令 | 笔记批注 | 解决什么问题 |
| --- | --- | --- |
| `tunnel source GigabitEthernet0/0` | "//共享加密要求用接口作为源" | 多个 VRF 的隧道共用同一个公网物理口，写接口名才能让两条隧道都从 Gi0/0 取源地址；写 IP 的话，一条隧道能建、另一条会因为"源地址属于另一个 VRF"而失败 |
| `tunnel key 123` / `tunnel key 234` | "//用来区分隧道（如果有多个）" | 两条隧道**源目地址完全相同**（同一物理口、同一 Hub 公网地址），对端无法区分报文属于哪条隧道；GRE 头里的 Key 字段正是用来做这个区分的 |
| `tunnel protection ipsec profile IPSEC-P shared` | "//一个profile同时调用在多个tunnel" | 默认一个 IPSec profile 只能被一个隧道独占使用；加 `shared` 后同一个 profile 才能同时保护 Tunnel0 与 Tunnel1 |

> **关键点**
>
> 这三条命令是 IVRF 多租户的"三件套"：**接口名做源（共享物理口）+ tunnel key（区分隧道）+ shared（共享 profile）**。少任何一条，多租户都跑不起来。

**R1/R2/R3：IVRF 场景的加密配置（课堂笔记 P24）**

```
crypto isakmp policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2

! ★ IVRF 场景 keyring 不带 vrf（公网口在 Global）
crypto keyring KR
 pre-shared-key address 0.0.0.0 key CCIE!nfr4

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

crypto ipsec profile IPSEC-P
 set transform-set TS

! ★ shared：一个 profile 同时保护两条隧道
interface Tunnel0
 tunnel protection ipsec profile IPSEC-P shared   ! //一个profile同时调用在多个tunnel
interface Tunnel1
 tunnel protection ipsec profile IPSEC-P shared   ! //一个profile同时调用在多个tunnel
```

**表 13-2　FVRF 与 IVRF 的加密配置差异**

| 项 | FVRF（公网口进 VRF） | IVRF（隧道口进 VRF） |
| --- | --- | --- |
| keyring | `crypto keyring KR vrf FVRF` | `crypto keyring KR`（不带 vrf） |
| 隧道保护 | `tunnel protection ipsec profile IPSEC-P` | 多条隧道时加 `shared` |
| 路由平面 | 公网口在 VRF、隧道在 Global | 隧道在 VRF、公网口在 Global |
| 出方向查表 | `tunnel vrf FVRF` | 不需要 `tunnel vrf`（隧道本身就在 VRF） |

### 13.5 IVRF 访问公网 （课堂笔记 P24）

IVRF 的公网口在 Global，所以"业务 VRF 怎么访问 Internet"同样需要 NAT 与 VRF 静态路由，只是写法与 FVRF 不同：

**解决 IVRF 访问公网的问题（课堂笔记 P24）**

```
! ① 公网口是 NAT outside（它本来就在 Global）
interface GigabitEthernet0/0
 ip nat outside              ! //定义NAT outside接口

! ② VRF 静态路由：下一跳不在本 VRF，需要带接口
ip route vrf IVRF 0.0.0.0 0.0.0.0 GigabitEthernet0/0 202.100.1.10
! //VRF的静态路由，如果下一跳不在本VRF，需要带接口

! ③ 隧道口作为 NAT inside
interface range Tunnel0
 ip vrf forwarding IVRF
 ip nat inside               ! //定义NAT inside接口

! ④ 感兴趣流与带 vrf 的 PAT
ip access-list standard NAT-IVRF
 permit 10.0.0.0 0.255.255.255    ! //定义NAT感兴趣流
ip nat inside source list NAT-IVRF interface GigabitEthernet0/0 vrf IVRF overload
! //为VRF配置PAT

! ===== 第二个租户同理，ACL 与 vrf 参数换成 IVRF2 =====
ip route vrf IVRF2 0.0.0.0 0.0.0.0 GigabitEthernet0/0 202.100.1.10
interface range Tunnel1
 ip vrf forwarding IVRF2
 ip nat inside
ip access-list standard NAT-IVRF2
 permit 10.0.0.0 0.255.255.255
ip nat inside source list NAT-IVRF2 interface GigabitEthernet0/0 vrf IVRF2 overload
```

> **关键点**
>
> IVRF 的 NAT 必须带 `vrf <name>` 参数：`ip nat inside source list NAT-IVRF interface Gi0/0 vrf IVRF overload`。**每个 VRF 的 PAT 各自独立**（两个租户各有一条 `ip nat inside source`），互不干扰。另外 `ip nat inside` 要挂在**隧道口**上，因为内网流量是从隧道里出来的。

### 13.6 FVRF 与 IVRF 对比

**表 13-3　FVRF 与 IVRF 全面对比**

| 维度 | FVRF | IVRF |
| --- | --- | --- |
| 进 VRF 的接口 | **公网接口** | **隧道接口**（与内网接口） |
| Global 里有什么 | 隧道口与内网接口 | 公网接口 |
| 关键命令 | `tunnel vrf FVRF` | `ip vrf forwarding IVRF`（隧道口）+ `tunnel key` |
| keyring | 必须带 `vrf FVRF` | 不带 vrf |
| 多租户支持 | 较弱（隧道在 Global） | **强**（每个 VRF 一条隧道） |
| 访问公网 | PBR `set global` + NAT | VRF 静态路由（带接口）+ 带 vrf 的 NAT |
| 笔记对应页 | P20、P21、P22、P25 | P23、P24 |

> **实验提示**
>
> 选型建议：**只要"分支被管控"（单租户隔离）用 FVRF 更简单；要做多租户（一台路由器跑多个业务网络）必须用 IVRF**。笔记把 IVRF 标题直接写成"多租户场景"，就是这个原因。

### 13.7 验证命令与期望输出

**IVRF 多租户验证**

```
! ① 两个 VRF 的路由表互不可见
R1# show ip route vrf IVRF
Routing Table: IVRF
C     10.0.14.0/24 is directly connected, GigabitEthernet0/1
C     10.1.123.0/24 is directly connected, Tunnel0
D     10.1.2.0/24 [90/30720] via 10.1.123.2, Tunnel0

R1# show ip route vrf IVRF2
Routing Table: IVRF2
C     10.1.234.0/24 is directly connected, Tunnel1
O     10.1.22.22/32 [110/20] via 10.1.234.2, Tunnel1

! ② 两条隧道的 key 与源地址
R1# show interface Tunnel0 | include Tunnel source|Tunnel protocol
  Tunnel source 202.100.1.1 (GigabitEthernet0/0), destination unknown
  Tunnel protocol/transport GRE/Multipoint
R1# show interface Tunnel1 | include Tunnel source|Tunnel protocol
  Tunnel source 202.100.1.1 (GigabitEthernet0/0), destination unknown
  Tunnel protocol/transport GRE/Multipoint

! ③ 指定 VRF 发包验证隔离
R1# ping vrf IVRF 10.1.2.2 source 10.1.1.1
!!!!!
R1# ping vrf IVRF2 10.1.2.2 source 10.1.1.1
! 失败：IVRF2 里没有 10.1.2.0/24

! ④ NAT 转换表（两个 VRF 各自一条）
R1# show ip nat translations vrf IVRF
```

> **关键点**
>
> 多租户验证的黄金标准：**同一台路由器上，`ping vrf IVRF` 能通而 `ping vrf IVRF2` 不通**（目标地址只在 IVRF 里）。这同时证明了"VRF 之间隔离"与"各自路由平面独立"。

本章小结

1.  IVRF 把隧道口与内网接口放进 VRF，公网口留在 Global，适合多租户。
2.  多租户三件套：`tunnel source` 用接口名、`tunnel key` 区分隧道、`tunnel protection ... shared` 共享 profile。
3.  路由协议也要绑 VRF：EIGRP 用 `address-family ipv4 unicast vrf X`，OSPF 用 `router ospf 1 vrf X`。
4.  IVRF 的 keyring 不带 vrf（公网口在 Global），这是与 FVRF 最容易搞混的地方。
5.  访问公网靠 VRF 静态路由（带接口）+ 带 `vrf` 参数的 NAT，每个 VRF 独立 PAT。
6.  笔记 P23 中 R2 的 Tunnel0 地址写成 10.1.123.3 属笔误，正确应为 10.1.123.2。
7.  验证标准：`show ip route vrf` 各自独立、`ping vrf` 跨 VRF 不通。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：IVRF 场景里为什么 `tunnel source` 必须用接口名？

因为多个 VRF 的隧道**共用同一个公网物理口**，写接口名才能让两条隧道都从该接口取源地址。若写 IP 地址，其中一条隧道会因为"源地址属于另一个 VRF"而无法建立。笔记批注写的是"//共享加密要求用接口作为源"。

**为什么：** 笔记 P23 两条隧道的 `tunnel source GigabitEthernet0/0` 旁批注"//共享加密要求用接口作为源"。

#### 问：`tunnel key 123` 与 `tunnel key 234` 解决什么问题？

两条隧道的**源目地址完全相同**（同一物理口、同一 Hub 公网地址），对端无法区分报文属于哪条隧道。GRE 头里的 Key 字段就是用来做这个区分的。

**为什么：** 笔记 P23 批注："tunnel key 123 //用来区分隧道（如果有多个）"。

#### 问：`tunnel protection ipsec profile IPSEC-P shared` 的 `shared` 是干什么的？

默认一个 IPSec profile 只能被一个隧道独占使用；加 `shared` 后，同一个 profile 才能**同时保护 Tunnel0 与 Tunnel1**。笔记批注："//一个profile同时调用在多个tunnel"。

**为什么：** 笔记 P24 的两条 `tunnel protection ... shared` 与批注。

#### 问：IVRF 场景的 keyring 为什么不带 `vrf` 参数，而 FVRF 必须带？

因为 keyring 的 `vrf` 参数取决于**公网接口在哪个路由平面**。IVRF 的公网口在 Global，所以 keyring 不带 vrf；FVRF 的公网口在 VRF 里，ISAKMP 报文要走 FVRF 路由表，keyring 必须带 `vrf FVRF`。

**为什么：** 笔记 P21（FVRF）写 `crypto keyring KR vrf FVRF`，P24（IVRF）写 `crypto keyring KR`。

#### 问：IVRF 下 EIGRP 与 OSPF 分别怎么绑定 VRF？

EIGRP（命名进程）：`router eigrp CCIE` → `address-family ipv4 unicast vrf IVRF autonomous-system 90` → `network ...`。OSPF：`router ospf 1 vrf IVRF2` → `router-id` → `network` 或接口下 `ip ospf 1 area 0`。

**为什么：** 笔记 P23 的配置原文。

#### 问：IVRF 访问公网的 NAT 命令为什么要带 `vrf IVRF`？

因为需要告诉路由器这条 NAT 规则属于哪个 VRF 的地址空间。不带 `vrf` 时，NAT 只在 Global 生效，VRF 里的私网地址出不去；每个 VRF 的 PAT 各自独立，互不干扰。

**为什么：** 笔记 P24 批注："ip nat inside source list NAT-IVRF interface GigabitEthernet0/0 vrf IVRF overload //为VRF配置PAT"。

#### 问：笔记 P23 里 R2 的 Tunnel0 地址写成 10.1.123.3 有什么问题？

按全讲规划 R1 = 10.1.123.1、R2 = 10.1.123.2、R3 = 10.1.123.3。R2 与 R3 都用 10.1.123.3 会造成地址冲突，NHRP 注册与 EIGRP 邻居都会出问题。正确配置应为 10.1.123.2。

**为什么：** 笔记 P12/P13 的规划是 R1=10.1.123.1、R2=10.1.123.2、R3=10.1.123.3；P23 的 R2 段落写成 10.1.123.3。

## A 完整实验配置脚本

> **本章目标**
>
> 把全讲出现过的所有配置按"实验阶段"整理成可直接复制的脚本集。搭实验时按顺序抄，不需要回头翻正文。

### A.1 GRE 基础（课堂笔记 P3）

**R1 与 R2：点到点 GRE 基础配置**

```
! ===== R1 =====
interface Tunnel0
 no shutdown
 tunnel mode gre ip
 tunnel source 202.100.1.1
 tunnel destination 61.128.1.2
 ip address 10.1.12.1 255.255.255.0
 keepalive 5        ! 默认10秒，3次重试

! ===== R2 =====
interface Tunnel0
 no shutdown
 tunnel mode gre ip
 tunnel source 61.128.1.2
 tunnel destination 202.100.1.1
 ip address 10.1.12.2 255.255.255.0
 keepalive 5
```

### A.2 方式一：Crypto Map（课堂笔记 P6）

**R1：GRE over IPSec + Crypto Map**

```
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key cisco address 61.128.1.2

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

ip access-list extended VPN
 permit gre host 202.100.1.1 host 61.128.1.2

crypto map CMAP 10 ipsec-isakmp
 match address VPN
 set peer 61.128.1.2
 set transform-set TS

interface GigabitEthernet0/1
 crypto map CMAP

interface Tunnel0
 ip address 10.1.12.1 255.255.255.0
 tunnel source 202.100.1.1
 tunnel destination 61.128.1.2
```

**R2：GRE over IPSec + Crypto Map**

```
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key cisco address 202.100.1.1

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

ip access-list extended VPN
 permit gre host 61.128.1.2 host 202.100.1.1

crypto map CMAP 10 ipsec-isakmp
 match address VPN
 set peer 202.100.1.1
 set transform-set TS

interface GigabitEthernet0/1
 crypto map CMAP

interface Tunnel0
 ip address 10.1.12.2 255.255.255.0
 tunnel source 61.128.1.2
 tunnel destination 202.100.1.1
```

### A.3 方式二：IPSec Profile + tunnel protection（课堂笔记 P6）

**R1 与 R2：Profile 方式**

```
! ===== R1 =====
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key cisco address 61.128.1.2
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS
interface Tunnel0
 ip address 10.1.12.1 255.255.255.0
 tunnel source 202.100.1.1
 tunnel destination 61.128.1.2
 tunnel protection ipsec profile IPSEC-P

! ===== R2 =====
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key cisco address 202.100.1.1
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS
interface Tunnel0
 ip address 10.1.12.2 255.255.255.0
 tunnel source 61.128.1.2
 tunnel destination 202.100.1.1
 tunnel protection ipsec profile IPSEC-P
```

### A.4 方式三：Smart Default 与 SVTI（课堂笔记 P6、P7）

**R1：Smart Default 与 SVTI 两种隧道**

```
! ===== Smart Default：用内置 profile，无需自定义 transform-set =====
crypto isakmp key cisco address 61.128.1.2
interface Tunnel0
 ip address 10.1.12.1 255.255.255.0
 tunnel source 202.100.1.1
 tunnel destination 61.128.1.2
 tunnel protection ipsec profile default

! ===== SVTI：把 tunnel mode 改成 ipsec ipv4 =====
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key cisco address 61.128.1.2
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS
interface Tunnel0
 tunnel mode ipsec ipv4          ! 配置为VTI
 ip address 10.1.12.1 255.255.255.0
 tunnel source 202.100.1.1
 tunnel destination 61.128.1.2
 tunnel protection ipsec profile IPSEC-P
```

### A.5 DMVPN 第一阶段（课堂笔记 P12、P13）

**R1 Hub：第一阶段**

```
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key CCIE!nfr4 address 0.0.0.0
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS

interface Tunnel0
 tunnel mode gre multipoint
 tunnel source 202.100.1.1
 tunnel protection ipsec profile IPSEC-P
 ip nhrp network-id 123
 ip nhrp map multicast dynamic
 ip address 10.1.123.1 255.255.255.0
```

**R2 Spoke：第一阶段（点到点 GRE）**

```
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key CCIE!nfr4 address 202.100.1.1
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS

interface Tunnel0
 tunnel mode gre ip
 tunnel source GigabitEthernet0/0
 tunnel destination 202.100.1.1
 tunnel protection ipsec profile IPSEC-P
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1
 ip address 10.1.123.2 255.255.255.0
```

R3 与 R2 同构，把 `ip address` 改成 `10.1.123.3 255.255.255.0` 即可。

### A.6 DMVPN 第二阶段（课堂笔记 P13、P14）

**R2 Spoke：第二阶段（改成 mGRE + 静态映射）**

```
crypto isakmp policy 10
 authentication pre-share
 encr aes
 hash sha
 group 2
crypto isakmp key CCIE!nfr4 address 0.0.0.0
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS

interface Tunnel0
 tunnel mode gre multipoint        ! 改动1：点到点 → 多点
 tunnel source GigabitEthernet0/0
 tunnel protection ipsec profile IPSEC-P   ! 改动2：删除 tunnel destination
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1
 ip nhrp map 10.1.123.1 202.100.1.1  ! 改动3：新增静态映射
 ip nhrp map multicast 202.100.1.1   ! 改动4：新增组播映射
 ip address 10.1.123.2 255.255.255.0
```

**Hub：第二阶段的路由协议调整（EIGRP 与 OSPF 二选一）**

```
! ===== 方案一：EIGRP（命名进程）=====
router eigrp CCIE
 address-family ipv4 unicast autonomous-system 90
  network 10.1.123.0 0.0.0.255
  network 10.0.14.0 0.0.0.255
  af-interface Tunnel0
   no split-horizon      ! 关闭水平分割
   no next-hop-self      ! 开启第三方下一跳
   exit-af-interface

! ===== 方案二：OSPF =====
router ospf 1
 router-id 10.1.1.1
 network 10.1.123.0 0.0.0.255 area 0
 network 10.0.14.0 0.0.0.255 area 0
interface Tunnel0
 ip ospf network broadcast     ! Hub 与 Spoke 都改成广播
! Spoke 侧额外配置：
interface Tunnel0
 ip ospf priority 0           ! Spoke 放弃 DR 选举
```

### A.7 DMVPN 第三阶段（课堂笔记 P16、P17）

**第三阶段：在第二阶段基础上加两条命令**

```
! ===== Hub 侧新增 =====
interface Tunnel0
 ip nhrp redirect            ! 开启NHRP重定向

! ===== Spoke 侧新增 =====
interface Tunnel0
 ip nhrp shortcut            ! 开启捷径切换

! ===== EIGRP：关闭水平分割 或 路由汇总（二选一）=====
router eigrp CCIE
 address-family ipv4 unicast autonomous-system 90
  af-interface Tunnel0
   ! 方式A：no split-horizon
   ! 方式B：summary-address 10.1.0.0 255.255.0.0
   exit-af-interface

! ===== OSPF：改点到多点 =====
interface Tunnel0
 ip ospf network point-to-multipoint
```

### A.8 VRF 基础（课堂笔记 P19）

**R5：创建 VRF 并关联子接口**

```
ip vrf A
ip vrf B
interface GigabitEthernet0/0
 no shutdown
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip vrf forwarding A
 ip address 192.168.10.254 255.255.255.0
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip vrf forwarding A
 ip address 192.168.20.254 255.255.255.0
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip vrf forwarding B
 ip address 192.168.30.254 255.255.255.0
interface GigabitEthernet0/0.40
 encapsulation dot1Q 40
 ip vrf forwarding B
 ip address 192.168.40.254 255.255.255.0
```

### A.9 FVRF（课堂笔记 P21、P22）

**R1 Hub：FVRF 完整配置**

```
ip vrf FVRF
interface GigabitEthernet0/0
 ip vrf forwarding FVRF
 ip address 202.100.1.1 255.255.255.0
 no shutdown
ip route vrf FVRF 0.0.0.0 0.0.0.0 202.100.1.10

interface Tunnel0
 tunnel source 202.100.1.1
 tunnel mode gre multipoint
 tunnel vrf FVRF
 ip address 10.1.123.1 255.255.255.0
 ip nhrp network-id 123
 ip nhrp map multicast dynamic
 ip nhrp redirect

! 加密：keyring 必须带 vrf
crypto isakmp policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2
crypto keyring KR vrf FVRF
 pre-shared-key address 0.0.0.0 key CCIE!nfr4
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS
interface Tunnel0
 tunnel protection ipsec profile IPSEC-P
```

**R2 Spoke：FVRF 完整配置**

```
ip vrf FVRF
interface GigabitEthernet0/0
 ip vrf forwarding FVRF
 ip address dhcp
 no shutdown

interface Tunnel0
 tunnel source GigabitEthernet0/0
 tunnel mode gre multipoint
 tunnel vrf FVRF
 ip address 10.1.123.2 255.255.255.0
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1
 ip nhrp map 10.1.123.1 202.100.1.1
 ip nhrp map multicast 202.100.1.1
 ip nhrp shortcut
```

**FVRF 访问公网：Global 路由 + PBR + NAT**

```
ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0 202.100.1.10
route-map PBR permit 10
 set global
interface GigabitEthernet0/0
 ip vrf forwarding FVRF
 ip policy route-map PBR
 ip nat outside
interface range GigabitEthernet0/1,Tunnel0
 ip nat inside
ip access-list standard NAT
 permit 10.0.0.0 0.255.255.255
ip nat inside source list NAT interface GigabitEthernet0/0 overload
```

### A.10 IVRF 双 VRF 双隧道（课堂笔记 P23、P24）

**R1：IVRF + IVRF2 双租户完整配置**

```
! ===== 租户一：IVRF（EIGRP）=====
ip vrf IVRF
interface Loopback0
 ip vrf forwarding IVRF
 ip address 10.1.1.1 255.255.255.0
interface GigabitEthernet0/1
 ip vrf forwarding IVRF
 ip address 10.0.14.1 255.255.255.0
 no shutdown
router eigrp CCIE
 address-family ipv4 unicast vrf IVRF autonomous-system 90
  network 10.0.14.0 0.0.0.255
  network 10.1.1.0 0.0.0.255
interface Tunnel0
 ip vrf forwarding IVRF
 tunnel source GigabitEthernet0/0
 tunnel mode gre multipoint
 tunnel key 123
 ip address 10.1.123.1 255.255.255.0
 ip nhrp network-id 123
 ip nhrp map multicast dynamic
 ip nhrp redirect
 tunnel protection ipsec profile IPSEC-P shared

! ===== 租户二：IVRF2（OSPF）=====
ip vrf IVRF2
router ospf 1 vrf IVRF2
 router-id 10.1.11.11
 default-information originate
interface Loopback1
 ip vrf forwarding IVRF2
 ip address 10.1.11.11 255.255.255.0
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Tunnel1
 ip vrf forwarding IVRF2
 tunnel source GigabitEthernet0/0
 tunnel mode gre multipoint
 tunnel key 234
 ip address 10.1.234.1 255.255.255.0
 ip nhrp network-id 234
 ip nhrp map multicast dynamic
 ip nhrp redirect
 ip ospf network point-to-multipoint
 ip ospf 1 area 0
 tunnel protection ipsec profile IPSEC-P shared

! ===== 加密（keyring 不带 vrf）=====
crypto isakmp policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2
crypto keyring KR
 pre-shared-key address 0.0.0.0 key CCIE!nfr4
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS
```

**IVRF 访问公网：VRF 静态路由 + 带 vrf 的 NAT**

```
interface GigabitEthernet0/0
 ip nat outside

ip route vrf IVRF 0.0.0.0 0.0.0.0 GigabitEthernet0/0 202.100.1.10
interface range Tunnel0
 ip vrf forwarding IVRF
 ip nat inside
ip access-list standard NAT-IVRF
 permit 10.0.0.0 0.255.255.255
ip nat inside source list NAT-IVRF interface GigabitEthernet0/0 vrf IVRF overload

ip route vrf IVRF2 0.0.0.0 0.0.0.0 GigabitEthernet0/0 202.100.1.10
interface range Tunnel1
 ip vrf forwarding IVRF2
 ip nat inside
ip access-list standard NAT-IVRF2
 permit 10.0.0.0 0.255.255.255
ip nat inside source list NAT-IVRF2 interface GigabitEthernet0/0 vrf IVRF2 overload
```

本章小结

1.  配置按实验阶段排列：GRE 基础 → 三种保护方式 → SVTI → DMVPN 三阶段 → VRF → FVRF → IVRF。
2.  DMVPN 三阶段的差别只在隧道模式与 NHRP 命令，路由协议配置各不相同。
3.  FVRF 与 IVRF 的加密配置差异集中在 keyring 是否带 `vrf`。
4.  多租户 IVRF 的三件套：接口名做源、`tunnel key`、`shared`。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：从第一阶段改到第二阶段，Spoke 的 Tunnel 口要改哪四处？

① `tunnel mode gre ip` 改成 `tunnel mode gre multipoint`；② 删除 `tunnel destination 202.100.1.1`；③ 新增 `ip nhrp map 10.1.123.1 202.100.1.1`；④ 新增 `ip nhrp map multicast 202.100.1.1`。

**为什么：** 笔记 P13 第二阶段配置与 P12 第一阶段配置的逐行对比。

#### 问：第三阶段在第二阶段基础上要加哪两条命令？

Hub 上 `ip nhrp redirect`，Spoke 上 `ip nhrp shortcut`。两者成对出现，缺一不可。

**为什么：** 笔记 P17 的第三阶段配置。

#### 问：FVRF 与 IVRF 的 keyring 写法有什么不同？

FVRF 写 `crypto keyring KR vrf FVRF`（公网口在 VRF 里）；IVRF 写 `crypto keyring KR`（公网口在 Global）。

**为什么：** 笔记 P21 与 P24 的加密配置对比。

#### 问：IVRF 多租户配置的三件套是什么？

① `tunnel source` 用接口名（共享物理口）；② `tunnel key` 区分隧道；③ `tunnel protection ipsec profile ... shared` 共享 profile。

**为什么：** 笔记 P23/P24 的批注"//共享加密要求用接口作为源""//用来区分隧道""//一个profile同时调用在多个tunnel"。

#### 问：Smart Default 与 SVTI 的配置差别是什么？

Smart Default 用 `tunnel protection ipsec profile default`（内置 profile，不需自定义 transform-set）；SVTI 需要自定义 transform-set 与 profile，但关键差别是 `tunnel mode ipsec ipv4`（不再是 gre ip）。

**为什么：** 笔记 P6 的"偷懒配置"与 P7 的 SVTI 配置。

## B 命令、默认值与参数速查

> **本章目标**
>
> 提供一张"考前翻一遍"的速查表：隧道、NHRP、加密、VRF、路由协议调整五组命令，以及协议号、默认值与验证命令。

### B.1 隧道接口命令

**表 B-1　Tunnel 接口命令速查**

| 命令 | 作用 | 本讲用在哪 |
| --- | --- | --- |
| `tunnel mode gre ip` | 点到点 GRE（默认） | GRE 基础、DMVPN 第一阶段 Spoke |
| `tunnel mode gre multipoint` | 多点 GRE（mGRE） | DMVPN Hub、第二/三阶段 Spoke |
| `tunnel mode ipsec ipv4` | VTI（无 GRE 头） | SVTI |
| `tunnel source <IP 或接口>` | 隧道源；用接口名可兼容动态地址 | 全部隧道 |
| `tunnel destination <IP>` | 隧道目的；mGRE **不配** | 点到点 GRE、SVTI |
| `tunnel key <1-4294967295>` | GRE Key 字段，区分同源同目的的多条隧道 | IVRF 双隧道 |
| `tunnel vrf <name>` | 封装后的报文查该 VRF 路由表发出 | FVRF |
| `tunnel protection ipsec profile <name>` | 用 IPSec profile 保护隧道 | GRE over IPSec、DMVPN、VTI |
| `tunnel protection ipsec profile <name> shared` | 允许一个 profile 保护多条隧道 | IVRF 多租户 |
| `keepalive <秒> [<次数>]` | 隧道探测，默认 10 秒 3 次 | 点到点 GRE（mGRE 不支持） |
| `mtu <字节>` | 隧道 MTU，默认 1476（GRE）或按 profile 调整 | 叠加 IPSec 后建议调小 |
| `ip tcp adjust-mss <字节>` | 调整 TCP MSS，避免分片 | 大包不通时 |

### B.2 NHRP 命令

**表 B-2　NHRP 命令速查**

| 命令 | 作用 | 哪一端 |
| --- | --- | --- |
| `ip nhrp network-id <1-4294967295>` | 标识 NHRP 网络，**两端必须一致** | Hub + Spoke |
| `ip nhrp nhs <隧道地址>` | 指定 NHS（写 overlay 地址） | Spoke |
| `ip nhrp map <隧道地址> <NBMA 地址>` | 静态单播映射 overlay→underlay | Spoke |
| `ip nhrp map multicast <NBMA 地址>` | 静态组播映射 | Spoke |
| `ip nhrp map multicast dynamic` | 动态组播映射（谁注册转发给谁） | Hub |
| `ip nhrp nhs <隧道地址> nbma <NBMA> multicast` | 三合一：NHS + 单播映射 + 组播映射 | Spoke |
| `ip nhrp redirect` | 开启 NHRP 重定向 | Hub（第三阶段） |
| `ip nhrp shortcut` | 开启捷径切换 | Spoke（第三阶段） |

### B.3 加密命令

**表 B-3　加密命令速查**

| 命令 | 作用 | 备注 |
| --- | --- | --- |
| `crypto isakmp policy <n>` | 一阶段策略 | 含 `authentication` / `encr` / `hash` / `group` |
| `crypto isakmp key <密码> address <对端>` | 预共享密钥（老格式） | Hub 写 `0.0.0.0`，Spoke 写具体地址；**无 VRF 上下文** |
| `crypto keyring <名> [vrf <名>]` | 预共享密钥（新格式） | FVRF 必须带 `vrf`；IVRF 不带 |
| `pre-shared-key address <对端> key <密码>` | keyring 内的密钥 | 参数类型是 LINE，**密码后不能有空格** |
| `crypto ipsec transform-set <名> esp-<加密> esp-<哈希>` | 二阶段策略 | 配 `mode transport` 用传输模式 |
| `crypto ipsec profile <名>` + `set transform-set` | IPSec profile | 不写 peer、不写 ACL |
| `crypto map <名> <n> ipsec-isakmp` | 定义 crypto map | 配 `match address` / `set peer` / `set transform-set` |
| `crypto map <名>`（接口下） | 调用 crypto map | GRE over IPSec 时挂在**公网口** |
| `tunnel protection ipsec profile default` | Smart Default | 用内置 profile，实验快速验证 |

### B.4 VRF 命令

**表 B-4　VRF 命令速查**

| 命令 | 作用 | 备注 |
| --- | --- | --- |
| `ip vrf <名>` | 创建 VRF（旧语法） | 名字本地有效，两端不必相同 |
| `vrf definition <名>` + `address-family ipv4` | 创建 VRF（新语法） | 支持双栈，推荐 |
| `ip vrf forwarding <名>` | 接口关联 VRF | **会清掉接口 IP**，先关联再配地址 |
| `ip route vrf <名> <前缀> <掩码> <下一跳>` | VRF 静态路由 | 下一跳不在本 VRF 时要**带出接口** |
| `router eigrp <名>` + `address-family ipv4 unicast vrf <名> autonomous-system <n>` | EIGRP 绑定 VRF | 命名进程 |
| `router ospf <n> vrf <名>` | OSPF 绑定 VRF | 接口下用 `ip ospf <n> area <x>` 加入 |
| `ip nat inside source list <ACL> interface <口> vrf <名> overload` | 为 VRF 配置 PAT | IVRF 访问公网必备 |
| `route-map <名> permit <n>` + `set global` | PBR 让报文查 Global 路由表 | FVRF 访问公网用 |

### B.5 路由协议调整命令（两种语法）

**表 B-5　EIGRP 与 OSPF 的调整命令对照**

| 目的 | 命名进程格式 | 数字进程格式 |
| --- | --- | --- |
| EIGRP 关闭水平分割 | `af-interface Tunnel0` → `no split-horizon` | `interface Tunnel0` → `no ip split-horizon eigrp 90` |
| EIGRP 开启第三方下一跳 | `af-interface Tunnel0` → `no next-hop-self` | `interface Tunnel0` → `no ip next-hop-self eigrp 90` |
| EIGRP 路由汇总 | `af-interface Tunnel0` → `summary-address X.X.X.X/X` | `interface Tunnel0` → `ip summary-address eigrp 90 X.X.X.X/X` |
| OSPF 改广播 | `interface Tunnel0` → `ip ospf network broadcast` |
| OSPF 改点到多点 | `interface Tunnel0` → `ip ospf network point-to-multipoint` |
| OSPF 放弃 DR | `interface Tunnel0` → `ip ospf priority 0` |

### B.6 协议号、端口与默认值

**表 B-6　本讲涉及的协议号与端口**

| 协议 | 编号 | 说明 |
| --- | --- | --- |
| GRE | IP 协议号 **47** | ACL 写 `permit gre` |
| ESP | IP 协议号 **50** | IPSec 加密 |
| AH | IP 协议号 **51** | IPSec 认证（详见 IPSec-1 笔记） |
| NHRP | IP 协议号 **54** | DMVPN 的地址解析协议 |
| ISAKMP/IKE | UDP **500** | 一阶段协商 |
| NAT-T | UDP **4500** | 穿越 NAT 时 IKE 与 ESP 封装在 UDP 里 |
| OSPF | IP 协议号 89，组播 224.0.0.5 / 224.0.0.6 | 本讲报文示例里出现 224.0.0.5 |

**表 B-7　默认值与典型参数（以设备实际输出为准）**

| 项 | 默认值 / 典型值 | 出处 |
| --- | --- | --- |
| GRE keepalive | 10 秒，3 次重试 | 课堂笔记 P3 批注"默认10" |
| Tunnel MTU（GRE） | 1476（1500 − 24） | 课堂笔记 P2"1476 + 24" |
| GRE 头长度 | 4 字节（无 key/checksum/seq）；带 key 为 8 字节 | 本笔记补全 |
| OSPF 广播 Hello/Dead | 10 / 40 秒 | 课堂笔记 P15 表格 |
| OSPF 点到多点 Hello/Dead | 30 / 120 秒 | 课堂笔记 P15 表格 |
| OSPF NBMA Hello/Dead | 30 / 120 秒 | 课堂笔记 P15 表格 |
| OSPF 点到点 Hello/Dead | 10 / 40 秒 | 课堂笔记 P15 表格 |
| transform-set 模式 | 默认 tunnel；本讲用 `mode transport` | 课堂笔记 P6 |
| throttle spf（笔记取值） | 5000 10000 20000 | 课堂笔记 P14 |
| throttle lsa（笔记取值） | 0 5000 10000 | 课堂笔记 P14 |
| NHRP network-id | 本讲用 123 / 234 | 课堂笔记 P12、P23 |

### B.7 验证命令速查

**表 B-8　验证命令与"怎么读"**

| 命令 | 看什么 | 正常标志 |
| --- | --- | --- |
| `show interface Tunnel0` | 隧道模式、源目、MTU、keepalive | `GRE/IP`、`GRE/Multipoint` 或 `IPSEC/IP` |
| `show crypto isakmp sa` | 一阶段状态 | `QM_IDLE` + `ACTIVE` |
| `show crypto ipsec sa` | 二阶段 SA、感兴趣流、收发计数 | `/47/0`（GRE）、`{Transport, }`、encaps 与 decaps 都在涨 |
| `show crypto session` | 会话总览 | `UP` + `ACTIVE` |
| `show ip nhrp` | NHRP 映射表 | `Type: dynamic, Flags: registered` |
| `show ip nhrp nhs` | NHS 注册状态 | `NHS State: RE` |
| `show dmvpn` / `show dmvpn detail` | DMVPN 对端总览 | `Type:Hub/Spoke`、状态 `UP` |
| `show ip route [vrf X]` | 路由表与下一跳 | 下一跳是期望的对端；`Routing Table: X` 确认 VRF |
| `show ip eigrp neighbors` / `show ip ospf neighbor` | IGP 邻居 | 邻居数量与状态（FULL / 正常） |
| `traceroute <目的>` | 实际路径 | 第一阶段两跳，第二/三阶段一跳 |
| `show ip nat translations [vrf X]` | NAT 转换 | 有对应 VRF 的转换条目 |
| `show vrf` | VRF 与接口归属 | 接口在正确的 VRF 下 |

本章小结

1.  隧道命令的核心是 `tunnel mode`（决定 GRE/mGRE/VTI）与 `tunnel vrf`（决定封装后查哪个路由表）。
2.  NHRP 命令的核心是"谁是哪一端"：Hub 用 dynamic，Spoke 用 nhs/map。
3.  加密命令的关键是 keyring 是否带 `vrf`，取决于公网口在哪个平面。
4.  EIGRP 两套语法不要混用；OSPF 网络类型决定 DR 与 /32 路由。
5.  协议号：GRE 47、ESP 50、AH 51、NHRP 54、IKE UDP 500、NAT-T UDP 4500。
6.  验证命令要"带 vrf"、要看计数、要先触发流量。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：GRE、NHRP、ESP、AH 的 IP 协议号分别是多少？

GRE = **47**，ESP = **50**，AH = **51**，NHRP = **54**。IKE 用 UDP 500，NAT-T 用 UDP 4500。

**为什么：** 笔记 P1/P3 明确"基于IP，协议号47"；NHRP 与 ESP/AH 的协议号是本笔记补充的公开标准值。

#### 问：`show crypto ipsec sa` 里看到 `/47/0` 是什么意思？

感兴趣流的三元组（协议/端口）部分是 **47**，即匹配 GRE 流量，说明 crypto map 保护的是 tunnel source 到 tunnel destination 的 GRE 报文，而不是内层业务网段。

**为什么：** 笔记 P6 的 ACL 写的是 `permit gre host 202.100.1.1 host 61.128.1.2`。

#### 问：EIGRP 命名进程与数字进程关闭水平分割的命令分别写在哪里？

命名进程写在 `router eigrp CCIE` → `address-family ipv4 unicast autonomous-system 90` → `af-interface Tunnel0` 下的 `no split-horizon`；数字进程写在 `interface Tunnel0` 下的 `no ip split-horizon eigrp 90`。

**为什么：** 笔记 P13 两种格式并列给出。

#### 问：OSPF 广播与点到多点的 Hello/Dead 默认值分别是多少？

广播（MA）是 **10/40**，点到多点是 **30/120**。第二阶段选广播，第三阶段选点到多点。

**为什么：** 笔记 P15/P16 的 OSPF 网络类型表格。

#### 问：哪些命令能确认隧道是 mGRE 而不是点到点 GRE？

`show interface Tunnel0` 里 `Tunnel protocol/transport GRE/Multipoint` 是 mGRE，`GRE/IP` 是点到点；另外 `show run interface Tunnel0` 看有没有 `tunnel destination`（mGRE 没有）。

**为什么：** 这是本笔记补充的判断方法；mGRE 不配 destination 见笔记 P12/P13。

## C CCIE 考点清单与学习路线

> **本章目标**
>
> 把全讲内容按"考试怎么考"重新排序：哪些是必背结论、哪些是实验操作、哪些是排错场景，并给出一条从 GRE 到 IVRF 的动手路线。

### C.1 考点清单（按重要度）

**表 C-1　本讲考点与掌握要求**

| 考点 | 掌握要求 | 对应章节 |
| --- | --- | --- |
| GRE 报文结构与开销 | 能画出 `| ip | gre | ip | data |`，说清 4 字节头与 MTU 1476 的来历 | ch01 |
| GRE 特性六条 | 协议号 47、CDP 关闭、不协商、keepalive、承载组播广播、tunnel source 不进 IGP | ch01 |
| 封装顺序与 crypto map 位置 | 能判断四种组合的开销、crypto map 挂公网口还是 tunnel 口、感兴趣流怎么写 | ch02 |
| 三种保护方式 | Crypto Map / IPSec Profile / Smart Default 的配置差异与适用场景 | ch03 |
| VTI（SVTI/DVTI） | `tunnel mode ipsec ipv4`；Virtual-Template 与 Virtual-Access 的分工 | ch04 |
| DMVPN 四组件与 NHRP | 必选/可选；NHRP 是 overlay→underlay 解析；network-id 两端一致 | ch05 |
| **DMVPN 三阶段对比** | 能逐项说出每阶段：隧道模式、是否过 Hub、能否汇总、组播放大、关键命令 | ch06 |
| 第一/二/三阶段配置 | 能独立敲出三台设备配置，说清每条 NHRP 命令的作用 | ch07–ch09 |
| 路由协议调整 | EIGRP 水平分割与第三方下一跳（两套语法）；OSPF 网络类型与 DR 选举 | ch08、ch09 |
| 验证与排错 | 五层排错顺序、`show ip nhrp` / `show dmvpn` / `traceroute` 判读 | ch07、ch10 |
| throttle 调优 | 三个参数含义与"用收敛换稳定"的思想 | ch10 |
| VRF 基础 | VLAN vs VRF、三个路由表、`ip vrf forwarding` 清 IP、验证命令 | ch11 |
| **FVRF** | 公网口进 VRF、`tunnel vrf`、keyring 带 vrf、PBR+NAT 访问公网 | ch12 |
| **IVRF 多租户** | 隧道口进 VRF、`tunnel key`、`shared`、带 vrf 的 NAT | ch13 |

### C.2 最容易考的"成对概念"

本讲的考点几乎都以"成对/成组"的形式出现，复习时按组记：

**表 C-2　成对概念对照**

| 组 | A | B | 一句话区分 |
| --- | --- | --- | --- |
| 隧道模式 | `gre ip`（点到点） | `gre multipoint`（多点） | 配不配 `tunnel destination` |
| 封装顺序 | 先 GRE 后 IPSec | 先 IPSec 后 GRE | crypto map 挂公网口还是 tunnel 口 |
| IPSec 模式 | transport | tunnel | 多不多一个 20 字节 IP 头 |
| NHRP | Hub 用 dynamic | Spoke 用 nhs/map | "谁注册谁"还是"我找谁" |
| 第三阶段 | `ip nhrp redirect`（Hub） | `ip nhrp shortcut`（Spoke） | 谁触发谁响应 |
| EIGRP | 水平分割 | 第三方下一跳 | 一个管"发不发"，一个管"下一跳改不改" |
| OSPF 网络类型 | broadcast（第二阶段） | point-to-multipoint（第三阶段） | 选不选 DR、生成不生成 /32 |
| VRF 方案 | FVRF（公网口进 VRF） | IVRF（隧道口进 VRF） | keyring 带不带 vrf |
| keyring | `crypto keyring KR vrf FVRF` | `crypto keyring KR` | 公网口在不在 VRF 里 |
| 密钥语法 | `crypto isakmp key`（老） | `crypto keyring`（新） | 新格式才能绑定 VRF |

### C.3 实验路线（按这个顺序搭）

1.  **GRE 两点**（ch01）：R1/R2 建 Tunnel0，验证 `show interface Tunnel0` 与 `ping` 隧道地址、内网地址。
2.  **加保护**（ch03）：先 Crypto Map（理解感兴趣流），再 IPSec Profile（理解 tunnel protection），最后 Smart Default 快速验证。
3.  **SVTI**（ch04）：把 `tunnel mode` 改成 `ipsec ipv4`，对比报文与开销。
4.  **DMVPN 第一阶段**（ch07）：三站点拓扑，Hub mGRE + Spoke 点到点，验证 NHRP 注册与两跳 traceroute。
5.  **第二阶段**（ch08）：Spoke 改 mGRE + 静态映射，配 EIGRP 或 OSPF，验证下一跳指向对端 Spoke、一跳 traceroute。
6.  **第三阶段**（ch09）：加 redirect/shortcut，改 OSPF P2MP 或 EIGRP 汇总，验证 `show ip nhrp` 动态映射与一跳路径。
7.  **VRF 基础**（ch11）：Trunk + 四个 VLAN + 两个 VRF，验证 `sh ip route vrf` 与 `ping vrf`。
8.  **FVRF**（ch12）：公网口进 VRF，`tunnel vrf` + keyring vrf，再配 PBR+NAT 访问公网。
9.  **IVRF**（ch13）：双 VRF 双隧道，`tunnel key` + `shared`，验证跨 VRF 不通。

> **实验提示**
>
> 每一步都用"**配置 → 触发流量 → 看 show → 改配置**"的循环。DMVPN 三阶段建议在同一套拓扑上连续改造，不要每次重建，这样最容易看出差别。

### C.4 高频陷阱清单

**表 C-3　本讲高频陷阱**

| 陷阱 | 现象 | 正确做法 |
| --- | --- | --- |
| 把 tunnel source 宣告进 IGP | 隧道反复 up/down | 公网路由与内网路由分离 |
| mGRE 配了 destination | 只能连一个对端 | mGRE 不配 destination，靠 NHRP |
| 感兴趣流写反 | SA 协商失败 | 两端镜像对称 |
| 忘了 `mode transport` | 多一层公网 IP | GRE over IPSec 用传输模式 |
| FVRF 的 keyring 没带 vrf | IKE 协商失败 | `crypto keyring KR vrf FVRF` |
| IVRF 忘了 `shared` | 第二条隧道保护失败 | `tunnel protection ... shared` |
| `ip vrf forwarding` 后没重配 IP | 接口没地址 | 先关联 VRF，再配 IP |
| VRF 静态路由没带接口 | 路由不生效 | 下一跳不在本 VRF 时带出接口 |
| 第二阶段 OSPF 用了 P2MP | 下一跳指向 Hub，直连失效 | 第二阶段用 broadcast |
| 第三阶段只配一边 | 不报错但永远绕 Hub | redirect 与 shortcut 成对配置 |
| 密码后面带空格 | ISAKMP 认证失败 | `pre-shared-key ... key` 后不能有空格 |
| 排错前没触发流量 | 看不到 SA 与 NHRP 映射 | 先 ping 再看 show |

### C.5 与 IPSec-1 的衔接

本讲假设你已经掌握第 1 讲的内容（详见 IPSec-1 笔记）。需要回顾的四个点：

-   **IKE 两个阶段**：主模式/激进模式与快速模式，以及 `QM_IDLE` 等状态含义；
-   **transform-set 与 SA**：加密算法、哈希算法、SA 生命周期；
-   **Crypto Map 五步**：policy、transform-set、ACL、crypto map、接口调用；
-   **IPSec 排错**：`show crypto isakmp sa` / `show crypto ipsec sa` 的判读。

本讲新增的是：**GRE 封装、DMVPN 多点与动态、VRF 隔离**——这三件事都建立在第 1 讲的 IPSec 之上。

### C.6 延伸阅读（公开标准）

**表 C-4　相关公开标准**

| 主题 | 文档 | 说明 |
| --- | --- | --- |
| GRE | RFC 2784 | Generic Routing Encapsulation 基础头 |
| GRE 扩展 | RFC 2890 | Key 与 Sequence Number 扩展 |
| NHRP | RFC 2332 | NBMA Next Hop Resolution Protocol |
| IPSec 架构 | RFC 4301 | Security Architecture for IP |
| ESP | RFC 4303 | IP Encapsulating Security Payload |
| AH | RFC 4302 | IP Authentication Header |
| IKEv2 | RFC 7296 | Internet Key Exchange Protocol Version 2 |
| 厂商文档 | Cisco IOS Security Configuration Guide | DMVPN、VRF、tunnel protection 的官方配置说明 |

> **实验提示**
>
> DMVPN 的 NHRP 重定向与捷径切换是**思科扩展**，标准 RFC 2332 里只有解析与注册机制。读 RFC 时不要指望找到 redirect/shortcut 的描述，这部分要看厂商文档。

本章小结

1.  必背三组：DMVPN 三阶段对比、FVRF vs IVRF、封装顺序与开销。
2.  成对概念按组记，比逐条背命令有效得多。
3.  实验路线从 GRE 到 IVRF 共九步，每步都有明确的验证标准。
4.  十二个高频陷阱覆盖了本讲绝大部分失分点。
5.  NHRP 重定向与捷径切换是厂商扩展，标准文档只覆盖解析与注册。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：DMVPN 三个阶段在"Spoke 互访是否过 Hub"与"能否在 Hub 汇总"上分别是什么？

第一阶段：**必须过 Hub**，**可以汇总**；第二阶段：**不过 Hub**，**不能汇总**；第三阶段：**不过 Hub**，**可以汇总**。差别来自直连是靠路由面（第二阶段）还是数据面 NHRP（第三阶段）。

**为什么：** 笔记 P10/P11 的红绿批注汇总。

#### 问：FVRF 与 IVRF 在 keyring、tunnel vrf、tunnel key 上分别怎么写？

FVRF：`crypto keyring KR vrf FVRF` + 隧道口配 `tunnel vrf FVRF`，不需要 `tunnel key`（单租户）。IVRF：`crypto keyring KR`（不带 vrf）+ 隧道口配 `ip vrf forwarding IVRF`，多租户时用 `tunnel key` 区分隧道。

**为什么：** 笔记 P21、P23、P24 的配置对比。

#### 问：为什么第二阶段 OSPF 必须用 broadcast 而不能用点到多点？

第二阶段直连靠路由下一跳指向对端 Spoke，broadcast 网络类型下 Spoke 学到的路由下一跳天然是对端 Spoke（且由 Hub 当 DR 保证 LSA 同步）。点到多点会把下一跳设为通告者（Hub），直连失效。

**为什么：** 笔记 P15/P16 表格的高亮行差异，以及 P14 的"选择网络类型广播 + Spoke 放弃 DR"。

#### 问：本讲最常见的"配对了但没生效"陷阱是哪三个？

① 第三阶段只配 `redirect` 或只配 `shortcut`（不报错但永远绕 Hub）；② FVRF 的 keyring 忘了带 `vrf`（IKE 协商失败）；③ `ip vrf forwarding` 后没重配 IP（接口没地址）。

**为什么：** 这是本笔记根据笔记 P17、P21、P19 的配置细节归纳的。

#### 问：NHRP 重定向与捷径切换在标准 RFC 里有吗？

没有。RFC 2332 定义的是 NHRP 的注册与解析机制；**重定向（redirect）与捷径切换（shortcut）是思科扩展**，属于第三阶段 DMVPN 的特性，要看厂商文档。

**为什么：** 笔记 P11 只给了定义未提来源；本笔记补充说明其厂商私有属性。

## 来源

1.  WOLF-LAB 网络技术实验室，《IPSec-2》课堂笔记（25 页，2025-12-09，讲师 J）。本笔记的骨架、全部配置示例、实验拓扑与讲师批注来源。
    用户上传文档 · IPSec-2（逐页渲染为 p01.png … p25.png）
2.  RFC 2784 — Generic Routing Encapsulation (GRE)。GRE 基础头部格式与协议号 47 的出处。
    [https://datatracker.ietf.org/doc/html/rfc2784](https://datatracker.ietf.org/doc/html/rfc2784)
3.  RFC 2890 — Key and Sequence Number Extensions to GRE。GRE Key 字段（tunnel key）的出处。
    [https://datatracker.ietf.org/doc/html/rfc2890](https://datatracker.ietf.org/doc/html/rfc2890)
4.  RFC 2332 — NBMA Next Hop Resolution Protocol (NHRP)。NHRP 注册与解析机制、协议号 54 的出处。
    [https://datatracker.ietf.org/doc/html/rfc2332](https://datatracker.ietf.org/doc/html/rfc2332)
5.  RFC 4301 — Security Architecture for the Internet Protocol。IPSec 传输模式与隧道模式、SA 选择器语义。
    [https://datatracker.ietf.org/doc/html/rfc4301](https://datatracker.ietf.org/doc/html/rfc4301)
6.  RFC 4303 — IP Encapsulating Security Payload (ESP)。ESP 头、IV、填充与 ICV 字段长度，用于开销估算。
    [https://datatracker.ietf.org/doc/html/rfc4303](https://datatracker.ietf.org/doc/html/rfc4303)
7.  RFC 4302 — IP Authentication Header (AH)。AH 协议号 51 与字段定义。
    [https://datatracker.ietf.org/doc/html/rfc4302](https://datatracker.ietf.org/doc/html/rfc4302)
8.  RFC 7296 — Internet Key Exchange Protocol Version 2 (IKEv2)。IKE 协商流程与 UDP 500/4500 端口。
    [https://datatracker.ietf.org/doc/html/rfc7296](https://datatracker.ietf.org/doc/html/rfc7296)
9.  Cisco IOS Security Configuration Guide — IPsec VPN 章节（crypto isakmp、transform-set、ipsec profile、tunnel protection 命令语法）。
    [https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec\_conn\_vpn/configuration/xe-16/sec-conn-vpn-xe-16-book.html](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_vpn/configuration/xe-16/sec-conn-vpn-xe-16-book.html)
10.  Cisco IOS IP Routing Configuration Guide — VRF、tunnel vrf、ip nat ... vrf、timers throttle 等命令参考。
     [https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute/configuration/xe-16/ir-xe-16-book.html](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute/configuration/xe-16/ir-xe-16-book.html)

笔记中的配置示例、实验拓扑、讲师批注与"课堂笔记原文"引用均取自课堂笔记；标注为"补全""本笔记补充"的段落由整理者依据上述 RFC 与 Cisco 官方文档补充。NHRP 重定向与捷径切换属于厂商扩展，标准 RFC 2332 只覆盖注册与解析机制。生产环境请以实际设备版本与官方文档为准。
