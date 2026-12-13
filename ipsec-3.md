CCIE Security / RS 方向 · DMVPN 高可用专题

# DMVPN 高可用完整学习笔记

本笔记由 **28 页**课堂手写笔记逐页整理而来（其中 p01–p11 有教学内容，p12–p28 为空白尾页），并在课堂内容之上系统补全：把只画了图、只写了结论的地方补成可以独立自学的完整知识链，包括 `tunnel vrf` 与 `tunnel key` 的原理、front-door VRF 为什么必须、两个云如何互为备份、overlay 路由怎么设计，以及完整的验证与故障演练步骤。目标是**不看网课，只读这份笔记就能掌握 CCIE 要求的 DMVPN 高可用全部内容**。

-   **来源：** 课堂笔记 28 页（p01–p11 有内容）
-   **课程：** DMVPN HA（高可用）
-   **难度：** CCNP → CCIE
-   **章节：** 14 章 + 3 附录
-   **自测题：** 118 道（含解析）

## 00 阅读指南与 DMVPN 高可用全景

> **本章目标**
>
> 弄清这份笔记的来源、边界与阅读路径；把课堂上只给了名字的"DMVPN 高可用"分类（单云双 Hub、双云双 Hub、单传输、双传输）讲成一张能用来做设计的地图；记住两个实验的全部地址规划。

### 0.1 这份笔记是怎么来的

原始材料是一份 28 页的课堂笔记（OneNote 导出，WOLF-LAB 网络技术实验室，2025 年 12 月 16 日 19:03 录制），标题为《DMVPN HA》，属于 IPSec 系列课程的第 3 讲。笔记形态是"课件 + 彩色批注"：

-   蓝色文字是通用配置（ISAKMP 策略、预共享密钥、接口）；紫色是转换集与 IPSec Profile；橙色是 Tunnel0，绿色是 Tunnel1；红色是讲师的注释与批注。
-   手绘拓扑给出了运营商（CT 电信 / CU 联通）与两条 overlay 云的划分，是所有配置示例的依据。
-   软件绘制的实验拓扑给出了完整的接口、地址与 VLAN 标注，是实验复现的依据。

**关于页数的重要说明：**28 页里只有 **p01–p11 有内容**，p12–p28 是笔记软件留下的空白尾页（只有水印、logo 与页脚，逐页像素统计完全一致，没有任何正文、批注、命令或拓扑）。因此本笔记的全部原始素材来自 11 页。

这 11 页分成性质不同的两段：

**表 0-1　原始页面的两类内容**

| 页码 | 性质 | 内容 |
| --- | --- | --- |
| p01–p07（上半页） | **本讲正题** | DMVPN 高可用的分类、两个实验的拓扑与全部配置 |
| p07（下半页）–p11 | **跨讲补充** | Remote Access 认证（TLS/PPP/EAP/Mode Config）、IKEv1 两阶段报文、IKEv2 四个包与完整配置、Smart Default |

> **标记约定**
>
> 正文中带有 （课堂笔记 P7） 标记的小节，内容直接来自原始笔记；带有 （补全） 标记的小节，是我为帮你自学而补充的内容（课堂只画了图、只写了结论，或者根本留白）。没有标记的地方是两者融合后的重写。第 11–13 章整章都是跨讲补充，章首会再说明一次。

### 0.2 怎么用这份笔记

1.  **先读第 0、1 章**。第 0 章建立全局地图，第 1 章把 DMVPN 的四个零件（mGRE、NHRP、IPSec 保护、动态路由）补齐——课堂默认你已经学过单 Hub DMVPN，但本讲的所有配置都建立在这四个零件上，不补齐就只能死记命令。
2.  **再读第 2–5 章（实验一：单云双 Hub + 单传输）**。这是本讲的第一条主线，配置最简单，适合上手验证。
3.  **接着读第 6–9 章（实验二：双云双 Hub + 双传输）**。这是本讲的难点，核心是 front-door VRF、`crypto keyring vrf`、`tunnel vrf` 与 `tunnel key` 四个新概念。
4.  **第 10 章做总结**：三种组合的对比、Spoke 冗余（课堂只写了一行）、选型与考点。
5.  **第 11–13 章是跨讲补充**：Remote Access 与 IKE 协商。它们不是本讲考试主线，但笔记里占了 5 页，且 IKEv2 配置在面试与实验里极常考。
6.  **每章末尾做自测题**，先自己答再展开看解析；**务必动手实验**，附录 A 提供了完整配置模板，附录 B 是排错决策树。

### 0.3 覆盖范围

**表 0-2　本笔记覆盖与未覆盖的内容**

| 维度 | 本笔记覆盖 | 不覆盖 |
| --- | --- | --- |
| DMVPN 高可用 | 单云双 Hub、双云双 Hub、单传输、双传输、Spoke 冗余的原理与配置 | DMVPN 与 SD-WAN 的融合、DMVPN over MPLS |
| DMVPN 基础 | 第 1 章给出够用的回顾（mGRE、NHRP、三个阶段、redirect/shortcut） | 单 Hub DMVPN 的完整入门（详见 IPSec-2 笔记） |
| IPSec | ISAKMP 策略、预共享密钥、转换集、IPSec Profile、`tunnel protection`、keyring 与 VRF | AH/ESP 细节、Crypto Map 基础（详见 IPSec-1 笔记） |
| 路由 | overlay 上跑 EIGRP / OSPF / BGP 的要点与坑 | 路由协议本身的原理 |
| IKE | IKEv1 两阶段报文、IKEv2 四个包与完整配置（跨讲补充） | IKEv2 的 EAP、MOBIKE、路由下发细节 |

### 0.4 什么是"高可用"：先看冗余的对象 （课堂笔记 P1）

课堂笔记第一行写的是"DMVPN 的高可用：冗余"。这句话是全讲的题眼。高可用（High Availability）要解决的是**单点故障**：一台设备、一条链路、一个进程挂掉时，业务能不能自动绕开它继续跑。DMVPN 里可能成为单点的位置只有两个：

-   **Hub**：所有 Spoke 都要向 Hub 注册 NHRP，overlay 路由也通常以 Hub 为中心。Hub 挂了，整个分支网络就失联。
-   **Spoke**：分支自己的出口。分支出口挂了，这个分支就孤立了。

所以课堂把冗余分成两条腿：**Hub 冗余 = 新增 Hub（双 Hub）**、**Spoke 冗余 = 新增 Spoke**。本讲 90% 的篇幅在讲第一条腿（Hub 冗余），第二条腿只在 p01 写了一行，第 10 章会把它补完。

> **先建立判断标准**
>
> 评价任何一个 HA 方案，只问三个问题：**① 挂了谁？**（故障对象）**② 还剩什么能用？**（剩余资源）**③ 多久恢复？**（收敛时间）。本笔记后面所有对比表都按这三个问题来写。

### 0.5 Hub 冗余的两种做法与"云 / 传输"两个维度 （课堂笔记 P1）

课堂给出的分类文字是（原文照抄）：

**课堂笔记 P1 原文**

```
DMVPN的高可用：冗余
Hub冗余：新增Hub（双Hub）
    单云双Hub：一个DMVPN，拥有两个Hub
        单传输：底层只有一个传输网络
    双云双Hub：两个DMVPN，各拥有一个Hub
        单传输：底层只有一个传输网络
        双传输：底层有两个传输网络（不同的运营商网络）
Spoke冗余：新增Spoke
```

这里有**两个互相独立的维度**，初学者最容易把它们混在一起：

**表 0-3　"云"与"传输"两个维度的含义**

| 维度 | 回答的问题 | 对应配置对象 | 单 / 双的判断依据 |
| --- | --- | --- | --- |
| **云（DMVPN 云）** | overlay 上有几个逻辑网络？ | 隧道接口、overlay 网段、`ip nhrp network-id`、`tunnel key` | 看 Hub 有几个隧道接口、Spoke 有几个隧道接口 |
| **传输（underlay）** | 物理上用了几个运营商网络？ | 物理接口、NBMA 地址、`tunnel source`、front-door VRF | 看 Spoke 的物理出口有几个、是否属于不同运营商 |

把两个维度组合起来，课堂给出的三种组合是：

**表 0-4　课堂给出的三种 HA 组合**

| 组合 | 云 | 传输 | 对应实验 | 一句话描述 |
| --- | --- | --- | --- | --- |
| ① 单云双 Hub + 单传输 | 1 个 | 1 个 | 实验一（p03–p04） | 两台 Hub 接同一个运营商，Spoke 只有一条物理链路，但向两台 Hub 都注册 |
| ② 双云双 Hub + 单传输 | 2 个 | 1 个 | 笔记未给实验 | Spoke 只有一条物理链路，但起两个隧道接两台 Hub，形成两个 overlay 云 |
| ③ 双云双 Hub + 双传输 | 2 个 | 2 个 | 实验二（p04–p07） | 两台 Hub 分别接电信与联通，Spoke 两条物理链路各起一个隧道，两个云互为备份 |

> **课堂留白**
>
> 笔记只给了这三个组合的**名字**，没有给判断依据、优缺点与适用场景；也没有解释"单云双 Hub + 双传输"为什么没有出现。第 10 章会用一张完整对比表回答这两个问题（结论先剧透：一个隧道接口只能有一个 `tunnel source`、只能属于一个传输 VRF，所以"单云 + 双传输"在经典 DMVPN 里基本不成立）。

### 0.6 三张手绘拓扑图怎么读 （课堂笔记 P1、P2）

课堂在 p01 画了两张并排的手绘拓扑，在 p02 画了一张带运营商标注的拓扑。这三张图是全讲的设计草图，必须读懂。

**第一张（p01 左）：单云双 Hub。**上方两个打叉的圆圈是两台 Hub，下方两个圆圈是两台 Spoke。橙色连线把两台 Hub 与两台 Spoke 全部连进同一朵云里——**一朵云 = 一个 DMVPN = 一个 overlay 网段 = 一个 NHRP network-id**。黑色细线表示物理链路：从图上看两台 Hub 与两台 Spoke 都接在同一侧（同一个运营商）。

**第二张（p01 右）：双云 / 双传输。**同样是 2 Hub + 2 Spoke，但除了橙色连线之外多出了**绿色连线**，两朵云左右并列——橙色是第一个 DMVPN（走第一个运营商），绿色是第二个 DMVPN（走第二个运营商）。注意这张图里**每台 Hub 只画了一条物理链路**，也就是说两台 Hub 各自只接一个运营商，这与实验二完全一致。

**第三张（p02）：双传输的运营商视角。**上方 2 个 Hub、下方 2 个 Spoke，中间两朵云：左云标 **CT**（China Telecom，中国电信），右云标 **CU**（China Unicom，中国联通）。洋红色连线表示"左 Hub 经电信连到两个 Spoke"，蓝色连线表示"右 Hub 经联通连到两个 Spoke"，绿色与橙色线交叉表示两条 DMVPN 隧道叠加在两条运营商链路上。

**图 0-1　单云双 Hub 与双云双传输的抽象对比**

```mermaid
flowchart LR
  subgraph L1["单云双 Hub 单传输"]
    H1["Hub-1"] --- C1["一个 DMVPN 云<br/>一个 overlay 网段"]
    H2["Hub-2"] --- C1
    C1 --- S1["Spoke-1"]
    C1 --- S2["Spoke-2"]
  end
  subgraph R1["双云双 Hub 双传输"]
    HA["Hub-1<br/>接电信"] --- CA["云 1<br/>电信承载"]
    HB["Hub-2<br/>接联通"] --- CB["云 2<br/>联通承载"]
    CA --- SA["Spoke-1<br/>两条物理链路"]
    CA --- SB["Spoke-2<br/>两条物理链路"]
    CB --- SA
    CB --- SB
  end
```

左图：一个云、两台 Hub，Hub 挂了另一个 Hub 顶上。右图：两个云、两台 Hub、两条运营商链路，任何一条链路或一台 Hub 挂了都还有另一个云可用——这才是真正的"无单点"。

> **一句话记住差别**
>
> 单云双 Hub 解决的是**设备单点**（Hub 设备故障），但**运营商链路仍然是单点**；双云双 Hub + 双传输同时解决设备单点与链路单点，代价是配置量翻倍、路由设计更复杂。

### 0.7 两个实验的地址规划总表 （课堂笔记 P3–P7）

后面的所有配置都基于下面两张表，建议先把它们抄进实验手册。overlay 地址（10.1.123.0/24 与 10.1.234.0/24）是隧道接口地址，NBMA 地址是物理口地址，两者不要混。

**表 0-5　实验一：单云双 Hub + 单传输（p03、p04）**

| 设备 | 角色 | 物理口（NBMA） | Loopback | 隧道口（overlay） |
| --- | --- | --- | --- | --- |
| R1 | Hub-1 | Gi0/0 `202.100.1.1/24`（VLAN 202） | Lo0 `10.1.1.1/24` | Tu0 `10.1.123.1/24` |
| R4 | Hub-2 | Gi0/0 `202.100.1.4/24`（VLAN 202） | Lo0 `10.1.4.4/24` | Tu0 `10.1.123.4/24` |
| R2 | Spoke-1（Branch 1） | Gi0/0 `61.128.1.2/24`（VLAN 61） | Lo0 `10.1.2.2/24` | Tu0 `10.1.123.2/24` |
| R3 | Spoke-2（Branch 2） | Gi0/0 `172.9.1.3/24`（VLAN 172） | Lo0 `10.1.3.3/24` | Tu0 `10.1.123.3/24` |
| ISP | 模拟公网 | 四个接口分别接 202.100.1.0/24、61.128.1.0/24、172.9.1.0/24 | — | — |

**表 0-6　实验二：双云双 Hub + 双传输（p04–p07）**

| 设备 | 角色 | 物理口（NBMA） | 隧道口（overlay） | 备注 |
| --- | --- | --- | --- | --- |
| R1 | Hub-1，接电信 | Gi0/0 `202.100.1.1/24` | Tu0 `10.1.123.1/24`（云 1） | 只有 Tunnel0，没有 VRF |
| R4 | Hub-2，接联通 | Gi0/0 `202.100.2.4/24` | Tu1 `10.1.234.4/24`（云 2） | 用 Tunnel1，源地址是 202.100.2.4 |
| R2 | Spoke-1 | Gi0/0 `61.128.1.2/24`（vrf ISP1）
Gi0/1 `61.128.2.2/24`（vrf ISP2） | Tu0 `10.1.123.2/24`
Tu1 `10.1.234.2/24` | 两个物理口分属两个 front-door VRF |
| R3 | Spoke-2 | Gi0/0 `172.9.1.3/24`（vrf ISP1）
Gi0/1 `172.9.2.3/24`（vrf ISP2） | Tu0 `10.1.123.3/24`
Tu1 `10.1.234.3/24` | 同上 |
| ISP1 | 电信 | Ge0/1 `202.100.1.254`（VLAN 202，接 R1）
Ge0/2 `61.128.1.254`（VLAN 61，接 R2）
Ge0/3 `172.9.1.254`（VLAN 172，接 R3） | — | 承载云 1 |
| ISP2 | 联通 | Ge0/1 `202.100.2.254`（VLAN 202，接 R4）
Ge0/2 `61.128.2.254`（VLAN 61，接 R2）
Ge0/3 `172.9.2.254`（VLAN 172，接 R3） | — | 承载云 2 |

> **课堂拓扑勘误**
>
> 实验一的拓扑图里，ISP 的 Ge0/0 与 Ge0/3 **都标注了 `.10`，且同属 VLAN 202 / 202.100.1.0/24**。同一台路由器不可能有两个接口配置同一个 IP、也不应该有两个三层接口落在同一网段。合理的实验做法是：ISP 只用一个接口（或一个 VLAN 202 的子接口）接到一台二层交换机，R1 与 R4 都接在这台交换机上，共同属于 `202.100.1.0/24`；或者把两个接口改成 `202.100.1.10` 与 `202.100.1.11` 并用子接口隔离。实验二不存在这个问题（两个运营商是两个独立网段）。

### 0.8 术语速览与记号约定

overlay（上层网络）

隧道接口构成的逻辑网络。本讲里是 `10.1.123.0/24` 与 `10.1.234.0/24`，路由协议在它上面跑。

underlay（底层传输网络）

运营商提供的物理网络，承载 GRE/IPSec 报文。本讲里是 202.100.x.x、61.128.x.x、172.9.x.x 这些公网网段。

NBMA 地址

Non-Broadcast Multi-Access，隧道对端的**物理口地址**。NHRP 的作用就是把 overlay 地址翻译成 NBMA 地址。

NHS / NHC

Next Hop Server（下一跳服务器，就是 Hub）与 Next Hop Client（下一跳客户端，就是 Spoke）。Spoke 向 NHS 注册自己的"隧道地址 ↔ NBMA 地址"映射。

mGRE

multipoint GRE，一个隧道接口可以同时连多个对端，隧道源地址固定、目的地址由 NHRP 动态解析。

front-door VRF（FVRF）

把"传输网络"放进一个 VRF（实验二里的 ISP1 / ISP2），隧道接口本身留在全局路由表。作用是让两条运营商链路在路由上彻底隔离。

-   命令以 Cisco IOS 经典语法书写；`<>` 表示必填参数，`[]` 表示可选参数，`|` 表示二选一。
-   文中所有"默认"值均为 Cisco IOS 经典行为，不同版本/平台（IOS-XE、ASA）可能有差异，实验时以设备实际输出为准。
-   课堂上写错的地方统一用 课堂示例勘误 框标出，并给出正确写法。

本章小结

1.  本讲主题是 DMVPN 的高可用，核心手段是**冗余**：Hub 冗余（双 Hub）与 Spoke 冗余（双 Spoke）。
2.  "云"与"传输"是两个独立维度：云数 = 隧道接口数 = overlay 网段数；传输数 = 物理运营商链路数。
3.  课堂给出三种组合：单云双 Hub + 单传输（实验一）、双云双 Hub + 单传输（无实验）、双云双 Hub + 双传输（实验二）。
4.  单云双 Hub 只解决 Hub 设备单点，运营商链路仍是单点；双云双 Hub + 双传输同时解决设备与链路单点。
5.  实验一 overlay 是 `10.1.123.0/24`；实验二 overlay 是 `10.1.123.0/24`（电信）与 `10.1.234.0/24`（联通）。
6.  28 页里只有 p01–p11 有内容，其中 p07 下半页到 p11 是跨讲补充（第 11–13 章）。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：DMVPN 的高可用要解决哪两类单点？课堂分别用什么手段？

两类单点：**Hub 设备**与 **Spoke 出口**。课堂的做法是 Hub 冗余 = 新增 Hub（双 Hub），Spoke 冗余 = 新增 Spoke。

**为什么：** Hub 是 NHRP 服务器与路由中心，Hub 挂 = 全网分支失联；Spoke 是分支自己的出口，Spoke 挂 = 该分支孤立。本讲 90% 篇幅讲第一条腿。

#### 问："单云双 Hub"和"双云双 Hub"里的"云"到底指什么？用什么配置能判断？

"云"指一个 DMVPN overlay 逻辑网络。判断依据是隧道接口数量、overlay 网段、`ip nhrp network-id` 与 `tunnel key`：单云 = 所有设备只有一个隧道接口、同一个 overlay 网段、同一个 network-id；双云 = 每个设备有两个隧道接口、两个 overlay 网段、两个 network-id。

**为什么：** 实验一所有设备只有 Tunnel0（10.1.123.0/24，network-id 123）；实验二 Hub-1 只有 Tunnel0、Hub-2 只有 Tunnel1、Spoke 有 Tunnel0 和 Tunnel1（10.1.123.0/24 与 10.1.234.0/24）。

#### 问："单传输"和"双传输"的区别是什么？双传输一定意味着双云吗？

传输指底层运营商网络。单传输 = 只有一个运营商；双传输 = 有两个不同的运营商（课堂手绘图标注 CT 电信与 CU 联通）。双传输**不必然**等于双云，但在经典 DMVPN 实现里两者总是同时出现，因为一个隧道接口只有一个 `tunnel source`、只能属于一个传输 VRF。

**为什么：** 这就是课堂没有列出"单云双 Hub + 双传输"的原因：一条隧道无法同时从两条运营商链路发起。要用双传输，就必须起两条隧道，也就形成了两个云。

#### 问：实验二里 R2 的两个物理口分别属于什么？为什么要这样设计？

Gi0/0（61.128.1.2，电信）属于 `vrf ISP1`，Gi0/1（61.128.2.2，联通）属于 `vrf ISP2`。这样两条运营商链路在路由层面彻底隔离，各自有一条独立的默认路由，不会互相干扰。

**为什么：** 这叫 front-door VRF（FVRF）。如果两条链路都放在全局路由表，两条默认路由会互相抢占/负载分担，隧道封装时选错出口，而且 IKE 协商也无法区分是哪条链路来的。

#### 问：实验一的 ISP 拓扑图有什么不合理之处？正确做法是什么？

ISP 的 Ge0/0 与 Ge0/3 都标注 `.10` 且同属 VLAN 202（202.100.1.0/24）：同一台路由器两个三层接口不能配同一个地址，也不应落在同一网段。

**为什么：** 正确做法是让 R1 与 R4 共同接入同一个二层广播域：ISP 只用一个接口（或 VLAN 202 子接口）接一台交换机，R1、R4 都接这台交换机；或者把两个接口改成 .10 与 .11 并用子接口隔离。

#### 问：这份笔记的 28 页里，有多少页有教学内容？p07–p11 是什么性质的内容？

只有 p01–p11 共 11 页有内容，p12–p28 是空白尾页（只有水印与页脚）。p07 下半页到 p11 是**跨讲补充**：Remote Access 认证、IKEv1 两阶段报文、IKEv2 四个包与完整配置、Smart Default。

**为什么：** 本笔记第 11–13 章专门讲这部分，并在章首标注来源，避免把它误当成本讲主线。

## 01 DMVPN 基础回顾：mGRE、NHRP 与三个阶段

> **本章目标**
>
> 把本讲所有配置都依赖的四个零件补齐：mGRE 隧道、NHRP 地址解析、IPSec 隧道保护、overlay 动态路由；搞清 DMVPN 三个阶段的差别，尤其是 `ip nhrp redirect` 与 `ip nhrp shortcut` 到底在谁身上、解决什么问题。

> **为什么要有这一章**
>
> 本讲的课堂笔记默认你已经学过单 Hub DMVPN，所以直接给了双 Hub 的配置。但笔记里**没有解释任何一条 NHRP 命令**，而 `ip nhrp nhs … nbma … multicast`、`ip nhrp redirect`、`ip nhrp shortcut` 恰恰是本讲配置的核心。本章是补全，不是重复；单 Hub DMVPN 的完整入门请参考同系列 IPSec-2 笔记。

### 1.1 为什么需要 DMVPN （补全）

先看不用 DMVPN 时会怎样。假设总部 1 台 Hub、100 个分支，经典的"GRE over IPSec"做法是：Hub 上配 100 个隧道接口，每个分支配 1 个点对点 GRE 隧道，再配 100 条 Crypto Map + 100 条感兴趣流 ACL。于是：

-   Hub 上的配置量随分支数**线性增长**，每加一个分支都要改 Hub；
-   分支之间要互通，就必须再配 `100 × 99 / 2` 条静态隧道，配置量变成平方级；
-   分支用动态公网地址（PPPoE、DHCP）时，Hub 根本没法写死对端地址。

DMVPN 用三招把这个问题解决掉：

**表 1-1　DMVPN 的四个零件与各自解决的问题**

| 零件 | 解决的问题 | 关键命令 |
| --- | --- | --- |
| **mGRE**（multipoint GRE） | 一个隧道接口连多个对端，Hub 配置量不再随分支数增长 | `tunnel mode gre multipoint` |
| **NHRP**（Next Hop Resolution Protocol） | 把"隧道地址"解析成"公网地址"，分支可用动态地址 | `ip nhrp nhs`、`ip nhrp map` |
| **IPSec 隧道保护** | 加密 GRE 流量，且不为每个对端单独写感兴趣流 | `tunnel protection ipsec profile` |
| **overlay 动态路由** | 分支之间自动互相学习网段，Spoke-to-Spoke 才能真正建立 | `router eigrp` / `router ospf` / `router bgp` |

NHRP 的标准文档是 **RFC 2332**，它本身是 NBMA 网络（ATM、帧中继）上的地址解析协议，DMVPN 借用了它：把"隧道接口地址"当作需要解析的协议地址，把"公网接口地址"当作 NBMA 地址。

### 1.2 mGRE 到底是什么 （补全）

普通 GRE 是**点对点**隧道：`tunnel destination` 必须写死，隧道口逻辑上就是一条点到点链路。mGRE 把 `tunnel destination` 去掉，改成"目的地址由 NHRP 动态给出"：

**点对点 GRE 与 mGRE 的差别**

```
! 点对点 GRE：目的地址写死
interface Tunnel0
 tunnel source 202.100.1.1
 tunnel destination 61.128.1.2

! mGRE：没有 tunnel destination，靠 NHRP 解析
interface Tunnel0
 tunnel source 202.100.1.1
 tunnel mode gre multipoint
 ip nhrp network-id 123
```

注意 mGRE 的一个重要特性：**隧道接口没有"对端"这个概念**，它更像一个以太网接口——同一个接口上可以同时有多个邻居，广播/组播需要显式指定往哪几个 NBMA 地址复制。这也是为什么 Hub 上必须写 `ip nhrp map multicast dynamic`（否则路由协议的 Hello 组播无处可去）。

GRE 报文格式（RFC 2784 定义基本头，RFC 2890 增加了 Key 与 Sequence Number 扩展）：

**GRE 头部字段**

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|C|R|K|S|s|Recur|  Flags  | Ver |         Protocol Type         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      Checksum (optional)      |       Offset (optional)       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         Key (optional)                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Sequence Number (optional)                 |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**表 1-2　GRE 头部中与 DMVPN 相关的字段**

| 字段 | 含义 | 在 DMVPN 里的作用 |
| --- | --- | --- |
| `Protocol Type` | 内层协议类型，IPv4 为 `0x0800` | 接收方据此知道解封装后交给谁 |
| `K` 位 + `Key` | RFC 2890 扩展，32 位密钥字段 | 区分同一对源目地址之间的多条隧道——实验二的 `tunnel key 123 / 234` 就是它 |
| `S` 位 + `Sequence Number` | RFC 2890 扩展，报文序号 | 可选，DMVPN 一般不依赖它做排序 |
| `Recur` / `Ver` | 递归封装层数与版本，GRE 为 0 | DMVPN 不使用 |

一条 DMVPN 业务报文在链路上的完整封装层次是（从外到内）：

**DMVPN 报文封装层次（传输模式）**

```
| 外层 IP 头 | ESP 头 | GRE 头 | 内层 IP 头 | 内层 TCP/UDP | 数据 | ESP 尾 | ESP ICV |
             \___________________ IPSec 保护范围 __________________/
\________________________ 传输模式：不新增 IP 头 ________________________/
```

> **为什么用传输模式**
>
> GRE 本身已经把内层报文封装了一层，外层 IP 头就是 underlay 的头。此时 IPSec 只需要保护 GRE 头与内层载荷，用**传输模式**即可；用隧道模式会再多套一层 20 字节的 IP 头，白白浪费带宽、加重 MTU 问题。本讲所有转换集都写了 `mode transport`，正是这个原因。

### 1.3 NHRP：谁在维护"隧道地址 ↔ 公网地址"的映射 （补全）

NHRP 的角色分工很简单：**Hub 是 NHS（Next Hop Server，服务器）**，**Spoke 是 NHC（Next Hop Client，客户端）**。Spoke 开机后做三件事：

1.  向 NHS 发送 **Registration Request**，上报自己的"隧道地址 ↔ NBMA 地址"映射；
2.  NHS 收到后写入自己的 NHRP 数据库，回复 **Registration Reply**（成功码为 0）；
3.  Spoke 周期性重发注册请求（间隔约为 holdtime 的三分之一，IOS 默认 holdtime 为 7200 秒，可用 `ip nhrp holdtime` 调整），NHS 上的映射到期不刷新就失效。

当 Spoke 要发包给另一个 Spoke 的网段时，它不知道对方公网地址，于是：

1.  向 NHS 发 **Resolution Request**，问"隧道地址 10.1.123.3 的 NBMA 地址是多少"；
2.  请求被逐跳转发到目标 Spoke（经过 Hub）；
3.  目标 Spoke 直接给提问者回 **Resolution Reply**（注意：**回复不经过 Hub**），里面带着提问者的 NBMA 地址；
4.  提问者拿到 NBMA 地址后，就可以在同一个 mGRE 接口上直接建立到对方的 GRE/IPSec 隧道。

**表 1-3　NHRP 报文类型（RFC 2332）**

| 类型值 | 报文 | 方向 | 作用 |
| --- | --- | --- | --- |
| 1 | Resolution Request | NHC → NHS → 目标 NHC | 请求解析某个隧道地址对应的 NBMA 地址 |
| 2 | Resolution Reply | 目标 NHC → 请求者 | 直接回复，不经过 Hub |
| 3 | Registration Request | NHC → NHS | Spoke 向 Hub 注册自己的映射 |
| 4 | Registration Reply | NHS → NHC | Hub 确认注册成功或失败 |
| 5 / 6 | Purge Request / Reply | NHS ↔ NHC | Hub 通知 Spoke 删除某条映射（例如对方已下线） |
| 7 | Error Indication | 任意 | 出错时返回错误码 |

映射信息放在 NHRP 报文的 **CIE**（Client Information Entry，客户端信息条目）里，主要字段包括：协议类型、前缀长度、NBMA 地址、协议地址（即隧道地址）、存活时间（TTL）。Phase 3 的 redirect 之所以有用，正是因为 Hub 可以在 CIE 里把"下一跳应该去找谁"直接告诉 Spoke。

**表 1-4　NHRP 常用命令速查**

| 命令 | 配在谁身上 | 作用 |
| --- | --- | --- |
| `ip nhrp network-id <id>` | 所有设备 | 在接口上启用 NHRP，并标识属于哪个 DMVPN 网络；**同一个云的设备必须一致** |
| `ip nhrp nhs <隧道地址> [nbma <公网地址>] [multicast]` | Spoke（以及实验一的双 Hub） | 指定 NHS；带 `nbma` 时同时生成静态映射，带 `multicast` 时把组播映射到该 NHS |
| `ip nhrp map <隧道地址> <公网地址>` | Spoke | 手工写一条静态映射（Hub、静态对端） |
| `ip nhrp map multicast dynamic` | Hub | 把组播动态复制给所有已注册的 Spoke（路由协议 Hello 靠它） |
| `ip nhrp map multicast <公网地址>` | Spoke | 把组播固定送到某个 NBMA 地址（通常是 Hub） |
| `ip nhrp redirect` | Hub | Phase 2/3：告诉 Spoke"有比经过我更好的路径" |
| `ip nhrp shortcut` | Spoke | Phase 3：收到 redirect 后向对方发起解析并改写 CEF 表项 |
| `ip nhrp authentication <字符串>` | 可选 | 同一个云内所有设备必须一致，否则注册失败 |
| `ip nhrp holdtime <秒>` | 可选 | 映射条目存活时间，默认 7200 秒 |

> **本讲配置的关键写法**
>
> 本讲所有设备都**没有写 `ip nhrp map`**，却能正常注册，原因就在 `ip nhrp nhs <隧道地址> nbma <公网地址> multicast` 这一行：`nbma` 参数等于替你写了静态映射，`multicast` 参数等于替你写了 `ip nhrp map multicast <公网地址>`。一句话：**一行命令打包三件事**。对照 Cisco 官方文档里另一种写法（`ip nhrp map` + `ip nhrp map multicast` + `ip nhrp nhs` 三行），效果完全相同。

### 1.4 DMVPN 三个阶段：差别在 Spoke-to-Spoke （补全）

DMVPN 按"Spoke 之间怎么直接通信"分成三个阶段，配置差别很小，但**路由要求**差别很大：

**表 1-5　DMVPN 三个阶段对比**

| 维度 | Phase 1 | Phase 2 | Phase 3 |
| --- | --- | --- | --- |
| Spoke 隧道类型 | 点对点 GRE（只连 Hub） | mGRE | mGRE |
| Spoke-to-Spoke | 不支持，流量必须绕 Hub | 支持，动态建立 | 支持，动态建立且全程 CEF 转发 |
| Hub 关键命令 | 无 | `ip nhrp redirect` | `ip nhrp redirect` |
| Spoke 关键命令 | 无 | 无（靠 NHRP 解析） | `ip nhrp shortcut` |
| overlay 路由要求 | 普通 | Hub **不能改写下一跳**（EIGRP 要 `no ip next-hop-self`），Spoke 必须学到对端 Spoke 的明细路由 | 路由可以继续以 Hub 为下一跳，NHRP shortcut 负责改写 CEF；**Hub 上可以汇总** |
| 首包处理 | — | 首包进程交换（CEF 邻接处于 glean 状态） | 首包即可 CEF 转发 |
| 规模 | 小 | 中 | 大（推荐） |

本讲的配置是 **Phase 3**：Hub 上有 `ip nhrp redirect`，Spoke 上有 `ip nhrp shortcut`。Phase 3 的完整流量过程（按 Cisco 官方文档）如下，务必能复述：

1.  Spoke-1 要访问 Spoke-2 的网段，查路由表，下一跳是 Hub，于是把报文发给 Hub。
2.  Hub 把报文转发给 Spoke-2，**同时**向 Spoke-1 发一条 **NHRP Redirect**，内容是"去 Spoke-2 有更好的路径"，并带上 Spoke-2 的隧道地址。
3.  Spoke-1 收到 redirect 后，向 NHS 发出针对 Spoke-2 隧道地址的 **NHRP Resolution Request**；该请求按路由表逐跳转发到 Spoke-2（经过 Hub）。
4.  Spoke-2 收到请求后，**直接**给 Spoke-1 回 Resolution Reply（**回复不经过 Hub**），其中包含 Spoke-1 的 NBMA 地址。
5.  Spoke-1 拿到 Spoke-2 的 NBMA 地址后，**改写该目的前缀的 CEF 表项**——这一步就叫 **NHRP Shortcut**。
6.  此后流量直接走 Spoke-1 → Spoke-2 的动态 GRE/IPSec 隧道；流量停止一段时间后隧道拆除。

> **一句话记住 redirect 与 shortcut**
>
> `ip nhrp redirect` 在 **Hub** 上，作用是"告诉 Spoke 有更好的路"；`ip nhrp shortcut` 在 **Spoke** 上，作用是"把这条更好的路装进 FIB/CEF"。缺任何一边，Phase 3 都不成立；`show dmvpn` 里 Hub 不写 redirect 就永远不会有 Spoke-to-Spoke 动态条目。

> **易错点**
>
> Phase 3 允许 Hub 上做路由汇总（`ip summary-address eigrp`、OSPF area range、BGP aggregate），因为 Spoke 的数据面由 NHRP shortcut 接管；但 Phase 2 **不能**汇总，否则 Spoke 拿到的是汇总路由、下一跳是 Hub，shortcut 无法改写到具体的 Spoke。这是很多人配 Phase 3 时踩的坑：汇总配上了，Spoke-to-Spoke 却不通。

### 1.5 IPSec 隧道保护：为什么不用 Crypto Map （补全）

传统站点到站点 VPN 用 Crypto Map，需要：感兴趣流 ACL + `set peer` + 转换集 + 出接口调用。DMVPN 里对端是动态的、NHRP 解析出来的地址不断变化，用 ACL 写死感兴趣流根本行不通。于是改用 **IPSec Profile + tunnel protection**：

**IPSec Profile 与隧道保护**

```
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS
! 可选：set ikev2-profile IKEV2-P / set isakmp-profile / set pfs group2 / set security-association lifetime

interface Tunnel0
 tunnel protection ipsec profile IPSEC-P
```

**表 1-6　Crypto Map 与 tunnel protection 对比**

| 维度 | Crypto Map | tunnel protection（IPSec Profile） |
| --- | --- | --- |
| 感兴趣流 | 必须写 ACL | 不需要，保护整个隧道接口的流量 |
| 对端地址 | 必须 `set peer` 写死 | 由 NHRP 动态触发，自动为每个对端建 SA |
| 调用位置 | 物理出接口 | 隧道接口 |
| 典型场景 | 站点到站点、Remote Access | DMVPN、FlexVPN、GETVPN |
| 封装模式 | 隧道模式 | 一般传输模式（GRE 已提供外层 IP 头） |

IPSec Profile 里如果没有 `set ikev2-profile` 或 `set isakmp-profile`，IOS 就使用**全局默认的 ISAKMP 配置**（也就是 `crypto isakmp policy` + `crypto isakmp key`）。本讲实验一、实验二正是这样：只有全局策略，没有 profile。这在第 13 章讲 IKEv2 时会形成对比。

### 1.6 overlay 动态路由：课堂完全没写，但必须配 （补全）

课堂笔记只给了隧道与 NHRP 配置，**没有任何一行路由协议配置**。但没有 overlay 路由，Spoke 就不知道其他分支的网段，双 Hub 也没有意义。DMVPN 上最常用的三种选择与各自的坑：

**表 1-7　overlay 路由协议选型与必须改的配置**

| 协议 | Hub 上必须做 | Spoke 上建议 | 说明 |
| --- | --- | --- | --- |
| EIGRP | `no ip split-horizon eigrp <AS>`（否则 Spoke 学不到其他 Spoke 的路由）；Phase 2 还要 `no ip next-hop-self eigrp <AS>` | `eigrp stub connected summary`，减小查询范围 | 最常见；Hub 可做汇总（Phase 3） |
| OSPF | 隧道口改 `ip ospf network broadcast`，Hub 设 `ip ospf priority 255` 抢 DR | `ip ospf network broadcast` + `ip ospf priority 0`（不当 DR） | mGRE 不适合默认的 NBMA 网络类型，必须改；Hello/Dead 计时器可适当调大 |
| BGP | 做 Route Reflector：`neighbor x route-reflector-client`；iBGP 场景配 `neighbor x update-source Tunnel0` | 只与 Hub 建邻居，不与其它 Spoke 建 | 规模最大时的首选，路由策略最灵活 |

> **为什么 Hub 上必须关掉水平分割**
>
> 路由协议的水平分割规则是"从哪个接口学到的路由，不再从同一个接口发出去"。DMVPN 里所有 Spoke 都挂在 Hub 的**同一个** mGRE 接口上，于是 Spoke-1 学到的路由永远不会被 Hub 转告 Spoke-2——全网路由直接断掉。EIGRP 用 `no ip split-horizon eigrp` 解决；OSPF 用 `ip ospf network broadcast`（Hub 作为 DR 负责把 LSA 泛洪给其他 Spoke）解决；BGP 用路由反射器解决。**这是 DMVPN 排错里最高频的一条**。

另外两个与 overlay 路由相关、课堂上没提但很实用的点：

-   隧道接口的 MTU 与 MSS：GRE + IPSec 会增加 40～60 字节开销，大包会被分片或丢弃。常见做法是 `ip mtu 1400` + `ip tcp adjust-mss 1360`（具体数值按实际封装计算，以设备实际输出为准）。
-   隧道接口默认会发送 ICMP Redirect，DMVPN 里应关闭：`no ip redirects`（官方 Phase 3 示例里有这一行）。

本章小结

1.  DMVPN = mGRE（一个接口连多个对端）+ NHRP（隧道地址解析成公网地址）+ IPSec Profile（动态加密）+ overlay 动态路由。
2.  NHRP：Spoke 向 Hub 注册（Registration），Spoke 之间靠解析（Resolution）建立动态隧道；**解析回复不经过 Hub**。
3.  `ip nhrp nhs <隧道地址> nbma <公网地址> multicast` 一行等于"指定 NHS + 静态映射 + 组播映射"，所以本讲不需要写 `ip nhrp map`。
4.  Phase 3 的核心是 Hub 的 `ip nhrp redirect` 与 Spoke 的 `ip nhrp shortcut`：前者发通知，后者改写 CEF 表项。
5.  Phase 3 允许 Hub 汇总，Phase 2 不允许（Phase 2 要求 Spoke 学到对端明细路由且 Hub 不能改写下一跳）。
6.  overlay 路由必须在 Hub 上关水平分割（EIGRP）/ 改网络类型（OSPF）/ 做路由反射（BGP），否则分支之间互相看不见。
7.  DMVPN 用 `tunnel protection` + 传输模式：GRE 已提供外层 IP 头，IPSec 不必再套一层。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：mGRE 与普通 GRE 隧道最大的差别是什么？

普通 GRE 是点对点隧道，必须写 `tunnel destination`；mGRE 去掉目的地址，改由 NHRP 动态解析，因此一个隧道接口可以同时连接多个对端，Hub 的配置量不再随分支数增长。

**为什么：** mGRE 接口没有"对端"概念，行为更像一个以太网接口，组播/广播需要显式指定往哪些 NBMA 地址复制。

#### 问：Spoke 为什么要向 Hub 注册？注册的是什么信息？

Spoke 向 Hub（NHS）发送 Registration Request，上报自己的"隧道地址 ↔ NBMA（公网）地址"映射；Hub 存入 NHRP 数据库并回复 Registration Reply。

**为什么：** 有了这张表，其他 Spoke 才能通过 Hub 查到某个隧道地址对应的公网地址，从而建立 Spoke-to-Spoke 动态隧道。注册是周期性的，映射有存活时间（默认 holdtime 7200 秒）。

#### 问：NHRP 解析请求与解析回复分别走什么路径？

解析请求（Resolution Request）由提问的 Spoke 发给 NHS，按路由表逐跳转发到目标 Spoke，**经过 Hub**；解析回复（Resolution Reply）由目标 Spoke **直接**回给提问者，**不经过 Hub**。

**为什么：** 回复里带着提问者的 NBMA 地址，目标 Spoke 借此直接建立双向隧道并触发 IPSec 协商。

#### 问：`ip nhrp redirect` 和 `ip nhrp shortcut` 分别配在谁身上？各做什么？

`ip nhrp redirect` 配在 Hub 上：当 Hub 转发 Spoke-1 到 Spoke-2 的报文时，顺便告诉 Spoke-1"有更好的路径"，并给出 Spoke-2 的隧道地址。`ip nhrp shortcut` 配在 Spoke 上：Spoke 收到 redirect 后向对方发起解析，并把结果装进 FIB/CEF（改写表项）。

**为什么：** 两者是 Phase 3 的必备条件，缺一则只有 Hub-and-Spoke 转发，没有 Spoke-to-Spoke 直连。

#### 问：为什么 Hub 上必须写 `ip nhrp map multicast dynamic`？

mGRE 接口是多点接口，组播/广播没有默认去处。Hub 需要把路由协议的 Hello（EIGRP/OSPF 的组播）复制给所有动态注册的 Spoke，所以必须用 `dynamic` 让 NHRP 自动为每个注册上来的 Spoke 建立组播映射。

**为什么：** Spoke 侧通常不需要 dynamic：Spoke 的组播只要往 Hub 送（用 `ip nhrp map multicast <Hub 的公网地址>`，或本讲写法里的 `nhs … multicast`）。

#### 问：本讲的转换集为什么用传输模式而不是隧道模式？

因为 GRE 已经提供了外层 IP 头（underlay 地址），IPSec 只需保护 GRE 头与内层载荷。用传输模式不再新增 20 字节 IP 头，节省带宽、减轻 MTU/分片问题。

**为什么：** 隧道模式适合"IPSec 自己就是隧道"的场景（如 Crypto Map 站点到站点）。DMVPN 里隧道由 GRE 负责，IPSec 只负责加密。

#### 问：为什么 Hub 上跑 EIGRP 时必须关掉水平分割？不关会怎样？

所有 Spoke 都挂在 Hub 的同一个 mGRE 接口上，水平分割会导致"从该接口学到的路由不再从该接口发出"，于是 Spoke-1 的网段永远不会被 Hub 告诉 Spoke-2，全网分支互相不可见。

**为什么：** 对应的 OSPF 解法是把隧道口改成 `ip ospf network broadcast` 并让 Hub 当 DR；BGP 的解法是路由反射器。

## 02 实验一设计：单云双 Hub 的原理与 NHRP 邻居关系

> **本章目标**
>
> 读懂 p03 的实验拓扑，说清"单云双 Hub"到底冗余了什么、两台 Hub 为什么要互指 NHS、Spoke 与 Hub 之间形成怎样的 NHRP 邻居矩阵，以及 Hub 挂掉后网络如何收敛。

### 2.1 拓扑解读：谁连谁、数据怎么走 （课堂笔记 P3）

p03 上半页是一张软件绘制的拓扑图：顶部 **Headquarter** 框里两台路由器 R1 与 R4（各自的 Loopback 是 `10.1.1.1/24` 与 `10.1.4.4/24`），中间一朵 **Internet** 云里只有一台 ISP 路由器，底部左右两个框是 **Branch 1**（R2，Loopback `10.1.2.2/24`）与 **Branch 2**（R3，Loopback `10.1.3.3/24`）。橙色虚线是 DMVPN 隧道。

**图 2-1　实验一拓扑重绘（单云双 Hub + 单传输）**

```mermaid
flowchart LR
  subgraph HQ["Headquarter"]
    R1["R1 Hub-1<br/>Ge0/0 202.100.1.1<br/>Tu0 10.1.123.1"]
    R4["R4 Hub-2<br/>Ge0/0 202.100.1.4<br/>Tu0 10.1.123.4"]
  end
  ISP["ISP 路由器<br/>VLAN 202 202.100.1.0/24<br/>VLAN 61 61.128.1.0/24<br/>VLAN 172 172.9.1.0/24"]
  subgraph B1["Branch 1"]
    R2["R2 Spoke-1<br/>Ge0/0 61.128.1.2<br/>Tu0 10.1.123.2"]
  end
  subgraph B2["Branch 2"]
    R3["R3 Spoke-2<br/>Ge0/0 172.9.1.3<br/>Tu0 10.1.123.3"]
  end
  R1 --- ISP
  R4 --- ISP
  ISP --- R2
  ISP --- R3
```

所有设备只有一个隧道接口 Tunnel0，overlay 网段都是 `10.1.123.0/24`，NHRP network-id 都是 123——这就是"单云"。两台 Hub 接在同一个运营商网段 `202.100.1.0/24`——这就是"单传输"。

数据怎么走，分三种情况：

-   **Spoke → 本地网段**：普通路由转发，不进隧道。
-   **Spoke → Hub 侧网段（10.1.1.0/24、10.1.4.0/24）**：封装进 GRE/IPSec，送到其中一台 Hub（由路由度量决定选哪台）。
-   **Spoke → 另一个 Spoke 的网段**：第一包先发给 Hub（路由下一跳是 Hub），Hub 转发并回 NHRP Redirect，之后 Spoke 之间直接建立动态隧道（Phase 3）。

> **怎么区分"通信点"与"加密点"**
>
> Loopback 地址（10.1.1.1、10.1.2.2 等）是**通信点**——真正产生业务流量的网段；物理口地址（202.100.1.1、61.128.1.2 等）是**加密点**——GRE/IPSec 封装与解封装发生的地方；隧道口地址（10.1.123.x）是 overlay 的"下一跳"。这与 IPSec-1 笔记里的四句路由原则完全一致：加密点之间要可达、加密点要有到对端通信点的路由、通信点之间要可达。

### 2.2 单云双 Hub 到底冗余了什么 （补全）

课堂上写"Hub 冗余：新增 Hub（双 Hub）"，但没有解释冗余的**范围**。把故障对象拆开看就清楚了：

**表 2-1　单云双 Hub 的故障对象与后果**

| 故障对象 | 是否被冗余 | 后果 | 恢复方式 |
| --- | --- | --- | --- |
| Hub-1 设备宕机 / 掉电 | **是** | Spoke 仍可向 Hub-2 注册，业务继续 | NHRP 注册超时后重新向 Hub-2 注册；overlay 路由收敛到 Hub-2 |
| Hub-1 的 Tunnel0 接口 down | **是** | 同上 | 同上 |
| Hub-1 的物理口 Ge0/0 断 | **是**（只要两台 Hub 不共用同一根物理链路） | 同上 | 同上 |
| 运营商 202.100.1.0/24 整段故障 | **否** | 两台 Hub 同时失联，全网中断 | 需要实验二的双传输才能解决 |
| Spoke 自己的物理链路断 | **否** | 该分支孤立 | 需要 Spoke 冗余（第 10 章） |
| overlay 网段配错（如 network-id 不一致） | 否 | 两个 Hub 分裂成两个云 | 配置修正 |

结论：**单云双 Hub 只解决"Hub 设备"这个单点，不解决运营商单点**。这也是课堂在 p01 之后紧接着画"双传输"拓扑的原因——单云双 Hub 是第一步，双云双 Hub + 双传输才是完整答案。

### 2.3 两台 Hub 为什么要互指 NHS （课堂笔记 P3）

p03 的 R1 与 R4 配置里各有一行被讲师用红笔标注的"指向另外一个 Hub 为 NHS"：

**双 Hub 互指 NHS（课堂笔记 P3 原配置）**

```
! R1（Hub-1）
ip nhrp nhs 10.1.123.4 nbma 202.100.1.4 multicast   ! 指向另外一个 Hub 为 NHS

! R4（Hub-2）
ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast   ! 指向另外一个 Hub 为 NHS
```

这一行让 Hub 同时扮演两个角色：**对 Spoke 而言它是 NHS（服务器）**，**对另一台 Hub 而言它是 NHC（客户端）**。带来的三个效果：

1.  **互相注册**：Hub-1 会向 Hub-2 注册自己的"10.1.123.1 ↔ 202.100.1.1"，Hub-2 也向 Hub-1 注册。于是两台 Hub 的 NHRP 数据库里都有对方的位置，Spoke-to-Spoke 的解析请求在两台 Hub 之间可以互相转发。
2.  **建立 overlay 路由邻居**：两台 Hub 的隧道口同在 `10.1.123.0/24`，配上路由协议后天然可以建邻居。Hub 之间的路由邻居是**双 Hub 设计的关键**——它让两台 Hub 的路由表互为备份，某台 Hub 挂掉时另一台能立刻接管。
3.  **组播可达**：`multicast` 参数让 Hub 的路由协议 Hello 能送到对方，否则两台 Hub 之间建不起 EIGRP/OSPF 邻居。

> **易错点**
>
> 很多人在双 Hub 时只给 Spoke 配两个 NHS，忘了让**两台 Hub 互指**。结果是：两台 Hub 各自维护一份 NHRP 数据库，但彼此不知道对方的存在，Spoke-1 注册在 Hub-1、Spoke-2 注册在 Hub-2 时，Spoke 之间**解析不到对方**（因为解析请求到 Hub-1 后，Hub-1 的数据库里没有 Spoke-2），Spoke-to-Spoke 彻底不通，只能靠 Hub 之间互相转发数据。

### 2.4 NHRP 邻居矩阵：谁注册到谁 （补全）

把实验一里所有的 NHRP 关系列成矩阵，配置时就有了检查表：

**表 2-2　实验一的 NHRP 注册关系**

| 设备 | 角色 | 配置了几条 `ip nhrp nhs` | 向谁注册 | 注册内容 |
| --- | --- | --- | --- | --- |
| R1（Hub-1） | NHS + 对方 Hub 的 NHC | 1 条（指向 R4） | R4 | 10.1.123.1 ↔ 202.100.1.1 |
| R4（Hub-2） | NHS + 对方 Hub 的 NHC | 1 条（指向 R1） | R1 | 10.1.123.4 ↔ 202.100.1.4 |
| R2（Spoke-1） | NHC | 2 条（指向 R1、R4） | R1 与 R4 | 10.1.123.2 ↔ 61.128.1.2 |
| R3（Spoke-2） | NHC | 2 条（指向 R1、R4） | R1 与 R4 | 10.1.123.3 ↔ 172.9.1.3 |

注册完成后，理想状态下：

-   R1 的 NHRP 数据库里有 3 条动态条目（R2、R3、R4）；R4 的数据库里同样有 3 条（R2、R3、R1）。
-   R2 与 R3 的数据库里各有一条静态映射（指向 NHS 的那条 `nbma` 参数生成的），加上需要时动态学到的对端 Spoke 条目。

> **实验提示**
>
> 用 `show ip nhrp` 逐台核对上表。**少一条就说明某个 Spoke 没注册上**；如果 R1 上没有 R4 的条目，说明 Hub 互指没生效；如果 R1 上有 R2 却没有 R3，说明 R3 的隧道源、network-id 或密钥有问题。

### 2.5 Hub 失效时网络怎么收敛 （补全）

假设 Hub-1 整机掉电，依次会发生这些事：

1.  **Spoke 的 NHS 状态变化**：R2/R3 上指向 Hub-1 的 NHS 条目从 `RE`（Responding + Expecting replies）变为 `E` 或 `W`，注册请求超时（`req-failed` 计数增加）。
2.  **NHRP 重新注册**：Spoke 继续向 Hub-2 注册（它本来就配了两个 NHS），Hub-2 的数据库里本来就有 R2/R3 的条目。
3.  **IPSec 重建**：Spoke 与 Hub-1 之间的 ISAKMP SA 被清除，与 Hub-2 的 SA 保持不变（因为一直在用）。
4.  **overlay 路由收敛**：如果路由协议在 Hub-1 与 Spoke 之间、Hub-1 与 Hub-2 之间都建了邻居，Hub-1 消失后 Spoke 会通过 Hub-2 学到所有网段；如果路由协议只建在 Spoke 与 Hub-1 之间，那就要等邻居超时（EIGRP 默认 Hold 15 秒、OSPF 默认 Dead 40 秒）才切换。
5.  **业务恢复**：Spoke → 总部、Spoke → Spoke 的流量全部走 Hub-2；Spoke-to-Spoke 的动态隧道如果之前是直连的，可能仍然有效（不依赖 Hub），直到超时。

> **收敛时间的两个关键变量**
>
> ① **NHRP 注册与 NHS 状态机**：默认 holdtime 7200 秒，Spoke 每隔约三分之一重发注册；② **路由协议计时器**：EIGRP/OSPF 的 Hello/Hold 决定了"多久发现邻居没了"。想加快切换，可以调小 Hello/Hold（例如 EIGRP `ip hello-interval eigrp 100 5`、`ip hold-time eigrp 100 15`），但要权衡 CPU 与误判风险，具体数值以设备实际输出与设计要求为准。

### 2.6 课堂没写的部分：overlay 路由怎么配 （补全）

课堂笔记 p03、p04 只给了 crypto 与隧道配置，**一行路由协议都没有**。但没有 overlay 路由，双 Hub 就没有意义（Spoke 不知道该把包发给谁）。单云双 Hub 下的推荐做法：

**实验一 overlay 路由补全示例（EIGRP 方案）**

```
! 两台 Hub 都要配（注意：同一份配置，Hub 之间也会建邻居）
router eigrp 100
 network 10.1.123.0 0.0.0.255
 network 10.1.1.0 0.0.0.255        ! R1 写 10.1.1.0，R4 写 10.1.4.0
interface Tunnel0
 no ip split-horizon eigrp 100      ! 必须：否则 Spoke 之间互相学不到路由
 ! Phase 3 不需要 no ip next-hop-self

! Spoke 侧
router eigrp 100
 network 10.1.123.0 0.0.0.255
 network 10.1.2.0 0.0.0.255
 eigrp stub connected summary      ! 减小查询范围，避免双 Hub 互相查询
```

> **双 Hub + EIGRP 的注意点**
>
> Spoke 同时与两台 Hub 建 EIGRP 邻居，会出现"同一网段从两个邻居学到"的情况，EIGRP 按 metric 选路。由于两台 Hub 都在同一个 overlay 网段、到 Spoke 的开销相同，通常会形成等价多路径（ECMP）。若不希望负载分担，可以在其中一台 Hub 上调大延迟或用 `offset-list` 调整，让它只做备份。

如果用 OSPF，Hub 必须当 DR（`ip ospf priority 255`），Spoke 设 `ip ospf priority 0`，隧道口统一 `ip ospf network broadcast`；两台 Hub 之间也会形成邻居（DR/BDR 选举在同一个广播网段里进行，两台 Hub 会成为 DR 与 BDR）。如果用 BGP，经典做法是 Hub 做路由反射器，Spoke 只与两台 Hub 建 iBGP 邻居，Hub 之间互为客户端。

### 2.7 本实验的三处课堂勘误与配置检查清单

> **课堂示例勘误 1**
>
> R4（Hub-2）的 `tunnel source` 写成了 `202.100.1.1`，与 R1 相同。按拓扑，R4 的物理口是 `202.100.1.4`，应写 `tunnel source 202.100.1.4`（或 `tunnel source GigabitEthernet0/0`）。不改的话，两台 Hub 会用同一个源地址发包，NHRP 注册立刻混乱。**这是本讲最需要先改的一处错误。**

> **课堂示例勘误 2**
>
> 拓扑图里 ISP 的 Ge0/0 与 Ge0/3 都标 `.10` 且同属 VLAN 202（202.100.1.0/24）。同一台路由器两个三层接口不能配同一个地址、也不应落在同一网段。正确做法见第 0.7 节。

> **课堂示例勘误 3**
>
> 课堂没有说明 Spoke 上 `ip nhrp nhs` 的两条命令必须都带 `nbma` 与 `multicast`。漏掉 `nbma` 就得额外写 `ip nhrp map`，漏掉 `multicast` 则路由协议 Hello 送不到 Hub。

**表 2-3　实验一配置检查清单（逐项打勾）**

| 检查项 | Hub-1 / Hub-2 | Spoke-1 / Spoke-2 | 不一致的后果 |
| --- | --- | --- | --- |
| `crypto isakmp policy` 参数 | 相同 | 相同 | 一阶段协商失败，`show crypto isakmp sa` 停在 `MM_NO_STATE` |
| 预共享密钥 | `crypto isakmp key cisco address 0.0.0.0` | 相同 | 报 `sanity check failed` |
| 转换集与模式 | `TS esp-aes esp-sha-hmac` + `mode transport` | 相同 | 二阶段被拒，`phase 2 SA policy not acceptable` |
| `tunnel source` | 各自的物理地址（**不能相同**） | 各自的物理接口 | 注册混乱 / 隧道起不来 |
| overlay 地址 | `10.1.123.1` / `10.1.123.4`，掩码 /24 | `10.1.123.2` / `10.1.123.3` | 同网段才能互通 |
| `ip nhrp network-id` | 123 | 123 | 不同则属于不同云，无法注册 |
| `ip nhrp map multicast dynamic` | **必须** | 不需要 | Hub 缺则路由协议 Hello 无处可去 |
| `ip nhrp nhs … nbma … multicast` | 指向另一台 Hub | 两条，分别指向两台 Hub | 缺则无法注册或解析 |
| `ip nhrp redirect` / `ip nhrp shortcut` | Hub 配 redirect | Spoke 配 shortcut | 缺则没有 Spoke-to-Spoke 直连 |

本章小结

1.  实验一是"单云双 Hub + 单传输"：所有设备只有 Tunnel0（10.1.123.0/24，network-id 123），两台 Hub 同接 `202.100.1.0/24`。
2.  单云双 Hub 只冗余 **Hub 设备**，运营商链路仍是单点——这正是需要双传输的原因。
3.  两台 Hub 必须互指 NHS（`ip nhrp nhs <对方隧道地址> nbma <对方公网地址> multicast`），作用是互相注册、互相建 overlay 邻居、组播可达。
4.  NHRP 邻居矩阵：每台 Hub 上应有 3 条动态条目（两个 Spoke + 另一台 Hub）。
5.  Hub 失效后的收敛顺序：NHS 状态变化 → 向另一台 Hub 重新注册 → IPSec 重建 → overlay 路由收敛 → 业务恢复。
6.  课堂没有给 overlay 路由配置，EIGRP/OSPF/BGP 都要在 Hub 上做相应处理（关水平分割 / 改网络类型 / 路由反射）。
7.  R4 的 `tunnel source` 课堂写错为 `202.100.1.1`，必须改成 `202.100.1.4`。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：单云双 Hub 能解决哪些故障？不能解决哪些？

能解决：Hub 设备宕机、Hub 隧道口或物理口 down（只要两台 Hub 不共用同一根物理链路）。不能解决：运营商网段整体故障、Spoke 自身链路故障、overlay 配置错误导致的云分裂。

**为什么：** 单云双 Hub 的冗余对象只有 Hub 设备。要覆盖运营商单点，必须上双传输（实验二）。

#### 问：两台 Hub 为什么要互相配 `ip nhrp nhs`？不配会怎样？

互指 NHS 让 Hub 同时成为对方 Hub 的 NHC：互相注册映射、互相建立 overlay 路由邻居、组播可达。不配的话两台 Hub 各管各的 NHRP 数据库，Spoke-1 注册在 Hub-1、Spoke-2 注册在 Hub-2 时双方互相解析不到，Spoke-to-Spoke 不通，只能靠 Hub 之间转发数据。

**为什么：** 另外 Hub 之间的路由邻居也是双 Hub 备份的前提：Hub-1 挂了，Hub-2 要有完整路由才能接管。

#### 问：实验一里每台 Hub 的 NHRP 数据库里应该有几条条目？分别是谁？

3 条动态条目：两个 Spoke（R2、R3）加另一台 Hub（R4 或 R1）。

**为什么：** 用 `show ip nhrp` 核对。缺 Spoke 说明该 Spoke 注册失败；缺另一台 Hub 说明互指 NHS 没生效。

#### 问：Hub-1 掉电后，Spoke 侧的收敛过程是什么？

① Spoke 上指向 Hub-1 的 NHS 状态从 `RE` 变为 `E`/`W`，注册请求失败计数增加；② Spoke 继续向 Hub-2 注册（本来就配了两个 NHS）；③ 与 Hub-1 的 ISAKMP/IPSec SA 被清除；④ overlay 路由协议邻居超时后，路由改走 Hub-2；⑤ 业务恢复，Spoke-to-Spoke 直连隧道若已建立则可继续使用。

**为什么：** 收敛时间取决于 NHRP 注册周期与路由协议 Hello/Hold 计时器，不是瞬时的。

#### 问：为什么 Spoke 上要配两条 `ip nhrp nhs`，而每条都要带 `nbma` 和 `multicast`？

两条 NHS 指向两台 Hub，实现 Hub 冗余。`nbma` 等于静态映射（否则要另写 `ip nhrp map`），`multicast` 把路由协议 Hello 的组播送到该 Hub。

**为什么：** 缺任何一项都会表现为"注册不上"或"路由邻居建不起来"，是实验一最常见的两个故障。

#### 问：实验一里 R4 的 `tunnel source` 课堂写成了什么？应该是什么？为什么？

课堂写成 `tunnel source 202.100.1.1`（与 R1 相同），应该写 `tunnel source 202.100.1.4`（或直接写 `tunnel source GigabitEthernet0/0`）。

**为什么：** 两台 Hub 用同一个源地址发包，NHRP 注册与 IPSec 协商都会混乱，Hub-2 实际上无法与 Spoke 建立正确的隧道。

## 03 实验一配置：Hub 侧逐行解读

> **本章目标**
>
> 把 p03 的 Hub 配置（ISAKMP、预共享密钥、转换集、IPSec Profile、Tunnel0）每一行都讲清楚：它是什么、默认值是什么、不写会怎样；并给出修正后的完整 Hub 配置与 ISP 侧配置。

### 3.1 课堂原始配置全文 （课堂笔记 P3）

p03 下半页左右两栏分别是 R1（Hub-1）与 R4（Hub-2）的配置。R4 与 R1 只有三处不同（`tunnel source`、`ip address`、`ip nhrp nhs` 指向）。下面是 R1 的原文：

**R1（Hub-1）课堂原始配置**

```
crypto isakmp policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2
crypto isakmp key cisco address 0.0.0.0
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS
interface Tunnel0
 tunnel source 202.100.1.1
 tunnel mode gre multipoint
 tunnel protection ipsec profile IPSEC-P
 ip address 10.1.123.1 255.255.255.0
 ip nhrp network-id 123
 ip nhrp map multicast dynamic
 ip nhrp nhs 10.1.123.4 nbma 202.100.1.4 multicast   ! 指向另外一个 Hub 为 NHS
 ip nhrp redirect
```

### 3.2 crypto 部分逐行解读

**`crypto isakmp policy 10`**：定义 IKEv1 一阶段的策略，`10` 是优先级（数字越小越优先）。两端的策略**不需要完全相同**，只要存在一组参数完全一致的策略即可协商成功（双方各自按优先级遍历自己的策略列表）。

**表 3-1　ISAKMP 策略参数：本讲取值与 IOS 默认值**

| 参数 | 本讲取值 | 不写时的默认值 | 说明 |
| --- | --- | --- | --- |
| `authentication` | `pre-share` | `rsa-sig`（数字签名） | 预共享密钥认证；默认是证书/签名，所以**必须显式改** |
| `encryption` | `aes`（AES-128） | `des` | 默认 DES 已被淘汰，生产环境不要用 |
| `hash` | `sha`（SHA-1） | `sha` | 用于一阶段完整性与 PRF |
| `group` | `2`（1024 bit DH） | `1`（768 bit） | DH 组越大越安全、越慢；现代建议 group 14 及以上 |
| `lifetime` | 未写 | `86400` 秒（1 天） | 一阶段 SA 生存期，双方不一致时取较小值 |

> **为什么优先级 10 之外还有"默认策略 65535"**
>
> IOS 内置一条优先级 65535 的默认策略（DES / SHA / DH group 1 / rsa-sig / 86400 秒）。如果对端发来的提案与本端所有自定义策略都不匹配，路由器会尝试这条默认策略；仍不匹配则回 `atts not acceptable`，一阶段失败。所以**只写 `authentication pre-share` 而不写 encryption 的策略，实际生效的是 DES + SHA + group 1**——很多"能通但很弱"的 VPN 就是这么来的。

**`crypto isakmp key cisco address 0.0.0.0`**：预共享密钥，`address 0.0.0.0` 表示**匹配任意对端地址**。这是实验里的偷懒写法：DMVPN 的对端是动态的，写死地址不可行，所以用通配。生产环境建议配合 `crypto isakmp key … address x.x.x.x` 逐个指定，或改用证书；至少要保证密钥足够强。

**`crypto ipsec transform-set TS esp-aes esp-sha-hmac` + `mode transport`**：定义二阶段（IPSec SA）使用的封装与算法。`esp-aes` 是 ESP + AES（128 bit），`esp-sha-hmac` 是 SHA-1 的 HMAC 完整性校验。`mode transport` 前面第 1.2 节解释过：GRE 已提供外层 IP 头，传输模式省一层头。

**`crypto ipsec profile IPSEC-P` + `set transform-set TS`**：把转换集打包成一个 Profile，供 `tunnel protection` 调用。因为没有写 `set isakmp-profile`，所以一阶段使用全局的 ISAKMP 策略与密钥。

### 3.3 Tunnel0 部分逐行解读

**表 3-2　Hub 侧 Tunnel0 每条命令的作用**

| 命令 | 作用 | 不写会怎样 |
| --- | --- | --- |
| `tunnel source 202.100.1.1` | 指定隧道源地址（即 NBMA 地址）。也可以写接口名 `GigabitEthernet0/0`，用接口名更稳妥（地址变了不用改配置） | 隧道无法建立 |
| `tunnel mode gre multipoint` | 启用 mGRE，允许一个接口连多个对端 | 默认是点对点 GRE，必须写 `tunnel destination`，动态 Spoke 全部不通 |
| `tunnel protection ipsec profile IPSEC-P` | 给隧道加 IPSec 保护，动态为每个对端建 SA | 流量明文传输；也没有感兴趣流 ACL 的负担 |
| `ip address 10.1.123.1 255.255.255.0` | overlay 地址，必须与所有 Spoke 同网段 | 无法互通 |
| `ip nhrp network-id 123` | 启用 NHRP 并标识网络；同一个云必须一致 | NHRP 不工作，Spoke 注册不上 |
| `ip nhrp map multicast dynamic` | 把组播动态复制给所有注册的 Spoke | 路由协议 Hello 送不出去，Hub 与 Spoke 建不起邻居 |
| `ip nhrp nhs 10.1.123.4 nbma 202.100.1.4 multicast` | 把另一台 Hub 当作自己的 NHS（Hub 同时也是 NHC） | 两台 Hub 互不认知，Spoke-to-Spoke 解析失败 |
| `ip nhrp redirect` | Phase 3：转发 Spoke 间流量时告诉源 Spoke"有更好的路" | 只有 Hub-and-Spoke，没有 Spoke-to-Spoke 直连 |

**图 3-1　NHRP 注册、解析与 shortcut 的完整流程**

```mermaid
sequenceDiagram
  participant S1 as Spoke-1
  participant H as Hub
  participant S2 as Spoke-2
  S1->>H: Registration Request 上报 10.1.123.2 到 61.128.1.2
  H-->>S1: Registration Reply 注册成功
  S2->>H: Registration Request 上报 10.1.123.3 到 172.9.1.3
  H-->>S2: Registration Reply 注册成功
  S1->>H: 首包去往 Spoke-2 网段 下一跳是 Hub
  H->>S2: 转发首包
  H-->>S1: NHRP Redirect 有更优路径 目标 10.1.123.3
  S1->>H: Resolution Request 查询 10.1.123.3 的 NBMA
  H->>S2: 逐跳转发解析请求
  S2-->>S1: Resolution Reply 直接回复 不经过 Hub
  S1->>S2: 动态 GRE 加 IPSec 隧道 建立并转发
```

前四步是开机后的注册；中间四步是 Phase 3 的触发过程；最后一步是 Spoke-to-Spoke 直连。注意 Resolution Reply 是 Spoke-2 **直接**回给 Spoke-1 的。

### 3.4 R4（Hub-2）与 R1 的差异，以及必须改的错误

> **课堂示例勘误**
>
> 课堂 R4 配置里写的是 `tunnel source 202.100.1.1`，与 R1 完全相同。按拓扑，R4 的物理口是 `202.100.1.4`，应改为 `tunnel source 202.100.1.4`。这是本讲最关键的一处错误：不改的话两台 Hub 使用同一个 NBMA 源地址，Spoke 的注册请求无法区分，NHRP 数据库与 IPSec SA 都会错乱。

**表 3-3　R1 与 R4 配置差异对照**

| 配置项 | R1（Hub-1） | R4（Hub-2） | 说明 |
| --- | --- | --- | --- |
| `tunnel source` | `202.100.1.1` | **`202.100.1.4`**（课堂误写为 202.100.1.1） | 必须各不相同 |
| `ip address` | `10.1.123.1` | `10.1.123.4` | 同网段不同主机 |
| `ip nhrp nhs` | 指向 `10.1.123.4` / `202.100.1.4` | 指向 `10.1.123.1` / `202.100.1.1` | 互指 |
| 其余（crypto、network-id、multicast dynamic、redirect） | 相同 | 相同 | 同一个云必须一致 |

### 3.5 课堂没写、但 Hub 上必须补的配置 （补全）

把 p03 的配置直接敲进设备，**隧道能起来、NHRP 能注册，但分支之间互相 ping 不通**——因为没有 overlay 路由，也没有调 MTU。补齐下面三块：

**Hub 侧补全配置（以 R1 为例，R4 只需换网段）**

```
! ① overlay 路由：EIGRP 方案（OSPF / BGP 见第 1.6 节）
router eigrp 100
 network 10.1.123.0 0.0.0.255
 network 10.1.1.0 0.0.0.255
interface Tunnel0
 no ip split-horizon eigrp 100        ! 必须：否则 Spoke 之间互相学不到路由
 no ip redirects                     ! 建议：mGRE 上不要发 ICMP Redirect
 ip mtu 1400                         ! 建议：给 GRE 加 IPSec 开销留余量
 ip tcp adjust-mss 1360              ! 建议：避免大包被分片或丢弃

! ② 可选：加快故障检测（默认没有配置）
crypto isakmp keepalive 10 3      ! DPD，10 秒空闲后探测，3 次失败判死

! ③ 可选：NHRP 认证串（同一个云内所有设备必须一致）
interface Tunnel0
 ip nhrp authentication DMVPN-KEY
```

> **关于 MTU 的说明**
>
> GRE（4～8 字节）+ IPSec 传输模式（AES-CBC + SHA-HMAC，ESP 头 8 字节 + 尾部 2 字节填充 + ICV 12～16 字节）+ 外层 IP 头 20 字节，合计大约 44～60 字节开销。1500 的 MTU 减掉后剩 1440 左右，所以常见写法是 `ip mtu 1400` + `ip tcp adjust-mss 1360`。**具体数值取决于实际封装与平台，以设备实际输出为准**；实验里如果出现"小包通、大包不通、网页打不开"，第一反应就是 MTU/MSS。

### 3.6 ISP 侧配置与拓扑勘误 （补全）

课堂笔记没有给 ISP 的配置，但它是整个实验的地基。ISP 在实验一里只做一件事：把四个网段**二层互通 + 三层可达**。

**ISP 侧配置（修正后的写法）**

```
! 方案 A：用一台路由器 + 一台交换机，R1 与 R4 共用 VLAN 202
vlan 202
vlan 61
vlan 172
interface GigabitEthernet0/0
 switchport access vlan 202       ! 接 R1
interface GigabitEthernet0/1
 switchport access vlan 202       ! 接 R4，与 R1 同网段
interface GigabitEthernet0/2
 switchport access vlan 61        ! 接 R2
interface GigabitEthernet0/3
 switchport access vlan 172       ! 接 R3
interface Vlan202
 ip address 202.100.1.10 255.255.255.0
interface Vlan61
 ip address 61.128.1.10 255.255.255.0
interface Vlan172
 ip address 172.9.1.10 255.255.255.0
```

> **课堂示例勘误**
>
> p03 拓扑里 ISP 的 Ge0/0 与 Ge0/3 都标注 `.10`、同属 VLAN 202（202.100.1.0/24）：同一台路由器两个三层接口不能配同一个地址，也不应落在同一网段（会与自身的直连路由冲突）。上面的"方案 A"把 R1 与 R4 放进同一个二层广播域，由一个 SVI 提供网关，是最贴近课堂意图的修正；如果坚持用两个接口，就必须改成两个不同地址并用子接口隔离。

Hub 与 Spoke 的物理口配置（课堂图里已给地址，命令照抄即可）：

**R1 物理口与默认路由**

```
interface GigabitEthernet0/0
 ip address 202.100.1.1 255.255.255.0
 no shutdown
ip route 0.0.0.0 0.0.0.0 202.100.1.10   ! 到 ISP 的默认路由，保证 NBMA 可达
interface Loopback0
 ip address 10.1.1.1 255.255.255.0
```

> **记住 underlay 的唯一要求**
>
> Hub 与 Spoke 的 **NBMA 地址之间必须互相可达**（能 ping 通），这是 DMVPN 的地基。排查任何 DMVPN 故障，第一步都是用**物理口地址做源**互相 ping（`ping 61.128.1.2 source 202.100.1.1`），而不是用隧道口地址。

### 3.7 修正后的 Hub 完整配置模板

**R1（Hub-1）完整配置（课堂配置 + 补全）**

```
! ===== crypto =====
crypto isakmp policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2
crypto isakmp key cisco address 0.0.0.0
crypto isakmp keepalive 10 3
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS
! ===== 物理口 =====
interface GigabitEthernet0/0
 ip address 202.100.1.1 255.255.255.0
 no shutdown
interface Loopback0
 ip address 10.1.1.1 255.255.255.0
ip route 0.0.0.0 0.0.0.0 202.100.1.10
! ===== 隧道 =====
interface Tunnel0
 ip address 10.1.123.1 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip tcp adjust-mss 1360
 ip nhrp network-id 123
 ip nhrp map multicast dynamic
 ip nhrp nhs 10.1.123.4 nbma 202.100.1.4 multicast
 ip nhrp redirect
 tunnel source 202.100.1.1
 tunnel mode gre multipoint
 tunnel protection ipsec profile IPSEC-P
! ===== overlay 路由 =====
router eigrp 100
 network 10.1.123.0 0.0.0.255
 network 10.1.1.0 0.0.0.255
interface Tunnel0
 no ip split-horizon eigrp 100
```

本章小结

1.  ISAKMP 策略里 `authentication pre-share` 必须显式写（默认是 rsa-sig）；不写 encryption 会退回 DES。
2.  `crypto isakmp key cisco address 0.0.0.0` 是通配写法，匹配任意对端；生产环境应逐个指定对端或用证书。
3.  Hub 侧 Tunnel0 的六件套：`tunnel source`、`tunnel mode gre multipoint`、`tunnel protection`、`ip address`、`ip nhrp network-id`、`ip nhrp map multicast dynamic`，再加 `nhs`（指向另一台 Hub）与 `redirect`。
4.  Hub 上必须补 overlay 路由（EIGRP 关水平分割 / OSPF 改广播类型 / BGP 路由反射），并建议调 MTU/MSS、关 `ip redirects`。
5.  R4 的 `tunnel source` 课堂写错，必须改为 `202.100.1.4`。
6.  ISP 侧的关键是让四个网段二层互通、三层可达；拓扑里两个接口同网段同 IP 属于不合理设计，需改成同一 VLAN + 一个 SVI。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：`crypto isakmp policy 10` 里只写 `authentication pre-share`，其他都不写，实际生效的参数是什么？

未写的参数取默认值：加密 `des`、哈希 `sha`、DH `group 1`、生存期 `86400` 秒。也就是说这条策略实际是 DES + SHA + group 1，安全性很弱。

**为什么：** IOS 内置的默认策略（优先级 65535）也是这一套。显式写全参数是良好习惯，尤其是 encryption 与 group。

#### 问：两端的 ISAKMP 策略必须完全一样吗？

不必须。只要双方各自按优先级遍历自己的策略列表，能找到**一组完全相同**的参数即可协商成功。

**为什么：** 本讲实验一、实验二里所有设备的策略都写成一样，是为了简化；真实项目中两端常常策略数量不同但存在交集。

#### 问：Hub 上为什么必须写 `ip nhrp map multicast dynamic`，而 Spoke 上不用？

Hub 需要把路由协议 Hello 的组播复制给**所有动态注册**的 Spoke，所以用 `dynamic` 自动为每个注册者建组播映射。Spoke 的组播只需要送给 Hub，写 `ip nhrp map multicast <Hub 公网地址>`（或本讲 `nhs … multicast`）即可。

**为什么：** Hub 漏配这一行的典型现象是：NHRP 注册成功、`show dmvpn` 有对端，但路由邻居建不起来。

#### 问：`ip nhrp nhs 10.1.123.4 nbma 202.100.1.4 multicast` 这一行里的三个参数各做什么？

`10.1.123.4` 指定 NHS 的**隧道地址**；`nbma 202.100.1.4` 指定该 NHS 的**公网地址**并生成静态映射（等于 `ip nhrp map 10.1.123.4 202.100.1.4`）；`multicast` 把组播映射到该 NHS（等于 `ip nhrp map multicast 202.100.1.4`）。

**为什么：** 这就是本讲不需要单独写 `ip nhrp map` 的原因——一行打包三件事。

#### 问：把课堂配置原样敲进设备后，NHRP 注册成功但分支之间 ping 不通，最可能缺什么？

最可能缺 overlay 动态路由（课堂完全没写）。没有路由协议，Spoke 不知道其他分支的网段，流量没有下一跳。

**为什么：** 第二可能的是 MTU/MSS 没调，表现为"小包通、大包不通"。第三是 Hub 上没关 EIGRP 水平分割，导致 Spoke 之间互相学不到路由。

#### 问：排查 DMVPN 故障时，第一步应该做什么？用什么地址做源？

第一步验证 underlay：用**物理口（NBMA）地址**做源互相 ping，例如 `ping 61.128.1.2 source 202.100.1.1`，必要时配合 `traceroute`。

**为什么：** 用隧道口地址 ping 会经过 overlay，掩盖 underlay 问题；underlay 不通时 DMVPN 的控制面与数据面都不可能正常。

## 04 实验一配置：Spoke 侧逐行解读

> **本章目标**
>
> 读懂 p04 的 Spoke 配置，重点掌握"两条 NHS"写法、`ip nhrp shortcut` 的作用、Spoke 与 Hub 在配置上的三处不对称，并补齐课堂没写的 Spoke 侧路由与物理口配置。

### 4.1 课堂原始配置全文 （课堂笔记 P4）

p04 上半页左右两栏分别是 R2（Spoke-1）与 R3（Spoke-2），两者只有 `ip address` 不同。R2 原文如下（红色批注"指向 Hub-1 / 指向 Hub-2"是讲师手写）：

**R2（Spoke-1）课堂原始配置**

```
crypto isakmp policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2
crypto isakmp key cisco address 0.0.0.0
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS
interface Tunnel0
 tunnel source GigabitEthernet0/0
 tunnel mode gre multipoint
 tunnel protection ipsec profile IPSEC-P
 ip address 10.1.123.2 255.255.255.0
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast   ! 指向 Hub-1
 ip nhrp nhs 10.1.123.4 nbma 202.100.1.4 multicast   ! 指向 Hub-2
 ip nhrp shortcut
```

### 4.2 Spoke 与 Hub 配置的三处不对称 （补全）

把 p03 的 Hub 配置和 p04 的 Spoke 配置并排看，会发现三处关键差异。这三处差异不是随意写的，每一处都对应一个原理：

**表 4-1　Hub 与 Spoke 配置的不对称**

| 配置项 | Hub | Spoke | 为什么 |
| --- | --- | --- | --- |
| `ip nhrp map multicast dynamic` | **有** | 无 | Hub 要把组播复制给所有动态注册的 Spoke；Spoke 只需要把组播送给 Hub（已由 `nhs … multicast` 完成） |
| `ip nhrp nhs` 的条数 | 1 条，指向**另一台 Hub** | 2 条，指向**两台 Hub** | Spoke 需要 Hub 冗余；Hub 之间互指是为了互相注册与建邻居 |
| `ip nhrp redirect` / `ip nhrp shortcut` | 配 `redirect` | 配 `shortcut` | Hub 发通知、Spoke 装表项，Phase 3 的两半 |
| `tunnel source` 写法 | 写地址 `202.100.1.1` | 写接口名 `GigabitEthernet0/0` | Spoke 常常是 PPPoE/DHCP 动态地址，写接口名才能适应地址变化 |

> **推荐写法**
>
> `tunnel source` 一律写**接口名**而不是地址。写接口名的三个好处：① 物理口地址变更（包括 DHCP/PPPoE 重拨）时隧道自动跟随；② 不会出现"地址写错一个数字"这种低级错误；③ 在 VRF 场景（第 6–8 章）里语义更清晰。课堂 Hub 写地址、Spoke 写接口名，属于两种都能用的写法。

### 4.3 两条 NHS：双 Hub 冗余的核心

Spoke 上这两行是整个"单云双 Hub"方案的落脚点：

**双 NHS 写法**

```
 ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast   ! Hub-1
 ip nhrp nhs 10.1.123.4 nbma 202.100.1.4 multicast   ! Hub-2
```

IOS 支持在同一个隧道接口上配置**多条** `ip nhrp nhs`，Spoke 会**同时**向所有 NHS 注册。注册完成后：

-   两台 Hub 的 NHRP 数据库里都有这个 Spoke 的映射，任意一台 Hub 都能为它做解析；
-   Spoke 的 `show ip nhrp nhs` 里会出现两行，正常状态都是 `RE`；
-   其中一台 Hub 失效时，另一条 NHS 继续工作，Spoke 无需任何人工干预。

> **易错点**
>
> 两条 NHS 的 `nbma` 地址**不能写反**：隧道地址 `10.1.123.1` 对应公网 `202.100.1.1`，隧道地址 `10.1.123.4` 对应公网 `202.100.1.4`。写反的现象是"注册请求一直失败"，`show ip nhrp nhs` 里 `req-failed` 计数持续增加。核对方法：`show dmvpn` 里每个对端的 NBMA 地址应与物理口地址一致。

### 4.4 `ip nhrp shortcut`：Spoke 上的 Phase 3 开关

`ip nhrp shortcut` 让 Spoke 在收到 Hub 的 NHRP Redirect 后，向目标 Spoke 发起解析并把结果装进 FIB/CEF。配合 Hub 的 `ip nhrp redirect`，才构成完整的 Phase 3。

它的实际效果有三个：

1.  **Spoke-to-Spoke 直连**：流量不再绕行 Hub，节省带宽与 Hub 的 CPU。
2.  **首包即可 CEF 转发**：Phase 2 的首包要进程交换（CEF 邻接处于 glean 状态），Phase 3 通过 shortcut 直接改写 CEF 表项，效率更高。
3.  **允许 Hub 汇总**：因为数据面由 shortcut 接管，路由表可以继续以 Hub 为下一跳，Hub 上能做 `ip summary-address`，大规模部署时路由表更小。

> **实验提示**
>
> 验证 shortcut 是否生效：先在 R2 上 `ping 10.1.3.3 source 10.1.2.2`（R3 的 Loopback），然后立刻在 R2 上 `show ip nhrp`，应能看到一条 **Type: dynamic** 的条目，NBMA 地址是 `172.9.1.3`；`show dmvpn` 里 R3 那行的 `Attrb` 会带上 `D`（Dynamic）。停止 ping 一段时间后，动态隧道与条目会被清除。

### 4.5 R3 与 R2 的差异

**表 4-2　R2 与 R3 配置差异**

| 配置项 | R2（Spoke-1） | R3（Spoke-2） |
| --- | --- | --- |
| 物理口地址 | Gi0/0 `61.128.1.2/24` | Gi0/0 `172.9.1.3/24` |
| Loopback | Lo0 `10.1.2.2/24` | Lo0 `10.1.3.3/24` |
| 隧道地址 | Tu0 `10.1.123.2/24` | Tu0 `10.1.123.3/24` |
| NHS | 两条，指向 Hub-1 / Hub-2 | 完全相同 |
| crypto 部分 | 相同 | 相同 |

两条 NHS 的写法在两个 Spoke 上**一模一样**——这正是"云"的含义：同一个 DMVPN 云里的 Spoke 配置高度同构，差异只有地址。实际项目里可以用模板 + 变量快速下发。

### 4.6 课堂没写、Spoke 侧必须补的配置 （补全）

**Spoke 完整配置（课堂配置 + 补全，以 R2 为例）**

```
! ===== crypto（与 Hub 完全一致）=====
crypto isakmp policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2
crypto isakmp key cisco address 0.0.0.0
crypto isakmp keepalive 10 3
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS
! ===== 物理口与默认路由 =====
interface GigabitEthernet0/0
 ip address 61.128.1.2 255.255.255.0
 no shutdown
interface Loopback0
 ip address 10.1.2.2 255.255.255.0
ip route 0.0.0.0 0.0.0.0 61.128.1.10     ! underlay 默认路由，指向 ISP
! ===== 隧道 =====
interface Tunnel0
 ip address 10.1.123.2 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip tcp adjust-mss 1360
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast
 ip nhrp nhs 10.1.123.4 nbma 202.100.1.4 multicast
 ip nhrp shortcut
 tunnel source GigabitEthernet0/0
 tunnel mode gre multipoint
 tunnel protection ipsec profile IPSEC-P
! ===== overlay 路由 =====
router eigrp 100
 network 10.1.123.0 0.0.0.255
 network 10.1.2.0 0.0.0.255
 eigrp stub connected summary      ! 建议：Spoke 不参与查询，减小收敛范围
```

> **Spoke 上为什么建议配 eigrp stub**
>
> Spoke 是叶子节点，没有义务替别人转发路由。配成 `eigrp stub connected summary` 后，Hub 不会向它发查询（Query），避免了"某条路由消失时全网查询风暴"在大规模 DMVPN 里把 Hub 拖垮。注意 stub 之后 Spoke **只通告直连与汇总路由**，不要再指望它转发其他网段。

如果 overlay 用 OSPF，Spoke 侧要写 `ip ospf network broadcast` + `ip ospf priority 0`（不当 DR/BDR）；如果用 BGP，Spoke 只与两台 Hub 建 iBGP 邻居（`neighbor 10.1.123.1 remote-as 100`、`neighbor 10.1.123.4 remote-as 100`，`update-source Tunnel0`）。

### 4.7 Spoke 配置常见错误对照

**表 4-3　Spoke 侧常见错误与现象**

| 错误 | 现象 | 验证命令 |
| --- | --- | --- |
| 只配了一条 NHS | 单 Hub 时一切正常，Hub-1 挂了全断 | `show ip nhrp nhs`（应有两行） |
| NHS 的 `nbma` 地址写反 | 注册请求持续失败，`req-failed` 增长 | `show ip nhrp nhs detail` |
| `ip nhrp network-id` 与 Hub 不一致 | 隧道口 up，但 NHRP 无条目、注册失败 | `show ip nhrp`、`show dmvpn` |
| 漏配 `ip nhrp shortcut` | 能通，但 Spoke-to-Spoke 永远绕 Hub | `show dmvpn`（无 Dynamic 条目） |
| 漏配默认路由 / underlay 不通 | 隧道口 down 或一直 up/down | `ping <Hub NBMA> source <本地 NBMA>` |
| 预共享密钥或策略不一致 | ISAKMP SA 停在 `MM_NO_STATE` | `show crypto isakmp sa`、`debug crypto isakmp` |
| 转换集不一致 | 一阶段成功，二阶段被拒 | `debug crypto ipsec`（`phase 2 SA policy not acceptable`） |
| 没配 overlay 路由 | 隧道通、NHRP 正常，但分支之间 ping 不通 | `show ip route`、`show ip eigrp neighbors` |

本章小结

1.  Spoke 配置与 Hub 高度同构，差异在于：**两条 NHS**、**不配 multicast dynamic**、**配 shortcut 而非 redirect**、**tunnel source 用接口名**。
2.  两条 `ip nhrp nhs … nbma … multicast` 让 Spoke 同时向两台 Hub 注册，这是双 Hub 冗余的落点。
3.  `ip nhrp shortcut` 让 Spoke 能把 redirect 的结果装进 CEF，实现 Spoke-to-Spoke 直连与首包 CEF 转发。
4.  R2 与 R3 只有地址不同，说明同一个云里的 Spoke 配置可以模板化。
5.  课堂没写的 Spoke 侧必须补：物理口 + 默认路由、overlay 路由（建议 `eigrp stub`）、MTU/MSS。
6.  Spoke 侧最常见的三个错：只配一条 NHS、nbma 地址写反、漏配 shortcut。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：Spoke 上为什么不需要 `ip nhrp map multicast dynamic`？

因为 Spoke 只需要把组播（路由协议 Hello）送给 Hub，不需要复制给多个动态对端。这一步已经由 `ip nhrp nhs … multicast` 完成。

**为什么：** `dynamic` 是给 Hub 用的：Hub 的对端是动态注册的，必须让 NHRP 自动为每个注册者建组播映射。

#### 问：Spoke 的 `tunnel source` 写接口名和写地址有什么区别？推荐哪个？

写地址时，物理口地址一变（例如 PPPoE 重拨、DHCP 续租）隧道就跟着断；写接口名则自动跟随。推荐写接口名。

**为什么：** Spoke 最常见的部署场景就是动态公网地址，用接口名是实战经验；Hub 写地址也能工作，但同样建议改成接口名。

#### 问：Spoke 配了两条 NHS，但其中一条的 nbma 地址写反了，会出现什么现象？

该 NHS 的注册请求持续失败，`show ip nhrp nhs detail` 里 `req-failed` 计数不断增长，状态不是 `RE`；对应 Hub 的 NHRP 数据库里也不会有这个 Spoke 的条目。

**为什么：** 注册失败时 Spoke 可能仍然能与另一台 Hub 正常通信，所以现象容易被忽略，直到那台 Hub 挂掉才暴露。

#### 问：漏配 `ip nhrp shortcut` 会怎样？用哪条命令能看出来？

Spoke-to-Spoke 流量永远绕行 Hub，没有直连隧道。`show dmvpn` 里不会出现带 `D`（Dynamic）属性的对端条目，`show ip nhrp` 也不会有对端 Spoke 的 dynamic 映射。

**为什么：** Phase 3 需要 Hub 的 redirect 与 Spoke 的 shortcut 成对出现，缺一边都不成立。

#### 问：为什么建议 Spoke 上配 `eigrp stub connected summary`？

Spoke 是叶子节点，不需要转发别人的路由。配成 stub 后 Hub 不会向它发 EIGRP 查询，避免路由消失时的大范围查询风暴把 Hub 拖垮，同时 Spoke 只通告直连与汇总路由。

**为什么：** 大规模 DMVPN（几百个 Spoke）里，查询范围是 EIGRP 最重要的可扩展性指标；BGP 方案则天然没有这个问题。

#### 问：把 Spoke 配置原样敲进去，隧道和 NHRP 都正常，但 R2 ping 不通 R3 的 Loopback，可能是什么原因？

最可能是没有 overlay 路由（课堂没写），Spoke 之间互相不知道对方网段；其次是 Hub 上没关 EIGRP 水平分割；再次是 MTU/MSS 问题（表现为小包通、大包不通）。

**为什么：** 用 `show ip route 10.1.3.0` 看有没有路由，`show ip eigrp neighbors` 看邻居是否建立，再决定下一步。

## 05 实验一验证、故障切换与排错

> **本章目标**
>
> 建立一套"从下往上"的验证顺序，能读懂 `show dmvpn`、`show ip nhrp`、`show ip nhrp nhs`、`show crypto isakmp sa`、`show crypto ipsec sa` 的输出，并独立完成一次 Hub 故障切换演练。

> **关于示例输出**
>
> 本章所有命令输出都是**典型形态的示意**，字段顺序与细节在不同 IOS / IOS-XE 版本上会有差异，实验时**以设备实际输出为准**；重点是记住"看哪一列、什么值算正常"。

### 5.1 验证顺序：永远从下往上

DMVPN 故障排查有一条铁律：**自下而上，逐层确认**。上层不通时，不要一上来就 debug NHRP，先确认下层是通的。

**表 5-1　六层验证顺序**

| 层 | 验证什么 | 命令 | 正常标准 |
| --- | --- | --- | --- |
| ① underlay | NBMA 地址互相可达 | `ping <对端 NBMA> source <本端 NBMA>` | 5 个包全通 |
| ② IKE 一阶段 | ISAKMP SA 建立 | `show crypto isakmp sa` | 状态 `QM_IDLE`、status `ACTIVE` |
| ③ IPSec 二阶段 | IPSec SA 建立并有计数 | `show crypto ipsec sa` | encaps/decaps 计数在增长 |
| ④ NHRP | 注册与解析 | `show ip nhrp`、`show ip nhrp nhs`、`show dmvpn` | 条目齐全、状态 `RE` / `UP` |
| ⑤ overlay 路由 | 路由邻居与路由表 | `show ip eigrp neighbors`、`show ip route` | 邻居建立、对端网段在路由表里 |
| ⑥ 数据面 | 业务真的能通 | `ping`、`traceroute`（带源） | 通；Spoke-to-Spoke 第一跳不是 Hub |

> **一句话记忆**
>
> underlay → IKE → IPSec → NHRP → 路由 → 业务。任何一层不通，上面所有层的"正常"都是假的。

### 5.2 `show dmvpn`：DMVPN 的总览

`show dmvpn` 是 DMVPN 最重要的命令，一屏就能看出隧道类型、对端数量与每个对端的状态。图例（按 Cisco 官方文档）：

**Hub 上的 show dmvpn（示意）**

```
R1#show dmvpn
Legend: Attrb --> S - Static, D - Dynamic, I - Incomplete
        N - NATed, L - Local, X - No Socket
        T1 - Route Installed, T2 - Nexthop-override
        C - CTS Capable

# Ent --> Number of NHRP entries with the same NBMA peer
NHS Status: E --> Expecting Replies, R --> Responding, W --> Waiting
UpDn Time --> Up or Down Time for a Tunnel

==========================================================================
Interface: Tunnel0, IPv4 NHRP Details
Type:Hub, NHRP Peers:3,

 # Ent  Peer NBMA Addr Peer Tunnel Addr  State  UpDn Tm Attrb
 ----- --------------- ---------------  -----  -------- -----
     1 61.128.1.2           10.1.123.2    UP 00:12:34     D
     1 172.9.1.3            10.1.123.3    UP 00:11:02     D
     1 202.100.1.4          10.1.123.4    UP 00:20:15     D
```

**表 5-2　show dmvpn 各列怎么读**

| 列 / 图例 | 含义 | 正常值 | 异常时说明什么 |
| --- | --- | --- | --- |
| `Type:Hub` / `Type:Spoke` | 本设备在 NHRP 中的角色 | 与设计一致 | 角色不对通常是 `ip nhrp nhs` / `map multicast dynamic` 配错 |
| `NHRP Peers` | NHRP 对端数量 | Hub 上应为 Spoke 数 + 另一台 Hub | 数量不足说明有设备没注册上 |
| `Peer NBMA Addr` | 对端公网地址 | 与物理口地址一致 | 不一致说明 `nbma` 写错或源地址不对 |
| `Peer Tunnel Addr` | 对端隧道地址 | 10.1.123.x | 不一致说明 overlay 地址配错 |
| `State` | NHRP 会话状态 | `UP` | `DOWN` 或 `I`（Incomplete）说明注册未完成 |
| `UpDn Tm` | 隧道 up 的持续时间 | 持续增长 | 反复归零说明隧道在震荡 |
| `Attrb` | 属性：S 静态、D 动态、I 不完整、N NAT、L 本地、X 无 socket | Hub 上 Spoke 为 `D` | 出现 `I` 或 `X` 需要重点排查 |
| `# Ent` | 同一 NBMA 对端对应的 NHRP 条目数 | 1 | 大于 1 说明同一个公网地址上有多个隧道地址（配置重复） |

在 Spoke 上执行 `show dmvpn` 时，`Type` 应为 `Spoke`，对端是两台 Hub；如果触发了 Spoke-to-Spoke，会多出一行带 `D` 属性的对端 Spoke。加 `detail` 关键字（`show dmvpn detail`）能看到每个对端更详细的信息，包括 NHRP 注册时间与 `# Ent` 统计。

### 5.3 `show ip nhrp` 与 `show ip nhrp nhs`

`show ip nhrp` 显示 NHRP 映射数据库，也就是"隧道地址 ↔ 公网地址"这张表：

**Hub 上的 show ip nhrp（示意）**

```
R1#show ip nhrp
10.1.123.2/32 via 10.1.123.2
   Tunnel0 created 00:12:34, expire 01:47:26
   Type: dynamic, Flags: registered nhop
   NBMA address: 61.128.1.2

10.1.123.3/32 via 10.1.123.3
   Tunnel0 created 00:11:02, expire 01:48:58
   Type: dynamic, Flags: registered nhop
   NBMA address: 172.9.1.3

10.1.123.4/32 via 10.1.123.4
   Tunnel0 created 00:20:15, expire 01:39:45
   Type: dynamic, Flags: registered
   NBMA address: 202.100.1.4
```

-   **Type**：`static`（手工 `ip nhrp map` 或 `nhs … nbma` 生成的）与 `dynamic`（对端注册或解析学到的）。Hub 上看到的 Spoke 应该是 `dynamic`。
-   **Flags**：常见有 `registered`（对方已注册）、`used`（近期有流量用到）、`nhop`（作为下一跳使用）。
-   **expire**：条目剩余生存时间，与 holdtime 相关，会周期性被注册刷新。

`show ip nhrp nhs` 专门看 NHS 状态，是 Spoke 上最该盯的命令：

**Spoke 上的 show ip nhrp nhs（示意）**

```
R2#show ip nhrp nhs
Legend: E=Expecting replies, R=Responding, W=Waiting, D=Dynamic

Tunnel0:
    10.1.123.1  RE  priority = 0 cluster = 0
    10.1.123.4  RE  priority = 0 cluster = 0
```

> **怎么读 NHS 状态**
>
> 图例为 `E=Expecting replies, R=Responding, W=Waiting, D=Dynamic`。正常时每个 NHS 行以 **`RE`** 开头（既在响应也在期望回复）。如果看到 `E` 或 `W`，说明注册请求没得到响应——**Hub 不可达、NHS 地址写错、network-id 不一致**是最常见的三个原因。加 `detail`（`show ip nhrp nhs detail`）能看到 `req-sent`、`req-failed`、`repl-recv` 计数：**`req-failed` 持续增长就是注册失败**。

### 5.4 IKE 与 IPSec 层的三个命令

**`show crypto isakmp sa`**（IKEv1 一阶段）：

**show crypto isakmp sa（示意）**

```
R2#show crypto isakmp sa
IPv4 Crypto ISAKMP SA
dst             src             state          conn-id status
202.100.1.1     61.128.1.2      QM_IDLE        1001    ACTIVE
202.100.1.4     61.128.1.2      QM_IDLE        1002    ACTIVE
```

-   `QM_IDLE` = 一阶段已完成、随时可以发起二阶段，**这是正常状态**。
-   `MM_NO_STATE`、`MM_KEY_EXCH`、`MM_KEY_AUTH` 都是**协商中间态**，长期停留说明一阶段卡住（策略不匹配、密钥不对、对端不可达）。
-   双 Hub 场景应看到**两行**，dst 分别是两台 Hub 的 NBMA 地址。

**`show crypto ipsec sa`**（二阶段）：

**show crypto ipsec sa 关键片段（示意）**

```
R2#show crypto ipsec sa
interface: Tunnel0
    Crypto map tag: Tunnel0-head-0, local addr 61.128.1.2
   protected vrf: (none)
   local  ident (addr/mask/prot/port): (61.128.1.2/255.255.255.255/47/0)
   remote ident (addr/mask/prot/port): (202.100.1.1/255.255.255.255/47/0)
   current_peer 202.100.1.1 port 500
     #pkts encaps: 1234, #pkts encrypt: 1234, #pkts digest: 1234
     #pkts decaps: 1200, #pkts decrypt: 1200, #pkts verify: 1200
     #send errors 0, #recv errors 0
```

> **三个必看细节**
>
> ① `prot/47` 表示保护的是 **GRE 协议（协议号 47）**——这就是 `tunnel protection` 自动生成的"感兴趣流"；② `encaps` 与 `decaps` 计数应该**同步增长**，只涨 encaps 不涨 decaps 说明对端没收到或回不来；③ `#send errors` / `#recv errors` 非 0 通常指向 MTU 或 ACL 问题。

**`show crypto session`**：把 IKE 与 IPSec 会话放在一起看，适合快速判断"这条 VPN 是死是活"：

**show crypto session（示意）**

```
R2#show crypto session
Crypto session current status

Interface: Tunnel0
Session status: UP-ACTIVE
Peer: 202.100.1.1 port 500
  IKEv1 SA: local 61.128.1.2/500 remote 202.100.1.1/500 Active
  IPSEC FLOW: permit 47 61.128.1.2/255.255.255.255 202.100.1.1/255.255.255.255
        Active SAs: 2, origin: crypto map
```

会话状态常见取值：`UP-ACTIVE`（正常）、`UP-NO-IKE`（有 IPSec SA 但 IKE SA 丢失，通常是 DPD 判死）、`DOWN`（未建立）、`UP-IDLE`（空闲）。

### 5.5 故障切换演练：让 Hub-1 挂掉

这一步是实验一的"验收动作"，建议按顺序做完并记录每一步的输出：

1.  **记录基线**：在 R2 上执行 `show ip nhrp nhs`、`show dmvpn`、`show crypto isakmp sa`、`show ip route 10.1.1.0`，确认两台 Hub 都是 `RE` / `UP`。
2.  **制造故障**：在 R1 上 `interface GigabitEthernet0/0` → `shutdown`（比直接掉电更容易观察）。
3.  **观察 Spoke**：`show ip nhrp nhs` 里 Hub-1 那行状态变化、`req-failed` 增长；`show crypto isakmp sa` 里 Hub-1 的 SA 消失；`show dmvpn` 里 Hub-1 的条目消失或变 `DOWN`。
4.  **确认业务**：`ping 10.1.1.1 source 10.1.2.2` 仍然通（流量走 Hub-2）；`show ip route 10.1.1.0` 的下一跳变成 Hub-2。
5.  **验证 Spoke-to-Spoke**：`ping 10.1.3.3 source 10.1.2.2`，再 `show dmvpn`，应看到 R3 的动态条目仍然有效（直连隧道不依赖 Hub）。
6.  **恢复**：在 R1 上 `no shutdown`，观察 Spoke 重新向 Hub-1 注册，路由重新收敛。

> **演练时最容易忽略的一点**
>
> 如果 **Spoke-to-Spoke 的动态隧道已经建立**，Hub-1 挂掉后它**不会立刻消失**（动态隧道的两端是 Spoke，不依赖 Hub）。只有当流量停止、NHRP 条目到期后才会拆除。所以"Hub 挂了 Spoke-to-Spoke 立刻断"这种说法是错的——真正立刻断的是**去往 Hub 侧网段**的流量。

### 5.6 排错对照表：现象 → 原因 → 命令

**表 5-3　实验一常见故障对照表**

| 现象 | 最可能的原因 | 验证命令 | 处理 |
| --- | --- | --- | --- |
| NBMA 互相 ping 不通 | 缺默认路由 / ISP 配置错 / 物理口没 `no shutdown` | `ping … source …`、`show ip interface brief` | 先修 underlay |
| ISAKMP SA 停在 `MM_NO_STATE` | 策略不匹配（加密/哈希/DH/认证方式） | `show crypto isakmp sa`、`debug crypto isakmp` | 对齐策略；注意默认策略 65535 的坑 |
| 报 `sanity check failed` | 预共享密钥不一致 | `debug crypto isakmp` | 统一密钥；VRF 场景检查 keyring |
| 一阶段成功、二阶段被拒 | 转换集或封装模式不一致 | `debug crypto ipsec`（`phase 2 SA policy not acceptable`） | 对齐 transform-set 与 mode |
| NHRP 无条目、注册失败 | network-id 不一致 / NHS 地址写错 / 缺 `nbma` | `show ip nhrp nhs detail`、`show dmvpn` | 逐项核对第 2.7 节清单 |
| 注册成功但路由邻居建不起来 | Hub 缺 `ip nhrp map multicast dynamic`；overlay 路由没配 | `show ip eigrp neighbors`、`show ip nhrp multicast` | 补组播映射与路由协议 |
| Spoke 之间学不到路由 | Hub 没关 EIGRP 水平分割 / OSPF 网络类型不对 | `show ip route`、`show ip eigrp topology` | Hub 上 `no ip split-horizon eigrp` 或 `ip ospf network broadcast` |
| 小包通、大包不通、网页打不开 | MTU/MSS 未调整 | `ping … size 1400 df-bit`、`show interface Tunnel0` | 调 `ip mtu` / `ip tcp adjust-mss` |
| Spoke-to-Spoke 永远绕 Hub | 漏配 `ip nhrp redirect` 或 `ip nhrp shortcut` | `show dmvpn`（无 `D` 条目） | Hub 配 redirect、Spoke 配 shortcut |
| 两台 Hub 互相看不见 | 漏配互指 NHS | `show dmvpn`（Hub 上缺对方） | 补 `ip nhrp nhs … nbma … multicast` |

### 5.7 MTU / MSS：最容易被当成"随机故障"的问题 （补全）

DMVPN 的封装开销是固定的：外层 IP 头 20 字节 + GRE 头 4～8 字节 + ESP 头 8 字节 + ESP 尾部（含填充）2～16 字节 + ICV 12～16 字节。合计约 44～60 字节。1500 的 MTU 扣掉后，内层可用只有 1440 左右，而且中间设备可能把 IP 分片丢掉（PMTUD 被 ACL 挡住时尤其常见）。

-   **验证**：`ping 10.1.3.3 source 10.1.2.2 size 1400 df-bit` 逐步加大 size，找到能通的最大值，就知道实际可用的 MTU。
-   **处理**：隧道口配 `ip mtu 1400` + `ip tcp adjust-mss 1360`；具体数值按实际封装计算，**以设备实际输出为准**。
-   **为什么调 MSS 比调 MTU 更重要**：MTU 只影响本机发出的包；MSS 调整会改写 TCP 握手时的 MSS 选项，让两端协商出小包尺寸，对"穿隧道访问服务器"的场景更有效。

本章小结

1.  验证顺序：underlay → IKE → IPSec → NHRP → 路由 → 业务，永远自下而上。
2.  `show dmvpn` 看角色、对端数量、每个对端的 NBMA / 隧道地址 / 状态 / 属性；Hub 上的 Spoke 应为 `D`（动态）。
3.  `show ip nhrp` 看映射表（Type、Flags、expire）；`show ip nhrp nhs` 看 NHS 状态，正常为 `RE`，注册失败看 `req-failed`。
4.  `show crypto isakmp sa` 正常状态是 `QM_IDLE`；`show crypto ipsec sa` 重点看协议号 47、encaps/decaps 计数与错误计数。
5.  故障切换演练六步：记录基线 → shutdown Hub → 观察 NHS/SA/路由变化 → 确认业务 → 验证 Spoke-to-Spoke → 恢复。
6.  Hub 挂掉后，已建立的 Spoke-to-Spoke 动态隧道不会立刻断，受影响的是去往 Hub 侧网段的流量。
7.  小包通大包不通优先怀疑 MTU/MSS。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：`show crypto isakmp sa` 里看到 `QM_IDLE` 和 `MM_NO_STATE` 分别意味着什么？

`QM_IDLE` 表示一阶段（ISAKMP SA）已建立完成、处于空闲等待二阶段的状态，是**正常**状态；`MM_NO_STATE` 表示主模式协商失败或刚起步，长期停留说明一阶段没成功。

**为什么：** IKEv1 的中间态还有 `MM_KEY_EXCH`、`MM_KEY_AUTH`。注意 IKEv2 不用这套状态机，它用 IKE\_SA\_INIT / IKE\_AUTH / CREATE\_CHILD\_SA。

#### 问：`show crypto ipsec sa` 里 `prot/47` 是什么？为什么是 47？

47 是 **GRE 的 IP 协议号**。因为用了 `tunnel protection`，IOS 自动生成"保护 GRE 流量"的感兴趣流，所以 SA 的 local/remote ident 里协议号是 47，而不是 TCP/UDP 的端口号。

**为什么：** 这正是 DMVPN 与 Crypto Map 的差别：不需要手写 ACL 感兴趣流。

#### 问：`show ip nhrp nhs` 的图例是什么？看到什么值算正常？

图例是 `E=Expecting replies, R=Responding, W=Waiting, D=Dynamic`。正常时每个 NHS 行以 `RE` 开头；出现 `E` 或 `W` 说明注册请求没有得到响应。

**为什么：** 加 `detail` 可以看 `req-sent` / `req-failed` / `repl-recv` 计数，`req-failed` 持续增长即注册失败。

#### 问：`show dmvpn` 里 `Attrb` 列的 `S`、`D`、`I`、`N` 分别代表什么？

`S` = Static（静态映射）、`D` = Dynamic（动态学到）、`I` = Incomplete（不完整）、`N` = NATed（对端在 NAT 后面）、`L` = Local（本地）、`X` = No Socket。

**为什么：** Hub 上看到的 Spoke 应为 `D`；出现 `I` 或 `X` 要重点排查；Spoke 上触发 Spoke-to-Spoke 后会出现带 `D` 的对端 Spoke 条目。

#### 问：Hub-1 掉电后，已经建立的 Spoke-to-Spoke 动态隧道会立刻断吗？为什么？

不会立刻断。动态隧道的两端是 Spoke-1 与 Spoke-2，不经过 Hub；它只在流量停止、NHRP 条目到期后才会被拆除。真正立刻受影响的是**去往 Hub 侧网段**的流量，需要等路由收敛到 Hub-2。

**为什么：** 这解释了为什么"Hub 挂了但分支之间还通"——两者走的是完全不同的数据路径。

#### 问：业务表现为"小包通、大包不通、网页打不开"，应该先查什么？

先查 MTU/MSS。GRE + IPSec 会增加约 44～60 字节开销，内层可用 MTU 约 1440；再叠加 PMTUD 被拦截就会出现典型症状。验证方法是用 `ping … size 1400 df-bit` 逐步加大 size 找上限。

**为什么：** 处理方式是在隧道口配 `ip mtu 1400` 与 `ip tcp adjust-mss 1360`（具体数值按实际封装计算，以设备实际输出为准）。

#### 问：为什么排查 DMVPN 故障时必须用物理口地址做源去 ping，而不是用隧道口地址？

用隧道口地址 ping 会走 overlay（GRE + IPSec），一旦 underlay 本身不通，ping 失败的原因会被掩盖；用物理口（NBMA）地址做源才能确认 underlay 可达性。

**为什么：** underlay 不通时，IKE、NHRP、路由全都建不起来，在上层排查纯属浪费时间。

## 06 实验二设计：双云双 Hub 与双传输

> **本章目标**
>
> 读懂 p04、p05 的双传输拓扑，说清"双云"与"双传输"分别落在哪几条配置上、为什么经典 DMVPN 里不存在"单云 + 双传输"、双云双 Hub 到底冗余了什么，以及课堂完全没写但决定成败的一件事——两个云怎么互为备份。

### 6.1 从实验一到实验二：多出来的到底是什么

实验一（单云双 Hub + 单传输）解决了 **Hub 设备**这个单点，但留下两个单点：

-   **运营商单点**：两台 Hub 同接 `202.100.1.0/24`，运营商这一段断了，两台 Hub 一起失联。
-   **云单点**：所有设备共用一个 overlay 网段、一张 NHRP 数据库、一个路由域。overlay 配错（例如 `network-id` 写错）或者路由域里出现环路，全网一起受影响。

实验二同时消掉这两个单点，于是必然引入三个新东西：

1.  **第二个 DMVPN 云**：第二个隧道接口、第二个 overlay 网段、第二个 `ip nhrp network-id`、第二个 `tunnel key`。
2.  **第二条运营商链路**：第二个物理口、第二个 NBMA 地址、第二个 front-door VRF。
3.  **两个云之间的备份关系**：总部侧两台 Hub 之间要有路由互通，否则云 1 挂了也到不了云 2 对应的总部网段。

> **本章要回答的三个问题**
>
> ① 为什么必须是"两个云"，不能是"一个云 + 两条链路"？② 双云双 Hub 的故障域到底覆盖到哪？③ 两个云如何互为备份（课堂完全没写）？第 ① ② 个问题在本章回答，第 ③ 个问题在第 6.8 节补全，它是实验二里最容易漏、也最影响可用性的设计。

### 6.2 实验二拓扑逐条解读 （课堂笔记 P4、P5）

p04 下半页与 p05 是同一张拓扑（p05 只是把同一张图复制了两遍，没有新信息，p05 中部那个残缺的 "10.0" 标注没有教学意义）。逐条读图要点：

-   **总部两台 Hub 各接一个运营商**：R1 的 Ge0/0 是 `202.100.1.1`，接 ISP1（电信）；R4 的 Ge0/0 是 `202.100.2.4`，接 ISP2（联通）。注意 R4 在实验二里换到了 `202.100.2.0/24` 网段——这是与实验一最大的不同，也是"双传输"最直观的体现。
-   **两个运营商是两台独立路由器**：ISP1 提供 `202.100.1.0/24`（接 R1）、`61.128.1.0/24`（接 R2）、`172.9.1.0/24`（接 R3）；ISP2 提供 `202.100.2.0/24`（接 R4）、`61.128.2.0/24`（接 R2）、`172.9.2.0/24`（接 R3）。三张图里运营商侧的地址都是 `.254`，是分支与 Hub 的默认路由下一跳。
-   **分支各有两个物理口**：R2 的 Gi0/0 `61.128.1.2`（电信）与 Gi0/1 `61.128.2.2`（联通）；R3 的 Gi0/0 `172.9.1.3` 与 Gi0/1 `172.9.2.3`。图上黑色连线在中间交叉，说明 ISP1 的 Ge0/3 接 R3 的 Gi0/0、ISP2 的 Ge0/2 接 R2 的 Gi0/1，只是画法问题，接线关系按地址判断。
-   **overlay 有两个**：橙色 Tunnel0 是 `10.1.123.0/24`（电信承载），绿色 Tunnel1 是 `10.1.234.0/24`（联通承载）。
-   **每台 Hub 只有一个隧道接口**：R1 只有 Tunnel0，R4 只有 Tunnel1。也就是说**每个云里只有一个 Hub**——这一点非常关键，双云双 Hub 的冗余不来自"同一个云里有两个 Hub"，而来自"两个云互为备份"。

**图 6-1　实验二拓扑重绘（双云双 Hub + 双传输）**

```mermaid
flowchart LR
  subgraph HQ["Headquarter"]
    R1["R1 Hub-1<br/>Ge0/0 202.100.1.1<br/>Tu0 10.1.123.1"]
    R4["R4 Hub-2<br/>Ge0/0 202.100.2.4<br/>Tu1 10.1.234.4"]
  end
  I1["ISP1 电信<br/>202.100.1.254<br/>61.128.1.254<br/>172.9.1.254"]
  I2["ISP2 联通<br/>202.100.2.254<br/>61.128.2.254<br/>172.9.2.254"]
  subgraph B1["Branch 1"]
    R2["R2 Spoke-1<br/>Gi0/0 61.128.1.2<br/>Gi0/1 61.128.2.2"]
  end
  subgraph B2["Branch 2"]
    R3["R3 Spoke-2<br/>Gi0/0 172.9.1.3<br/>Gi0/1 172.9.2.3"]
  end
  R1 --- I1
  R4 --- I2
  I1 --- R2
  I1 --- R3
  I2 --- R2
  I2 --- R3
```

R1 只接电信、R4 只接联通；每个分支有两个物理口分别接两个运营商。橙色隧道（Tunnel0，10.1.123.0/24）跑在电信上，绿色隧道（Tunnel1，10.1.234.0/24）跑在联通上。图中**没有画**总部内部 R1 与 R4 的互联——这是本实验最大的留白，见第 6.8 节。

### 6.3 两个维度在配置上分别落在哪里 （补全）

第 0.5 节说过"云"与"传输"是两个独立维度。把实验二与实验一的配置并排对照，就能看到每个维度各对应哪几条命令：

**表 6-1　"云"与"传输"两个维度在配置上的落点**

| 维度 | 实验一 | 实验二（Spoke 视角） | 判断依据 |
| --- | --- | --- | --- |
| 云（overlay） | 1 个：Tunnel0 `10.1.123.0/24`，`network-id 123`，无 `tunnel key` | 2 个：Tunnel0 `10.1.123.0/24` + `network-id 123` + `tunnel key 123`；Tunnel1 `10.1.234.0/24` + `network-id 234` + `tunnel key 234` | 数隧道接口数、overlay 网段数、network-id 与 tunnel key 的个数 |
| 传输（underlay） | 1 条：Gi0/0，全局路由表，一条默认路由 | 2 条：Gi0/0 属 `vrf ISP1`、Gi0/1 属 `vrf ISP2`，各有一条 `ip route vrf` 默认路由 | 数物理出口数、NBMA 网段数、front-door VRF 个数 |
| Hub 分布 | 同一个云里两台 Hub（互指 NHS） | 每个云一台 Hub，云与云之间**没有** NHS 关系 | 看 Hub 上有没有指向另一台 Hub 的 `ip nhrp nhs` |
| 加密策略 | 一个 IPSec Profile（IPSEC-P） | Spoke 上两个（IPSEC-P1 / IPSEC-P2），Hub 上仍是 IPSEC-P | 看 `tunnel protection` 引用了哪个 profile |

> **一句话区分**
>
> **云**是"overlay 上有几个逻辑网络"，由隧道接口承载；**传输**是"物理上接了几个运营商"，由物理接口与 front-door VRF 承载。实验二里，Spoke 的**两个隧道接口与两个物理接口一一对应**，这正是"双云 + 双传输"的标准形态。

### 6.4 为什么经典 DMVPN 里没有"单云 + 双传输" （补全）

课堂在 p01 列出三种组合时，唯独跳过了"单云双 Hub + 双传输"。这不是遗漏，而是**这种组合在经典 DMVPN 里做不出来**。原因在 GRE 隧道的基本约束上：

1.  **一个隧道接口只有一个 `tunnel source`**。隧道的外层源地址只有一个，所以这条隧道只能从一条物理链路发起封装。
2.  **一个隧道接口只能属于一个传输 VRF**（`tunnel vrf` 只接受一个 VRF 名），所以它的外层路由查找也只在一条传输网络里进行。
3.  **一个隧道接口只能有一个 overlay 地址**，它就是一个独立的 overlay 网络。两个隧道接口就是两个 overlay 网络，也就是两个云。

于是链条是：要用两条运营商链路 → 必须有两个 `tunnel source` → 必须有两个隧道接口 → 必然是两个 overlay 云。课堂的三种组合是这条约束下的全部可能。

> **理论上的例外（了解即可）**
>
> 把 `tunnel source` 指向一个 Loopback，再让该 Loopback 通过两条运营商链路都能到达（配合策略路由或递归路由），理论上可以让一条隧道"跨"两个传输网络。但这种做法需要额外的静态/递归路由、容易产生不对称路径与 MTU 问题，**不属于经典 DMVPN 的推荐做法**，也基本不会出现在 CCIE 实验里。FlexVPN 与 SD-WAN 在这一点上做了更好的抽象，那是另一套体系。

### 6.5 组合②：双云双 Hub + 单传输怎么配 （补全）

课堂没有给这个组合的实验，但它其实是"通往双传输的中间台阶"，理解了它就理解了 `tunnel key` 为什么必须存在。做法：

-   两台 Hub **都接同一个运营商**（与实验一相同的网段，例如 `202.100.1.0/24`）。
-   Spoke **只有一个物理口**（例如 Gi0/0 `61.128.1.2`），但起**两个隧道接口**：Tunnel0 的 `tunnel source` 与 Tunnel1 的 `tunnel source` **都写 Gi0/0**。
-   两条隧道分别指向两台 Hub，各有各的 overlay 网段、`network-id` 与 `tunnel key`。

**组合②的 Spoke 隧道写法（单传输、双云）**

```
interface Tunnel0
 tunnel source GigabitEthernet0/0      ! 与 Tunnel1 相同的源接口
 tunnel mode gre multipoint
 tunnel key 123                       ! 必须：两条隧道外层源目地址完全一样
 tunnel protection ipsec profile IPSEC-P1
 ip address 10.1.123.2 255.255.255.0
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast
 ip nhrp shortcut

interface Tunnel1
 tunnel source GigabitEthernet0/0      ! 同一个源接口
 tunnel mode gre multipoint
 tunnel key 234                       ! 与 Tunnel0 不同，用来区分两条隧道
 tunnel protection ipsec profile IPSEC-P2
 ip address 10.1.234.2 255.255.255.0
 ip nhrp network-id 234
 ip nhrp nhs 10.1.234.4 nbma 202.100.1.4 multicast
 ip nhrp shortcut
```

> **这就是 tunnel key 的价值**
>
> 两条 mGRE 隧道的外层源地址相同、目的地址也相同（同一对 NBMA），接收端单看外层 IP 头**无法区分**这条 GRE 报文属于哪个隧道。GRE 头里的 Key 字段（RFC 2890）就是用来做这个区分的：`tunnel key 123` 的报文进 Tunnel0，`tunnel key 234` 的进 Tunnel1。实验二里 Spoke 两个隧道的源接口不同，本来可以靠外层地址区分，但课堂仍然写了 `tunnel key`，这是**良好的工程习惯**——隧道数量增加或地址规划变化时不会踩坑。

### 6.6 双云双 Hub + 双传输的故障域 （补全）

**表 6-2　实验二各故障对象的后果与恢复方式**

| 故障对象 | 是否被冗余 | 后果 | 恢复方式 |
| --- | --- | --- | --- |
| R1（Hub-1）设备宕机 | **是** | 云 1 整体失效；云 2 不受影响 | Spoke 的 Tunnel1 早已注册在 R4 上，流量切到云 2（前提是云 2 能到总部网段，见第 6.8 节） |
| ISP1（电信）整段故障 | **是** | 同上，云 1 失效 | 同上 |
| R2 的 Gi0/0 物理口断 | **是** | R2 的云 1 失效，云 2 仍在 | Tunnel1 走 Gi0/1，隧道不受影响 |
| 云 1 的 overlay 配置错（network-id / key 写错） | **是** | 只有云 1 坏了，云 2 完全独立 | 修正配置即可，不会像单云那样全网崩 |
| 云 1 的 overlay 路由出现环路 | **是** | 只在云 1 内扩散 | 两个云路由域相互独立，故障被隔离 |
| R2 两个物理口都断 / R2 整机宕机 | **否** | Branch 1 彻底孤立 | 需要 Spoke 冗余（第 10 章） |
| 总部 R1 与 R4 之间的互联断 | **否** | 两个云各自只能到自己的 Hub 侧网段 | 补一条冗余互联或用 DMVPN 隧道互联两台 Hub |
| Spoke 的两个云都学不到总部路由 | **否** | 双传输形同虚设 | 检查重分发、AD 与 metric 设计（第 6.9 节） |

> **最容易误判的一点**
>
> 很多人以为"上了双传输就高枕无忧"。实际上**双传输只保证"还有一条链路能用"，不保证"另一条链路能到达同样的目的地"**。如果 R1 的 `10.1.1.0/24` 只在云 1 里通告、R4 的 `10.1.4.0/24` 只在云 2 里通告，那么云 1 挂掉时，分支连总部 `10.1.1.0/24` 的路就断了——双传输并没有带来备份。**两个云必须都能到达全部总部网段**，这靠总部侧两台 Hub 的路由互通实现，见下一节。

### 6.7 课堂完全没写的一块：总部两台 Hub 怎么互联 （补全）

实验二的拓扑里，R1 与 R4 各自只画了一条物理链路接运营商，**没有画总部内部互联**。真实网络里总部是一台交换机或一个内网，两台 Hub 之间必然有内部链路。实验环境里可以用下面任意一种方式补上：

**表 6-3　两台 Hub 之间互联的三种做法**

| 做法 | 配置要点 | 优点 | 注意 |
| --- | --- | --- | --- |
| ① 内部以太网互联（最简单） | R1 与 R4 各起一个接口接同一台交换机，配 `10.1.0.1/30` 与 `10.1.0.2/30`，在上面跑 OSPF 或 iBGP | 与运营商故障域完全隔离，配置最少 | 总部内部要有二层连通 |
| ② 两台 Hub 之间建 DMVPN 隧道 | 各自多起一个隧道接口互指 NHS（与实验一的双 Hub 互指相同） | 不依赖总部内部布线，适合两地总部 | 隧道本身依赖运营商，故障域与云重叠 |
| ③ 静态路由 + 重分发 | R1 写 `ip route 10.1.4.0 255.255.255.0 10.1.0.2`，R4 反之，再重分发进 overlay | 最省事，没有协议收敛问题 | 没有动态备份，内部链路断时不会自动绕行 |

推荐做法 ①：用一条内部链路跑 OSPF（或 iBGP），让 `10.1.1.0/24` 与 `10.1.4.0/24` 互相可见；然后每台 Hub 把学到的路由**重分发进自己的云**。这样 Spoke 在两个云里都能看到全部总部网段：

-   云 1（主用）：Spoke → R1 → 总部网段，路径最短，metric 最小；
-   云 2（备用）：Spoke → R4 → 内部链路 → R1 的 `10.1.1.0/24`，metric 更大，只作为备份。

云 1 失效时，Spoke 的 Tunnel0 邻居丢失，云 1 的路由被撤销，路由表里云 2 的备份路由成为最优，业务自动恢复——**这才是双传输真正的价值所在**。

> **判断设计是否成功的标准**
>
> 在 Spoke 上执行 `show ip route 10.1.1.0`，应该能看到**两条**候选（不同 AD 或不同 metric），主用出接口是 Tunnel0；在 R2 上 `shutdown Gi0/0` 后再执行一次，出接口应变成 Tunnel1，且业务不中断。如果只有一条路由、或者 shutdown 之后路由消失，说明备份关系没建起来。

### 6.8 两个云的 overlay 路由怎么设计 （补全）

课堂笔记 p06、p07 只给了 crypto 与隧道配置，**没有任何路由协议**。双云环境下路由设计的首要原则是：**两个云必须是两个独立的路由域**，避免一个云的路由被 Spoke 反射进另一个云造成环路。

**双云 overlay 路由参考设计（EIGRP 双进程 + 内部 OSPF）**

```
! ===== R1（Hub-1）：云 1 用 EIGRP 100，内部用 OSPF 1 =====
router eigrp 100
 network 10.1.123.0 0.0.0.255
 redistribute ospf 1 metric 100000 10 255 1 1500   ! 把总部网段带进云 1
interface Tunnel0
 no ip split-horizon eigrp 100
 no ip redirects
 ip mtu 1400
 ip tcp adjust-mss 1360

router ospf 1
 network 10.1.0.0 0.0.0.3 area 0       ! 总部内部互联
 network 10.1.1.0 0.0.0.255 area 0      ! R1 自己的 Loopback 网段

! ===== R4（Hub-2）：云 2 用 EIGRP 200，内部同样用 OSPF 1 =====
router eigrp 200
 network 10.1.234.0 0.0.0.255
 redistribute ospf 1 metric 100000 10 255 1 1500
interface Tunnel1
 no ip split-horizon eigrp 200

! ===== R2（Spoke）：两个进程分别跑在两个隧道上 =====
router eigrp 100
 network 10.1.123.0 0.0.0.255
router eigrp 200
 network 10.1.234.0 0.0.0.255
router eigrp 100
 eigrp stub connected summary
router eigrp 200
 eigrp stub connected summary
```

**表 6-4　双云路由设计的三种方案对比**

| 方案 | 做法 | 优点 | 风险 |
| --- | --- | --- | --- |
| 两个独立进程（推荐） | 云 1 用 EIGRP 100、云 2 用 EIGRP 200，Hub 之间用内部协议 + 重分发 | 故障域清晰，两个云互不干扰 | 重分发要注意 metric 与 AD，避免次优路径与环路 |
| 同一个进程 | 两个隧道都进 EIGRP 100，Hub 之间也进同一个 AS | 配置最少 | 一个云的路由可能被 Spoke 反射进另一个云，环路风险高 |
| BGP over DMVPN | Hub 做路由反射器，两个云用不同 AS 或用不同 `update-source` | 策略最灵活，规模最大时的首选 | 配置量最大，需要设计 `next-hop-self` 与 RR 层次 |

> **重分发时必须想清楚的三件事**
>
> ① **metric**：重分发进 EIGRP 时要显式给 metric，否则默认为无穷大（路由进不去）；② **AD**：两个 EIGRP 进程都是 AD 90，路由表里只留 metric 最小的那条，切换靠路由撤销而不是靠 AD；③ **方向**：只把总部内部协议重分发进 overlay，**不要**把 overlay 学到的分支路由再重分发回内部协议，否则容易形成环路。生产环境建议用 BGP 做策略控制。

### 6.9 运营商视角：p02 那张手绘图想说什么 （课堂笔记 P2）

p02 的手绘图里，左云标注 **CT**（China Telecom，中国电信），右云标注 **CU**（China Unicom，中国联通）；洋红色连线表示"左 Hub 经电信连到两个 Spoke"，蓝色连线表示"右 Hub 经联通连到两个 Spoke"，绿色与橙色线交叉表示两条 DMVPN 隧道叠加在两条运营商链路上。这张图传达了三个设计意图：

1.  **不同运营商 = 真正的链路冗余**。同一运营商的两条线路很可能共用同一段管道或同一台局端设备，挖断一条管道两条都断；不同运营商的线路物理路由不同，单点故障概率低得多。
2.  **不要指望跨运营商负载分担**。电信与联通之间的互联质量（延迟、丢包）通常明显差于网内，所以双传输的典型用法是**主用一条、备用一条**，由路由 metric 决定谁主谁备，而不是两条各跑一半流量。
3.  **两条隧道叠加在两条链路上**，正好对应实验二的 Tunnel0（电信）与 Tunnel1（联通）。

> **主备还是负载分担**
>
> 选择依据是业务需求与链路质量：总部网段走两条链路负载分担会引入乱序（对语音/视频不利）；金融、语音类业务通常做主备。实现方式很简单：把备用云的 metric 调大（EIGRP 用 `delay` 或重分发 metric，OSPF 用 `ip ospf cost`，BGP 用 `local-preference` / MED）。

### 6.10 实验二配置检查清单 （补全）

**表 6-5　实验二配置一致性检查清单**

| 检查项 | Hub（R1 / R4） | Spoke（R2 / R3） | 不一致的后果 |
| --- | --- | --- | --- |
| `tunnel key` | 123 / 234 | Tunnel0 用 123、Tunnel1 用 234 | 不匹配则报文被丢弃或落到错误的隧道接口 |
| `ip nhrp network-id` | 123 / 234 | 同上 | 不同则不属于同一个云，无法注册 |
| overlay 网段 | `10.1.123.0/24` / `10.1.234.0/24` | 同上 | 不在同网段则 NHRP 与路由邻居都建不起来 |
| `tunnel source` | R1 `202.100.1.1`、R4 `202.100.2.4` | Gi0/0 / Gi0/1（写接口名） | 源与运营商不匹配则 underlay 不可达 |
| `tunnel vrf` | 不需要（全局路由表） | Tunnel0 写 ISP1、Tunnel1 写 ISP2 | 漏配则隧道找不到外层路由，line protocol 起不来 |
| `crypto keyring … vrf` | 全局 `crypto isakmp key` | KR1 绑 ISP1、KR2 绑 ISP2 | 错绑则 IKE 协商找不到密钥 |
| IPSec Profile | IPSEC-P（一个即可） | IPSEC-P1 / IPSEC-P2 | 引用不存在的 profile 则隧道保护不生效 |
| 每个隧道的 NHS | 不配 NHS | 每个隧道**只有一条** NHS | 多配或写错则注册失败 |
| overlay 路由进程 | 云 1 / 云 2 用不同进程 | 两个进程分别对应两个隧道 | 同进程可能引起路由反射与环路 |
| 总部 Hub 互联 | 必须配（课堂没写） | — | 不配则两个云各只能到自己的 Hub 侧网段，备份失效 |

本章小结

1.  实验二是"双云双 Hub + 双传输"：两台 Hub 各接一个运营商、各只有一个隧道接口，分支有两个物理口、两个隧道接口、两个 overlay 云。
2.  "云"由隧道接口承载（overlay 网段 + `network-id` + `tunnel key`），"传输"由物理接口与 front-door VRF 承载。
3.  经典 DMVPN 里没有"单云 + 双传输"：一个隧道接口只有一个 `tunnel source`、一个 `tunnel vrf`、一个 overlay 地址。
4.  组合②（双云双 Hub + 单传输）里两个隧道源接口相同，此时 `tunnel key` 是区分两条隧道的唯一依据。
5.  双云双 Hub 冗余的是**设备、运营商链路与云的故障域**；不能冗余的是分支自身的两个物理口同时故障。
6.  课堂没写但必须补：总部两台 Hub 之间的互联与重分发，否则两个云各只能到自己的总部网段，双传输形同虚设。
7.  两个云应使用独立的路由进程；重分发时要显式给 metric、只单向重分发。
8.  双传输的典型用法是主备而不是负载分担，因为跨运营商互联质量通常较差。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：实验二里 R4 的物理地址与实验一有什么不同？为什么？

实验一 R4 接 `202.100.1.0/24`（与 R1 同网段、同一运营商）；实验二 R4 接 `202.100.2.4`，属于 ISP2（联通）的 `202.100.2.0/24`。

**为什么：** 双传输要求两台 Hub 分别接不同的运营商，R1 接电信、R4 接联通，所以 R4 换到了另一个网段，`tunnel source` 也相应改成 `202.100.2.4`。

#### 问：为什么课堂列出的三种组合里没有"单云双 Hub + 双传输"？

因为一个隧道接口只能有一个 `tunnel source`、只能属于一个 `tunnel vrf`、只能有一个 overlay 地址。要用两条运营商链路就必须起两个隧道接口，而两个隧道接口就是两个 overlay 云。

**为什么：** 所以"双传输"在经典 DMVPN 里必然伴随"双云"。用 Loopback 做隧道源配合递归路由理论上可行，但不推荐，也不在 CCIE 实验范围内。

#### 问：组合②（双云双 Hub + 单传输）里 Spoke 的两个隧道源接口相同，为什么 `tunnel key` 变成必须？

两条 mGRE 隧道的外层源地址与目的地址完全相同，接收端单看外层 IP 头无法判断 GRE 报文属于哪个隧道，必须靠 GRE 头里的 Key 字段（RFC 2890）区分。

**为什么：** 实验二虽然两个隧道源接口不同、外层地址可以区分，但仍然写 `tunnel key`，属于良好的工程习惯。

#### 问：双云双 Hub 是不是意味着每个云里都有两台 Hub？

不是。实验二里 R1 只有 Tunnel0、R4 只有 Tunnel1，**每个云只有一台 Hub**。冗余来自"两个云互为备份"，而不是"同一个云里两个 Hub"。

**为什么：** 这也解释了为什么实验二的 Hub 上没有 `ip nhrp nhs` 互指——两台 Hub 不在同一个云里，没有互指的必要。

#### 问：如果总部两台 Hub 之间没有任何路由互通，双传输还能提供备份吗？

不能。R1 的 `10.1.1.0/24` 只在云 1 通告、R4 的 `10.1.4.0/24` 只在云 2 通告时，云 1 挂掉后分支到 `10.1.1.0/24` 的路就断了。

**为什么：** 正确做法是总部内部互联（OSPF / iBGP / 静态）让两个网段互相可见，再由每台 Hub 重分发进自己的云，使两个云都能到达全部总部网段。

#### 问：为什么建议两个云用两个独立的路由进程，而不是都放进同一个 EIGRP AS？

同进程时，一个云学到的路由可能被 Spoke 反射进另一个云，形成环路；而且两个云的故障会互相影响，失去故障隔离的意义。

**为什么：** 两个独立进程（云 1 用 EIGRP 100、云 2 用 EIGRP 200）故障域清晰。重分发时注意显式给 metric、只单向重分发。

#### 问：怎么验证双传输的备份关系真的生效？

在 Spoke 上 `show ip route 10.1.1.0` 确认主用路由出接口是 Tunnel0；然后 `shutdown Gi0/0`，再查一次路由，出接口应变成 Tunnel1 且业务不中断。

**为什么：** 如果 shutdown 后路由直接消失，说明云 2 里没有到该网段的备份路由，需要检查总部互联与重分发。

#### 问：双传输为什么通常做主备而不是负载分担？

不同运营商之间的互联质量（延迟、丢包）通常明显差于网内，两条链路各跑一半流量会带来乱序，对语音、视频类业务不利。

**为什么：** 实现主备只需把备用云的 metric 调大（EIGRP 用 delay 或重分发 metric、OSPF 用 cost、BGP 用 local-preference）。

## 07 实验二配置：Spoke 侧 front-door VRF 与 keyring vrf

> **本章目标**
>
> 读懂 p06 里 R2、R3 的 VRF 与 keyring 配置，说清 front-door VRF 到底解决了什么问题、为什么密钥必须放进 keyring 并绑定 VRF、`ip vrf forwarding` 的先后顺序为什么不能错，并掌握这一层专用的验证命令与常见故障。

### 7.1 课堂原始配置全文 （课堂笔记 P6）

p06 下半页左右两栏分别是 R2（Spoke-1）与 R3（Spoke-2）。两者的结构完全相同，只有地址不同。R2 原文如下（黄色高亮的两行是讲师强调的"第二个运营商"）：

**R2（Spoke-1）的 VRF 与 keyring 课堂原始配置**

```
ip vrf ISP1
interface GigabitEthernet0/0
 ip vrf forwarding ISP1
 ip address 61.128.1.2 255.255.255.0
 no shutdown
ip route vrf ISP1 0.0.0.0 0.0.0.0 61.128.1.254

ip vrf ISP2
interface GigabitEthernet0/1
 ip vrf forwarding ISP2
 ip address 61.128.2.2 255.255.255.0
 no shutdown
ip route vrf ISP2 0.0.0.0 0.0.0.0 61.128.2.254

crypto isakmp policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2

crypto keyring KR1 vrf ISP1
 pre-shared-key address 0.0.0.0 0.0.0.0 key cisco

crypto keyring KR2 vrf ISP2
 pre-shared-key address 0.0.0.0 0.0.0.0 key cisco

crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport

crypto ipsec profile IPSEC-P1
 set transform-set TS
crypto ipsec profile IPSEC-P2
 set transform-set TS
```

**表 7-1　R2 与 R3 的 VRF 配置差异**

| 配置项 | R2（Spoke-1） | R3（Spoke-2） |
| --- | --- | --- |
| vrf ISP1 的物理口 | Gi0/0 `61.128.1.2/24` | Gi0/0 `172.9.1.3/24` |
| vrf ISP1 的默认路由 | 下一跳 `61.128.1.254` | 下一跳 `172.9.1.254` |
| vrf ISP2 的物理口 | Gi0/1 `61.128.2.2/24` | Gi0/1 `172.9.2.3/24` |
| vrf ISP2 的默认路由 | 下一跳 `61.128.2.254` | 下一跳 `172.9.2.254` |
| crypto 部分 | 相同 | 相同 |

### 7.2 什么是 front-door VRF （补全）

VRF（Virtual Routing and Forwarding，虚拟路由转发）把一台路由器切成多个**互相隔离的路由表**。每个 VRF 有自己的路由表、自己的接口集合、自己的 CEF 转发表；接口一旦被放进某个 VRF，它就只为那个 VRF 转发流量。

在 VPN 语境里有两个 VRF 角色，务必分清：

**表 7-2　front-door VRF 与 inside VRF**

| 角色 | 英文 | 装的是什么 | 本讲是否使用 |
| --- | --- | --- | --- |
| front-door VRF（FVRF） | Front Door VRF | **传输网络（underlay）**：物理接口、运营商网段、默认路由 | **用了**：ISP1 与 ISP2 |
| inside VRF（IVRF） | Inside VRF | **业务网络（overlay）**：隧道接口、内网网段，用于 VRF-aware VPN | **没用**：隧道接口留在全局路由表 |

> **本实验的 VRF 边界**
>
> 实验二只在**传输侧**做隔离：两个物理口分别进 ISP1 与 ISP2，两个隧道接口**仍在全局路由表**里（没有 `ip vrf forwarding`）。这样做的结果是：overlay 路由（总部与分支网段）还在全局表里，配置最简单；underlay 被彻底隔离，两条运营商链路互不干扰。这是最典型的 DMVPN 双传输做法，也叫"只做 FVRF"。

命令本身很简单：

-   `ip vrf ISP1`（IOS-XE 上推荐 `vrf definition ISP1` + `address-family ipv4`）创建 VRF；
-   `ip vrf forwarding ISP1`（IOS-XE 上是 `vrf forwarding ISP1`）把接口放进 VRF；
-   `ip route vrf ISP1 0.0.0.0 0.0.0.0 61.128.1.254` 在该 VRF 的路由表里加路由。

> **最容易踩的坑：命令顺序**
>
> 在经典 IOS 上，**先配 `ip address` 再加 `ip vrf forwarding`，接口的 IP 地址会被清空**（因为地址从全局表搬到了 VRF）。所以必须**先 `ip vrf forwarding`，后 `ip address`**。课堂笔记的顺序是对的，可以直接照抄。配完用 `show ip interface brief` 确认地址还在。

### 7.3 双传输为什么必须用 front-door VRF （补全）

假设不做 VRF，两个物理口都放在全局路由表，会出现三个问题：

1.  **两条默认路由互相打架**。`ip route 0.0.0.0 0.0.0.0 61.128.1.254` 与 `ip route 0.0.0.0 0.0.0.0 61.128.2.254` 只能生效一条（metric 相同则变成等价多路径）。等价多路径意味着去往 Hub 的外层报文可能被随机送到任一条链路，而对端 Hub 只在另一条链路上可达——隧道立刻不通。
2.  **隧道封装找不到正确的出口**。GRE 封装时要查"到对端 NBMA 地址的路由"来决定外层源目地址与出接口。全局表里只有一条默认路由时，Tunnel0 与 Tunnel1 的外层查找结果完全一样，两条隧道会挤到同一条链路上。
3.  **IKE 协商无法区分来源**。两个物理口的 IKE 流量都从全局表发出，对端收到的源地址无法与"哪个云、哪个密钥"对应，密钥匹配与身份匹配都失去依据。

FVRF 把这三条一次性解决：每个 VRF 一张路由表、一条默认路由、一套出接口；隧道用 `tunnel vrf` 明确指定"我的外层路由在哪个 VRF 里查"；IKE 密钥用 `crypto keyring … vrf` 明确指定"从哪个 VRF 来的对端用哪把密钥"。

> **一句话记住**
>
> **FVRF 的作用是"让两条传输链路在路由上彻底隔离，并且让隧道与 IKE 能明确地绑定到其中一条"**。它是双传输的地基，没有它双传输一定出问题。

### 7.4 密钥为什么必须放进 keyring 并绑定 VRF （课堂笔记 P6）

实验一的写法是全局预共享密钥：

**实验一：全局预共享密钥（仅适用于全局路由表）**

```
crypto isakmp key cisco address 0.0.0.0   ! 匹配任意对端
```

实验二里 IKE 报文是从**VRF 接口**发出的，对端身份也落在那个 VRF 里，全局密钥无法按 VRF 匹配，于是改成 keyring：

**实验二：keyring 绑定 VRF**

```
crypto keyring KR1 vrf ISP1
 pre-shared-key address 0.0.0.0 0.0.0.0 key cisco   ! 从 ISP1 来的对端用 cisco

crypto keyring KR2 vrf ISP2
 pre-shared-key address 0.0.0.0 0.0.0.0 key cisco   ! 从 ISP2 来的对端用 cisco
```

`address 0.0.0.0 0.0.0.0` 是通配写法，表示"该 VRF 内任意对端地址都用这把密钥"。生产环境应逐个写对端地址（`pre-shared-key address 202.100.1.1 key X`），或改用证书。

> **关于"能不能继续用全局 crypto isakmp key"**
>
> 当 IKE 端点位于 VRF 内时，经典 IOS 需要用带 `vrf` 关键字的 keyring（或由 `crypto isakmp profile` 引用 keyring）来匹配密钥；全局 `crypto isakmp key` 只对全局路由表中的对端生效。部分 IOS-XE 版本也支持在全局密钥命令上追加 `vrf` 关键字，**不同版本语法有差异，以设备 `?` 帮助与实际协商结果为准**。课堂给出的 keyring 写法是最通用、最不容易出错的一种。

如果两个云需要**不同的密钥、不同的身份匹配策略**（生产环境的常见要求），可以再进一步用 `crypto isakmp profile` 打包：

**生产级写法：isakmp profile 打包 VRF、keyring 与身份匹配**

```
crypto keyring KR1
 pre-shared-key address 202.100.1.1 key Cisc0123

crypto isakmp profile ISAKMP-P1
 vrf ISP1                              ! 该 profile 只服务 ISP1
 keyring KR1
 match identity address 202.100.1.1 255.255.255.255 ISP1
! 可选：self-identity、initiate mode aggressive、client configuration address pool 等

crypto ipsec profile IPSEC-P1
 set transform-set TS
 set isakmp-profile ISAKMP-P1         ! 让 IPSec Profile 引用它
```

> **为什么要 isakmp profile**
>
> keyring 只能管"密钥"，`isakmp profile` 才能把**密钥、VRF、对端身份匹配、发起模式、地址池**打包成一个可被 IPSec Profile 引用的策略单元。DMVPN 里 IPSec Profile 通过 `set isakmp-profile` 引用它，隧道上的 `tunnel protection` 再引用 IPSec Profile。课堂为了简洁只用了 keyring，原理是相通的。

### 7.5 两个 IPSec Profile：为什么不是共用一个 （补全）

课堂在 Spoke 上定义了两个 profile（IPSEC-P1 与 IPSEC-P2），但两者内容完全一样（都只有 `set transform-set TS`），Hub 上则只有一个 IPSEC-P。这说明**分开写只是为了与两个隧道一一对应**，功能上完全可以用一个。

什么时候必须分开？当两个云需要**不同的 IPSec 参数**时，例如：

-   不同的转换集（一个云用 AES-256、另一个云用 AES-128）；
-   不同的 PFS 组、不同的 SA 生存期（`set pfs group2`、`set security-association lifetime seconds`）；
-   不同的 `set isakmp-profile` 或 `set ikev2-profile`（两个云用不同密钥或不同 IKE 版本）。

> **工程建议**
>
> 即使现在参数相同，也建议**按云分开定义 profile**。这样将来某个云要改算法或换 IKEv2 profile 时，只需改一处，不会牵连另一个云。命名上用 `IPSEC-P1` / `IPSEC-P2` 与 `tunnel key 123` / `234` 对应，可读性最好。

### 7.6 VRF 里除了默认路由还需要什么 （补全）

课堂只写了 `ip route vrf ISPx 0.0.0.0 0.0.0.0 <网关>`。对 DMVPN 来说，这**已经够了**：underlay 的唯一要求是"本端 NBMA 与对端 Hub 的 NBMA 互相可达"，一条默认路由覆盖全部公网地址。原因：

-   FVRF 里只需要**去往对端 NBMA 的路由**，不需要知道任何 overlay 网段；
-   运营商之间的互联（ISP1 与 ISP2 互相可达）由运营商负责，实验里两台 ISP 路由器只要各自有到对方的路由即可；
-   VRF 接口的 ARP、广播照常工作，下一跳 `.254` 的解析由二层完成。

> **实验提示：两个运营商之间要互通**
>
> 实验里 ISP1 与 ISP2 是两台独立路由器，**必须让它们互相可达**（否则 R2 的 ISP1 侧到不了 R4 的 `202.100.2.4`）。最省事的做法是给两台 ISP 之间连一根线并跑一个动态协议，或者在两台 ISP 上各写一条到对方网段的静态路由。这一步课堂没有给配置，但它是实验能否跑通的前提。

### 7.7 验证：VRF 这一层怎么看 （补全）

**表 7-3　front-door VRF 相关验证命令**

| 命令 | 看什么 | 正常输出 |
| --- | --- | --- |
| `show ip vrf`（IOS-XE 用 `show vrf`） | VRF 列表与接口归属 | ISP1 含 Gi0/0、ISP2 含 Gi0/1 |
| `show ip route vrf ISP1` | 该 VRF 的路由表 | 有 `S* 0.0.0.0/0 via 61.128.1.254` 与直连 `61.128.1.0/24` |
| `show ip interface Gi0/0` | 接口是否在 VRF 里 | 出现 `VPN Routing/Forwarding "ISP1"`，地址未被清空 |
| `ping vrf ISP1 202.100.1.1 source 61.128.1.2` | underlay 可达性 | 5 个包全通；**必须带 `vrf` 关键字** |
| `traceroute vrf ISP1 202.100.1.1` | 路径是否正确 | 第一跳是 `61.128.1.254` |
| `show crypto keyring` | keyring 与 VRF 绑定关系 | 能看到 KR1 关联 ISP1、KR2 关联 ISP2 |
| `show ip cef vrf ISP1 202.100.1.1` | 外层转发表项 | 下一跳 `61.128.1.254`、出接口 Gi0/0 |

**VRF 层验证输出（示意）**

```
R2#show ip route vrf ISP1
Routing Table: ISP1
Gateway of last resort is 61.128.1.254 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 61.128.1.254
      61.128.1.0/24 is directly connected, GigabitEthernet0/0

R2#ping vrf ISP1 202.100.1.1 source 61.128.1.2
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 202.100.1.1, timeout is 2 seconds:
Packet sent with a source address of 61.128.1.2
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/2/4 ms
```

> **验证顺序提醒**
>
> 第 5 章的六层顺序在双传输下变成**两遍**：先用 `ping vrf ISP1 …` 与 `ping vrf ISP2 …` 分别确认两条 underlay，再分别看两个隧道的 IKE、IPSec、NHRP 与路由。**漏掉 `vrf` 关键字的 ping 会被全局路由表处理**，结果完全不对，这是双传输排错里最高频的低级错误。

### 7.8 常见错误对照表 （补全）

**表 7-4　front-door VRF 与 keyring 的常见故障**

| 现象 | 最可能的原因 | 验证命令 | 处理 |
| --- | --- | --- | --- |
| 接口地址丢失、`show ip interface brief` 显示空 | 先配地址后加 `ip vrf forwarding` | `show ip interface Gi0/0` | 重新在接口下配 `ip address` |
| `ping vrf ISP1` 不通，接口是 up 的 | VRF 里缺默认路由，或网关地址写错 | `show ip route vrf ISP1` | 补 `ip route vrf ISP1 0.0.0.0 0.0.0.0 <网关>` |
| 两个 ISP 之间不通 | ISP1 与 ISP2 之间没有路由 | 在 ISP 上 `show ip route` | 补互联链路与路由 |
| underlay 通但 ISAKMP SA 起不来 | keyring 没带 `vrf`，或绑错 VRF | `show crypto keyring`、`debug crypto isakmp` | keyring 加上正确的 VRF |
| 一阶段成功、二阶段失败 | `tunnel protection` 引用的 profile 不存在或转换集不匹配 | `show crypto ipsec sa`、`debug crypto ipsec` | 对齐 profile 与 transform-set |
| 隧道接口 line protocol down | 漏配 `tunnel vrf`（外层路由查不到） | `show interface Tunnel0` | 补 `tunnel vrf ISP1` |
| 两条隧道都从同一个物理口出去 | 两个物理口在同一个 VRF，或 `tunnel source` 写错 | `show ip cef vrf ISP1`、`show interface Tunnel1` | 核对 VRF 归属与 `tunnel source` |
| 改了 VRF 后全网路由消失 | 把 overlay 隧道接口也放进了 VRF | `show ip route`、`show ip route vrf ISP1` | 隧道接口应留在全局表（本实验只做 FVRF） |

本章小结

1.  front-door VRF（FVRF）装的是**传输网络**：物理接口、运营商网段、默认路由；inside VRF 装的是业务网络，本实验没有用。
2.  本实验只做 FVRF：两个物理口分别进 ISP1、ISP2，**隧道接口留在全局路由表**。
3.  双传输必须用 FVRF 的三个理由：避免两条默认路由打架、让隧道外层查找有确定出口、让 IKE 协商能按 VRF 区分密钥与身份。
4.  命令顺序必须是**先 `ip vrf forwarding` 后 `ip address`**，否则地址会被清空。
5.  IKE 端点在 VRF 内时，密钥要放进 `crypto keyring <名字> vrf <VRF>`；需要更细的身份匹配时用 `crypto isakmp profile` 打包。
6.  Spoke 上两个 IPSec Profile 只是与两个隧道一一对应，内容相同时用一个也能工作，但分开更利于将来按云调整。
7.  VRF 里只需一条默认路由；验证时**所有 ping / traceroute 都要带 `vrf` 关键字**。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：front-door VRF 与 inside VRF 有什么区别？本实验用了哪个？

FVRF 装的是传输网络（物理接口、运营商网段、默认路由），IVRF 装的是业务网络（隧道接口、内网网段）。本实验**只用了 FVRF**：两个物理口进 ISP1、ISP2，隧道接口留在全局路由表。

**为什么：** 只做 FVRF 配置最简单，overlay 路由仍在全局表里，不需要 VRF-aware 的路由协议。

#### 问：如果两个物理口都放在全局路由表、不做 VRF，会出什么问题？

三个问题：① 两条默认路由只能生效一条（或变成等价多路径导致封装选错出口）；② 两条隧道的外层路由查找结果相同，会挤到同一条链路；③ IKE 协商无法按链路区分密钥与身份。

**为什么：** FVRF 让每个 VRF 有独立的路由表、出接口与密钥匹配，双传输才成立。

#### 问：为什么 `ip vrf forwarding` 必须写在 `ip address` 之前？

经典 IOS 上，把接口加入 VRF 时会清空接口上已有的 IP 地址（地址要从全局路由表搬到 VRF）。先配地址再加 VRF，地址就没了。

**为什么：** 配完用 `show ip interface brief` 确认地址还在。课堂笔记的顺序（先 vrf forwarding 后 ip address）是正确的。

#### 问：为什么实验二不能用全局 `crypto isakmp key cisco address 0.0.0.0`，而要用 `crypto keyring KR1 vrf ISP1`？

因为 IKE 报文从 VRF 接口发出、对端身份也落在该 VRF 里，全局密钥只对全局路由表中的对端生效，无法按 VRF 匹配。keyring 可以显式绑定 VRF。

**为什么：** 部分 IOS-XE 版本也支持在全局密钥命令上追加 `vrf` 关键字，语法随版本而异，以设备实际帮助为准。keyring 是最通用的写法。

#### 问：Spoke 上为什么要定义两个 IPSec Profile？能不能只用一个？

课堂的两个 profile 内容完全相同，只为与两个隧道一一对应，功能上用一个也可以。当两个云需要不同转换集、PFS、生存期或不同 IKE profile 时才必须分开。

**为什么：** 工程上仍建议按云分开定义，将来调整某个云的参数时不会牵连另一个云。

#### 问：VRF 里除了默认路由还需要别的路由吗？为什么？

不需要。DMVPN 的 underlay 只要求"本端 NBMA 与对端 Hub 的 NBMA 互相可达"，一条默认路由覆盖全部公网地址；overlay 网段完全不在 VRF 里。

**为什么：** 但要注意实验环境里 ISP1 与 ISP2 两台路由器之间必须互相可达，否则 R2 的 ISP1 侧到不了 R4 的 202.100.2.4。

#### 问：在双传输环境里验证 underlay 时，ping 命令要注意什么？

必须带 `vrf` 关键字，例如 `ping vrf ISP1 202.100.1.1 source 61.128.1.2`，两条链路分别验证。

**为什么：** 漏掉 `vrf` 时 ping 会走全局路由表，结果完全不代表 VRF 里的实际可达性，是双传输排错里最高频的低级错误。

#### 问：隧道接口 line protocol 一直 down，且 VRF 与 keyring 都配对了，最可能漏了什么？

最可能漏配 `tunnel vrf`：隧道接口本身在全局路由表，但外层目的地址只能在 ISP1 / ISP2 的 VRF 里查到，不指定 VRF 就查不到外层路由，隧道起不来。

**为什么：** `tunnel vrf` 的作用就是告诉隧道"外层路由在哪个 VRF 里查"，详见第 8 章。

## 08 实验二配置：tunnel key、tunnel vrf 与双 Profile

> **本章目标**
>
> 逐行读懂 Spoke 的两个隧道接口与 Hub 的隧道接口，彻底弄清 `tunnel vrf` 到底改变了哪一步查找、`tunnel key` 在接收端起什么作用、Hub 侧为什么不需要 VRF 与 NHS，并补齐课堂没写的 Hub 物理口、overlay 路由与总部互联。

### 8.1 课堂原始配置：Spoke 的两个隧道 （课堂笔记 P6、P7）

Spoke 的隧道配置跨了两页：p06 末尾给出 Tunnel0 的开头，p07 顶部接着给出 Tunnel0 的末尾与整个 Tunnel1。合起来 R2 的原文是：

**R2（Spoke-1）两个隧道接口的课堂原始配置**

```
interface Tunnel0
 tunnel source GigabitEthernet0/0
 tunnel mode gre multipoint
 tunnel key 123
 tunnel vrf ISP1
 tunnel protection ipsec profile IPSEC-P1
 ip address 10.1.123.2 255.255.255.0
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast
 ip nhrp shortcut

interface Tunnel1
 tunnel source GigabitEthernet0/1
 tunnel mode gre multipoint
 tunnel key 234
 tunnel vrf ISP2
 tunnel protection ipsec profile IPSEC-P2
 ip address 10.1.234.2 255.255.255.0
 ip nhrp network-id 234
 ip nhrp nhs 10.1.234.4 nbma 202.100.2.4 multicast
 ip nhrp shortcut
```

R3 与 R2 完全同构，只有隧道地址变成 `10.1.123.3` 与 `10.1.234.3`（p07 右上角可见 `ip address 10.1.234.3 255.255.255.0`、`ip nhrp nhs 10.1.234.4 nbma 202.100.2.4 multicast`）。

**表 8-1　Tunnel0 与 Tunnel1 逐行对照**

| 配置行 | Tunnel0（云 1） | Tunnel1（云 2） | 说明 |
| --- | --- | --- | --- |
| `tunnel source` | Gi0/0 | Gi0/1 | 两条隧道分别绑两条物理链路 |
| `tunnel mode` | `gre multipoint` | `gre multipoint` | 相同 |
| `tunnel key` | 123 | 234 | 区分两个云，接收端据此选隧道 |
| `tunnel vrf` | ISP1 | ISP2 | 外层路由在哪个 VRF 里查 |
| `tunnel protection` | IPSEC-P1 | IPSEC-P2 | 两个 profile 内容相同 |
| `ip address` | `10.1.123.2/24` | `10.1.234.2/24` | 两个 overlay 网段 |
| `ip nhrp network-id` | 123 | 234 | NHRP 层面的云标识 |
| `ip nhrp nhs` | `10.1.123.1 nbma 202.100.1.1` | `10.1.234.4 nbma 202.100.2.4` | 每个隧道**只有一条** NHS |
| `ip nhrp shortcut` | 有 | 有 | 两个云都启用 Phase 3 |

### 8.2 `tunnel vrf`：它到底改变了哪一步 （补全）

这是实验二最核心、也最容易被死记的一行。`tunnel vrf ISP1` 回答的是一个非常具体的问题：**封装时，外层目的地址（对端 NBMA）的路由，去哪张路由表里查？**

把一次 Spoke → Hub 的报文拆成六步看：

**图 8-1　双 VRF 下的封装与查找流程**

```mermaid
flowchart TD
  A["内层报文<br/>目的 10.1.1.1"] --> B["查全局路由表<br/>出接口 Tunnel0"]
  B --> C["NHRP 解析<br/>10.1.123.1 映射到 202.100.1.1"]
  C --> D["GRE 封装<br/>外层源取自 tunnel source"]
  D --> E["外层路由查找<br/>在 tunnel vrf ISP1 里查"]
  E --> F["命中 VRF 默认路由<br/>出接口 Gi0/0"]
  F --> G["tunnel protection 加密<br/>密钥取自 keyring KR1"]
```

关键在第五步：**外层路由查找发生在 `tunnel vrf` 指定的 VRF 里**，而不是全局路由表。隧道接口本身（overlay）仍然在全局表里，所以内层路由与 overlay 路由协议都不受影响。

**表 8-2　配与不配 `tunnel vrf` 的差别**

| 情况 | 外层路由在哪查 | 结果 |
| --- | --- | --- |
| 配了 `tunnel vrf ISP1` | ISP1 的路由表（默认路由指向 `61.128.1.254`） | 外层从 Gi0/0 发出，隧道正常 |
| 不配 `tunnel vrf` | 全局路由表（没有到 `202.100.1.1` 的路由） | 外层查找失败，隧道 line protocol down 或报文被丢弃 |
| 配成 `tunnel vrf ISP2`（写错） | ISP2 的路由表 | 外层从 Gi0/1 发出，源地址变成 `61.128.2.2`，与 NHS 记录的 NBMA 不符，注册与协商都会失败 |

> **三句话记住 tunnel vrf**
>
> ① 它只影响**外层（underlay）**路由查找，不影响 overlay；② 它让隧道与某一条传输链路绑定，这是双传输的"绑定器"；③ 它与 `tunnel source` 是**配合关系**：`tunnel source` 决定外层源地址与出接口的来源，`tunnel vrf` 决定外层路由用哪张表查，两者必须指向同一个 VRF，否则会出现"源在 ISP1、路由走 ISP2"的错配。

### 8.3 `tunnel key`：接收端靠它选隧道 （补全）

第 1.2 节已经给出 GRE 头部：RFC 2890 在基本头之后增加了可选的 **Key 字段（32 位）**与 Sequence Number 字段。`tunnel key 123` 就是让 IOS 在发出的 GRE 头里写入 Key = 123。

接收端的行为：收到一条 GRE 报文时，用"外层源目地址 + Key"去匹配本机的隧道接口。匹配上了才把内层报文交给对应隧道接口处理；匹配不上直接丢弃。这就是**同一对 NBMA 地址之间能跑多条隧道**的原因（第 6.5 节的组合②）。

**表 8-3　`tunnel key` 的关键性质**

| 性质 | 说明 |
| --- | --- |
| 必须两端一致 | 本端 `tunnel key 123`、对端也是 `tunnel key 123` 才能互通；写错的现象是"隧道 up、SA up、但业务不通" |
| 不是加密 | Key 只是明文的标识字段，**不提供任何安全性**，安全性由 IPSec 负责 |
| 与 `network-id` 独立 | `network-id` 是 NHRP 层面的云标识，`tunnel key` 是 GRE 层面的隧道标识，两者功能不同；习惯写成相同数值只是为了好记 |
| 不影响路由 | 它只参与隧道报文的分拣，不参与任何路由计算 |
| 不加会怎样 | 外层源目地址不同的隧道（本实验）不加也能工作；外层地址相同的隧道（组合②）不加就**必然冲突** |

> **易错点：Key 不匹配的现象很隐蔽**
>
> Key 不匹配时，隧道接口是 up 的、NHRP 也可能注册成功（控制面报文如果也走同一条隧道则同样会被丢弃，所以多数情况下注册也会失败），但**数据面完全不通**。排查方法：在接收端开 `debug tunnel` 或 `debug ip packet` 看 GRE 报文是否因为 Key 不匹配被丢弃；最快的办法是把两端的 `tunnel key` 逐字核对一遍。

### 8.4 Hub 侧配置逐行解读 （课堂笔记 P6）

**R1（Hub-1）与 R4（Hub-2）课堂原始配置**

```
! ===== R1（Hub-1）：只有一个隧道，接电信 =====
crypto isakmp policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2
crypto isakmp key cisco address 0.0.0.0
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS
interface Tunnel0
 tunnel source 202.100.1.1
 tunnel mode gre multipoint
 tunnel key 123
 tunnel protection ipsec profile IPSEC-P
 ip address 10.1.123.1 255.255.255.0
 ip nhrp network-id 123
 ip nhrp map multicast dynamic
 ip nhrp redirect

! ===== R4（Hub-2）：只有一个隧道，接联通 =====
! crypto 部分与 R1 完全相同（全局 isakmp key + IPSEC-P）
interface Tunnel1
 tunnel source 202.100.2.4
 tunnel mode gre multipoint
 tunnel key 234
 tunnel protection ipsec profile IPSEC-P
 ip address 10.1.234.4 255.255.255.0
 ip nhrp network-id 234
 ip nhrp map multicast dynamic
 ip nhrp redirect
```

**表 8-4　实验二 Hub 与实验一 Hub 的差别**

| 配置项 | 实验一 Hub | 实验二 Hub | 为什么 |
| --- | --- | --- | --- |
| `ip nhrp nhs` | 有，指向另一台 Hub | **没有** | 两台 Hub 不在同一个云里，没有互指的必要 |
| `tunnel key` | 没有 | **有**（123 / 234） | 区分两个云，与 Spoke 侧保持一致 |
| `tunnel vrf` | 没有 | **没有** | Hub 只有一条传输链路，全局路由表足够 |
| 隧道编号 | 两台都是 Tunnel0 | R1 用 Tunnel0、R4 用 Tunnel1 | 纯人为习惯；Spoke 靠 `nhs` 的隧道地址定位，与编号无关 |
| 预共享密钥 | 全局 `crypto isakmp key` | Hub 仍是全局 `crypto isakmp key`，Spoke 用 keyring vrf | 两端密钥值一致即可，形式可以不同 |
| IPSec Profile | 一个 IPSEC-P | Hub 一个 IPSEC-P，Spoke 两个 | Hub 只需要一个 |

> **两处需要理解的不对称**
>
> ① **Hub 用全局密钥、Spoke 用 keyring vrf**：Hub 的 IKE 端点在全局路由表里，Spoke 的在 VRF 里，只要双方密钥值相同（都是 `cisco`）即可协商成功；个别 IOS 版本对密钥形式更严格，若协商失败可把 Hub 也改成 keyring 并绑定对应 VRF，**以设备实际协商结果为准**。② **R4 用 Tunnel1**：隧道编号没有任何协议意义，只是配置习惯；但 Spoke 的 NHS 必须写 R4 的隧道地址 `10.1.234.4` 与 NBMA `202.100.2.4`，与编号无关。

### 8.5 课堂没写、Hub 侧必须补的四块配置 （补全）

**R1（Hub-1）完整配置（课堂配置 + 补全）**

```
! ===== 物理口与 underlay =====
interface GigabitEthernet0/0
 ip address 202.100.1.1 255.255.255.0
 no shutdown
interface Loopback0
 ip address 10.1.1.1 255.255.255.0
ip route 0.0.0.0 0.0.0.0 202.100.1.254      ! 指向 ISP1 的网关

! ===== crypto（课堂配置）=====
crypto isakmp policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2
crypto isakmp key cisco address 0.0.0.0
crypto isakmp keepalive 10 3              ! 补：DPD，加快故障发现
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS

! ===== 隧道（课堂配置 + 建议项）=====
interface Tunnel0
 ip address 10.1.123.1 255.255.255.0
 no ip redirects                           ! 补：mGRE 上不要发 ICMP Redirect
 ip mtu 1400                                ! 补：给 GRE+IPSec 开销留余量
 ip tcp adjust-mss 1360                     ! 补：避免大包分片
 ip nhrp network-id 123
 ip nhrp map multicast dynamic
 ip nhrp redirect
 tunnel source 202.100.1.1
 tunnel mode gre multipoint
 tunnel key 123
 tunnel protection ipsec profile IPSEC-P

! ===== 总部内部互联（课堂没写，第 6.7 节）=====
interface GigabitEthernet0/1
 ip address 10.1.0.1 255.255.255.252
router ospf 1
 network 10.1.0.0 0.0.0.3 area 0
 network 10.1.1.0 0.0.0.255 area 0

! ===== overlay 路由（课堂没写，第 6.8 节）=====
router eigrp 100
 network 10.1.123.0 0.0.0.255
 redistribute ospf 1 metric 100000 10 255 1 1500
interface Tunnel0
 no ip split-horizon eigrp 100
```

**表 8-5　课堂没写、但实验二必须补的配置**

| 缺什么 | 配在哪 | 不配的后果 |
| --- | --- | --- |
| 物理口地址与默认路由 | 所有设备 | underlay 不通，隧道起不来 |
| Loopback 地址 | 所有设备 | 没有业务网段可测 |
| 总部两台 Hub 的互联与路由 | R1、R4 | 两个云各只能到自己的总部网段，双传输备份失效 |
| overlay 路由协议 | 所有设备 | 分支之间与分支到总部都不通 |
| `no ip split-horizon`（EIGRP） | Hub 隧道口 | Spoke 之间互相学不到路由 |
| `ip mtu` / `ip tcp adjust-mss` | 所有隧道口 | 小包通、大包不通 |
| `no ip redirects` | 所有隧道口 | 可能产生误导性的 ICMP Redirect |
| `crypto isakmp keepalive` | 所有设备 | 对端挂掉后 SA 要等很久才被清除 |
| ISP1 与 ISP2 之间的路由 | 两台 ISP | 跨运营商的 NBMA 不可达 |

### 8.6 Spoke 完整配置模板（实验二） （补全）

**R2（Spoke-1）完整配置（课堂配置 + 补全）**

```
! ===== 两个 front-door VRF =====
ip vrf ISP1
ip vrf ISP2

! ===== 物理口（注意顺序：先 vrf forwarding，后 ip address）=====
interface GigabitEthernet0/0
 ip vrf forwarding ISP1
 ip address 61.128.1.2 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip vrf forwarding ISP2
 ip address 61.128.2.2 255.255.255.0
 no shutdown
interface Loopback0
 ip address 10.1.2.2 255.255.255.0

! ===== underlay 路由：每个 VRF 一条默认路由 =====
ip route vrf ISP1 0.0.0.0 0.0.0.0 61.128.1.254
ip route vrf ISP2 0.0.0.0 0.0.0.0 61.128.2.254

! ===== crypto =====
crypto isakmp policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2
crypto isakmp keepalive 10 3
crypto keyring KR1 vrf ISP1
 pre-shared-key address 0.0.0.0 0.0.0.0 key cisco
crypto keyring KR2 vrf ISP2
 pre-shared-key address 0.0.0.0 0.0.0.0 key cisco
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P1
 set transform-set TS
crypto ipsec profile IPSEC-P2
 set transform-set TS

! ===== 云 1 隧道（电信）=====
interface Tunnel0
 ip address 10.1.123.2 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip tcp adjust-mss 1360
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast
 ip nhrp shortcut
 tunnel source GigabitEthernet0/0
 tunnel mode gre multipoint
 tunnel key 123
 tunnel vrf ISP1
 tunnel protection ipsec profile IPSEC-P1

! ===== 云 2 隧道（联通）=====
interface Tunnel1
 ip address 10.1.234.2 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip tcp adjust-mss 1360
 ip nhrp network-id 234
 ip nhrp nhs 10.1.234.4 nbma 202.100.2.4 multicast
 ip nhrp shortcut
 tunnel source GigabitEthernet0/1
 tunnel mode gre multipoint
 tunnel key 234
 tunnel vrf ISP2
 tunnel protection ipsec profile IPSEC-P2

! ===== overlay 路由：两个云两个进程 =====
router eigrp 100
 network 10.1.123.0 0.0.0.255
 eigrp stub connected summary
router eigrp 200
 network 10.1.234.0 0.0.0.255
 eigrp stub connected summary
```

> **实验提示**
>
> 配置顺序建议：① 先配 VRF 与物理口，`ping vrf ISP1 202.100.1.1` 与 `ping vrf ISP2 202.100.2.4` 都通；② 再配 crypto 与隧道，`show crypto isakmp sa` 出现两行 `QM_IDLE`；③ 再配 NHRP，`show ip nhrp nhs` 两个隧道各出现一行 `RE`；④ 最后配 overlay 路由与总部互联，验证备份切换。**每一步都验证通过再进下一步**，否则后面出问题很难定位。

### 8.7 隧道这一层的常见错误对照 （补全）

**表 8-6　实验二隧道层常见故障**

| 现象 | 最可能的原因 | 验证命令 | 处理 |
| --- | --- | --- | --- |
| Tunnel1 line protocol down | 漏配 `tunnel vrf ISP2`，或 VRF 里缺默认路由 | `show interface Tunnel1`、`show ip route vrf ISP2` | 补 `tunnel vrf` 与 VRF 路由 |
| 隧道 up、SA up，但业务不通 | `tunnel key` 两端不一致 | 两端逐字核对；`debug tunnel` | 统一 key |
| 注册失败、`req-failed` 增长 | `tunnel vrf` 与 `tunnel source` 指向不同 VRF；NHS 的 nbma 写错 | `show ip nhrp nhs detail`、`show ip cef vrf ISP1` | 让两者指向同一 VRF，核对 nbma |
| 云 2 的流量跑到云 1 的链路上 | `tunnel source` 写成同一个接口 | `show interface Tunnel1`、`show ip cef vrf ISP2` | 改成 Gi0/1 |
| NHRP 完全没有条目 | `network-id` 与 Hub 不一致；`tunnel key` 不一致 | `show dmvpn`、`show ip nhrp` | 逐项对齐 |
| 两个隧道只有一个能注册 | 另一个隧道的 keyring 绑错 VRF 或密钥不一致 | `show crypto keyring`、`debug crypto isakmp` | 修正 keyring 绑定 |
| Hub 上看不到某个 Spoke | Spoke 的 `ip nhrp nhs` 指向了错误的隧道地址或 nbma | Hub 上 `show dmvpn` | 修正 NHS |
| 切换到备用云后业务仍不通 | 总部两台 Hub 之间没有路由互通 | `show ip route 10.1.1.0`（Spoke 上） | 补总部互联与重分发 |

本章小结

1.  Spoke 两个隧道接口与两条物理链路、两个 VRF、两个 overlay 一一对应：Tunnel0 → Gi0/0 → ISP1 → 10.1.123.0/24 → key 123 → IPSEC-P1。
2.  `tunnel vrf` 决定**外层路由在哪张表里查**，必须与 `tunnel source` 指向同一个 VRF；不配则隧道起不来。
3.  `tunnel key` 写入 GRE 头的 Key 字段（RFC 2890），接收端靠它把报文分到正确的隧道；两端必须一致，它**不提供安全性**。
4.  Hub 侧不需要 `tunnel vrf`（只有一个传输）也不需要 `ip nhrp nhs`（不在同一个云），但必须写 `tunnel key`、`map multicast dynamic` 与 `redirect`。
5.  R4 用 Tunnel1 只是命名习惯；Spoke 靠 NHS 的隧道地址与 nbma 定位，与隧道编号无关。
6.  课堂没写但必须补：物理口与默认路由、Loopback、总部互联、overlay 路由、MTU/MSS、DPD。
7.  配置顺序建议：underlay → crypto 与隧道 → NHRP → overlay 路由，每一步都验证通过再进下一步。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：`tunnel vrf ISP1` 到底改变了封装流程里的哪一步？

它决定**外层目的地址（对端 NBMA）的路由在哪张路由表里查**。配了 `tunnel vrf ISP1` 就去 ISP1 的路由表里查，命中 VRF 默认路由后从 Gi0/0 发出。

**为什么：** 它只影响 underlay 查找，不影响 overlay——隧道接口本身仍在全局路由表里，所以内层路由与 overlay 路由协议都不受影响。

#### 问：如果 `tunnel vrf` 漏配，会看到什么现象？

外层路由在全局路由表里查不到（全局表没有到 `202.100.1.1` 的路由），隧道 line protocol 起不来或报文被丢弃。

**为什么：** 如果把 `tunnel vrf` 写错成另一个 VRF，外层会从另一条链路发出，源地址与 NHS 记录的 NBMA 不符，注册与协商同样失败。

#### 问：`tunnel key` 在接收端起什么作用？它提供安全性吗？

发送端把 key 值写进 GRE 头的 Key 字段（RFC 2890），接收端用"外层源目地址 + Key"匹配本机隧道接口，匹配不上就丢弃。它只是明文标识，**不提供任何安全性**，安全性由 IPSec 负责。

**为什么：** 两端 key 不一致时现象很隐蔽：隧道 up、SA 可能 up，但数据面完全不通。

#### 问：`tunnel key` 与 `ip nhrp network-id` 是一回事吗？

不是。`network-id` 是 NHRP 层面的"云标识"，决定哪些设备能互相注册；`tunnel key` 是 GRE 层面的"隧道标识"，决定报文落到哪个隧道接口。两者功能独立，习惯写成相同数值只是为了好记。

**为什么：** 组合②（双云单传输）里两个隧道外层地址相同，key 是区分它们的唯一依据；network-id 不参与报文分拣。

#### 问：实验二的 Hub 上为什么不需要 `tunnel vrf` 和 `ip nhrp nhs`？

Hub 只有一条传输链路、只有一个隧道接口，全局路由表足够，不需要 `tunnel vrf`；两台 Hub 分属两个云，不在同一个 overlay 里，没有互指 NHS 的必要。

**为什么：** Hub 上必须写的是 `tunnel key`、`ip nhrp map multicast dynamic` 与 `ip nhrp redirect`。

#### 问：Hub 用全局 `crypto isakmp key`、Spoke 用 `crypto keyring … vrf`，这样能协商成功吗？

能。Hub 的 IKE 端点在全局路由表、Spoke 的在 VRF 里，双方只要密钥值相同（都是 `cisco`）即可匹配成功。

**为什么：** 个别 IOS 版本对密钥形式要求更严格；若协商失败，可把 Hub 也改成 keyring 并绑定对应 VRF，以设备实际协商结果为准。

#### 问：R4 用的是 Tunnel1 而不是 Tunnel0，这会影响 Spoke 的配置吗？

不影响。隧道编号没有任何协议意义，Spoke 是靠 `ip nhrp nhs 10.1.234.4 nbma 202.100.2.4` 定位 Hub 的，与对端隧道编号无关。

**为什么：** 真正必须对应的是：隧道地址、NBMA 地址、network-id 与 tunnel key 四项。

#### 问：把课堂配置原样敲完、隧道与 NHRP 都正常，但云 1 断掉后业务就断了，可能缺什么？

最可能缺总部两台 Hub 之间的互联与重分发：`10.1.1.0/24` 只在云 1 通告，云 1 断掉后没有备份路径。

**为什么：** 其次是 overlay 路由没配、Hub 上没关水平分割。用 `show ip route 10.1.1.0` 看是否有两条候选路径来判断。

## 09 实验二验证、双传输故障演练与排错

> **本章目标**
>
> 把第 5 章的六层验证法扩展到双传输：学会在两个 VRF、两个隧道、两个路由进程下分别看输出，独立完成三次故障演练（断链路、断 Hub、断总部互联），并掌握双传输特有的排错对照表与 debug 清单。

### 9.1 双传输下的验证顺序：同样的六层，走两遍

第 5.1 节的六层顺序在双传输下完全不变，但每层都要**按云分别验证**，而且 underlay 层的命令必须带 `vrf` 关键字：

**表 9-1　双传输的验证顺序**

| 层 | 云 1（电信 / ISP1 / Tunnel0） | 云 2（联通 / ISP2 / Tunnel1） | 正常标准 |
| --- | --- | --- | --- |
| ① underlay | `ping vrf ISP1 202.100.1.1 source 61.128.1.2` | `ping vrf ISP2 202.100.2.4 source 61.128.2.2` | 5 个包全通 |
| ② IKE 一阶段 | `show crypto isakmp sa` 里 dst `202.100.1.1` | dst `202.100.2.4` | 两行 `QM_IDLE` / `ACTIVE` |
| ③ IPSec 二阶段 | `show crypto ipsec sa interface Tunnel0` | `show crypto ipsec sa interface Tunnel1` | prot 47，encaps / decaps 同步增长 |
| ④ NHRP | `show dmvpn` 的 Tunnel0 段 | Tunnel1 段 | 每个隧道一条 NHS，状态 `UP` / `RE` |
| ⑤ overlay 路由 | `show ip eigrp neighbors` 里 Tunnel0 的邻居 | Tunnel1 的邻居 | 两个进程各有邻居 |
| ⑥ 数据面 | `ping 10.1.1.1 source 10.1.2.2` | 断掉云 1 后再 ping 一次 | 两次都通，且路径不同 |

> **一句话记住**
>
> 双传输的验证就是**"把实验一的验证做两遍" + "最后做一次切换演练"**。只验证主用云而不验证备用云，是最常见的验收漏洞——备份路径往往是坏的，只是平时没被用到。

### 9.2 `show dmvpn`：两个隧道段怎么读

**Spoke 上 show dmvpn 的双隧道输出（示意）**

```
R2#show dmvpn
Legend: Attrb --> S - Static, D - Dynamic, I - Incomplete
        N - NATed, L - Local, X - No Socket
        T1 - Route Installed, T2 - Nexthop-override
        C - CTS Capable

# Ent --> Number of NHRP entries with the same NBMA peer
NHS Status: E --> Expecting Replies, R --> Responding, W --> Waiting
UpDn Time --> Up or Down Time for a Tunnel

==========================================================================
Interface: Tunnel0, IPv4 NHRP Details
Type:Spoke, NHRP Peers:1,

 # Ent  Peer NBMA Addr Peer Tunnel Addr  State  UpDn Tm Attrb
 ----- --------------- ---------------  -----  -------- -----
     1 202.100.1.1          10.1.123.1    UP 00:10:00     S

==========================================================================
Interface: Tunnel1, IPv4 NHRP Details
Type:Spoke, NHRP Peers:1,

 # Ent  Peer NBMA Addr Peer Tunnel Addr  State  UpDn Tm Attrb
 ----- --------------- ---------------  -----  -------- -----
     1 202.100.2.4          10.1.234.4    UP 00:09:12     S
```

**表 9-2　双传输下 `show dmvpn` 的读法**

| 观察点 | 正常值 | 异常说明 |
| --- | --- | --- |
| 出现了几个 `Interface:` 段 | 两个（Tunnel0、Tunnel1） | 只有一个说明某个隧道没起来 |
| 每个段的 `Type` | Spoke 上为 `Spoke`，Hub 上为 `Hub` | 角色不对说明 `nhs` / `map multicast dynamic` 配错 |
| `NHRP Peers` | Spoke 上为 1（只有一条 NHS） | 大于 1 说明触发了 Spoke-to-Spoke 动态隧道，属正常 |
| `Attrb` 为 `S` | Spoke 上指向 NHS 的静态映射（由 `nhs … nbma` 生成） | `D` 是动态学到的；`I` 不完整、`X` 无 socket 都要排查 |
| `Peer NBMA Addr` | 与 Hub 物理口地址一致 | 不一致说明 `nbma` 写错或 `tunnel vrf` 写错 |
| `UpDn Tm` | 持续增长 | 反复归零说明隧道在震荡 |

Hub 上的输出只有**一个** `Interface:` 段（R1 是 Tunnel0、R4 是 Tunnel1），里面列出所有注册上来的 Spoke，属性应为 `D`（动态注册）。

### 9.3 NHRP 层的两个命令

**Spoke 上 show ip nhrp 与 show ip nhrp nhs（示意）**

```
R2#show ip nhrp
10.1.123.1/32 via 10.1.123.1
   Tunnel0 created 00:10:00, never expire
   Type: static, Flags: nhop
   NBMA address: 202.100.1.1

10.1.234.4/32 via 10.1.234.4
   Tunnel1 created 00:09:12, never expire
   Type: static, Flags: nhop
   NBMA address: 202.100.2.4

R2#show ip nhrp nhs
Legend: E=Expecting replies, R=Responding, W=Waiting, D=Dynamic

Tunnel0:
    10.1.123.1  RE  priority = 0 cluster = 0

Tunnel1:
    10.1.234.4  RE  priority = 0 cluster = 0
```

-   **静态条目**：由 `ip nhrp nhs … nbma …` 生成，`Type: static`、`never expire`；每个隧道一条。
-   **动态条目**：Spoke-to-Spoke 触发后出现，`Type: dynamic`，带 `expire` 倒计时；它一定落在**其中一个**隧道接口上（由路由选定的云决定）。
-   **NHS 状态**：`show ip nhrp nhs` 按隧道分段，正常每段一行、以 `RE` 开头；出现 `E` 或 `W` 说明注册请求没有响应。

> **实验提示**
>
> Spoke-to-Spoke 在双云下会**只在其中一个云里建立**动态隧道（由路由决定走哪个云）。想验证两个云都能建，可以先用 `ip route` 把去往对端分支的路由强制指向 Tunnel1，再 ping 触发一次，然后看 `show dmvpn` 里 Tunnel1 段是否出现带 `D` 的对端 Spoke。

### 9.4 IKE 与 IPSec 层：两条隧道各看各的

**show crypto isakmp sa 与 show crypto session（示意）**

```
R2#show crypto isakmp sa
IPv4 Crypto ISAKMP SA
dst             src             state          conn-id status
202.100.1.1     61.128.1.2      QM_IDLE        1001    ACTIVE
202.100.2.4     61.128.2.2      QM_IDLE        1002    ACTIVE

R2#show crypto session
Crypto session current status

Interface: Tunnel0
Session status: UP-ACTIVE
Peer: 202.100.1.1 port 500
  IKEv1 SA: local 61.128.1.2/500 remote 202.100.1.1/500 Active
  IPSEC FLOW: permit 47 61.128.1.2/255.255.255.255 202.100.1.1/255.255.255.255
        Active SAs: 2, origin: crypto map

Interface: Tunnel1
Session status: UP-ACTIVE
Peer: 202.100.2.4 port 500
  IKEv1 SA: local 61.128.2.2/500 remote 202.100.2.4/500 Active
  IPSEC FLOW: permit 47 61.128.2.2/255.255.255.255 202.100.2.4/255.255.255.255
        Active SAs: 2, origin: crypto map
```

**表 9-3　IKE 与 IPSec 层的正常判据**

| 命令 | 正常判据 | 异常时看什么 |
| --- | --- | --- |
| `show crypto isakmp sa` | 两行，dst 分别是两个 Hub 的 NBMA，状态 `QM_IDLE`、`ACTIVE` | 停在 `MM_NO_STATE` / `MM_KEY_EXCH` 说明一阶段卡住；只有一行说明另一条链路没协商起来 |
| `show crypto session` | 两个 `Interface:` 段，状态 `UP-ACTIVE` | `UP-NO-IKE` 表示 IPSec SA 在但 IKE SA 丢了；`DOWN` 表示没建立 |
| `show crypto ipsec sa interface Tunnel0` | `local ident` 的源地址是 `61.128.1.2`，协议号 47，encaps / decaps 同步增长 | 源地址写成 `61.128.2.2` 说明 `tunnel vrf` 与 `tunnel source` 错配 |
| `show crypto ipsec sa interface Tunnel1` | 同上，源地址是 `61.128.2.2` | 只涨 encaps 不涨 decaps 说明对端没收到 |
| `show crypto keyring` | KR1 关联 ISP1、KR2 关联 ISP2 | 关联错 VRF 则对应云协商失败 |

> **一个快速自检**
>
> 在 `show crypto ipsec sa` 里核对 `local ident` 与 `remote ident`：Tunnel0 应该是 `61.128.1.2 ↔ 202.100.1.1`，Tunnel1 应该是 `61.128.2.2 ↔ 202.100.2.4`。**四元组只要有一处不对，就说明 `tunnel source` / `tunnel vrf` / NHS 的 nbma 三者之间出现了错配**——这是双传输排错最有效的一眼判据。

### 9.5 路由层：怎么确认备份路径真的存在

路由表里只放最优路径，所以"看路由表"并不能证明备份存在。要看拓扑表：

**确认备份路径（示意）**

```
! ① 路由表：只有最优的一条（主用云 1）
R2#show ip route 10.1.1.0
Routing entry for 10.1.1.0/24
  Known via "eigrp 100", distance 90, metric 30720
  Redistributing via eigrp 100
  Last update from 10.1.123.1 on Tunnel0, 00:05:12 ago
  Routing Descriptor Blocks:
  * 10.1.123.1, from 10.1.123.1, 00:05:12 ago, via Tunnel0
      Route metric is 30720, traffic share count is 1

! ② 拓扑表：能看到两个进程各自的路径
R2#show ip eigrp topology 10.1.1.0 255.255.255.0
EIGRP-IPv4 Topology Entry for AS(100)/ID(10.1.2.2) for 10.1.1.0/24
  State is Passive, Query origin flag is 1, 1 Successor(s)
  Descriptor Blocks:
  10.1.123.1 (Tunnel0), from 10.1.123.1
      Composite metric is 30720/28160

EIGRP-IPv4 Topology Entry for AS(200)/ID(10.1.2.2) for 10.1.1.0/24
  State is Passive, Query origin flag is 1, 1 Successor(s)
  Descriptor Blocks:
  10.1.234.4 (Tunnel1), from 10.1.234.4
      Composite metric is 35840/33280
```

**表 9-4　确认主备路径的四条命令**

| 命令 | 看什么 | 主备正常的表现 |
| --- | --- | --- |
| `show ip route <网段>` | 当前最优路径 | 出接口是主用云对应的隧道 |
| `show ip eigrp topology <网段> <掩码>` | 两个进程各自的路径与 metric | 两个进程都有条目，metric 不同 |
| `show ip cef <网段>` | 转发表项与下一跳 | 下一跳是主用云的隧道地址 |
| `show ip route vrf ISP1` / `ISP2` | underlay 路由 | 各有一条默认路由，指向不同网关 |

> **易错点：只有一个进程学到路由**
>
> 如果 `show ip eigrp topology` 里只有云 1 的条目，说明**备份路径根本不存在**。最常见的原因是总部互联与重分发没配（第 6.7、6.8 节），或者云 2 的路由进程没有把总部网段带进来。平时业务正常、云 1 一断就全网失联，就是这个症状。

### 9.6 故障演练一：断掉 Spoke 的电信链路

1.  **记录基线**：R2 上 `show dmvpn`、`show ip nhrp nhs`、`show crypto isakmp sa`、`show ip route 10.1.1.0`，并保持 `ping 10.1.1.1 source 10.1.2.2` 持续。
2.  **制造故障**：R2 上 `interface GigabitEthernet0/0` → `shutdown`。
3.  **观察**：`show interface Tunnel0` 变 down（隧道源接口 down）；`show crypto isakmp sa` 里 `202.100.1.1` 那行消失；`show dmvpn` 的 Tunnel0 段对端消失；`show ip eigrp neighbors` 里 Tunnel0 的邻居消失。
4.  **确认切换**：`show ip route 10.1.1.0` 出接口变成 Tunnel1；持续 ping 不中断（或只丢 1～3 个包）。
5.  **确认备用路径质量**：`traceroute 10.1.1.1 source 10.1.2.2`，路径变成 R2 → R4 → 总部互联 → R1。
6.  **恢复**：`no shutdown`，观察 Tunnel0 重新 up、邻居重建、路由回到主用路径。

> **演练记录表**
>
> 建议记录两个数字：**丢包个数**（业务影响）与**切换耗时**（从 shutdown 到 ping 恢复）。切换耗时主要取决于路由协议的 Hello/Hold 计时器与 DPD，而不是 NHRP。想加快切换可调小 EIGRP Hello/Hold，但需权衡误判风险，具体数值以设备实际输出为准。

### 9.7 故障演练二与三：断 Hub、断总部互联

**演练二：让 Hub-1（R1）下线。**在 R1 上 `interface GigabitEthernet0/0` → `shutdown`，效果与演练一类似，但影响的是**所有 Spoke**：每个 Spoke 的云 1 都失效，全部切到云 2。此演练能验证"两个云互为备份"是否对全网生效；同时要确认 Spoke-to-Spoke 的动态隧道如果建立在云 1 上也会失效，并重新在云 2 上建立。

**演练三：断掉总部 R1 与 R4 的互联。**在 R1 上 shutdown 内部互联口。这一步**不会立刻影响业务**（主用路径仍通），但会让备份路径消失：

-   在 Spoke 上 `show ip eigrp topology 10.1.1.0 255.255.255.0`，云 2 的条目消失；
-   此时再 shutdown 云 1 的链路，业务立刻中断——**这正是第 6.6 节警告的场景**。

> **演练三的价值**
>
> 它验证的是"双传输有没有真正的备份"。很多人做完实验二以为高可用了，其实只是"两条链路都在跑"，一断就露馅。**务必做完演练三**：确认断开总部互联后，Spoke 的拓扑表里备份路径消失，然后恢复互联、确认备份路径回来。

### 9.8 双传输排错对照表 （补全）

**表 9-5　双传输特有故障对照**

| 现象 | 最可能的原因 | 验证命令 | 处理 |
| --- | --- | --- | --- |
| ping 不带 vrf 通、带 vrf 不通 | VRF 里缺默认路由或网关写错 | `show ip route vrf ISP1` | 补 `ip route vrf` |
| 某个隧道一直 down | `tunnel vrf` 漏配或与 `tunnel source` 错配 | `show interface Tunnel0`、`show ip cef vrf ISP1` | 两者指向同一 VRF |
| ISAKMP 只有一行 | 另一条链路 underlay 不通，或 keyring 绑错 VRF | `show crypto isakmp sa`、`show crypto keyring` | 先修 underlay，再核对 keyring |
| `local ident` 源地址不是本隧道的物理口 | `tunnel source` 写错接口 | `show crypto ipsec sa` | 改成正确的接口 |
| 隧道与 SA 都正常但业务不通 | `tunnel key` 两端不一致 | 两端逐字核对；`debug tunnel` | 统一 key |
| Spoke-to-Spoke 只在一个云里能建 | 路由只把该流量指向一个云，属正常 | `show dmvpn`、`show ip route` | 需要时用静态路由强制走另一个云验证 |
| 主用云断掉后全网失联 | 总部两台 Hub 之间没有路由互通 | Spoke 上 `show ip eigrp topology` | 补总部互联与重分发 |
| 切换后 metric 异常、部分网段绕远 | 重分发 metric 设计不当或双向重分发 | `show ip route`、`show ip eigrp topology` | 只单向重分发，显式给 metric |
| 两个 ISP 之间不通 | ISP1 与 ISP2 之间缺路由 | 在 ISP 上 `show ip route` | 补互联链路与路由 |
| 小包通、大包不通 | MTU / MSS 未调整 | `ping … size 1400 df-bit` | 隧道口配 `ip mtu` 与 `ip tcp adjust-mss` |

### 9.9 debug 清单与使用注意 （补全）

**表 9-6　双传输排错常用 debug**

| 命令 | 用来看什么 | 典型关键字 |
| --- | --- | --- |
| `debug crypto isakmp` | IKE 一阶段协商 | `retransmitting`、`peer not responding`、`sanity check failed` |
| `debug crypto ipsec` | 二阶段与 SA | `phase 2 SA policy not acceptable` |
| `debug ip nhrp` | 注册与解析 | `NHRP: Send Registration Request`、`Registration failed` |
| `debug tunnel` | GRE 封装与 key 匹配 | key 不匹配导致的丢弃 |
| `debug ip packet <ACL> detail` | 报文级转发 | 配合 ACL 限制范围 |
| `debug ip icmp` | ICMP 与路径 MTU | `fragmentation needed` |

> **debug 的三条纪律**
>
> ① **生产环境慎用**，高流量设备上 `debug ip packet` 会打满 CPU；② 用 ACL 把 debug 范围限制在具体地址上；③ 排查完立刻 `undebug all`（或 `u all`）。实验环境里也建议只在关键时刻开 debug。

本章小结

1.  双传输验证 = 把实验一的六层验证做两遍，underlay 层命令必须带 `vrf` 关键字。
2.  `show dmvpn` 在 Spoke 上有两个 `Interface:` 段，每个段一条 NHS、属性 `S`；Hub 上只有一个段，Spoke 属性为 `D`。
3.  `show ip nhrp nhs` 按隧道分段，正常每段一行、以 `RE` 开头。
4.  `show crypto ipsec sa` 的 `local ident` / `remote ident` 四元组是判断 `tunnel source` / `tunnel vrf` / nbma 是否错配的最快判据。
5.  确认备份路径要看 `show ip eigrp topology`（拓扑表），而不是只看路由表。
6.  三次演练：断 Spoke 链路（单分支切换）、断 Hub（全网切换）、断总部互联（验证备份是否真实存在）。
7.  演练三最容易被跳过，也最能暴露"双传输没有真正备份"的设计缺陷。
8.  debug 要限制范围、用完立刻关闭。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：在双传输环境里验证 underlay，ping 命令与实验一有什么不同？

必须带 `vrf` 关键字并分别验证两条链路，例如 `ping vrf ISP1 202.100.1.1 source 61.128.1.2` 与 `ping vrf ISP2 202.100.2.4 source 61.128.2.2`。

**为什么：** 漏掉 `vrf` 时 ping 走全局路由表，结果不代表 VRF 内的可达性；两条链路必须分别验证，因为备用链路往往才是坏的那条。

#### 问：Spoke 上 `show dmvpn` 应该出现几个隧道段？每段的 NHS 状态与属性是什么？

两个段（Tunnel0 与 Tunnel1），每段 `Type:Spoke`、`NHRP Peers:1`，对端属性是 `S`（由 `nhs … nbma` 生成的静态映射）。

**为什么：** Hub 上只有一个段，里面列出所有动态注册的 Spoke，属性为 `D`。

#### 问：为什么只看 `show ip route` 不能证明备份路径存在？应该看什么？

路由表只保留最优路径，备份路径即使存在也不会出现在路由表里。应该看拓扑表：`show ip eigrp topology <网段> <掩码>`，确认两个进程都有条目。

**为什么：** 如果拓扑表里只有一个进程的条目，说明备份路径根本不存在，云 1 一断就会全网失联。

#### 问：`show crypto ipsec sa` 里哪一组信息最能一眼判断双传输配错？

`local ident` 与 `remote ident` 这组四元组：Tunnel0 应为 `61.128.1.2 ↔ 202.100.1.1`，Tunnel1 应为 `61.128.2.2 ↔ 202.100.2.4`，协议号都是 47。

**为什么：** 只要有一处不对，就说明 `tunnel source`、`tunnel vrf` 与 NHS 的 nbma 三者之间出现了错配。

#### 问：故障演练三（断总部 R1 与 R4 的互联）为什么最值得做？

因为它验证"双传输有没有真正的备份"。断开总部互联后主用路径仍通，业务看不出异常，但 Spoke 拓扑表里的备份条目会消失；此时再断云 1，业务立刻中断。

**为什么：** 很多"双传输"实验只是两条链路都在跑，并没有备份关系，演练三能立刻暴露这个缺陷。

#### 问：断掉 R2 的 Gi0/0 后，会依次看到哪些变化？

Tunnel0 line protocol down → `show crypto isakmp sa` 里 `202.100.1.1` 那行消失 → `show dmvpn` 的 Tunnel0 段对端消失 → EIGRP 在 Tunnel0 的邻居消失 → `show ip route 10.1.1.0` 出接口变成 Tunnel1 → 持续 ping 只丢少量包后恢复。

**为什么：** 切换耗时主要取决于路由协议 Hello/Hold 与 DPD，而不是 NHRP 注册周期。

#### 问：双传输下 Spoke-to-Spoke 动态隧道会建立在哪个云里？

建立在路由选定的那个云里（由去往对端分支网段的路由决定），因此 `show dmvpn` 里只会有一段出现带 `D` 属性的对端 Spoke。

**为什么：** 想验证另一个云也能建，可以先用静态路由把该流量强制指向另一个隧道，ping 触发后再看 `show dmvpn`。

#### 问：生产环境里使用 debug 有哪三条纪律？

① 高流量设备上慎用，尤其是 `debug ip packet`；② 用 ACL 把范围限制到具体地址；③ 排查完立刻 `undebug all`。

**为什么：** 实验环境里也建议只在关键时刻开 debug，避免刷屏掩盖真正的关键信息。

## 10 三种 HA 组合对比、Spoke 冗余与选型

> **本章目标**
>
> 回答 p01 留下的三个问题（三种组合怎么选、为什么只有三种、Spoke 冗余怎么做），给出一张能直接用于设计的对比表与选型决策树，并整理本讲最常考的面试与实验考点。

### 10.1 回到 p01 的三个留白 （课堂笔记 P1）

第 0.5 节抄录了课堂原文，那一页留下了三个没有展开的问题：

1.  单云双 Hub 与双云双 Hub 的**本质差别、优缺点、适用场景**是什么？
2.  "单传输 / 双传输"与"单云 / 双云"两两组合，为什么只有三种？
3.  "Spoke 冗余：新增 Spoke"只写了一行，**到底怎么做、有什么意义**？

前两个问题在第 6.4 节已经给出原理（一个隧道接口只有一个源、一个 VRF、一个 overlay 地址，所以双传输必然双云），本章把它整理成可直接查表的选型依据；第三个问题在第 10.4 节补全。

### 10.2 三种组合的完整对比表 （补全）

**表 10-1　DMVPN 高可用三种组合对比**

| 维度 | ① 单云双 Hub + 单传输 | ② 双云双 Hub + 单传输 | ③ 双云双 Hub + 双传输 |
| --- | --- | --- | --- |
| 对应实验 | 实验一（p03、p04） | 课堂无实验，第 6.5 节补全 | 实验二（p04–p07） |
| 云数量 | 1 | 2 | 2 |
| 传输数量 | 1 | 1 | 2 |
| Spoke 隧道接口数 | 1 | 2 | 2 |
| Spoke 物理口数 | 1 | 1 | 2 |
| 每个隧道的 NHS 数 | 2（指向两台 Hub） | 1（各指向一台 Hub） | 1（各指向一台 Hub） |
| Hub 上是否互指 NHS | **必须** | 不需要 | 不需要 |
| 是否需要 `tunnel key` | 不需要 | **必须**（两条隧道源相同） | 建议写 |
| 是否需要 front-door VRF | 不需要 | 不需要 | **必须** |
| 冗余 Hub 设备故障 | 是 | 是（两个云互为备份） | 是 |
| 冗余运营商链路故障 | **否** | **否** | **是** |
| 冗余云的配置错误与路由环路 | 否 | 是 | 是 |
| 配置复杂度 | 低 | 中 | 高 |
| 必须补的设计 | Hub 互指 NHS、overlay 路由 | 两个云的 overlay 路由、总部互联 | FVRF、keyring vrf、tunnel vrf、总部互联与重分发 |
| 典型场景 | 预算有限、运营商可靠 | 想隔离故障域但只有一条链路 | 金融、关键业务，要求无单点 |

> **选型只看一个问题**
>
> **要不要抗运营商级故障？**不要 → 组合①（最省事）；要 → 组合③。组合②的价值在于"故障域隔离"与"向双传输过渡"，实际项目里用得最少，但它是理解 `tunnel key` 与双云结构的最好台阶。

### 10.3 更完整的 HA：把两种冗余叠加起来 （补全）

课堂的两种 Hub 冗余是并列的选项，实际工程里可以叠加，得到更强的方案：

**表 10-2　叠加后的 HA 方案**

| 方案 | 结构 | 能扛住什么 | 代价 |
| --- | --- | --- | --- |
| 双云四 Hub | 云 1 两台 Hub、云 2 两台 Hub；Spoke 每个隧道配两条 NHS | 单台 Hub 故障 + 单运营商故障 + 单云配置错误 | Hub 数量翻倍，overlay 路由与 NHS 关系更复杂 |
| 双云双 Hub + 总部双互联 | 实验二 + 两台 Hub 之间两条内部链路（或一条 DMVPN 隧道） | 总部互联本身也是冗余的 | 总部内部布线与路由设计 |
| 双云双 Hub + 双 Spoke | 分支两台 Spoke，各自接一个运营商 | 分支设备故障 + 分支链路故障 + 运营商故障 + Hub 故障 | 分支设备与配置翻倍，隧道数量成倍增长 |

叠加时要特别注意两点：

-   **每个云内的两台 Hub 仍然要互指 NHS**（实验一的做法），跨云之间靠总部内网互通；
-   **Spoke-to-Spoke 的隧道数量会成倍增长**。两个分支各两台 Spoke 时，一对分支之间可能出现 4 条动态隧道，规模大时要评估 Hub 与 Spoke 的会话数量与密钥管理成本。

### 10.4 Spoke 冗余：课堂只写了一行，这里补完 （补全）

课堂原文只有五个字："Spoke 冗余：新增 Spoke"。它的含义是：**同一个分支部署两台 Spoke（CPE）路由器**，每台有自己的物理链路与公网地址，两台都向 Hub 注册。这样单台 Spoke 宕机或单条分支链路断掉时，分支仍能通过另一台 Spoke 通信。

**图 10-1　双 Spoke（双 CPE）分支的两种接法**

```mermaid
flowchart LR
  subgraph HQ["总部"]
    H1["Hub-1<br/>接电信"]
    H2["Hub-2<br/>接联通"]
  end
  I1["电信"]
  I2["联通"]
  subgraph BR["分支"]
    S1["Spoke-A<br/>Gi0/0 电信"]
    S2["Spoke-B<br/>Gi0/1 联通"]
    LAN["分支内网<br/>网关用 VRRP 虚拟地址"]
  end
  H1 --- I1
  H2 --- I2
  I1 --- S1
  I2 --- S2
  S1 --- LAN
  S2 --- LAN
```

两台 Spoke 各自接一个运营商（也可以都接同一个运营商），都向同一个云或两个云的 Hub 注册；分支内网通过 VRRP / HSRP 虚拟地址或动态路由选择出口。

**表 10-3　Spoke 冗余的三种实现方式**

| 方式 | 做法 | 优点 | 注意 |
| --- | --- | --- | --- |
| ① 双 CPE（同云双 Spoke） | 两台 Spoke 都注册到同一个云，Hub 上出现两个不同 NBMA 的条目 | Hub 侧无变化，配置最简单 | 内网出口选路要设计好，避免来回路径不一致 |
| ② 双 CPE + 双传输 | 两台 Spoke 分别接两个运营商，各注册到一个云（实验二的设备级放大版） | 同时覆盖设备、链路、运营商三类故障 | 成本最高，两台 Spoke 之间要互通 |
| ③ 单 CPE 双链路（实验二） | 一台 Spoke 两个物理口、两个隧道 | 设备成本低 | **Spoke 设备本身仍是单点**，严格说不算 Spoke 冗余 |

实现 Spoke 冗余时必须想清楚的四件事：

1.  **内网怎么选出口**：常见做法是两台 Spoke 之间跑 VRRP（或 HSRP），内网主机的网关指向虚拟 IP；或者内网交换机与两台 Spoke 跑动态路由，由 metric 决定主备。前者简单，后者更适合内网较复杂的场景。
2.  **两台 Spoke 之间要互通**：否则 A 台故障时，内网流量到不了 B 台。VRRP 天然解决（同二层），路由方案则要保证两台 Spoke 之间有直连或内网路径。
3.  **Hub 会学到两条等价路由**：两台 Spoke 通告同一个内网网段时，Hub 的路由表可能出现等价多路径（ECMP）。如果希望主备而不是负载分担，需要调整 metric（EIGRP 用 delay、OSPF 用 cost、BGP 用 local-preference）。
4.  **`show dmvpn` 的 `# Ent` 列值得注意**：它表示"同一个 NBMA 对端对应的 NHRP 条目数"。双 Spoke 场景里两台 Spoke 的 NBMA 地址不同，因此各自是 1；如果同一个 NBMA 上出现大于 1 的值，通常意味着配置重复或地址规划有问题。

> **一句话区分两种"冗余"**
>
> **Hub 冗余**解决"总部设备挂了"；**Spoke 冗余**解决"分支自己的出口挂了"。本讲 90% 篇幅讲前者，后者一句话带过，但实际项目里分支设备故障的概率往往更高——**设计 HA 时不要只盯着 Hub**。

### 10.5 收敛时间与可运维性 （补全）

HA 方案好不好，一半看"能不能恢复"，另一半看"多久恢复"。影响 DMVPN 收敛速度的因素按层次排开：

**表 10-4　影响收敛时间的关键参数**

| 层 | 参数 / 命令 | 默认行为 | 调小的效果与代价 |
| --- | --- | --- | --- |
| IPSec | `crypto isakmp keepalive 10 3`（IKEv1 DPD） | IKEv1 默认不启用；IKEv2 多数版本默认启用 DPD | 更快发现对端失效；增加控制面报文 |
| NHRP | `ip nhrp holdtime <秒>` | 默认 7200 秒，Spoke 约每三分之一周期重发注册 | 更快发现注册失效；注册报文更频繁 |
| overlay 路由 | EIGRP `ip hello-interval eigrp <AS> <秒>` / `ip hold-time eigrp <AS> <秒>` | 通常 5 / 15 秒 | 邻居失效判定更快；误判风险与 CPU 上升 |
| overlay 路由 | OSPF `ip ospf hello-interval` / `ip ospf dead-interval` | 广播类型通常 10 / 40 秒 | 同上；改计时器要保证全网一致 |
| 故障检测 | 隧道接口上的 BFD（部分平台支持） | 默认不启用 | 毫秒级检测；需要平台与协议支持，**以设备实际支持为准** |
| 路由计算 | EIGRP 是否存在 Feasible Successor | 有 FS 时可直接切换，没有则要发 Query 重新计算 | 设计时让备份路径成为 FS，可显著缩短切换时间 |

> **调计时器的两个原则**
>
> ① **全网一致**：Hello/Hold 改一台不改另一台，会出现"一方认为邻居还在、一方认为已断"的抖动；② **不要激进到误判**：把 Hold 调到 3 秒以下，链路瞬时拥塞就可能被判死，反而降低可用性。经验做法是先按业务容忍度定目标（例如 5 秒内恢复），再反推参数，**并以设备实际输出与压测结果为准**。

### 10.6 选型决策树 （补全）

**图 10-2　DMVPN 高可用选型决策树**

```mermaid
flowchart TD
  A["需要抗运营商级故障吗"] -->|不需要| B["组合一<br/>单云双 Hub 单传输"]
  A -->|需要| C["双云双 Hub"]
  B --> B1["Hub 互指 NHS<br/>Spoke 两条 NHS"]
  C --> D["总部两台 Hub 之间有互联吗"]
  D -->|没有| E["必须先补互联<br/>否则备份不成立"]
  D -->|有| F["用哪种传输"]
  F -->|两个运营商| G["组合三<br/>双传输 + FVRF"]
  F -->|一个运营商| H["组合二<br/>双云单传输<br/>必须写 tunnel key"]
  G --> I["再加一层：分支是否需要设备冗余"]
  H --> I
  I -->|需要| J["双 Spoke 双 CPE<br/>内网用 VRRP 或动态路由"]
  I -->|不需要| K["单 Spoke 双链路<br/>注意设备本身仍是单点"]
```

任何方案的最后一步都要回到"验证备份"：在 Spoke 上确认备份路径存在（`show ip eigrp topology`），并做一次真实的故障演练。

### 10.7 本讲考点与常见面试问题 （补全）

**表 10-5　考点清单与回答要点**

| 问题 | 回答要点 |
| --- | --- |
| DMVPN 的高可用有哪几种做法？ | Hub 冗余（单云双 Hub、双云双 Hub，可叠加单/双传输）与 Spoke 冗余（双 CPE） |
| 单云双 Hub 里两台 Hub 为什么要互指 NHS？ | 互相注册映射、互相建 overlay 路由邻居、组播可达；不配则跨 Hub 的 Spoke 互相解析不到 |
| 双云双 Hub 的 Hub 上为什么没有 `ip nhrp nhs`？ | 两台 Hub 不在同一个云里，没有互指的必要；每个云只有一台 Hub |
| 为什么没有"单云 + 双传输"？ | 一个隧道接口只有一个 `tunnel source`、一个 `tunnel vrf`、一个 overlay 地址 |
| `tunnel vrf` 与 `tunnel key` 分别解决什么？ | 前者指定外层路由在哪个 VRF 里查（绑定传输链路）；后者在 GRE 头里标识隧道，接收端据此分拣 |
| 双传输为什么必须配 front-door VRF？ | 避免两条默认路由冲突、让隧道外层查找有确定出口、让 IKE 能按 VRF 匹配密钥 |
| 为什么 IKE 密钥要放进 `crypto keyring … vrf`？ | IKE 端点在 VRF 内时，全局密钥只匹配全局路由表中的对端 |
| 双传输是否等于有备份？ | 不等于。必须让两个云都能到达全部总部网段（总部互联 + 重分发），否则一条链路断了业务照样中断 |
| Phase 2 与 Phase 3 的差别？ | Phase 3 用 Hub 的 `redirect` + Spoke 的 `shortcut` 改写 CEF，首包即可 CEF 转发，且允许 Hub 汇总；Phase 2 要求明细路由且 Hub 不能改写下一跳 |
| Spoke 冗余怎么做？ | 双 CPE 都注册到 Hub，内网用 VRRP 或动态路由选出口，注意 ECMP 与来回路径 |
| 怎么验证备份真的存在？ | 看拓扑表而不是路由表（`show ip eigrp topology`），并做断链路、断 Hub、断总部互联三次演练 |

> **三句口诀**
>
> ① **先问冗余谁，再问怎么配**；② **双传输不等于有备份，要看两个云能不能到同样的地方**；③ **验证备份只看路由表不够，要看拓扑表并动手断一次**。

本章小结

1.  三种组合：单云双 Hub + 单传输（省事，只防设备）、双云双 Hub + 单传输（隔离故障域，必须写 tunnel key）、双云双 Hub + 双传输（防运营商，必须 FVRF）。
2.  不存在"单云 + 双传输"，因为一个隧道接口只有一个源、一个 VRF、一个 overlay 地址。
3.  两种冗余可以叠加：双云四 Hub、总部双互联、双云 + 双 Spoke。
4.  Spoke 冗余 = 分支两台 CPE 都向 Hub 注册，内网用 VRRP 或动态路由选出口；实验二的"单 CPE 双链路"严格说**不算** Spoke 冗余。
5.  收敛时间由 DPD、NHRP holdtime、路由协议 Hello/Hold、是否有 Feasible Successor 共同决定；调参要全网一致且不要过于激进。
6.  选型决策的核心问题只有一个：**要不要抗运营商级故障**。
7.  验收的最终标准是做过故障演练，而不是"配置看起来没问题"。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：三种 HA 组合各自冗余了什么？各自最致命的短板是什么？

① 单云双 Hub + 单传输：冗余 Hub 设备，短板是运营商链路与云本身仍是单点；② 双云双 Hub + 单传输：额外隔离了云的配置错误与路由故障，短板是运营商链路仍是单点；③ 双云双 Hub + 双传输：同时冗余设备、运营商链路与云，短板是配置复杂、成本高，且分支设备本身仍是单点。

**为什么：** 选型的核心问题只有一个：要不要抗运营商级故障。

#### 问：实验二的"一台 Spoke 两个物理口"算不算 Spoke 冗余？

严格说**不算**。它冗余了链路与运营商，但 Spoke 设备本身仍是单点，设备宕机时分支一样孤立。真正的 Spoke 冗余是分支部署两台 CPE，都向 Hub 注册。

**为什么：** 双 CPE 还要解决内网选出口（VRRP 或动态路由）、两台 Spoke 之间互通、Hub 侧 ECMP 三个问题。

#### 问：双 CPE 分支里，Hub 上会看到什么？路由上要注意什么？

Hub 的 NHRP 数据库里会有两个不同 NBMA 的条目（各自的 `# Ent` 为 1），路由表里可能同时学到两条去往该分支内网的路径。

**为什么：** 如果希望主备而不是负载分担，需要调整 metric；内网选出口用 VRRP/HSRP 或动态路由，并保证两台 Spoke 之间互通。

#### 问：影响 DMVPN 故障切换时间的关键参数有哪些？调小有什么风险？

DPD（`crypto isakmp keepalive`）、NHRP holdtime（默认 7200 秒）、路由协议 Hello/Hold（EIGRP 通常 5/15、OSPF 通常 10/40）、EIGRP 是否存在 Feasible Successor，部分平台还可启用 BFD。

**为什么：** 调小能更快发现失效，但会增加控制面开销与误判风险；计时器必须全网一致，过于激进反而降低可用性。

#### 问：如果面试官问"双传输是不是就高可用了"，应该怎么回答？

不是。双传输只保证"还有一条链路能用"，不保证另一条链路能到达同样的目的地。必须让总部两台 Hub 之间有路由互通，并把总部网段重分发进两个云，使两个云都能到达全部总部网段。

**为什么：** 验证方式是在 Spoke 上看拓扑表确认备份路径存在，并做"断总部互联"演练——断开后备份路径应消失，再断主用链路业务应立刻中断。

#### 问：组合②（双云双 Hub + 单传输）为什么必须写 `tunnel key`？

因为 Spoke 的两个隧道接口源接口相同，外层源地址与目的地址完全一样，接收端只能靠 GRE 头里的 Key 字段区分报文属于哪条隧道。

**为什么：** 实验二两个隧道源接口不同，本来可以靠外层地址区分，但仍然写了 key，属于良好的工程习惯。

#### 问：为什么 EIGRP 备份路径"是不是 Feasible Successor"会影响切换速度？

如果备份路径满足 Feasibility Condition，它就是 Feasible Successor，主路径失效时可以直接装入路由表，无需发 Query 重新计算；否则要发起查询，收敛时间取决于查询范围。

**为什么：** Spoke 上配 `eigrp stub` 能限制查询范围，缩短收敛时间并减轻 Hub 负担。

#### 问：把双云双 Hub 扩成"双云四 Hub"时，配置上要改哪些地方？

每个云里的两台 Hub 要互指 NHS（实验一的做法），Spoke 每个隧道接口配两条 NHS；跨云的四台 Hub 之间靠总部内网互通。

**为什么：** 同时要评估 Spoke-to-Spoke 隧道数量的增长：两个分支各两台 Spoke 时，一对分支之间可能同时存在 4 条动态隧道。

## 11 跨讲补充：Remote Access 认证、EAP 与 Mode Configure

> **本章目标**
>
> 读懂 p07 下半页到 p09 的串讲内容：说清 TLS/SSL/HTTPS 与 443 的关系、PPP 的 PAP 与 CHAP 到底几次握手、Remote Access 为什么需要额外认证、IKEv1 的"1.5 阶段"到底是什么（课堂写错了一半）、EAP 这个"容器"里装了什么，以及 Mode Configure 下发的网络参数与隧道分割为什么重要。

> **本章来源与定位**
>
> 本章内容出自 p07 下半页、p08 上半页与 p09。它们**不是本讲 DMVPN HA 的正题**，而是讲师插入的跨讲补充（Remote Access VPN 与 IKE 协商）。整理时保留原顺序，但把它与主线章节分开，**不要把它当成 DMVPN 的配置要求**。本章标注"课堂笔记 P7"之类的页码，方便与原始笔记对照。

### 11.1 TLS / SSL / HTTPS：为什么都提 443 （课堂笔记 P7）

课堂原文只有三行：TLS（Transport Layer Security，SSL 的公有化版本，TCP 443）、SSL（Secure Socket Layer，TCP 443）、HTTPS（HTTP over SSL，TCP 443）。补全如下：

**表 11-1　SSL / TLS / HTTPS 的关系**

| 名词 | 全称 | 性质 | 标准文档 | 与本讲的关系 |
| --- | --- | --- | --- | --- |
| SSL | Secure Socket Layer | 网景公司的**私有**协议，已淘汰（SSL 3.0 是最后一个版本） | 无正式 RFC | 只作为历史名词出现 |
| TLS | Transport Layer Security | SSL 的**标准化后继**，由 IETF 制定 | TLS 1.2 为 RFC 5246；TLS 1.3 为 RFC 8446 | Remote Access 的 SSL VPN 用的就是它 |
| HTTPS | HTTP over TLS | 应用层协议 | 随 HTTP 规范 | SSL VPN 的 Web 门户常走 HTTPS |

三者都跑在 **TCP 443** 上的原因很简单：443 是 HTTPS 的知名端口，运营商与防火墙普遍放行，**穿透性最好**。这也是 SSL VPN 相比传统 IPSec Remote Access 的最大优势——几乎不需要客户端，也很少被中间设备拦掉。

> **一句话记忆**
>
> SSL 是网景的私有协议，TLS 是它的 IETF 标准化版本，HTTPS 是 HTTP 跑在 TLS 上的应用；三者都用 TCP 443。**说"SSL VPN"时实际上跑的是 TLS。**

### 11.2 PPP 认证：PAP 与 CHAP 到底几次握手 （课堂笔记 P7）

> **课堂示例勘误**
>
> 课堂原文写的是"**PAP 3 次握手明文认证；CHAP 4 次握手带哈希值的 MD5 认证**"。这两句握手次数都写错了：**PAP 是 2 次握手（2 个报文），CHAP 是 3 次握手（3 个报文）**。正确说法见下表。

**表 11-2　PAP 与 CHAP 对比**

| 维度 | PAP | CHAP |
| --- | --- | --- |
| 全称 | Password Authentication Protocol | Challenge Handshake Authentication Protocol |
| 标准文档 | RFC 1334 | RFC 1994 |
| 握手报文数 | **2**：Authenticate-Request、Authenticate-Ack / Nak | **3**：Challenge、Response、Success / Failure |
| 密码传输 | **明文**，抓包即可看到 | **不传密码**，只传 MD5 哈希结果 |
| 防重放 | 无 | 有（每次 Challenge 的 ID 与随机值不同） |
| 安全性 | 低，仅适用于已加密的链路 | 中，优于 PAP，但仍可被字典攻击 |
| 方向 | 单向（被认证方发密码） | 双向都可以（双方都可发起 Challenge） |

**PAP 与 CHAP 的报文交互流程**

```
! PAP：2 个报文，密码明文
被认证方                                认证方
   |------- Authenticate-Request ------>|   ! 明文携带用户名与密码
   |<------ Authenticate-Ack ------------|   ! 通过；否则回 Nak

! CHAP：3 个报文，只传哈希
被认证方                                认证方
   |<----------- Challenge --------------|   ! 随机值 + ID
   |----------- Response --------------->|   ! MD5(ID + 密码 + 随机值)
   |<------- Success / Failure ----------|   ! 校验哈希是否一致
```

> **为什么 PAP 只有两次**
>
> 因为 PAP 是"我报密码、你回结果"，没有挑战阶段；CHAP 是"我给随机值、你回哈希、我判结果"，多一个 Challenge，所以是三次。**CHAP 的关键在于密码本身不上链路**——它只出现在哈希计算的输入里。

> **实验提示**
>
> PPP 认证发生在 LCP 协商完成之后、网络层协议（IPCP）协商之前。想在实验里验证，可以在 PPP 链路上配置 `ppp authentication chap` 后用 `debug ppp authentication` 观察三个报文的顺序。**不同 IOS 版本的 debug 输出格式有差异，以设备实际输出为准。**

### 11.3 Remote Access 为什么需要额外认证 （课堂笔记 P7）

课堂原文："Remote-Access：怎么认证？额外认证（例如：用户名密码认证）"。为什么站点到站点不需要，而远程接入需要？

**表 11-3　Site-to-Site 与 Remote Access 的认证需求差别**

| 维度 | Site-to-Site | Remote Access |
| --- | --- | --- |
| 对端数量 | 固定的几台设备 | 大量、不固定的终端 |
| 对端地址 | 通常是固定公网地址 | 动态地址（家庭宽带、4G/5G、咖啡厅 Wi-Fi） |
| 对端身份 | 设备身份（预共享密钥或证书） | **使用者的身份**（谁在拨入） |
| 认证依据 | 密钥 / 证书 | 密钥 / 证书 **加上**用户名密码、令牌等 |
| 网络参数 | 两端都静态配置 | 由服务端**下发**（Mode Configure） |
| 撤销权限 | 改配置 | 在 AAA 服务器上禁用该账号即可 |

一句话：**设备认证只回答"这台设备是不是我认识的"，回答不了"现在拨进来的是谁"**。远程接入要把"人"也纳进来，所以要在设备认证之后追加一层用户认证——这就是课堂说的"额外认证"。

### 11.4 IKEv1 的"1.5 阶段"到底是什么 （课堂笔记 P7、P8）

> **课堂示例勘误**
>
> 课堂原文："IKEv1 的 1.5 阶段协商：Extend Authentication：**通过 EAP 实现**"。两处需要修正：① 该阶段的正确名称是 **XAuth（Extended Authentication，扩展认证）**，不是"Extend Authentication"；② **IKEv1 的 1.5 阶段用的就是 XAuth，它本身并不依赖 EAP**。EAP 是**认证框架**，它作为 IKE 内建认证方式被正式引入是在 **IKEv2**（RFC 7296 允许在 IKE\_AUTH 中使用 EAP）。

为什么叫"1.5 阶段"？因为它在 IKEv1 的两个阶段**之间**执行：

**图 11-1　IKEv1 两阶段与 1.5 阶段的位置**

```mermaid
flowchart LR
  A["阶段一<br/>主模式 6 包 或 主动模式 3 包<br/>产生 ISAKMP SA"] --> B["阶段 1.5<br/>XAuth 用户认证"]
  B --> C["阶段 1.5<br/>Mode Configure<br/>下发网络参数"]
  C --> D["阶段二<br/>快速模式 3 包<br/>产生 IPSec SA"]
```

阶段一解决"设备对设备"的认证与密钥；1.5 阶段在已建立的安全通道里做**用户认证**与**参数下发**；阶段二才协商真正的数据面 SA。

**表 11-4　1.5 阶段的两个组成部分**

| 组件 | 作用 | 典型内容 | 在 IKEv2 中的对应 |
| --- | --- | --- | --- |
| XAuth | 在已加密的 ISAKMP SA 内做用户认证 | 用户名密码、一次性令牌，交给 AAA 服务器（RADIUS / TACACS+）校验 | IKE\_AUTH 中的 EAP 认证 |
| Mode Configure | 服务端向客户端下发网络参数 | IP 地址、掩码、路由、DNS、域名等 | IKE\_AUTH 中的 Configuration Payload |

> **为什么会有 1.5 阶段**
>
> 因为 IKEv1 的阶段一（主模式 / 主动模式）设计时只考虑"设备对设备"，没有用户认证的位置；而远程接入必须在**协商数据面 SA 之前**完成"你是谁"的判断。于是厂商在两个阶段之间塞了 XAuth 与 Mode Configure，形成事实标准（draft 文档，未成为正式 RFC）。IKEv2 吸取了这个教训，把用户认证与配置下发直接放进了 IKE\_AUTH 交换，**不再需要"1.5 阶段"这个概念**。

### 11.5 EAP：一个装认证机制的"容器" （课堂笔记 P7、P8）

课堂原文："EAP: Extend Authentication Protocol，一种容器用来支持各种认证机制"，并列出 EAP-MDS、EAP-TLS、PEAP、TEAP、EAP-FAST。这个比喻很准确：**EAP 本身不规定怎么认证，它只规定"认证数据怎么封装、怎么往返"**，具体怎么证明身份由 EAP Method 决定。

> **课堂示例勘误**
>
> 课堂写的 **EAP-MDS** 是笔误，正确拼写是 **EAP-MD5**（MD5 是 Message-Digest 5）。

**表 11-5　常见 EAP Method 对比**

| Method | 凭据 | 是否有 TLS 隧道 | 安全性 | 部署难度 | 备注 |
| --- | --- | --- | --- | --- | --- |
| EAP-MD5 | 用户名密码 | 无 | **低**（可被字典攻击、可被中间人劫持） | 最低 | 行为类似 CHAP；无线与远程接入中已不推荐 |
| EAP-TLS | 双方数字证书 | 有（自身即 TLS） | **最高** | 高（要签发客户端证书） | RFC 5216 |
| PEAP | 服务端证书 + 用户名密码 | 有（外层 TLS） | 较高 | 中 | Protected EAP，在 TLS 隧道里再跑 EAP（常见 EAP-MSCHAPv2）；无正式 RFC |
| TEAP | 证书 + 密码，可多因素 | 有（外层 TLS） | 较高 | 中 | Tunnel EAP，RFC 9427；支持在一次认证里绑定多种凭据 |
| EAP-FAST | PAC（受保护的访问凭据） | 有（外层 TLS） | 较高 | 中（不需要客户端证书） | Cisco 主推，RFC 4851；用 PAC 代替证书做快速重连 |

> **怎么选**
>
> 要最高安全且能管证书 → **EAP-TLS**；想兼顾安全与部署成本 → **PEAP / TEAP**（服务端证书 + 用户名密码）；Cisco 环境想免客户端证书 → **EAP-FAST**；**EAP-MD5 只在实验与老设备上出现**。

EAP 之所以被称作"容器"，还因为它的报文格式是固定的：Code（1 字节，Request / Response / Success / Failure）、Identifier、Length、Type（表示哪个 Method），后面才是 Method 自己的数据。正因为 Method 是可插拔的，同一套接入架构可以先上 EAP-MD5、后换 EAP-TLS，而不必改链路层。

### 11.6 Mode Configure：服务端把网络参数推给客户端 （课堂笔记 P7、P8）

课堂原文："Mode Configure：推送网络参数：IP、掩码、路由、DNS、域名、……"。它解决的问题是：**远程客户端没有固定内网地址，也不可能提前知道总部有哪些网段**，所以由服务端在隧道建立过程中把参数推下去。

**表 11-6　Mode Configure 典型下发的参数**

| 参数 | 作用 | 客户端侧效果 |
| --- | --- | --- |
| IP 地址与掩码 | 给客户端分配一个"内网地址" | 隧道接口获得地址，总部把它当作内网主机对待 |
| 路由 | 告诉客户端哪些网段走隧道 | **这就是隧道分割（split tunnel）的核心** |
| DNS 服务器 | 让客户端能解析总部内网域名 | 内网域名可解析 |
| 域名 | 指定默认搜索域 | 短主机名可直接解析 |
| 其他 | WINS、隧道内 MTU、地址租期等 | 按实现而定 |

> **与 DHCP 的差别**
>
> DHCP 是**二层广播**协议，跨不了广域网；Mode Configure 走的是**已经加密的 IKE 通道**，可以在公网上安全地完成地址分配与路由下发。它不需要客户端有广播能力，也不依赖中间设备放行 DHCP。

在 IKEv2 里这件事由 **Configuration Payload** 完成（CFG\_REQUEST / CFG\_REPLY），放在 IKE\_AUTH 交换里一起传；IKEv1 则由 Mode Configure 单独完成。这也是 IKEv2 比 IKEv1 简洁的一个体现：一次交换办完认证与配置。

### 11.7 读懂 p09 的手绘示意图 （课堂笔记 P9）

p09 是一张手绘示意图，从左到右依次是：

-   **HQ / DC**（方框，标注"拓扑比较复杂"）——总部或数据中心，里面放着要访问的资源；
-   **Server**（路由器图标）——VPN 网关，是远程接入的终结点；
-   **一朵云**——中间运营商网络；
-   **Client**（笔记本图标）——远程用户；
-   **橙色箭头（Client → Server，两条）**——客户端发起的业务流量进入隧道；
-   **红色箭头（Server → Client）**，标注"网络参数（IP, routes, …）"——Mode Configure 下发参数；
-   **紫色粗线与蓝色弧线**——表示隧道承载在中间链路上，以及 HQ 侧可能存在多出口。

**图 11-2　Remote Access 的两条方向（重绘自 p09 手绘图）**

```mermaid
flowchart LR
  C["Client<br/>笔记本"] -->|"橙色箭头<br/>业务流量进隧道"| S["Server<br/>VPN 网关"]
  S -->|"红色箭头<br/>网络参数 IP routes DNS"| C
  S --- HQ["HQ 与 DC<br/>拓扑比较复杂"]
  C --- NET["中间云<br/>运营商网络"]
  NET --- S
```

这张图的重点不是拓扑，而是**两个方向**：客户端往里送业务流量，服务端往外推网络参数。红箭头对应的正是 Mode Configure。

图右侧还有三行文字：

1.  **隧道分割**：哪些流量走隧道；
2.  **AnyConnect：可以实现；Windows 自带：无法实现（所有流量走隧道）**；
3.  **软件客户端：拨号；Cisco AnyConnect 1.x / 2.x / 3.x / 4.x；Cisco Secure Client 5.x**。

### 11.8 隧道分割：为什么重要、怎么理解课堂那句话 （补全）

**隧道分割（split tunnel）**决定"哪些流量走 VPN 隧道、哪些走本地互联网"。它有两种极端：

**表 11-7　全隧道与分割隧道**

| 模式 | 行为 | 优点 | 风险 |
| --- | --- | --- | --- |
| 全隧道（full tunnel） | 客户端**所有**流量都进隧道，包括上网 | 安全策略统一在总部执行，审计完整 | 总部出口带宽被上网流量占用，网页体验差 |
| 分割隧道（split tunnel） | 只有**指定网段**走隧道，其余走本地 | 上网快，总部带宽省 | 客户端同时连内网与公网，可能成为跳板 |

> **怎么理解"Windows 自带无法实现"**
>
> 课堂这句话在"细粒度隧道分割"这个意义上成立：Windows 自带 VPN 客户端通常只提供**"在远程网络上使用默认网关"这一个粗粒度开关**（开就是全隧道，关就是基本不走隧道），无法按网段下发路由。要做到按网段精确分割，需要专业客户端（AnyConnect / Cisco Secure Client）或在系统里手工配路由。**不同 Windows 版本与连接类型（PPTP / L2TP / IKEv2）的能力有差异，以实际环境为准。**

> **为什么分割隧道是安全与体验的取舍**
>
> 全隧道把上网流量也拉回总部，安全但慢；分割隧道快，但客户端同时握着内网与公网两条路，一旦客户端中毒就可能成为进入内网的跳板。**企业里常见做法是分割隧道 + 终端安全软件 + 严格的访问控制**，而不是一味全隧道。

### 11.9 客户端软件演进与验证命令 （补全）

**表 11-8　Cisco 远程接入客户端演进**

| 客户端 | 版本 | 说明 |
| --- | --- | --- |
| Cisco AnyConnect | 1.x / 2.x / 3.x / 4.x | 长期主力客户端，支持 SSL VPN 与 IPSec VPN，支持隧道分割 |
| Cisco Secure Client | 5.x | AnyConnect 的后继版本，名称与安装包结构变化，能力延续并扩展 |

> **验证命令**
>
> 网关侧常见验证：`show crypto session`（会话是否 UP）、`show crypto isakmp sa`（一阶段状态）、`show crypto ipsec sa`（Child SA 与计数）。在 ASA 平台上查看远程接入用户常用 `show vpn-sessiondb` 系列命令。**命令与输出随平台与版本差异较大，以设备实际输出为准。**

**Remote Access 常用验证命令**

```
Router#show crypto session        ! 查看 VPN 会话整体状态
Router#show crypto isakmp sa      ! IKEv1 一阶段
Router#show crypto ipsec sa       ! Child SA 与 encaps/decaps 计数
Router#show crypto ikev2 sa       ! IKEv2 SA
```

本章小结

1.  SSL 是网景私有协议，TLS 是它的 IETF 标准化版本（TLS 1.2 RFC 5246、TLS 1.3 RFC 8446），HTTPS 是 HTTP over TLS；三者都用 TCP 443。
2.  PAP 是 **2 次握手、密码明文**（RFC 1334）；CHAP 是 **3 次握手、只传 MD5 哈希**（RFC 1994）。课堂写的 3 次 / 4 次都错了。
3.  Remote Access 需要"额外认证"，因为设备认证回答不了"现在拨进来的是谁"。
4.  IKEv1 的 1.5 阶段是 **XAuth**（不是"Extend Authentication"），它并不依赖 EAP；EAP 作为 IKE 内建认证方式是在 IKEv2 中正式引入的。
5.  EAP 是认证框架（容器），常见 Method 有 EAP-MD5、EAP-TLS、PEAP、TEAP、EAP-FAST；课堂的 EAP-MDS 是笔误。
6.  Mode Configure 在已加密的 IKE 通道里下发 IP、掩码、路由、DNS、域名；IKEv2 中对应 Configuration Payload。
7.  p09 手绘图的两个方向：橙色箭头是业务流量进隧道，红色箭头是网络参数下发。
8.  隧道分割决定哪些流量走隧道；AnyConnect / Cisco Secure Client 支持细粒度分割，Windows 自带客户端通常只有粗粒度开关。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：SSL 与 TLS 是什么关系？为什么 SSL VPN 用的端口是 443？

SSL 是网景公司的私有协议，已淘汰；TLS 是 IETF 对它的标准化后继（TLS 1.2 为 RFC 5246、TLS 1.3 为 RFC 8446）。说"SSL VPN"时实际跑的是 TLS。

**为什么：** 用 443 是因为它是 HTTPS 的知名端口，运营商与防火墙普遍放行，穿透性最好。

#### 问：PAP 与 CHAP 各是几次握手？课堂写的对吗？

PAP 是 **2 次握手**（Request、Ack/Nak），密码明文；CHAP 是 **3 次握手**（Challenge、Response、Success/Failure），只传 MD5 哈希。课堂写的"PAP 3 次、CHAP 4 次"都错了。

**为什么：** CHAP 多一个 Challenge 阶段，且密码不上链路，所以比 PAP 安全，但仍可被字典攻击。

#### 问：为什么远程接入需要"额外认证"，而站点到站点不需要？

设备认证只回答"这台设备是不是我认识的"，回答不了"现在拨进来的是谁"。远程接入要把使用者身份也纳进来，所以要追加用户名密码等用户认证。

**为什么：** 远程接入对端数量多、地址动态、身份是人，撤销权限也靠账号而不是改配置。

#### 问：IKEv1 的"1.5 阶段"叫什么？课堂说它通过 EAP 实现，对吗？

正确名称是 **XAuth（Extended Authentication）**。课堂说"通过 EAP 实现"不准确：XAuth 本身不依赖 EAP，EAP 作为 IKE 内建认证方式是在 **IKEv2** 中正式引入的。

**为什么：** 1.5 阶段包含 XAuth（用户认证）与 Mode Configure（参数下发），位于阶段一与阶段二之间。IKEv2 把这两件事放进了 IKE\_AUTH，不再需要 1.5 阶段。

#### 问：EAP 为什么被称作"容器"？常见 Method 有哪些？

EAP 只规定认证数据怎么封装往返，不规定具体怎么证明身份；具体机制由 EAP Method 决定，所以叫容器。常见有 EAP-MD5、EAP-TLS、PEAP、TEAP、EAP-FAST。

**为什么：** 课堂写的 EAP-MDS 是笔误，应为 EAP-MD5。安全性最高是 EAP-TLS（双方证书），部署最省事是 PEAP / EAP-FAST。

#### 问：Mode Configure 下发哪些参数？它与 DHCP 的本质差别是什么？

典型下发 IP 地址、掩码、路由、DNS 服务器、域名等。差别在于 DHCP 是二层广播协议、跨不了广域网，Mode Configure 走已加密的 IKE 通道，可以在公网上安全完成分配。

**为什么：** IKEv2 中由 Configuration Payload（CFG\_REQUEST / CFG\_REPLY）在 IKE\_AUTH 里完成。

#### 问：p09 手绘图里橙色箭头与红色箭头分别代表什么？

橙色箭头（Client → Server，两条）是客户端的业务流量进入隧道；红色箭头（Server → Client）标注"网络参数（IP, routes, …）"，是 Mode Configure 下发参数。

**为什么：** 这张图的重点就是这两个方向：一边送流量，一边推参数。

#### 问：什么是隧道分割？课堂说"Windows 自带无法实现"该怎么理解？

隧道分割决定哪些流量走 VPN 隧道、哪些走本地互联网。全隧道安全但慢，分割隧道快但客户端可能成为跳板。

**为什么：** Windows 自带客户端通常只有"在远程网络上使用默认网关"这个粗粒度开关，无法按网段下发路由，所以课堂那句话在"细粒度分割"意义上成立；具体能力随版本与连接类型而异，以实际环境为准。

## 12 跨讲补充：IKEv1 两阶段与 IKEv2 四个包

> **本章目标**
>
> 把 p07 下半页与 p08 的 IKE 协商内容补成完整体系：IKE 到底是什么、IKEv1 主模式 6 包与主动模式 3 包各装了什么、二阶段快速模式 3 包在做什么、IKEv2 的 4 个包如何对应 IKEv1 的 6+3 个包、DH 组不一致为什么会变成 6 个包，以及 CREATE\_CHILD\_SA 的用途。

### 12.1 IKE 是什么：三个协议叠在一起 （补全）

课堂原文只有一行："IKE：IKEv1、IKEv2"。补全：

**表 12-1　IKE 体系与相关标准**

| 名词 | 全称 | 作用 | 标准文档 |
| --- | --- | --- | --- |
| ISAKMP | Internet Security Association and Key Management Protocol | 规定 SA 协商的**框架与报文格式**（载荷、交换类型），不规定具体密钥交换算法 | RFC 2408 |
| Oakley | Oakley Key Determination Protocol | 规定用 DH 做密钥交换的**具体机制** | RFC 2412 |
| SKEME | Secure Key Exchange Mechanism | 提供快速密钥更新的设计思路 | — |
| IKEv1 | Internet Key Exchange v1 | 把上面三者组合成可用的密钥协商协议 | RFC 2409 |
| IKEv2 | Internet Key Exchange v2 | 重新设计，去掉阶段概念，交换更少、更安全 | RFC 7296 |

端口与协议号（后面排错经常要用）：

**表 12-2　IKE 与 IPSec 的端口与协议号**

| 用途 | 端口 / 协议号 | 说明 |
| --- | --- | --- |
| IKE 协商 | UDP 500 | 阶段一、阶段二、IKEv2 的协商报文 |
| IKE over NAT（NAT-T） | UDP 4500 | 检测到 NAT 后，IKE 与数据都改走 4500 |
| ESP | 协议号 50 | IPSec 的加密与完整性保护 |
| AH | 协议号 51 | 只做完整性，不加密 |
| GRE | 协议号 47 | DMVPN 隧道保护生成的感兴趣流就是它 |

### 12.2 IKEv1 阶段一：主模式 6 个包 （课堂笔记 P7）

课堂原文对主模式的概括是准确的：MM1-MM2 能力协商、MM3-MM4 密钥协商、MM5-MM6 身份认证。逐包展开：

**表 12-3　IKEv1 主模式（Main Mode）六个包**

| 报文 | 方向 | 携带的载荷 | 目的 | 是否加密 |
| --- | --- | --- | --- | --- |
| MM1 | 发起方 → 响应方 | SA（提案：加密算法、哈希算法、DH 组、对等体认证方式、生存期、NAT 检测能力） | 告诉对方"我支持这些" | 否 |
| MM2 | 响应方 → 发起方 | SA（从中选出一套） | 告诉对方"就用这套" | 否 |
| MM3 | 发起方 → 响应方 | KE（DH 公钥值）、Nonce、NAT-D | 交换 DH 值与随机数，并检测 NAT | 否 |
| MM4 | 响应方 → 发起方 | KE、Nonce、NAT-D | 同上 | 否 |
| MM5 | 发起方 → 响应方 | ID（身份）+ HASH（认证摘要） | 在已加密的通道里证明"我是谁" | **是** |
| MM6 | 响应方 → 发起方 | ID + HASH | 同上 | **是** |

> **为什么主模式要 6 个包**
>
> 因为它坚持**身份保护**：身份（ID）必须放在已经加密的 MM5、MM6 里，而要加密就必须先完成 DH 交换（MM3、MM4），而 DH 交换之前又必须先谈好算法（MM1、MM2）。**三件事按"算法 → 密钥 → 身份"的顺序排队，所以是 3 轮共 6 个包。**

MM5 / MM6 里的 HASH 是用第一阶段协商出的密钥对"ID + 预共享密钥 / 证书"等做的摘要，双方互相验证。它同时承担两个作用：**证明身份**与**证明对方确实拥有协商出的密钥**（测试加密是否成功）。

### 12.3 主动模式：3 个包，但没有身份保护 （课堂笔记 P7）

> **课堂示例勘误**
>
> 课堂把主动模式的三个包写成了 **QM1-QM2-QM3**。快速模式（QM）是二阶段的报文编号；**主动模式（Aggressive Mode）的三个包应编号为 AM1、AM2、AM3**。这是最容易混的一处编号。

**表 12-4　IKEv1 主动模式（Aggressive Mode）三个包**

| 报文 | 方向 | 携带的载荷 | 与主模式的差别 |
| --- | --- | --- | --- |
| AM1 | 发起方 → 响应方 | SA（提案）、KE、Nonce、**ID（明文）** | 把主模式的 MM1 与 MM3 **合并成一个包**，且身份明文 |
| AM2 | 响应方 → 发起方 | SA（选定）、KE、Nonce、ID、**HASH** | 把 MM2、MM4 与一部分 MM6 合并 |
| AM3 | 发起方 → 响应方 | HASH | 完成认证 |

**表 12-5　主模式与主动模式对比**

| 维度 | 主模式（MM） | 主动模式（AM） |
| --- | --- | --- |
| 报文数 | 6 | 3 |
| 身份保护 | **有**（ID 在加密包里） | **无**（ID 明文，抓包可见） |
| 协商速度 | 慢 | 快（对端地址不固定时很关键） |
| NAT 检测 | 支持 | 支持 |
| 预共享密钥匹配 | 按对端地址匹配，地址固定时才可靠 | 可按 ID 匹配，适合动态地址 |
| 典型场景 | 站点到站点、对端地址固定 | Remote Access、对端地址动态 |

> **一句话取舍**
>
> 主动模式用**放弃身份保护**换来了 3 个包的速度与"对端地址可以动态"的能力。这也是为什么 Remote Access 常用主动模式：它本来就要做用户认证，对端地址也不固定。

### 12.4 IKEv1 阶段二：快速模式 3 个包 （课堂笔记 P7）

阶段二建立在已经建立好的 ISAKMP SA 之上（所有报文都被一阶段密钥加密），目的是协商**IPSec SA**（包括用什么转换集、保护哪些流量）。

**表 12-6　IKEv1 快速模式（Quick Mode）三个包**

| 报文 | 方向 | 携带的载荷 | 目的 |
| --- | --- | --- | --- |
| QM1 | 发起方 → 响应方 | HASH、SA（提案）、Nonce、IDi / IDr（感兴趣流） | 提出二阶段参数与要保护的网段 |
| QM2 | 响应方 → 发起方 | HASH、SA（选定）、Nonce、IDi / IDr | 选定参数 |
| QM3 | 发起方 → 响应方 | HASH | 确认，建立 IPSec SA |

> **QM 里的 IDi / IDr 就是"感兴趣流"**
>
> 阶段二协商的 ID（Proxy ID）就是 ACL 定义的那两个网段。**两端 ACL 不完全镜像时，二阶段就会失败**——这是 IPSec 排错里最高频的问题之一。DMVPN 用 `tunnel protection` 时不需要手工写 ACL，因为感兴趣流由 IOS 自动生成（协议号 47，即 GRE）。

快速模式还可以携带 KE 载荷以启用 **PFS（Perfect Forward Secrecy）**：启用后每个 IPSec SA 的密钥都由一次新的 DH 交换产生，即使一阶段的密钥将来泄露，已有的数据也无法被解密。代价是多一次 DH 计算。配置上在 IPSec Profile 里写 `set pfs group2`（课堂没有写，属于可选增强）。

### 12.5 IKEv2：不分阶段，4 个包搞定 （课堂笔记 P8）

课堂原文："IKEv2 通过 4 个包完成协商（如果默认 DH 组不一致：6 个包）"，并给出了与 IKEv1 的对应关系。这部分课堂写得是对的，补全细节：

**表 12-7　IKEv2 四个包与 IKEv1 的对应关系**

| IKEv2 报文 | 携带的载荷 | 对应 IKEv1 | 产出 |
| --- | --- | --- | --- |
| **IKE\_SA\_INIT\_I**（请求） | SAi1（提案）、KEi（DH 值）、Ni（nonce）、NAT 检测 | MM1 + MM3 | — |
| **IKE\_SA\_INIT\_R**（响应） | SAr1（选定）、KEr、Nr、NAT 检测，可选 CERTREQ | MM2 + MM4 | 双方算出 **IKEv2 SA**（相当于 ISAKMP SA） |
| **IKE\_AUTH\_I**（请求） | IDi、AUTH、SAi2（Child SA 提案）、TSi / TSr（流量选择器），可选 CERT / CFG / EAP | MM5 + QM1 | — |
| **IKE\_AUTH\_R**（响应） | IDr、AUTH、SAr2、TSi / TSr，可选 CERT / CFG | MM6 + QM2 | 完成认证并建立 **Child SA**（相当于 IPSec SA） |

> **为什么 IKEv2 只要 4 个包**
>
> 它把 IKEv1 的"阶段一 + 阶段二"压缩成两次交换：**IKE\_SA\_INIT 完成算法协商与 DH 交换（明文），IKE\_AUTH 完成身份认证并顺便协商 Child SA（加密）**。身份仍然放在加密包里（保留了主模式的身份保护），但省掉了"阶段二再开一轮交换"的开销。

IKEv2 的流量选择器（TSi / TSr）对应 IKEv1 快速模式的 ID（感兴趣流）。它比 IKEv1 更灵活：可以带多组网段，也可以在 `set security-association` 之外用 `set ikev2-profile` 与 `set reverse-route` 等方式配合。

### 12.6 DH 组不一致为什么会变成 6 个包 （课堂笔记 P8）

课堂原文："如果发起方默认的 DH 组响应方不支持：响应方会告知使用哪个 DH 组，然后重新协商 IKE\_SA\_INIT"。补全机制：

1.  发起方在 IKE\_SA\_INIT\_I 里带着自己**首选的 DH 组**发起 KE 载荷；
2.  响应方发现该组自己不支持（或认为不安全），**不丢弃也不直接失败**，而是回一个带 **INVALID\_KE\_PAYLOAD** 的响应，里面写明"请改用 group X"；
3.  发起方用新的 DH 组**重发** IKE\_SA\_INIT\_I；
4.  这次协商成功，随后正常进行 IKE\_AUTH。

于是总共 2（失败的一次）+ 2（重来）+ 2（IKE\_AUTH）= **6 个包**。这是 IKEv2 相比 IKEv1 的一个明显改进：**IKEv1 遇到 DH 组不匹配通常直接协商失败，需要人工排查**；IKEv2 能自动协商出可用的组。

> **实验提示**
>
> 想亲眼看到 6 个包，可以把两端的 `crypto ikev2 proposal` 里的 `group` 写成完全不相交的集合（例如一端只有 group 2、另一端只有 group 14），然后在 `debug crypto ikev2` 里观察 INVALID\_KE\_PAYLOAD 与重发。**debug 输出随版本差异较大，以设备实际输出为准。**

### 12.7 CREATE\_CHILD\_SA 与 IKEv2 的其他能力 （课堂笔记 P8）

课堂原文："CREATE Child SA：协商新的 Child SA（不用做对等体认证了）"。展开：

**表 12-8　IKEv2 的三种交换**

| 交换 | 何时使用 | 是否需要重新认证 | 作用 |
| --- | --- | --- | --- |
| IKE\_SA\_INIT | 首次建立 | — | 算法协商 + DH + nonce + NAT 检测 |
| IKE\_AUTH | 紧跟 IKE\_SA\_INIT | 是 | 身份认证 + 建立第一个 Child SA + 可选配置下发 / EAP |
| **CREATE\_CHILD\_SA** | 之后任意时刻 | **否** | 协商**新的** Child SA，或**重协商** IKE SA（rekey） |

CREATE\_CHILD\_SA 的两种用途：① 新增一条 Child SA（例如新增一个网段需要加密）；② **rekey**——SA 生存期到期前主动更换密钥。由于它复用已有的 IKEv2 SA，**不需要重新做身份认证**，开销远小于重新协商。

课堂还列出了 IKEv2 的能力，补全如下：

**表 12-9　IKEv2 支持的组网模式与原生特性**

| 能力 | 说明 |
| --- | --- |
| Site-to-Site | LAN-to-LAN，经典点对点 VPN |
| Server-Client | 客户端拨入服务端 |
| Remote-Access | 远程接入，配合 EAP 与配置下发 |
| Hub-Spoke | 中心到分支，DMVPN 的典型形态 |
| Partial meshes | Spoke-to-Spoke，按需建立直连隧道 |
| 原生 NAT-T | 内置 NAT 检测与 UDP 4500 封装（RFC 3948），不需要额外配置 |
| 原生 DPD | 内置死对端检测（RFC 3706），多数 IOS 版本默认启用，**以设备实际行为为准** |
| MOBIKE | 移动客户端地址变化时不需要重建 SA（RFC 4555） |

> **"原生"两个字的含义**
>
> IKEv1 要实现 NAT-T、DPD 得靠扩展（NAT-T 需额外命令、DPD 靠 `crypto isakmp keepalive`），IKEv2 把它们**做进了协议本身**，多数场景下不需要额外配置。这也是 IKEv2 部署更省事的原因之一。

### 12.8 一个加密引擎同时支持 IPv4 与 IPv6 （课堂笔记 P8）

课堂原文："一个加密引擎可以同时支持 IPv4 和 IPv6（IKEv1 需要两个 crypto-map）"。补全：

-   **IKEv2 的策略匹配更灵活**：`crypto ikev2 policy` 里可以按**本端地址与 VRF** 匹配，同一套 proposal / keyring / profile 可以同时服务 IPv4 与 IPv6 对端，不需要为每种地址族各写一套。
-   **IKEv1 的 Crypto Map 绑定在接口上**，一个 crypto-map 条目只匹配一种地址族的感兴趣流；要在同一台设备上同时做 IPv4 与 IPv6 的 IPSec，通常需要两套 crypto-map 与两套 ACL。
-   实际部署时还要确认平台是否**硬件支持**相应的算法与地址族组合，**以设备实际能力为准**。

> **一句话**
>
> IKEv2 的"策略 + Profile"是**按对端身份与地址匹配**的，天然对地址族不敏感；IKEv1 的 Crypto Map 是**按接口 + ACL** 匹配的，地址族一变就要另写一套。

### 12.9 IKEv1 与 IKEv2 对比总表 （补全）

**表 12-10　IKEv1 与 IKEv2 全面对比**

| 维度 | IKEv1 | IKEv2 |
| --- | --- | --- |
| 标准文档 | RFC 2409 | RFC 7296 |
| 协商结构 | 分两阶段（一阶段 + 二阶段） | **不分阶段**，两次交换 |
| 建立 SA 的报文数 | 主模式 6 + 快速模式 3 = 9 | **4**（DH 不匹配时 6） |
| 身份保护 | 主模式有，主动模式无 | 有（ID 在加密的 IKE\_AUTH 里） |
| 用户认证 | 靠 1.5 阶段 XAuth（扩展） | **内建 EAP** |
| 参数下发 | 靠 Mode Configure（扩展） | **内建 Configuration Payload** |
| NAT-T | 需额外配置 / 扩展 | 原生支持 |
| DPD | 需 `crypto isakmp keepalive` | 原生支持 |
| DH 组不匹配 | 通常直接协商失败 | 自动返回可选组并重试 |
| 新增 / 重协商 SA | 再走一轮快速模式 | CREATE\_CHILD\_SA，无需重新认证 |
| IPv4 / IPv6 共存 | 通常要两套 crypto-map | 一套策略即可（视平台能力） |
| 配置复杂度 | 概念多、容易配错 | 概念少、配置更直观 |

### 12.10 验证命令与期望输出 （补全）

**IKE 层验证命令与期望输出（示意）**

```
! IKEv1 一阶段
R1#show crypto isakmp sa
IPv4 Crypto ISAKMP SA
dst             src             state          conn-id status
61.128.1.2      202.100.1.1     QM_IDLE        1001    ACTIVE
! 正常：state 为 QM_IDLE、status 为 ACTIVE；长期停在 MM_NO_STATE 说明卡住

! IKEv2
R1#show crypto ikev2 sa
 IPv4 Crypto IKEv2 SA

Tunnel-id Local                 Remote                fvrf/ivrf            Status
1         202.100.1.1/500       61.128.1.2/500        none/none            READY
      Encr: AES-CBC, keysize: 128, PRF: SHA256, Hash: SHA96, DH Grp:14, Auth sign: PSK, Auth verify: PSK
      Life/Active Time: 86400/215 sec
! 正常：Status 为 READY；fvrf/ivrf 显示 VRF 归属

! 会话总览
R1#show crypto session
Crypto session current status
Interface: GigabitEthernet0/1
Session status: UP-ACTIVE
Peer: 61.128.1.2 port 500
  IKEv2 SA: local 202.100.1.1/500 remote 61.128.1.2/500 Active
  IPSEC FLOW: permit ip 172.16.3.0/255.255.255.0 172.16.2.0/255.255.255.0
        Active SAs: 2, origin: crypto map
```

> **怎么读**
>
> IKEv1 看 `QM_IDLE` + `ACTIVE`；IKEv2 看 `READY`，并核对 `Encr / PRF / DH Grp / Auth sign / Auth verify` 是否与 proposal、keyring 预期一致；`show crypto session` 看会话是否 `UP-ACTIVE` 以及感兴趣流是否正确。**不同 IOS / IOS-XE 版本的字段与顺序有差异，以设备实际输出为准。**

本章小结

1.  IKE 由 ISAKMP（框架，RFC 2408）、Oakley（DH 机制）与 SKEME 组合而成；IKEv1 是 RFC 2409，IKEv2 是 RFC 7296。
2.  IKEv1 主模式 6 个包：MM1-MM2 算法协商、MM3-MM4 DH 与 nonce 与 NAT 检测、MM5-MM6 身份认证（加密）；顺序是"算法 → 密钥 → 身份"，目的是保护身份。
3.  主动模式 3 个包，编号是 **AM1-AM3**（课堂误写成 QM1-QM3），用放弃身份保护换来速度与动态地址支持。
4.  快速模式 3 个包（QM1-QM3）协商 IPSec SA，其中的 ID 就是感兴趣流；两端 ACL 不镜像是二阶段失败的高频原因。
5.  IKEv2 用 4 个包完成：IKE\_SA\_INIT（≈MM1+MM3 / MM2+MM4）与 IKE\_AUTH（≈MM5+QM1 / MM6+QM2），同时产生 IKEv2 SA 与 Child SA。
6.  DH 组不一致时响应方回 INVALID\_KE\_PAYLOAD，发起方换组重发，总包数变成 6；IKEv1 遇到这种情况通常直接失败。
7.  CREATE\_CHILD\_SA 用于新增 Child SA 或 rekey，不需要重新做身份认证。
8.  IKEv2 原生支持 NAT-T、DPD、EAP、配置下发与 MOBIKE，并能让一套策略同时服务 IPv4 与 IPv6。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：IKEv1 主模式为什么需要 6 个包？

因为它坚持身份保护：身份必须放在已加密的 MM5、MM6 里；要加密必须先完成 DH 交换（MM3、MM4）；DH 之前必须先谈好算法（MM1、MM2）。三件事按"算法 → 密钥 → 身份"排队，3 轮共 6 个包。

**为什么：** MM5、MM6 的 HASH 同时完成"证明身份"与"证明对方拥有协商出的密钥"两件事。

#### 问：主动模式的三个包应该怎么编号？它与主模式的核心差别是什么？

编号是 **AM1、AM2、AM3**（课堂误写成 QM1-QM3，QM 是快速模式的编号）。核心差别是主动模式**没有身份保护**——ID 在 AM1 里明文发送。

**为什么：** 主动模式把 MM1 与 MM3 合并成一个包，用放弃身份保护换来速度与"对端地址可以动态"的能力，适合 Remote Access。

#### 问：快速模式协商的 ID（Proxy ID）是什么？为什么两端 ACL 必须镜像？

QM1/QM2 里的 IDi / IDr 就是感兴趣流，即 ACL 定义的要保护的网段。两端 ACL 必须互为镜像，否则二阶段协商不通过。

**为什么：** DMVPN 用 `tunnel protection` 时不需要手工写 ACL，IOS 自动生成协议号 47（GRE）的感兴趣流。

#### 问：IKEv2 的四个包分别对应 IKEv1 的哪些包？

IKE\_SA\_INIT\_I ≈ MM1+MM3，IKE\_SA\_INIT\_R ≈ MM2+MM4，IKE\_AUTH\_I ≈ MM5+QM1，IKE\_AUTH\_R ≈ MM6+QM2。一次协商同时产生 IKEv2 SA 与 Child SA。

**为什么：** IKE\_AUTH 里还可能带 Configuration Payload 与 EAP，对应 IKEv1 的 Mode Configure 与 XAuth。

#### 问：为什么 DH 组不一致时 IKEv2 会变成 6 个包？IKEv1 会怎样？

响应方发现发起方首选的 DH 组不支持时，回一个带 INVALID\_KE\_PAYLOAD 的响应并指明可用组，发起方换组重发 IKE\_SA\_INIT，于是变成 2+2+2 共 6 个包。

**为什么：** IKEv1 遇到 DH 组不匹配通常直接协商失败，需要人工排查；这是 IKEv2 的改进之一。

#### 问：CREATE\_CHILD\_SA 有什么用？为什么说它不需要重新认证？

用于新增 Child SA（例如新增加密网段）或 rekey（SA 到期前更换密钥）。它复用已经建立的 IKEv2 SA，所以不需要重新做身份认证，开销远小于重新协商。

**为什么：** 这与 IKEv1 形成对比：IKEv1 要新 SA 就得再走一轮快速模式。

#### 问："原生支持 NAT-T 与 DPD"是什么意思？IKEv1 怎么做这两件事？

IKEv2 把 NAT 检测与死对端检测做进了协议本身，多数场景不需要额外配置；IKEv1 需要靠扩展与额外命令（如 `crypto isakmp keepalive 10 3`）。

**为什么：** NAT-T 相关标准为 RFC 3948（UDP 4500），DPD 为 RFC 3706；IKEv2 的 DPD 多数版本默认启用，以设备实际行为为准。

#### 问：课堂说"一个加密引擎同时支持 IPv4 和 IPv6，IKEv1 需要两个 crypto-map"，为什么？

IKEv2 的策略按对端身份与地址匹配，同一套 proposal / keyring / profile 可以同时服务两种地址族；IKEv1 的 Crypto Map 绑定在接口并靠 ACL 匹配感兴趣流，地址族一变就要另写一套。

**为什么：** 实际部署还要确认平台硬件是否支持相应算法与地址族组合，以设备实际能力为准。

## 13 跨讲补充：IKEv2 配置、两种模式与 Smart Default

> **本章目标**
>
> 逐行读懂 p10、p11 的 IKEv2 配置：说清 Proposal / Policy / Keyring / Profile 四件套各自解决什么、`pre-shared-key local` 与 `remote` 到底谁验证谁、Crypto Map 模式与 IPSec Profile 模式的差别与各自适用场景、Smart Default 为什么"不同产品之间不建议使用"，并掌握验证与清除命令的期望输出。

> **本章来源与定位**
>
> 本章内容出自 p10 与 p11，同样是**跨讲补充**，不是本讲 DMVPN HA 的正题。p10 的拓扑是**另一个实验**（三台路由器 R1 / R2 / R3 加上 Internet），与本讲双传输实验的地址规划不同；p10 右侧 keyring 示例里的 peer R4 地址 `218.106.4.4` 也与本讲的 R4（`202.100.2.4`）不同，属于另一个实验的素材。

### 13.1 拓扑逐条解读 （课堂笔记 P10）

**表 13-1　p10 拓扑的地址规划**

| 设备 | 接口 | 地址 | 所在网段 | 角色 |
| --- | --- | --- | --- | --- |
| R3 | Lo0 | `172.16.3.3/24` | `172.16.3.0/24` | R1 一侧的业务网段 |
| R3 | Ge0/0 | `.3` | `10.1.13.0/24` | 与 R1 直连 |
| R1 | Lo0 | `172.16.1.1/24` | `172.16.1.0/24` | R1 自身网段 |
| R1 | Ge0/0 | `.1` | `10.1.13.0/24` | 接 R3 |
| R1 | Ge0/1 | `.1` | `202.100.1.0/24` | **接 Internet（挂 Crypto Map 的接口）** |
| Internet | Ge0/1 | `.10` | `202.100.1.0/24` | 运营商侧 |
| Internet | Ge0/0 | `.10` | `61.128.1.0/24` | 运营商侧 |
| R2 | Ge0/0 | `.2` | `61.128.1.0/24` | **接 Internet（挂 Crypto Map 的接口）** |
| R2 | Lo0 | `172.16.2.2/24` | `172.16.2.0/24` | R2 自身网段 |

要保护的业务是 **R1 一侧的 `172.16.3.0/24` 与 R2 一侧的 `172.16.2.0/24` 之间的互访**。p10 右侧标注了 R2 侧要做的四件事：IKEv2 Proposal、IKEv2 Policy、IKEv2 Keyring、IKEv2 Profile——这正是 IKEv2 配置的"四件套"。

### 13.2 两种配置模式对比 （课堂笔记 P10）

课堂原文列出了两种模式的配置清单：

**表 13-2　Crypto Map 模式与 IPSec Profile 模式**

| 步骤 | Crypto Map 模式 | IPSec Profile 模式 |
| --- | --- | --- |
| IKEv2 部分 | Proposal、Policy、Keyring、Profile | Proposal、Policy、Keyring、Profile（**完全相同**） |
| IPSec 转换集 | `crypto ipsec transform-set` | `crypto ipsec transform-set`（相同） |
| 感兴趣流 | **必须手写 ACL** | **不需要**（由隧道自动决定） |
| 策略对象 | `crypto map <名字> <序号> ipsec-isakmp` | `crypto ipsec profile <名字>` |
| 对端 | `set peer <对端地址>` | 不需要（由隧道 / NHRP 决定） |
| 应用位置 | **物理接口**下 `crypto map <名字>` | **隧道接口**下 `tunnel protection ipsec profile <名字>` |
| 典型场景 | 站点到站点、感兴趣流明确 | **DMVPN、GRE over IPSec、FlexVPN** |

> **为什么 DMVPN 只能用 Profile 模式**
>
> Crypto Map 必须挂在**物理接口**上，并且要手写感兴趣流 ACL；而 DMVPN 的隧道是**mGRE**，对端地址由 NHRP 动态解析，事先根本不知道有哪些对端，也无法用一条 ACL 描述所有 Spoke。`tunnel protection` 把保护绑定在**隧道接口**上，感兴趣流自动生成为"协议号 47（GRE）"，因此 DMVPN 用的一律是 IPSec Profile 模式。

### 13.3 IKEv2 四件套：各自解决什么 （补全）

**表 13-3　IKEv2 Proposal / Policy / Keyring / Profile**

| 组件 | 命令 | 解决什么 | 可否省略 |
| --- | --- | --- | --- |
| Proposal | `crypto ikev2 proposal <名字>` | 定义**算法集合**：加密算法、完整性算法、DH 组、PRF | 可省略（用默认 proposal） |
| Policy | `crypto ikev2 policy <名字>` | 决定**哪些流量**用这套 proposal：可按本端地址、VRF 匹配，并关联一个或多个 proposal | 可省略（用默认 policy） |
| Keyring | `crypto ikev2 keyring <名字>` | 定义**对端与预共享密钥**，一个 keyring 里可以有多个 `peer` | 用预共享密钥认证时**必选** |
| Profile | `crypto ikev2 profile <名字>` | **打包策略**：匹配对端身份、指定认证方式、调用 keyring，可选身份、地址池等 | **必选** |

> **四件套的调用关系**
>
> Crypto Map / IPSec Profile 通过 `set ikev2-profile` 引用 **Profile** → Profile 通过 `keyring local` 引用 **Keyring**，并通过 `match identity remote` 匹配对端 → **Policy** 按本端地址 / VRF 把流量导向 **Proposal** → Proposal 决定具体算法。**Keyring 与 Profile 是"对端维度"，Policy 与 Proposal 是"本端与算法维度"。**

### 13.4 R1 完整配置逐行解读 （课堂笔记 P11）

**R1（IKEv2，Crypto Map 模式）课堂原始配置与注释**

```
crypto ikev2 proposal PROP                  ! 指定加密算法、哈希算法、DH组
 encryption aes-cbc-128 aes-cbc-192 aes-cbc-256   ! 可以同时指定多个
 integrity sha1 sha256 sha384 sha512               ! 可以同时指定多个
 group 2 5 14                                    ! 可以同时指定多个，第一个为首选，建议两边相同
crypto ikev2 policy POLI                     ! 可以 match 自己的地址和 VRF
 proposal PROP                                   ! 关联 Proposal
crypto ikev2 keyring KR                      ! 定义 IKEv2 Keyring，可以携带多个 peer
 peer R2                                         ! 其中一个 peer
  address 61.128.1.2                             ! 跟哪个地址使用以下 pre-shared-key
  pre-shared-key local CCIE!nfr4                 ! 本端出示给对端的密钥
  pre-shared-key remote CCIEToBe                 ! 期望对端出示的密钥
crypto ikev2 profile IKEV2-P                ! 定义 IKEv2 Profile（打包策略）
 match identity remote address 61.128.1.2        ! match 对端身份，先确定身份再协商
 authentication remote pre-share                ! 对端用 pre-share-key 认证
 authentication local pre-share                 ! 本端用 pre-share-key 认证
 keyring local KR                               ! 调用 IKEv2 Keyring
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode tunnel                                    ! Crypto Map 模式通常用 tunnel 模式
ip access-list extended VPN                  ! 定义感兴趣流
 permit ip 172.16.3.0 0.0.0.255 172.16.2.0 0.0.0.255
crypto map CMAP 10 ipsec-isakmp             ! 定义 Crypto Map
 match address VPN                              ! 调用感兴趣流
 set peer 61.128.1.2                            ! 指定对等体
 set transform-set TS                           ! 调用转换集
 set ikev2-profile IKEV2-P                      ! 调用 IKEv2 Profile
interface GigabitEthernet0/1
 crypto map CMAP                                ! 出接口调用 Crypto Map
```

**表 13-4　关键配置行怎么读**

| 配置行 | 含义 | 配错的后果 |
| --- | --- | --- |
| `encryption …` / `integrity …` / `group …` | 每个算法都可以写多个，按顺序表示偏好 | 两端**没有交集**则协商失败 |
| `crypto ikev2 policy` | 按本端地址 / VRF 决定哪条流量用哪套 proposal | 匹配不到则用不上你定义的 proposal |
| `peer R2` + `address 61.128.1.2` | keyring 里一个对端条目，地址决定与哪个对端匹配 | 地址写错则找不到对应密钥 |
| `pre-shared-key local / remote` | 本端出示的密钥 / 期望对端出示的密钥 | 两端不交叉匹配则认证失败 |
| `match identity remote address` | 按对端身份匹配，决定用哪套认证与密钥 | 匹配不上则用错 profile 或直接失败 |
| `authentication local / remote pre-share` | 本端与对端都用预共享密钥认证 | 若一端写 rs-sig 一端写 pre-share 则协商失败 |
| `match address VPN` | Crypto Map 用 ACL 定义感兴趣流 | 两端 ACL 不镜像则二阶段失败 |
| `mode tunnel` | IPSec 隧道模式（Crypto Map 场景的常规选择） | 与对端不一致则协商失败；DMVPN 里应写 `transport` |

### 13.5 `pre-shared-key local` 与 `remote`：最容易记反的一对 （补全）

> **课堂注释容易误读**
>
> 课堂给 R1 的注释是：`pre-shared-key local CCIE!nfr4 //要求对端用哪个密钥认证`、`pre-shared-key remote CCIEToBe //对端要求用哪个密钥认证`。这两句把方向说反了，容易让人配错。**按命令语义：`local` 是本端出示给对端的密钥（对端用它验证本端）；`remote` 是本端期望对端出示的密钥（本端用它验证对端）。**判断标准很简单：**R1 的 `local` 必须等于 R2 的 `remote`，反之亦然。**

**两端 keyring 的交叉匹配关系**

```
! R1 的 keyring
crypto ikev2 keyring KR
 peer R2
  address 61.128.1.2
  pre-shared-key local  CCIE!nfr4     ! 我出示 CCIE!nfr4
  pre-shared-key remote CCIEToBe      ! 我期望对端出示 CCIEToBe

! R2 的 keyring
crypto ikev2 keyring KR
 peer R1
  address 202.100.1.1
  pre-shared-key local  CCIEToBe      ! 我出示 CCIEToBe —— 与 R1 的 remote 一致
  pre-shared-key remote CCIE!nfr4     ! 我期望对端出示 CCIE!nfr4 —— 与 R1 的 local 一致
```

> **一句话记住**
>
> **local 是"我给别人的"，remote 是"我要求别人给的"。两端互为镜像才能通过认证。**课堂上这两行的密钥值配得是对的（交叉匹配），只是注释方向写反了。

### 13.6 R2 配置与"两端算法不一致为什么还能通" （课堂笔记 P11）

R2 的 proposal 与 R1 **故意不一样**：

**R2 的 IKEv2 proposal 与其余配置**

```
crypto ikev2 proposal PROP
 encryption 3des aes-cbc-128 aes-cbc-192
 integrity md5 sha1 sha256 sha384
 group 1 2 5
crypto ikev2 policy POLI
 proposal PROP
crypto ikev2 keyring KR
 peer R1
  address 202.100.1.1
  pre-shared-key local CCIEToBe
  pre-shared-key remote CCIE!nfr4
crypto ikev2 profile IKEV2-P
 match identity remote address 202.100.1.1
 authentication remote pre-share
 authentication local pre-share
 keyring local KR
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode tunnel
ip access-list extended VPN
 permit ip 172.16.2.0 0.0.0.255 172.16.3.0 0.0.0.255   ! 与 R1 的 ACL 互为镜像
crypto map CMAP 10 ipsec-isakmp
 match address VPN
 set peer 202.100.1.1
 set transform-set TS
 set ikev2-profile IKEV2-P
interface GigabitEthernet0/0
 crypto map CMAP
```

**表 13-5　R1 与 R2 的算法集合交集**

| 参数 | R1 | R2 | 交集（可协商） |
| --- | --- | --- | --- |
| encryption | aes-cbc-128 / 192 / 256 | 3des / aes-cbc-128 / aes-cbc-192 | **aes-cbc-128、aes-cbc-192** |
| integrity | sha1 / sha256 / sha384 / sha512 | md5 / sha1 / sha256 / sha384 | **sha1、sha256、sha384** |
| group | 2 / 5 / 14 | 1 / 2 / 5 | **2、5** |

> **为什么算法不用写得一模一样**
>
> IKE 协商是**取交集**：只要两端集合里有共同项就能协商成功。课堂故意把两端写成不同集合，就是为了演示这一点。真正需要注意的是**首选顺序**——课堂注释提醒"第一个为首选，建议两边相同"，因为两端首选不同可能选出不同算法（取决于谁做响应方），在排错时容易造成困惑。**生产环境建议两端算法集合与顺序完全一致**，减少不确定性。

### 13.7 验证与清除命令 （课堂笔记 P11）

**课堂给出的验证与清除命令**

```
Router#show crypto session      ! 查看 VPN 会话
Router#show crypto ikev2 sa     ! 查看 IKEv2 SA
Router#show crypto ipsec sa     ! 查看 Child SA
Router#clear crypto session     ! 清除 IPSec 会话
Router#clear crypto ikev2 sa    ! 清除 IKEv2 SA
Router#clear crypto sa          ! 清除 Child SA
```

**show crypto ikev2 sa 期望输出（示意）**

```
R1#show crypto ikev2 sa
 IPv4 Crypto IKEv2 SA

Tunnel-id Local                 Remote                fvrf/ivrf            Status
1         202.100.1.1/500       61.128.1.2/500        none/none            READY
      Encr: AES-CBC, keysize: 128, PRF: SHA256, Hash: SHA96, DH Grp:2, Auth sign: PSK, Auth verify: PSK
      Life/Active Time: 86400/180 sec
! 看什么：Status 为 READY；Encr / PRF / DH Grp 是否落在两端交集里；Auth sign 与 verify 都是 PSK

R1#show crypto ipsec sa
interface: GigabitEthernet0/1
    Crypto map tag: CMAP, local addr 202.100.1.1
   protected vrf: (none)
   local  ident (addr/mask/prot/port): (172.16.3.0/255.255.255.0/0/0)
   remote ident (addr/mask/prot/port): (172.16.2.0/255.255.255.0/0/0)
   current_peer 61.128.1.2 port 500
     #pkts encaps: 200, #pkts encrypt: 200, #pkts digest: 200
     #pkts decaps: 200, #pkts decrypt: 200, #pkts verify: 200
! 看什么：local ident 与 remote ident 是否与 ACL 一致；encaps 与 decaps 是否同步增长
```

> **清除命令的使用时机**
>
> 改了 proposal、keyring 或 ACL 之后，**旧的 SA 不会自动按新配置重建**，需要清除。常见做法是先 `clear crypto session`（一次性清掉 IKE 与 IPSec 会话），再从感兴趣流侧重新触发流量。**生产环境清除会中断业务，要选维护窗口；不同平台的清除粒度与命令形式有差异，以设备实际输出为准。**

### 13.8 Smart Default：用默认值省配置，但别跨产品 （课堂笔记 P11）

课堂原文："Smart Default：利用默认参数简化配置（不同的产品之间不建议使用）"，并给出四条必选 / 可选结论：

**表 13-6　IKEv2 Smart Default 的必选与可选**

| 组件 | 是否必选 | 原因 |
| --- | --- | --- |
| IKEv2 Proposal | **可选** | 不配时使用系统自带的默认 proposal，包含一套常用算法 |
| IKEv2 Policy | **可选** | 不配时使用默认 policy，通常匹配全局路由表中的所有本端地址 |
| IKEv2 Keyring | **用预共享密钥时必选** | 密钥没有默认值，必须显式定义 |
| IKEv2 Profile | **必选** | 对端身份匹配、认证方式、keyring 引用都要靠它 |

> **为什么"不同产品之间不建议使用"**
>
> 因为**默认 proposal / policy 的内容是各产品自己的实现**：不同平台（IOS、IOS-XE、ASA、Firepower、第三方设备）自带的默认算法集合、DH 组与首选顺序并不保证一致。不写死 proposal 时，两端可能**协商出你没预期的算法**，或者在某些组合下根本没有交集。工程建议：**两端显式定义 proposal 并保持一致**，只有在本端自闭环、且明确知道默认行为时才用 Smart Default。

> **一句话记忆**
>
> Smart Default 省的是"算法"和"匹配范围"，省不了"密钥"与"对端身份"。**Keyring（用 PSK 时）与 Profile 永远必写。**

### 13.9 IKEv2 在 DMVPN 里怎么用 （补全）

本讲的两个实验用的都是 IKEv1（`crypto isakmp policy`）。如果要把 DMVPN 换成 IKEv2，改动集中在 crypto 部分，隧道与 NHRP 配置**完全不变**：

**DMVPN 场景下的 IKEv2 配置（IPSec Profile 模式）**

```
crypto ikev2 proposal PROP
 encryption aes-cbc-256
 integrity sha256
 group 14
crypto ikev2 policy POLI
 proposal PROP
crypto ikev2 keyring KR
 peer R2
  address 61.128.1.2
  pre-shared-key local CCIE!nfr4
  pre-shared-key remote CCIEToBe
crypto ikev2 profile IKEV2-P
 match identity remote address 61.128.1.2
 authentication remote pre-share
 authentication local pre-share
 keyring local KR
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport                     ! DMVPN 用传输模式，与 IKEv1 版本一致
crypto ipsec profile IPSEC-P
 set transform-set TS
 set ikev2-profile IKEV2-P         ! 用 set ikev2-profile 代替 IKEv1 的 isakmp-profile
interface Tunnel0
 tunnel protection ipsec profile IPSEC-P
```

> **换 IKEv2 的三个注意点**
>
> ① `crypto ipsec profile` 里用 `set ikev2-profile` 取代 `set isakmp-profile`；② 转换集仍然写 `mode transport`（DMVPN 不变）；③ **密钥匹配要按对端身份**，多 Spoke 场景下 keyring 里要逐个写 peer，或配合证书避免密钥管理爆炸。**双传输场景下若对端在 VRF 里，还要确认 IKEv2 profile 与 keyring 对 VRF 的支持方式，具体语法随平台而异，以设备实际帮助为准。**

### 13.10 常见错误对照表 （补全）

**表 13-7　IKEv2 配置常见故障**

| 现象 | 最可能的原因 | 验证命令 | 处理 |
| --- | --- | --- | --- |
| IKE\_SA\_INIT 一直重发 | 两端 proposal 没有交集；DH 组不匹配未重试成功 | `debug crypto ikev2` | 对齐 encryption / integrity / group |
| 到了 IKE\_AUTH 失败 | keyring 的 local / remote 没交叉匹配；认证方式不一致 | `show crypto ikev2 sa`、`debug crypto ikev2` | 让两端 local 与对方 remote 一致 |
| 认证通过但 Child SA 建立失败 | 两端 ACL 不镜像；转换集不匹配；mode 不一致 | `show crypto ipsec sa` | 对齐 ACL 与转换集 |
| 找不到 keyring / profile | `set ikev2-profile` 引用的名字写错 | `show run | section ikev2` | 核对名字 |
| 用了 Smart Default 但算法不理想 | 两端默认 proposal 内容不同 | `show crypto ikev2 proposal` | 显式定义两端一致的 proposal |
| 改了配置但行为不变 | 旧 SA 未清除 | `show crypto ikev2 sa` | `clear crypto session` 后重新触发流量 |
| policy 不生效 | policy 的匹配条件（本端地址 / VRF）没覆盖该流量 | `show crypto ikev2 policy` | 调整 match 条件或加 default policy |

本章小结

1.  IKEv2 四件套：Proposal 定义算法、Policy 决定哪些流量用哪套 proposal、Keyring 定义对端与密钥、Profile 打包身份匹配与认证方式并引用 keyring。
2.  Crypto Map 模式挂在**物理接口**、必须手写感兴趣流 ACL；IPSec Profile 模式挂在**隧道接口**、感兴趣流自动生成——DMVPN 只能用后者。
3.  `pre-shared-key local` 是本端出示给对端的密钥，`remote` 是期望对端出示的密钥；R1 的 local 必须等于 R2 的 remote。课堂注释方向写反了。
4.  两端算法集合不必相同，协商取交集；生产环境建议两端完全一致以减少不确定性。
5.  验证三件套：`show crypto session`、`show crypto ikev2 sa`、`show crypto ipsec sa`；改配置后要用 `clear` 系列命令让 SA 重建。
6.  Smart Default：Proposal 与 Policy 可省，Keyring（用 PSK 时）与 Profile 必选；不同产品的默认内容不保证一致，不建议跨产品使用。
7.  DMVPN 换 IKEv2 时，隧道与 NHRP 配置不变，只把 `set isakmp-profile` 换成 `set ikev2-profile`，转换集仍是 `mode transport`。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：IKEv2 的 Proposal、Policy、Keyring、Profile 各解决什么问题？哪些可以省略？

Proposal 定义算法集合（加密、完整性、DH 组、PRF）；Policy 按本端地址 / VRF 决定哪些流量用哪套 proposal；Keyring 定义对端与预共享密钥；Profile 打包对端身份匹配、认证方式并引用 keyring。

**为什么：** Smart Default 下 Proposal 与 Policy 可省（用默认值），用预共享密钥时 Keyring 必选，Profile 永远必选。

#### 问：Crypto Map 模式与 IPSec Profile 模式的核心差别是什么？DMVPN 为什么只能用后者？

Crypto Map 挂在物理接口、必须手写感兴趣流 ACL、必须写 `set peer`；IPSec Profile 挂在隧道接口、感兴趣流自动生成、对端由隧道 / NHRP 决定。

**为什么：** DMVPN 用 mGRE，对端由 NHRP 动态解析，事先不知道有哪些对端，也没法用一条 ACL 描述所有 Spoke，所以只能靠 `tunnel protection` 引用 IPSec Profile。

#### 问：`pre-shared-key local` 与 `remote` 到底谁验证谁？两端要怎么配？

`local` 是本端出示给对端的密钥（对端用它验证本端），`remote` 是本端期望对端出示的密钥（本端用它验证对端）。两端必须交叉匹配：R1 的 local 等于 R2 的 remote。

**为什么：** 课堂给 R1 的注释把方向说反了，容易配错。课堂配置的密钥值本身是对的（交叉匹配）。

#### 问：课堂里 R1 与 R2 的 IKEv2 proposal 写得不一样，为什么还能协商成功？

因为 IKE 协商是取交集：R1 与 R2 的 encryption 交集是 aes-cbc-128 / 192，integrity 交集是 sha1 / sha256 / sha384，group 交集是 2 与 5，只要存在共同项即可。

**为什么：** 需要注意首选顺序——两端首选不同可能选出不同算法；生产环境建议两端算法集合与顺序完全一致。

#### 问：`match identity remote address` 起什么作用？

它按对端身份匹配 IKEv2 Profile，决定用哪套认证方式与哪个 keyring。先确定身份再协商密钥，避免用错策略。

**为什么：** 在多对端场景里尤其重要：一个 profile 匹配多个 peer，或者为不同对端建不同 profile，都靠这条语句区分。

#### 问：改了 proposal 或 keyring 之后，为什么行为没有变化？

因为旧的 IKEv2 SA 与 Child SA 还在，不会按新配置自动重建。需要先清除会话（`clear crypto session` 或 `clear crypto ikev2 sa`），再重新触发流量。

**为什么：** 生产环境清除会中断业务，要选维护窗口；不同平台命令形式有差异，以设备实际输出为准。

#### 问：为什么 Smart Default 不建议在不同产品之间使用？

因为默认 proposal / policy 的内容是各产品自己的实现，算法集合、DH 组与首选顺序不保证一致；不写死时可能协商出没预期的算法，甚至没有交集。

**为什么：** 工程建议两端显式定义一致的 proposal；只有在本端自闭环且明确知道默认行为时才用 Smart Default。

#### 问：把本讲的 DMVPN 从 IKEv1 换成 IKEv2，要改哪些地方？

隧道与 NHRP 配置完全不变，只改 crypto 部分：用 `crypto ikev2 proposal / policy / keyring / profile` 取代 `crypto isakmp policy` 与全局密钥，并在 `crypto ipsec profile` 里用 `set ikev2-profile` 取代 `set isakmp-profile`；转换集仍写 `mode transport`。

**为什么：** 多 Spoke 场景下 keyring 要逐个写 peer，或改用证书避免密钥管理复杂度；双传输场景还要确认 profile 与 keyring 对 VRF 的支持方式，以设备实际帮助为准。

## A 命令速查

> **本附录目标**
>
> 把全篇出现的配置与验证命令按"配在哪台设备、解决什么问题、正常输出是什么"三列整理成可查阅的速查表，实验时可以直接对照。

> **使用说明**
>
> 表中"位置"列的 Hub / Spoke 是 DMVPN 角色；"期望输出"列写的是**正常形态**，不同 IOS / IOS-XE 版本的字段与顺序会有差异，**以设备实际输出为准**。

### A.1 隧道接口基础命令

**表 A-1　mGRE 隧道接口命令**

| 命令 | 位置 | 作用 | 备注 |
| --- | --- | --- | --- |
| `tunnel source <接口或地址>` | 所有隧道 | 指定隧道外层源 | Spoke 常写接口名；Hub 常写物理口地址 |
| `tunnel mode gre multipoint` | 所有隧道 | 启用 mGRE，一个接口连多个对端 | 不写则默认点对点，需要 `tunnel destination` |
| `tunnel key <数值>` | 双云场景 | 写入 GRE 头 Key 字段，接收端据此分拣隧道 | 两端必须一致；不提供安全性 |
| `tunnel vrf <VRF>` | Spoke（双传输） | 指定外层路由在哪个 VRF 里查 | 必须与 `tunnel source` 指向同一 VRF |
| `tunnel protection ipsec profile <名字>` | 所有隧道 | 给隧道加 IPSec 保护 | 自动生成协议号 47 的感兴趣流 |
| `ip mtu 1400` | 所有隧道 | 给 GRE 加 IPSec 开销留余量 | 避免大包分片 |
| `ip tcp adjust-mss 1360` | 所有隧道 | 调整 TCP MSS，避免分片 | 与 `ip mtu` 配套 |
| `no ip redirects` | 所有隧道 | 关闭 ICMP Redirect | mGRE 上建议关闭 |

### A.2 NHRP 命令

**表 A-2　NHRP 配置命令**

| 命令 | 位置 | 作用 | 备注 |
| --- | --- | --- | --- |
| `ip nhrp network-id <id>` | 所有隧道 | 启用 NHRP 并标识所属云 | 同一个云内所有设备必须一致 |
| `ip nhrp nhs <隧道地址> [nbma <公网地址>] [multicast]` | Spoke；实验一的双 Hub | 指定 NHS，`nbma` 顺带生成静态映射，`multicast` 顺带生成组播映射 | 一行打包三件事 |
| `ip nhrp map <隧道地址> <公网地址>` | Spoke | 手工写静态映射 | 本讲用 `nhs … nbma` 代替 |
| `ip nhrp map multicast dynamic` | Hub | 把组播动态复制给所有注册的 Spoke | 路由协议 Hello 靠它；Hub 必写 |
| `ip nhrp map multicast <公网地址>` | Spoke | 把组播固定送到某个 NBMA 地址 | 本讲由 `nhs … multicast` 代替 |
| `ip nhrp redirect` | Hub | Phase 2 / 3：告诉 Spoke 有更优路径 | Hub 必写 |
| `ip nhrp shortcut` | Spoke | Phase 3：收到 redirect 后解析并改写 CEF | Spoke 必写 |
| `ip nhrp holdtime <秒>` | 可选 | 映射条目存活时间 | 默认 7200 秒 |
| `ip nhrp authentication <字符串>` | 可选 | NHRP 注册认证 | 同一个云内必须一致 |

### A.3 front-door VRF 与 crypto 命令

**表 A-3　VRF 与 crypto 配置命令**

| 命令 | 位置 | 作用 | 备注 |
| --- | --- | --- | --- |
| `ip vrf <名字>` | Spoke（双传输） | 创建 VRF | IOS-XE 用 `vrf definition` |
| `ip vrf forwarding <VRF>` | 物理接口 | 把接口放进 VRF | **必须写在 `ip address` 之前** |
| `ip route vrf <VRF> 0.0.0.0 0.0.0.0 <网关>` | Spoke（双传输） | 在 VRF 里加默认路由 | 每个 VRF 一条 |
| `crypto isakmp policy <序号>` | 所有设备 | IKEv1 一阶段策略 | 本讲：pre-share / aes / sha / group 2 |
| `crypto isakmp key <密钥> address 0.0.0.0` | Hub；实验一的 Spoke | 全局预共享密钥 | 只对全局路由表中的对端生效 |
| `crypto keyring <名字> vrf <VRF>` | Spoke（双传输） | 定义绑定 VRF 的密钥环 | 对端在 VRF 内时必须用它 |
| `pre-shared-key address 0.0.0.0 0.0.0.0 key <密钥>` | keyring 内 | 为任意对端指定密钥 | 生产环境建议逐个写对端地址 |
| `crypto isakmp keepalive 10 3` | 所有设备 | 启用 IKEv1 DPD | 加快对端失效发现 |
| `crypto ipsec transform-set <名字> esp-aes esp-sha-hmac` | 所有设备 | 定义转换集 | 本讲统一用这一套 |
| `mode transport` | 转换集内 | 传输模式 | DMVPN 用传输模式；Crypto Map 常用隧道模式 |
| `crypto ipsec profile <名字>` | 所有设备 | 定义 IPSec Profile | 里面 `set transform-set`，可选 `set isakmp-profile` / `set ikev2-profile` / `set pfs` |
| `crypto isakmp profile <名字>` | 可选 | 打包 VRF、keyring、身份匹配 | 生产级做法 |

### A.4 IKEv2 命令

**表 A-4　IKEv2 四件套与两种模式**

| 命令 | 作用 | 备注 |
| --- | --- | --- |
| `crypto ikev2 proposal <名字>` | 定义算法集合 | `encryption` / `integrity` / `group` 都可写多个 |
| `crypto ikev2 policy <名字>` | 按本端地址 / VRF 匹配流量并关联 proposal | 可省略，用默认 policy |
| `crypto ikev2 keyring <名字>` | 定义对端与密钥 | 用 PSK 时必选；可含多个 `peer` |
| `pre-shared-key local <密钥>` | 本端出示给对端的密钥 | 必须等于对端的 `remote` |
| `pre-shared-key remote <密钥>` | 本端期望对端出示的密钥 | 必须等于对端的 `local` |
| `crypto ikev2 profile <名字>` | 打包身份匹配与认证方式 | 必选；`match identity remote` + `authentication` + `keyring local` |
| `crypto map <名字> <序号> ipsec-isakmp` | Crypto Map 模式 | `match address` + `set peer` + `set transform-set` + `set ikev2-profile` |
| `interface <物理口>` → `crypto map <名字>` | 在出接口应用 Crypto Map | Crypto Map 模式专用 |
| `crypto ipsec profile` → `set ikev2-profile <名字>` | 在 IPSec Profile 里引用 IKEv2 Profile | DMVPN 用它取代 `set isakmp-profile` |

### A.5 overlay 路由与收敛相关命令

**表 A-5　overlay 路由与收敛参数**

| 命令 | 位置 | 作用 |
| --- | --- | --- |
| `router eigrp <AS>` + `network <overlay 网段>` | 所有设备 | 在 overlay 上跑 EIGRP；双云建议两个独立 AS |
| `no ip split-horizon eigrp <AS>` | Hub 隧道口 | 关闭水平分割，让 Spoke 之间互相学到路由 |
| `eigrp stub connected summary` | Spoke | 限制查询范围，加快收敛 |
| `redistribute ospf <进程> metric …` | Hub | 把总部网段带进 overlay，必须显式给 metric |
| `ip hello-interval eigrp <AS> <秒>` / `ip hold-time eigrp <AS> <秒>` | 隧道口 | 调整 EIGRP 计时器，影响切换速度 |
| `ip ospf hello-interval` / `ip ospf dead-interval` | 隧道口 | 调整 OSPF 计时器 |
| `ip ospf network broadcast` | 隧道口 | 把隧道口改成广播类型，简化 DR 选举 |

### A.6 验证命令与期望输出

**表 A-6　验证命令速查**

| 命令 | 看什么 | 正常输出 |
| --- | --- | --- |
| `show dmvpn` | 隧道类型、对端数量与状态 | `Type:Hub` 或 `Spoke`；对端 `State` 为 `UP`；双传输有两个 `Interface:` 段 |
| `show dmvpn detail` | 每个对端的注册时间与 `# Ent` | 条目齐全 |
| `show ip nhrp` | 隧道地址与公网地址的映射库 | Hub 上 Spoke 为 `dynamic` + `registered`；Spoke 上 NHS 为 `static` |
| `show ip nhrp nhs` | NHS 状态 | 每个隧道一行，以 `RE` 开头 |
| `show ip nhrp nhs detail` | 注册计数 | `req-failed` 不持续增长 |
| `show crypto isakmp sa` | IKEv1 一阶段 | `QM_IDLE` + `ACTIVE`；双 Hub 应有两行 |
| `show crypto ikev2 sa` | IKEv2 SA | `Status` 为 `READY`，算法落在两端交集内 |
| `show crypto ipsec sa` | IPSec SA 与计数 | `prot/47`；`encaps` 与 `decaps` 同步增长；`local ident` 与 `remote ident` 正确 |
| `show crypto session` | 会话总览 | `UP-ACTIVE` |
| `show crypto keyring` | keyring 与 VRF 的绑定 | KR1 关联 ISP1、KR2 关联 ISP2 |
| `show ip vrf` / `show vrf` | VRF 与接口归属 | ISP1 含 Gi0/0、ISP2 含 Gi0/1 |
| `show ip route vrf <VRF>` | VRF 路由表 | 有默认路由与直连网段 |
| `show ip route <网段>` | 当前最优路径 | 出接口是主用隧道 |
| `show ip eigrp topology <网段> <掩码>` | 所有候选路径 | **确认备份路径存在要看它**；两个进程都有条目 |
| `show ip cef <网段>` | 转发表项 | 下一跳与出接口正确 |
| `ping vrf <VRF> <对端 NBMA> source <本端 NBMA>` | underlay 可达性 | 5 个包全通；**必须带 `vrf`** |
| `traceroute vrf <VRF> <对端 NBMA>` | 路径 | 第一跳是运营商网关 |
| `ping <对端内网> source <本端内网>` | 数据面 | 通；Spoke-to-Spoke 第一跳不是 Hub |

### A.7 清除与 debug 命令

**表 A-7　清除与 debug 命令**

| 命令 | 作用 | 注意 |
| --- | --- | --- |
| `clear crypto session` | 清除 IKE 与 IPSec 会话 | 改配置后最常用；会中断业务 |
| `clear crypto isakmp sa` | 清除 IKEv1 SA | 会连带影响二阶段 |
| `clear crypto ikev2 sa` | 清除 IKEv2 SA | 同上 |
| `clear crypto sa` | 清除 Child SA | 只清数据面 |
| `debug crypto isakmp` | IKEv1 协商过程 | 看 `retransmitting`、`peer not responding` |
| `debug crypto ikev2` | IKEv2 协商过程 | 看 INVALID\_KE\_PAYLOAD 与重发 |
| `debug crypto ipsec` | 二阶段与 SA | 看 `phase 2 SA policy not acceptable` |
| `debug ip nhrp` | 注册与解析 | 看 `Send Registration Request` 与失败原因 |
| `debug tunnel` | GRE 封装与 key 匹配 | 排查 `tunnel key` 不一致 |
| `debug ip packet <ACL> detail` | 报文级转发 | 必须用 ACL 限制范围；生产慎用 |
| `debug ip icmp` | ICMP 与路径 MTU | 看 `fragmentation needed` |
| `undebug all` | 关闭全部 debug | 排查完立刻执行 |

### A.8 两套实验的完整配置模板

**实验一（单云双 Hub）关键配置**

```
! ===== Hub-1（R1）=====
crypto isakmp policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2
crypto isakmp key cisco address 0.0.0.0
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS
interface Tunnel0
 tunnel source 202.100.1.1
 tunnel mode gre multipoint
 tunnel protection ipsec profile IPSEC-P
 ip address 10.1.123.1 255.255.255.0
 ip nhrp network-id 123
 ip nhrp map multicast dynamic
 ip nhrp nhs 10.1.123.4 nbma 202.100.1.4 multicast
 ip nhrp redirect

! ===== Spoke（R2）=====
interface Tunnel0
 tunnel source GigabitEthernet0/0
 tunnel mode gre multipoint
 tunnel protection ipsec profile IPSEC-P
 ip address 10.1.123.2 255.255.255.0
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast
 ip nhrp nhs 10.1.123.4 nbma 202.100.1.4 multicast
 ip nhrp shortcut
```

**实验二（双云双 Hub + 双传输）关键配置**

```
! ===== Spoke（R2）VRF 与 crypto =====
ip vrf ISP1
ip vrf ISP2
interface GigabitEthernet0/0
 ip vrf forwarding ISP1
 ip address 61.128.1.2 255.255.255.0
interface GigabitEthernet0/1
 ip vrf forwarding ISP2
 ip address 61.128.2.2 255.255.255.0
ip route vrf ISP1 0.0.0.0 0.0.0.0 61.128.1.254
ip route vrf ISP2 0.0.0.0 0.0.0.0 61.128.2.254
crypto keyring KR1 vrf ISP1
 pre-shared-key address 0.0.0.0 0.0.0.0 key cisco
crypto keyring KR2 vrf ISP2
 pre-shared-key address 0.0.0.0 0.0.0.0 key cisco

! ===== Spoke（R2）两个隧道 =====
interface Tunnel0
 tunnel source GigabitEthernet0/0
 tunnel mode gre multipoint
 tunnel key 123
 tunnel vrf ISP1
 tunnel protection ipsec profile IPSEC-P1
 ip address 10.1.123.2 255.255.255.0
 ip nhrp network-id 123
 ip nhrp nhs 10.1.123.1 nbma 202.100.1.1 multicast
 ip nhrp shortcut
interface Tunnel1
 tunnel source GigabitEthernet0/1
 tunnel mode gre multipoint
 tunnel key 234
 tunnel vrf ISP2
 tunnel protection ipsec profile IPSEC-P2
 ip address 10.1.234.2 255.255.255.0
 ip nhrp network-id 234
 ip nhrp nhs 10.1.234.4 nbma 202.100.2.4 multicast
 ip nhrp shortcut
```

本附录小结

1.  隧道命令的三大关键行：`tunnel source`（外层源）、`tunnel vrf`（外层路由查哪张表）、`tunnel key`（接收端分拣隧道）。
2.  NHRP 命令里 Hub 必写 `map multicast dynamic` 与 `redirect`，Spoke 必写 `nhs … nbma … multicast` 与 `shortcut`。
3.  双传输的 Spoke 必备 `ip vrf` + `ip vrf forwarding` + `ip route vrf` + `crypto keyring … vrf`，且 `ip vrf forwarding` 必须写在 `ip address` 之前。
4.  验证顺序永远是 underlay → IKE → IPSec → NHRP → 路由 → 业务；双传输要把这一遍走两遍，underlay 的 ping 必须带 `vrf`。
5.  确认备份路径存在要看 `show ip eigrp topology`，而不是路由表。
6.  改配置后用 `clear crypto session` 让 SA 重建；debug 用完立刻 `undebug all`。

### 本附录自测

*先自己作答，再展开看解析。*

#### 问：隧道接口上哪三条命令决定了"从哪条链路出去、查哪张表、接收端怎么分拣"？

`tunnel source`（外层源与出接口来源）、`tunnel vrf`（外层路由在哪个 VRF 里查）、`tunnel key`（GRE 头 Key 字段，接收端据此分拣隧道）。

**为什么：** `tunnel source` 与 `tunnel vrf` 必须指向同一个 VRF，否则会出现"源在 ISP1、路由走 ISP2"的错配。

#### 问：Hub 与 Spoke 各自必写的 NHRP 命令是什么？

Hub 必写 `ip nhrp map multicast dynamic` 与 `ip nhrp redirect`；Spoke 必写 `ip nhrp nhs … nbma … multicast` 与 `ip nhrp shortcut`。

**为什么：** 实验一的 Hub 还要额外写指向另一台 Hub 的 `ip nhrp nhs`；实验二的两台 Hub 分属不同云，不需要互指。

#### 问：哪条命令能证明备份路径真的存在？为什么不是 `show ip route`？

`show ip eigrp topology <网段> <掩码>`（拓扑表）。路由表只保留最优路径，备份路径即使存在也不会出现在路由表里。

**为什么：** 双云双进程设计下，两个 EIGRP 进程各自的条目都会出现在拓扑表里，metric 不同。

#### 问：双传输环境验证 underlay 时最容易犯的错误是什么？

ping / traceroute 漏掉 `vrf` 关键字，导致命令走全局路由表，结果完全不代表 VRF 里的可达性。

**为什么：** 正确写法是 `ping vrf ISP1 202.100.1.1 source 61.128.1.2`，两条链路分别验证。

#### 问：改了 proposal 或 keyring 之后为什么行为不变？该用什么命令？

旧 SA 不会按新配置自动重建。用 `clear crypto session`（或 `clear crypto ikev2 sa`）清除后再触发流量。

**为什么：** 生产环境清除会中断业务，要选维护窗口。

## B 排错决策树与故障对照

> **本附录目标**
>
> 把全篇的排错思路压缩成可以直接照着走的决策树与对照表：隧道起不来、隧道 up 但业务不通、NHRP 注册失败、双 Hub 切换异常、双传输备份不生效，各走哪条分支、敲哪条命令、看到什么算正常。

### B.1 排错总原则

**表 B-1　六层验证顺序与常见误判**

| 层 | 验证什么 | 关键命令 | 常见误判 |
| --- | --- | --- | --- |
| ① underlay | NBMA 地址互相可达 | `ping vrf <VRF> <对端 NBMA> source <本端 NBMA>` | 漏写 `vrf`，ping 走全局表，结果是假的 |
| ② IKE | ISAKMP / IKEv2 SA 建立 | `show crypto isakmp sa`、`show crypto ikev2 sa` | 看到 `QM_IDLE` 就以为全通了，忽略二阶段 |
| ③ IPSec | SA 建立且计数增长 | `show crypto ipsec sa` | 只看 SA 存在，不看 encaps / decaps 是否同步 |
| ④ NHRP | 注册与解析 | `show dmvpn`、`show ip nhrp`、`show ip nhrp nhs` | 以为 `RE` 就代表数据面通 |
| ⑤ overlay 路由 | 邻居与路由 | `show ip eigrp neighbors`、`show ip route`、`show ip eigrp topology` | 只看路由表，误以为备份路径不存在 |
| ⑥ 数据面 | 业务真的通 | `ping` / `traceroute` 带源 | 不带源地址，测的不是真实业务路径 |

> **三条铁律**
>
> ① **自下而上**：上层不通先确认下层通；② **双传输走两遍**：两个 VRF、两个隧道、两个路由进程分别验；③ **备份要单独验**：主用正常不代表备用可用，必须做故障演练。

### B.2 决策树一：隧道接口起不来

**图 B-1　隧道 line protocol down 的排查路径**

```mermaid
flowchart TD
  A["show interface Tunnel0<br/>line protocol 是否 up"] -->|down| B["tunnel source 接口是否 up"]
  B -->|接口 down| B1["先修物理层<br/>no shutdown 与接线"]
  B -->|接口 up| C["是否配了 tunnel vrf"]
  C -->|没配且用了 VRF| C1["补 tunnel vrf<br/>外层路由在全局表查不到"]
  C -->|配了| D["show ip route vrf 该 VRF<br/>是否有默认路由"]
  D -->|没有| D1["补 ip route vrf<br/>0.0.0.0 0.0.0.0 网关"]
  D -->|有| E["ping vrf 到对端 NBMA<br/>是否可达"]
  E -->|不通| E1["查运营商侧路由<br/>与本端 VRF 归属"]
  E -->|通| F["核对 tunnel key<br/>network-id 与 overlay 地址"]
  F -->|不一致| F1["两端逐字对齐"]
  F -->|一致| G["看 show crypto isakmp sa<br/>是否进入 IKE 协商"]
  G -->|没有 SA| G1["查 crypto 策略与 keyring<br/>vrf 绑定"]
  G -->|有 SA| H["问题在 IPSec 或 NHRP<br/>转决策树二与三"]
```

最常见的三个原因排在最前面：**漏配 `tunnel vrf`、VRF 里缺默认路由、两端 `tunnel key` 不一致**。

### B.3 决策树二：隧道与 SA 都正常但业务不通

**图 B-2　隧道 up 但业务不通的排查路径**

```mermaid
flowchart TD
  A["隧道 up 且 SA up<br/>但 ping 不通"] --> B["show crypto ipsec sa<br/>encaps 与 decaps 是否增长"]
  B -->|都不涨| C["流量没进入隧道<br/>查路由与感兴趣流"]
  B -->|只涨 encaps| D["对端没收到或回不来<br/>查对端计数与路径"]
  B -->|同步增长| E["NHRP 与路由层排查"]
  C --> C1["show ip route 目的网段<br/>出接口是否为隧道"]
  C1 --> C2["MTU 问题<br/>小包通大包不通"]
  E --> F["show ip nhrp nhs<br/>是否 RE"]
  F -->|非 RE| F1["转决策树三"]
  F -->|RE| G["show ip eigrp neighbors<br/>overlay 邻居是否建立"]
  G -->|没有邻居| G1["查 map multicast dynamic<br/>与网络号是否一致"]
  G -->|有邻居| H["show ip route 对端网段<br/>是否学到路由"]
  H -->|没学到| H1["查 split-horizon 与 network 宣告"]
  H -->|学到| I["带源 ping 并 traceroute<br/>确认来回路径"]
```

"只涨 encaps 不涨 decaps"通常说明报文发出去了但对端没收到或回不来；"都不涨"说明流量根本没进隧道，先看路由与感兴趣流。

### B.4 决策树三：NHRP 注册失败

**图 B-3　NHS 状态异常与注册失败的排查路径**

```mermaid
flowchart TD
  A["show ip nhrp nhs<br/>状态不是 RE"] --> B["show ip nhrp nhs detail<br/>req-failed 是否增长"]
  B -->|增长| C["对端 Hub 不可达<br/>先 ping vrf 对端 NBMA"]
  C -->|不通| C1["修 underlay"]
  C -->|通| D["核对 nhs 的隧道地址与 nbma"]
  D -->|写错| D1["改成 Hub 的隧道地址与物理地址"]
  D -->|正确| E["核对 network-id 与 tunnel key"]
  E -->|不一致| E1["两端对齐"]
  E -->|一致| F["debug ip nhrp<br/>看 Registration 是否被拒绝"]
  F -->|认证失败| F1["检查 ip nhrp authentication<br/>同一云内必须一致"]
  F -->|无响应| F2["检查 Hub 侧 map multicast dynamic<br/>与隧道接口是否 up"]
```

Spoke 上 `show ip nhrp nhs` 出现 `E` 或 `W` 时，**Hub 不可达、NHS 地址写错、`network-id` 不一致**是最常见的三个原因。

### B.5 决策树四：双 Hub 切换异常

**图 B-4　单云双 Hub 切换异常的排查路径**

```mermaid
flowchart TD
  A["Hub-1 下线后业务中断"] --> B["Spoke 上 show ip nhrp nhs<br/>Hub-2 是否为 RE"]
  B -->|否| B1["Hub-2 不可达或 NHS 写错<br/>转决策树三"]
  B -->|是| C["show crypto isakmp sa<br/>是否只剩 Hub-2 一行"]
  C -->|仍有 Hub-1| C1["等待 DPD 或手工 clear session"]
  C -->|正常| D["show ip route 总部网段<br/>下一跳是否切换"]
  D -->|没切换| E["show ip eigrp topology<br/>备份路径是否存在"]
  E -->|不存在| E1["查 overlay 路由宣告<br/>与 split-horizon"]
  E -->|存在| E2["等待路由收敛或调计时器"]
  D -->|已切换| F["仍不通则查 MTU 与 ACL"]
```

切换依赖三件事：NHRP 已有备用 NHS、路由协议已建立备用邻居、DPD 能及时判死旧 SA。缺任何一个都会出现"应该切但没切"。

### B.6 决策树五：双传输备份不生效

**图 B-5　双传输切换后仍中断的排查路径**

```mermaid
flowchart TD
  A["断掉云 1 后业务中断"] --> B["云 2 的隧道与 NHS 是否正常"]
  B -->|否| B1["转决策树一与三"]
  B -->|是| C["show ip eigrp topology<br/>云 2 是否有总部网段"]
  C -->|没有| D["总部两台 Hub 之间是否互通"]
  D -->|不通| D1["补总部互联与路由<br/>这是最常见原因"]
  D -->|通| D2["查重分发 metric 与方向"]
  C -->|有| E["show ip route 该网段<br/>出接口是否切到 Tunnel1"]
  E -->|没切| E1["查路由优先级与 metric<br/>是否被撤销的旧路由占用"]
  E -->|已切| F["带源 ping 与 traceroute<br/>确认来回路径对称"]
```

如果拓扑表里只有云 1 的条目，说明**备份路径根本不存在**——最常见原因是总部两台 Hub 之间没有路由互通（课堂完全没写这一块）。

### B.7 故障现象对照总表

**表 B-2　现象 → 层 → 原因 → 命令 → 处理**

| 现象 | 层 | 最可能原因 | 验证命令 | 处理 |
| --- | --- | --- | --- | --- |
| 隧道 line protocol down | underlay | 漏配 `tunnel vrf`；VRF 缺默认路由；源接口 down | `show interface Tunnel0`、`show ip route vrf` | 补 `tunnel vrf` 与 VRF 路由 |
| ping 不带 vrf 通、带 vrf 不通 | underlay | VRF 路由表为空或网关写错 | `show ip route vrf ISP1` | 补 `ip route vrf` |
| ISAKMP SA 起不来 | IKE | 策略不匹配；keyring 绑错 VRF；密钥不一致 | `show crypto isakmp sa`、`debug crypto isakmp` | 对齐策略与 keyring |
| 二阶段失败 | IPSec | 转换集不匹配；`mode` 不一致；ACL 不镜像 | `show crypto ipsec sa`、`debug crypto ipsec` | 对齐转换集与 ACL |
| `local ident` 源地址不对 | 隧道 | `tunnel source` 与 `tunnel vrf` 错配 | `show crypto ipsec sa` | 两者指向同一 VRF |
| 隧道与 SA 都正常但业务不通 | 隧道 | `tunnel key` 两端不一致 | 两端逐字核对；`debug tunnel` | 统一 key |
| NHS 状态非 RE | NHRP | Hub 不可达；NHS 地址写错；`network-id` 不一致 | `show ip nhrp nhs detail` | 逐项对齐 |
| Hub 上看不到某个 Spoke | NHRP | Spoke 的 NHS 指向错误地址；Hub 缺 `map multicast dynamic` | Hub 上 `show dmvpn` | 修正 NHS 与组播映射 |
| Spoke 之间互相学不到路由 | overlay 路由 | Hub 未关闭水平分割 | `show ip eigrp neighbors` | Hub 隧道口 `no ip split-horizon` |
| 小包通、大包不通 | 数据面 | MTU / MSS 未调整 | `ping … size 1400 df-bit` | 配 `ip mtu` 与 `ip tcp adjust-mss` |
| 主用云断掉后全网失联 | overlay 路由 | 总部两台 Hub 之间无路由互通 | Spoke 上 `show ip eigrp topology` | 补总部互联与重分发 |
| 切换后 metric 异常、绕远 | overlay 路由 | 重分发 metric 不当或双向重分发 | `show ip route`、`show ip eigrp topology` | 只单向重分发并显式给 metric |
| 改了配置但行为不变 | 任何层 | 旧 SA 未清除 | `show crypto session` | `clear crypto session` 后重触发 |

### B.8 分层检查清单

**表 B-3　实验验收清单**

| 检查项 | 云 1 | 云 2 | 通过标准 |
| --- | --- | --- | --- |
| underlay ping（带 vrf） | □ | □ | 5 个包全通 |
| `show crypto isakmp sa` | □ | □ | 每个云一行，`QM_IDLE` + `ACTIVE` |
| `show crypto ipsec sa` | □ | □ | `prot/47`，四元组正确，计数同步增长 |
| `show dmvpn` | □ | □ | 每个隧道段对端 `UP` |
| `show ip nhrp nhs` | □ | □ | 每个隧道一行 `RE` |
| overlay 邻居 | □ | □ | 两个进程各有邻居 |
| 总部网段路由 | □ | □ | 拓扑表里两个云都有条目 |
| Spoke-to-Spoke | □ | □ | 触发后出现动态条目，第一跳不是 Hub |
| 断链路演练 | □ | □ | 切换成功，记录丢包数与耗时 |
| 断 Hub 演练 | □ | □ | 全网切到备用云 |
| 断总部互联演练 | □ | □ | 备份路径消失（验证备份是否真实存在） |

> **清单使用建议**
>
> 把三张演练（断链路、断 Hub、断总部互联）都做一遍并记录数字。**只做配置不演练，等于没有验证过 HA。**

本附录小结

1.  排错永远自下而上：underlay → IKE → IPSec → NHRP → overlay 路由 → 业务。
2.  双传输要把同一套验证走两遍，underlay 的 ping / traceroute 必须带 `vrf`。
3.  隧道起不来优先查 `tunnel vrf`、VRF 默认路由与 `tunnel key`。
4.  隧道 up 但业务不通，先看 `show crypto ipsec sa` 的 encaps / decaps 计数判断问题在哪一侧。
5.  NHS 状态非 RE 时，先查 Hub 可达性、NHS 地址与 `network-id`。
6.  双传输切换失败最常见的原因是总部两台 Hub 之间没有路由互通。
7.  验收必须包含三次故障演练，尤其是"断总部互联"这一项。

### 本附录自测

*先自己作答，再展开看解析。*

#### 问：隧道 line protocol 起不来，最该先查哪三件事？

① 是否漏配 `tunnel vrf`；② VRF 里是否有默认路由；③ `tunnel source` 指向的物理接口是否 up。再往下才是 `tunnel key`、`network-id` 与 IKE。

**为什么：** 漏配 `tunnel vrf` 时外层路由在全局表里查不到，是双传输最高频的故障。

#### 问：`show crypto ipsec sa` 里 encaps 与 decaps 的三种表现各说明什么？

都不涨：流量根本没进隧道（路由或感兴趣流问题）；只涨 encaps：对端没收到或回不来；同步增长：数据面正常，问题在 NHRP 或路由层。

**为什么：** 这是区分"数据面问题"与"控制面问题"最快的判据。

#### 问：Spoke 上 `show ip nhrp nhs` 出现 `E` 或 `W` 时，最常见的三个原因是什么？

Hub 不可达、NHS 的隧道地址或 nbma 写错、`network-id` 不一致。再用 `show ip nhrp nhs detail` 看 `req-failed` 是否持续增长。

**为什么：** 如果 `debug ip nhrp` 显示注册被拒绝，还要检查 `ip nhrp authentication` 是否全网一致。

#### 问：双传输下断掉云 1 后业务立刻中断，拓扑表该怎么查？

在 Spoke 上执行 `show ip eigrp topology <总部网段> <掩码>`，看云 2 进程里是否有该网段的条目。没有就说明备份路径不存在。

**为什么：** 最常见原因是总部两台 Hub 之间没有路由互通或重分发没配——课堂笔记没有写这一块，必须自己补。

#### 问：为什么验收必须做"断总部互联"演练？

因为它验证的是"双传输有没有真正的备份"。断开总部互联后主用路径仍通，业务看不出异常，但备份条目会从拓扑表里消失；此时再断主用链路，业务立刻中断。

**为什么：** 很多"双传输"实验只是两条链路都在跑，并没有备份关系，演练三能立刻暴露这个缺陷。

## C 术语、默认参数与勘误汇总

> **本附录目标**
>
> 提供三张查阅表：中英术语对照、默认值与协议号、本讲两套实验的地址规划；并把课堂笔记中的错误与留白一次性汇总，方便复习时快速回看。

### C.1 术语中英对照

**表 C-1　DMVPN 与 IPSec 术语对照**

| 英文 | 中文 | 一句话解释 |
| --- | --- | --- |
| DMVPN | 动态多点 VPN | mGRE + NHRP + IPSec + 动态路由组成的 Hub-Spoke / Spoke-Spoke 方案 |
| mGRE | 多点 GRE | 一个隧道接口连多个对端，目的地址由 NHRP 动态解析 |
| GRE | 通用路由封装 | 协议号 47，RFC 2784；RFC 2890 增加 Key 与 Sequence 字段 |
| NHRP | 下一跳解析协议 | RFC 2332，把隧道地址解析成 NBMA 地址 |
| NHS | 下一跳服务器 | Hub 角色，维护映射库并回应解析 |
| NHC | 下一跳客户端 | Spoke 角色，向 NHS 注册并发起解析 |
| NBMA | 非广播多路访问 | 本讲里就是公网物理地址 |
| Overlay / Underlay | 逻辑网络 / 底层网络 | 隧道内层与外层 |
| CIE | 客户端信息条目 | NHRP 报文里携带映射信息的字段 |
| Phase 1 / 2 / 3 | DMVPN 三个阶段 | 差别在 Spoke-to-Spoke 的建立方式与路由要求 |
| FVRF / IVRF | front-door VRF / inside VRF | 传输侧 VRF / 业务侧 VRF；本讲只做 FVRF |
| Split Tunnel | 隧道分割 | 决定哪些流量走 VPN 隧道 |
| Mode Configure | 模式配置 | 服务端在 IKE 通道里向客户端下发网络参数 |
| XAuth | 扩展认证 | IKEv1 的 1.5 阶段用户认证 |
| EAP | 可扩展认证协议 | 认证框架（容器），RFC 3748 |
| IKE / ISAKMP | 互联网密钥交换 / 密钥管理框架 | IKEv1 为 RFC 2409，IKEv2 为 RFC 7296 |
| Child SA | 子 SA | IKEv2 里相当于 IPSec SA |
| DPD | 死对端检测 | RFC 3706，检测对端是否还活着 |
| NAT-T | NAT 穿越 | RFC 3948，检测到 NAT 后改走 UDP 4500 |
| PFS | 完美前向保密 | 每个 IPSec SA 的密钥由新的 DH 交换产生 |
| Feasible Successor | 可行后继 | EIGRP 中可直接切换的备份路径 |

### C.2 端口、协议号与默认值

**表 C-2　端口与协议号**

| 用途 | 端口 / 协议号 | 说明 |
| --- | --- | --- |
| IKE 协商 | UDP 500 | IKEv1 两阶段、IKEv2 四包 |
| IKE 与数据 over NAT | UDP 4500 | 检测到 NAT 后启用 |
| ESP | 协议号 50 | 加密与完整性 |
| AH | 协议号 51 | 只做完整性 |
| GRE | 协议号 47 | `tunnel protection` 生成的感兴趣流 |
| HTTPS / TLS | TCP 443 | SSL VPN 常用端口 |

**表 C-3　常见默认值**

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `crypto isakmp policy` 的加密算法 | DES | 不写时用默认；本讲显式写 `aes` |
| `crypto isakmp policy` 的哈希算法 | SHA | 本讲显式写 `sha` |
| `crypto isakmp policy` 的认证方式 | RSA 签名 | 本讲显式写 `pre-share` |
| `crypto isakmp policy` 的 DH 组 | group 1 | 本讲显式写 `group 2` |
| `crypto isakmp policy` 的生存期 | 86400 秒 | IKE SA 生存期 |
| IPSec SA 生存期 | 3600 秒 / 约 4.5 GB | 可在 IPSec Profile 或全局下调整，**以设备实际输出为准** |
| `ip nhrp holdtime` | 7200 秒 | NHRP 映射存活时间 |
| IKEv1 DPD | 默认不启用 | 用 `crypto isakmp keepalive 10 3` 启用 |
| IKEv2 DPD | 多数 IOS 版本默认启用 | **以设备实际行为为准** |
| EIGRP Hello / Hold | 通常 5 / 15 秒 | 可在接口下调整 |
| OSPF Hello / Dead（广播类型） | 通常 10 / 40 秒 | 可在接口下调整 |
| GRE 头 Key 字段 | 32 位 | `tunnel key` 写入的值，两端必须一致 |
| 隧道 MTU / MSS 建议值 | `ip mtu 1400` / `ip tcp adjust-mss 1360` | 给 GRE 加 IPSec 开销留余量，属工程建议而非默认值 |
| IKEv2 默认 proposal | 各产品自带一套常用算法 | 不同产品内容不保证一致，**不建议跨产品依赖默认值** |

### C.3 两套实验的地址规划

**表 C-4　实验一（单云双 Hub + 单传输）**

| 设备 | 角色 | 物理地址 | Loopback | 隧道地址 |
| --- | --- | --- | --- | --- |
| R1 | Hub-1 | Ge0/0 `202.100.1.1` | `10.1.1.1/24` | Tu0 `10.1.123.1` |
| R4 | Hub-2 | Ge0/0 `202.100.1.4` | `10.1.4.4/24` | Tu0 `10.1.123.4` |
| R2 | Spoke-1 | Gi0/0 `61.128.1.2` | `10.1.2.2/24` | Tu0 `10.1.123.2` |
| R3 | Spoke-2 | Gi0/0 `172.9.1.3` | `10.1.3.3/24` | Tu0 `10.1.123.3` |
| ISP | 运营商 | 202.100.1.0/24、61.128.1.0/24、172.9.1.0/24，网关均为 `.10` | — | — |

**表 C-5　实验二（双云双 Hub + 双传输）**

| 设备 | 角色 | 物理地址 | Loopback | 隧道地址 |
| --- | --- | --- | --- | --- |
| R1 | Hub-1（电信） | Ge0/0 `202.100.1.1` | `10.1.1.1/24` | Tu0 `10.1.123.1`，key 123 |
| R4 | Hub-2（联通） | Ge0/0 `202.100.2.4` | `10.1.4.4/24` | Tu1 `10.1.234.4`，key 234 |
| R2 | Spoke-1 | Gi0/0 `61.128.1.2`（ISP1）、Gi0/1 `61.128.2.2`（ISP2） | `10.1.2.2/24` | Tu0 `10.1.123.2`、Tu1 `10.1.234.2` |
| R3 | Spoke-2 | Gi0/0 `172.9.1.3`（ISP1）、Gi0/1 `172.9.2.3`（ISP2） | `10.1.3.3/24` | Tu0 `10.1.123.3`、Tu1 `10.1.234.3` |
| ISP1 | 电信 | 202.100.1.254、61.128.1.254、172.9.1.254 | — | — |
| ISP2 | 联通 | 202.100.2.254、61.128.2.254、172.9.2.254 | — | — |

### C.4 课堂勘误汇总

**表 C-6　课堂笔记中的错误与修正**

| 页码 | 课堂写法 | 正确说法 | 所在章节 |
| --- | --- | --- | --- |
| p03 | R4 的 `tunnel source 202.100.1.1` | 应为 `202.100.1.4`（按拓扑） | 第 3 章 |
| p03 | ISP 的 Ge0/0 与 Ge0/3 都标 `.10` 且同属 VLAN 202 | 同一台路由器两个接口不能同网段同地址，拓扑图标注有误 | 第 2 章 |
| p07 | PAP 3 次握手、CHAP 4 次握手 | PAP **2** 次握手明文；CHAP **3** 次握手带 MD5 哈希 | 第 11 章 |
| p07 / p08 | 1.5 阶段"Extend Authentication，通过 EAP 实现" | 正确名称是 **XAuth**；IKEv1 的 1.5 阶段不依赖 EAP，EAP 是在 **IKEv2** 中正式引入的 | 第 11 章 |
| p07 / p08 | `EAP-MDS` | 笔误，应为 **EAP-MD5** | 第 11 章 |
| p07 | 主动模式三个包写成 QM1-QM3 | 应为 **AM1-AM3**（QM 是快速模式编号） | 第 12 章 |
| p11 | 注释称 `pre-shared-key local` 是"要求对端用哪个密钥认证" | 方向说反了：`local` 是本端出示给对端的密钥，`remote` 是期望对端出示的密钥 | 第 13 章 |
| p10 | keyring 示例里 peer R4 地址 `218.106.4.4` | 与本讲 R4 的 `202.100.2.4` 不同，说明该示例来自另一个实验 | 第 13 章 |
| p05 | 与 p04 的双传输拓扑重复 | 无新知识点，可视为讲师复制了两遍 | 第 6 章 |

### C.5 课堂留白与本笔记的回答位置

**表 C-7　讲师留下的问号与本笔记的解答位置**

| 留白 | 解答位置 |
| --- | --- |
| 单云双 Hub 与双云双 Hub 的本质差别、优缺点、适用场景 | 第 6 章、第 10 章（表 10-1） |
| "单传输 / 双传输"与"单云 / 双云"为什么只有三种组合 | 第 6.4 节 |
| "Spoke 冗余：新增 Spoke"怎么实现 | 第 10.4 节 |
| 两条隧道如何分配到两条物理链路 | 第 6.2 节、第 8.1 节 |
| Hub 上跑什么动态路由协议 | 第 2.6 节、第 6.8 节 |
| Spoke 上是否需要 `ip nhrp map` | 第 1.3 节（`nhs … nbma` 已包含静态映射） |
| `tunnel vrf` 的作用 | 第 8.2 节 |
| `tunnel key` 的作用 | 第 6.5 节、第 8.3 节 |
| front-door VRF 为什么要配 | 第 7.3 节 |
| keyring 为什么必须带 vrf | 第 7.4 节 |
| 两个云怎么互为备份（课堂完全没写） | 第 6.7 节、第 6.8 节 |
| 验证命令与期望输出 | 第 5 章、第 9 章、附录 A |
| 隧道分割为什么重要、怎么配 | 第 11.8 节 |
| IKEv2 四个包与 IKEv1 的对应 | 第 12.5 节 |
| Smart Default 为什么不同产品间不建议 | 第 13.8 节 |

### C.6 标准文档索引

**表 C-8　本笔记引用的标准文档**

| 文档 | 内容 |
| --- | --- |
| RFC 2332 | NHRP：下一跳解析协议 |
| RFC 2784 | GRE：通用路由封装基本头 |
| RFC 2890 | GRE 的 Key 与 Sequence Number 扩展 |
| RFC 2408 | ISAKMP：安全关联与密钥管理框架 |
| RFC 2409 | IKEv1 |
| RFC 7296 | IKEv2 |
| RFC 3706 | DPD：死对端检测 |
| RFC 3948 | NAT-T：UDP 封装 IPSec |
| RFC 4555 | MOBIKE：IKEv2 的移动性扩展 |
| RFC 3748 | EAP：可扩展认证协议 |
| RFC 5216 | EAP-TLS |
| RFC 9427 | TEAP |
| RFC 4851 | EAP-FAST |
| RFC 1334 | PPP 的 PAP（与 CHAP 早期定义） |
| RFC 1994 | CHAP |
| RFC 5246 / RFC 8446 | TLS 1.2 / TLS 1.3 |

> **关于不确定内容**
>
> 本笔记对拿不准的默认值与命令语法统一标注"以设备实际输出 / 实际帮助为准"，不凭印象杜撰。XAuth 与 Mode Configure 是厂商扩展（draft 文档），未成为正式 RFC。

本附录小结

1.  术语上要分清四组：NHRP 的 NHS / NHC、DMVPN 三个阶段、FVRF / IVRF、IKEv1 阶段与 IKEv2 的 IKE SA / Child SA。
2.  端口与协议号：IKE 用 UDP 500，NAT-T 用 UDP 4500，ESP 50、AH 51、GRE 47，HTTPS 443。
3.  默认值里最需要记的是：ISAKMP policy 默认 DES / SHA / RSA / group 1 / 86400 秒，NHRP holdtime 默认 7200 秒，IPSec SA 生存期默认 3600 秒。
4.  两套实验的地址规划差别集中在 R4（202.100.1.4 对 202.100.2.4）与 Spoke 的第二个物理口。
5.  课堂勘误共九处，最影响正确性的三条是：PAP / CHAP 握手次数、1.5 阶段是 XAuth 不是 EAP、主动模式编号是 AM。
6.  课堂留白共十五项，其中"两个云怎么互为备份"是影响可用性的最大留白。

### 本附录自测

*先自己作答，再展开看解析。*

#### 问：IKE、ESP、AH、GRE 的端口与协议号分别是多少？

IKE 用 UDP 500，NAT-T 用 UDP 4500；ESP 是协议号 50，AH 是协议号 51，GRE 是协议号 47。

**为什么：** `tunnel protection` 生成的感兴趣流就是协议号 47，这是判断 DMVPN 二阶段是否正确的重要标志。

#### 问：`crypto isakmp policy` 不写任何参数时的默认值是什么？

加密默认 DES、哈希默认 SHA、认证默认 RSA 签名、DH 默认 group 1、生存期默认 86400 秒。

**为什么：** 本讲两套实验都显式写了 pre-share / aes / sha / group 2，避免依赖默认值。

#### 问：课堂笔记里关于 PAP 与 CHAP 的握手次数错在哪？

课堂写 PAP 3 次、CHAP 4 次。正确是 **PAP 2 次握手（明文）**、**CHAP 3 次握手（带 MD5 哈希）**，分别对应 RFC 1334 与 RFC 1994。

**为什么：** CHAP 多一个 Challenge 阶段，且密码不上链路，所以比 PAP 安全。

#### 问：课堂说 IKEv1 的 1.5 阶段"通过 EAP 实现"，错在哪？

1.5 阶段的正确名称是 XAuth（Extended Authentication），它本身不依赖 EAP；EAP 作为 IKE 内建认证方式是在 IKEv2（RFC 7296）中正式引入的。

**为什么：** 1.5 阶段包含 XAuth（用户认证）与 Mode Configure（参数下发），IKEv2 把这两件事放进了 IKE\_AUTH。

#### 问：主动模式的三个包应该怎么编号？为什么容易与快速模式混？

应编号为 AM1、AM2、AM3。课堂误写成 QM1-QM3，而 QM 是二阶段快速模式的编号。

**为什么：** 记忆方法：MM / AM 属于阶段一，QM 属于阶段二。

#### 问：课堂留白里，哪一项最影响双传输的可用性？

"两个云怎么互为备份"——即总部两台 Hub 之间要有路由互通，并把总部网段重分发进两个云。否则一条链路断了业务照样中断。

**为什么：** 课堂笔记的拓扑图里完全没有画总部互联，这是本讲最大的设计留白。

## 来源

1.  WOLF-LAB 网络技术实验室，《DMVPN HA》课堂笔记（28 页，2025-12-16）。其中 p01–p11 有教学内容，p12–p28 为空白尾页。本笔记的骨架、拓扑与全部配置示例来源。
    用户上传文档 · IPSec-3.pdf
2.  RFC 2332 — NBMA Next Hop Resolution Protocol (NHRP)。NHRP 报文类型与 CIE 字段定义出处。
    [https://datatracker.ietf.org/doc/html/rfc2332](https://datatracker.ietf.org/doc/html/rfc2332)
3.  RFC 2784 — Generic Routing Encapsulation (GRE)。GRE 基本头格式出处。
    [https://datatracker.ietf.org/doc/html/rfc2784](https://datatracker.ietf.org/doc/html/rfc2784)
4.  RFC 2890 — Key and Sequence Number Extensions to GRE。tunnel key 的字段依据。
    [https://datatracker.ietf.org/doc/html/rfc2890](https://datatracker.ietf.org/doc/html/rfc2890)
5.  RFC 2408 — Internet Security Association and Key Management Protocol (ISAKMP)。
    [https://datatracker.ietf.org/doc/html/rfc2408](https://datatracker.ietf.org/doc/html/rfc2408)
6.  RFC 2409 — The Internet Key Exchange (IKE)，IKEv1 主模式、主动模式与快速模式出处。
    [https://datatracker.ietf.org/doc/html/rfc2409](https://datatracker.ietf.org/doc/html/rfc2409)
7.  RFC 7296 — Internet Key Exchange Protocol Version 2 (IKEv2)。四个包、CREATE\_CHILD\_SA 与 Configuration Payload 出处。
    [https://datatracker.ietf.org/doc/html/rfc7296](https://datatracker.ietf.org/doc/html/rfc7296)
8.  RFC 3706 — Dead Peer Detection (DPD)。
    [https://datatracker.ietf.org/doc/html/rfc3706](https://datatracker.ietf.org/doc/html/rfc3706)
9.  RFC 3948 — UDP Encapsulation of IPsec ESP and IKE (NAT-T)。
    [https://datatracker.ietf.org/doc/html/rfc3948](https://datatracker.ietf.org/doc/html/rfc3948)
10.  RFC 4555 — IKEv2 Mobility and Multihoming Protocol (MOBIKE)。
     [https://datatracker.ietf.org/doc/html/rfc4555](https://datatracker.ietf.org/doc/html/rfc4555)
11.  RFC 3748 — Extensible Authentication Protocol (EAP)。EAP 作为认证框架的报文格式出处。
     [https://datatracker.ietf.org/doc/html/rfc3748](https://datatracker.ietf.org/doc/html/rfc3748)
12.  RFC 5216 — EAP-TLS；RFC 9427 — TEAP；RFC 4851 — EAP-FAST。EAP Method 对比依据。
     [https://datatracker.ietf.org/doc/html/rfc5216](https://datatracker.ietf.org/doc/html/rfc5216)
13.  RFC 1334 — PPP Authentication Protocols（PAP）；RFC 1994 — CHAP。握手次数与报文格式出处。
     [https://datatracker.ietf.org/doc/html/rfc1994](https://datatracker.ietf.org/doc/html/rfc1994)
14.  RFC 5246 — TLS 1.2；RFC 8446 — TLS 1.3。TLS 与 SSL 的关系依据。
     [https://datatracker.ietf.org/doc/html/rfc8446](https://datatracker.ietf.org/doc/html/rfc8446)
15.  Cisco IOS / IOS-XE Security Configuration Guide — IPsec VPN 与 DMVPN 章节（命令语法、show dmvpn 图例与默认值）。
     [https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec\_conn\_vpn/configuration/xe-16/sec-conn-vpn-xe-16-book.html](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_vpn/configuration/xe-16/sec-conn-vpn-xe-16-book.html)

笔记中的配置示例、拓扑与命令原文均取自课堂笔记；标注为"补全"的段落由整理者依据上述 RFC 与 Cisco 官方文档补充，仅供学习参考。示例输出为典型形态的示意，不同 IOS / IOS-XE 版本的字段与顺序会有差异；生产环境请以实际设备版本、官方文档与现场测试结果为准。
