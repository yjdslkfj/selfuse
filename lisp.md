CCIE Routing and Switching 方向 · LISP 专题

# LISP 完整学习笔记

本笔记由 **25 页**课堂手写笔记逐页整理而来（其中 22 页有教学内容，第 23～25 页为空白页），并在其基础上系统补全：把课堂上只画了图、只写了结论的地方补成可以独立自学的完整知识链。目标是**不看网课，只读这份笔记就能掌握 CCIE 要求的 LISP 全部内容**。

-   **来源：** 课堂笔记 25 页
-   **课程：** LISP 位置与身份分离协议
-   **难度：** CCNP → CCIE
-   **章节：** 14 章 + 3 附录
-   **自测题：** 144 道（含解析）
-   **表格与图示：** 100 张表 · 76 段配置 · 11 张图

## 00 阅读指南与预备知识

> **本章目标**
>
> 弄清这份笔记的来源与边界，补齐读后续章节必须掌握的 IP／UDP 基础（LISP 靠 UDP 承载，端口号与 TTL 是必背项），把全书的术语一次性铺开，并把贯穿全书的实验拓扑与地址规划记牢。学完本章，你要能看着拓扑图说出"哪个地址是 EID、哪个是 RLOC、哪台设备是 ITR／ETR／MS／MR"。

### 0.1 这份笔记是怎么来的

原始材料是一份 25 页的课堂笔记（WOLF-LAB 网络技术实验室，网络工程师培训系列课程，讲师金乞然，2026 年 8 月 13 日 19:34 记录），标题为《LISP》。笔记形态是"课件幻灯片 + 手写批注 + 手绘拓扑"：

-   黑色文字是课件原有内容：定义、表格、Cisco Live 官方流程图、配置命令；
-   彩色手写是讲师的口头补充：类比（xTR = 地铁站）、易错点、勘误、留作思考的问号；
-   手绘拓扑给出了地址规划，是所有配置示例的唯一依据；
-   第 23、24、25 页只有页脚水印，没有教学内容，属于课堂留白，本笔记不涉及。

本笔记做三件事：**① 复原**——把散落在 22 页有效内容里的知识点按逻辑重排成体系；**② 补全**——把课堂上"默认你已经会"或"只画了图"的内容写全（LISP 头逐位含义、控制报文格式、action 码、priority／weight 语义、Map-Register 周期与超时、MTU 处理、alt-vrf 与 route-import 的官方定义等）；**③ 纠错与解释**——对课堂示例中 9 处不严谨之处给出正确说法，并对讲师留下的 6 个问号逐一作答。

> **标记约定**
>
> 正文中带有 （课堂笔记 P7） 标记的小节，内容直接来自原始笔记；带有 （补全） 标记的小节，是为帮你自学而补充的内容（依据 RFC 与 Cisco 官方文档）。没有标记的地方是两者融合后的重写。课堂上写错的地方统一用红色边框的**课堂示例勘误**块标出。

### 0.2 怎么用这份笔记

1.  **先读第 0～4 章**（原理篇）。这五章是地基：为什么要位置与身份分离、报文长什么样、有哪些角色、控制平面怎么跑。原理不牢，后面的配置只能死记。
2.  **再读第 5～8 章**（配置篇）。拓扑、IPv4、转发决策、IPv6。每条命令都要能对应回第 2、4 章的原理。
3.  **然后读第 9～13 章**（进阶篇）。非 LISP 站点互通、映射系统扩展、Instance-ID、DMVPN 综合、排错。这是 CCIE 实验里真正拉分差的部分。
4.  **每章末尾做自测题**。先自己回答，再展开看解析。能独立说清"为什么"才算学会。
5.  **务必动手实验**。附录 A 汇总了全部配置脚本，拓扑见 0.6 节与第 5 章。建议用 EVE-NG／CML／GNS3 搭 6 台路由器（IOL 或 vIOS 均可）。

### 0.3 覆盖范围

**表 0-1　本笔记覆盖与未覆盖的内容**

| 维度 | 本笔记覆盖 | 不覆盖（后续课程或超纲） |
| --- | --- | --- |
| 数据平面 | IPv4-in-IPv4 封装、LISP 头逐位、UDP 端口、MTU 与 PMTUD、单播转发流程 | LISP 多播（RFC 6831）、LISP-GPE／VXLAN 封装 |
| 控制平面 | Map-Register／Map-Request／Map-Reply／Map-Notify、MS／MR、action 码、TTL、priority／weight | LISP-SEC 签名、DDT 层级解析、可靠传输注册 |
| 互通 | PITR／PETR、use-petr、route-import map-cache | LISP + NAT 互通（RFC 6832 的第二种机制） |
| 虚拟化 | Instance-ID、EID-Table、alt-vrf、iBGP 重分发 LISP | LISP 动态 EID／VM 移动性、SD-Access 落地 |
| 综合 | LISP + DMVPN（IKEv2／IPsec profile） | FlexVPN、SD-WAN 与 LISP 的结合 |

### 0.4 IP 与 UDP 基础：LISP 依赖的四个事实 （补全）

LISP 是在 IP 层"再套一层"的技术，所以必须先对 IP 与 UDP 头部了如指掌。下面四个事实贯穿全书。

**表 0-2　IP／UDP 头部中与 LISP 强相关的字段**

| 字段 | 所在层 | 取值 | 与 LISP 的关系 |
| --- | --- | --- | --- |
| `Protocol`（协议号） | 外层 IP 头 | `17`（UDP） | 外层 IP 头的协议号**永远是 17**。这就是 LISP 能在中间网络"伪装成普通 UDP 流量"的原因 |
| `Destination Port` | UDP 头 | `4341`（数据面）
`4342`（控制面） | 这两个端口号是 LISP 的"身份证"。数据面报文目的端口 4341；Map-Request／Map-Reply／Map-Register／Map-Notify 目的端口 4342 |
| `Source Port` | UDP 头 | 由 ITR 自行选择 | 实现上通常对**内层五元组做哈希**得到源端口，好处是让中间网络的 ECMP 把同一条流固定到同一条路径；接收端忽略该值 |
| `TTL` | 外层 IP 头 | 由 ITR 设置 | 外层 TTL 只管"封装后的包在 underlay 能走几跳"；内层 TTL 才是主机视角的跳数。traceroute 因此会看到两套跳数（第 2 章 2.7 节） |
| `DF`（Don't Fragment） | 外层 IP 头 | 实现相关 | 封装会多出 36 字节（IPv4-in-IPv4）。DF 与 PMTUD 决定了大包是分片还是被丢弃，见 2.6 节 |

> **一句话记住端口号**
>
> **4341 = 数据面（封装后的业务流量），4342 = 控制面（映射查询与注册）。**课堂笔记 P2 只写了 4341，因为那一页讲的是数据面封装；控制面的 4342 是我在补全里加上的，排错时抓包看端口就能立刻判断"这个包是业务流量还是映射查询"。

> **易错点：源端口不是"随机"**
>
> 课堂笔记 P2 写的是"UDP S.PORT: Random"。**从协议角度讲"由发送方自行选择、接收方忽略"是对的**，但主流实现并不是纯随机，而是**对内层源目地址与端口做哈希**。这个差别在多路径（ECMP）场景下非常关键：如果源端口真随机，同一条 TCP 流的报文会被打散到不同路径上，造成乱序与性能下降。抓包时你会看到同一对主机之间源端口是**稳定**的。

### 0.5 术语速查表 （补全）

这一节是全书的"词典"。第一次读的时候不用背，遇到不认识的词回来查即可。第 3 章会把这些角色放进拓扑里讲清楚。

**表 0-3　LISP 术语速查**

| 缩写 | 全称 | 中文 | 一句话解释 |
| --- | --- | --- | --- |
| **EID** | Endpoint Identifier | 端点标识符 | 主机视角的地址，**代表身份**。语法上就是普通 IPv4／IPv6 地址，但**不在公网路由表里传播** |
| **RLOC** | Routing Locator | 路由定位符 | 网络视角的地址，**代表位置**。是 xTR 的外网口／Loopback 地址，**必须在 underlay 可路由** |
| **ITR** | Ingress Tunnel Router | 入向隧道路由器 | 站点**出方向**的网关：把站内发出的原始 IP 包**封装**成 LISP 包 |
| **ETR** | Egress Tunnel Router | 出向隧道路由器 | 站点**入方向**的网关：把收到的 LISP 包**解封装**还原成原始 IP 包；向 MS **注册**本站点 EID |
| **xTR** | ITR and／or ETR | 隧道路由器 | 同时扮演 ITR 与 ETR 的设备（最常见的部署形态） |
| **MS** | Map Server | 映射服务器 | **存放映射**：接收 ETR 的注册（Map-Register），并把收到的 Map-Request 转给对应的 ETR |
| **MR** | Map Resolver | 映射解析器 | **接收解析请求**：接收 ITR 的 Map-Request 并在映射系统内转发；对不存在的 EID 回 Negative Map-Reply |
| **PITR** | Proxy ITR | 代理入向隧道路由器 | 替**非 LISP 站点**把发往 LISP 站点的普通 IP 包封装成 LISP 包 |
| **PETR** | Proxy ETR | 代理出向隧道路由器 | 替**非 LISP 站点**把收到的 LISP 包解封装成普通 IP 包 |
| **PxTR** | Proxy xTR | 代理隧道路由器 | PITR 与 PETR 的合称（课堂笔记 P12 用的是这个词） |
| **Mapping System** | — | 映射系统 | MS + MR 的统称，是控制平面的"数据库前端" |
| **Database** | LISP EID-to-RLOC Database | 本地映射数据库 | ETR 上由 `database-mapping` 配置的"我负责哪些 EID、走哪个 RLOC"，**用来注册** |
| **Map-Cache** | — | 映射缓存 | ITR 上从 Map-Reply 学到的"对端 EID 走哪个 RLOC"，**用来封装**；有 TTL，会老化 |
| **Instance-ID** | IID | 实例号 | 24 位，用于在同一套 RLOC 上隔离多套重叠的 EID 空间；默认 `0` |
| **EID-Table** | — | EID 表 | 把一个 VRF（或默认表）与一个 Instance-ID 绑定，实现 EID 的隔离 |
| **ALT** | Alternative Logical Topology | 替代逻辑拓扑 | 用 BGP + GRE 搭的 overlay 索引网，用来"按 EID 前缀找到对应的 ETR"（RFC 6836） |

> **最容易被混淆的一对**
>
> **Database 与 Map-Cache 不是同一张表。**Database 是"我的地盘"（我注册给别人看）；Map-Cache 是"别人的地盘"（我查来用来封装）。Database 由 `database-mapping` 静态配置或由 `route-import database` 从 RIB 导入；Map-Cache 由 Map-Reply 动态学习、静态 `map-cache` 命令或 `route-import map-cache` 导入。验证命令也分开：`show ip lisp database` 看前者，`show ip lisp map-cache` 看后者。

### 0.6 贯穿全书的实验拓扑 （课堂笔记 P2、P5、P9）

后续所有配置示例都基于同一个拓扑。Site-A 与 Site-B 是两个 LISP 站点，中间 R3、R4 模拟 Internet，R3 同时扮演 MS 与 MR。

**图 0-1　实验拓扑与地址规划**

```mermaid
flowchart LR
  subgraph SA["Site-A  LISP 站点"]
    R1["R1<br/>Lo0 192.168.1.1/32<br/>R1.wolf.com"]
    R2["R2 xTR<br/>Lo0 192.168.2.2/32<br/>RLOC 23.1.1.2"]
    R1 ---|"192.168.12.0/24"| R2
  end
  subgraph NET["Internet  underlay"]
    R3["R3  MS + MR<br/>Lo0 3.3.3.3/32"]
    R4["R4<br/>Lo0 4.4.4.4/32"]
    R3 ---|"34.1.1.0/24"| R4
  end
  subgraph SB["Site-B  LISP 站点"]
    R5["R5 xTR<br/>Lo0 192.168.5.5/32<br/>RLOC 45.1.1.5"]
    R6["R6<br/>Lo0 192.168.6.6/32<br/>R6.wolf.com"]
    R5 ---|"192.168.56.0/24"| R6
  end
  R2 ---|"23.1.1.0/24"| R3
  R4 ---|"45.1.1.0/24"| R5
```

红色数字（`23.1.1.2`、`45.1.1.5`、`3.3.3.3`）是 **RLOC**，在 underlay 里可路由；`192.168.x.x` 全部是 **EID**，只在站点内部有意义。R2 的 Gi0/1 朝上接 R3、Gi0/0 朝下接 R1；R5 的 Gi0/1 朝上接 R4、Gi0/0 朝下接 R6。

**表 0-4　设备地址、接口与角色**

| 设备 | 接口 | 地址 | 类型 | 角色 |
| --- | --- | --- | --- | --- |
| R1 | Lo0 | `192.168.1.1/32` | EID | Site-A 内部主机侧路由器（不做 LISP） |
| R1 | Gi0/0 | `192.168.12.1/24` | EID | 与 R2 互联 |
| R2 | Lo0 | `192.168.2.2/32` | EID | xTR 的"身份"地址 |
| R2 | Gi0/0 | `192.168.12.2/24` | EID | 内网口 |
| R2 | Gi0/1 | `23.1.1.2/24` | **RLOC** | 外网口，Site-A 的 RLOC |
| R3 | Lo0 | `3.3.3.3/32` | RLOC | MS + MR 的地址（ITR／ETR 都指向它） |
| R3 | Gi0/1 | `23.1.1.3/24` | RLOC | 接 R2 |
| R3 | Gi0/0 | `34.1.1.3/24` | RLOC | 接 R4 |
| R4 | Lo0 | `4.4.4.4/32` | RLOC | 纯 underlay 路由器（第 10 章会把它改成 MR） |
| R4 | Gi0/1 | `45.1.1.4/24` | RLOC | 接 R5 |
| R5 | Lo0 | `192.168.5.5/32` | EID | xTR 的"身份"地址 |
| R5 | Gi0/0 | `192.168.56.5/24` | EID | 内网口 |
| R5 | Gi0/1 | `45.1.1.5/24` | **RLOC** | 外网口，Site-B 的 RLOC |
| R6 | Lo0 | `192.168.6.6/32` | EID | Site-B 内部主机侧路由器 |

**表 0-5　两个站点各自要注册的 EID 前缀**

| 站点 | EID 前缀 | 对应的 RLOC | 备注 |
| --- | --- | --- | --- |
| Site-A（R2 注册） | `192.168.1.1/32` | `23.1.1.2` | R1 的 Loopback |
| `192.168.2.2/32` | `23.1.1.2` | R2 自己的 Loopback |
| `192.168.12.0/24` | `23.1.1.2` | R1 与 R2 之间的链路网段 |
| Site-B（R5 注册） | `192.168.5.5/32` | `45.1.1.5` | R5 自己的 Loopback |
| `192.168.6.6/32` | `45.1.1.5` | R6 的 Loopback |
| `192.168.56.0/24` | `45.1.1.5` | R5 与 R6 之间的链路网段 |

> **为什么 xTR 自己的 Loopback 也要注册**
>
> 很多人第一次配 LISP 时只注册内网网段，结果发现 `ping 192.168.2.2`（xTR 自己的 EID）不通。**原因很简单：LISP 的封装决策只看"目的 EID 有没有映射"，不看"这个 EID 是不是本机"**。只要某个 EID 前缀要穿过 LISP 隧道被对端访问，它就必须被注册。xTR 的 Loopback 是站点管理地址，自然也要注册。

> **实验提示：underlay 先通，再谈 LISP**
>
> 在做任何 LISP 配置之前，先确认三件事：
> ① R2 能 `ping 3.3.3.3`（RLOC 到 MS/MR 可达）；
> ② R2 能 `ping 45.1.1.5`（两个站点的 RLOC 之间可达，这是封装后的外层目的地址）；
> ③ R1 能 `ping 192.168.12.2`（站点内部可达）。
> **underlay 不通，LISP 一定不通**，而且故障现象往往是"Map-Request 发出去没回包"，很容易误判成映射系统的问题。

### 0.7 记号约定

-   命令以 Cisco IOS／IOS-XE 经典语法书写；`<>` 表示必填参数，`[]` 表示可选参数，`|` 表示二选一。
-   "站点"指一个 LISP Site（Site-A／Site-B）；"站内"指 EID 空间；"underlay／外网"指 RLOC 空间。
-   文中所有"默认"值均为 Cisco IOS 官方文档给出的默认值，不同版本／平台（IOS、IOS-XE、NX-OS、IOS-XR）可能有差异，**实验时以设备实际输出为准**。
-   遇到不同版本命令形态不一致的地方（例如 `show ip lisp site` 与 `show lisp site`），文中会明确提示"以设备 `?` 补全为准"。

本章小结

1.  LISP 用 **UDP** 承载：数据面目的端口 `4341`，控制面目的端口 `4342`；外层 IP 协议号恒为 `17`。
2.  **EID = 身份**（不进入公网路由表），**RLOC = 位置**（必须在 underlay 可路由）。
3.  **Database 是"我的地盘"**（ETR 注册用），**Map-Cache 是"别人的地盘"**（ITR 封装用），两张表、两条验证命令。
4.  拓扑里只有三个 RLOC 要记住：Site-A `23.1.1.2`、Site-B `45.1.1.5`、MS/MR `3.3.3.3`；其余 `192.168.x.x` 全是 EID。
5.  每个站点要注册**全部**会被对端访问的 EID 前缀，**包括 xTR 自己的 Loopback**。
6.  动手之前先验证 underlay：RLOC 之间可达是 LISP 一切功能的前提。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：LISP 数据面与控制面分别使用哪个 UDP 目的端口？外层 IP 协议号是多少？

数据面（封装后的业务流量）目的端口 `4341`；控制面（Map-Request／Map-Reply／Map-Register／Map-Notify）目的端口 `4342`。外层 IP 头的协议号恒为 `17`（UDP）。

**为什么：** 课堂笔记 P2 只写了 4341，因为那一页讲的是数据面封装。控制面端口是排错时的重要线索：抓包看到目的端口 4342，就说明这是映射查询或注册，而不是业务流量。

#### 问：为什么说 LISP 的 UDP 源端口"不是随机的"？这在多路径网络里有什么意义？

协议只要求"源端口由发送方选择、接收方忽略"，但主流实现是**对内层五元组做哈希**来选源端口，而不是纯随机。

**为什么：** 中间网络的 ECMP 通常按五元组（含 UDP 源端口）选路。如果源端口真随机，同一条 TCP 流的报文会被打散到不同路径，造成乱序与吞吐下降。哈希保证"同一条流走同一条路径"。

#### 问：`show ip lisp database` 与 `show ip lisp map-cache` 分别看什么？两者能互相替代吗？

`show ip lisp database` 看**本地 ETR 要注册给 MS 的映射**（我负责哪些 EID、走哪个 RLOC）；`show ip lisp map-cache` 看**本地 ITR 从 Map-Reply 学到或静态配置的对端映射**（对端 EID 走哪个 RLOC）。

**为什么：** 不能互相替代。Database 错了表现为"MS 上看不到本站点注册"；Map-Cache 错了表现为"封装失败或走错 RLOC"。排错时两条命令要分别看。

#### 问：在实验拓扑里，R2 的 `23.1.1.2` 和 `192.168.2.2` 哪个是 RLOC、哪个是 EID？各自的作用是什么？

`23.1.1.2`（Gi0/1）是 **RLOC**，代表 R2 在网络中的位置，封装后出现在**外层 IP 头**的源地址，必须在 underlay 可路由。`192.168.2.2`（Lo0）是 **EID**，代表 R2 的身份，出现在**内层 IP 头**，只在站点内部有意义。

**为什么：** 判断标准：**外层头里的地址 = RLOC，内层头里的地址 = EID**。RLOC 必须可路由，EID 不需要在公网可路由。

#### 问：为什么 R2 自己的 Loopback（192.168.2.2/32）也必须写进 `database-mapping`？

因为 LISP 的封装决策只看"目的 EID 是否有映射"，不看它是不是本机地址。如果不注册这个 /32，对端访问 `192.168.2.2` 时就查不到映射，报文会被丢弃或走原生转发。

**为什么：** 同理，xTR 与内网之间的链路网段（192.168.12.0/24）也要注册，否则对端无法访问该网段内的主机。原则：**凡是需要被对端站点访问的 EID 前缀，都必须注册。**

#### 问：动手实验时，如果 Map-Request 发出去没有回包，应该先怀疑什么？

先怀疑 **underlay 不通**：确认 R2 能 `ping 3.3.3.3`（MS/MR 的 RLOC），能 `ping 45.1.1.5`（对端 RLOC）。

**为什么：** Map-Request 是发往 MR 的 RLOC 的，underlay 不可达时它根本到不了 MR，现象就是"没有回包"。先把 underlay 打通再排查映射系统，能省掉大量无效调试。

## 01 为什么需要 LISP：位置与身份分离

> **本章目标**
>
> 搞清 LISP 到底在解决什么问题。学完这一章，你要能用自己的话解释：传统 IP 地址为什么"既要代表位置又要代表身份"是个设计缺陷、这个缺陷导致了哪些现实痛点（路由表膨胀、多归属、迁移要改地址）、LISP 用哪两个地址空间加一次封装来拆开它，以及这么做的代价是什么。

### 1.1 一个地址，两个含义 （课堂笔记 P1）

课堂笔记 P1 用红绿两色标出了一句话：**传统 IP 地址同时代表了位置与身份**。以 `192.168.1.100/24` 为例：

-   **网络位**（`192.168.1`）通常代表**位置**——这个地址在网络拓扑里的哪一块；
-   **主机位**（`.100`）通常代表**身份**——这是哪一台设备。

讲师的原话是："**对于路由器：关注位置；对于主机：关注身份**"。这句话是整个 LISP 的出发点。路由器做转发，只需要知道"往哪个方向走"，也就是位置；主机与上层应用只需要知道"我在跟谁说话"，也就是身份。两个角色对同一个地址的诉求是**互相冲突**的：

**表 1-1　位置与身份：两种诉求的冲突**

| 维度 | 位置（Locator） | 身份（Identifier） |
| --- | --- | --- |
| 谁关心它 | 路由器、路由协议、BGP | 主机、应用、DNS、ACL／安全策略 |
| 希望它怎么变 | **随拓扑变**：换运营商、换接入点、链路调整，都要跟着改 | **永远不变**：设备搬到哪、应用配置、证书、日志关联都靠它 |
| 希望它怎么分配 | 按拓扑聚合：同一区域的地址连续，才能把路由表压小 | 按管理边界聚合：同一企业／同一业务连续，方便管理 |
| 改变它的后果 | 改地址 = 改路由 = 需要重新收敛 | 改地址 = 应用中断、配置全改、需要重新编号 |

> **核心矛盾**
>
> 路由系统要求地址**跟着拓扑走**（否则无法聚合），而主机与应用要求地址**不跟着拓扑走**（否则一迁移就要重新编号）。传统 IP 把这两个诉求塞进同一个 32 位字段里，只能二选一。**LISP 的做法是把一个地址拆成两个：EID 负责身份，RLOC 负责位置。**

### 1.2 这个矛盾带来的三个现实痛点 （补全）

课堂笔记只说了"位置与身份分离"，没展开"分离了能解决什么"。下面三件事是 LISP 真正的卖点，也是你在项目里向客户解释 LISP 价值时要说的话。

#### 痛点一：路由表膨胀与多归属

RFC 6830 在引言里明确写了 LISP 的动机来自 2006 年 10 月 IAB 路由与寻址研讨会（RFC 4984）：互联网路由系统在站点爆炸式增长面前扩展性不佳，**一个重要原因是多归属站点（multihomed sites）以及那些无法按拓扑或运营商聚合的站点越来越多**。

为什么多归属会撑大路由表？看一个典型场景：一个企业接了两家运营商，如果它想用**独立于运营商的地址（PI 地址，Provider-Independent）**，那么这两家运营商都必须把这个前缀宣告到全球 BGP 路由表里——而这个前缀又**不能被任何一方聚合**（因为它不属于任何一家的地址块）。全球路由表里就多了一条无法聚合的明细路由。

**表 1-2　PA 地址与 PI 地址**

| 类型 | 全称 | 怎么来的 | 能否被聚合 | 典型代价 |
| --- | --- | --- | --- | --- |
| **PA** | Provider-Assigned，运营商分配 | 运营商从自己的 CIDR 块里分一块给你 | **能**：运营商把自己的一大块地址一次性宣告出去 | 换运营商就要**重新编号**（renumbering），应用与配置全改 |
| **PI** | Provider-Independent，独立于运营商 | 从区域注册机构直接申请，与任何运营商无关 | **不能**：必须在每个接入的运营商处单独宣告明细 | 路由表膨胀；多归属时每条链路都要宣告 |

LISP 的解法：**RLOC 只用可聚合的 PA 地址**（RFC 6830 原话：LISP uses only topologically assigned and aggregatable address blocks for RLOCs），**EID 可以用 PI 地址**，因为 EID 根本不出现在全局路由表里——它只出现在映射系统里。这样多归属站点换运营商时，**EID 不变、只有 RLOC 变**，站内的主机与配置一行都不用改。

#### 痛点二：迁移与移动性要改地址

传统网络里，服务器从 Site-A 搬到 Site-B，地址必须跟着变，随之而来的是：DNS 记录要改、应用配置要改、ACL／防火墙策略要改、监控与日志的关联要改。LISP 把"身份"（EID）和"位置"（RLOC）解耦后，**迁移只改映射**：把 `EID → RLOC` 这条映射指向新的 RLOC，主机地址保持不变。这是 LISP 在数据中心虚拟机迁移（VM mobility）、分支机构 IP 随行（IP mobility）场景里的核心价值。

#### 痛点三：地址重叠

企业并购、合并网络时最常见的噩梦：两个公司都用 `10.0.0.0/8`，而且都有 `10.1.1.0/24`。传统做法是 NAT 或重新编号，两者都很痛。LISP 用 **Instance-ID** 解决：同一个 RLOC 上可以并存多套互相重叠的 EID 空间，靠 24 位的 Instance-ID 区分（第 11 章）。课堂笔记 P21 的综合实验里，VRF A 与 VRF B **都用了 `10.1.1.0/24`**，就是靠 instance-id 1 与 2 隔开的——这是整份笔记里最核心的考点之一。

### 1.3 LISP 的解法：两个地址空间 + 一次封装 （课堂笔记 P1-P2）

课堂笔记 P1 画了封装前后的对比：

**LISP 封装前后对比（课堂笔记 P1 原图）**

```
LISP 封装之前：| IP | DATA |
LISP 封装之后：| IP | UDP | LISP | IP | DATA |
                 ↑              ↑
              外层头           内层头（原始报文，一字不改）
```

关键点：**内层 IP 头完全不变**——主机发出的报文原封不动地被包进去，所以**主机不需要任何改动**（RFC 6830 强调 no changes are required to either host protocol stacks or to the core of the Internet infrastructure）。这也解释了为什么 LISP 可以"渐进部署、无需 flag day"。

**表 1-3　EID 与 RLOC 的对比（必须背下来）**

| 维度 | EID（Endpoint Identifier） | RLOC（Routing Locator） |
| --- | --- | --- |
| 代表什么 | **身份**：我是谁 | **位置**：我在网络的哪个接入点 |
| 语法 | 就是 IPv4／IPv6 地址 | 就是 IPv4／IPv6 地址 |
| 出现在哪 | **内层 IP 头**的源／目的地址 | **外层 IP 头**的源／目的地址 |
| 谁分配 | 按管理边界，与拓扑无关（可用 PI 地址） | 按拓扑分配，必须可聚合（用 PA 地址） |
| 是否进入全局路由表 | **否**（只存在于映射系统与站点内部） | **是**（underlay 必须能路由到它） |
| 能否当作另一方使用 | **EID 不得用作 RLOC**（RFC 6830 明确要求） | 理论上同一串比特可以在不同设备上充当不同角色，但 RFC 要求若同一串既是 EID 又是 RLOC，必须指同一实体 |
| 改变频率 | 低（搬家、换运营商都不变） | 高（换运营商、换接入点就变） |
| 本实验中的例子 | `192.168.1.1`、`192.168.6.6`、`192.168.12.0/24` | `23.1.1.2`、`45.1.1.5`、`3.3.3.3` |

> **易错点：EID 不能当 RLOC**
>
> RFC 6830 写得很清楚：**EIDs MUST NOT be used as LISP RLOCs**。实操中的含义是：你不能把 `192.168.2.2` 填进 `database-mapping` 的 RLOC 位置——那个位置必须是**underlay 可路由的地址**。如果你填了 EID，对端 ITR 封装后目的地址是不可路由的 EID，报文在 underlay 里就被丢弃了。

### 1.4 解析：LISP 的"DNS" （课堂笔记 P2）

课堂笔记 P2 写了一个非常精妙的类比：

> **课堂笔记原文**
>
> DNS 解析：把域名解析成 IP —— `R6.wolf.com ==> 192.168.6.6`
> LISP 解析：把 IP（EID）解析成 IP（RLOC） —— `192.168.6.6 ==> 45.1.1.5`

这个类比要抓住三点：

1.  **都是"名字到地址"的映射**：DNS 把人好记的名字映射成机器用的 IP；LISP 把身份（EID）映射成位置（RLOC）。
2.  **都有缓存**：DNS 有本地缓存与 TTL，LISP 的 ITR 有 Map-Cache 与 Record TTL。TTL 到期要重新解析。
3.  **都不需要每包查询**：LISP 只在"第一次去往某个 EID"时发 Map-Request，拿到映射后缓存起来，后续报文直接查缓存封装。

但也有本质区别：**DNS 的查询对象是域名，LISP 的查询对象是目的 EID 本身**。RFC 6830 说明了主机怎么拿到目的 EID——和今天拿到目的地址的方式完全一样，**通过 DNS 查询**。所以整个链路是：`域名 →(DNS)→ EID →(LISP)→ RLOC`。两次解析串联，缺一不可。

> **为什么是"两跳"**
>
> DNS 解决的是"人记不住地址"，LISP 解决的是"地址绑死了位置"。两者正交：DNS 给你一个**稳定的身份地址**（EID），LISP 再告诉你这个身份**此刻在哪个位置**（RLOC）。理解这一点，你就理解了为什么 LISP 站点的主机地址可以长期不变。

### 1.5 LISP 的三个附加收益与两个代价 （补全）

RFC 6830 的摘要里列了三个 early adopters 能立刻得到的好处：**Traffic Engineering（流量工程）、multihoming（多归属）、mobility（移动性）**。把它们和代价放在一起看，才算完整理解 LISP。

**表 1-4　LISP 的收益与代价**

| 类型 | 项目 | 说明 |
| --- | --- | --- |
| **收益** | 流量工程 | 同一个 EID 前缀可以注册多个 RLOC，并用 `priority`／`weight` 控制入向流量的选路与分担（见 4.6 节）。**改流量路径只改映射，不用改路由** |
| 多归属 | 站点可以同时接多个运营商，用多个 RLOC 注册同一个 EID；入向流量由对端 ITR 按 priority／weight 分配 |
| 移动性 | EID 不随位置改变，迁移只需更新映射（注册新 RLOC、撤销旧 RLOC） |
| 路由可扩展 | EID 不进全局路由表，underlay 只承载可聚合的 RLOC 路由 |
| **代价** | 封装开销 | IPv4-in-IPv4 多出 **36 字节**（外层 IP 20 + UDP 8 + LISP 8），详见 2.6 节；有效 MTU 减少 |
| 状态与缓存 | ITR 要维护 Map-Cache（默认上限 1000 条，可用 `ipv4 map-cache-limit` 调整）；映射变更需要通知机制（SMR、Map-Versioning） |
| 新增故障面 | underlay 不通、MS/MR 不可达、认证 key 不一致、Instance-ID 不匹配，都会导致"原来能通的现在不通" |
| 排错复杂度 | 一次通信涉及"源 EID 是否合格 → 目的 EID 查缓存 → 封装 → underlay 路由 → 对端解封装"五段，定位需要分段验证（第 13 章） |

> **关于"SDN 的前奏"**
>
> 课堂笔记 P1 右上角手写了"SDN 的前奏"。这句话可以从两个角度理解：① LISP 首次把**控制平面（映射系统）与数据平面（封装转发）显式分离**，这正是 SDN 的核心思想；② LISP 让"网络策略"（EID 到 RLOC 的映射、priority／weight）变成一个**可编程的逻辑对象**，而不是写死在路由协议里。今天 Cisco SD-Access 的底层就是 LISP（用 LISP 做控制平面、用 VXLAN 做数据平面），所以这个批注是有前瞻性的。

### 1.6 LISP 的发展时间线与标准化状态 （补全）

**表 1-5　LISP 相关 RFC 一览**

| RFC | 标题 | 内容 | 状态 |
| --- | --- | --- | --- |
| RFC 4984 | Routing and Addressing Workshop | 2006 年 IAB 研讨会的问题陈述，LISP 的动机来源 | Informational |
| RFC 6830 | The Locator/ID Separation Protocol (LISP) | 数据平面封装、Map-Request／Reply／Register／Notify 报文格式 | Experimental，**已被 RFC 9300／9301 取代** |
| RFC 6831 | LISP for Multicast Environments | 多播环境下的 LISP | Experimental（本笔记不涉及） |
| RFC 6832 | Interworking between LISP and Non-LISP Sites | **PITR／PETR／NAT 三种互通机制**，第 9 章的依据 | Experimental |
| RFC 6833 | LISP Map-Server Interface | MS／MR 的服务接口，**已被 RFC 9301 取代** | Experimental |
| RFC 6834 | LISP Map-Versioning | 在 LISP 头里携带映射版本号 | Experimental |
| RFC 6835 | LISP Internet Groper (LIG) | `lig` 工具的原理 | Informational |
| RFC 6836 | LISP Alternative Logical Topology (LISP+ALT) | 用 BGP + GRE 搭 overlay 索引网，第 10 章 alt-vrf 的背景 | Experimental |
| RFC 9300 | The Locator/ID Separation Protocol (LISP) | 6830 的修订版 | Proposed Standard（2022-10） |
| RFC 9301 | LISP Control Plane | 6833 的修订版，控制平面 | Proposed Standard（2022-10） |

> **课堂笔记原文**
>
> LISP：2006 开始研发，IOS 15 开始支持。

这两句都能对上：RFC 6830 记载 LISP 的动机来自 2006 年 10 月的 IAB 研讨会；Cisco IOS 的 LISP 命令自 `15.1(1)XB` 起引入、`15.1(4)M` 起成熟（官方命令参考的 Command History 表里每个 LISP 命令都写着"15.1(1)XB This command was introduced"）。**注意版本细节**：LISP 在 IOS 上是 15.1 而不是 15.0 引入的，实验选镜像时要看清版本。

> **读 RFC 时的一个坑**
>
> RFC 6830 与 RFC 6833 已被 RFC 9300／9301 取代，但**本笔记的术语与报文格式沿用课堂与 Cisco 实现的说法**（例如"action 码"在 9301 里扩展到了 0～5）。遇到两版不一致时，以你手上设备的实际行为为准。

本章小结

1.  传统 IP 地址**同时承载位置与身份**，而路由系统与主机对这两者的诉求正好相反——这是 LISP 的出发点。
2.  冲突的三个现实后果：**路由表膨胀**（PI 地址无法聚合）、**迁移要改地址**、**地址重叠难处理**。
3.  LISP 把一个地址拆成两个：**EID = 身份**（内层头、不进全局路由表、可用 PI 地址），**RLOC = 位置**（外层头、必须可聚合、必须 underlay 可路由）。
4.  封装只加外层头，**内层 IP 头一字不改**，所以主机零改动、可渐进部署。
5.  LISP 解析 = "IP 到 IP"的映射，与 DNS 的"名字到 IP"是同构的；完整链路是 `域名 →(DNS)→ EID →(LISP)→ RLOC`。
6.  收益：流量工程、多归属、移动性、路由可扩展；代价：36 字节封装开销、缓存状态、新增故障面、排错变复杂。
7.  **EID 不得用作 RLOC**；RLOC 必须是 underlay 可路由的地址。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：为什么说"传统 IP 地址同时代表位置与身份"是一个设计缺陷？请从路由器与主机两个角度回答。

路由器转发只关心**位置**（往哪个方向走），因此要求地址按拓扑分配、可聚合、随拓扑变化；主机与应用只关心**身份**（在跟谁说话），因此要求地址稳定、不随拓扑变化、可按管理边界分配。

**为什么：** 两个诉求互相冲突：地址绑死拓扑，迁移就要重新编号；地址不绑拓扑，就无法聚合、路由表膨胀。传统 IP 把两者塞进同一个 32 位字段，只能二选一，LISP 的做法是拆成 EID 与 RLOC 两个空间。

#### 问：PI 地址和 PA 地址有什么区别？为什么多归属站点用 PI 地址会撑大路由表？

PA（Provider-Assigned）是运营商从自己的 CIDR 块里分给你的，**可以被运营商的大块地址聚合**，代价是换运营商要重新编号。PI（Provider-Independent）与任何运营商无关，**无法被聚合**，每个接入的运营商都必须单独宣告这条明细路由。

**为什么：** 全球 BGP 路由表里每多一个多归属 PI 站点，就多一条无法聚合的明细路由。LISP 的解法是让 EID 用 PI 地址但**不进全局路由表**，RLOC 只用可聚合的 PA 地址。

#### 问：为什么 LISP 封装后主机完全不需要改动？这带来什么好处？

因为封装只在外层加头，**内层 IP 头一字不改**，主机照常发出普通 IP 报文，封装与解封装由 xTR 完成。

**为什么：** 好处是可以**渐进部署、无需 flag day**：只有站点边界的 xTR 需要升级，核心网络与主机完全无感知。这也是 RFC 6830 强调的 "no changes are required to either host protocol stacks or to the core of the Internet infrastructure"。

#### 问：EID 与 RLOC 各自出现在报文的哪个位置？哪个必须可路由？

EID 出现在**内层 IP 头**的源／目的地址；RLOC 出现在**外层 IP 头**的源／目的地址。**RLOC 必须在 underlay 可路由**，EID 不需要（也不应该）出现在全局路由表里。

**为什么：** 因为封装后的报文要在 underlay 里按外层目的地址转发，如果 RLOC 不可路由，报文在 underlay 就被丢弃。RFC 6830 还明确要求 **EID 不得用作 RLOC**。

#### 问：LISP 解析与 DNS 解析有什么相同点和不同点？

相同点：都是"名字／标识到地址"的映射，都有缓存与 TTL，都不需要每包查询。不同点：**DNS 的查询对象是域名，映射结果是 IP；LISP 的查询对象是目的 EID 本身，映射结果是 RLOC**。

**为什么：** 完整链路是 `域名 →(DNS)→ EID →(LISP)→ RLOC`。DNS 给你一个稳定的身份地址，LISP 再告诉你这个身份此刻在哪个位置，两者正交。

#### 问：LISP 能解决地址重叠问题吗？靠什么机制？

能，靠 **Instance-ID**（24 位）。同一个 RLOC 上可以并存多套互相重叠的 EID 空间，用不同的 Instance-ID 区分。

**为什么：** 课堂笔记 P21 的综合实验里 VRF A 与 VRF B **都用了 10.1.1.0/24**，就是靠 instance-id 1 与 2 隔开的。详见第 11 章。

#### 问：LISP 的三个收益和两个最明显的代价分别是什么？

收益：**流量工程**（用 priority／weight 控制入向流量）、**多归属**（一个 EID 前缀注册多个 RLOC）、**移动性**（EID 不变只改映射）；另外还有路由可扩展。代价：**36 字节封装开销**导致有效 MTU 减少，**ITR 要维护 Map-Cache 状态**；附带代价是新增故障面与排错复杂度。

**为什么：** RFC 6830 摘要里点名的三个好处就是 Traffic Engineering、multihoming、mobility。代价部分在 RFC 里没有集中列举，是从封装格式与实现机制推出的。

#### 问：课堂笔记说"LISP 2006 开始研发，IOS 15 开始支持"，这两句准确吗？

基本准确但不够精确。2006 年指 RFC 6830 引言提到的 2006 年 10 月 IAB 路由与寻址研讨会（LISP 的动机来源）。IOS 方面，LISP 命令自 **15.1(1)XB** 引入、**15.1(4)M** 起成熟，所以严格说是"IOS 15.1"，不是 15.0。

**为什么：** Cisco 官方 LISP 命令参考的 Command History 表里，每个 LISP 命令都写着"15.1(1)XB This command was introduced"。实验选镜像时要看清版本。

## 02 LISP 报文封装与数据平面

> **本章目标**
>
> 把 LISP 数据报文从外到里逐字节拆开：外层 IP 头、UDP 头、LISP 头、内层 IP 头。搞清每个字段谁填、填什么、接收方怎么用；算清封装开销与 MTU 问题；最后把一次完整的单播通信流程走一遍。学完本章，你要能在抓包软件里指着一帧说出"这四个头分别是谁加的、每个关键字段的含义是什么"。

### 2.1 封装总览：四个头，三层关系 （课堂笔记 P1-P2）

课堂笔记 P2 画的是 IPv4-in-IPv4 的完整封装结构。原图是一个套一个的四层结构，最外层是 Internet，中间是 UDP，LISP 头夹在中间，最里面是原始 IP 报文：

**LISP IPv4-in-IPv4 封装结构（按课堂笔记 P2 原图重排）**

```
外层 IP 头      |  UDP 头      |  LISP 头   |  内层 IP 头      |  DATA
20 字节         |  8 字节      |  8 字节    |  20 字节         |  原始载荷
src = 源 RLOC   |  src = 哈希   |  N L E V I |  src = 源 EID    |
dst = 目的 RLOC |  dst = 4341   |  IID / LSB |  dst = 目的 EID  |
proto = 17      |              |            |                  |
```

**表 2-1　四个头分别由谁添加、给谁看**

| 层 | 由谁添加 | 由谁剥离 | 里面的地址 | 谁看它 |
| --- | --- | --- | --- | --- |
| 外层 IP 头 | **ITR**（或 PITR） | ETR（或 PETR） | 源 RLOC → 目的 RLOC | underlay 里的所有路由器——它们只认这一层 |
| UDP 头 | ITR | ETR | 无地址，只有端口 | underlay 的 ECMP／负载均衡设备、中间防火墙 |
| LISP 头 | ITR | ETR | 无地址，有 Instance-ID 与状态位 | ETR——用它决定用哪张转发表、源站点的 RLOC 是否健康 |
| 内层 IP 头 | **源主机**（原封不动） | 目的主机（ETR 剥掉外层后原样转发） | 源 EID → 目的 EID | 目的站点内部的路由器与目的主机 |

> **一句话记住**
>
> **ITR 只负责"加壳"，ETR 只负责"脱壳"，中间所有设备都只看得见外层。**内层 IP 头从源主机发出到目的主机收到，一个比特都没变过——这正是"主机零改动"的实现方式。

### 2.2 外层 IP 头：underlay 唯一认的东西

**表 2-2　外层 IPv4 头字段与 LISP 的关系**

| 字段 | ITR 怎么填 | 说明 |
| --- | --- | --- |
| 源地址 | **ITR 自己的 RLOC**（从 Map-Cache 条目的 locator-set 里选出来的那个） | 对端 ETR 用它做回程封装的目的地址，所以选哪个 RLOC 决定了回程走哪条链路 |
| 目的地址 | **对端 ETR 的 RLOC**（同样来自 Map-Cache 条目） | 必须在 underlay 可路由，否则报文在 underlay 就被丢弃 |
| 协议号 | `17`（UDP） | 固定值。中间设备看到的就是一包普通 UDP |
| TTL | **应从内层头复制**（RFC 9300：SHOULD be copied from the inner-header TTL） | 这样既保留了主机想要的"距离"，也能在隧道成环时抑制环路 |
| DSCP | 应从内层头复制 | 保证 QoS 标记在隧道里不丢 |
| ECN | 需特殊处理（按 RFC 6040） | 避免拥塞指示在封装／解封装过程中被抹掉 |
| DF 位 | 实现决定（见 2.6 节） | RFC 9300 建议外层 IPv4 头把 DF 置 1，避免 ETR 侧重组 |

> **为什么外层 TTL 要复制内层的**
>
> RFC 9300 给出了两个理由：**① 保留主机原本想走的距离**（否则内层 TTL 永远不减，隧道里可以无限绕）；**② 抑制环路**——如果因为配置错误出现"隧道套隧道"的环路，外层 TTL 会正常递减并最终归零丢包。ETR 解封装时还有一条规则：**如果外层 TTL 小于内层 TTL，必须把内层 TTL 改成外层的值**，否则经过多次封装／解封装后内层 TTL 会被"抬高"。

### 2.3 UDP 头：为什么 LISP 要多套一层 UDP （补全）

课堂上只说"UDP 目的端口 4341"，没解释**为什么不用 IP-in-IP 直接封装**（那样更省 8 字节）。原因有三个：

1.  **ECMP 友好**：绝大多数负载均衡设备按五元组（含 UDP 源端口）选路。有了 UDP 头，ITR 可以用内层五元组做哈希得到源端口，让同一条流走同一条路径；纯 IP-in-IP 只有两个地址可哈希，粒度粗得多。
2.  **中间设备友好**：很多防火墙、IPS、状态检测设备对"裸 IP 协议号 4 的隧道"支持差，对 UDP 支持好。
3.  **端口可识别**：4341／4342 是 IANA 分配给 LISP 的知名端口，运维可以一眼认出 LISP 流量并做策略。

**表 2-3　UDP 头字段**

| 字段 | 取值 | 说明 |
| --- | --- | --- |
| 源端口 | 由 ITR 选择，**按内层五元组哈希**（RFC 9300 第 12 节） | 接收方**忽略**该值。它的唯一作用是给 underlay 的多路径设备提供分流依据 |
| 目的端口 | `4341`（数据面） | IANA 分配给 LISP 的知名端口，**MUST** 设置 |
| UDP 长度 | 内层 IP 总长度 + UDP 头 8 + LISP 头 8 | IPv6 封装时为内层 Payload Length + 40 + 16 |
| UDP 校验和 | **SHOULD 填 0** | RFC 9300：ITR 发送时校验和**应当为 0**（省 CPU）；ETR 收到 0 校验和**必须接受**；ITR 若填非 0 则必须算对，ETR 收到非 0 可以选择校验，校验失败**必须静默丢弃** |

> **易错点：源端口到底是不是随机**
>
> 课堂笔记 P2 写的是"UDP S.PORT: Random"。**协议只要求"由 ITR 自行选择、接收方忽略"**，但 RFC 9300 第 12 节明确规定了**基于内层五元组的哈希算法**，目的是让同一条流稳定地走同一条路径（ECMP 场景）。你在抓包时会看到：**同一对主机的同一条 TCP 流，源端口是固定的**；不同流之间源端口不同。

### 2.4 LISP 头：8 字节逐位拆解 （课堂笔记 P2） （补全）

课堂笔记 P2 画出了 LISP 头的两行 32 位结构，标注了 `N L E V I` 五个标志位、`Nonce/Map-Version` 字段与 `Instance ID/Locator-Status-Bits` 字段。完整结构如下（RFC 9300）：

**LISP 头（8 字节）位结构**

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|N|L|E|V|I|R|K|K|            Nonce/Map-Version                  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 Instance ID/Locator-Status-Bits               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**表 2-4　LISP 头标志位逐个解释**

| 位 | 名称 | 置 1 的含义 | 补充说明 |
| --- | --- | --- | --- |
| **N** | Nonce-present | 第一个 32 位字的**低 24 位是一个 nonce** | **N 与 V 不能同时为 1**；若同时为 1，ETR 必须把该字段当 nonce 处理 |
| **L** | Locator-Status-Bits enabled | 第二个 32 位字里的 LSB **正在使用** | LSB 用来告诉对端 ETR"我这边哪些 RLOC 是 up 的"，每条 RLOC 在 Map-Reply 里有一个 0 到 n-1 的序号 |
| **E** | Echo-Nonce-Request | 请求对端在回程 LISP 包里**回显 nonce** | **N 位为 0 时该位无意义、必须被忽略**。用于快速检测路径可达性（RFC 9300 第 10.1 节） |
| **V** | Map-Version present | 第一个 32 位字的 24 位被拆成 **Source Map-Version（高 12 位）+ Dest Map-Version（低 12 位）** | 置 1 时 **N 位必须为 0**。数据库映射版本化机制（RFC 9302） |
| **I** | Instance-ID | 第二个 32 位字**高 24 位是 Instance ID**，低 8 位才是 LSB | 即 LSB 字段从 32 位**缩减为 8 位**。若此时 L 位为 0，低 8 位发 0、收端忽略 |
| **R** | 保留 | — | **发送必须置 0，接收必须忽略**（RFC 9300） |
| **KK** | 2 位加密标识 | 报文被加密时使用 | 未加密时为 `00`（RFC 8061） |

> **与课堂笔记的差异说明**
>
> 课堂笔记 P2 标注的是 `N L E V I` 加一个笼统的"flags"。**RFC 6830 里这 3 位确实叫 flags（保留）**；**RFC 9300 把它们明确为 R（保留）与 KK（2 位加密标识）**。两种说法不矛盾，只是新版本把保留位细化了。你在设备抓包里通常看到这 8 位是 `N L E V I 0 0 0`——**最常见的组合是全 0**（无 nonce、无 LSB、无 map-version、无 Instance-ID），也就是默认 instance-id 0 的普通场景。

**表 2-5　LISP 头的两个 24／32 位字段**

| 字段 | 宽度 | 什么时候有意义 | 含义 |
| --- | --- | --- | --- |
| **Nonce** | 24 位 | N=1 | ITR 随机生成的值，用来让对端回显以探测路径可达性。要求**发往不同 RLOC 时 nonce 必须不同**（避免被伪造） |
| **Source Map-Version** | 12 位 | V=1 | 源 EID 前缀的映射版本号 |
| **Dest Map-Version** | 12 位 | V=1 | 目的 EID 前缀的映射版本号。对端 ETR 收到后与本地数据库版本比对，不一致就知道映射变了 |
| **Instance ID** | 24 位 | I=1 | 标识 EID 空间（多租户／地址重叠隔离），范围 `0`～`16777215` |
| **Locator-Status-Bits** | 32 位（I=0）或 8 位（I=1） | L=1 | 每一位对应 Map-Reply 里第 n 个 RLOC，**置 1 表示"该 RLOC 在源站点是 up 的"** |

> **当 N=0 且 V=0 时**
>
> RFC 9300 明确：**Nonce 与 Map-Version 字段都填 0，接收方忽略**。所以"普通 LISP 包"的这 24 位全 0，Instance ID 字段若 I=0 也全 0——**整个 LISP 头 8 字节可能全是 0**。这不是异常，这是最常见的形态。

### 2.5 内层 IP 头：原封不动，但有一处会被改 （补全）

内层 IP 头由源主机生成，ITR 不改它——**唯一例外是 TTL**。RFC 9300 规定：

-   **ITR 封装时**：外层 TTL **应**从内层 TTL 复制；
-   **ETR 解封装时**：**如果外层 TTL 小于内层 TTL，必须把内层 TTL 改成外层 TTL 的值**；
-   如果一个设备既是 ETR 又是 ITR 且解封装后再封装，**新外层头的 TTL 等于旧外层头 TTL 减 1**。

为什么要这么规定？因为如果不检查，内层 TTL 在"封装 → 解封装 → 再封装"的循环里会**不降反升**，环路永远不会被打破。复制 TTL 是 LISP 防止隧道环路的关键手段。

> **traceroute 为什么会看到"双层跳数"**
>
> 因为内层 TTL 也在递减，但 underlay 路由器只减外层 TTL。所以从 R1 `traceroute 192.168.6.6` 时，你会看到：**前几跳是 Site-A 内部的 EID 路由器**（内层 TTL 耗尽时由 ITR 回 ICMP），**中间跳变成 RLOC 地址**（underlay 路由器回 ICMP），**最后几跳又变回 EID 地址**（Site-B 内部）。这个"地址类型跳变"是 LISP 网络的典型特征，不是故障。

### 2.6 封装开销与 MTU：36 字节的代价 （补全）

**表 2-6　LISP 封装开销**

| 封装类型 | 外层 IP | UDP | LISP | 合计开销 | 1500 MTU 下的可用内层 |
| --- | --- | --- | --- | --- | --- |
| IPv4-in-IPv4 | 20 | 8 | 8 | **36 字节** | 1464 字节 |
| IPv6-in-IPv4 | 20 | 8 | 8 | 36 字节 | 1464 字节（内层 IPv6 头占 40） |
| IPv4-in-IPv6 | 40 | 8 | 8 | **56 字节** | 1444 字节 |
| IPv6-in-IPv6 | 40 | 8 | 8 | 56 字节 | 1444 字节 |

本笔记的实验是 IPv4-in-IPv4，所以**每包多 36 字节**。这带来两个必须处理的问题：

#### 问题一：大包被丢

源主机发 1500 字节的包（内层），封装后变成 1536 字节，超过 underlay 链路的 1500 MTU。如果外层 DF=1，中间路由器会丢弃并回 ICMP Fragmentation Needed；如果 DF=0，中间路由器会分片——**但分片会显著降低性能**。

#### 问题二：怎么解决

RFC 9300 第 7 节给了两种机制，**由实现自行选择，两种都用或都不用也可以**（因为这是 ITR 的本地决策，不同站点可以用不同机制互操作）：

**表 2-7　MTU 处理的两种机制**

| 机制 | 做法 | 优点 | 缺点 |
| --- | --- | --- | --- |
| **无状态**
（RFC 9300 §7.1） | ITR 定义常量 S = ITR 能接受的最大内层包长（L - H，L 推荐取 1500）。收到的内层包大于 S 时：
· 内层 DF=0 → **先对原始包做 IP 分片**，再给每个分片加 LISP 头；
· 内层 DF=1 或内层是 IPv6 → **丢包并回 ICMP**（ICMPv4 Unreachable/Fragmentation Needed 或 ICMPv6 PTB），通告的 MTU 值为 S | ITR 不保存任何状态，实现简单 | 目的主机要负责重组；分片降低性能 |
| **有状态**
（RFC 9300 §7.2） | ITR 为每个 Map-Cache 条目的每个 RLOC **记录有效 MTU**。当 DF=1 的封装包在中间被丢并回 ICMP 时，ITR 解析 ICMP、定位到受影响的 RLOC、把新的有效 MTU 记进 Map-Cache；之后内层包超过有效 MTU 时，ITR **直接回 ICMP 给源主机**（通告值为有效 MTU 减去封装长度） | 目的主机不用重组，性能好 | ITR 要维护状态；依赖 ICMP，可能被丢或被伪造 |

> **实验提示**
>
> 在实验里验证 MTU 问题最直接的方法：
> ① `ping 192.168.6.6 source 192.168.1.1 size 1400` —— 通；
> ② `ping 192.168.6.6 source 192.168.1.1 size 1500` —— **不通**（超过 1464 的可用内层长度）；
> ③ `ping 192.168.6.6 source 192.168.1.1 size 1500 df-bit` —— 如果设备启用了有状态 PMTUD，你会收到 ICMP 并看到 ITR 把新 MTU 记进 Map-Cache。
> 如果你在 xTR 上调大了 `ip mtu`／接口 MTU，记得 **underlay 整条路径**都要调大，否则只改一端没用。

### 2.7 一次完整的单播通信 （补全）

把前面所有内容串起来，看 R1（`192.168.1.1`）ping R6（`192.168.6.6`）的完整过程：

**图 2-1　LISP 单播数据平面流程**

```mermaid
flowchart TD
  A["1 R1 发出原始 IP 包<br/>src 192.168.1.1 dst 192.168.6.6"] --> B["2 R2 做源检查<br/>源 EID 属于本地 database"]
  B --> C["3 R2 查 map-cache<br/>192.168.6.6 未命中"]
  C --> D["4 R2 发 Map-Request 到 R3<br/>控制面 UDP 4342"]
  D --> E["5 R3 转发给 R5<br/>R5 回 Map-Reply 45.1.1.5"]
  E --> F["6 R2 写入 map-cache<br/>之后直接封装不再查询"]
  F --> G["7 R2 封装<br/>外层 23.1.1.2 到 45.1.1.5 UDP 4341"]
  G --> H["8 underlay 按外层地址路由<br/>R3 R4 只看外层头"]
  H --> I["9 R5 解封装<br/>剥掉外层与 LISP 头"]
  I --> J["10 R5 按内层 EID 转发<br/>R6 收到原始 IP 包"]
```

第一次通信时多一次 Map-Request／Map-Reply（控制面，走 UDP 4342）；之后只要 Map-Cache 未过期（默认 TTL 1440 分钟），报文直接封装转发，不再查询。

**表 2-8　单播数据平面七个步骤**

| 步骤 | 设备 | 动作 | 关键点 |
| --- | --- | --- | --- |
| 1 | R1 | 发出原始 IP 包：`src 192.168.1.1 → dst 192.168.6.6` | R1 完全不知道 LISP 的存在，它只是把包发给默认网关 R2 |
| 2 | R2（ITR） | **源检查**：确认源地址 `192.168.1.1` 属于本地 database-mapping 的 EID 前缀 | 这是防止"外面的人冒充站内 EID 借隧道"的机制。Cisco 官方文档明确写了：**Proxy xTR 不做源检查** |
| 3 | R2（ITR） | 查 Map-Cache 找 `192.168.6.6` 的映射 | 第一次通信必然**未命中**，此时触发 Map-Request（见第 4、7 章） |
| 4 | R2 → R3 → R5 → R2 | Map-Request 经 MR/MS 转发到 ETR，ETR 回 Map-Reply | 控制面，UDP 4342。Map-Reply 里带 RLOC、priority、weight、Record TTL |
| 5 | R2（ITR） | 按 Map-Cache 选 RLOC，**封装**：外层 `23.1.1.2 → 45.1.1.5`，UDP 目的 4341，加 LISP 头 | 选哪个 RLOC 由 priority／weight 决定（见 4.6 节） |
| 6 | underlay | 按外层目的地址 `45.1.1.5` 路由到 Site-B | underlay 里的 R3、R4 只看外层头，完全不知道内层 EID 是什么 |
| 7 | R5（ETR） | **解封装**，按内层目的 EID `192.168.6.6` 查站点路由表，转发给 R6 | ETR 还会检查内层 TTL 是否需要按外层 TTL 修正（见 2.5 节） |

> **第 2 步为什么重要**
>
> Cisco 官方文档的原话是：**ITR 在把流量送上 LISP 之前会做源检查，确保流量的源地址是本地 EID（即在 database mapping 覆盖范围内）**。实操含义：**如果 xTR 上没有配置覆盖源地址的 database-mapping，包会被丢掉**。这也是"为什么 xTR 自己的 Loopback 也要注册"（0.6 节）的另一个理由——否则 xTR 自己发起的流量过不了源检查。

### 2.8 验证：怎么在设备上看到这些 （补全）

**验证封装与 Map-Cache 的三条命令**

```
! 1) 看 ITR 学到了哪些对端映射（Map-Cache）
R2# show ip lisp map-cache
LISP IPv4 Mapping Cache for EID-table default (IID 0), 3 entries

192.168.6.6/32, uptime: 00:03:21, expires: 23:56:38, via map-reply, complete
  Producer: map-reply
  Locator   Uptime    State  Priority/Weight  Encap-IID
  45.1.1.5  00:03:21  up     1/100            -
! 期望：能看到对端 EID → RLOC 的映射，State 为 up，Priority/Weight 与对端 ETR 注册的一致

! 2) 看本地 ETR 要注册什么（Database）
R2# show ip lisp database
LISP EID-to-RLOC Mapping Database for EID-table default (IID 0), 3 entries

192.168.1.1/32, dynamic_eid, local
  Locator   Priority/Weight  State  Create/Last-Reg
  23.1.1.2  1/100            up     00:10:12/00:00:21
! 期望：三个 EID 前缀都在，且 State 为 up；Last-Reg 是最近一次注册的时间

! 3) 抓包确认封装结构（UDP 4341 + LISP 头）
R2# monitor capture CAP interface Gi0/1 both match udp host 45.1.1.5 port 4341
! 期望：能看到外层 23.1.1.2 → 45.1.1.5，UDP 目的端口 4341，LISP 头 8 字节
```

> **抓包时重点看三件事**
>
> ① **UDP 目的端口是 4341**（数据面）；如果是 4342 说明你抓到的是控制面报文。
> ② **LISP 头的前 8 位**：普通场景下应为 `0000 0000`（N/L/E/V/I 全 0）；如果用了 Instance-ID，**I 位为 1**，第二个 32 位字的高 24 位就是 Instance ID。
> ③ **UDP 校验和为 0**：这是 RFC 9300 推荐的正常行为，不是错误。

本章小结

1.  LISP 报文 = **外层 IP（RLOC）+ UDP（4341）+ LISP 头（8 字节）+ 内层 IP（EID）+ 载荷**；ITR 加壳、ETR 脱壳，内层头一字不改。
2.  外层 IP 协议号恒为 `17`；**TTL 与 DSCP 应从内层复制**，ETR 解封装时若外层 TTL 更小必须回写内层 TTL——这是抑制隧道环路的关键。
3.  UDP **源端口按内层五元组哈希**（不是纯随机），目的是让 ECMP 把同一条流固定到一条路径；目的端口 `4341`；校验和**建议为 0**。
4.  LISP 头 8 字节：`N L E V I R K K` 八个标志位 + 24 位 Nonce/Map-Version + 32 位 Instance ID/LSB。**N 与 V 互斥**；**I=1 时高 24 位是 Instance ID、LSB 缩为 8 位**；普通场景下整个头可能全 0。
5.  IPv4-in-IPv4 **封装开销 36 字节**，1500 MTU 下可用内层长度 1464 字节。
6.  MTU 有两种处理：**无状态**（内层 DF=0 就先分片再封装，DF=1 就丢包回 ICMP）与**有状态**（ITR 记录每个 RLOC 的有效 MTU）。
7.  一次单播通信七步：源主机 → ITR 源检查 → 查 Map-Cache →（未命中）Map-Request/Reply → 封装 → underlay 路由 → ETR 解封装。**只有第一次需要控制面参与。**

### 本章自测

*先自己作答，再展开看解析。*

#### 问：LISP 报文的四个头分别是什么？哪个设备加、哪个设备剥？

从外到内：**外层 IP 头（RLOC）+ UDP 头 + LISP 头 + 内层 IP 头（EID）+ 载荷**。前三个由 **ITR（或 PITR）添加**，由 **ETR（或 PETR）剥离**；内层 IP 头由源主机生成，ETR 剥掉外层后原样转发给目的主机。

**为什么：** underlay 里的路由器只看外层 IP 头；LISP 头只有 ETR 用；内层头只有目的站点内部用。这就是"主机零改动"的实现方式。

#### 问：为什么 LISP 不直接用 IP-in-IP，而要多套一层 UDP？

三个原因：① **ECMP 友好**——UDP 源端口可以按内层五元组哈希，让同一条流走同一条路径；② **中间设备友好**——防火墙／IPS 对 UDP 支持远好于裸 IP 隧道；③ **可识别**——4341／4342 是 IANA 分配的 LISP 知名端口。

**为什么：** 代价是多了 8 字节开销。RFC 9300 明确规定目的端口 MUST 为 4341。

#### 问：LISP 头的 I 位置 1 时，第二个 32 位字怎么解释？

**高 24 位是 Instance ID，低 8 位是 Locator-Status-Bits**（LSB 从 32 位缩减为 8 位）。如果此时 L 位为 0，低 8 位发 0、收端忽略。

**为什么：** Instance ID 是 24 位，范围 0～16777215。ETR 解封装时用 Instance ID 作为表标识，决定用哪张转发表查内层目的 EID。

#### 问：N 位和 V 位能同时置 1 吗？同时为 1 时 ETR 该怎么处理？

**不能**。RFC 9300 规定 N 与 V 不能同时为 1；**如果同时为 1，ETR 必须把 Nonce/Map-Version 字段当作 nonce 处理**。V 置 1 时 N 必须为 0，此时 24 位被拆成 Source Map-Version（高 12 位）与 Dest Map-Version（低 12 位）。

**为什么：** 两者复用同一个 24 位字段，所以必须互斥。N 用于路径可达性探测，V 用于映射版本化。

#### 问：IPv4-in-IPv4 的封装开销是多少字节？1500 MTU 下内层包最大能有多大？

开销 **36 字节**（外层 IP 20 + UDP 8 + LISP 8）。1500 MTU 下**可用内层长度为 1464 字节**。

**为什么：** IPv6 外层时开销为 56 字节，可用内层 1444 字节。RFC 9300 建议 L（ITR 能发出的最大封装包长）取 1500。

#### 问：无状态与有状态两种 MTU 处理机制分别怎么做？各有什么优缺点？

**无状态**：内层包超过 S（L - H）时，若内层 DF=0 则先对原始包分片再给每个分片加 LISP 头；若内层 DF=1 或内层是 IPv6 则丢包并回 ICMP（通告 MTU 为 S）。优点是 ITR 不存状态，缺点是目的主机要重组。
**有状态**：ITR 为每个 Map-Cache 条目的每个 RLOC 记录有效 MTU，收到 ICMP 后更新记录，之后对超限的包直接回 ICMP 给源主机。优点是目的主机不用重组，缺点是要维护状态且依赖 ICMP。

**为什么：** RFC 9300 明确这是 ITR 的本地决策，两种都用或都不用也可以，不同站点可用不同机制互操作。

#### 问：ETR 解封装时，如果外层 TTL 比内层 TTL 小，必须做什么？为什么？

**必须把内层 TTL 改成外层 TTL 的值**。因为如果不改，内层 TTL 在"封装 → 解封装 → 再封装"的循环中会不降反升，隧道成环时永远不会被打破。

**为什么：** RFC 9300 给出了复制 TTL 的两个目的：保留主机想走的距离、抑制配置错误造成的隧道环路。初始封装时也要做同样的检查。

#### 问：ITR 在封装之前为什么要做源检查？Proxy xTR 做不做？

源检查确认**流量的源地址属于本地 database-mapping 覆盖的 EID 前缀**，防止站外设备冒充站内 EID 借隧道发包。

**为什么：** Cisco 官方文档明确：**Proxy xTR 不做源检查**（因为它代理的是非 LISP 站点，源地址本来就不是本地 EID）。实操含义是 xTR 上必须配置覆盖源地址的 database-mapping，否则包会被丢掉。

#### 问：从 R1 traceroute 到 R6，中间跳的地址为什么会"从 EID 变成 RLOC 又变回 EID"？

因为前几跳是 Site-A 内部的 EID 路由器（内层 TTL 耗尽时由 ITR 回 ICMP），中间跳是 underlay 路由器（它们只认外层头，回的 ICMP 源地址是 RLOC），最后几跳又回到 Site-B 内部的 EID 路由器。

**为什么：** 这是 LISP 网络的典型特征，不是故障。判断标准：**看到 RLOC 地址 = 在 underlay；看到 EID 地址 = 在某个站点内部**。

## 03 角色体系与术语地图

> **本章目标**
>
> 把 LISP 的六种设备角色（ITR／ETR／MS／MR／PITR／PETR）放进同一张地图：每个角色收什么报文、发什么报文、靠哪条命令开启、在拓扑里放在哪。再把最容易搞混的两组概念（Database 与 Map-Cache、Instance-ID 与 EID-Table）一次讲透。学完本章，你要能看着一台设备的配置，反推出它扮演什么角色。

### 3.1 地铁站类比：xTR 是什么 （课堂笔记 P3）

课堂笔记用了一个非常好的类比：**xTR 就像地铁站**。

-   **ITR = 进站口**：乘客（原始 IP 包）从站内进来，进站口给它"穿上外套"（加外层头 + UDP + LISP 头），送进地下隧道（underlay）。
-   **ETR = 出站口**：包从隧道出来，出站口帮它"脱掉外套"（解封装），然后按内层目的地址送到站内目的地。
-   **同一个站点往往只有一个站**（一台设备同时是进站口和出站口），这就是 **xTR**——ITR and／or ETR 的合称，也是最常见的部署形态。

> **类比的关键点**
>
> 地铁乘客（内层 IP 包）**全程不知道自己被套了外套**，也**不需要知道自己坐的是哪条隧道**。进站口与出站口关心的是"这个包要去哪个站"——这正是 Map-Cache 里的 `EID → RLOC` 映射。而"哪个站怎么走"这件事，交给 underlay 的路由协议。

### 3.2 ITR 与 ETR：一出一进，职责完全相反

**表 3-1　ITR 与 ETR 的职责对比**

| 维度 | ITR（入向隧道路由器） | ETR（出向隧道路由器） |
| --- | --- | --- |
| 一句话 | **把站内发出的包封装出去** | **把收到的 LISP 包解封装送进站** |
| 处理方向 | 出方向（站点 → 外网） | 入方向（外网 → 站点） |
| 核心数据结构 | **Map-Cache**（对端 EID → RLOC） | **Database**（本站 EID → 本站 RLOC） |
| 数据从哪来 | Map-Reply 学到的 / 静态 `map-cache` / `route-import map-cache` | `database-mapping` 静态配置 / `route-import database` |
| 控制面动作 | **发起 Map-Request**（问 MR） | **发起 Map-Register**（向 MS 注册），并**回应 Map-Request**（回 Map-Reply） |
| 开启命令 | `ipv4 itr` | `ipv4 etr` |
| 配套命令 | `ipv4 itr map-resolver <MR地址>` | `ipv4 etr map-server <MS地址> key <类型> <密钥>` |
| 本实验中的设备 | R2（Site-A 出）、R5（Site-B 出） | R2（Site-A 入）、R5（Site-B 入） |
| 源检查 | **做**：源地址必须是本地 EID（database 覆盖） | 不做 |

> **易错点：只配了 map-resolver 不等于开启了 ITR**
>
> `ipv4 itr map-resolver 3.3.3.3` 这条命令**只是告诉设备"解析请求发给谁"**，它**不会**让设备成为 ITR。要成为 ITR 必须单独配置 `ipv4 itr`。
> 课堂示例里 R2 的配置漏了 `ipv4 itr`（详见 6.5 节的勘误），结果就是"能注册、不能封装"——这类问题在实验里非常常见。

### 3.3 MS 与 MR：映射系统的两个前台 （课堂笔记 P4）

课堂笔记 P4 把映射系统拆成两个角色：

-   **Map Server（MS，映射服务器）**：**存放映射**。它接收 ETR 的 Map-Register（注册），维护"EID 前缀 → 哪些 ETR 负责"的数据库；当收到 Map-Request 时，把请求**转发给对应的 ETR**。
-   **Map Resolver（MR，映射解析器）**：**接收解析请求**。它接收 ITR 的 Map-Request，在映射系统内转发；若能确定被请求的 EID 不存在，直接回 **Negative Map-Reply**。

> **为什么 MS 与 MR 要分开**
>
> RFC 6833 说得很清楚：把 MS／MR 做成 ITR／ETR 的"服务前端"，可以让 **ITR／ETR 不依赖映射数据库的具体实现**——数据库可以是 LISP+ALT、可以是 DDT 树、也可以是任何私有实现，xTR 一概不关心。这样做的好处是：xTR 是部署数量最多的设备，让它们尽量简单，可以**大幅降低部署成本与运维复杂度**；同时映射数据库可以独立演进。

**表 3-2　MS 与 MR 的职责对比**

| 维度 | MS（映射服务器） | MR（映射解析器） |
| --- | --- | --- |
| 一句话 | **存映射、收注册、转请求** | **收解析请求、在映射系统内转发** |
| 收什么报文 | Map-Register（来自 ETR）、Map-Request（来自 MR 或 ITR） | Map-Request（来自 ITR） |
| 发什么报文 | Map-Notify（注册确认）、Map-Request（转给 ETR）、Negative Map-Reply | Map-Request（转给 MS／ETR）、Negative Map-Reply |
| 关键配置 | `ipv4 map-server` + `site` 块（`eid-prefix`、`authentication-key`） | `ipv4 map-resolver` |
| 数据从哪来 | ETR 的 Map-Register 注册 | 不存映射，只转发 |
| 本实验中的设备 | R3（`3.3.3.3`） | R3（同一台设备同时是 MS 与 MR） |

> **易错点：MS 上必须配 site 与 eid-prefix**
>
> MS 不是"收到任何注册都接受"。它必须事先知道"哪个站点允许注册哪些 EID 前缀"以及"用什么密钥验证"，这就是 `site` 配置块的作用：

**MS 上的 site 配置块（示意）**

```
router lisp
 site Site-A
  authentication-key 0 cisco          ! 与 ETR 上 ipv4 etr map-server 的 key 必须一致
  eid-prefix 192.168.1.1/32
  eid-prefix 192.168.2.2/32
  eid-prefix 192.168.12.0/24
  exit
 site Site-B
  authentication-key 0 cisco
  eid-prefix 192.168.5.5/32
  eid-prefix 192.168.6.6/32
  eid-prefix 192.168.56.0/24
  exit
 ipv4 map-server
 ipv4 map-resolver
```

> **authentication-key 的作用**
>
> MS 用这个密钥对 Map-Register 做 **SHA-1 HMAC 认证**（Cisco IOS 的实现；NX-OS 用 SHA-2）。ETR 侧用 `ipv4 etr map-server <MS地址> key <类型> <密钥>` 配置同一个密钥。**两边不一致时，MS 会拒绝注册**，现象是 `show lisp site` 里看不到该 ETR 的注册信息。

> **易错点：site 里的 eid-prefix 必须与 ETR 的 database-mapping 一致**
>
> MS 的 `eid-prefix` 是**授权列表**：ETR 注册的 EID 前缀必须落在这个列表里（或者加上 `accept-more-specifics` 后允许其子网，详见 6.4 节）。**ETR 注册了 MS 上没有的前缀 → 注册被拒**；**MS 上配了 ETR 没注册的前缀 → 该前缀没有映射，对端查不到**。

### 3.4 PxTR：替非 LISP 站点干活的代理 （课堂笔记 P13）

课堂笔记 P13 给出了两个定义：

> **课堂笔记 P13 定义**
>
> **PITR（Proxy ITR，代理入向隧道路由器）**：代替**非 LISP 站点**的主机，把它们发往 LISP 站点的普通 IP 包**封装**成 LISP 包。
> **PETR（Proxy ETR，代理出向隧道路由器）**：代替**非 LISP 站点**的主机，把收到的 LISP 包**解封装**成普通 IP 包。
> 两者合称 **PxTR**。

RFC 6832 指出 LISP 与非 LISP 站点互通有三种机制：**① PITR**（代理封装）、**② LISP + NAT**（用可路由地址替换 EID）、**③ PETR**（代理解封装）。本笔记只讲第一种与第三种。

**表 3-3　PxTR 与普通 xTR 的区别**

| 维度 | 普通 xTR | PxTR（PITR／PETR） |
| --- | --- | --- |
| 服务对象 | 自己站点内的 LISP 主机 | **非 LISP 站点**的主机 |
| 源检查 | ITR **做**源检查 | **不做源检查**（Cisco 官方文档明确） |
| PITR 怎么知道该封装哪些包 | 不适用 | 靠 `ipv4 route-import map-cache` 把"去往 LISP 站点的路由"导入 Map-Cache，action 为 **send-map-request**；这类路由通常用 `Null0 + tag` 静态路由加 `redistribute` 注入 |
| PETR 怎么被用上 | 不适用 | ITR 上配 `ipv4 use-petr <PETR的RLOC>`，当 Map-Cache 里的 action 是 **forward-native** 时，把包封装给 PETR 而不是原生转发 |
| 开启命令 | `ipv4 itr` / `ipv4 etr` | `ipv4 proxy-itr <本机RLOC>` / `ipv4 proxy-etr` |
| 本实验中的设备 | R2、R5 | R5（同时做 PITR 与 PETR，见第 9 章） |

> **为什么要"代理"**
>
> 非 LISP 站点的主机**根本不知道 LISP 存在**，它发出的就是普通 IP 包。所以必须有一台设备站在它前面，替它完成封装（PITR）或解封装（PETR）。PITR 与 PETR **可以部署在同一台设备上**（本实验的 R5 就是），也可以分开部署在不同设备。

### 3.5 角色矩阵：一条命令对应一个角色

**表 3-4　Cisco IOS 中开启各角色的命令**

| 命令 | 配置模式 | 开启的角色 | 参数含义 |
| --- | --- | --- | --- |
| `ipv4 itr` | `router lisp` | ITR | 无参数。开启后才会对去往 Map-Cache 命中条目的包做封装 |
| `ipv4 itr map-resolver <地址>` | `router lisp` | ITR 的解析目标 | MR 的 RLOC 地址，可以是 IPv4 或 IPv6 |
| `ipv4 etr` | `router lisp` | ETR | 无参数。开启后才会解封装并向 MS 注册 |
| `ipv4 etr map-server <地址> key <类型> <密钥>` | `router lisp` | ETR 的注册目标 | MS 的 RLOC 地址 + 认证密钥（`key 0` 明文 / `key 6` 加密 / `key 7` 混淆） |
| `ipv4 map-server` | `router lisp` | MS | 无参数。需配合 `site` 块使用 |
| `ipv4 map-resolver` | `router lisp` | MR | 无参数 |
| `ipv4 proxy-itr <本机RLOC>` | `router lisp` | PITR | 参数是 **PITR 自己的源 RLOC 地址**（封装时用作外层源地址） |
| `ipv4 proxy-etr` | `router lisp` | PETR | 无参数 |
| `ipv4 use-petr <PETR的RLOC>` | `router lisp` | （让 ITR 使用 PETR） | 参数是 **PETR 的 RLOC 地址**。部分平台可加 `priority`／`weight` |
| `ipv4 alt-vrf <VRF名>` | `router lisp` | （指定映射系统所在 VRF） | **MR、MS、PITR 必须配置**；ITR 可以用 `ipv4 itr map-resolver` 或 `ipv4 alt-vrf` 二选一（第 10 章） |

> **注意配置模式**
>
> 上表所有命令都在 `router lisp` 模式下（`config-router-lisp`）。**如果配置了 `eid-table`（第 11 章），部分命令要进到 `eid-table` 子模式（`config-router-lisp-eid-table`）里写**，例如 `database-mapping` 与 `route-import`。不同 IOS 版本对"哪些命令必须在 eid-table 下"的规定不完全一致，**实验时以设备 `?` 补全为准**。

### 3.6 Database 与 Map-Cache：最容易混的一对

**表 3-5　Database 与 Map-Cache 全面对比**

| 维度 | LISP Database | LISP Map-Cache |
| --- | --- | --- |
| 回答的问题 | **"我负责哪些 EID？走哪个 RLOC？"** | **"对端 EID 走哪个 RLOC？"** |
| 谁用它 | **ETR**（注册给 MS、回 Map-Reply） | **ITR**（封装时选 RLOC） |
| 数据来源 | `database-mapping` 静态配置；`ipv4 route-import database` 从 RIB 导入 | Map-Reply 动态学习；`map-cache` 静态配置；`ipv4 route-import map-cache` 从 RIB 导入 |
| 生命周期 | **永久**（配置存在就在） | **有 TTL**（默认 1440 分钟，可配 `ipv4 etr map-cache-ttl`） |
| 容量上限 | 受 site 内 database-mapping 条数限制 | 默认 **1000 条**，可用 `ipv4 map-cache-limit` 调整（范围 0～10000） |
| 验证命令 | `show ip lisp database` | `show ip lisp map-cache` |
| 出问题的现象 | MS 上看不到本站点注册；对端查不到映射 | 封装失败、走错 RLOC、首次通信超时 |

> **一个必须记住的优先级规则**
>
> Cisco 官方文档明确：**LISP database-mapping 的优先级高于 map-cache**。如果同一个前缀同时被导入 database 和 map-cache，**database 导入生效**；该前缀在 map-cache 里仍然可见，但会带上 `(self)` 标记，**并且不会作为 LISP 安装路由出现在路由表里**。实操含义：**本地 EID 前缀不要重复配置到 map-cache**，否则行为会让人困惑。

> **实验提示：判断"该看哪张表"**
>
> 遇到"包没封装"先看 `show ip lisp map-cache`（ITR 侧有没有对端映射）；遇到"对端说查不到我"先看 `show ip lisp database` 和 MS 上的 `show lisp site`（我注册了没有）。**两张表分别对应两个方向的问题**，先判断方向再选命令，能省一半时间。

### 3.7 Instance-ID 与 EID-Table：多租户与地址重叠的钥匙

RFC 9300 第 8 节解释了为什么需要隔离：**地址重叠、流量隔离策略、多租户虚拟化**。做法是在 LISP 头里带一个 24 位的 Instance ID，**源 EID 与目的 EID 必须属于同一个 Instance ID**。

**表 3-6　Instance-ID 与 EID-Table**

| 概念 | 是什么 | 怎么配 | 注意事项 |
| --- | --- | --- | --- |
| **Instance-ID（IID）** | 24 位数字（`0`～`16777215`），标识一套独立的 EID 地址空间 | 在 `eid-table` 里指定 | **默认 0**；ETR 解封装时用它作为表标识定位转发表 |
| **EID-Table** | 把一个 VRF（或默认表）与一个 Instance-ID 绑定 | `eid-table default instance-id 0`
`eid-table vrf A instance-id 1` | 同一个 VRF 只能对应一个 IID；不同 VRF 可以用不同 IID |
| **默认表** | 不配 eid-table 时的隐式表，对应 `instance-id 0` | 不配即用 | 第 6 章的实验都跑在默认表上 |

> **RFC 9300 的两条限制**
>
> ① **Instance ID 不受保护**——路径上的攻击者可以修改它，从而让两个逻辑隔离的 VLAN 互通。**所以不要把 Instance-ID 当作安全边界**，隔离要靠 VRF 本身的机制。
> ② **Instance ID 不应用于重叠的 IPv6 EID 地址**。
> ③ 参与 LISP 部署的各方**必须就 Instance ID 的含义达成一致**——两台设备对同一个 IID 的理解不同，就会出现"能封装不能解封装"。

### 3.8 常见部署形态

**表 3-7　五种典型部署形态**

| 形态 | 设备配置 | 适用场景 | 本笔记对应章节 |
| --- | --- | --- | --- |
| 单 xTR 站点 | 一台设备同时 `ipv4 itr` + `ipv4 etr`，配 `database-mapping` | 最简单的小站点 | 第 6 章（R2、R5） |
| 多 xTR 多宿主站点 | 多台 xTR 各自注册同一个 EID 前缀，配不同 RLOC 与 priority／weight | 多运营商接入、入向流量工程 | 4.6 节 |
| 独立 MS／MR | 核心设备只配 `ipv4 map-server` + `ipv4 map-resolver` + `site` 块 | 映射系统集中管理 | 第 6 章（R3） |
| PxTR 互通 | 边界设备配 `ipv4 proxy-itr` + `ipv4 proxy-etr`；ITR 配 `ipv4 use-petr` | LISP 站点与普通 Internet 互通 | 第 9 章 |
| 多实例（多 VRF） | 配 `eid-table vrf X instance-id N`，每个 VRF 一套 EID | 多租户、地址重叠 | 第 11、12 章 |

**从配置反推角色（以 R5 为例）**

```
router lisp
 database-mapping 192.168.5.5/32 45.1.1.5 priority 1 weight 100
 database-mapping 192.168.6.6/32 45.1.1.5 priority 1 weight 100
 database-mapping 192.168.56.0/24 45.1.1.5 priority 1 weight 100
 ipv4 itr                              ! => 是 ITR
 ipv4 etr                              ! => 是 ETR
 ipv4 itr map-resolver 3.3.3.3         ! => 解析请求发给 R3 这个 MR
 ipv4 etr map-server 3.3.3.3 key 0 cisco  ! => 向 R3 这个 MS 注册
 ipv4 proxy-itr 45.1.1.5                ! => 兼任 PITR，用 45.1.1.5 作外层源
 ipv4 proxy-etr                         ! => 兼任 PETR
! 结论：R5 同时是 ITR + ETR + PITR + PETR，即 xTR + PxTR
```

本章小结

1.  **xTR = 地铁站**：ITR 是进站口（封装），ETR 是出站口（解封装），一台设备常同时兼任。
2.  ITR 用 **Map-Cache**（对端映射）并**发起 Map-Request**；ETR 用 **Database**（本站映射）并**发起 Map-Register、回应 Map-Request**。
3.  **MS 存映射、收注册、转请求**；**MR 收解析请求并在映射系统内转发**。MS 上必须配 `site`（`eid-prefix` + `authentication-key`）。
4.  **PITR 替非 LISP 站点封装，PETR 替非 LISP 站点解封装**；PxTR **不做源检查**。
5.  每条角色对应一条命令：`ipv4 itr`／`ipv4 etr`／`ipv4 map-server`／`ipv4 map-resolver`／`ipv4 proxy-itr`／`ipv4 proxy-etr`。**只配 `map-resolver` 不会让你成为 ITR。**
6.  Database 与 Map-Cache 是**两张表**：前者永久、ETR 用；后者有 TTL、默认上限 1000 条、ITR 用。**database 优先级高于 map-cache。**
7.  Instance-ID（24 位，默认 0）与 EID-Table 一起实现多租户与地址重叠隔离；**源与目的 EID 必须同属一个 IID**，且 **IID 不是安全边界**。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：ITR 和 ETR 各自用哪张表？各自发什么控制报文？

ITR 用 **Map-Cache**（对端 EID → RLOC），发起 **Map-Request**；ETR 用 **Database**（本站 EID → RLOC），发起 **Map-Register**（向 MS 注册）并**回应 Map-Request**（回 Map-Reply）。

**为什么：** 一句话：ITR 是"问的人"，ETR 是"答的人 + 注册的人"。两张表对应两条验证命令：`show ip lisp map-cache` 与 `show ip lisp database`。

#### 问：MS 和 MR 各自做什么？为什么要把它们做成 xTR 的"服务前端"？

MS **存映射、收 Map-Register、把 Map-Request 转给对应 ETR**；MR **收 ITR 的 Map-Request 并在映射系统内转发**，能确定 EID 不存在时直接回 Negative Map-Reply。

**为什么：** RFC 6833 的理由：让 ITR／ETR **不依赖映射数据库的具体实现**（可以是 ALT、DDT 或私有实现），从而让部署量最大的 xTR 保持简单，降低部署成本；映射数据库可以独立演进。

#### 问：MS 上为什么必须配置 `site` 块？里面要写什么？

因为 MS 需要知道**哪个站点允许注册哪些 EID 前缀、用什么密钥验证**。`site` 块里要写 `eid-prefix`（授权列表）与 `authentication-key`（Map-Register 的 SHA-1 HMAC 认证密钥）。

**为什么：** ETR 侧的密钥通过 `ipv4 etr map-server <MS地址> key <类型> <密钥>` 配置，**两边必须一致**，否则 MS 拒绝注册。

#### 问：只配置了 `ipv4 itr map-resolver 3.3.3.3`，设备会成为 ITR 吗？

**不会**。这条命令只是告诉设备"解析请求发给哪个 MR"。要成为 ITR 必须单独配置 `ipv4 itr`。

**为什么：** 课堂示例里 R2 就漏了 `ipv4 itr`，结果是"能注册（ETR 正常）、不能封装（ITR 没开）"。这是实验里最常见的错误之一。

#### 问：PITR 与 PETR 分别替谁做什么？它们做不做源检查？

PITR 替**非 LISP 站点**把发往 LISP 站点的普通 IP 包封装成 LISP 包；PETR 替**非 LISP 站点**把收到的 LISP 包解封装成普通 IP 包。**两者都不做源检查**（Cisco 官方文档明确）。

**为什么：** 不做源检查是因为它们代理的是非 LISP 站点，源地址本来就不是本地 EID。而普通 ITR 做源检查是为了防止站外冒充站内 EID。

#### 问：Map-Cache 条目的默认 TTL 和默认容量上限分别是多少？用哪条命令调整？

默认 TTL **1440 分钟（24 小时）**，用 `ipv4 etr map-cache-ttl <分钟>` 调整，范围 60～10080。默认容量上限 **1000 条**，用 `ipv4 map-cache-limit <条目数>` 调整，范围 0～10000。

**为什么：** 容量上限默认 1000 在大型网络里很容易打满，排错时如果发现"部分 EID 能通、部分不通"，要想到 map-cache-limit。

#### 问：同一个前缀同时被导入 database 和 map-cache 会怎样？

**database 导入优先**（Cisco 官方文档：LISP database-mappings have higher priority than map-caches）。该前缀在 map-cache 里仍可见，但会带 `(self)` 标记，并且**不会作为 LISP 安装路由出现在路由表里**。

**为什么：** 实操建议：本地 EID 前缀不要重复配置到 map-cache，避免行为困惑。

#### 问：Instance-ID 的位宽、默认值与作用分别是什么？RFC 9300 对它有哪两条限制？

Instance-ID 是 **24 位**（0～16777215），**默认 0**，作用是标识一套独立的 EID 地址空间（多租户、地址重叠、流量隔离）。ETR 解封装时用它作为表标识定位转发表。

**为什么：** 两条限制：① **Instance ID 不受保护**，路径上攻击者可修改它，因此**不要当作安全边界**；② **不应用于重叠的 IPv6 EID 地址**。此外源与目的 EID **必须属于同一个 Instance ID**。

#### 问：给出一段配置，如何判断这台设备扮演哪些角色？

看它配了哪些开关：`ipv4 itr` → ITR；`ipv4 etr` → ETR；`ipv4 map-server`（配合 `site` 块）→ MS；`ipv4 map-resolver` → MR；`ipv4 proxy-itr <本机RLOC>` → PITR；`ipv4 proxy-etr` → PETR；`ipv4 use-petr <地址>` → 说明它作为 ITR 时要借别人的 PETR。

**为什么：** 注意 `ipv4 itr map-resolver` 与 `ipv4 etr map-server` 只是"指向谁"，不代表自己扮演那个角色。

## 04 控制平面：注册与解析全流程

> **本章目标**
>
> 把 LISP 控制平面的四种报文（Map-Register／Map-Request／Map-Reply／Map-Notify）逐字段拆开，讲清"谁在什么时候发给谁、里面带什么、对方怎么回"。再把 priority／weight 的选路规则、action 码的含义、Negative Map-Reply 的 TTL、映射变更的传播机制，以及课堂上的"路由注入攻击"案例一次讲透。

### 4.1 控制平面全景：四种报文，一个端口

**表 4-1　LISP 控制报文一览（RFC 9301）**

| 类型号 | 报文 | 谁发给谁 | 作用 |
| --- | --- | --- | --- |
| `1` | **Map-Request** | ITR／PITR → MR（再由 MR→MS→ETR）；也可 xTR→xTR（探测、SMR） | "这个 EID 该走哪个 RLOC？" |
| `2` | **Map-Reply** | ETR → ITR（或 MS 代理回） | "这个 EID 走这些 RLOC，优先级与权重如下，TTL 如下" |
| `3` | **Map-Register** | ETR → MS | "我负责这些 EID 前缀，请登记" |
| `4` | **Map-Notify** | MS → ETR | "注册已收到并处理"（**只有 ETR 置了 M 位才回**） |
| `8` | **ECM**（Encapsulated Control Message） | ITR → MR | 把 Map-Request **包在 LISP 数据封装里**发给 MR，让请求能穿过只认 RLOC 的网络 |

> **端口规则（RFC 9301 第 12.1 节）**
>
> · **Map-Request／Map-Register／Map-Notify（作为通知时）**：源端口由发送方自选，**目的端口 4342**。
> · **Map-Reply／Map-Notify（作为注册确认时）／Map-Notify-Ack**：**源端口 4342**，目的端口**拷贝自触发它的 Map-Request 或数据包的源端口**。
> 这条规则在抓包时很有用：**目的端口 4342 = 请求类；源端口 4342 = 应答类**。

> **为什么 ITR 要用 ECM 把 Map-Request 包起来**
>
> RFC 9301 第 8.1 节：**ITR 把 Map-Request 发给配置好的 Map-Resolver，且这个地址必须是 underlay 可路由的 RLOC，不能需要通过 LISP 解析得到**——否则就是"要先查映射才能查映射"的循环依赖。使用 MR 让 ITR 完全不需要知道映射数据库长什么样。

### 4.2 Map-Register：ETR 向 MS 注册

**Map-Register 报文结构（RFC 9301 §5.6）**

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Type=3 |P|S|I|        Reserved       |E|T|a|R|M| Record Count  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         Nonce . . .                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         . . . Nonce                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|    Key ID     | Algorithm ID  |  Authentication Data Length   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
~                     Authentication Data                       ~
+-> +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   |                          Record TTL                           |
|   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
R   | Locator Count | EID mask-len  | ACT |A|      Reserved         |
e   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
c   | Rsvd  |  Map-Version Number   |        EID-Prefix-AFI         |
o   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
r   |                          EID-Prefix                           |
d   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  /|    Priority   |    Weight     |  M Priority   |   M Weight    |
| L +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| o |        Unused Flags     |L|p|R|           Loc-AFI             |
| c +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  \|                             Locator                           |
+-> +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**表 4-2　Map-Register 的关键字段**

| 字段 | 含义 | 实操要点 |
| --- | --- | --- |
| `P`（proxy Map-Reply） | 置 1 表示 ETR 请求 **MS 代它回答 Map-Request**（MS 会发非权威的 Map-Reply） | 要求 ETR 在注册里带上**所有 xTR 的全部 RLOC**以及每个 RLOC 的 R 位 |
| `S`（security-capable） | 置 1 表示支持 LISP-SEC（RFC 9303） | 本笔记不涉及 |
| `I`（ID-present） | 置 1 表示报文末尾带 128 位 `xTR-ID` 与 64 位 `Site-ID` | Site-ID + xTR-ID 唯一标识一个 xTR，用于追踪其最近一次 nonce |
| `T`（use TTL） | 置 1 表示 ETR 希望 MS 按本报文 `Record TTL` 字段来超时注册 | 不置位时用默认超时（3 分钟，见下） |
| `M`（want-map-notify） | 置 1 表示 ETR **要求 MS 回一个 Map-Notify 确认** | 典型用法：**快速注册阶段置位**，稳态时偶尔置位。**Map-Notify 发往 UDP 4342，而不是原 Map-Register 的源端口** |
| `a`（merge-request） | 置 1 表示请求把不同 xTR 注册的同一 EID-Record 的 RLOC-Record 合并 | 信号无关多播等场景（RFC 8378） |
| `Key ID / Algorithm ID / Authentication Data` | 认证数据，**由 ETR 与 MS 预共享的密钥派生** | 对应配置：ETR 的 `ipv4 etr map-server ... key ...` 与 MS 的 `site ... authentication-key`。**不一致则注册被拒** |
| `Record TTL` | 该映射可被缓存的分钟数 | ETR 注册时的 TTL 会体现在它回给 ITR 的 Map-Reply 里 |
| `Locator Count` | 该 EID-Record 里 RLOC 的个数 | **可以为 0**（表示该前缀没有 RLOC，即 Negative 映射） |
| `Priority / Weight` | 该 RLOC 的单播优先级与权重 | 见 4.6 节 |
| `L / p / R`（Locator 标志） | `L`\=local（该 RLOC 是发送者自己的地址）；`p`\=probe reply；`R`\=**routable，该 RLOC 可达** | **R=0 时 ITR 不得向该 RLOC 封装**（RFC 9300 §9） |

**表 4-3　注册的周期与超时（RFC 9301 §8.2，必须背下来）**

| 项目 | 值 | 说明 |
| --- | --- | --- |
| 注册间隔 | **建议 1 分钟** | ETR 每分钟向 MS 发一次 Map-Register（保活 + 刷新） |
| MS 超时 | **3 分钟** | MS 在 **3 分钟内没收到有效 Map-Register**，就应当超时并删除该 ETR 的注册 |
| 快速注册 | **最快 20 秒一次，最长持续 5 分钟** | ETR 重启或映射变更后，可以先提高频率快速注册，**该阶段最长 5 分钟** |
| 最小间隔的影响 | 1 分钟 | RFC 9301 明确：这给"映射数据库条目能多快被更新"设了下限，**更快的移动性需要更短的注册间隔或其他机制**（例如 LISP-MN） |

> **排错要点：注册相关故障的三种现象**
>
> ① **MS 上 `show lisp site` 完全没有该 ETR** → 检查 underlay 可达性、MS 的 `site`／`eid-prefix` 是否包含该前缀、密钥是否一致。
> ② **注册一会儿有、一会儿没有** → 典型的保活没送达，检查 underlay 丢包或 ACL 是否拦了 UDP 4342。
> ③ **改了配置后对端要等很久才生效** → 正常现象，最坏情况要等 1 分钟注册周期 + 对端 Map-Cache 的 TTL 过期。**想立刻生效就用 `clear ip lisp map-cache`（ITR 侧）或等 ETR 重新快速注册。**

> **MS 必须做前缀校验**
>
> RFC 9301 §8.2 的原话：MS **只接受为该 ETR 配置过的 EID 前缀**；"Failure to implement such a check would leave the Mapping System vulnerable to trivial EID-Prefix hijacking attacks"（不做这个校验会让映射系统暴露在最简单的 EID 前缀劫持攻击之下）。这正是 4.9 节要讲的攻击与防御。

### 4.3 Map-Request：ITR 的提问

**表 4-4　Map-Request 的标志位（RFC 9301 §5.3）**

| 位 | 名称 | 置 1 的含义 |
| --- | --- | --- |
| `A` | Authoritative | ITR **要求由目的站点自己回 Map-Reply**（而不是映射数据库代答）。置 0 表示可以由数据库系统代答 |
| `M` | map-data-present | Map-Request 里**带了 Map-Reply Record 片段**（即"顺带捎上我的映射"，也叫 piggyback） |
| `P` | Probe | 这是 **RLOC 可达性探测**请求。**带 P 位的 Map-Request 绝不能发给映射系统**，MR/MS 收到必须丢弃 |
| `S` | Solicit-Map-Request（SMR） | 请求对端"来查我一下"（映射变更通知机制，见 4.8 节） |
| `p` | PITR | 表示这个 Map-Request 是 **PITR 发的**。用途由部署决定 |
| `s` | SMR-invoked | 表示这个 Map-Request 是**因收到 SMR 而触发**的 |
| `L` | local-xtr | 同一站点内的 xTR 用它告诉同伴"我也是本站点 RLOC-Set 的一员"。**当该 RLOC 就是发送者自己的 IP 时置 1** |
| `D` | dont-map-reply | SMR 流程中使用：**不需要对方回 Map-Reply** |
| `IRC` | ITR-RLOC Count（5 位） | 报文里带了几对 `ITR-RLOC-AFI / ITR-RLOC Address`。**至少要有一对**；值为 0 表示 1 个地址，最大 31 表示 32 个地址。带多个地址是为了让 Map-Replier 挑一个能回到的地址 |

> **为什么 Map-Request 要带 ITR-RLOC 地址**
>
> 因为 **Map-Reply 要回到 ITR**。ITR 可能有好几个 RLOC（比如双归接入两个运营商），把多个 RLOC 都放进请求里，应答方就能挑一个它能到达的地址回包。这在多归属站点里非常关键。

> **重传规则**
>
> RFC 9301 §5.3：Map-Request **重传 10 次仍未收到 Map-Reply** 后，发送方 **MUST 等待 30 秒**。所以你在设备上看到"第一次 ping 超时、第二次通"是正常现象——第一次在等映射。

### 4.4 Map-Reply：ETR 的回答

**表 4-5　Map-Reply 的关键字段（RFC 9301 §5.4）**

| 字段 | 含义 | 实操要点 |
| --- | --- | --- |
| `P`（probe） | 表示这是对 **RLOC 可达性探测**的应答 | 此时 **Nonce 必须拷贝自原 Map-Request**；且每个 EID-Record 的 `A` 位必须为 1，否则报文必须被静默丢弃 |
| `E` | 发送方声明本站点**支持 Echo-Nonce 可达性算法** | 见 RFC 9300 §10.1 |
| `S`（Security） | 置 1 表示报文末尾带认证信息（RFC 9303） | 本笔记不涉及 |
| `Nonce`（64 位） | **原样回显 Map-Request 里的 Nonce** | 用来匹配请求与应答，防止错配与伪造 |
| `Record TTL` | 接收方**可以缓存该映射的分钟数** | **TTL=0：必须立即从缓存删除**；**TTL=0xffffffff：接收方自行决定缓存多久**。Cisco 默认用 1440 分钟 |
| `Locator Count` | 该 Record 里 RLOC 的个数 | **为 0 表示 Negative Map-Reply**（空 Locator-Set） |
| `ACT`（3 位） | Negative Map-Reply 的动作码 | **只在 Locator Count 为 0 时使用**；其他报文里这几位填 0 并被忽略 |
| `A`（Authoritative） | 表示这条 Map-Reply **由拥有该 EID 前缀的站点内的 LISP 节点产生** | **只有 ETR 可以置 1；MS 代理回答时 MUST NOT 置 1** |
| `Map-Version Number`（12 位） | 映射版本号 | 非 0 时见 RFC 9302 |
| `Priority / Weight` | 每个 RLOC 的单播优先级与权重 | 见 4.6 节 |
| `R`（Locator 的 routable 位） | 该 RLOC **是否可达** | **R=0 时 ITR／PITR MUST NOT 向该 RLOC 封装** |

> **Record Count 可以大于请求的数量**
>
> RFC 9301 明确：**应答里的 Record 数量可以多于请求的数量**，例如当存在更明细的前缀时。这解释了为什么你在 `show ip lisp map-cache` 里有时会看到比预期更多的条目——ETR 可能顺带把聚合前缀或更明细前缀一起告诉你。

### 4.5 完整解析流程：把四个报文串起来

**图 4-1　注册与解析的完整时序**

```mermaid
flowchart TD
  subgraph REG["注册阶段 周期性 每 1 分钟"]
    A1["R5 ETR 构造 Map-Register<br/>带认证数据 目的端口 4342"] --> A2["R3 MS 校验密钥与 eid-prefix<br/>通过则写入注册表"]
    A2 --> A3["R3 MS 按 M 位决定是否回 Map-Notify"]
  end
  subgraph RES["解析阶段 首次访问某 EID 时"]
    B1["R2 ITR 查 map-cache 未命中"] --> B2["R2 把 Map-Request 包进 ECM<br/>发往 R3 MR 3.3.3.3"]
    B2 --> B3["R3 MR 查注册表<br/>找到负责 192.168.6.6 的 ETR 是 R5"]
    B3 --> B4["R3 把 Map-Request 转发给 R5<br/>目的端口 4342"]
    B4 --> B5["R5 ETR 查本地 database<br/>构造 Map-Reply 带 45.1.1.5 与 priority weight TTL"]
    B5 --> B6["R5 直接把 Map-Reply 发回 R2<br/>源端口 4342"]
    B6 --> B7["R2 写入 map-cache<br/>按 TTL 计时 之后直接封装"]
  end
  A3 -.->|"注册表是解析的依据"| B3
```

关键点：**Map-Reply 是 ETR 直接回给 ITR 的，不经过 MS**（除非 ETR 请求了 proxy Map-Reply）。MS 只负责"告诉 MR 该问谁"和"转发请求"。

**表 4-6　解析流程中三方的分工**

| 设备 | 做什么 | 查什么表 |
| --- | --- | --- |
| ITR（R2） | 发现缓存未命中 → 发 ECM 封装的 Map-Request → 收到 Map-Reply 写入缓存 | Map-Cache |
| MR（R3） | 拆开 ECM，取出 Map-Request，**查注册表找到负责该 EID 的 ETR**，转发请求 | MS 的注册表 |
| ETR（R5） | 收到 Map-Request → 查本地 Database → 直接回 Map-Reply 给 ITR | Database |
| MS（R3） | 若 ETR 注册时置了 `P` 位（proxy Map-Reply），由 MS **代答**（此时 `A` 位为 0） | 注册表 |

### 4.6 priority 与 weight：谁决定走哪条路

RFC 9300 §9 的规则非常明确，**这是 LISP 入向流量工程的核心**：

**表 4-7　priority 与 weight 的语义**

| 参数 | 取值范围 | 语义 |
| --- | --- | --- |
| **Priority**（单播优先级） | `0`～`255` | **数值越小越优先**。ITR **选 Priority 最低的那个 RLOC**。**Priority=255 表示该 RLOC 绝不能用于转发**（只能出现在映射里，不可用于封装） |
| **Weight**（权重） | `0`～`100` | **仅当多个 RLOC 的 Priority 相同时**才生效，表示相对的分流比例。**Weight=0 表示"由客户端（ITR）自己决定怎么分流"** |
| **M Priority / M Weight** | 同上 | 多播用的优先级与权重，**M Priority=255 表示不得用于加入多播分发树**（RFC 6831） |
| **R 位**（Locator 的 routable） | 0／1 | R=0 时 ITR／PITR **MUST NOT 向该 RLOC 封装**。Map-Reply 里的 RLOC 假定在 R=1 时可达；**可达性不由映射系统提供**，而由数据面算法（RLOC 探测、Echo-Nonce）决定 |

**表 4-8　四种选路场景与控制权归属（RFC 9300 §9）**

| 场景 | 服务端（ETR）给了什么 | 控制权在谁手里 |
| --- | --- | --- |
| 只返回一个 RLOC | 一个 RLOC | **服务端完全控制**，客户端没得选 |
| 返回多个 RLOC，其中一部分 Priority 相同且最优 | 一个"最优子集" + 权重 | **服务端决定子集与分流比例**；客户端只有在子集不可达时才能用子集外的 RLOC（Priority=255 的除外） |
| 把子集的 Weight 设为 0 | 一个 RLOC 子集，但不给权重 | **控制权共享**：服务端决定列表，**客户端决定如何分流** |
| gleaning（"拾取"） | 不提供 Priority／Weight | ETR 从收到的封装包里"拾取"内层源 EID 与外层源 RLOC 来构造映射，**必须假定所有 ITR RLOC 是同一最优优先级且 Weight=0**。拾取到的条目**建议只存 3 秒**待验证，且**绝不能在公网使用** |

**priority／weight 怎么影响入向流量（以双归站点为例）**

```
! Site-A 有两条上行链路 23.1.1.2 与 34.1.1.2，都注册同一个 EID 前缀
router lisp
 database-mapping 192.168.1.1/32 23.1.1.2 priority 1 weight 50
 database-mapping 192.168.1.1/32 34.1.1.2 priority 1 weight 50
! 含义：两个 RLOC 优先级相同（都是 1），入向流量按 50:50 分担

! 想做主备：把备链路的 priority 调大
 database-mapping 192.168.1.1/32 23.1.1.2 priority 1 weight 100
 database-mapping 192.168.1.1/32 34.1.1.2 priority 2 weight 100
! 含义：Priority 1 优先，只有它不可达时才用 Priority 2

! 想让某个 RLOC 只出现在映射里但绝不被用来转发：priority 255
 database-mapping 192.168.1.1/32 34.1.1.2 priority 255 weight 0
```

> **关键认知：priority／weight 控制的是"入向"流量**
>
> 因为 Map-Reply 是**目的站点的 ETR** 发的，它在 Map-Reply 里写什么 priority／weight，**源站点的 ITR 就按什么规则选路**。所以：**想让别人怎么来访问你，就在你自己这边配 priority／weight**。这就是 LISP 的入向流量工程——**改流量路径只改映射，不用改路由、不用协调运营商**。

### 4.7 Negative Map-Reply 与 action 码

**表 4-9　action 码全表（RFC 9301 §12.3）**

| 值 | 名称 | ITR 该怎么做 |
| --- | --- | --- |
| `0` | No-Action | Map-Cache 条目保持存活，**不做任何封装**（也不丢包） |
| `1` | **Natively-Forward** | 报文**既不封装也不丢弃，原生转发**。用于"这个地址不在 LISP 里，按普通路由走" |
| `2` | **Send-Map-Request** | 创建 Map-Cache 条目并标记：**匹配该条目的报文会触发发送 Map-Request** |
| `3` | Drop/No-Reason | 丢包，**应当回 ICMP Destination Unreachable** |
| `4` | Drop/Policy-Denied | 丢包，原因是 xTR 或映射系统**策略拒绝**了该 EID 的 Map-Request |
| `5` | Drop/Auth-Failure | 丢包，原因是该 EID 的 Map-Request **认证校验失败** |

> **课堂笔记只讲了 0～3**
>
> RFC 6830 的 action 码只有 0～3；**RFC 9301 新增了 4（策略拒绝）与 5（认证失败）**。在 Cisco 设备上你通常只会看到前四个。

**表 4-10　Negative Map-Reply 的来源与 TTL（RFC 9301 §8.1、§8.3）**

| 谁回的 | 什么时候 | action | TTL |
| --- | --- | --- | --- |
| **MR** | MR **能确定被请求的 EID 不存在** | Natively-Forward | **15 分钟** |
| **MS** | 被请求的 EID 匹配 MS 的授权聚合前缀，但**匹配到一个"空洞"**（没有更明细的已注册前缀） | Natively-Forward | **1 分钟**（如果匹配的是已委派但当前无 ETR 注册的更明细前缀）
**15 分钟**（如果匹配的是未委派的部分，说明它不是 LISP EID） |
| **MS／MR** | 为了减少负缓存条目数量而主动返回 | Natively-Forward | **15 分钟** |

> **为什么负缓存的 TTL 要分 1 分钟与 15 分钟**
>
> 逻辑很清楚：**"这个前缀本来就该有 LISP 站点，只是现在没人注册" → 1 分钟**（很快就会有人注册，别缓存太久）；**"这个地址根本不是 LISP EID" → 15 分钟**（短期内不会变，缓存久一点减少查询）。
> 实操含义：**你新配好一个站点后，对端要最多 1 分钟才能解析到**（如果它之前查过并缓存了 1 分钟的负条目）。这就是"配置都对但还是不通，等一会儿就好了"的原因。

### 4.8 映射变了怎么通知：三种机制

**表 4-11　映射变更的传播机制**

| 机制 | 怎么工作 | 优点 | 局限 |
| --- | --- | --- | --- |
| **等 TTL 过期** | Map-Cache 条目到期后自然重新解析 | 零成本 | 最慢，默认 1440 分钟（24 小时） |
| **SMR**（Solicit-Map-Request） | ETR 主动向对端 ITR 发一个**带 S 位的 Map-Request**，意思是"来查我一下"；对端收到后发起一次正常的 Map-Request（带 `s` 位表示"我是被 SMR 触发的"），ETR 再回最新的 Map-Reply | 主动推送，不等 TTL | 需要知道对端 ITR 是谁（可从收到的封装包里 glean）；SMR 里的 `D` 位表示"不用回我 Map-Reply" |
| **Map-Versioning**（RFC 6834／9302） | 在 LISP 头里带 12 位源／目的映射版本号（`V` 位=1）；ETR 收到后与本地数据库版本比对，**不一致就知道映射变了** | 带内检测，不依赖控制面 | 需要双方都支持；不支持的设备会安全地忽略这些位 |
| **Locator-Status-Bits** | ITR 在 LISP 头里用 LSB 告诉对端 ETR"我这边哪些 RLOC 是 up 的" | 带内传递可达性状态 | 只传递状态，不更新映射 |
| **RLOC 探测**（RLOC-Probing） | ITR／ETR 直接向 RLOC 发带 `P` 位的 Map-Request 探测可达性，收到带 `P` 位的 Map-Reply 视为可达 | 不经过映射系统 | **带 P 位的 Map-Request 绝不能发给映射系统**，MR／MS 收到必须丢弃 |
| **Echo-Nonce**（RFC 9300 §10.1） | ITR 在 LISP 头里带随机 nonce（`N`\=1）并用 `E` 位请求回显；对端回程时把 nonce 原样带回 | 带内探测，双向确认 | 需要双方支持（Map-Reply 的 `E` 位声明支持） |

> **实验提示：怎么立刻让映射生效**
>
> ① 在 **ITR 侧**：`clear ip lisp map-cache`（清空缓存，下次通信立即重新解析）；
> ② 在 **ETR 侧**：改完 `database-mapping` 后等下一次注册（最多 1 分钟），或用 `clear ip lisp database` 触发重新注册（不同版本命令可能不同，以设备 `?` 为准）；
> ③ 想验证"对端是否学到新映射"：在 ITR 上 `show ip lisp map-cache` 看 `uptime` 是否归零。

### 4.9 路由注入攻击与防御 （课堂笔记 P4-P5） （补全）

课堂笔记用一个三列对照表说明了"攻击者如何冒充别人注册 EID"，并给出了攻击者的 Loopback 配置。下面把它整理成完整可读的版本，并补上防御措施。

**表 4-12　正常注册与攻击注入的对照**

| 维度 | 正常情况 | 攻击情况 | 后果 |
| --- | --- | --- | --- |
| 谁注册 | Site-B 的 ETR（R5，RLOC `45.1.1.5`） | 攻击者自建一台设备（RLOC 例如 `99.1.1.9`） | — |
| 注册内容 | `192.168.6.6/32 → 45.1.1.5` | `192.168.6.6/32 → 99.1.1.9`（**冒充别人的 EID**） | 映射被污染 |
| 攻击者怎么配 | — | 在攻击者设备上配一个 Loopback 带上别人的 EID 地址，再配 `database-mapping` 并向 MS 注册 | — |
| MS 怎么反应（配置正确时） | 校验密钥与 `site` 里的 `eid-prefix`，通过 | **拒绝**：密钥不对，或该 EID 前缀不在攻击者所属 site 的授权列表里 | 攻击失败 |
| MS 怎么反应（配置错误时） | — | **接受**：MS 没做前缀校验，或把所有 ETR 都放进同一个 site | **流量被劫持**：全网去往 `192.168.6.6` 的流量都被封装到攻击者的 RLOC |

**攻击者的 Loopback 与注册配置（课堂笔记 P5 示意，**仅用于理解防御**）**

```
! 攻击者设备 Attacker，RLOC 99.1.1.9
interface Loopback0
 ip address 192.168.6.6 255.255.255.255    ! 冒充 Site-B 的 EID
!
interface GigabitEthernet0/1
 ip address 99.1.1.9 255.255.255.0           ! 攻击者自己的 RLOC
!
router lisp
 database-mapping 192.168.6.6/32 99.1.1.9 priority 1 weight 100
 ipv4 etr
 ipv4 etr map-server 3.3.3.3 key 0 cisco    ! 若密钥与 Site-B 相同且 MS 未做前缀校验，攻击成功
```

> **课堂示例勘误与安全提醒**
>
> ① 上面的配置**只用于说明攻击原理**，请勿在生产环境或他人网络中使用。
> ② 课堂笔记里的攻击配置没有强调一个前提：**攻击要成功，MS 必须没有做好前缀校验，或者攻击者拿到了 Site-B 的密钥**。RFC 9301 §8.2 明确要求 MS **只接受为该 ETR 配置过的 EID 前缀**，否则映射系统会暴露在最简单的劫持攻击之下。
> ③ 防御三件套：**a. MS 上按站点分别配 `site`，每个 site 只列自己的 `eid-prefix`；b. 每个 site 用**不同**的 `authentication-key`；c. 定期 `show lisp site` 核对注册来源，发现陌生 RLOC 立即排查**。

> **一个容易被忽略的攻击面：Instance-ID**
>
> RFC 9300 §8 指出：**Instance ID 不受保护，路径上的攻击者可以修改它，从而让两个逻辑隔离的 VLAN 互通**。所以多租户隔离不能只靠 Instance-ID，还要配合 VRF 自身的隔离机制与加密（如 IPsec）。

### 4.10 验证：用 lig 直接问映射系统

`lig`（LISP Internet Groper，RFC 6835）是排查映射问题最趁手的工具：**它直接向映射系统发一个 Map-Request，并把 Map-Reply 的内容打印出来**——相当于"在命令行里做一次解析"。

**lig 的用法与期望输出**

```
! 1) 查询某个 EID 的映射（从 R2 上问 192.168.6.6）
R2# lig 192.168.6.6
Mapping information for EID '192.168.6.6' from '3.3.3.3' with RTT 12 msecs
192.168.6.6/32, uptime: 00:00:00, expires: 23:59:59, via map-reply, complete
  Locator   Uptime    State  Priority/Weight  Encap-IID
  45.1.1.5  00:00:00  up     1/100            -
! 期望：能看到对端 RLOC 与 priority/weight。若返回 "Natively-Forward" 说明映射系统认为它不是 LISP EID

! 2) 查询本机自己的 EID（self）
R2# lig self all
! 期望：列出本机所有 EID 的映射，用于确认"我的注册在映射系统里是对的"

! 3) 指定实例查询
R2# lig 10.1.1.1 instance-id 1
! 期望：在多实例环境下按 instance-id 查询，避免查错表

! 4) 配合 map-cache 与 database 交叉验证
R2# show ip lisp map-cache
R2# show ip lisp database
! 期望：map-cache 里有对端、database 里有自己；两者一致说明解析与注册都正常
```

> **lig 的三种结果分别意味着什么**
>
> ① **返回完整映射**（带 RLOC 与 priority/weight）→ 映射系统正常，问题在数据面（underlay 路由、ACL、MTU）。
> ② **返回 Negative（Natively-Forward）** → 映射系统里没有这个 EID 的注册，检查对端 ETR 的 `database-mapping`、MS 的 `site eid-prefix`、密钥、underlay 可达性。
> ③ **超时无响应** → Map-Request 没到达 MR 或应答没回来，检查 underlay、ACL（UDP 4342）、`ipv4 itr map-resolver` 配置。

本章小结

1.  控制面四种报文：**Map-Request(1)／Map-Reply(2)／Map-Register(3)／Map-Notify(4)**，外加 **ECM(8)** 用来把 Map-Request 包进数据封装发给 MR。**请求类目的端口 4342，应答类源端口 4342。**
2.  **注册周期 1 分钟，MS 超时 3 分钟，快速注册最快 20 秒一次、最长 5 分钟。**注册带认证数据，密钥由 ETR 与 MS 预共享。
3.  **Map-Reply 由 ETR 直接回给 ITR**（不经过 MS，除非 ETR 请求 proxy Map-Reply）；Map-Reply 里的 `A` 位只有 ETR 能置 1。
4.  **Record TTL 的特殊值**：0 = 立即删除；0xffffffff = 接收方自定。Cisco 默认 1440 分钟。
5.  **Priority 越小越优先，255 = 绝不可用于转发；Weight 只在 Priority 相同时生效，0 = 由 ITR 自己决定分流；R=0 的 RLOC 不得封装。**
6.  **action 码**：0 No-Action、1 Natively-Forward、2 Send-Map-Request、3 Drop、4 策略拒绝、5 认证失败。**Negative Map-Reply 的 TTL：MR 回 15 分钟，MS 回 1 分钟或 15 分钟。**
7.  映射变更传播：等 TTL、SMR、Map-Versioning、LSB、RLOC 探测、Echo-Nonce。**实验里用 `clear ip lisp map-cache` 立刻生效。**
8.  **路由注入攻击**的防御：MS 按站点配 `site` + `eid-prefix` 授权列表、每站点不同密钥、定期核对注册来源。**RFC 9301 明确要求 MS 只接受为该 ETR 配置过的前缀。**

### 本章自测

*先自己作答，再展开看解析。*

#### 问：ETR 向 MS 注册的周期、MS 的超时时间、快速注册的规则分别是什么？

注册间隔**建议 1 分钟**；MS 在 **3 分钟内没收到有效 Map-Register** 就应当超时并删除注册；ETR 重启或映射变更后可以**快速注册，最快 20 秒一次，最长持续 5 分钟**。

**为什么：** RFC 9301 §8.2 还指出：1 分钟的最小注册间隔给"映射数据库条目能多快被更新"设了下限，更快的移动性需要更短的间隔或其他机制。

#### 问：Map-Reply 是谁发给谁的？会经过 MS 吗？

**由 ETR 直接发回给 ITR，正常情况下不经过 MS**。MS 的职责是"告诉 MR 该问哪个 ETR"并转发 Map-Request。

**为什么：** 例外：如果 ETR 在 Map-Register 里置了 `P` 位（proxy Map-Reply），MS 会代它回答，此时 Map-Reply 的 `A` 位必须为 0（因为 MS 不是权威的）。

#### 问：Map-Reply 里的 Record TTL 为 0 和 0xffffffff 分别表示什么？Cisco 默认用多少？

**TTL=0：接收方必须立即从缓存删除该映射**；**TTL=0xffffffff：接收方自行决定缓存多久**。Cisco IOS 默认 1440 分钟（24 小时），可用 `ipv4 etr map-cache-ttl` 调整（范围 60～10080）。

**为什么：** TTL 的单位是**分钟**。

#### 问：priority 与 weight 的语义分别是什么？priority 255 和 weight 0 有什么特殊含义？

**Priority 数值越小越优先**，ITR 选 Priority 最低的 RLOC；**Priority=255 表示该 RLOC 绝不能用于转发**。**Weight 只在多个 RLOC 的 Priority 相同时才生效**，表示相对分流比例；**Weight=0 表示由客户端（ITR）自己决定怎么分流**。

**为什么：** Priority 范围 0～255，Weight 范围 0～100。priority／weight 控制的是**入向流量**——由目的站点的 ETR 写进 Map-Reply，源站点的 ITR 按它选路。

#### 问：Map-Reply 里某个 RLOC 的 R 位为 0 意味着什么？

表示该 RLOC **不可达，ITR／PITR MUST NOT 向它封装**。Map-Reply 里的 RLOC 只在 R=1 时假定可达。

**为什么：** RFC 9300 §9 强调：**可达性不是映射系统提供的信息**，而由数据面算法（RLOC 探测、Echo-Nonce、LSB）决定。

#### 问：action 码 0～5 分别是什么含义？哪些是 RFC 9301 新增的？

0 No-Action（缓存保活、不封装）；1 Natively-Forward（原生转发，不封装也不丢）；2 Send-Map-Request（匹配该条目的报文会触发 Map-Request）；3 Drop/No-Reason（丢包并回 ICMP）；4 Drop/Policy-Denied（策略拒绝）；5 Drop/Auth-Failure（认证失败）。

**为什么：** **4 与 5 是 RFC 9301 新增的**，RFC 6830 只有 0～3。action 码**只在 Locator Count 为 0（即 Negative Map-Reply）时使用**。

#### 问：MR 与 MS 回 Negative Map-Reply 时 TTL 分别是多少？为什么不一样？

**MR 确定 EID 不存在时回 15 分钟**；**MS 回 1 分钟**（当请求匹配已委派但当前无 ETR 注册的更明细前缀）或 **15 分钟**（当匹配未委派部分，说明它不是 LISP EID）。action 码都是 Natively-Forward。

**为什么：** 逻辑：**"本来该有 LISP 站点、只是现在没人注册" → 1 分钟**（很快会有人注册，别缓存太久）；**"这地址根本不是 LISP EID" → 15 分钟**（短期不会变，缓存久点减少查询）。实操含义：新配好站点后对端最多要等 1 分钟才能解析到。

#### 问：映射变更后有哪些传播机制？实验里想立刻生效该用什么命令？

机制：等 TTL 过期、**SMR**（ETR 主动请对端来查）、**Map-Versioning**（LISP 头里带版本号）、**LSB**（传递 RLOC up/down 状态）、**RLOC 探测**、**Echo-Nonce**。

**为什么：** 实验里立刻生效：在 **ITR 侧 `clear ip lisp map-cache`**，下次通信立即重新解析；在 ETR 侧等下一次注册（最多 1 分钟）。

#### 问：带 P 位（probe）的 Map-Request 能不能发给映射系统？

**不能**。RFC 9301 明确：带 probe 位的 Map-Request 是 RLOC 可达性探测，**MUST NOT 发给映射系统**；**MR 或 MS 收到必须丢弃**。

**为什么：** RLOC 探测是 xTR 之间的直接对话（ITR→ETR 的 RLOC），不需要映射系统参与。带 P 位的 Map-Reply 必须回显原 nonce，且每个 EID-Record 的 A 位必须为 1。

#### 问：为什么 MS 必须校验 ETR 注册的 EID 前缀？不校验会怎样？

RFC 9301 §8.2 要求 MS **只接受为该 ETR 配置过的 EID 前缀**。不校验的话，攻击者只要注册"别人的 EID → 自己的 RLOC"，就能劫持全网去往该 EID 的流量——RFC 原文称之为 "trivial EID-Prefix hijacking attacks"。

**为什么：** 防御三件套：按站点配 `site` + `eid-prefix` 授权列表、每站点用不同 `authentication-key`、定期用 `show lisp site` 核对注册来源。

#### 问：为什么 ITR 要把 Map-Request 包在 ECM 里发给 MR？

因为 **MR 的地址必须是 underlay 可路由的 RLOC，且不能需要通过 LISP 解析得到**——否则就是"要先查映射才能查映射"的循环依赖。ECM 把控制报文包进 LISP 数据封装（外层是 RLOC），让它能穿过只认 RLOC 的网络。

**为什么：** RFC 9301 §8.1 还指出：使用 MR 让 ITR 完全不需要了解映射数据库的实现细节，大幅降低 ITR 的复杂度与运行成本。

## 05 实验拓扑与地址规划

> **本章目标**
>
> 把实验拓扑彻底吃透：每台设备、每个接口、每个地址的类型（EID 还是 RLOC）、每个网段的作用。再给出 underlay 路由与站点内部路由的配置，并把课堂上讲的企业私有地址规划补全成可直接查用的表。最后给你一份"开工前检查清单"，确保 underlay 先通。

### 5.1 拓扑与地址空间划分 （课堂笔记 P2、P5、P9）

**图 5-1　完整实验拓扑（含接口与地址）**

```mermaid
flowchart LR
  subgraph SA["Site-A  EID 空间 192.168.x.x"]
    R1["R1<br/>Lo0 192.168.1.1/32<br/>Gi0/0 192.168.12.1/24"]
    R2["R2 xTR<br/>Lo0 192.168.2.2/32<br/>Gi0/0 192.168.12.2/24<br/>Gi0/1 23.1.1.2/24 RLOC"]
    R1 ---|"192.168.12.0/24<br/>EID"| R2
  end
  subgraph NET["underlay  RLOC 空间 23/34/45 网段"]
    R3["R3 MS + MR<br/>Lo0 3.3.3.3/32<br/>Gi0/1 23.1.1.3/24<br/>Gi0/0 34.1.1.3/24"]
    R4["R4<br/>Lo0 4.4.4.4/32<br/>Gi0/0 34.1.1.4/24<br/>Gi0/1 45.1.1.4/24"]
    R3 ---|"34.1.1.0/24"| R4
  end
  subgraph SB["Site-B  EID 空间 192.168.x.x"]
    R5["R5 xTR<br/>Lo0 192.168.5.5/32<br/>Gi0/0 192.168.56.5/24<br/>Gi0/1 45.1.1.5/24 RLOC"]
    R6["R6<br/>Lo0 192.168.6.6/32<br/>Gi0/0 192.168.56.6/24"]
    R5 ---|"192.168.56.0/24<br/>EID"| R6
  end
  R2 ---|"23.1.1.0/24<br/>RLOC"| R3
  R4 ---|"45.1.1.0/24<br/>RLOC"| R5
```

两条实线链路 `23.1.1.0/24`、`34.1.1.0/24`、`45.1.1.0/24` 与 `3.3.3.3`、`4.4.4.4` 构成 **underlay（RLOC 空间）**；`192.168.12.0/24`、`192.168.56.0/24` 与各 Loopback 构成 **两个站点的 EID 空间**。

**表 5-1　地址空间划分**

| 空间 | 网段／地址 | 作用 | 是否必须在 underlay 可路由 |
| --- | --- | --- | --- |
| **underlay（RLOC）** | `23.1.1.0/24` | R2 ↔ R3 链路 | **是** |
| `34.1.1.0/24` | R3 ↔ R4 链路 | **是** |
| `45.1.1.0/24` | R4 ↔ R5 链路 | **是** |
| **underlay Loopback** | `3.3.3.3/32` | R3 的 MS／MR 地址（**所有 xTR 都要能到达它**） | **是** |
| `4.4.4.4/32` | R4 的 Loopback（第 10 章会用作 MR） | **是** |
| **Site-A EID** | `192.168.1.1/32` | R1 Loopback（测试目标） | 否 |
| `192.168.2.2/32` | R2 Loopback（xTR 自身身份） | 否 |
| `192.168.12.0/24` | R1 ↔ R2 链路 | 否 |
| **Site-B EID** | `192.168.5.5/32` | R5 Loopback | 否 |
| `192.168.6.6/32` | R6 Loopback（测试目标） | 否 |
| `192.168.56.0/24` | R5 ↔ R6 链路 | 否 |

> **三条地址规划铁律**
>
> ① **RLOC 必须 underlay 可路由**——xTR 之间封装后的外层目的地址就是 RLOC，不可达就全盘不通。
> ② **EID 不进 underlay 路由表**——这是 LISP 的核心设计。实验里 underlay 的 OSPF 只宣告 `23/34/45` 与 `3.3.3.3`、`4.4.4.4`，**绝不能把 `192.168.x.x` 宣告进去**（宣告了就等于"没有 LISP 也能到"，LISP 就失去意义且会形成环路）。
> ③ **每个站点要注册全部会被对端访问的 EID 前缀**，包括 xTR 自己的 Loopback 与站点内链路网段。

### 5.2 设备角色与接口明细

**表 5-2　六台设备的角色与接口**

| 设备 | 角色 | 内网侧接口（EID） | 外网侧接口（RLOC） | Loopback |
| --- | --- | --- | --- | --- |
| R1 | Site-A 内部路由器（**不跑 LISP**） | Gi0/0 `192.168.12.1/24` | — | Lo0 `192.168.1.1/32` |
| R2 | **xTR（ITR + ETR）** | Gi0/0 `192.168.12.2/24` | Gi0/1 `23.1.1.2/24` | Lo0 `192.168.2.2/32` |
| R3 | **MS + MR** | — | Gi0/1 `23.1.1.3/24`
Gi0/0 `34.1.1.3/24` | Lo0 `3.3.3.3/32` |
| R4 | 纯 underlay 路由器（第 10 章改为 MR） | — | Gi0/0 `34.1.1.4/24`
Gi0/1 `45.1.1.4/24` | Lo0 `4.4.4.4/32` |
| R5 | **xTR（ITR + ETR）**，第 9 章兼 PxTR | Gi0/0 `192.168.56.5/24` | Gi0/1 `45.1.1.5/24` | Lo0 `192.168.5.5/32` |
| R6 | Site-B 内部路由器（**不跑 LISP**） | Gi0/0 `192.168.56.6/24` | — | Lo0 `192.168.6.6/32` |

> **为什么 R1 与 R6 不跑 LISP**
>
> 因为 LISP 的价值在**站点边界**：边界设备负责封装与解封装，站内设备完全无感知。这正是"渐进部署"的体现——**你只需要升级站点边界的设备，站内主机与路由器一行配置都不用改**。R1 与 R6 的存在是为了让你验证"从站内普通路由器发起、穿过 LISP 隧道到达对端站内普通路由器"这条完整路径。

### 5.3 underlay 路由配置 （补全）

课堂笔记没有给出 underlay 的路由配置，但它是一切的前提。推荐用 OSPF（也可以用静态路由，只要 RLOC 之间互相可达）。

**underlay OSPF 配置（R2／R3／R4／R5 的外网侧）**

```
! ===== R2 =====
interface Loopback0
 ip address 192.168.2.2 255.255.255.255
! 注意：Loopback0 是 EID，不要宣告进 underlay 的 OSPF
interface GigabitEthernet0/1
 ip address 23.1.1.2 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 2.2.2.2
 network 23.1.1.0 0.0.0.255 area 0
! 只宣告 RLOC 侧网段；192.168.x.x 绝不宣告

! ===== R3（MS + MR）=====
interface Loopback0
 ip address 3.3.3.3 255.255.255.255
interface GigabitEthernet0/1
 ip address 23.1.1.3 255.255.255.0
interface GigabitEthernet0/0
 ip address 34.1.1.3 255.255.255.0
!
router ospf 1
 router-id 3.3.3.3
 network 23.1.1.0 0.0.0.255 area 0
 network 34.1.1.0 0.0.0.255 area 0
 network 3.3.3.3 0.0.0.0 area 0
! Loopback0 必须宣告：它是 MS/MR 的 RLOC，xTR 要能到达它

! ===== R4 =====
interface Loopback0
 ip address 4.4.4.4 255.255.255.255
interface GigabitEthernet0/0
 ip address 34.1.1.4 255.255.255.0
interface GigabitEthernet0/1
 ip address 45.1.1.4 255.255.255.0
!
router ospf 1
 router-id 4.4.4.4
 network 34.1.1.0 0.0.0.255 area 0
 network 45.1.1.0 0.0.0.255 area 0
 network 4.4.4.4 0.0.0.0 area 0

! ===== R5 =====
interface Loopback0
 ip address 192.168.5.5 255.255.255.255
! 同样是 EID，不宣告
interface GigabitEthernet0/1
 ip address 45.1.1.5 255.255.255.0
!
router ospf 1
 router-id 5.5.5.5
 network 45.1.1.0 0.0.0.255 area 0
```

> **最常见的实验错误：把 EID 宣告进了 underlay**
>
> 如果你在 R2 上写 `network 192.168.12.0 0.0.0.255 area 0`，underlay 就会学到去往 Site-A EID 的路由。结果是：**LISP 还没配，`ping 192.168.1.1` 就能通**——看起来"成功了"，其实 LISP 完全没起作用。**正确的验证方式是：配完 underlay 后，从 R2 `ping 192.168.6.6` 必须不通**（因为对端 EID 不在 underlay 路由表里），配完 LISP 之后才通。

### 5.4 站点内部路由配置 （补全）

站点内部的路由与 LISP 无关，按普通方式配即可。最简单的是静态路由。

**站点内部路由（R1／R2 与 R5／R6）**

```
! ===== Site-A =====
! R1：默认路由指向 R2
interface Loopback0
 ip address 192.168.1.1 255.255.255.255
interface GigabitEthernet0/0
 ip address 192.168.12.1 255.255.255.0
ip route 0.0.0.0 0.0.0.0 192.168.12.2

! R2：去往 R1 Loopback 的路由；以及一条指向 underlay 的默认路由
interface Loopback0
 ip address 192.168.2.2 255.255.255.255
interface GigabitEthernet0/0
 ip address 192.168.12.2 255.255.255.0
ip route 192.168.1.1 255.255.255.255 192.168.12.1
ip route 0.0.0.0 0.0.0.0 23.1.1.3

! ===== Site-B =====
! R6：默认路由指向 R5
interface Loopback0
 ip address 192.168.6.6 255.255.255.255
interface GigabitEthernet0/0
 ip address 192.168.56.6 255.255.255.0
ip route 0.0.0.0 0.0.0.0 192.168.56.5

! R5：去往 R6 Loopback 的路由；以及指向 underlay 的默认路由
interface Loopback0
 ip address 192.168.5.5 255.255.255.255
interface GigabitEthernet0/0
 ip address 192.168.56.5 255.255.255.0
ip route 192.168.6.6 255.255.255.255 192.168.56.6
ip route 0.0.0.0 0.0.0.0 45.1.1.4
```

> **xTR 上为什么必须有一条默认路由**
>
> Cisco 官方文档说得非常清楚：**报文被视为"可以尝试 LISP 封装"的条件是：源地址是 LISP EID，且目的匹配以下三者之一——① 当前 map-cache 条目；② 一条有合法下一跳的默认路由；③ 完全没有路由**。本实验里 xTR 用"指向 underlay 的默认路由"来触发 LISP 处理。**没有默认路由且没有 map-cache 条目时，报文会被丢弃而不是封装**。

### 5.5 企业私有地址规划 （课堂笔记 P19） （补全）

课堂笔记 P19 列出了 RFC 1918 的三块私有地址，并给了一个多站点的地址规划表。下面把私有地址空间补全成可直接查用的表。

**表 5-3　RFC 1918 私有地址空间**

| 地址块 | CIDR | 可用地址数 | 常见用途 |
| --- | --- | --- | --- |
| `10.0.0.0`–`10.255.255.255` | `10.0.0.0/8` | 约 1677 万 | 大型企业内网、数据中心；**最常用作 EID 空间** |
| `172.16.0.0`–`172.31.255.255` | `172.16.0.0/12` | 约 105 万 | 中型企业；**注意只有 172.16～172.31 这 16 个 /16** |
| `192.168.0.0`–`192.168.255.255` | `192.168.0.0/16` | 约 6.5 万 | 家庭与小办公室；**本实验的 EID 空间** |

> **易错点：172.16/12 不是 172.16/16**
>
> `172.16.0.0/12` 覆盖 `172.16.0.0` 到 `172.31.255.255`——**只有 172.16～172.31 这 16 个 B 类网段**。`172.32.0.0` 已经是公网地址了。很多人在 ACL 里写 `172.16.0.0 0.0.255.255` 就以为覆盖了全部私有地址，这是错的（那只是 /16）。

**表 5-4　多站点 EID 地址规划（按课堂笔记 P19 重排）**

| 站点 | EID 地址段 | RLOC 地址段 | 说明 |
| --- | --- | --- | --- |
| Site-1 | `10.1.0.0/16` | `23.1.1.0/24` | 实验中的 Site-A（课堂表里这一行的三列与表头错位，本表按统一三列重排） |
| Site-2 | `10.2.0.0/16` | `34.1.1.0/24` | 中间站点 |
| Site-3 | `10.3.0.0/16` | `45.1.1.0/24` | 实验中的 Site-B |
| 映射系统 | — | `3.3.3.3/32` | MS + MR，不占用 EID 空间 |

> **课堂示例勘误**
>
> 课堂笔记 P19 的地址规划表里，**Site-1 那一行的三列内容与表头不对应**（表头是"站点／EID 段／RLOC 段"，而该行填的顺序与其他站点不一致），容易误读。上表已按统一三列重排。**规划地址时务必保证"每个站点的 EID 段不重叠、RLOC 段可聚合"**——EID 重叠是允许的（第 11 章用 Instance-ID 解决），但会让排错变难。

> **EID 段该不该重叠**
>
> 技术上**允许重叠**（RFC 9300 §8 明确支持用 Instance-ID 隔离重叠地址），但**排错难度会显著上升**。建议：**实验与初期部署尽量让各站点 EID 不重叠**，等完全掌握 Instance-ID 机制后再用重叠地址（第 11、12 章）。

### 5.6 开工前检查清单

**配 LISP 之前必须通过的五项检查**

```
! ① RLOC 到 MS/MR 可达
R2# ping 3.3.3.3 source 23.1.1.2
! 期望：成功。若失败，检查 underlay OSPF/静态路由

! ② 两个站点的 RLOC 之间可达（封装后的外层目的地址）
R2# ping 45.1.1.5 source 23.1.1.2
! 期望：成功。这是数据面封装后的外层路径

! ③ 站点内部可达
R1# ping 192.168.12.2
! 期望：成功。R1 到自己的默认网关 R2

! ④ 对端 EID 现在必须不通（证明 underlay 里没有 EID 路由）
R2# ping 192.168.6.6 source 192.168.2.2
! 期望：失败（Destination host unreachable 或超时）。
! 如果这时就通了，说明 EID 被错误地宣告进了 underlay，LISP 配完也不会生效

! ⑤ xTR 上有指向 underlay 的默认路由
R2# show ip route 0.0.0.0
! 期望：能看到默认路由，next-hop 是 underlay 侧地址
```

> **实验提示：为什么要先做第 ④ 项**
>
> 第 ④ 项是**最容易跳过、也最致命**的一项。如果 underlay 里已经有 EID 路由，你配完 LISP 后会看到"一切正常"，但实际上流量**根本没走 LISP 隧道**——`show ip lisp map-cache` 里可能连条目都没有，或者有条目但报文走的是原生路由。**先确认"配 LISP 之前不通"，才能确认"配完之后的通是 LISP 的功劳"。**

本章小结

1.  拓扑三条链路 `23.1.1.0/24`、`34.1.1.0/24`、`45.1.1.0/24` 加 `3.3.3.3`、`4.4.4.4` 构成 **underlay**；`192.168.x.x` 全是 **EID**。
2.  六台设备的角色：R1／R6 是不跑 LISP 的站内路由器，R2／R5 是 xTR，R3 是 MS+MR，R4 是纯 underlay。
3.  **三条铁律**：RLOC 必须 underlay 可路由、EID 绝不进 underlay、每个站点注册全部会被访问的 EID 前缀。
4.  underlay 用 OSPF 只宣告 RLOC 侧网段与 MS/MR 的 Loopback；**xTR 的 EID Loopback 不能宣告**。
5.  站点内部用静态路由；**xTR 上必须有指向 underlay 的默认路由**——它是"触发 LISP 处理"的三个条件之一。
6.  RFC 1918 三块私有地址：`10.0.0.0/8`、`172.16.0.0/12`（**只有 172.16～172.31**）、`192.168.0.0/16`。
7.  **开工前五项检查**，尤其是第 ④ 项"对端 EID 现在必须不通"——这是验证 LISP 真的起作用的基准线。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：实验里哪些地址是 RLOC、哪些是 EID？判断标准是什么？

RLOC：`23.1.1.0/24`、`34.1.1.0/24`、`45.1.1.0/24` 三个链路网段，以及 `3.3.3.3`、`4.4.4.4` 两个 Loopback。EID：所有 `192.168.x.x`（R1／R2／R5／R6 的 Loopback 与 `192.168.12.0/24`、`192.168.56.0/24`）。

**为什么：** 判断标准：**RLOC 必须 underlay 可路由，出现在外层 IP 头；EID 不进 underlay 路由表，出现在内层 IP 头。**

#### 问：为什么 xTR 的 EID Loopback 不能宣告进 underlay 的 OSPF？

因为 EID 不应该出现在全局路由表里——这是 LISP 的核心设计。如果宣告了，underlay 就有了去往对端 EID 的路由，**报文会走原生转发而不是 LISP 封装**，LISP 实际没起作用，还可能形成环路。

**为什么：** 验证方法：配 LISP **之前**，从 R2 `ping 192.168.6.6` **必须不通**；配完 LISP 之后才通，这才说明是 LISP 的功劳。

#### 问：xTR 上为什么必须有一条指向 underlay 的默认路由？

Cisco 官方文档明确：报文被视为"可以尝试 LISP 封装"的条件是**源地址是 LISP EID，且目的匹配以下三者之一——当前 map-cache 条目、有合法下一跳的默认路由、完全没有路由**。没有默认路由且没有 map-cache 条目时，报文会被丢弃而不是封装。

**为什么：** 本实验用"指向 underlay 的默认路由"来触发 LISP 处理。这也是第 7 章 ITR 转发决策流程的分支之一。

#### 问：`172.16.0.0/12` 覆盖哪些地址？写成 `172.16.0.0 0.0.255.255` 覆盖了吗？

`172.16.0.0/12` 覆盖 `172.16.0.0` 到 `172.31.255.255`，即 **172.16～172.31 共 16 个 /16**。`172.32.0.0` 已经是公网地址。

**为什么：** `172.16.0.0 0.0.255.255`（即 /16）**只覆盖 172.16.0.0 这一个 /16**，远小于 /12。这是 ACL 里很常见的错误。

#### 问：为什么 R1 与 R6 不需要跑 LISP？

因为 LISP 的价值在站点边界：边界设备（xTR）负责封装与解封装，**站内主机与路由器完全无感知**。R1 与 R6 只是用来验证"从站内普通路由器发起、穿过 LISP 隧道到达对端站内普通路由器"的完整路径。

**为什么：** 这正是 LISP"渐进部署、无需 flag day"的体现——只需升级站点边界设备，核心网络与主机零改动。

#### 问：开工前的五项检查是什么？哪一项最容易被跳过但最致命？

① R2 能 `ping 3.3.3.3`（RLOC 到 MS/MR）；② R2 能 `ping 45.1.1.5`（两个站点 RLOC 之间）；③ R1 能 `ping 192.168.12.2`（站点内部）；④ **从 R2 ping 对端 EID 现在必须不通**；⑤ xTR 上有指向 underlay 的默认路由。

**为什么：** **第 ④ 项最容易被跳过但最致命**：如果 underlay 里已经有 EID 路由，配完 LISP 后"看起来一切正常"，但流量根本没走隧道。先确认"配之前不通"，才能确认"配之后通是 LISP 的功劳"。

#### 问：为什么 R3 的 Loopback `3.3.3.3` 必须宣告进 underlay？

因为 `3.3.3.3` 是 **MS／MR 的 RLOC 地址**，所有 xTR 的 Map-Request 与 Map-Register 都发往它。RFC 9301 §8.1 明确：MR 的地址必须是 underlay 可路由的 RLOC，**不能需要通过 LISP 解析得到**，否则会形成"要先查映射才能查映射"的循环依赖。

**为什么：** 同理，xTR 的 RLOC（`23.1.1.2`、`45.1.1.5`）也必须 underlay 可路由，因为它们是封装后的外层地址。

#### 问：EID 段可以重叠吗？实验时有什么建议？

**技术上允许重叠**——RFC 9300 §8 明确支持用 Instance-ID 隔离重叠的 EID 地址空间（多租户、并购后的网络合并）。

**为什么：** 但排错难度显著上升。**建议实验与初期部署尽量让各站点 EID 不重叠**，完全掌握 Instance-ID 机制后再用重叠地址（第 11、12 章的综合实验里 VRF A 与 VRF B 都用了 `10.1.1.0/24`）。

## 06 IPv4 LISP 配置与验证

> **本章目标**
>
> 把 IPv4 LISP 的最小可用配置一次配通：xTR 侧 5 类命令、MS/MR 侧 site 块，逐条讲清含义与易错点；把课堂笔记里的 `locator-set` 写法与 `accept-more-specifics` 的等价关系讲明白；逐行核对课堂示例并点明最容易漏配的 `ipv4 itr`；最后给一整套验证命令与期望输出，以及注册不上／解析不到时的排错路径。

### 6.1 xTR 侧配置：五条命令搞定 （课堂笔记 P6）

**R2（Site-A 的 xTR）完整 LISP 配置**

```
router lisp
 ! ① 本地 EID 数据库：我要注册什么、我用哪个 RLOC
 database-mapping 192.168.1.1/32  23.1.1.2 priority 1 weight 100
 database-mapping 192.168.2.2/32  23.1.1.2 priority 1 weight 100
 database-mapping 192.168.12.0/24 23.1.1.2 priority 1 weight 100
 ! ② 开启 ETR（解封装 + 向 MS 注册）
 ipv4 etr
 ! ③ 告诉 ETR：向哪个 MS 注册、用什么密钥
 ipv4 etr map-server 3.3.3.3 key 0 cisco
 ! ④ 开启 ITR（封装）——与 ⑤ 是两条独立命令，见 6.5 节
 ipv4 itr
 ! ⑤ 告诉 ITR：解析请求发给哪个 MR
 ipv4 itr map-resolver 3.3.3.3
```

**表 6-1　xTR 五类命令逐条解释**

| 命令 | 作用 | 不配会怎样 | 易错点 |
| --- | --- | --- | --- |
| `database-mapping <EID前缀> <RLOC> priority <p> weight <w>` | 在本地 Database 里定义"我负责这个 EID 前缀、用这个 RLOC、优先级与权重是多少" | MS 上看不到本站点注册；对端查不到映射 | **RLOC 必须是 underlay 可路由地址**，不能填 EID；`priority` 范围 0～255、`weight` 范围 0～100 |
| `ipv4 etr` | 开启 ETR 功能：解封装收到的 LISP 包 + 向 MS 发送 Map-Register | 对端发来的包无法解封装；MS 上没有注册 | 与 `ipv4 itr` 是**两条独立命令**，互不替代 |
| `ipv4 etr map-server <MS地址> key <类型> <密钥>` | 指定注册目标 MS 与认证密钥 | 不知道往哪注册；密钥不对会被 MS 拒绝 | **密钥必须与 MS 上对应 site 的 `authentication-key` 完全一致**；`key 0` 明文、`key 6` 加密、`key 7` 混淆 |
| `ipv4 itr` | 开启 ITR 功能：对去往 Map-Cache 命中条目的包做封装 | **本站点发出的包不会被封装**（只能收不能发） | **只配 `ipv4 itr map-resolver` 不会开启 ITR**——课堂示例就踩了这个坑 |
| `ipv4 itr map-resolver <MR地址>` | 指定解析请求的目标 MR | Map-Cache 未命中时无处发 Map-Request，首次通信永远不通 | MR 地址必须是 **underlay 可路由的 RLOC**，不能是需要 LISP 解析的 EID |

> **database-mapping 的另一种写法**
>
> 官方命令参考给了两种形式：
> · `database-mapping <EID前缀> <RLOC地址> priority <p> weight <w>`（直接写地址，本实验用这种）；
> · `database-mapping <EID前缀> ipv4-interface <接口名> priority <p> weight <w>`（**用接口名取 RLOC，适合 RLOC 由 DHCP 动态获得的场景**）。
> 另外还有 `auto-discover-rlocs` 形式，用于站点内有多台 xTR 且各自只配了自己的 RLOC 时，让 ETR 自动发现同站点其他 xTR 的 RLOC。

### 6.2 locator-set：多 RLOC 时更清爽的写法 （课堂笔记 P16）

当一个站点有多个 RLOC（多归属）时，给每个 `database-mapping` 都重复写 RLOC 与 priority／weight 很啰嗦。**locator-set 让你先定义一组 RLOC，再在 database-mapping 里引用它**：

**locator-set 的定义与引用**

```
router lisp
 ! 定义一个 locator-set：名字自取，成员是 RLOC + priority + weight
 locator-set A
  23.1.1.2 priority 1 weight 50
  34.1.1.2 priority 1 weight 50
  exit
 ! 引用 locator-set：不再写 RLOC 与 priority/weight
 database-mapping 192.168.1.1/32  locator-set A
 database-mapping 192.168.2.2/32  locator-set A
 database-mapping 192.168.12.0/24 locator-set A
 ipv4 itr
 ipv4 etr
 ipv4 itr map-resolver 3.3.3.3
 ipv4 etr map-server 3.3.3.3 key 0 cisco
```

**表 6-2　两种写法的对比**

| 维度 | 直接写 RLOC | 用 locator-set |
| --- | --- | --- |
| 适用场景 | 单 RLOC 或 RLOC 很少 | **多 RLOC / 多 EID 前缀共用同一组 RLOC** |
| 改动成本 | 每条 database-mapping 都要改 | **只改 locator-set 一处** |
| 可读性 | 重复多 | 清晰，尤其多归属时 |
| priority／weight | 写在每条 database-mapping 后 | 写在 locator-set 的成员行 |

> **课堂笔记 P16 的 IPv6 写法有个坑**
>
> 课堂示例在 locator-set B 里写 `2001:CC1E::2 priority 1 weight 100`，但 **IPv6 locator-set 里的 RLOC 地址不要写成与 EID 前缀相同的地址**——IPv6 的 RLOC 应该是 xTR 外网口的全局地址。第 8 章会专门讲 IPv6 locator-set 的写法。**本节的 IPv4 写法不受影响。**

### 6.3 MS／MR 侧配置：site 块是核心 （课堂笔记 P6）

**R3（MS + MR）完整 LISP 配置**

```
router lisp
 ! 站点 A：授权哪些 EID 前缀、用什么密钥
 site Site-A
  authentication-key 0 cisco
  eid-prefix 192.168.1.1/32
  eid-prefix 192.168.2.2/32
  eid-prefix 192.168.12.0/24
  exit
 ! 站点 B
 site Site-B
  authentication-key 0 cisco
  eid-prefix 192.168.5.5/32
  eid-prefix 192.168.6.6/32
  eid-prefix 192.168.56.0/24
  exit
 ! 开启 MS 与 MR
 ipv4 map-server
 ipv4 map-resolver
```

**表 6-3　MS 侧命令逐条解释**

| 命令 | 作用 | 不配会怎样 |
| --- | --- | --- |
| `site <名字>` | 定义一个站点，进入 site 配置模式 | 无法授权任何 EID 前缀，ETR 注册会被拒 |
| `authentication-key {0|6|7} <密钥>` | 该站点注册时的认证密钥（**SHA-1 HMAC**） | 与 ETR 不一致时注册被拒 |
| `eid-prefix <前缀>` | **授权该站点可以注册哪些 EID 前缀** | ETR 注册的前缀不在列表里 → 被拒 |
| `ipv4 map-server` | 开启 MS：接收 Map-Register、转发 Map-Request | 无法接收注册与转发请求 |
| `ipv4 map-resolver` | 开启 MR：接收 ITR 的 Map-Request | ITR 的解析请求无人应答 |

> **site 块是 LISP 的安全边界**
>
> RFC 9301 §8.2 明确要求：**MS 只接受为该 ETR 配置过的 EID 前缀**，否则映射系统会暴露在最简单的 EID 前缀劫持攻击之下（见 4.9 节）。所以：**每个站点一个 site、每个 site 只列自己的 EID 前缀、每个 site 用不同的密钥**——这三件事是安全基线。

### 6.4 accept-more-specifics：等价于 `le 32` （课堂笔记 P10） （补全）

课堂笔记 P10 记了一个对照关系：**`accept-more-specifics` 等价于 `le 32`（IPv4）／`le 128`（IPv6）**。它解决什么问题？

假设 MS 上给 Site-A 授权的是 `192.168.12.0/24`，而 R2 想注册更明细的 `192.168.12.0/25` 或某个 `/32`。**默认情况下 MS 会拒绝**（因为明细前缀不在授权列表里）。加上 `accept-more-specifics` 后，**MS 允许该站点注册授权前缀的任意更明细子网**。

**accept-more-specifics 与 le 32 的等价写法**

```
router lisp
 site Site-A
  authentication-key 0 cisco
  ! 写法一：accept-more-specifics（语义直观）
  eid-prefix 192.168.12.0/24 accept-more-specifics
  ! 写法二：le 32（路由策略里的老写法，含义相同）
  eid-prefix 192.168.12.0/24 le 32
  exit
! IPv6 场景对应 le 128
 site Site-A-v6
  authentication-key 0 cisco
  eid-prefix 2001:CC1E::/32 accept-more-specifics
  ! 等价于 eid-prefix 2001:CC1E::/32 le 128
  exit
```

**表 6-4　三种授权范围的对比**

| 写法 | 允许注册的范围 | 适用场景 | 风险 |
| --- | --- | --- | --- |
| `eid-prefix 192.168.12.0/24` | **只允许这个 /24 本身** | 站点 EID 前缀固定、不做明细划分 | 最安全 |
| `eid-prefix 192.168.12.0/24 accept-more-specifics`
（等价 `le 32`） | 该 /24 **及其任意更明细子网**（/25～/32） | 站点内部会做明细划分、需要注册 `/32` 主机路由 | 该站点可以注册该 /24 内的任意地址，**粒度较粗** |
| `eid-prefix 192.168.12.0/24 le 28` | 只允许掩码长度 ≤28 的更明细子网 | **想限制最细粒度**（例如不允许注册 /32） | 安全性介于两者之间 |

> **什么时候必须用 accept-more-specifics**
>
> ① 站点内 EID 划分不固定、需要按需注册明细；② 使用 `route-import database` 从 RIB 导入 EID（第 10 章），导入的前缀可能比授权前缀更明细；③ 多 xTR 站点里各 xTR 只注册自己负责的那部分明细。
> **不需要的场景就别加**——授权范围越宽，被劫持的面越大。

### 6.5 逐行核对课堂示例：R2 的四类开关一条不少 （课堂笔记 P6） （补全）

> **课堂笔记 P6 原文（R2）**
>
> `router lisp` → 三条 `database-mapping`（`192.168.1.1/32`、`192.168.2.2/32`、`192.168.12.0/24` → `23.1.1.2 priority 1 weight 50`）→ `ipv4 itr map-resolver 3.3.3.3` → `ipv4 itr` → `ipv4 etr map-server 3.3.3.3 key Wolf1234` → `ipv4 etr`。

> **核对结论**
>
> 这份配置**完整且正确**：**ITR 与 ETR 都开了**，解析目标（MR）与注册目标（MS）都指向 R3，密钥与 R3 上 `site A` 的 `authentication-key` 一致。**只有一处写法差异**：课堂示例把密钥写成 `key Wolf1234`（不带密钥类型），本笔记统一写成 `key 0 cisco`。**不同 IOS／IOS-XE 版本对"是否要写密钥类型 0／6／7"的要求不完全一致**，实验时以设备 `?` 补全为准；**关键是 ETR 侧与 MS 侧的密钥字符串必须完全一致**。

> **真正高频的漏配：只写 ipv4 itr map-resolver**
>
> 初学者最常犯的错是**以为配了 `ipv4 itr map-resolver` 就等于开启了 ITR**。这两条是独立命令：前者只告诉设备"解析请求发给谁"，后者才真正打开封装功能。
> 如果只配前者，设备**只是 ETR 不是 ITR**：能向 MS 注册、能解封装对端发来的包（本站点能被访问），但**不会封装本站点发出的包**（本站点访问不了对端）。**典型特征是单向通**：对端能 ping 通本站点，本站点 ping 不通对端。

> **怎么快速判断"ITR 没开"**
>
> 在 R2 上执行 `show ip lisp`（或 `show lisp`），看输出里的 **ITR / ETR 状态**。如果只看到 ETR enabled、看不到 ITR enabled，就是漏配了。
> 另一个现象：`show ip lisp map-cache` 里**始终没有对端条目**（因为根本没发过 Map-Request），且从 R1 `ping 192.168.6.6` 永远不通——但从 R6 `ping 192.168.1.1` 却是通的（**单向通**是 ITR 没开的典型特征）。

### 6.6 R5（Site-B 的 xTR）配置

**R5 完整 LISP 配置（与 R2 对称）**

```
router lisp
 database-mapping 192.168.5.5/32  45.1.1.5 priority 1 weight 100
 database-mapping 192.168.6.6/32  45.1.1.5 priority 1 weight 100
 database-mapping 192.168.56.0/24 45.1.1.5 priority 1 weight 100
 ipv4 itr
 ipv4 etr
 ipv4 itr map-resolver 3.3.3.3
 ipv4 etr map-server 3.3.3.3 key 0 cisco
```

> **两个站点的配置完全对称**
>
> 唯一的差别是 **EID 前缀与 RLOC 地址**。这就是 LISP 部署的可复制性：**每新增一个站点，只需要"照抄一遍、改两组地址"**。也正因为如此，LISP 站点可以做成模板化配置（自动化运维的基础）。

### 6.7 验证：七条命令与期望输出

**IPv4 LISP 验证命令与期望结果**

```
! ① 确认本机 LISP 角色已开启
R2# show ip lisp
  ITR enabled
  ETR enabled
  Map-Resolver configured: 3.3.3.3
  Map-Server configured: 3.3.3.3
! 期望：ITR 与 ETR 都显示 enabled；MR/MS 地址正确

! ② 确认本地 Database（我要注册什么）
R2# show ip lisp database
LISP EID-to-RLOC Mapping Database for EID-table default (IID 0), 3 entries

192.168.1.1/32, local
  Locator   Priority/Weight  State  Create/Last-Reg
  23.1.1.2  1/100            up     00:10:12/00:00:21
192.168.2.2/32, local
  Locator   Priority/Weight  State  Create/Last-Reg
  23.1.1.2  1/100            up     00:10:12/00:00:21
192.168.12.0/24, local
  Locator   Priority/Weight  State  Create/Last-Reg
  23.1.1.2  1/100            up     00:10:12/00:00:21
! 期望：三个前缀都在，State 为 up，Last-Reg 在 1 分钟内刷新

! ③ 在 MS 上确认注册到了
R3# show lisp site
LISP Site Registration Information
Site Name      Last Register   Who Registered      EID Prefix
Site-A         00:00:21 ago    23.1.1.2            192.168.1.1/32
Site-A         00:00:21 ago    23.1.1.2            192.168.2.2/32
Site-A         00:00:21 ago    23.1.1.2            192.168.12.0/24
Site-B         00:00:33 ago    45.1.1.5            192.168.5.5/32
Site-B         00:00:33 ago    45.1.1.5            192.168.6.6/32
Site-B         00:00:33 ago    45.1.1.5            192.168.56.0/24
! 期望：两个站点的六个前缀都在，Who Registered 是各自 xTR 的 RLOC，
! Last Register 在 1 分钟内（证明保活正常）

! ④ 在 MS 上看某个前缀的详细注册信息
R3# show lisp site Site-A
! 期望：能看到该站点的 EID 前缀列表、注册来源、认证状态

! ⑤ 触发一次解析（从 R1 ping R6）后，在 ITR 上看 Map-Cache
R2# show ip lisp map-cache
LISP IPv4 Mapping Cache for EID-table default (IID 0), 1 entries

192.168.6.6/32, uptime: 00:03:21, expires: 23:56:38, via map-reply, complete
  Producer: map-reply
  Locator   Uptime    State  Priority/Weight  Encap-IID
  45.1.1.5  00:03:21  up     1/100            -
! 期望：能看到对端 EID → 45.1.1.5 的映射，Producer 为 map-reply（动态学到），
! expires 接近 24 小时（默认 TTL 1440 分钟）

! ⑥ 用 lig 直接问映射系统
R2# lig 192.168.6.6
! 期望：返回 45.1.1.5 的完整映射

! ⑦ 端到端验证
R1# ping 192.168.6.6 source 192.168.1.1
! 期望：成功。第一次可能有 1 个包超时（等 Map-Reply），后续全部通
```

**表 6-5　验证命令速查：看什么、期望什么**

| 命令 | 在哪台设备上执行 | 看什么 | 正常标志 |
| --- | --- | --- | --- |
| `show ip lisp` | xTR／MS／MR | 角色开关状态 | ITR／ETR enabled；MR／MS 地址正确 |
| `show ip lisp database` | ETR | 本地要注册的映射 | 前缀齐全、State up、Last-Reg 持续刷新 |
| `show lisp site` | MS | 收到的注册 | 两个站点六个前缀都在，Who Registered 是 xTR 的 RLOC |
| `show ip lisp map-cache` | ITR | 学到的对端映射 | 有对端 EID 条目，Producer map-reply，State up |
| `lig <EID>` | 任意 LISP 设备 | 直接查询映射系统 | 返回完整映射；Negative 说明注册有问题 |
| `show ip lisp forwarding eid remote <EID>` | ITR | 转发表项 | 能看到封装用的外层地址（不同版本命令可能不同，以 `?` 为准） |
| `show ip cef <EID>` | ITR | CEF 条目 | 能看到 LISP 封装相关的转发表项 |

> **命令形式随版本变化**
>
> Cisco IOS、IOS-XE、NX-OS、IOS-XR 的 LISP 命令形式不完全一致：
> · IOS 经典：`show ip lisp map-cache`、`show ip lisp database`；
> · 新版 IOS-XE：可能是 `show lisp instance-id 0 ipv4 map-cache`、`show lisp instance-id 0 ipv4 database`；
> · NX-OS：`show ip lisp map-cache vrf <名字>`。
> **实验时先用 `show lisp ?` 或 `show ip lisp ?` 看看你的版本支持哪种形式**，不要照抄本文命令。

### 6.8 排错：注册不上与解析不到

**表 6-6　常见故障与排查路径**

| 现象 | 最可能的原因 | 验证命令 | 修复 |
| --- | --- | --- | --- |
| MS 上 `show lisp site` 看不到本站点 | underlay 不通（ETR 到不了 MS） | `ping 3.3.3.3 source 45.1.1.5` | 修 underlay 路由 |
| 没配 `ipv4 etr` 或 `ipv4 etr map-server` | `show ip lisp` | 补上两条命令 |
| 密钥不一致 | 比对 ETR 的 `key` 与 MS 的 `authentication-key` | 改成同一个 |
| 注册的前缀不在 MS 的 `site eid-prefix` 列表里 | `show lisp site <名字>` | 补 `eid-prefix`，或加 `accept-more-specifics` |
| ITR 的 Map-Cache 里没有对端条目 | 没配 `ipv4 itr`（**课堂示例的坑**） | `show ip lisp` 看 ITR 状态 | 补 `ipv4 itr` |
| 没配 `ipv4 itr map-resolver` 或地址错 | `show ip lisp` | 改成正确的 MR RLOC |
| 源地址不是本地 EID（源检查失败） | 检查源地址是否在 `database-mapping` 覆盖范围内 | 补 database-mapping，或换源地址 |
| `lig` 返回 Negative | 对端没注册 / MS 没授权该前缀 | 在 MS 上 `show lisp site` | 补对端配置 |
| `lig` 超时无响应 | Map-Request 到不了 MR，或 ACL 拦了 UDP 4342 | 抓包看 4342 | 放通 UDP 4342；修 underlay |
| Map-Cache 有条目但 ping 不通 | 数据面问题：underlay 路由、MTU、ACL | 抓包看 UDP 4341；`ping` 加 `size` 测试 MTU | 见 2.6 节与第 13 章 |
| 单向通（对端能访问我、我访问不了对端） | 我的 ITR 没开，或我的源检查失败 | `show ip lisp` | 补 `ipv4 itr`；确认源 EID 已注册 |

> **排错顺序建议**
>
> 按**"先注册、后解析、再数据面"**的顺序排查：
> ① **注册**：在 ETR 上 `show ip lisp database` → 在 MS 上 `show lisp site`。这两步通了，说明控制面"写入"正常。
> ② **解析**：在 ITR 上 `lig <对端EID>` → `show ip lisp map-cache`。这两步通了，说明控制面"读取"正常。
> ③ **数据面**：抓包看 UDP 4341、检查 underlay 路由与 MTU。
> **这个顺序能避免把数据面问题误判成映射系统问题。**

本章小结

1.  xTR 五类命令：`database-mapping`（本地映射）、`ipv4 etr`（开 ETR）、`ipv4 etr map-server`（注册目标+密钥）、`ipv4 itr`（开 ITR）、`ipv4 itr map-resolver`（解析目标）。
2.  **`ipv4 itr` 与 `ipv4 itr map-resolver` 是两条命令**，只配后者不会成为 ITR（现象：单向通）。课堂示例 R2 的四类开关齐全，可直接照抄。
3.  多 RLOC 时用 **locator-set** 定义一组 RLOC 再引用，改动只改一处。
4.  MS 侧核心是 **site 块**：`authentication-key` + `eid-prefix` 授权列表；最后 `ipv4 map-server` + `ipv4 map-resolver`。
5.  **`accept-more-specifics` 等价于 `le 32`（IPv4）／`le 128`（IPv6）**：允许注册授权前缀的更明细子网。
6.  验证七条命令：`show ip lisp`、`show ip lisp database`、`show lisp site`、`show lisp site <名字>`、`show ip lisp map-cache`、`lig`、端到端 `ping`。
7.  排错顺序：**先注册（database → site）、后解析（lig → map-cache）、再数据面（抓包 4341 / MTU / underlay）**。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：xTR 侧要配哪五类命令？每条不配会怎样？

① `database-mapping`（本地映射，不配则 MS 上没有注册）；② `ipv4 etr`（不配则不能解封装、不能注册）；③ `ipv4 etr map-server <MS> key <类型> <密钥>`（不配则不知往哪注册、密钥错会被拒）；④ `ipv4 itr`（**不配则本站点发出的包不会被封装**）；⑤ `ipv4 itr map-resolver <MR>`（不配则缓存未命中时无处发 Map-Request）。

**为什么：** 注意 ④ 与 ⑤ 是两条独立命令，⑤ 不会隐含开启 ④。

#### 问：如果只配了 `ipv4 itr map-resolver` 而漏了 `ipv4 itr`，会出现什么现象？

设备**只是 ETR 不是 ITR**：能向 MS 注册、能解封装对端发来的包（本站点能被访问），但**不会封装本站点发出的包**（本站点访问不了对端）。

**为什么：** 典型特征是**单向通**：对端能 ping 通本站点，本站点 ping 不通对端；且该设备的 `show ip lisp map-cache` 里始终没有对端条目（因为从没发过 Map-Request）。用 `show ip lisp` 看 ITR 是否 enabled 即可确认。

#### 问：`accept-more-specifics` 解决什么问题？它等价于什么写法？

它让 MS **允许该站点注册授权前缀的任意更明细子网**。等价写法是 `eid-prefix <前缀> le 32`（IPv4）／`le 128`（IPv6）。

**为什么：** 默认情况下 MS 只接受授权列表里**完全相同**的前缀，ETR 注册更明细的子网会被拒。授权范围越宽，被劫持的面越大，不需要就别加。

#### 问：locator-set 相比直接写 RLOC 有什么优势？

多 RLOC／多 EID 前缀共用同一组 RLOC 时，**把 RLOC 与 priority／weight 定义一次、引用多处**，改动只需改一处，可读性也更好。

**为什么：** 单 RLOC 场景直接写 `database-mapping <EID> <RLOC> priority p weight w` 更简洁。

#### 问：MS 上为什么要给每个站点配不同的 `authentication-key`？

因为 `authentication-key` 是 Map-Register 的认证密钥（SHA-1 HMAC）。**每个站点用不同密钥**，可以防止某个站点的密钥泄露后被用来冒充其他站点注册 EID（EID 前缀劫持）。

**为什么：** 配合 `site` 里的 `eid-prefix` 授权列表，构成 RFC 9301 §8.2 要求的"MS 只接受为该 ETR 配置过的前缀"的安全基线。

#### 问：`show lisp site` 里 `Who Registered` 与 `Last Register` 分别告诉我们什么？

`Who Registered` 是**注册来源的 RLOC 地址**（即哪个 ETR 注册的）；`Last Register` 是**距上次注册过了多久**。

**为什么：** 正常情况下 Last Register 应在 **1 分钟内**持续刷新（注册周期 1 分钟）。如果它一直增长到 3 分钟，说明保活断了，MS 会超时删除注册。`Who Registered` 出现陌生 RLOC 要立即排查（可能是劫持）。

#### 问：Map-Cache 条目里的 `Producer: map-reply` 与 `expires` 分别说明什么？

`Producer: map-reply` 表示这条映射是**从 Map-Reply 动态学到**的（而不是静态 `map-cache` 或 `route-import map-cache` 导入的）。`expires` 是**剩余缓存时间**，默认约 24 小时（TTL 1440 分钟）。

**为什么：** 其他常见的 Producer 值包括 static（静态 map-cache）与 route-import（从 RIB 导入）。看到 map-reply 说明控制面解析正常。

#### 问：排错时为什么建议"先注册、后解析、再数据面"？

因为这个顺序能**把控制面与数据面问题分开**：① 注册（ETR 的 database → MS 的 site）通了说明控制面"写入"正常；② 解析（lig → map-cache）通了说明控制面"读取"正常；③ 剩下才是数据面（抓包 4341、underlay 路由、MTU）。

**为什么：** 如果不按顺序，最容易犯的错是"数据面不通就怀疑映射系统"，结果在 MS 上折腾半天，实际是 underlay 路由或 MTU 问题。

#### 问：为什么第一次 ping 常常有 1 个包超时？

因为第一次访问某个 EID 时 Map-Cache 未命中，ITR 要**发 Map-Request 并等待 Map-Reply**，这段时间里最早的几个包被丢弃或进入"等待"状态。拿到映射后后续报文直接封装转发，不再查询。

**为什么：** RFC 9301 还规定：Map-Request 重传 10 次未收到应答后必须等待 30 秒。所以映射系统不可达时，首次通信会明显卡顿。

## 07 ITR 转发决策流程逐分支解读

> **本章目标**
>
> 把 Cisco Live 那张"ITR 转发决策流程图"逐个分支拆开：什么条件下封装、什么条件下原生转发、什么条件下丢包、什么条件下发 Map-Request。再解释图上三条 NOTES 的真实含义——尤其是"为什么永远不会出现 map-cache miss"这条，它是理解 LISP 转发行为的关键。最后把 ITR 与 PITR 的决策差异用文字版说清楚。

### 7.1 决策流程图 （课堂笔记 P7）

**图 7-1　ITR 转发决策流程（按课堂笔记 P7 的 Cisco Live 流程图重排）**

```mermaid
flowchart TD
  A["报文从站内接口进入 ITR"] --> B{"源检查<br/>源地址是否属于本地 EID 前缀"}
  B -- "否" --> C["PITR 不做源检查 可继续<br/>普通 ITR 丢弃该包"]
  B -- "是" --> D{"查 map-cache<br/>目的 EID 是否命中"}
  D -- "命中" --> E{"条目的 action 是什么"}
  E -- "fwd-encap 封装" --> F["按 priority weight 选 RLOC<br/>封装后送出"]
  E -- "send-map-request" --> G["发 Map-Request<br/>报文丢弃或等待"]
  E -- "forward-native 原生转发" --> H{"是否配置了 use-petr"}
  H -- "是" --> I["封装给 PETR<br/>由 PETR 代为解封装"]
  H -- "否" --> J["按普通路由原生转发<br/>不封装"]
  E -- "drop 丢弃" --> K["丢包<br/>并回 ICMP"]
  D -- "未命中" --> L{"路由表里有什么"}
  L -- "有默认路由且下一跳合法" --> G
  L -- "完全没有路由" --> G
  L -- "有明细路由" --> J
  G --> M["收到 Map-Reply 后写入 map-cache<br/>后续报文走 E 分支"]
```

三条 NOTES 的位置：① D 分支"未命中"其实几乎不会发生（见 7.3 节）；② B 分支的源检查只对普通 ITR 生效，**PITR 不做**；③ H 分支的 use-petr 决定了 forward-native 的包是"封装给 PETR"还是"直接原生转发"。

### 7.2 逐分支解读

**表 7-1　决策流程的每个分支**

| 分支 | 条件 | 行为 | 为什么这样设计 |
| --- | --- | --- | --- |
| **源检查** | 源地址是否属于本地 `database-mapping` 覆盖的 EID 前缀 | 普通 ITR：**不满足就丢包**；PITR：**不做这个检查** | 防止站外设备冒充站内 EID 借隧道发包。Cisco 官方文档明确：**Proxy xTR 不做源检查**，因为它代理的是非 LISP 站点 |
| **Map-Cache 命中** | 目的 EID 最长前缀匹配到一条 Map-Cache 条目 | 按条目的 **action** 决定行为（见表 7-2） | Map-Cache 是 ITR 封装决策的唯一依据 |
| **Map-Cache 未命中** | 没有任何条目匹配目的 EID | 查路由表：**有默认路由且下一跳合法**或**完全没有路由** → 触发 Map-Request；**有明细路由** → 原生转发 | Cisco 官方文档的原话：报文被视为"可以尝试 LISP 封装"的条件是**源是 LISP EID 且目的匹配三者之一——当前 map-cache 条目、有合法下一跳的默认路由、完全没有路由** |
| **action = fwd-encap** | 正常映射条目 | 按 priority／weight 选 RLOC，**封装** | 标准的 LISP 转发路径 |
| **action = send-map-request** | 条目被标记为"需要解析" | **发 Map-Request**，当前报文丢弃（或进入等待队列） | 第一次访问某个 EID 时的正常路径 |
| **action = forward-native** | 映射系统明确告知"这不是 LISP EID"（Negative Map-Reply，action 码 1） | 若配了 `ipv4 use-petr` → **封装给 PETR**；否则**按普通路由原生转发** | 见 7.6 节 |
| **action = drop** | 策略拒绝或认证失败 | **丢包并回 ICMP** | 对应 action 码 3／4／5 |

**表 7-2　Map-Cache 的 action 与转发行为对应表**

| action（RFC 9301 码值） | ITR 行为 | 典型来源 |
| --- | --- | --- |
| **No-Action（0）** | 缓存保活，**不封装也不丢** | 少见 |
| **Natively-Forward（1）** | 原生转发；配了 use-petr 则封装给 PETR | Negative Map-Reply（MR 回 15 分钟 TTL；MS 回 1 或 15 分钟） |
| **Send-Map-Request（2）** | 触发 Map-Request | 默认路由自动安装的条目；或 Negative Map-Reply 要求继续解析 |
| **Drop（3）** | 丢包并回 ICMP | 策略拒绝 |
| **Drop/Policy-Denied（4）** | 丢包 | xTR 或映射系统策略拒绝该 EID 的 Map-Request |
| **Drop/Auth-Failure（5）** | 丢包 | Map-Request 认证校验失败 |

> **Cisco 设备上 action 的显示名称**
>
> 在 `show ip lisp map-cache` 的输出里，你通常会看到 `complete`、`forward-native`、`send-map-request`、`drop` 这类词，它们与 RFC 的 action 码一一对应。**看到 `forward-native` 就说明这个目的地址不在 LISP 里**，报文会走原生路由（或 PETR）。

### 7.3 三条 NOTES 详解 （课堂笔记 P7） （补全）

#### NOTE 1：为什么永远不会出现 map-cache miss

课堂笔记 P7 的流程图上有一条 NOTE：**LISP 的路由表功能会自动安装一条 action 为 send-map-request 的默认条目**。这句话是理解整张图的关键。

> **含义解读**
>
> 设备启动 LISP 后，会在 Map-Cache 里**自动生成一条覆盖所有地址的默认条目**（`0.0.0.0/0`），其 action 是 **send-map-request**。因此：
> · **任何目的地址都必然"命中"Map-Cache**——命中的是这条默认条目；
> · 未命中这种情况**在实现上几乎不会发生**，流程图上画"未命中"分支只是为了说明逻辑完整性；
> · 实际效果是：**第一次访问任何新 EID 都会自动触发一次 Map-Request**，不需要管理员手工配置任何东西。

> **这条 NOTE 带来的副作用**
>
> 因为默认条目是 send-map-request，**如果映射系统不可达（MR 不通、ACL 拦了 4342），ITR 会不断重试解析**（RFC 9301：重传 10 次后等待 30 秒），表现为**去往所有新地址都卡顿**。所以**"能 ping 通网关、但访问对端站点一直超时"要想到解析路径**，而不是只怀疑数据面。

#### NOTE 2：源检查只对普通 ITR 生效

第二条 NOTE 指出：**ITR 在把流量送上 LISP 之前会做源检查，确保源地址是本地 EID（database mapping 覆盖范围内）；而 Proxy xTR 不做源检查**。

**表 7-3　源检查的三种后果**

| 设备 | 源地址不是本地 EID 时 | 实操含义 |
| --- | --- | --- |
| 普通 ITR | **丢包**（不封装） | xTR 上必须配置覆盖源地址的 `database-mapping`；**xTR 自己发起的流量也要有对应的 database-mapping**（这就是 xTR Loopback 必须注册的原因之一） |
| PITR | **照常封装** | 它代理的是非 LISP 站点，源地址本来就不是本地 EID |
| Cisco 官方文档的补充 | 如果 xTR 同时是首跳路由器或 RP，PIM register／register-stop 消息由路由器自身发出 | 这些消息要通过 LISP 转发，**必须来自被 database-mapping 覆盖的接口**（Loopback 或其他 connected 接口都可以） |

#### NOTE 3：forward-native 与 use-petr

第三条 NOTE 指向 `use-petr`：**当 Map-Cache 条目的 action 是 forward-native 时，如果配置了 `ipv4 use-petr <PETR的RLOC>`，ITR 会把包封装给 PETR，由 PETR 代为解封装后送到非 LISP 站点；否则按普通路由原生转发。**

> **为什么需要 PETR**
>
> 设想 LISP 站点 A 要访问一个非 LISP 站点 X。正常情况下 ITR 会**原生转发**（因为 X 不在 LISP 里）。但如果 A 的出口链路只通 LISP underlay、**没有普通 Internet 路由**，原生转发就走不通。这时让 ITR 把包**封装给 PETR**，由 PETR（有 Internet 路由）解封装后送出，问题就解决了。**PETR 的本质是"替 LISP 站点访问非 LISP 世界"。**

### 7.4 文字版决策：ITR 与 PITR 的区别 （课堂笔记 P14）

**表 7-4　ITR 与 PITR 的决策对比（课堂笔记 P14 的文字版整理）**

| 维度 | 情况一：普通 ITR | 情况二：PITR |
| --- | --- | --- |
| 报文从哪来 | 本站点内部（源是本地 EID） | **非 LISP 站点**（源不是本地 EID） |
| 源检查 | **做**：源必须是本地 EID | **不做** |
| 怎么知道目的该封装 | Map-Cache 命中（或默认 send-map-request 条目） | 靠 `ipv4 route-import map-cache` 把"去往 LISP 站点的路由"导入 Map-Cache（action send-map-request） |
| 封装时的外层源地址 | ITR 自己的 RLOC（由 Map-Cache 选出的那个） | **`ipv4 proxy-itr <本机RLOC>` 里指定的那个地址** |
| 目的不是 LISP EID 时 | 原生转发，或封装给 PETR（若配了 use-petr） | **原生转发**（PITR 本身就是给非 LISP 世界用的） |
| 本实验中的设备 | R2、R5 | R5（`ipv4 proxy-itr 45.1.1.5`） |

> **一句话区分**
>
> **ITR 是"我封装我的人"（源检查 + 用自己的 RLOC）；PITR 是"我替别人封装"（不做源检查 + 用 proxy-itr 指定的 RLOC）。**两者可以共存于同一台设备（本实验的 R5 就是），也可以只启用其中一个。

### 7.5 源检查的实操陷阱

**表 7-5　源检查导致的三类故障**

| 故障 | 现象 | 原因 | 修复 |
| --- | --- | --- | --- |
| xTR 自己 ping 对端不通 | 从 R2 `ping 192.168.6.6` 失败，但从 R1 ping 成功 | R2 发起报文时源地址是 Loopback `192.168.2.2`，如果这个地址没在 `database-mapping` 里，源检查失败 | 补 `database-mapping 192.168.2.2/32 ...`（本实验已配）；或用 `source` 指定已注册的源地址 |
| 新增内网网段后访问不了 | 新网段的主机访问对端超时 | 新网段不在 database-mapping 覆盖范围内 | 补 `database-mapping`，并在 MS 上加 `eid-prefix`（或 `accept-more-specifics`） |
| 用接口地址做源也不通 | 从 R2 的 Gi0/0 地址 `192.168.12.2` 发起失败 | `192.168.12.0/24` 已注册则应通过；若未注册则失败 | 确认源地址所在网段已被 database-mapping 覆盖 |

**验证源检查与转发决策**

```
! ① 用已注册的源地址发起 —— 应成功
R2# ping 192.168.6.6 source 192.168.2.2
! 期望：成功（192.168.2.2 在 database-mapping 里）

! ② 用未注册的源地址发起 —— 会被源检查拦下
R2# ping 192.168.6.6 source 23.1.1.2
! 期望：失败。23.1.1.2 是 RLOC，不是 EID，源检查不通过

! ③ 观察 map-cache 的 action
R2# show ip lisp map-cache
! 期望：能看到的条目带 complete 或 forward-native 等 action 标记

! ④ 看转发路径上的封装决策
R2# show ip lisp forwarding eid remote 192.168.6.6
! 期望：能看到封装用的外层源/目的地址（不同版本命令可能不同）
```

### 7.6 use-petr 的配置与验证

**PETR 与 use-petr 的配置**

```
! ===== R5：同时做 PETR =====
router lisp
 ipv4 proxy-etr          ! 开启 PETR：替非 LISP 站点解封装
 ipv4 proxy-itr 45.1.1.5 ! 开启 PITR：用 45.1.1.5 作外层源

! ===== R2：告诉 ITR 遇到 forward-native 时找哪个 PETR =====
router lisp
 ipv4 use-petr 45.1.1.5
! 含义：当目的不在 LISP 里（action forward-native）时，
! 不要原生转发，而是封装给 RLOC 45.1.1.5 这台 PETR

! 验证
R2# show ip lisp
! 期望：能看到 Proxy ETR / use-petr 相关的配置行
R2# show ip lisp map-cache
! 期望：去往非 LISP 地址的条目 action 为 forward-native，
! 且实际转发时外层目的地址是 PETR 的 RLOC
```

> **课堂笔记留白解答：为什么"forward-native 但没配 use-petr"是特殊情况**
>
> 课堂上留了一个问号："如果 action 是 forward-native 但没配 use-petr 会怎样？"答案是：**按普通路由原生转发，不封装**。这是默认行为，也是绝大多数部署的选择——**只有当 ITR 没有通往非 LISP 世界的普通路由时，才需要 use-petr**。
> 如果配了 use-petr 但 PETR 不可达，报文会封装失败被丢弃——**所以 use-petr 只在确实需要时才配，并且要监控 PETR 的可达性**。

本章小结

1.  ITR 决策三步：**源检查 → 查 Map-Cache → 按 action 行动**。
2.  **源检查**：普通 ITR 要求源是本地 EID，否则丢包；**PITR 不做源检查**。
3.  **Map-Cache 未命中几乎不会发生**——LISP 会自动安装一条 action 为 send-map-request 的默认条目，所以任何新地址都会自动触发解析。
4.  目的匹配三类条件之一才尝试封装：**当前 map-cache 条目、有合法下一跳的默认路由、完全没有路由**。
5.  action 与行为：**fwd-encap 封装**、**send-map-request 发解析**、**forward-native 原生转发（或封装给 PETR）**、**drop 丢包回 ICMP**。
6.  **use-petr 只在 ITR 没有通往非 LISP 世界的普通路由时才需要**；没配 use-petr 时 forward-native 就是原生转发。
7.  PITR 与 ITR 的区别：**不做源检查 + 用 proxy-itr 指定的 RLOC 作外层源 + 靠 route-import map-cache 决定封装哪些包**。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：为什么说"ITR 上几乎不会出现 map-cache miss"？

因为 LISP 的路由表功能会**自动安装一条覆盖所有地址的默认条目（`0.0.0.0/0`），其 action 为 send-map-request**。任何目的地址都必然"命中"Map-Cache——命中的是这条默认条目，因此未命中在实现上几乎不会发生。

**为什么：** 实际效果：**第一次访问任何新 EID 都会自动触发一次 Map-Request**，不需要手工配置。副作用是映射系统不可达时，访问所有新地址都会卡顿（重传 10 次后等 30 秒）。

#### 问：报文被视为"可以尝试 LISP 封装"的三个条件是什么？

Cisco 官方文档：**源地址是 LISP EID**，且目的匹配以下三者之一：① 当前 map-cache 条目；② 一条有合法下一跳的默认路由；③ 完全没有路由。

**为什么：** 本实验用"指向 underlay 的默认路由"来触发 LISP 处理。**有明细路由但不匹配 map-cache 时，报文走原生转发**。

#### 问：普通 ITR 与 PITR 在源检查上有什么区别？为什么？

普通 ITR **做源检查**（源必须是本地 database-mapping 覆盖的 EID，否则丢包）；**PITR 不做源检查**。

**为什么：** 因为 PITR 代理的是**非 LISP 站点**，源地址本来就不是本地 EID。源检查的目的是防止站外设备冒充站内 EID 借隧道发包。

#### 问：Map-Cache 的 action 有哪些？各自对应什么转发行为？

0 No-Action（缓存保活、不封装）；1 Natively-Forward（原生转发，或配了 use-petr 则封装给 PETR）；2 Send-Map-Request（触发 Map-Request）；3 Drop（丢包回 ICMP）；4 Drop/Policy-Denied；5 Drop/Auth-Failure。

**为什么：** action 码**只在 Locator Count 为 0（Negative Map-Reply）时使用**。设备输出里常见 `complete`／`forward-native`／`send-map-request`／`drop`。

#### 问：什么情况下才需要配置 `ipv4 use-petr`？不配会怎样？

当 ITR **没有通往非 LISP 世界的普通路由**时（出口只通 LISP underlay），需要 use-petr 让 forward-native 的包**封装给 PETR**，由 PETR 代为解封装送出。

**为什么：** 不配 use-petr 时，forward-native 就是**按普通路由原生转发**——这是默认行为，也是绝大多数部署的选择。配了 use-petr 但 PETR 不可达时，报文会封装失败被丢弃。

#### 问：从 R2 用 `source 23.1.1.2` 去 ping 对端 EID 会成功吗？为什么？

**不会成功**。`23.1.1.2` 是 RLOC，不是 EID，**源检查不通过**，报文不会被封装。

**为什么：** 必须用已注册的 EID 作源（如 `192.168.2.2` 或 `192.168.12.x`）。这也是"xTR 自己的 Loopback 必须写进 database-mapping"的原因之一。

#### 问：ITR 与 PITR 在"怎么知道该封装哪些包"上有什么区别？

ITR 靠 **Map-Cache 命中**（或自动安装的默认 send-map-request 条目）；**PITR 靠 `ipv4 route-import map-cache`** 把"去往 LISP 站点的路由"从 RIB 导入 Map-Cache（action 为 send-map-request）。

**为什么：** 因为 PITR 面对的是非 LISP 站点，源不是本地 EID、也不能用普通 ITR 的判断逻辑，必须显式告诉它"哪些目的地是 LISP 站点"。

#### 问：PITR 封装时的外层源地址是什么？由哪条命令决定？

由 **`ipv4 proxy-itr <本机RLOC>`** 里指定的地址决定（本实验是 `45.1.1.5`）。

**为什么：** IOS-XR 的文档把它称为 "IPv4 source locator for PITR"。普通 ITR 的外层源地址则由 Map-Cache 选出的 RLOC 决定，两者机制不同。

#### 问："能 ping 通网关但访问对端站点一直超时"应该先怀疑什么？

先怀疑**解析路径**（MR 不通、ACL 拦了 UDP 4342、`ipv4 itr map-resolver` 配错），而不是只怀疑数据面。

**为什么：** 因为默认条目是 send-map-request，映射系统不可达时 ITR 会不断重试解析（RFC 9301：重传 10 次后等待 30 秒），表现为**去往所有新地址都卡顿**。用 `lig` 可以快速验证解析路径是否正常。

## 08 IPv6 LISP

> **本章目标**
>
> 把 IPv6 LISP 的配置与 IPv4 版本逐一对照：命令形态几乎一样，只是把 `ipv4` 换成 `ipv6`。重点讲清三个 IPv6 特有的坑：`ipv6 general-prefix` 的拼接规则、EID 前缀写法必须"主机位归零"、以及 IPv6 EID 完全可以注册到用 IPv4 RLOC 访问的 MS 上。同时指出课堂示例里两处值得注意的地方（P8 的重复地址与展开写法、P9 的 MS 只授权了 IPv6）。

### 8.1 IPv6 与 IPv4 LISP 的对照 （补全）

**表 8-1　IPv4 与 IPv6 LISP 命令对照**

| 功能 | IPv4 | IPv6 |
| --- | --- | --- |
| 本地映射 | `database-mapping 192.168.1.1/32 23.1.1.2 priority 1 weight 100` | `database-mapping 2001:CC1E:1::1/128 23.1.1.2 priority 1 weight 100` |
| 开启 ITR | `ipv4 itr` | `ipv6 itr` |
| 开启 ETR | `ipv4 etr` | `ipv6 etr` |
| 解析目标 | `ipv4 itr map-resolver 3.3.3.3` | `ipv6 itr map-resolver 3.3.3.3`（**可以是 IPv4 地址**） |
| 注册目标 | `ipv4 etr map-server 3.3.3.3 key 0 cisco` | `ipv6 etr map-server 3.3.3.3 key 0 cisco`（**可以是 IPv4 地址**） |
| 开启 MS／MR | `ipv4 map-server` / `ipv4 map-resolver` | `ipv6 map-server` / `ipv6 map-resolver` |
| 缓存 TTL | `ipv4 etr map-cache-ttl` | `ipv6 etr map-cache-ttl` |
| 缓存上限 | `ipv4 map-cache-limit` | `ipv6 map-cache-limit` |
| RIB 导入 | `ipv4 route-import database / map-cache` | `ipv6 route-import database / map-cache` |
| 代理 | `ipv4 proxy-etr` / `ipv4 proxy-itr` / `ipv4 use-petr` | `ipv6 proxy-etr` / `ipv6 proxy-itr` / `ipv6 use-petr` |
| alt-vrf | `ipv4 alt-vrf` | `ipv6 alt-vrf` |
| 授权粒度 | `eid-prefix ... accept-more-specifics` = `le 32` | `eid-prefix ... accept-more-specifics` = `le 128` |
| 验证命令 | `show ip lisp ...` | `show ipv6 lisp ...`（或 `show lisp instance-id 0 ipv6 ...`） |

> **最重要的一条**
>
> **IPv6 LISP 与 IPv4 LISP 可以跑在同一台设备上、同一套 `router lisp` 进程里，两组命令互不干扰。**Cisco 官方文档里有"双栈 xTR（同时有 IPv4 与 IPv6 RLOC、同时有 IPv4 与 IPv6 EID）"的完整配置示例——这正是 LISP 的常见部署形态：**一次部署，IPv4 与 IPv6 一起上**。

### 8.2 ipv6 general-prefix：地址拼接规则 （课堂笔记 P8） （补全）

课堂笔记 P8 用了 `ipv6 general-prefix` 来批量派生地址。它的机制是：**先全局定义一个"通用前缀"，再在接口上写"剩余比特"，设备自动把两者拼成完整地址**。

**general-prefix 的定义与使用**

```
! 全局定义：名字自取，这里叫 LISP；前缀 2001:CC1E::/32
ipv6 general-prefix LISP 2001:CC1E::/32
!
! 接口上引用：写"剩余比特"，高 32 位由 general-prefix 提供
interface Loopback0
 ipv6 address LISP 0:0:0:1::1/128
! 拼接结果：2001:CC1E:0:1::1/128
!
interface GigabitEthernet0/0
 ipv6 address LISP 0:0:0:12::2/64
! 拼接结果：2001:CC1E:0:12::2/64
```

**表 8-2　general-prefix 拼接规则**

| 要素 | 说明 | 本例 |
| --- | --- | --- |
| 通用前缀 | `ipv6 general-prefix <名字> <前缀>/<长度>`，全局配置 | `LISP` = `2001:CC1E::/32` |
| 接口上的写法 | `ipv6 address <名字> <剩余比特>/<掩码>`——**必须写完整的 IPv6 地址形式**（不能只写 `::1`），高 N 位会被通用前缀替换 | `LISP 0:0:0:1::1/128` |
| 拼接结果 | 通用前缀的高位 + 你写的剩余位 | `2001:CC1E:0:1::1/128` |
| 价值 | **换前缀时只改一行**（改 general-prefix），所有引用它的接口自动跟着变 | 重新编号（renumbering）场景的利器 |

> **易错点：接口上必须写完整地址形式**
>
> `ipv6 address LISP ::1/128` 这种写法在不同 IOS 版本上表现不一致——**主流写法是 `ipv6 address LISP 0:0:0:1::1/128` 这种"高位补 0 的完整形式"**，让设备明确知道"前 32 位用通用前缀，后面哪些位是我要的"。**实验时用 `show ipv6 interface` 确认拼接结果是否符合预期**，不要想当然。

### 8.3 IPv6 地址规划与拓扑 （课堂笔记 P9）

**图 8-1　IPv6 EID 规划（按课堂笔记 P9 拓扑整理）**

```mermaid
flowchart LR
  subgraph SA["Site-A  IPv6 EID"]
    R1["R1<br/>Lo0 2001:CC1E:1::1/128"]
    R2["R2 xTR<br/>Lo0 2001:CC1E:2::2/128<br/>RLOC 23.1.1.2 或 IPv6 RLOC"]
    R1 ---|"2001:CC1E:12::/64"| R2
  end
  subgraph NET["underlay"]
    R3["R3 MS + MR<br/>Lo0 3.3.3.3"]
  end
  subgraph SB["Site-B  IPv6 EID"]
    R5["R5 xTR<br/>Lo0 2001:CC1E:5::5/128<br/>RLOC 45.1.1.5"]
    R6["R6<br/>Lo0 2001:CC1E:6::6/128"]
    R5 ---|"2001:CC1E:56::/64"| R6
  end
  R2 ---|"23.1.1.0/24"| R3
  R3 ---|"34.1.1.0/24"| R5
```

IPv6 EID 沿用 `2001:CC1E::/32` 这个通用前缀，按站点划分 `:1:`、`:2:`、`:5:`、`:6:` 等子网位。**underlay 仍然可以是 IPv4**（外层 IPv4 + 内层 IPv6，即 IPv6-in-IPv4）。

**表 8-3　IPv6 EID 与 RLOC 规划**

| 设备 | 接口 | IPv6 地址 | 类型 |
| --- | --- | --- | --- |
| R1 | Lo0 | `2001:CC1E:1::1/128` | EID |
| R2 | Lo0 | `2001:CC1E:2::2/128` | EID |
| R1 ↔ R2 | 链路 | `2001:CC1E:12::/64` | EID |
| R5 | Lo0 | `2001:CC1E:5::5/128` | EID |
| R6 | Lo0 | `2001:CC1E:6::6/128` | EID |
| R5 ↔ R6 | 链路 | `2001:CC1E:56::/64` | EID |
| R2／R5 | 外网口 | `23.1.1.2`／`45.1.1.5` | **RLOC（IPv4）** |

> **IPv6 EID + IPv4 RLOC 是完全合法的组合**
>
> 外层是 IPv4（RLOC 是 IPv4 地址）、内层是 IPv6（EID 是 IPv6 地址），即 **IPv6-in-IPv4**。封装开销仍然是 **36 字节**（外层 IPv4 20 + UDP 8 + LISP 8），内层 IPv6 头占 40 字节。**这意味着你可以先用现有的 IPv4 underlay 把 IPv6 业务跑起来**，等 IPv6 underlay 就绪再切到 IPv6-in-IPv6（开销 56 字节）。

### 8.4 xTR 的 IPv6 配置 （课堂笔记 P8-P9）

**R2 的 IPv6 LISP 配置（IPv4 RLOC 承载 IPv6 EID）**

```
ipv6 general-prefix LISP 2001:CC1E::/32
!
interface Loopback0
 ipv6 address LISP 0:0:0:2::2/128      ! => 2001:CC1E:2::2/128
interface GigabitEthernet0/0
 ipv6 address LISP 0:0:0:12::2/64      ! => 2001:CC1E:12::2/64
!
router lisp
 ! IPv6 EID -> IPv4 RLOC
 database-mapping 2001:CC1E:1::1/128  23.1.1.2 priority 1 weight 100
 database-mapping 2001:CC1E:2::2/128  23.1.1.2 priority 1 weight 100
 database-mapping 2001:CC1E:12::/64   23.1.1.2 priority 1 weight 100
 ipv6 itr
 ipv6 etr
 ipv6 itr map-resolver 3.3.3.3
 ipv6 etr map-server 3.3.3.3 key 0 cisco
```

> **课堂示例里两处值得注意的地方（P8）**
>
> ① **Loopback0 与 GigabitEthernet0/0 用了同一个地址**：两条都写 `ipv6 address CCIE 0:0:5::5/128`，拼出来都是 `2001:CC1E:5::5/128`。同一台设备上两个接口配同一个地址会冲突（接口报错或地址不生效），**Loopback 用 /128、链路接口应该用该链路的 /64**（例如 `ipv6 address CCIE 0:0:56::5/64`）。
> ② **下面那行"展开结果"写法不规范**：`2001:cc1e::5:0:0:0:0:5/128` 里 `::` 前后已经凑满 8 组，`::` 不能再代表 0 组，**这不是合法的 IPv6 缩写**；正确的展开是 `2001:cc1e:5:0:0:0:0:5/128`，也就是笔记下一行写的 `2001:cc1e:5::5/128`（`/64` 那两行同理）。**实验时用 `show ipv6 interface` 看设备实际拼出来的地址**，不要靠手算。

> **P9 的 MS 配置有一个配套隐患**
>
> 课堂笔记 P9 给的 **R3 写法一**（site A／site B 各列三条 IPv6 `eid-prefix`，最后只开 `ipv6 map-server` 与 `ipv6 map-resolver`）**只覆盖了 IPv6**；而同一页的 R2／R5 仍然带着 IPv4 的 `database-mapping` 与 `ipv4 etr map-server`。**这样 R2／R5 的 IPv4 注册会被 MS 拒绝**（MS 上没有 `ipv4 map-server`，也没有授权任何 IPv4 前缀），IPv4 部分会退回到"注册不上"的状态。
> 同一页下方的 **写法二**（`site AB` 同时授权 `192.168.0.0/16 accept-more-specifics` 与 `2001:CC1E::/32 accept-more-specifics`，并把 `ipv4／ipv6 map-server` 与 `ipv4／ipv6 map-resolver` 四个开关都打开）才是与 xTR 配置配套的完整版本。**双栈实验请用写法二，或在写法一里补上 IPv4 的 `eid-prefix` 与两个 IPv4 开关。**

> **为什么"前缀主机位必须归零"是 IPv6 的高频坑**
>
> IPv4 里我们写 `192.168.12.0/24` 很自然地会把主机位写成 0；但 IPv6 地址很长，很容易顺手写成 `2001:CC1E::1/128` 这种"看起来像前缀、其实是主机地址"的形式。**对 `/128` 来说主机位就是地址本身，写成 `2001:CC1E:1::1/128` 是对的；但如果写 `/64`，就必须把主机位归零**（`2001:CC1E:12::/64` 而不是 `2001:CC1E:12::2/64`）。**MS 侧的 `eid-prefix` 与 ETR 侧的 `database-mapping` 必须严格一致**，差一个比特就是"注册了但查不到"。

### 8.5 MS／MR 的 IPv6 配置：两种写法

**表 8-4　MS 授权 IPv6 EID 的两种方式**

| 写法 | 配置 | 适用场景 |
| --- | --- | --- |
| **方式一：逐条列明细前缀** | `eid-prefix 2001:CC1E:1::1/128`
`eid-prefix 2001:CC1E:2::2/128`
`eid-prefix 2001:CC1E:12::/64` | 前缀固定、数量少；**最安全** |
| **方式二：授权聚合前缀 + accept-more-specifics** | `eid-prefix 2001:CC1E::/32 accept-more-specifics`
（等价 `le 128`） | 站点内部会做明细划分；**粒度粗，但省事** |

**R3 上为 IPv6 EID 配置 MS／MR**

```
router lisp
 site Site-A
  authentication-key 0 cisco
  ! 方式一：逐条列明细
  eid-prefix 2001:CC1E:1::1/128
  eid-prefix 2001:CC1E:2::2/128
  eid-prefix 2001:CC1E:12::/64
  exit
 site Site-B
  authentication-key 0 cisco
  ! 方式二：授权聚合前缀，允许任意明细（等价 le 128）
  eid-prefix 2001:CC1E:5::/48 accept-more-specifics
  exit
 ! 开启 IPv6 的 MS 与 MR
 ipv6 map-server
 ipv6 map-resolver
```

> **MS 可以同时服务 IPv4 与 IPv6**
>
> 同一台 MS 上可以**同时**配 `ipv4 map-server` 与 `ipv6 map-server`，同一个 `site` 块里可以**同时**列 IPv4 与 IPv6 的 `eid-prefix`。这就是"双栈映射系统"——**一台设备、一套站点定义、两族地址**。

### 8.6 验证与排错

**IPv6 LISP 验证命令与期望结果**

```
! ① 确认 IPv6 LISP 角色已开启
R2# show ipv6 lisp
! 期望：ITR/ETR enabled，MR/MS 地址正确

! ② 确认本地 IPv6 Database
R2# show ipv6 lisp database
! 期望：三个 IPv6 EID 前缀都在，State up，Last-Reg 持续刷新

! ③ 在 MS 上确认 IPv6 注册
R3# show lisp site
! 期望：Site-A / Site-B 的 IPv6 前缀也出现在列表里，
! Who Registered 是 xTR 的 RLOC（这里是 IPv4 的 23.1.1.2 / 45.1.1.5）

! ④ 触发解析后看 IPv6 Map-Cache
R2# show ipv6 lisp map-cache
! 期望：能看到 2001:CC1E:6::6/128 -> 45.1.1.5 的映射

! ⑤ 用 lig 查询 IPv6 EID
R2# lig 2001:CC1E:6::6
! 期望：返回完整映射

! ⑥ 端到端验证
R1# ping ipv6 2001:CC1E:6::6 source 2001:CC1E:1::1
! 期望：成功

! ⑦ 确认 general-prefix 拼接结果
R2# show ipv6 interface Loopback0
! 期望：地址是 2001:CC1E:2::2/128，与预期一致
```

**表 8-5　IPv6 LISP 常见故障**

| 现象 | 原因 | 验证 | 修复 |
| --- | --- | --- | --- |
| MS 上看不到 IPv6 前缀 | 没配 `ipv6 etr`／`ipv6 etr map-server`；或 MS 的 `eid-prefix` 没列 IPv6 前缀 | `show ipv6 lisp`、`show lisp site` | 补命令与 `eid-prefix`（或加 `accept-more-specifics`） |
| 注册成功但对端查不到 | **前缀写法不一致**（主机位没归零，或子网位写错） | 比对 ETR 的 `database-mapping` 与 MS 的 `eid-prefix` | 改成完全一致 |
| 地址拼接不符合预期 | `ipv6 general-prefix` 引用写法不对 | `show ipv6 interface` | 改成完整形式 `ipv6 address LISP 0:0:0:2::2/128` |
| `lig` 超时 | IPv6 的 MR 地址写错或不可达 | `ping 3.3.3.3`（**MS 的 RLOC 可以是 IPv4**） | 改成正确的 MR 地址 |
| 大包不通 | IPv6-in-IPv4 封装后仍多 36 字节；IPv6 不允许中间路由器分片 | `ping ipv6 ... size 1400` 对比 `size 1500` | 调整 MTU 或启用 PMTUD（见 2.6 节） |

> **IPv6 特有的 MTU 约束**
>
> RFC 9300 §7.1 明确：**内层是 IPv6 包时，ITR 在包大小超限时不能分片，只能丢包并回 ICMPv6 Packet Too Big（PTB）**。所以 IPv6 LISP 对 MTU 更敏感——**必须确保 underlay 路径 MTU 足够，或者让主机把 MTU 调小**。

本章小结

1.  IPv6 LISP 命令与 IPv4 **一一对应**，把 `ipv4` 换成 `ipv6` 即可；同一台设备可同时跑两族。
2.  **`ipv6 general-prefix <名字> <前缀>/<长度>` + `ipv6 address <名字> <剩余比特>/<掩码>`**：高 N 位由通用前缀提供，换前缀只改一行。**接口上必须写完整地址形式**。
3.  **IPv6 EID + IPv4 RLOC 完全合法**（IPv6-in-IPv4，开销仍是 36 字节）；**MR／MS 的地址可以是 IPv4**。
4.  **前缀写法必须严格一致**：`/128` 写主机地址本身（如 `2001:CC1E:1::1/128`），`/64` 必须主机位归零（如 `2001:CC1E:12::/64`）。ETR 的 `database-mapping` 与 MS 的 `eid-prefix` 差一个比特就是"注册了但查不到"。
5.  MS 授权 IPv6 有两种方式：**逐条列明细**（最安全）或**聚合前缀 + `accept-more-specifics`**（等价 `le 128`）。
6.  课堂示例两处需注意：**P8 的 Loopback0 与 Gi0/0 用了同一个 `/128` 地址**（链路口应改用 `/64`），且手写的展开结果 `2001:cc1e::5:0:0:0:0:5` 不是合法缩写（正确为 `2001:cc1e:5::5`）；**P9 的 MS 写法一只授权了 IPv6**，与仍在注册 IPv4 的 xTR 不配套。
7.  验证用 `show ipv6 lisp`、`show ipv6 lisp database`、`show lisp site`、`show ipv6 lisp map-cache`、`lig`、`show ipv6 interface`。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：IPv6 LISP 的命令与 IPv4 有什么对应关系？同一台设备能同时跑吗？

一一对应，把 `ipv4` 换成 `ipv6`：`ipv6 itr`／`ipv6 etr`／`ipv6 itr map-resolver`／`ipv6 etr map-server`／`ipv6 map-server`／`ipv6 map-resolver`／`ipv6 proxy-etr`／`ipv6 use-petr`／`ipv6 route-import`／`ipv6 alt-vrf`。

**为什么：** **可以同时跑**——同一套 `router lisp` 进程里两组命令互不干扰，MS 上也可以同时配 `ipv4 map-server` 与 `ipv6 map-server`，同一个 site 里同时列 IPv4 与 IPv6 的 `eid-prefix`。

#### 问：`ipv6 general-prefix` 怎么用？接口上为什么必须写完整地址形式？

全局定义 `ipv6 general-prefix LISP 2001:CC1E::/32`，接口上写 `ipv6 address LISP 0:0:0:2::2/128`，设备把通用前缀的高 32 位与后面写的剩余比特拼成 `2001:CC1E:2::2/128`。

**为什么：** 写完整形式能让设备明确知道"前 N 位用通用前缀、后面哪些位是我要的"。只写 `::1` 在不同版本上表现不一致。价值是**换前缀时只改一行**（renumbering 利器）。用 `show ipv6 interface` 确认拼接结果。

#### 问：IPv6 EID 可以用 IPv4 RLOC 承载吗？封装开销是多少？

**完全可以**——这就是 IPv6-in-IPv4：外层 IPv4（RLOC）+ UDP + LISP 头 + 内层 IPv6（EID）。**封装开销仍是 36 字节**（20+8+8），内层 IPv6 头占 40 字节。

**为什么：** 意义很大：可以先用现有 IPv4 underlay 把 IPv6 业务跑起来，等 IPv6 underlay 就绪再切到 IPv6-in-IPv6（开销 56 字节）。**MR／MS 的地址也可以是 IPv4**。

#### 问：课堂笔记 P9 的 MS "写法一"有什么配套隐患？双栈实验应该用哪个写法？

写法一**只授权了 IPv6**：site A／site B 里只有三条 IPv6 `eid-prefix`，最后也只开了 `ipv6 map-server` 与 `ipv6 map-resolver`。而同一页的 R2／R5 仍然带着 IPv4 的 `database-mapping` 与 `ipv4 etr map-server`，**它们的 IPv4 注册会被 MS 拒绝**。

**为什么：** 双栈实验应该用同一页下方的**写法二**：`site AB` 同时授权 `192.168.0.0/16 accept-more-specifics` 与 `2001:CC1E::/32 accept-more-specifics`，并把 `ipv4／ipv6 map-server` 与 `ipv4／ipv6 map-resolver` 四个开关都打开。

#### 问：写 `/64` 的 IPv6 EID 前缀时，主机位怎么处理？写成 `2001:CC1E:12::2/64` 对吗？

**不对**。`/64` 的前缀必须把主机位归零，写成 `2001:CC1E:12::/64`。`2001:CC1E:12::2` 是接口地址，写进前缀会把映射注册成一个 `/64` 但主机位非零的前缀（设备可能报错或按 `/64` 截断处理）。

**为什么：** 对 `/128` 来说主机位就是地址本身（如 `2001:CC1E:1::1/128`）是对的；**`/64` 必须归零**。

#### 问：MS 授权 IPv6 EID 的两种方式是什么？各有什么取舍？

① **逐条列明细前缀**（`eid-prefix 2001:CC1E:1::1/128` 等）——最安全，但前缀多时繁琐；② **授权聚合前缀 + `accept-more-specifics`**（`eid-prefix 2001:CC1E::/32 accept-more-specifics`，等价 `le 128`）——省事，但该站点可以注册聚合范围内的任意明细，粒度粗。

**为什么：** 授权范围越宽，被劫持的面越大。不需要明细注册时就别加 `accept-more-specifics`。

#### 问：IPv6 LISP 的 MTU 处理与 IPv4 有什么不同？

RFC 9300 §7.1 明确：**内层是 IPv6 包时，ITR 在包大小超限时不能分片，只能丢包并回 ICMPv6 Packet Too Big（PTB）**（IPv4 内层在 DF=0 时可以先分片再封装）。

**为什么：** 所以 IPv6 LISP 对 MTU 更敏感——必须确保 underlay 路径 MTU 足够，或让主机把 MTU 调小。

#### 问：IPv6 LISP 注册成功但对端查不到，最可能的原因是什么？

最可能是**前缀写法不一致**：ETR 的 `database-mapping` 与 MS 的 `eid-prefix` 差一个比特（主机位没归零、子网位写错），或者 MS 侧没列 IPv6 前缀。

**为什么：** 排查顺序：在 ETR 上 `show ipv6 lisp database` 看注册的前缀 → 在 MS 上 `show lisp site` 看实际收到的前缀 → 逐字符比对。必要时用 `lig` 确认对端看到的是什么。

## 09 Proxy xTR 与非 LISP 站点互通

> **本章目标**
>
> 讲清 LISP 站点怎么跟"不懂 LISP 的普通 Internet"互通：PITR 与 PETR 各自替谁干活、它们怎么知道哪些包该封装（这是课堂上留下的问号，也是本章的核心）、完整配置怎么写、以及为什么"forward-native 但没配 use-petr"是个特殊情况。

### 9.1 为什么需要 PxTR （补全）

RFC 6832 指出：**LISP 站点内部用的是 EID，而 EID 通常不在全局路由表里传播**，所以必须有一套互通机制，才能让 LISP 站点与普通 Internet 交换流量。RFC 6832 给出了三种机制：

**表 9-1　LISP 与非 LISP 站点互通的三种机制（RFC 6832）**

| 机制 | 新增了什么 | 解决哪一段 | 本笔记 |
| --- | --- | --- | --- |
| **① PITR**（Proxy Ingress Tunnel Router） | 一台代理设备 | **非 LISP → LISP**：替非 LISP 主机把普通 IP 包封装成 LISP 包 | **本章重点** |
| ② LISP + NAT | 在 ITR／ETR 上加 NAT 功能 | 用可路由地址替换不可路由的 EID | 不涉及 |
| **③ PETR**（Proxy Egress Tunnel Router） | 一台代理设备 | **LISP → 非 LISP**：替非 LISP 主机把收到的 LISP 包解封装成普通 IP 包 | **本章重点** |

> **一句话抓住本质**
>
> **PITR 与 PETR 的存在，是因为"非 LISP 主机不知道 LISP 存在"**。必须有一台设备站在它们前面，替它们完成封装（PITR）或解封装（PETR）。**它们可以部署在同一台设备上（本实验的 R5 就是），也可以分开部署。**

### 9.2 拓扑变化：加一个非 LISP 站点 （课堂笔记 P11-P12）

**图 9-1　加入非 LISP 站点后的拓扑**

```mermaid
flowchart LR
  subgraph NLS["非 LISP 站点  192.168.100.0/24"]
    H1["普通主机<br/>不懂 LISP"]
  end
  subgraph SA["Site-A  LISP"]
    R1["R1<br/>Lo0 192.168.1.1/32"]
    R2["R2 xTR<br/>RLOC 23.1.1.2<br/>use-petr 45.1.1.5"]
    R1 ---|"192.168.12.0/24"| R2
  end
  subgraph NET["underlay"]
    R3["R3 MS + MR<br/>3.3.3.3"]
  end
  subgraph SB["Site-B  LISP + PxTR"]
    R5["R5 xTR + PxTR<br/>RLOC 45.1.1.5<br/>proxy-itr 45.1.1.5<br/>proxy-etr"]
    R6["R6<br/>Lo0 192.168.6.6/32"]
    R5 ---|"192.168.56.0/24"| R6
  end
  H1 ---|"普通 IP 路由"| R5
  R2 ---|"23.1.1.0/24"| R3
  R3 ---|"34.1.1.0/24"| R5
```

关键变化：① 非 LISP 站点 `192.168.100.0/24` 通过**普通 IP 路由**把去往 LISP EID 的流量送到 R5；② R5 兼任 **PxTR**（`proxy-itr` + `proxy-etr`）；③ R2 上配 `use-petr 45.1.1.5`，让 Site-A 访问非 LISP 世界时借 R5 的手。

### 9.3 PITR 与 PETR 的定义与职责 （课堂笔记 P13）

**表 9-2　PITR 与 PETR 职责对比**

| 维度 | PITR（代理入向） | PETR（代理出向） |
| --- | --- | --- |
| 处理方向 | 非 LISP 站点 → LISP 站点 | LISP 站点 → 非 LISP 站点 |
| 动作 | **封装**普通 IP 包 | **解封装** LISP 包 |
| 开启命令 | `ipv4 proxy-itr <本机RLOC>` | `ipv4 proxy-etr`（无参数） |
| 参数含义 | 参数是 **PITR 自己的源 RLOC 地址**，封装时用作外层源地址 | 无参数 |
| 源检查 | **不做**（Cisco 官方文档明确） | 不适用 |
| 怎么知道该封装 | `ipv4 route-import map-cache` 导入的条目（action send-map-request） | 由 ITR 的 `ipv4 use-petr` 指向它 |
| 被谁使用 | 非 LISP 站点（通过普通路由把流量引过来） | LISP 站点的 ITR（配了 `use-petr` 才会用） |

### 9.4 PITR 转发决策流程 （课堂笔记 P11）

**图 9-2　PITR 转发决策流程（按课堂笔记 P11 的流程图重排）**

```mermaid
flowchart TD
  A["非 LISP 站点发来的普通 IP 包<br/>到达 PITR"] --> B{"目的地址是否匹配<br/>route-import map-cache 导入的条目"}
  B -- "匹配" --> C{"条目 action 是什么"}
  C -- "send-map-request" --> D["发 Map-Request 解析<br/>拿到 Map-Reply 后写入 map-cache"]
  D --> E["封装<br/>外层源 = proxy-itr 指定的 RLOC<br/>外层目的 = 对端 ETR 的 RLOC"]
  C -- "fwd-encap 已有映射" --> E
  C -- "forward-native" --> F["原生转发"]
  B -- "不匹配" --> G{"路由表里有什么"}
  G -- "有 Null0 汇总路由" --> H["丢包<br/>避免环路"]
  G -- "有普通路由" --> F
  E --> I["报文经 underlay 到达对端 ETR<br/>ETR 解封装后送入 LISP 站点"]
```

与普通 ITR 的两个关键差别：① **不做源检查**（源是非 LISP 站点地址）；② **"该不该封装"由导入的 Map-Cache 条目决定**，而不是由"源是本地 EID"决定。

> **PITR 流程的三个要点**
>
> ① **必须先把"去往 LISP 站点的流量"引到 PITR**——靠把 EID 汇总路由宣告进非 LISP 网络（`Null0 + tag + redistribute`）。
> ② **PITR 靠 `route-import map-cache` 把这些路由导入 Map-Cache**，action 为 send-map-request，于是"匹配到这些前缀的包"就会触发解析与封装。
> ③ **Null0 路由还起到防环作用**：如果某个目的最终解析不到映射，报文会被丢弃，而不是在 PITR 与非 LISP 网络之间来回打转。

### 9.5 核心问题：PITR 怎么筛选"该封装的包" （课堂笔记 P11-P12） （补全）

> **课堂留白**
>
> 课堂笔记 P11 留了一个问号："**PITR 怎么知道哪些数据包是发给 LISP 站点的、该封装？**"下面给出完整答案。

答案是**四步组合**，缺一不可：

**表 9-3　PITR 筛选机制的四个步骤**

| 步骤 | 命令 | 作用 | 不配会怎样 |
| --- | --- | --- | --- |
| ① 建一条指向 Null0 的汇总路由 | `ip route 192.168.0.0 255.255.0.0 Null0 tag 1` | 在 PITR 上"占住"LISP EID 空间，并**防止解析失败时报文打环** | 没有东西可以把流量吸引过来；也容易形成环路 |
| ② 把这条路由宣告进非 LISP 网络 | `router ospf 1` 下 `redistribute static route-map LISP` | 让非 LISP 站点**把去往 LISP EID 的流量发给 PITR** | 非 LISP 站点根本不知道该往哪走，流量到不了 PITR |
| ③ 用 route-map 精确控制导入范围 | `route-map LISP permit 10` + `match tag 1` | **只让带 tag 1 的路由被重分发**，避免把其他静态路由也宣告出去 | 可能把不该宣告的路由泄露到非 LISP 网络 |
| ④ 把路由导入 Map-Cache | `ipv4 route-import map-cache static route-map LISP` | **让"匹配这些前缀的包"触发 Map-Request 解析**（action send-map-request） | PITR 收到包后不知道该封装，会按普通路由处理（进 Null0 丢弃） |

**R5 作为 PxTR 的完整配置**

```
! ① Null0 汇总路由 + tag：占住 LISP EID 空间，防止环路
ip route 192.168.0.0 255.255.0.0 Null0 tag 1
!
! ③ route-map：只匹配 tag 1 的静态路由
route-map LISP permit 10
 match tag 1
!
! ② 重分发进 OSPF：让非 LISP 站点把去往 EID 的流量送到 PITR
router ospf 1
 redistribute static route-map LISP
!
! ④ LISP 侧：xTR + PxTR
router lisp
 database-mapping 192.168.5.5/32  45.1.1.5 priority 1 weight 100
 database-mapping 192.168.6.6/32  45.1.1.5 priority 1 weight 100
 database-mapping 192.168.56.0/24 45.1.1.5 priority 1 weight 100
 ipv4 itr
 ipv4 etr
 ipv4 itr map-resolver 3.3.3.3
 ipv4 etr map-server 3.3.3.3 key 0 cisco
 ! 把 tag 1 的静态路由导入 map-cache，action = send-map-request
 ipv4 route-import map-cache static route-map LISP
 ! 开启 PITR：45.1.1.5 是 PITR 自己的源 RLOC，封装时作外层源地址
 ipv4 proxy-itr 45.1.1.5
 ! 开启 PETR：替非 LISP 站点解封装
 ipv4 proxy-etr
```

> **易错点：Null0 路由的汇总范围要恰到好处**
>
> 汇总太粗（`0.0.0.0/0`）会把**所有流量**都吸引到 PITR 并导入 Map-Cache，导致非 LISP 站点访问任何地址都要走 LISP 解析；汇总太细则起不到吸引流量的作用。**本实验用 `192.168.0.0/16` 覆盖两个站点的 EID 空间**，生产环境请按实际 EID 规划来定。

> **为什么用 Null0 而不是真路由**
>
> Null0 是"黑洞"路由：**如果某个目的最终没有映射（或解析失败），报文被丢弃而不是继续转发**。这正是防环的关键——否则报文会在 PITR 与非 LISP 网络之间反复往返。**注意：正常情况下 PITR 会先查 Map-Cache 并封装，Null0 只在"不该封装"或"封装不了"时兜底。**

### 9.6 ITR 侧：use-petr 让 LISP 站点访问非 LISP 世界

**R2 上配置 use-petr**

```
router lisp
 database-mapping 192.168.1.1/32  23.1.1.2 priority 1 weight 100
 database-mapping 192.168.2.2/32  23.1.1.2 priority 1 weight 100
 database-mapping 192.168.12.0/24 23.1.1.2 priority 1 weight 100
 ipv4 itr
 ipv4 etr
 ipv4 itr map-resolver 3.3.3.3
 ipv4 etr map-server 3.3.3.3 key 0 cisco
 ! 遇到 forward-native（目的不是 LISP EID）时，不原生转发，
! 而是封装给 RLOC 45.1.1.5 这台 PETR，由它代为解封装送出
 ipv4 use-petr 45.1.1.5
```

> **课堂留白解答：forward-native 但没配 use-petr 会怎样**
>
> 课堂笔记留了第二个问号。答案是：**按普通路由原生转发，不封装**——这是默认行为，也是绝大多数部署的选择。
> **只有当 ITR 没有通往非 LISP 世界的普通路由时（出口只通 LISP underlay），才需要 use-petr。**
> 如果配了 use-petr 但 PETR 不可达，报文会封装失败被丢弃——所以 **use-petr 只在确实需要时才配，并且要监控 PETR 的可达性**（可以在 xTR 上配 `ip route` 到 PETR 的 RLOC 作为可达性保障）。

### 9.7 MS 侧的配合：accept-more-specifics

> **为什么 PxTR 场景常要配 accept-more-specifics**
>
> PITR 会**为它代理的 EID 前缀发起解析**，而 PITR 自身往往**不注册任何 EID**（它不是 ETR）。但如果 PITR 同时也是本站点的 xTR（本实验的 R5 就是），它注册的 EID 前缀可能与被代理的前缀**是同一个大段里的不同明细**。此时 MS 上用 **`accept-more-specifics`（等价 `le 32`）**授权整个大段，允许各设备注册自己的明细，避免"注册被拒"。

**R3 上为 PxTR 场景调整 site 授权**

```
router lisp
 site Site-B
  authentication-key 0 cisco
  ! 授权整个 192.168.0.0/16 段，允许各设备注册更明细的前缀（等价 le 32）
  eid-prefix 192.168.0.0/16 accept-more-specifics
  exit
 site Site-A
  authentication-key 0 cisco
  eid-prefix 192.168.0.0/16 accept-more-specifics
  exit
 ipv4 map-server
 ipv4 map-resolver
```

> **安全提醒**
>
> `accept-more-specifics` 让授权范围变宽：**该站点可以注册授权范围内的任意明细前缀**。生产环境请尽量按站点细分 `site` 与 `eid-prefix`，并配合**每站点不同密钥**（见 4.9 节的劫持防御）。

### 9.8 验证与排错

**PxTR 场景的验证命令与期望结果**

```
! ① 确认 PxTR 角色已开启
R5# show ip lisp
! 期望：能看到 ITR/ETR enabled，以及 Proxy ITR / Proxy ETR 相关状态

! ② 确认 route-import map-cache 导入成功
R5# show ip lisp route-import map-cache
! 期望：能看到导入的前缀（来自 tag 1 的静态路由）及其 action

! ③ 确认 Null0 路由与重分发
R5# show ip route 192.168.0.0
! 期望：看到 Null0 路由（tag 1）
R5# show ip ospf database external
! 期望：在非 LISP 侧的 OSPF 里能看到 192.168.0.0/16 的外部路由

! ④ 确认 Map-Cache 里出现了被代理的 EID
R5# show ip lisp map-cache
! 期望：能看到对端 LISP 站点的 EID 映射（Producer 可能是 route-import）

! ⑤ 端到端验证：非 LISP 主机访问 LISP 站点
H1# ping 192.168.6.6 source 192.168.100.10
! 期望：成功。第一次可能超时（等 Map-Reply），后续全通

! ⑥ 反向验证：LISP 站点访问非 LISP 主机（走 PETR）
R1# ping 192.168.100.10 source 192.168.1.1
! 期望：成功。抓包应能看到 R2 把包封装给 45.1.1.5（PETR）
```

**表 9-4　PxTR 场景常见故障**

| 现象 | 最可能的原因 | 验证 | 修复 |
| --- | --- | --- | --- |
| 非 LISP 主机访问 LISP 站点不通 | 非 LISP 网络没有学到去往 EID 的路由（没重分发） | 在非 LISP 路由器上 `show ip route 192.168.6.6` | 检查 `redistribute static route-map` 与 route-map 的 `match tag` |
| 流量到了 PITR 但没封装 | `route-import map-cache` 没配或 route-map 没匹配上 | `show ip lisp route-import map-cache` | 补命令；确认 route-map 的 tag 与静态路由的 tag 一致 |
| PITR 封装后对端解不开 | `ipv4 proxy-itr` 的源 RLOC 填错（应为 PITR 自己 underlay 可路由的地址） | 抓包看外层源地址 | 改成正确的 RLOC |
| LISP 站点访问非 LISP 世界不通 | 没配 `use-petr`，且 ITR 没有普通路由 | `show ip lisp`；`show ip route` | 配 `ipv4 use-petr`；或补普通路由 |
| 配了 use-petr 后所有外部访问都断 | PETR 不可达，封装失败 | 从 xTR `ping 45.1.1.5` | 修 underlay；或临时去掉 `use-petr` |
| 解析返回 Negative | 对端 ETR 没注册 / MS 没授权 | `lig <EID>`；MS 上 `show lisp site` | 补对端配置与 MS 授权 |

本章小结

1.  RFC 6832 的三种互通机制：**PITR**（非 LISP→LISP，封装）、**LISP+NAT**、**PETR**（LISP→非 LISP，解封装）。
2.  **PITR 与 PETR 可以部署在同一台设备**（本实验的 R5），也可以分开。
3.  **PITR 不做源检查**；封装时的外层源地址由 `ipv4 proxy-itr <本机RLOC>` 指定。
4.  **PITR 筛选机制四步**：Null0 汇总路由 + tag → route-map 匹配 tag → 重分发进非 LISP 网络 → `ipv4 route-import map-cache static route-map` 导入 Map-Cache（action send-map-request）。
5.  **Null0 的双重作用**：把流量吸引到 PITR + 解析失败时防环丢包。
6.  **use-petr 只在 ITR 没有通往非 LISP 世界的普通路由时才需要**；不配时 forward-native 就是原生转发。
7.  PxTR 场景常配 **`accept-more-specifics`**（等价 `le 32`）授权整个 EID 大段，但要注意授权范围变宽带来的劫持面。
8.  验证：`show ip lisp`、`show ip lisp route-import map-cache`、`show ip route`、`show ip ospf database external`、`show ip lisp map-cache`、双向 `ping`。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：为什么需要 PITR 与 PETR？RFC 6832 给出的三种互通机制是什么？

因为**非 LISP 主机不知道 LISP 存在**，而 LISP 站点用的 EID 通常不在全局路由表里传播，必须有设备替它们完成封装或解封装。

**为什么：** RFC 6832 的三种机制：① **PITR**（代理封装，非 LISP→LISP）；② **LISP + NAT**（用可路由地址替换 EID）；③ **PETR**（代理解封装，LISP→非 LISP）。本笔记讲 ① 与 ③。

#### 问：PITR 怎么知道哪些包该封装？请说出完整的四步机制。

① 在 PITR 上建一条指向 Null0 的 EID 汇总路由并打 tag（`ip route 192.168.0.0 255.255.0.0 Null0 tag 1`）；② 用 route-map 匹配该 tag；③ 把该静态路由重分发进非 LISP 网络的路由协议（`redistribute static route-map`），把流量吸引到 PITR；④ `ipv4 route-import map-cache static route-map` 把这些路由导入 Map-Cache，action 为 send-map-request。

**为什么：** 四步缺一不可：不重分发则流量到不了 PITR；不导入 Map-Cache 则 PITR 不知道该封装。**Null0 还有防环作用**（解析失败时丢包而不是打转）。

#### 问：`ipv4 proxy-itr` 的参数是什么？它决定什么？

参数是 **PITR 自己的源 RLOC 地址**（本实验是 `45.1.1.5`），它决定**封装时外层 IP 头的源地址**。

**为什么：** IOS-XR 文档称之为 "IPv4 source locator for PITR"。这个地址必须 underlay 可路由，否则对端 ETR 无法把回程包发回来。

#### 问：PITR 做源检查吗？为什么？

**不做**。Cisco 官方文档明确："This prerequisite is not required on a Proxy xTR, which does not do a source check."

**为什么：** 因为 PITR 代理的是**非 LISP 站点**，源地址本来就不是本地 EID。而普通 ITR 做源检查是为了防止站外冒充站内 EID。

#### 问：为什么 Null0 路由在 PITR 上是必要的？它起什么作用？

两个作用：① **把去往 LISP EID 的流量吸引到 PITR**（重分发进非 LISP 网络后，非 LISP 路由器才知道往哪走）；② **防环**——如果某个目的最终没有映射或解析失败，报文被 Null0 丢弃，而不是在 PITR 与非 LISP 网络之间反复往返。

**为什么：** 正常情况下 PITR 会先查 Map-Cache 并封装，Null0 只在"不该封装"或"封装不了"时兜底。

#### 问：什么情况下才需要 `ipv4 use-petr`？不配会怎样？配了但 PETR 不可达会怎样？

当 **ITR 没有通往非 LISP 世界的普通路由**（出口只通 LISP underlay）时才需要 use-petr。不配时 forward-native 就是**原生转发**（默认行为）。

**为什么：** 配了 use-petr 但 PETR 不可达时，**报文会封装失败被丢弃**——所以只在确实需要时配，并监控 PETR 可达性。

#### 问：`ipv4 route-import map-cache` 导入的条目 action 是什么？为什么？

action 是 **send-map-request**——匹配该条目的报文会触发 Map-Request 去解析。

**为什么：** 因为这些路由只告诉 PITR"这些目的地是 LISP 站点"，**并不知道具体该封装到哪个 RLOC**，所以必须先解析。这与 `route-import database`（导入本地 EID 用于注册）完全不同。

#### 问：为什么 PxTR 场景常要在 MS 上配 `accept-more-specifics`？有什么风险？

因为 PxTR 场景里各设备注册的 EID 前缀往往是**同一个大段里的不同明细**，MS 用 `accept-more-specifics`（等价 `le 32`）授权整个大段，避免"注册被拒"。

**为什么：** 风险：**授权范围变宽**，该站点可以注册授权范围内的任意明细前缀，被劫持的面变大。生产环境应按站点细分 `site` 与 `eid-prefix`，并配合每站点不同密钥。

#### 问："非 LISP 主机访问 LISP 站点不通"应该怎么排查？

按顺序查三段：① **路由是否吸引过来**——在非 LISP 路由器上 `show ip route 192.168.6.6`，确认学到了去往 EID 的路由（检查重分发与 route-map 的 tag）；② **PITR 是否导入 Map-Cache**——`show ip lisp route-import map-cache`；③ **解析是否成功**——`show ip lisp map-cache` 与 `lig`。

**为什么：** 如果流量根本没到 PITR，问题在路由；如果到了但没封装，问题在 route-import；如果封装了但不通，问题在 underlay 或对端 ETR。

## 10 映射系统扩展：alt-vrf 与 iBGP

> **本章目标**
>
> 讲清"把映射系统放进独立 VRF"这种扩展架构：`alt-vrf` 命令的官方语义、为什么 MR／MS／PITR 必须配它、`route-import database` 怎么从 RIB 导入本地 EID、以及 MS 与 MR 之间用 iBGP + `redistribute lisp` 交换 EID 前缀的机制。同时回答课堂上关于 802.1Q 子接口与 MAC 地址的疑问，并纠正 R4 配置里 `alt-vrf` 位置的问题。

### 10.1 为什么要把映射系统放进独立 VRF （课堂笔记 P17）

课堂笔记 P17 提出了一个架构演进：**把控制平面（映射系统）与数据平面（封装转发）在路由层面分开**——映射系统的报文走一个独立的 VRF（通常命名为 `LISP`），业务流量走另一个 VRF（`NATIVE`）。这种架构在 Cisco 文档里叫 **Alt-Native**。

**表 10-1　单一 VRF 与 Alt-Native 架构对比**

| 维度 | 单 VRF（第 6 章） | Alt-Native（本章） |
| --- | --- | --- |
| 控制面与数据面 | 混在同一个路由表里 | **分离**：映射系统走 LISP VRF，业务走 NATIVE VRF |
| MS 与 MR | 同一台设备（配置简单） | **可以分离到不同设备**，用 iBGP 在 LISP VRF 里交换 EID 前缀 |
| ITR 怎么找 MR | `ipv4 itr map-resolver <MR地址>` | **`ipv4 alt-vrf <VRF名>`**（也可两者都用） |
| EID 前缀来源 | 手工写 `database-mapping` | 可用 **`ipv4 route-import database`** 从 RIB 动态导入 |
| 适用场景 | 小规模、实验环境 | **多租户、需要控制面隔离、需要 EID 前缀动态同步** |

> **Alt-Native 的两个核心价值**
>
> ① **故障隔离**：映射系统的路由（iBGP）出问题不会影响业务转发，反之亦然；② **控制面可独立扩展**：MS 与 MR 可以分开放置、分别扩容，靠 iBGP 同步 EID 前缀——这正是 RFC 6836（LISP+ALT）"用 BGP 搭 overlay 索引网"思想在企业网里的落地。

### 10.2 802.1Q 子接口与包分类：回答"MAC 地址一样吗" （课堂笔记 P17）

> **课堂留白**
>
> 课堂笔记 P17 在讲子接口时留了一个问号："**MAC 地址一样吗？**"——即同一个物理口上开多个 802.1Q 子接口时，它们的 MAC 地址是否相同。下面给出答案。

> **答案：默认相同，靠 VLAN 标签区分**
>
> ① **子接口默认共享父接口（物理口）的 MAC 地址**——因为 MAC 地址是物理接口的属性，子接口只是逻辑划分。
> ② **区分不同子接口靠的是 802.1Q VLAN 标签**（4 字节，插在以太网头与 IP 头之间），**不是 MAC 地址**。
> ③ 如果确实需要不同的 MAC（例如某些交换机限制同一 MAC 学到多个 VLAN），可以在子接口上用 `mac-address <地址>` 单独指定。
> ④ **路由器把报文分到哪个 VRF，靠的是"接口 + VLAN 标签"的组合**（子接口绑定 VRF），与 MAC 无关。

**802.1Q 子接口 + VRF 绑定配置**

```
! 定义两个 VRF：LISP（映射系统）与 NATIVE（业务）
ip vrf LISP
 rd 100:1
 exit
ip vrf NATIVE
 rd 100:2
 exit
!
! 物理口不配地址，只开子接口
interface GigabitEthernet0/2
 no ip address
 no shutdown
!
! 子接口 1：VLAN 10，绑定 LISP VRF（映射系统流量）
interface GigabitEthernet0/2.10
 encapsulation dot1q 10
 ip vrf forwarding LISP
 ip address 172.16.10.1 255.255.255.0
!
! 子接口 2：VLAN 20，绑定 NATIVE VRF（业务流量）
interface GigabitEthernet0/2.20
 encapsulation dot1q 20
 ip vrf forwarding NATIVE
 ip address 192.168.12.2 255.255.255.0
! 注意：两个子接口的 MAC 地址默认都是 Gi0/2 的 MAC，
! 区分它们靠的是 dot1q 10 / dot1q 20 的 VLAN 标签
```

> **包分类的三条要点**
>
> ① 收到带 VLAN 10 标签的帧 → 进 `Gi0/2.10` → 查 **LISP VRF** 的路由表；带 VLAN 20 标签 → 进 `Gi0/2.20` → 查 **NATIVE VRF**。
> ② **同一台设备上不同 VRF 的路由表完全独立**，可以存在重叠地址。
> ③ 配置顺序易错点：**先 `ip vrf forwarding` 再 `ip address`**——因为绑定 VRF 会清空接口上已有的 IP 地址。**顺序反了地址会被清掉**。

### 10.3 alt-vrf 命令的官方语义 （补全）

Cisco 官方 LISP 命令参考对 `ipv4 alt-vrf` 的定义是：**配置 LISP 在"直接通过 ALT（替代逻辑拓扑）发送 IPv4 EID-to-RLOC 映射请求"时使用哪个 VRF**。命令形式是 `ipv4 alt-vrf <VRF名>`，在 `router lisp` 模式下配置；默认不引用任何 ALT VRF。

> **哪些角色必须配 alt-vrf（官方原话整理）**
>
> **"This command is required for all LISP devices that are connected to the ALT. Additionally, you must use the ipv4 alt-vrf command when configuring any LISP device as a map resolver (MR), map server (MS), or proxy ingress tunnel router (PITR)."**
> 即：**MR、MS、PITR 必须配 `ipv4 alt-vrf`**；**ITR 可以二选一**——用 `ipv4 itr map-resolver`（指向 MR 地址）或用 `ipv4 alt-vrf`（通过 ALT 逻辑拓扑发请求）。

**表 10-2　各角色对 alt-vrf 的要求**

| 角色 | 是否必须配 `ipv4 alt-vrf` | 替代方案 |
| --- | --- | --- |
| **MR** | **必须** | 无 |
| **MS** | **必须** | 无 |
| **PITR** | **必须** | 无 |
| **ITR** | 可选 | 用 `ipv4 itr map-resolver <MR地址>` 也可以 |
| ETR | 不需要（它只向 MS 注册） | 用 `ipv4 etr map-server <MS地址>` |

> **课堂示例勘误：R4 的 alt-vrf 位置**
>
> 课堂示例里把 R4 的 `ipv4 alt-vrf lisp` 写在了**全局配置模式**（`config`）下。**正确位置是 `router lisp` 模式（`config-router-lisp`）下**。官方命令参考明确：该命令在 **LISP configuration (config-router-lisp)** 模式下配置；并且 IOS XE 3.3.0S 起已经**从全局配置级别移除**、改到 LISP 配置模式。写错位置时命令会被拒绝或完全不生效。

### 10.4 route-import database：从 RIB 动态导入本地 EID （课堂笔记 P17-P18） （补全）

第 6 章的 `database-mapping` 是**手工静态**定义本地 EID。但站点内部路由会变（新增网段、OSPF 学到新前缀），手工维护太累。**`ipv4 route-import database` 让你把 RIB 里的路由动态导入成 LISP Database 条目**，自动与某个 locator-set 关联。

**表 10-3　route-import database 的命令形态**

| 命令 | 说明 |
| --- | --- |
| `ipv4 route-import database <协议> [route-map <名字>] locator-set <名字>` | 把指定协议（`connected`／`ospf`／`bgp`／`static`／`eigrp`／`isis`／`rip` 等）学到的路由导入为本地 EID 数据库条目，并关联到指定的 locator-set |
| `ipv4 route-import map-cache <协议> [route-map <名字>]` | 把 RIB 路由导入 **Map-Cache**（action send-map-request），用于 PITR 场景（第 9 章） |
| `ipv4 route-import maximum-prefix <数量>` | 限制导入的条目数，防止 RIB 过大把 LISP 数据库撑爆 |

> **两种 route-import 的区别（必考）**
>
> **`route-import database` 导入的是"我的 EID"**（ETR 注册用，永久）；**`route-import map-cache` 导入的是"对端的 EID"**（ITR／PITR 封装用，带 TTL）。
> 另外 Cisco 官方文档明确：**database-mapping 的优先级高于 map-cache**；同一个前缀若两边都导入，**database 生效**，map-cache 里该前缀带 `(self)` 标记且**不会作为 LISP 安装路由出现在路由表里**。

**用 route-import database 从 RIB 导入本地 EID**

```
! locator-set：定义这组 EID 用哪个 RLOC
router lisp
 locator-set A
  23.1.1.2 priority 1 weight 100
  exit
 ! 从 connected 路由导入，并用 route-map C2L 过滤
 ipv4 route-import database connected route-map C2L locator-set A
 ! 从 OSPF 路由导入，并用 route-map O2L 过滤
 ipv4 route-import database ospf 1 route-map O2L locator-set A
 ! 限制导入数量，防止 RIB 过大
 ipv4 route-import maximum-prefix 100
!
! route-map 决定"哪些前缀可以被导入成 EID"
route-map C2L permit 10
 match interface GigabitEthernet0/0
! 含义：只有 Gi0/0 的 connected 路由被导入（内网侧接口）
!
route-map O2L permit 10
 match ip address prefix-list EID-PREFIX
! 含义：只有 prefix-list 允许的 OSPF 路由被导入
```

> **为什么必须配 route-map 过滤**
>
> 如果不加过滤，**设备上所有 connected／OSPF 路由都会被导入成 EID**——包括 RLOC 侧接口的地址！后果是：**RLOC 地址被当成 EID 注册进映射系统**，既污染映射库，又可能造成"用 LISP 解析 RLOC"的循环依赖。**务必用 route-map 只导入内网侧（EID 空间）的前缀。**

### 10.5 MS 与 MR 之间：iBGP + redistribute lisp （课堂笔记 P18） （补全）

当 MS 与 MR 分离到不同设备时，MR 需要知道"哪个 EID 前缀该问哪个 MS"。做法是：**MS 把注册到的 EID 前缀通过 `redistribute lisp` 重分发进 LISP VRF 的 iBGP，MR 通过 iBGP 学到这些前缀**，于是 MR 就知道该把 Map-Request 转发给哪个 MS。

**R3（MS）与 R4（MR）的 Alt-Native 配置**

```
! ===== R3：MS，同时是 iBGP 的一端 =====
ip vrf LISP
 rd 100:1
 exit
!
router lisp
 site Site-A
  authentication-key 0 cisco
  eid-prefix 192.168.0.0/16 accept-more-specifics
  exit
 site Site-B
  authentication-key 0 cisco
  eid-prefix 192.168.0.0/16 accept-more-specifics
  exit
 ipv4 map-server
 ipv4 map-resolver
 ! MS 必须配 alt-vrf：告诉它映射系统走哪个 VRF
 ipv4 alt-vrf LISP
 exit
!
! iBGP：在 LISP VRF 里把注册到的 EID 前缀宣告给 MR
router bgp 100
 address-family ipv4 vrf LISP
  ! redistribute lisp：把 MS 注册表里的 EID 前缀重分发进 BGP
  redistribute lisp
  neighbor 172.16.10.4 remote-as 100
  neighbor 172.16.10.4 activate
  exit-address-family

! ===== R4：MR（独立设备），iBGP 的另一端 =====
ip vrf LISP
 rd 100:1
 exit
!
router lisp
 ipv4 map-resolver
 ! MR 必须配 alt-vrf（且必须在 router lisp 模式下，课堂示例写错位置）
 ipv4 alt-vrf LISP
 exit
!
router bgp 100
 address-family ipv4 vrf LISP
  neighbor 172.16.10.3 remote-as 100
  neighbor 172.16.10.3 activate
  exit-address-family
```

**表 10-4　Alt-Native 架构里每台设备的职责与必需命令**

| 设备 | 角色 | 必需命令 | 说明 |
| --- | --- | --- | --- |
| R2 | xTR（ITR+ETR） | `ipv4 itr`、`ipv4 etr`、`ipv4 etr map-server`、`ipv4 itr map-resolver` 或 `ipv4 alt-vrf` | ITR 二选一即可 |
| R3 | **MS** | `ipv4 map-server`、`site` 块、**`ipv4 alt-vrf LISP`** | 加上 BGP `redistribute lisp` 把 EID 前缀给 MR |
| R4 | **MR** | `ipv4 map-resolver`、**`ipv4 alt-vrf LISP`** | 通过 iBGP 学 EID 前缀 |
| R5 | xTR | 同 R2 | — |

> **为什么 MS 要 redistribute lisp**
>
> `redistribute lisp` 把 **MS 注册表里实际收到的 EID 前缀**（来自 ETR 的 Map-Register）重分发进 BGP。**这样 MR 学到的不是"MS 授权了哪些前缀"，而是"哪些前缀此刻真的有 ETR 注册"**——前者是静态配置，后者是动态状态。**这是 Alt-Native 架构里 MS 与 MR 同步信息的核心机制。**

### 10.6 xTR 侧的完整配置（R2）

**R2 在 Alt-Native 架构下的完整配置**

```
! ===== VRF 定义 =====
ip vrf LISP
 rd 100:1
 exit
ip vrf NATIVE
 rd 100:2
 exit
!
! ===== 接口：外网侧在 LISP VRF，内网侧在 NATIVE VRF =====
interface GigabitEthernet0/1
 ip vrf forwarding LISP
 ip address 23.1.1.2 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/0
 ip vrf forwarding NATIVE
 ip address 192.168.12.2 255.255.255.0
 no shutdown
!
! ===== LISP =====
router lisp
 locator-set A
  23.1.1.2 priority 1 weight 100
  exit
 ! 从 RIB 动态导入本地 EID（内网侧），关联 locator-set A
 ipv4 route-import database connected route-map C2L locator-set A
 ipv4 itr
 ipv4 etr
 ! ITR 用 alt-vrf（也可以用 ipv4 itr map-resolver，二选一）
 ipv4 alt-vrf LISP
 ipv4 etr map-server 3.3.3.3 key 0 cisco
 exit
!
! ===== route-map：只导入内网侧接口的 connected 路由 =====
route-map C2L permit 10
 match interface GigabitEthernet0/0
```

> **易错点：RLOC 接口放在哪个 VRF**
>
> 在 Alt-Native 架构里，**RLOC 侧接口要放进 LISP VRF**（因为封装后的报文要走 LISP VRF 的路由表，且映射系统的报文也在这个 VRF 里）。**内网侧（EID）接口放进 NATIVE VRF**。
> 配错的表现：`show ip route vrf LISP` 里没有去往对端 RLOC 的路由，封装后的报文无处可去。

### 10.7 验证与排错

**Alt-Native 架构的验证命令**

```
! ① 确认 alt-vrf 生效
R4# show ip lisp
! 期望：能看到 ALT VRF / alt-vrf 相关配置行

! ② 确认 route-import database 导入成功
R2# show ip lisp database
! 期望：能看到从 RIB 导入的 EID 前缀，Producer 标记为 route-import

! ③ 确认 MS 把 EID 前缀通过 iBGP 给了 MR
R4# show ip route vrf LISP
! 期望：能看到去往各 EID 前缀的 BGP 路由，下一跳指向 MS（R3）
R4# show bgp vpnv4 vrf LISP
! 期望：能看到 EID 前缀的 BGP 条目，来源是 redistribute lisp

! ④ 确认 MR 能解析
R4# show ip lisp map-cache
! 期望：能正常解析出对端 EID 的映射

! ⑤ 端到端验证
R1# ping 192.168.6.6 source 192.168.1.1
! 期望：成功
```

**表 10-5　Alt-Native 常见故障**

| 现象 | 原因 | 验证 | 修复 |
| --- | --- | --- | --- |
| `alt-vrf` 不生效 | **写在了全局模式**（课堂示例的错误） | `show run | s router lisp` | 移到 `router lisp` 模式下 |
| MR 学不到 EID 前缀 | MS 没配 `redistribute lisp`；或 iBGP 邻居没建起来 | `show bgp vpnv4 vrf LISP`、`show ip route vrf LISP` | 补 `redistribute lisp`；检查邻居与 `activate` |
| 导入的 EID 包含 RLOC 地址 | `route-import database` 没配 route-map 过滤 | `show ip lisp database` | 加 route-map，只匹配内网侧接口／前缀 |
| 封装后报文无处可去 | RLOC 侧接口放错 VRF | `show ip route vrf LISP` | 把 RLOC 接口放进 LISP VRF |
| 子接口配完地址丢了 | 先配了 `ip address` 再配 `ip vrf forwarding` | `show run interface` | 先 `ip vrf forwarding` 再 `ip address` |
| 导入条目过多 | RIB 太大，没限制 | `show ip lisp database` 看条目数 | 配 `ipv4 route-import maximum-prefix`；收紧 route-map |

本章小结

1.  **Alt-Native**：把映射系统（控制面）放进独立 VRF（`LISP`），业务走 `NATIVE`，实现故障隔离与控制面独立扩展。
2.  **802.1Q 子接口默认共享父接口 MAC**，区分靠 **VLAN 标签**；包进哪个 VRF 由"接口 + VLAN"决定。配置顺序：**先 `ip vrf forwarding` 再 `ip address`**。
3.  **`ipv4 alt-vrf <VRF>` 必须在 `router lisp` 模式下配置**（课堂示例写在全局模式是错的）；**MR、MS、PITR 必须配**，ITR 可用 `ipv4 itr map-resolver` 替代。
4.  **`ipv4 route-import database <协议> [route-map] locator-set <名字>`**：从 RIB 动态导入本地 EID；**必须配 route-map 过滤**，否则 RLOC 地址也会被当成 EID 注册。
5.  **`route-import database`（我的 EID，ETR 注册用）与 `route-import map-cache`（对端 EID，ITR／PITR 封装用）是两回事**；database 优先级高于 map-cache。
6.  **MS 用 BGP `redistribute lisp` 把"实际收到注册的 EID 前缀"通过 iBGP 传给 MR**——MR 学到的是动态状态而非静态授权。
7.  Alt-Native 架构里 **RLOC 侧接口放 LISP VRF、EID 侧接口放 NATIVE VRF**。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：`ipv4 alt-vrf` 的官方语义是什么？哪些角色必须配它？

官方定义：**配置 LISP 在"直接通过 ALT（替代逻辑拓扑）发送 IPv4 EID-to-RLOC 映射请求"时使用哪个 VRF**。命令形式 `ipv4 alt-vrf <VRF名>`，**在 `router lisp` 模式下配置**，默认不引用任何 ALT VRF。

**为什么：** **MR、MS、PITR 必须配**（官方原话）；**ITR 可以二选一**——用 `ipv4 itr map-resolver` 或 `ipv4 alt-vrf`。ETR 不需要（它只向 MS 注册）。

#### 问：课堂示例里 R4 的 `alt-vrf` 错在哪里？

写在了**全局配置模式**下。**正确位置是 `router lisp` 模式（`config-router-lisp`）**。

**为什么：** 官方命令参考明确该命令在 LISP configuration 模式下配置，并且 IOS XE 3.3.0S 起已从全局配置级别移除。写错位置时命令会被拒绝或完全不生效。

#### 问：同一物理口上的 802.1Q 子接口，MAC 地址一样吗？路由器靠什么区分它们？

**默认一样**——子接口共享父接口（物理口）的 MAC 地址。**区分靠 802.1Q VLAN 标签**（4 字节，插在以太网头与 IP 头之间），不是 MAC。

**为什么：** 需要不同 MAC 时可在子接口上用 `mac-address` 单独指定。**报文进哪个 VRF 由"接口 + VLAN 标签"决定**，与 MAC 无关。

#### 问：配置子接口时，`ip vrf forwarding` 与 `ip address` 的顺序为什么重要？

必须**先 `ip vrf forwarding` 再 `ip address`**，因为绑定 VRF 会**清空接口上已有的 IP 地址**。顺序反了地址会被清掉。

**为什么：** 这是 VRF 配置里最常见的坑之一。配完用 `show run interface` 确认地址还在。

#### 问：`route-import database` 与 `route-import map-cache` 有什么区别？

**`route-import database` 导入的是"我的 EID"**（ETR 注册用，永久生效）；**`route-import map-cache` 导入的是"对端的 EID"**（ITR／PITR 封装用，action 为 send-map-request）。

**为什么：** Cisco 官方文档明确：**database-mapping 优先级高于 map-cache**；同一前缀两边都导入时 database 生效，map-cache 里该前缀带 `(self)` 标记且不会作为 LISP 安装路由出现在路由表里。

#### 问：为什么 `route-import database` 必须配 route-map 过滤？

因为不加过滤时**设备上所有 connected／OSPF 路由都会被导入成 EID**，包括 RLOC 侧接口地址。后果是 **RLOC 地址被当成 EID 注册进映射系统**，污染映射库，还可能造成"用 LISP 解析 RLOC"的循环依赖。

**为什么：** 正确做法：用 `match interface` 只匹配内网侧接口，或用 prefix-list 只匹配 EID 空间前缀。

#### 问：MS 上的 `redistribute lisp` 在 BGP 里做什么？MR 学到的是什么？

它把 **MS 注册表里实际收到的 EID 前缀**（来自 ETR 的 Map-Register）重分发进 LISP VRF 的 iBGP。**MR 学到的不是"MS 授权了哪些前缀"，而是"哪些前缀此刻真的有 ETR 注册"**——前者是静态配置，后者是动态状态。

**为什么：** 这是 Alt-Native 架构里 MS 与 MR 同步信息的核心机制。验证：`show bgp vpnv4 vrf LISP` 与 `show ip route vrf LISP`。

#### 问：Alt-Native 架构里 RLOC 侧接口与 EID 侧接口分别放哪个 VRF？放错会怎样？

**RLOC 侧接口放 LISP VRF**（封装后的报文要走 LISP VRF 路由表，映射系统报文也在这个 VRF）；**EID 侧接口放 NATIVE VRF**。

**为什么：** 放错的表现：`show ip route vrf LISP` 里没有去往对端 RLOC 的路由，**封装后的报文无处可去**。

#### 问：Alt-Native 架构相比单 VRF 有哪两个核心价值？

① **故障隔离**：映射系统的路由（iBGP）出问题不影响业务转发，反之亦然；② **控制面可独立扩展**：MS 与 MR 可以分开放置、分别扩容，靠 iBGP 同步 EID 前缀。

**为什么：** 这正是 RFC 6836（LISP+ALT）"用 BGP 搭 overlay 索引网"思想在企业网里的落地。

## 11 Instance-ID 与 EID-Table

> **本章目标**
>
> 把 Instance-ID 与 EID-Table 讲透：它们各自是什么、怎么在报文里携带、怎么在设备上配置（经典 IOS 与新版 IOS-XE 两种形态）、MS 上怎么按实例授权、以及"同一个 EID 前缀出现在两个 VRF 里"这种地址重叠场景怎么配通。这是第 12 章综合实验的前置知识。

### 11.1 两个核心概念 （课堂笔记 P20） （补全）

**表 11-1　Instance 与 EID-Table**

| 概念 | 是什么 | 怎么配 | 类比 |
| --- | --- | --- | --- |
| **Instance（实例）** | 一套**独立的 EID 地址空间**，用 24 位的 Instance-ID 标识 | 在 `eid-table` 里指定 `instance-id` | 就像"同一个物理网络上的第 N 套客户地址" |
| **EID-Table** | 把一个 **VRF（或默认表）与一个 Instance-ID 绑定**，决定"这个 VRF 里的 EID 属于哪个实例" | `eid-table vrf <名字> instance-id <ID>`
`eid-table default instance-id 0` | 就像"把某张路由表挂到某个实例上" |

> **一句话抓住关系**
>
> **Instance-ID 是"地址空间的编号"，EID-Table 是"把 VRF 挂到这个编号上"。**一个 VRF 只能对应一个 Instance-ID；不同 VRF 用不同 Instance-ID，就可以在同一套 RLOC 上并存多套互相重叠的 EID 空间。**默认 VRF 对应 instance-id 0**——第 6 章的实验全部跑在默认表上，所以你从没见过 `eid-table` 这条命令。

### 11.2 为什么需要：三个真实场景 （补全）

RFC 9300 §8 明确列出了需要隔离的三种情况：**地址重叠（overlapping addresses）、流量隔离策略（traffic isolation policies）、多租户虚拟化（multi-tenant virtualization）**。

**表 11-2　需要 Instance-ID 的三个场景**

| 场景 | 具体表现 | 传统做法的痛点 | LISP 的做法 |
| --- | --- | --- | --- |
| **地址重叠** | 并购后两个公司都用 `10.1.1.0/24`；或两个业务线各用一套私有地址 | 必须 NAT 或重新编号，配置与策略全改 | 两个 VRF 各自绑定不同 Instance-ID，**同一个 `10.1.1.0/24` 在两套实例里互不干扰** |
| **流量隔离** | 生产网与测试网必须严格隔离，但共用同一套 underlay | 需要物理隔离或复杂 ACL | 不同 Instance-ID + 不同 VRF，**ETR 解封装时用 Instance-ID 作为表标识**，天然隔离 |
| **多租户** | 云服务商在同一套物理网络上给每个租户一套独立地址空间 | 每个租户一套 overlay，成本高 | 一个 underlay + N 个 Instance-ID，**租户之间靠实例隔离** |

> **RFC 9300 的三条硬性约束**
>
> ① **源 EID 与目的 EID 必须属于同一个 Instance ID**（否则无法互通）。
> ② **Instance ID 不受保护**——路径上的攻击者可以修改它，从而让两个逻辑隔离的 VLAN 互通。**所以不要把 Instance-ID 当作安全边界**，隔离要配合 VRF 自身机制与加密。
> ③ **Instance ID 不应用于重叠的 IPv6 EID 地址**。

### 11.3 报文里怎么携带：I 位与 24 位 Instance ID

**LISP 头里携带 Instance ID 的两种编码**

```
! ① 默认场景：I 位为 0，整个第二个 32 位字都是 LSB（或全 0）
 0                   1                   2                   3
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|N|L|E|V|I|R|K|K|            Nonce/Map-Version                  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                      Locator-Status-Bits                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

! ② 启用 Instance ID：I 位为 1，高 24 位是 Instance ID，低 8 位才是 LSB
 0                   1                   2                   3
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|N|L|E|V|I|R|K|K|            Nonce/Map-Version                  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 Instance ID                   |     LSBs      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**表 11-3　Instance ID 在数据面与控制面的作用**

| 环节 | Instance ID 的作用 |
| --- | --- |
| **ITR 封装** | 把本地 EID-Table 对应的 24 位 Instance ID 写进 LISP 头，**I 位置 1** |
| **ETR 解封装** | 用 LISP 头里的 Instance ID **作为表标识**，定位"用哪张转发表查内层目的 EID"（RFC 9300 §8 原话） |
| **Map-Request／Map-Reply** | 请求与应答里带 Instance ID，**保证查询与应答在同一套地址空间里** |
| **MS 注册授权** | MS 的 `eid-prefix instance-id <ID> <前缀>` 精确授权"哪个实例的哪个前缀" |

> **一个实例可以大到什么程度**
>
> Instance ID 是 **24 位**，范围 `0`～`16777215`（约 1677 万）。RFC 9300 举了个直观例子：**802.1Q VLAN 标签或 VPN 标识都可以直接拿来当 24 位 Instance ID**——因为 VLAN ID 是 12 位、VPN ID 通常也在 24 位以内。**默认 0**，对应默认 VRF。

### 11.4 eid-table 的两种命令形态 （补全）

**表 11-4　经典 IOS 与新版 IOS-XE 的配置形态**

| 形态 | 命令 | 配置模式 | 适用版本 |
| --- | --- | --- | --- |
| **经典 IOS** | `eid-table vrf <VRF名> instance-id <ID>`
`eid-table default instance-id 0` | `router lisp` → 进入 `config-router-lisp-eid-table` 子模式 | IOS 15.x、多数 IOS-XE |
| **新版 IOS-XE** | `instance-id <ID>` → `service ipv4` → `eid-table {default | vrf <名字>}` | `router lisp` → `config-router-lisp-inst` → `config-router-lisp-inst-serv-ipv4` | Catalyst 9000 系列、较新 IOS-XE（SD-Access 场景） |

**两种形态的等价配置（以 VRF A、instance-id 1 为例）**

```
! ===== 经典 IOS 形态 =====
router lisp
 eid-table vrf A instance-id 1
  database-mapping 10.1.1.0/24 23.1.1.2 priority 1 weight 100
  ipv4 etr map-server 3.3.3.3 key 0 A-key
  ipv4 itr map-resolver 3.3.3.3
  exit
 ipv4 itr
 ipv4 etr

! ===== 新版 IOS-XE 形态（instance-id 子模式）=====
router lisp
 instance-id 1
  service ipv4
   eid-table vrf A
   database-mapping 10.1.1.0/24 23.1.1.2 priority 1 weight 100
   ipv4 etr map-server 3.3.3.3 key 0 A-key
   ipv4 itr map-resolver 3.3.3.3
   exit-service-ipv4
  exit-instance-id
 ipv4 itr
 ipv4 etr
```

> **易错点：哪些命令写在 eid-table 里、哪些写在外面**
>
> 以 Cisco 官方的共享模型配置为例：**`database-mapping`、`ipv4 etr map-server`（含密钥）、`ipv4 itr map-resolver` 写在 `eid-table` 子模式里**——这样**密钥只关联到这个实例、这个 VPN**（官方原话："the authentication key is associated only with this instance ID, within this VPN"）；**`ipv4 itr` 与 `ipv4 etr` 写在 `router lisp` 层**（对所有实例生效）。
> **不同版本对"哪些命令必须在 eid-table 下"的规定不完全一致**，实验时以设备 `?` 补全为准。

### 11.5 MS 侧：按实例精确授权

**MS 上按 Instance-ID 授权 EID 前缀**

```
router lisp
 ! 站点 A：同一个 EID 前缀在两个实例里各授权一次
 site Site-A
  authentication-key A-key
  eid-prefix instance-id 1 10.1.1.0/24 accept-more-specifics
  eid-prefix instance-id 2 10.1.1.0/24 accept-more-specifics
  exit
 ! 站点 B
 site Site-B
  authentication-key B-key
  eid-prefix instance-id 1 10.1.1.0/24 accept-more-specifics
  eid-prefix instance-id 2 10.1.1.0/24 accept-more-specifics
  exit
 ipv4 map-server
 ipv4 map-resolver
```

> **语法要点**
>
> `eid-prefix instance-id <ID> <前缀> [accept-more-specifics]`——**`instance-id` 关键字在前，前缀在后**。同一个前缀在不同实例里**各写一行**（因为它们是两套独立的地址空间）。
> Cisco 官方共享模型示例里，MS 的同一个 site 可以同时授权 IPv4 与 IPv6 前缀、多个实例：`eid-prefix instance-id 101 192.168.1.0/24` 与 `eid-prefix instance-id 101 2001:DB8:A:A::/64` 并存。

> **安全提醒：密钥按实例隔离**
>
> 把 `ipv4 etr map-server ... key` 写在 `eid-table` 子模式里，可以让**不同实例用不同密钥**。这样即使某个实例的密钥泄露，攻击者也无法冒充其他实例注册。**多租户场景务必这样做。**

### 11.6 完整示例：两个 VRF 用同一个 EID 前缀

这是第 12 章综合实验的核心形态。先用最简版本讲清楚原理：**VRF A 与 VRF B 都用 `10.1.1.0/24`，靠 instance-id 1 与 2 隔离。**

**图 11-1　两个 VRF 共用同一 EID 前缀**

```mermaid
flowchart LR
  subgraph R2BOX["R2 xTR"]
    VA["VRF A<br/>instance-id 1<br/>EID 10.1.1.0/24"]
    VB["VRF B<br/>instance-id 2<br/>EID 10.1.1.0/24"]
  end
  subgraph R5BOX["R5 xTR"]
    VA2["VRF A<br/>instance-id 1<br/>EID 10.1.1.0/24"]
    VB2["VRF B<br/>instance-id 2<br/>EID 10.1.1.0/24"]
  end
  MS["R3 MS + MR<br/>按实例分别授权<br/>instance-id 1 与 2"]
  VA ---|"LISP 头 IID 1"| MS
  VB ---|"LISP 头 IID 2"| MS
  MS ---|"LISP 头 IID 1"| VA2
  MS ---|"LISP 头 IID 2"| VB2
```

关键：**同一个 `10.1.1.0/24` 在两个实例里各有一条独立映射**。ETR 解封装时用 LISP 头里的 Instance ID 决定查 VRF A 还是 VRF B 的路由表，所以不会串。

**R2 上两个 VRF 的完整配置**

```
! ===== VRF 定义 =====
ip vrf A
 rd 100:1
 exit
ip vrf B
 rd 100:2
 exit
!
! ===== 接口：内网侧分别进两个 VRF =====
interface GigabitEthernet0/0
 ip vrf forwarding A
 ip address 10.1.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/2
 ip vrf forwarding B
 ip address 10.1.1.1 255.255.255.0
! 注意：两个接口地址完全相同，靠 VRF 隔离
 no shutdown
!
! ===== LISP：两个 eid-table，各绑一个实例 =====
router lisp
 locator-set A
  23.1.1.2 priority 1 weight 100
  exit
 locator-set B
  23.1.1.2 priority 1 weight 100
  exit
 ! VRF A -> instance-id 1
 eid-table vrf A instance-id 1
  database-mapping 10.1.1.0/24 locator-set A
  ipv4 etr map-server 3.3.3.3 key 0 A-key
  ipv4 itr map-resolver 3.3.3.3
  exit
 ! VRF B -> instance-id 2
 eid-table vrf B instance-id 2
  database-mapping 10.1.1.0/24 locator-set B
  ipv4 etr map-server 3.3.3.3 key 0 B-key
  ipv4 itr map-resolver 3.3.3.3
  exit
 ipv4 itr
 ipv4 etr
```

> **为什么两个 VRF 可以用同一个 RLOC**
>
> 因为 **RLOC 空间与 EID 空间是两套独立的地址空间**。两个 VRF 的 EID 相同（`10.1.1.0/24`），但它们的 RLOC 可以完全相同（同一条上行链路 `23.1.1.2`）——**靠 Instance ID 区分"这包属于哪套 EID 空间"**。这正是 LISP 多租户架构的核心：**一套 underlay，N 套 EID 空间。**

### 11.7 验证与排错

**Instance-ID 场景的验证命令**

```
! ① 确认 eid-table 与实例绑定
R2# show ip lisp eid-table
! 期望：能看到 VRF A -> instance-id 1、VRF B -> instance-id 2 的绑定关系

! ② 按实例看本地 Database
R2# show ip lisp database eid-table vrf A
! 或新版：show lisp instance-id 1 ipv4 database
! 期望：能看到 10.1.1.0/24 -> 23.1.1.2 的映射，Instance ID 显示为 1

! ③ 按实例看 Map-Cache
R2# show ip lisp map-cache eid-table vrf A
! 或新版：show lisp instance-id 1 ipv4 map-cache
! 期望：能看到对端在 instance-id 1 里的映射

! ④ 在 MS 上确认按实例注册
R3# show lisp site
! 期望：同一个 10.1.1.0/24 出现两次，Instance ID 分别是 1 和 2
R3# show lisp site Site-A instance-id 1
! 期望：只看该站点在 instance-id 1 里的注册

! ⑤ 端到端验证（必须指定 VRF 与源）
R2# ping vrf A 10.1.1.5 source 10.1.1.1
! 期望：成功，且走 instance-id 1
R2# ping vrf B 10.1.1.5 source 10.1.1.1
! 期望：成功，且走 instance-id 2（与上一条互不干扰）

! ⑥ 抓包确认 LISP 头里的 Instance ID
R2# monitor capture CAP interface Gi0/1 both match udp host 45.1.1.5 port 4341
! 期望：LISP 头 I 位为 1，第二个 32 位字的高 24 位是 1 或 2
```

**表 11-5　Instance-ID 场景常见故障**

| 现象 | 原因 | 验证 | 修复 |
| --- | --- | --- | --- |
| MS 上同一个前缀只注册了一次 | MS 的 `eid-prefix` 只写了一个实例 | `show lisp site` | 补 `eid-prefix instance-id <另一个ID> ...` |
| 两个 VRF 互相串通 | 两个 VRF 绑了同一个 Instance-ID | `show ip lisp eid-table` | 改成不同的 Instance-ID |
| 能封装但解封装后找不到路由 | 对端 ETR 上该 Instance-ID 没有对应的 VRF／路由 | 对端 `show ip lisp eid-table`、`show ip route vrf` | 补对端的 eid-table 与 VRF 路由 |
| 密钥错误导致注册被拒 | 不同实例用了同一个密钥但写在 router lisp 层 | `show run | s router lisp` | 把 `ipv4 etr map-server ... key` 写进各自 eid-table |
| 命令报错 | 该版本要求用 `instance-id` 子模式 | `router lisp` 下敲 `?` | 改用新版形态 |
| 抓包发现 I 位为 0 | 设备没启用 Instance-ID（走的是默认实例） | 抓包看 LISP 头 | 确认 eid-table 配置正确且流量确实走该 VRF |

本章小结

1.  **Instance-ID 是 24 位的"地址空间编号"，EID-Table 是"把 VRF 挂到某个编号上"**；默认 VRF 对应 instance-id 0。
2.  三个使用场景：**地址重叠、流量隔离、多租户**（RFC 9300 §8）。
3.  三条硬性约束：**源与目的 EID 必须同属一个 Instance ID；Instance ID 不受保护（不是安全边界）；不应用于重叠的 IPv6 EID**。
4.  报文里：**I 位置 1**，第二个 32 位字**高 24 位是 Instance ID**、低 8 位是 LSB；**ETR 用它作为表标识定位转发表**。
5.  配置两种形态：经典 IOS 的 `eid-table vrf X instance-id N`；新版 IOS-XE 的 `instance-id N` → `service ipv4` → `eid-table`。
6.  **`database-mapping`、`ipv4 etr map-server`（含密钥）、`ipv4 itr map-resolver` 写在 eid-table 子模式**（密钥按实例隔离）；`ipv4 itr`／`ipv4 etr` 写在 router lisp 层。
7.  MS 侧：`eid-prefix instance-id <ID> <前缀> [accept-more-specifics]`，**同一前缀在不同实例里各写一行**。
8.  **两个 VRF 可以用同一个 EID 前缀、甚至同一个 RLOC**，靠 Instance-ID 区分——这就是 LISP 多租户架构的核心。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：Instance-ID 与 EID-Table 各自是什么？它们是什么关系？

**Instance-ID 是 24 位的"独立 EID 地址空间编号"**；**EID-Table 是"把一个 VRF（或默认表）与一个 Instance-ID 绑定"**。

**为什么：** 一个 VRF 只能对应一个 Instance-ID；不同 VRF 用不同 Instance-ID，就可以在同一套 RLOC 上并存多套互相重叠的 EID 空间。**默认 VRF 对应 instance-id 0**。

#### 问：RFC 9300 列出的三种需要隔离的场景是什么？它对 Instance-ID 有哪三条硬性约束？

三种场景：**地址重叠、流量隔离策略、多租户虚拟化**。

**为什么：** 三条约束：① **源 EID 与目的 EID 必须属于同一个 Instance ID**；② **Instance ID 不受保护**（路径上攻击者可修改它），**不要当作安全边界**；③ **不应用于重叠的 IPv6 EID 地址**。

#### 问：启用 Instance-ID 后，LISP 头的第二个 32 位字怎么编码？ETR 拿它做什么？

**I 位置 1**，第二个 32 位字的**高 24 位是 Instance ID，低 8 位是 Locator-Status-Bits**（LSB 从 32 位缩减为 8 位）。

**为什么：** RFC 9300 §8：**ETR 解封装时用 Instance ID 作为表标识，定位用哪张转发表查内层目的 EID**——这正是多实例不会串的关键。

#### 问：经典 IOS 与新版 IOS-XE 配置 eid-table 的命令形态有什么不同？

经典 IOS：`router lisp` 下 `eid-table vrf A instance-id 1`，进入 `config-router-lisp-eid-table` 子模式。新版 IOS-XE：`instance-id 1` → `service ipv4` → `eid-table {default | vrf A}`。

**为什么：** 不同版本对"哪些命令必须在 eid-table 下"的规定不完全一致，**实验时以设备 `?` 补全为准**。

#### 问：哪些命令应该写在 eid-table 子模式里？写在 router lisp 层有什么问题？

**`database-mapping`、`ipv4 etr map-server`（含密钥）、`ipv4 itr map-resolver` 写在 eid-table 子模式里**；`ipv4 itr` 与 `ipv4 etr` 写在 `router lisp` 层。

**为什么：** 官方原话：把 map-server 与密钥写在 eid-table 子模式里，**"the authentication key is associated only with this instance ID, within this VPN"**——即密钥按实例隔离。写在 router lisp 层则所有实例共用同一个密钥，多租户场景下安全性差。

#### 问：MS 上怎么按实例授权 EID 前缀？同一个前缀在两个实例里要写几行？

语法是 `eid-prefix instance-id <ID> <前缀> [accept-more-specifics]`——**`instance-id` 关键字在前、前缀在后**。同一个前缀在两个实例里**各写一行**（它们是两套独立地址空间）。

**为什么：** 验证：`show lisp site` 里同一个 `10.1.1.0/24` 应该出现两次，Instance ID 分别是 1 和 2。

#### 问：两个 VRF 能不能用同一个 EID 前缀？能不能用同一个 RLOC？为什么？

**都可以**。两个 VRF 的 EID 可以完全相同（如都是 `10.1.1.0/24`），RLOC 也可以完全相同（同一条上行链路）。

**为什么：** 因为 **RLOC 空间与 EID 空间是两套独立的地址空间**，靠 Instance ID 区分"这包属于哪套 EID 空间"。这就是 LISP 多租户架构的核心：**一套 underlay，N 套 EID 空间**。

#### 问：抓包时怎么确认 Instance-ID 真的生效了？

看 LISP 头：**I 位必须为 1**，第二个 32 位字的**高 24 位就是 Instance ID**（如 1 或 2）。如果 I 位为 0，说明流量走的是默认实例（instance-id 0），Instance-ID 没生效。

**为什么：** 配合 `show ip lisp map-cache eid-table vrf A`（或新版 `show lisp instance-id 1 ipv4 map-cache`）可以交叉验证。

## 12 LISP + DMVPN 综合实验

> **本章目标**
>
> 把前面所有知识串成一个完整的企业级设计：**DMVPN 提供加密的 underlay，LISP 提供多租户 overlay**。重点讲清两件事：① RLOC 到底该用哪个地址（Tunnel0 还是物理口）；② 两个 VRF 共用同一个 `10.1.1.0/24` 时的完整配置与验证。最后纠正课堂笔记里重复的 `clear` 命令。

### 12.1 为什么要把 LISP 和 DMVPN 放一起 （补全）

**表 12-1　DMVPN 与 LISP 各自解决什么问题**

| 维度 | DMVPN（IKEv2 + mGRE + NHRP） | LISP |
| --- | --- | --- |
| 解决什么 | **加密的 underlay**：分支与总部之间建立 IPsec 保护的多点 GRE 隧道 | **多租户 overlay**：EID／RLOC 分离、地址重叠隔离、按实例分表 |
| 地址角色 | Tunnel0 地址是 underlay 的一部分 | EID 是业务地址，RLOC 是网络位置 |
| 拓扑发现 | NHRP（Next Hop Resolution Protocol）负责分支间直接建邻 | 映射系统（MS／MR）负责 EID→RLOC 解析 |
| 两者结合的价值 | **一套加密的 underlay + N 套互相重叠的 EID 空间**：既保证传输安全，又实现多租户／并购后的地址重叠共存，而且新增租户只加一个 eid-table，不用动 underlay |

> **为什么 RLOC 的选择很关键**
>
> LISP 的 RLOC 必须是 **underlay 可路由的地址**。在 DMVPN 架构里有两个候选：
> ① **Tunnel0 的地址**——这样 LISP 封装后的报文走 DMVPN 隧道，**得到 IPsec 加密保护**；但需要注意**双重封装**（LISP + mGRE + IPsec）带来的 MTU 压力。
> ② **物理口（underlay）的地址**——封装后的报文走普通路由，**不经过 IPsec**，性能好但没有加密。
> **生产环境通常选 ①**（安全优先），并在设计阶段就算清 MTU（见 12.7 节）。

### 12.2 拓扑与地址规划 （课堂笔记 P21）

**图 12-1　LISP + DMVPN 综合实验拓扑**

```mermaid
flowchart LR
  subgraph HUB["总部 Hub"]
    R1["R1 Hub xTR<br/>Tunnel0 172.16.1.1<br/>VRF A instance-id 1<br/>VRF B instance-id 2<br/>EID 10.1.1.0/24"]
  end
  subgraph SPOKE["分支 Spoke"]
    R2["R2 Spoke xTR<br/>Tunnel0 172.16.1.2<br/>route-import database connected"]
    R3["R3 Spoke xTR<br/>Tunnel0 172.16.1.3<br/>route-import database connected"]
  end
  MS["MS + MR<br/>3.3.3.3<br/>按 instance-id 1 与 2 分别授权"]
  R1 ---|"mGRE + IPsec<br/>DMVPN"| R2
  R1 ---|"mGRE + IPsec<br/>DMVPN"| R3
  R2 ---|"mGRE + IPsec<br/>分支间直通"| R3
  R1 -.->|"注册与解析"| MS
  R2 -.->|"注册与解析"| MS
  R3 -.->|"注册与解析"| MS
```

关键设计：**VRF A 与 VRF B 都使用 `10.1.1.0/24` 作为 EID**，靠 instance-id 1 与 2 隔离；**RLOC 用 DMVPN 的 Tunnel0 地址**，让 LISP 封装后的流量走加密隧道。

**表 12-2　综合实验地址规划**

| 设备 | Tunnel0（RLOC） | VRF A（instance-id 1） | VRF B（instance-id 2） |
| --- | --- | --- | --- |
| R1（Hub） | `172.16.1.1/24` | `10.1.1.0/24` | `10.1.1.0/24`（**与 A 相同**） |
| R2（Spoke） | `172.16.1.2/24` | `10.1.1.0/24` | `10.1.1.0/24` |
| R3（Spoke） | `172.16.1.3/24` | `10.1.1.0/24` | `10.1.1.0/24` |
| MS／MR | `3.3.3.3` | 按 instance-id 分别授权 `10.1.1.0/24` |

### 12.3 Hub（R1）完整配置 （课堂笔记 P21）

**R1：VRF + IKEv2/IPsec + DMVPN + LISP 全套配置**

```
! ===== ① VRF 定义 =====
ip vrf A
 rd 100:1
 exit
ip vrf B
 rd 100:2
 exit
!
! ===== ② IKEv2 + IPsec profile（DMVPN 的加密基础）=====
crypto ikev2 proposal PROP
 encryption aes-cbc-256
 integrity sha256
 group 14
!
crypto ikev2 policy POL
 proposal PROP
!
crypto ikev2 keyring KR
 peer SPOKES
  address 0.0.0.0 0.0.0.0
  pre-shared-key cisco123
!
crypto ikev2 profile IKEV2-PROF
 match identity remote address 0.0.0.0 0.0.0.0
 identity local address 172.16.1.1
 authentication remote pre-share
 authentication local pre-share
 keyring local KR
!
crypto ipsec transform-set TS esp-aes 256 esp-sha256-hmac
 mode transport
!
crypto ipsec profile IPSEC-PROF
 set transform-set TS
 set pfs group14
 set ikev2-profile IKEV2-PROF
!
! ===== ③ DMVPN Tunnel0（RLOC 就在这里）=====
interface Tunnel0
 ip address 172.16.1.1 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip nhrp map multicast dynamic
 ip nhrp network-id 100
 ip nhrp shortcut
 tunnel source GigabitEthernet0/1
 tunnel mode gre multipoint
 tunnel protection ipsec profile IPSEC-PROF
!
! ===== ④ 内网接口：两个 VRF 都用 10.1.1.0/24 =====
interface GigabitEthernet0/0
 ip vrf forwarding A
 ip address 10.1.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/2
 ip vrf forwarding B
 ip address 10.1.1.1 255.255.255.0
 no shutdown
!
! ===== ⑤ LISP：两个 eid-table，各绑一个实例 =====
router lisp
 locator-set A
  172.16.1.1 priority 1 weight 100
  exit
 locator-set B
  172.16.1.1 priority 1 weight 100
  exit
 eid-table vrf A instance-id 1
  database-mapping 10.1.1.0/24 locator-set A
  ipv4 etr map-server 3.3.3.3 key 0 A-key
  ipv4 itr map-resolver 3.3.3.3
  exit
 eid-table vrf B instance-id 2
  database-mapping 10.1.1.0/24 locator-set B
  ipv4 etr map-server 3.3.3.3 key 0 B-key
  ipv4 itr map-resolver 3.3.3.3
  exit
 ipv4 itr
 ipv4 etr
```

**表 12-3　Hub 配置的关键点**

| 配置块 | 关键点 | 易错点 |
| --- | --- | --- |
| VRF 定义 | 两个 VRF 的 RD 不同（`100:1`／`100:2`），**RD 必须唯一** | RD 重复会导致 VPN 路由冲突 |
| IKEv2 profile | Hub 用 `match identity remote address 0.0.0.0 0.0.0.0` 接受任意 spoke；`identity local address` 指向 Tunnel0 地址 | `identity local` 必须是 spoke 能到达的地址 |
| IPsec profile | `mode transport`（DMVPN 用传输模式，节省 20 字节）；`set ikev2-profile` 关联 | 误用 tunnel 模式会多一层 IP 头，MTU 更紧张 |
| Tunnel0 | **RLOC 地址在这里**；`ip mtu 1400` 预留封装空间；`ip nhrp map multicast dynamic` 让 spoke 能动态注册 | **MTU 是头号杀手**——LISP（36）+ mGRE（4）+ IPsec 传输模式（约 24～40）已经吃掉几十字节 |
| 内网接口 | 两个 VRF 的**地址完全相同**，靠 VRF 隔离 | 先 `ip vrf forwarding` 再 `ip address`（顺序反了地址会被清掉） |
| LISP eid-table | 两个实例的 `database-mapping` **指向同一个 EID 前缀**，但 locator-set 与密钥各自独立 | 密钥写在 eid-table 里才能按实例隔离 |

### 12.4 Spoke（R2／R3）配置：用 route-import 动态导入 （课堂笔记 P21）

**R2 Spoke 的完整配置**

```
ip vrf A
 rd 100:1
 exit
ip vrf B
 rd 100:2
 exit
!
! ===== IKEv2/IPsec 与 Hub 对称 =====
crypto ikev2 proposal PROP
 encryption aes-cbc-256
 integrity sha256
 group 14
!
crypto ikev2 policy POL
 proposal PROP
!
crypto ikev2 keyring KR
 peer HUB
  address 0.0.0.0 0.0.0.0
  pre-shared-key cisco123
!
crypto ikev2 profile IKEV2-PROF
 match identity remote address 0.0.0.0 0.0.0.0
 identity local address 172.16.1.2
 authentication remote pre-share
 authentication local pre-share
 keyring local KR
!
crypto ipsec transform-set TS esp-aes 256 esp-sha256-hmac
 mode transport
!
crypto ipsec profile IPSEC-PROF
 set transform-set TS
 set pfs group14
 set ikev2-profile IKEV2-PROF
!
! ===== DMVPN Tunnel0（spoke 要指 Hub 的 NHRP 映射）=====
interface Tunnel0
 ip address 172.16.1.2 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip nhrp map 172.16.1.1 10.1.1.1
 ip nhrp map multicast 172.16.1.1 10.1.1.1
 ip nhrp nhs 172.16.1.1
 ip nhrp network-id 100
 ip nhrp shortcut
 tunnel source GigabitEthernet0/1
 tunnel mode gre multipoint
 tunnel protection ipsec profile IPSEC-PROF
!
interface GigabitEthernet0/0
 ip vrf forwarding A
 ip address 10.1.1.2 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/2
 ip vrf forwarding B
 ip address 10.1.1.2 255.255.255.0
 no shutdown
!
! ===== LISP：用 route-import database 从 RIB 动态导入 =====
router lisp
 locator-set A
  172.16.1.2 priority 1 weight 100
  exit
 locator-set B
  172.16.1.2 priority 1 weight 100
  exit
 eid-table vrf A instance-id 1
  ! 从 connected 路由导入 EID，用 route-map 过滤只取内网侧
  ipv4 route-import database connected route-map C2L locator-set A
  ipv4 etr map-server 3.3.3.3 key 0 A-key
  ipv4 itr map-resolver 3.3.3.3
  exit
 eid-table vrf B instance-id 2
  ipv4 route-import database connected route-map C2L locator-set B
  ipv4 etr map-server 3.3.3.3 key 0 B-key
  ipv4 itr map-resolver 3.3.3.3
  exit
 ipv4 itr
 ipv4 etr
!
! route-map：只导入内网侧接口的 connected 路由，避免把 Tunnel0 也导入成 EID
route-map C2L permit 10
 match interface GigabitEthernet0/0 GigabitEthernet0/2
```

> **为什么 Spoke 用 route-import 而不是 database-mapping**
>
> 分支机构的 EID 往往由本地路由动态决定（DHCP、OSPF 学到的新网段），**手工维护 `database-mapping` 不可持续**。`ipv4 route-import database connected route-map C2L locator-set A` 让 EID 跟着 RIB 自动更新。
> **但必须配 route-map 过滤**——否则 **Tunnel0 的地址（`172.16.1.2`，也就是 RLOC）也会被当成 EID 注册**，污染映射库并可能造成解析循环依赖。

### 12.5 MS／MR 配置

**MS／MR 按实例分别授权**

```
router lisp
 site Hub
  authentication-key A-key
  eid-prefix instance-id 1 10.1.1.0/24 accept-more-specifics
  exit
 site Spoke
  authentication-key B-key
  eid-prefix instance-id 1 10.1.1.0/24 accept-more-specifics
  eid-prefix instance-id 2 10.1.1.0/24 accept-more-specifics
  exit
 ipv4 map-server
 ipv4 map-resolver
```

> **密钥与实例的对应关系要理清**
>
> MS 的 `authentication-key` 是**按 site** 配的，而 ETR 侧的密钥是**按 eid-table（实例）**配的。**如果一个 site 要覆盖多个实例，就只能在 site 层用一个密钥**；想按实例隔离密钥，就得**按实例拆 site**（例如 `site Hub-A` 与 `site Hub-B` 各配一个实例）。
> 上面的示例里 Hub 只有一个实例、Spoke 有两个实例，所以密钥写法并不完全对称——**实验时请按你的实际拓扑调整，并确保 ETR 侧与 MS 侧的密钥严格对应**。

### 12.6 验证命令全集 （课堂笔记 P22）

**综合实验验证命令与期望结果**

```
! ===== ① LISP 侧 =====
! 看 eid-table 与实例绑定
R1# show ip lisp eid-table
! 期望：VRF A -> instance-id 1，VRF B -> instance-id 2

! 按实例看 Database（两种写法，按版本选）
R1# show ip lisp database eid-table vrf A
R1# show lisp instance-id 1 ipv4 database
! 期望：10.1.1.0/24 -> 172.16.1.1，Instance ID 为 1

! 按实例看 Map-Cache
R1# show ip lisp map-cache eid-table vrf A
R1# show lisp instance-id 1 ipv4 map-cache
! 期望：能看到对端 spoke 在 instance-id 1 里的映射

! 在 MS 上按实例看注册
R3# show lisp site
R3# show lisp site Hub instance-id 1
! 期望：同一个 10.1.1.0/24 在 instance-id 1 与 2 里各有一条注册

! ===== ② DMVPN 侧 =====
! NHRP 邻居
R1# show ip nhrp
! 期望：能看到各 spoke 的 Tunnel0 地址与 NBMA 地址的映射
R1# show dmvpn
! 期望：Hub 上能看到各 spoke 的 NHRP 注册；spoke 之间有 shortcut 后的直接邻接

! IKEv2/IPsec 状态
R1# show crypto ikev2 sa
! 期望：每个 spoke 一条 IKEv2 SA，状态 UP
R1# show crypto ipsec sa
! 期望：能看到 IPsec SA 与封装计数器递增

! ===== ③ 端到端 =====
! 跨实例验证：VRF A 与 VRF B 互不干扰
R1# ping vrf A 10.1.1.2 source 10.1.1.1
! 期望：成功，走 instance-id 1
R1# ping vrf B 10.1.1.2 source 10.1.1.1
! 期望：成功，走 instance-id 2（与上一条互不影响）

! 抓包确认双层封装
R1# monitor capture CAP interface Gi0/1 both match udp host 10.1.1.2 port 4341
! 期望：能看到外层是 DMVPN（ESP）+ 内层是 LISP（UDP 4341）
```

> **课堂示例勘误：重复的 clear 命令**
>
> 课堂笔记 P22 的验证命令清单里，**同一条 `clear` 命令（清理 VRF A、instance-id 1 的相关状态）被写了两遍**。实际只需要执行一次——**重复执行没有额外效果**，还可能让你误以为"清了两次所以更干净"。
> 另外提醒：`clear` 类命令会**立刻中断正在进行的流量**（清 map-cache 会导致下一次通信重新解析），**不要在生产环境的业务高峰期执行**。实验环境里随意用。

**表 12-4　综合实验常见故障**

| 现象 | 原因 | 验证 | 修复 |
| --- | --- | --- | --- |
| DMVPN 不通（NHRP 邻居建不起来） | IPsec profile 没关联 IKEv2 profile；预共享密钥不一致；`identity local` 配错 | `show crypto ikev2 sa`、`show ip nhrp` | 核对密钥与 identity；确认 `tunnel protection` 已配 |
| DMVPN 通但 LISP 不通 | RLOC 用了物理口地址但 underlay 路由不可达；或 locator-set 写错 | `show ip lisp database`；从 spoke `ping 172.16.1.1` | 确认 locator-set 里的 RLOC 是 Tunnel0 地址且可达 |
| 大包不通（小包通） | **MTU 不足**：LISP 36 字节 + mGRE 4 字节 + IPsec 传输模式开销 | `ping ... size 1400` 对比 `size 1200` | 调 `ip mtu 1400`（或更小）；启用 PMTUD；必要时调 TCP MSS |
| 两个 VRF 互相串通 | 两个 eid-table 绑了同一个 Instance-ID | `show ip lisp eid-table` | 改成不同 Instance-ID |
| spoke 注册的 EID 包含 Tunnel0 地址 | `route-import database` 的 route-map 没过滤 | `show ip lisp database eid-table vrf A` | 给 route-map 加 `match interface`，只匹配内网口 |
| MS 上只注册了一个实例 | MS 的 `eid-prefix instance-id` 少写了一行 | `show lisp site` | 补齐两个实例的授权 |
| 密钥错导致注册被拒 | ETR 侧按 eid-table 配密钥、MS 侧按 site 配密钥，两者不对应 | 比对两边配置 | 按实例拆 site，或统一密钥 |

### 12.7 MTU：综合实验的头号杀手 （补全）

**表 12-5　LISP + DMVPN 的封装开销叠加**

| 层 | 开销 | 说明 |
| --- | --- | --- |
| LISP 封装 | **36 字节** | 外层 IPv4 20 + UDP 8 + LISP 8（IPv4-in-IPv4） |
| mGRE | **4 字节** | GRE 头（mGRE 的 protocol type 字段等） |
| IPsec 传输模式 | 约 **24～40 字节** | ESP 头 + IV + 尾部 + ICV；AES-256 + SHA-256 时取上限 |
| **合计** | **约 64～80 字节** | 1500 MTU 下可用内层约 **1420～1436 字节** |

**MTU 问题的三种处理手段**

```
! ① 调小隧道 MTU（最直接）
interface Tunnel0
 ip mtu 1400
! 含义：让 DMVPN 隧道口自己保证内层包不超过 1400

! ② 调 TCP MSS，避免大包被丢（对 TCP 流量最有效）
interface Tunnel0
 ip tcp adjust-mss 1360
! 含义：TCP 三次握手时把 MSS 改成 1360，从源头避免大包

! ③ 验证 MTU 是否真的是瓶颈
R1# ping vrf A 10.1.1.2 source 10.1.1.1 size 1200
! 期望：成功
R1# ping vrf A 10.1.1.2 source 10.1.1.1 size 1450
! 期望：失败（说明 MTU 不够）。逐步调整 size 找到临界值
R1# ping vrf A 10.1.1.2 source 10.1.1.1 size 1450 df-bit
! 期望：收到 ICMP Fragmentation Needed，能看到实际的 MTU 值
```

> **MTU 排查口诀**
>
> **"小包通、大包不通"= MTU 问题。**先确定"通"与"不通"的分界点（逐步调 `size`），再用 `df-bit` 让设备告诉你真实的路径 MTU，最后按需调 `ip mtu` 或 `ip tcp adjust-mss`。**在 LISP + DMVPN 架构里，MTU 必须在设计阶段就规划好**——因为两套封装叠加后，开销远大于单层 LISP。

本章小结

1.  **DMVPN 提供加密 underlay，LISP 提供多租户 overlay**：一套加密 underlay + N 套互相重叠的 EID 空间。
2.  **RLOC 选 Tunnel0 地址**（LISP 封装后走 IPsec 加密），但要注意**双重封装带来的 MTU 压力**。
3.  Hub 用 `eid-table vrf A instance-id 1` 与 `eid-table vrf B instance-id 2`，**两个 VRF 共用 `10.1.1.0/24`**，密钥写在各自 eid-table 里实现按实例隔离。
4.  Spoke 用 **`ipv4 route-import database connected route-map C2L locator-set A`** 从 RIB 动态导入 EID；**必须配 route-map 过滤**，否则 Tunnel0 的 RLOC 地址也会被当成 EID 注册。
5.  MS 侧按实例授权：`eid-prefix instance-id <ID> <前缀> accept-more-specifics`，**同一前缀在不同实例各写一行**；密钥是按 site 配的，想按实例隔离密钥就按实例拆 site。
6.  验证三类命令：LISP 侧（`show ip lisp eid-table`／`database`／`map-cache`／`show lisp site`）、DMVPN 侧（`show ip nhrp`／`show dmvpn`／`show crypto ikev2 sa`／`show crypto ipsec sa`）、端到端（`ping vrf`）。
7.  **MTU 是综合实验的头号杀手**：LISP 36 + mGRE 4 + IPsec 24～40 ≈ 64～80 字节，1500 MTU 下可用内层约 1420～1436 字节。用 `ip mtu`、`ip tcp adjust-mss` 与逐步调 `size` 的 `ping` 定位。
8.  课堂示例勘误：验证命令清单里**同一条 `clear` 命令被写了两遍**，实际执行一次即可。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：为什么要把 LISP 和 DMVPN 放在一起？各自解决什么问题？

**DMVPN 提供加密的 underlay**（IKEv2 + mGRE + NHRP，建立 IPsec 保护的多点 GRE 隧道）；**LISP 提供多租户 overlay**（EID／RLOC 分离、地址重叠隔离、按实例分表）。

**为什么：** 结合价值：**一套加密的 underlay + N 套互相重叠的 EID 空间**——既保证传输安全，又实现多租户／并购后的地址重叠共存，新增租户只加一个 eid-table，不用动 underlay。

#### 问：LISP 的 RLOC 在 DMVPN 架构里应该用哪个地址？各有什么取舍？

两个候选：① **Tunnel0 的地址**——LISP 封装后的报文走 DMVPN 隧道，**得到 IPsec 加密保护**，但有**双重封装的 MTU 压力**；② **物理口（underlay）地址**——不经过 IPsec，性能好但没有加密。

**为什么：** 生产环境通常选 ①（安全优先），并在设计阶段算清 MTU：LISP 36 + mGRE 4 + IPsec 传输模式 24～40 ≈ 64～80 字节。

#### 问：为什么两个 VRF 可以用完全相同的 IP 地址（如都是 10.1.1.1/24）？

因为**两个接口分别绑定到不同 VRF**（`ip vrf forwarding A` 与 `ip vrf forwarding B`），而 VRF 的路由表完全独立，**可以存在重叠地址**。

**为什么：** 在 LISP 侧，这两个 VRF 又分别绑定 instance-id 1 与 2，所以**同一个 `10.1.1.0/24` 在两套实例里各有一条独立映射**，ETR 解封装时用 Instance ID 决定查哪张表，不会串。

#### 问：Spoke 为什么用 `route-import database` 而不是 `database-mapping`？必须配什么？

因为分支机构的 EID 往往由本地路由动态决定（DHCP、OSPF 学到的新网段），手工维护 `database-mapping` 不可持续。`ipv4 route-import database connected route-map C2L locator-set A` 让 EID 跟着 RIB 自动更新。

**为什么：** **必须配 route-map 过滤**——否则 **Tunnel0 的 RLOC 地址也会被当成 EID 注册**，污染映射库并可能造成解析循环依赖。用 `match interface` 只匹配内网口。

#### 问：MS 侧的密钥是按什么粒度配的？ETR 侧的密钥呢？两者不对应会怎样？

MS 的 `authentication-key` 是**按 site** 配的；ETR 侧的 `ipv4 etr map-server ... key` 是**按 eid-table（实例）**配的。

**为什么：** 如果一个 site 要覆盖多个实例，就只能在 site 层用一个密钥；**想按实例隔离密钥，就得按实例拆 site**。两者不对应时，ETR 的注册会被 MS 拒绝，现象是 `show lisp site` 里看不到该实例的注册。

#### 问：综合实验里 MTU 大概多紧？三种处理手段是什么？

开销叠加：LISP 36 + mGRE 4 + IPsec 传输模式 24～40 ≈ **64～80 字节**，1500 MTU 下可用内层约 **1420～1436 字节**。

**为什么：** 三种手段：① 调小隧道 MTU（`ip mtu 1400`）；② 调 TCP MSS（`ip tcp adjust-mss 1360`，对 TCP 最有效）；③ 用逐步调 `size` 的 `ping`（加 `df-bit`）定位临界值。**"小包通、大包不通"= MTU 问题。**

#### 问：DMVPN 不通时应该看哪几条命令？

`show crypto ikev2 sa`（IKEv2 SA 是否 UP）、`show crypto ipsec sa`（IPsec SA 与封装计数器）、`show ip nhrp`（NHRP 映射）、`show dmvpn`（DMVPN 邻接与 shortcut 状态）。

**为什么：** 排查顺序：先看 IKEv2 SA（密钥／identity 问题），再看 IPsec SA（profile 关联问题），最后看 NHRP（隧道源与 NBMA 映射问题）。**DMVPN 不通时 LISP 一定不通**，因为 RLOC 就是 Tunnel0 地址。

#### 问：课堂笔记 P22 的验证命令清单有什么问题？

**同一条 `clear` 命令（清理 VRF A、instance-id 1 的相关状态）被写了两遍**，实际只需执行一次。

**为什么：** 另外提醒：`clear` 类命令会立刻中断正在进行的流量（清 map-cache 会导致下次通信重新解析），**不要在生产环境业务高峰期执行**。

#### 问：为什么说"DMVPN 不通时 LISP 一定不通"？

因为在这个设计里 **RLOC 就是 DMVPN 的 Tunnel0 地址**。LISP 封装后的外层目的地址是 Tunnel0 地址，如果 DMVPN 隧道没起来，这个地址在 underlay 里根本不可达，封装后的报文无处可去。

**为什么：** 所以排错必须**先修 DMVPN、再看 LISP**：`show dmvpn` → `show crypto ikev2 sa` → `show ip lisp database` → `show lisp site`。

## 13 排错总表与考点速查

> **本章目标**
>
> 把前面 12 章的验证与排错知识压缩成**可以带进考场的速查表**：一张"症状 → 根因 → 验证 → 修复"总表、一套固定的控制面／数据面排查顺序、debug 与抓包的边界、以及 CCIE 最爱追问的"为什么"清单与课堂六个问号的最终答案。学完本章，你要能在 5 分钟内判断"故障出在五段模型的哪一段"，并说出该看哪条命令。

### 13.1 排错的三条铁律与五段模型 （补全）

LISP 的一次通信被切成五段，**任何一段断掉，现象都长得差不多（"ping 不通"）**。所以排错的第一件事不是敲命令，而是**先判断断在哪一段**。

**图 13-1　一次 LISP 通信的五段模型**

```mermaid
flowchart LR
  A["① 源检查<br/>源地址是否属于本地 EID"] --> B["② 查 Map-Cache<br/>目的 EID 有没有映射"]
  B --> C["③ 封装<br/>外层 RLOC 到 RLOC 加 UDP 4341"]
  C --> D["④ underlay 转发<br/>外层路由与 MTU"]
  D --> E["⑤ 对端解封装<br/>内层查站点路由表"]
```

① 与 ② 是**控制面与策略**问题（看 `show ip lisp`、`lig`、`map-cache`）；③ 与 ④ 是**数据面**问题（抓包看 4341、看 underlay 路由与 MTU）；⑤ 是**对端站点**问题（对端 ETR 是否注册、内层路由是否存在）。

**表 13-1　排错三条铁律**

| 铁律 | 含义 | 违反的后果 |
| --- | --- | --- |
| **① underlay 先通** | 动手配 LISP 之前，先确认 RLOC 之间互通：`ping 3.3.3.3`、`ping 45.1.1.5`（源地址用外网口） | 把 underlay 路由问题误判成映射系统问题，在 MS 上折腾半小时 |
| **② 先控制面、后数据面** | 顺序固定：`show ip lisp database` → MS 上 `show lisp site` → `lig` → `show ip lisp map-cache` → 抓包看 4341 | 控制面没通时抓包毫无意义（根本没有封装后的包可抓） |
| **③ 看端口判断包类型** | 目的端口 `4341` = 数据面业务流量；`4342` = 控制面（Map-Request／Reply／Register／Notify） | 分不清"业务不通"还是"解析不通"，排错方向跑偏 |

> **最省时间的一句口诀**
>
> **"注册看 database 与 site，解析看 lig 与 map-cache，转发看 4341 与 MTU。"**这三句话覆盖了 90% 的 LISP 故障。剩下的 10% 是 PxTR、alt-vrf 与 Instance-ID 场景，见 13.2 后半部分。

### 13.2 症状 → 根因 → 验证 → 修复：速查总表

下表按"故障发生在哪一段"分组。**建议先看"症状"列找到你的现象，再顺着"验证"列逐条排除。**

**表 13-2　控制面故障速查（注册与解析）**

| 症状 | 最可能的原因 | 验证 | 修复 |
| --- | --- | --- | --- |
| MS 上 `show lisp site` 看不到本站点 | underlay 不通，ETR 到不了 MS | `ping 3.3.3.3 source 23.1.1.2` | 先修 underlay 路由 |
| 漏配 `ipv4 etr` 或 `ipv4 etr map-server` | `show ip lisp` | 补齐两条命令 |
| 密钥不一致 | 比对 ETR 的 `key` 与 MS 的 `authentication-key` | 改成同一个字符串 |
| 注册的前缀不在该 site 的 `eid-prefix` 列表里 | `show lisp site <名字>` | 补 `eid-prefix`，或加 `accept-more-specifics` |
| MS 上没开 `ipv4 map-server`（或只开了 IPv6） | `show ip lisp`（在 MS 上） | 补 `ipv4 map-server`（双栈要四个开关都开） |
| `Last Register` 一路涨到 3 分钟 | 保活断了（ACL 拦 4342、underlay 抖动、ETR 进程异常） | `show lisp site` 看时间是否刷新 | 放通 UDP 4342；MS 超时 3 分钟会删除注册 |
| `Who Registered` 出现陌生 RLOC | **疑似 EID 前缀劫持** | 比对 site 与密钥；看该 RLOC 是否属于本网络 | 按站点拆 site、每站点独立密钥、收窄 `eid-prefix`（见 4.9 节） |
| ITR 的 Map-Cache 里没有对端条目 | 漏配 `ipv4 itr`（只配了 `map-resolver`） | `show ip lisp` 看 ITR 是否 enabled | 补 `ipv4 itr`；典型现象是**单向通** |
| MR 地址写错或不可达 | `show ip lisp`；`ping <MR>` | 改成 underlay 可路由的 MR 地址 |
| 源检查失败（源地址不是本地 EID） | 看源地址是否落在 `database-mapping` 覆盖范围内 | 补 `database-mapping` 或换源地址 |
| 对端根本没注册 | `lig <对端EID>` 返回 Negative | 先修对端（回到本表第一行） |
| `lig` 超时无响应 | Map-Request 到不了 MR；ACL 拦了 UDP 4342；MR 没开 `ipv4 map-resolver` | 抓包看 4342；`show ip lisp`（在 MR 上） | 放通 4342；补 `ipv4 map-resolver` |
| 刚配好却要等一会儿才通 | 对端缓存了 **1 分钟的 Negative Map-Reply** | `show ip lisp map-cache` 看 action 与 expires | 等 1 分钟，或在 ITR 上 `clear ip lisp map-cache` |
| 访问所有新地址都卡顿 | 映射系统不可达（默认条目 action 为 send-map-request，重传 10 次后等 30 秒） | `lig` 是否超时 | 修解析路径（MR 可达、4342 放通） |

**表 13-3　数据面与高级场景故障速查**

| 症状 | 最可能的原因 | 验证 | 修复 |
| --- | --- | --- | --- |
| Map-Cache 有条目但 ping 不通 | 数据面：underlay 路由、ACL、MTU | 抓包看 UDP 4341 是否发出；`ping ... size 1400` 与 `size 1200` 对比 | 修 underlay；放通 4341；调 MTU 或 MSS |
| 小包通、大包不通 | **MTU**（封装多 36 字节；叠加 DMVPN 后更多） | 逐步调 `size` 找临界值；加 `df-bit` 看 ICMP | `ip mtu`、`ip tcp adjust-mss`、启用 PMTUD（见 2.6 与 12.7 节） |
| IPv6 大包直接丢 | 内层 IPv6 时 ITR 不能分片，只能丢包并回 ICMPv6 PTB | `ping ipv6 ... size 1500` | 保证路径 MTU 或让主机调小 MTU（见 8.6 节） |
| 对端收不到包，但外层能 ping 通 | 对端没开 `ipv4 etr`，或没注册（ETR 侧不接收） | 对端 `show ip lisp`、MS 上 `show lisp site` | 对端补 `ipv4 etr` 与注册配置 |
| traceroute 出现两套地址 | **不是故障**：内层 TTL 与外层 TTL 各自递减 | 看跳数里的地址类型（EID → RLOC → EID） | 无需处理（见 2.5 节） |
| 非 LISP 站点访问 LISP 站点不通 | 没有把 EID 汇总路由重分发进非 LISP 网络；或没导入 Map-Cache | 非 LISP 侧 `show ip route 192.168.6.6`；PITR 上 `show ip lisp route-import map-cache` | 补 Null0 + tag + `redistribute static route-map` + `ipv4 route-import map-cache static route-map`（见 9.5 节） |
| LISP 站点访问非 LISP 世界不通 | 没配 `ipv4 use-petr` 且没有普通路由 | `show ip lisp`；`show ip route` | 配 `ipv4 use-petr <PETR>`，或补普通路由 |
| 配了 use-petr 后外部访问全断 | PETR 不可达，封装失败 | 从 xTR `ping <PETR RLOC>` | 修 underlay，或临时去掉 `use-petr` |
| alt-vrf 架构下 MS／MR 互相看不到 | iBGP 没建邻；MS 漏 `redistribute lisp`；VRF 子接口没配 | `show bgp vpnv4 vrf LISP`；`show ip lisp` 看 alt-vrf | 补 `redistribute lisp` 与邻居；确认 `ipv4 alt-vrf` 写在 `router lisp` 内（见 10.5 节） |
| 两个 VRF 的流量互串 | 两个 eid-table 绑了同一个 Instance-ID | `show ip lisp eid-table` | 改成不同 Instance-ID（见 11.6 节） |
| MS 上只注册了一个实例 | `eid-prefix instance-id` 少写一行 | `show lisp site` | 按实例补齐授权 |
| Spoke 把 Tunnel0 地址也注册成 EID | `route-import database` 的 route-map 没过滤 | `show ip lisp database eid-table vrf A` | route-map 加 `match interface` 只取内网口（见 12.4 节） |
| DMVPN 通但 LISP 不通 | locator-set 里的 RLOC 不是 Tunnel0 地址，或 underlay 不可达 | `show ip lisp database`；从 spoke `ping` Hub 的 Tunnel0 | 把 RLOC 改成 Tunnel0 地址并保证可达 |

### 13.3 控制面排查手册：固定六步

控制面排查**不要跳步**。下面六步按"写入 → 存储 → 查询 → 缓存"的顺序排列，**每一步都能独立证伪一个假设**。

**控制面排查六步（按顺序执行）**

```
! 第 1 步：本机角色开关（ITR / ETR / MR / MS / Proxy 是否 enabled）
R2# show ip lisp
! 判读：缺哪个角色，就补对应的开关命令；map-resolver / map-server 地址是否正确

! 第 2 步：本地 Database（我要注册什么）
R2# show ip lisp database
! 判读：前缀是否齐全、State 是否 up、Last-Reg 是否在 1 分钟内刷新

! 第 3 步：MS 上的注册（控制面"写入"是否成功）
R3# show lisp site
R3# show lisp site Site-A
! 判读：Site 名、Who Registered（RLOC）、Last Register（是否持续刷新）

! 第 4 步：直接问映射系统（绕过数据面）
R2# lig 192.168.6.6
R2# lig self all
! 判读：返回 complete + RLOC = 正常；Natively-Forward = 目的不是 LISP EID；
! Negative = 没注册或没授权；超时 = 解析路径不通（4342 / MR / underlay）

! 第 5 步：Map-Cache（ITR 是否真的学到了）
R2# show ip lisp map-cache
! 判读：Producer map-reply = 动态学到；static / route-import = 本地导入；
! expires 接近 24 小时 = 默认 TTL 1440 分钟；action 决定封装行为

! 第 6 步：让状态立即刷新（验证"配置改对了"而不是"等到了"）
R2# clear ip lisp map-cache
! 判读：清完再 ping，应立刻触发一次 Map-Request 并恢复连通
```

> **怎么区分"没注册"和"没解析"**
>
> **在 MS 上 `show lisp site` 有、在 ITR 上 `lig` 查不到 → 解析路径问题**（MR 地址、4342、alt-vrf）；**MS 上就没有 → 注册问题**（ETR 开关、密钥、授权前缀、underlay）。这一句话能省掉一半的来回。

### 13.4 数据面排查手册：抓包、看 CEF、查 MTU

控制面六步全绿还不通，才轮到数据面。数据面只有三件事要看：**包有没有被封装发出、underlay 能不能送到、对端能不能解开。**

**数据面排查命令与判读**

```
! ① 抓封装后的业务流量（外层是 UDP 4341）
R2# monitor capture CAP interface GigabitEthernet0/1 both match udp host 45.1.1.5 port 4341
! 判读：能看到外层 23.1.1.2 -> 45.1.1.5 的 UDP 4341 包，说明 ITR 封装正常；
! 一个包都没有 = ITR 没封装（回控制面查 map-cache 与源检查）

! ② 抓控制面（UDP 4342），确认解析是否在发生
R2# monitor capture CAP2 interface GigabitEthernet0/1 both match udp host 3.3.3.3 port 4342
! 判读：只有 4342 没有 4341 = 一直在解析却拿不到可用映射

! ③ 看转发表项：目的 EID 被怎么处理
R2# show ip lisp forwarding eid remote 192.168.6.6
R2# show ip cef 192.168.6.6
! 判读：应能看到 LISP 封装相关的表项与外层目的 RLOC（版本不同命令可能不同）

! ④ 验证 underlay 可达（用外层地址互相 ping）
R2# ping 45.1.1.5 source 23.1.1.2
! 判读：不通 = underlay 问题，与 LISP 无关

! ⑤ 定位 MTU 临界值
R1# ping 192.168.6.6 source 192.168.1.1 size 1200
R1# ping 192.168.6.6 source 192.168.1.1 size 1450
R1# ping 192.168.6.6 source 192.168.1.1 size 1450 df-bit
! 判读：小包通大包不通 = MTU；df-bit 收到 ICMP Fragmentation Needed 会告诉你真实路径 MTU

! ⑥ 对端是否正常接收与解封装
R5# show ip lisp
R5# show ip route 192.168.6.6
! 判读：ETR 必须 enabled；内层目的 EID 必须有站点内路由，否则解封装后无处可去
```

> **最容易被忽略的一步：第 ⑥ 步**
>
> 很多人只查发送端。**对端 ETR 没开 `ipv4 etr`、或内层目的 EID 在站点内没有路由**时，发送端一切正常（抓包能看到 4341 的包发出、underlay 也能送到），但业务就是不通。**排错时一定要"两端都看"。**

### 13.5 debug 与抓包的边界：什么时候不该用 debug

**表 13-4　验证手段的取舍**

| 手段 | 适合什么 | 风险与注意 |
| --- | --- | --- |
| `show` 类命令 | 首选：状态、表项、计数器 | 几乎无风险，**永远先看 show** |
| `lig` | 验证解析路径与映射内容 | 会真的向映射系统发一次 Map-Request，**生产环境可用**（开销极小） |
| 抓包（monitor capture） | 确认"包有没有发出、是 4341 还是 4342、外层地址对不对" | 开销可控；**抓包是最不容易误判的证据** |
| `debug ip lisp ...` 类 | 定位"设备内部到底走了哪个分支" | **生产环境谨慎**：高速转发下 debug 会拖垮设备；用完立刻 `undebug all` |
| `clear ip lisp map-cache` | 让映射立即重新解析 | 会中断正在进行的流量，**不要在业务高峰期执行** |

> **一条实用的判断**
>
> 如果 `show ip lisp map-cache` 里**已经有正确映射**，而抓包**看不到 4341 的包**，那问题一定在**封装决策**（源检查、action、`ipv4 itr` 是否开启），而不是映射系统。**map-cache 有、4341 没有 = 本机没封装。**

### 13.6 考点速查：CCIE 最爱追问的"为什么"

**表 13-5　高频考点与一句话答案**

| 考点 | 一句话答案 | 章节 |
| --- | --- | --- |
| 为什么要位置与身份分离 | 路由要求地址跟着拓扑走（可聚合），主机要求地址不跟着拓扑走（可迁移）；传统 IP 把两者塞进同一个字段 | 1.1、1.2 |
| LISP 为什么套一层 UDP | 让中间网络把它当普通 UDP 转发（协议号 17），并可用源端口哈希做 ECMP 选路 | 0.4、2.3 |
| 数据面与控制面端口 | `4341` 数据面、`4342` 控制面；外层协议号恒为 `17` | 0.4 |
| ETR 注册给谁、ITR 解析找谁 | **ETR → MS（注册）；ITR → MR（解析）** | 3.3、4.5 |
| Database 与 Map-Cache 的区别 | Database 是"我注册给别人看"；Map-Cache 是"我查来用于封装"，有 TTL | 3.6 |
| priority 与 weight 控制哪个方向 | **入向**：由目的站点的 ETR 在 Map-Reply 里给出，源站点 ITR 按它选路 | 4.6 |
| 为什么"永远不会 map-cache-miss" | LISP 路由表功能会自动安装一条 action 为 send-map-request 的默认条目，未命中即触发解析 | 7.3 |
| 为什么 ITR 要做源检查、PITR 不做 | ITR 防止站外冒充站内 EID；PITR 代理的是非 LISP 站点，源本来就不是本地 EID | 7.5、9.4 |
| forward-native 遇上 use-petr | 配了 `use-petr` 就封装给 PETR；没配就原生转发 | 7.6、9.6 |
| accept-more-specifics 等价于什么 | `le 32`（IPv4）／`le 128`（IPv6）：允许注册授权前缀的任意更明细子网 | 6.4 |
| PITR 怎么判断"该封装的包" | Null0 汇总 + tag → route-map → 重分发吸引流量 → `route-import map-cache`（action send-map-request） | 9.5 |
| 为什么 MS 要 `redistribute lisp` | 把"此刻真的有 ETR 注册的前缀"（动态状态）通过 iBGP 给 MR，而不是"授权了哪些前缀"（静态配置） | 10.5 |
| Instance-ID 与 EID-Table 的关系 | Instance-ID 是地址空间编号，EID-Table 把 VRF 挂到该编号；默认 VRF 对应 instance-id 0 | 11.1 |
| 为什么两个 VRF 能用同一个网段 | VRF 路由表独立 + LISP 侧靠不同 Instance-ID 各自一条映射 | 11.6、12.3 |
| 封装开销 | IPv4-in-IPv4 **36 字节**（20+8+8）；IPv6-in-IPv4 也是 36；IPv6-in-IPv6 56；叠加 DMVPN 后约 64～80 | 2.6、12.7 |
| 内层 TTL 规则 | ITR 外层 TTL 从内层复制；ETR 若外层 TTL 小于内层，必须把内层改成外层值（防隧道环路） | 2.5 |
| 注册周期与超时 | 建议 1 分钟注册一次；MS 3 分钟收不到有效注册即删除；快速注册最快 20 秒 | 4.2 |
| Map-Cache TTL 与负缓存 TTL | 正常条目默认 1440 分钟；负缓存 1 分钟（"本该有 LISP 站点"）或 15 分钟（"根本不是 EID"） | 4.7、3.6 |
| action 码 | 0 No-Action；1 Natively-Forward；2 Send-Map-Request；3 Drop；4 策略拒绝；5 认证失败 | 4.7 |

### 13.7 课堂六个问号的最终答案 （课堂笔记 P7、P8、P14、P16、P17）

课堂上讲师留了六个"？"或只提了一句没展开的地方。这里给出最终答案，**考试里问的就是这些**。

**表 13-6　课堂留白问题与答案**

| 课堂问号 | 答案要点 | 详见 |
| --- | --- | --- |
| P17：**子接口与父接口的 MAC 地址一样吗？** | **一样。**802.1Q 子接口共享父物理口的 MAC，区别在报文里多一个 4 字节 802.1Q 标签（VID）。所以"用独立 VID"能解决**包分类**问题（哪个子接口收），但**不能**靠 MAC 区分 | 10.2 |
| P16：**PITR 怎么筛选出 LISP 站点的数据包（哪个范围）？** | 靠 `ipv4 route-import map-cache` 导入的前缀（来自带 tag 的 Null0 汇总静态路由）。匹配这些前缀的包 action 为 send-map-request，触发解析后封装；不匹配的走普通路由 | 9.5 |
| P14／P16：**"未配置 Use PETR：直接转发（特殊情况）"是什么情况？** | 当目的不是 LISP EID（action 为 forward-native）且 ITR 有普通路由时，报文**原生转发**即可——这是正常行为，不需要 PETR。只有 ITR 没有通往非 LISP 世界的普通路由时才需要 `use-petr` | 7.6、9.6 |
| P7 NOTES 第 2 条：**为什么永远不会出现 map-cache-miss？** | 因为 LISP 路由表功能会自动安装一条 action 为 `send-map-request` 的默认条目：任何未命中明细映射的目的都会命中它并触发解析，而不是"查不到就丢"。副作用是映射系统不可达时访问新地址会卡顿 | 7.3 |
| P4／P5：**路由注入攻击怎么成立、怎么防？** | 攻击者把别人的 EID 配到自己设备上并向 MS 注册。成立前提是 MS 没做前缀校验，或攻击者拿到该 site 的密钥。防御：按站点拆 site、每 site 只授权自己的 `eid-prefix`、每 site 不同密钥、定期核对 `show lisp site` 的 `Who Registered` | 4.9 |
| P8／P9：**general-prefix 展开结果与 IPv6 EID 写法** | `ipv6 general-prefix` 只替换高 N 位，接口上必须写完整地址形式；`/64` 前缀必须主机位归零；ETR 的 `database-mapping` 与 MS 的 `eid-prefix` 必须逐字符一致，否则"注册了但查不到" | 8.2、8.4 |

> **课堂笔记里需要读者自己纠正的写法**
>
> ① P6 的 `Router#ig` 是笔误，应为 `lig`（P10 写的是正确形式）；② P8 的 Loopback0 与 Gi0/0 用了同一个 `/128` 地址，链路口应使用该链路的 `/64`；③ P8 手写的展开结果 `2001:ccie::5:0:0:0:0:5` 不是合法缩写，正确为 `2001:ccie:5::5`；④ P9 的 MS"写法一"只授权了 IPv6，与仍在注册 IPv4 的 xTR 不配套；⑤ P18 的 R4 把 `ipv4 alt-vrf LISP` 写在了 `router lisp` 之外，应移入进程内；⑥ P19 三列站点标题都写成 Site-1，应为 Site-1／Site-2／Site-3；⑦ P22 末尾重复的 `clear ... vrf A`／`instance-id 1` 应属 vrf B／instance 2。**本笔记在对应章节用红色"课堂示例勘误"块逐条标出。**

### 13.8 上线前自检清单

**上线前 12 项自检（逐条打勾）**

```
! —— underlay ——
[ ] 1. 各 xTR 的 RLOC 之间互相可达（用外网口地址互 ping）
[ ] 2. 各 xTR 能 ping 通 MS / MR 的 RLOC
[ ] 3. UDP 4341 与 4342 在路径上没有被 ACL 拦截

! —— 控制面 ——
[ ] 4. 每个 xTR 上 ITR 与 ETR 都 enabled（show ip lisp）
[ ] 5. 每个站点要注册的 EID 前缀齐全（含 xTR 自己的 Loopback）
[ ] 6. MS 上每个 site 的 eid-prefix 与 ETR 的 database-mapping 逐字符一致
[ ] 7. 每个 site 使用不同的 authentication-key，且与 ETR 侧一致
[ ] 8. MS 上 show lisp site 能看到全部站点，Last Register 持续刷新

! —— 数据面 ——
[ ] 9. ITR 上 show ip lisp map-cache 能看到对端条目，action 为封装
[ ] 10. 端到端 ping 成功（第一次允许 1 个包超时）
[ ] 11. 大包测试通过（size 逐步加大，含 df-bit 验证路径 MTU）

! —— 安全与运维 ——
[ ] 12. 定期核对 show lisp site 的 Who Registered，出现陌生 RLOC 立即排查
```

> **为什么第 12 项要写成"定期"**
>
> 映射系统的安全**完全依赖 MS 的配置纪律**：只要某个 site 的授权范围过宽（`accept-more-specifics` 用得太大）或密钥泄露，攻击者就能劫持 EID 前缀。**把 `show lisp site` 做成日常巡检项**，是成本最低的防线（见 4.9 节）。

本章小结

1.  排错三条铁律：**underlay 先通、先控制面后数据面、看端口判断包类型**（4341 数据面、4342 控制面）。
2.  五段模型：**源检查 → 查 Map-Cache → 封装 → underlay 转发 → 对端解封装**；先判断断在哪一段，再敲命令。
3.  控制面六步：`show ip lisp` → `show ip lisp database` → MS 上 `show lisp site` → `lig` → `show ip lisp map-cache` → `clear ip lisp map-cache`。
4.  数据面三件事：**包有没有封装发出（抓 4341）、underlay 能不能送到（外层互 ping）、对端能不能解开（对端 ETR 与内层路由）**。
5.  **map-cache 有映射但抓不到 4341 = 本机没封装**（源检查、action、`ipv4 itr`）；**MS 上没有注册 = 注册问题**；**MS 上有而 `lig` 查不到 = 解析路径问题**。
6.  MTU 的典型特征是**"小包通、大包不通"**；用逐步调 `size` 与 `df-bit` 定位，处理手段是 `ip mtu`、`ip tcp adjust-mss` 与 PMTUD。
7.  debug 与 clear 都要谨慎：**生产环境优先用 show、lig 与抓包**，用完 debug 立刻 `undebug all`。
8.  课堂六个问号全部有答案：MAC 相同、PITR 靠 route-import map-cache 筛选、forward-native 无 PETR 即原生转发、默认 send-map-request 条目消除 miss、劫持攻击的前提与防御、IPv6 前缀写法必须严格一致。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：LISP 排错的三条铁律是什么？为什么"underlay 先通"排在第一？

① underlay 先通；② 先控制面、后数据面；③ 看端口判断包类型（4341 数据面、4342 控制面）。

**为什么：** 因为 LISP 的控制面报文（Map-Register／Map-Request）本身就是用 RLOC 地址在 underlay 里跑的。underlay 不通时，现象是"Map-Request 发出去没回包"，极易被误判成映射系统配置问题。先用外网口地址互 ping 排除 underlay，能省掉大量无效调试。

#### 问：控制面排查的固定六步是什么？每一步证伪什么假设？

① `show ip lisp`（角色开关是否开启）；② `show ip lisp database`（本地要注册的前缀是否齐全、State 是否 up）；③ MS 上 `show lisp site`（注册是否到达、是否持续刷新）；④ `lig`（解析路径与映射内容）；⑤ `show ip lisp map-cache`（ITR 是否真的学到）；⑥ `clear ip lisp map-cache`（让状态立即刷新，验证配置确实生效）。

**为什么：** 这六步按"写入 → 存储 → 查询 → 缓存"排列，每一步只证伪一个假设。跳步的典型错误是"数据面不通就去查映射系统"，而实际是 underlay 或 MTU 问题。

#### 问：怎么快速区分"注册问题"和"解析问题"？

**在 MS 上 `show lisp site` 里没有该前缀 → 注册问题**（ETR 开关、密钥、授权前缀、underlay）；**MS 上有、但 ITR 上 `lig` 查不到 → 解析问题**（MR 地址、UDP 4342、alt-vrf）。

**为什么：** 这条判断把控制面故障一分为二，避免在 MS 和 ITR 之间来回折腾。

#### 问：Map-Cache 里已经有正确映射，但抓包看不到 UDP 4341 的包，问题在哪？

问题在**本机封装决策**：`ipv4 itr` 没开、源检查失败（源地址不是本地 EID）、或条目的 action 不是封装（forward-native／drop／send-map-request）。

**为什么：** "map-cache 有、4341 没有"是"本机没封装"的典型特征；反之"4341 有但对端收不到"才是 underlay 或对端的问题。

#### 问：对端一切正常、发送端抓包也能看到 4341 的包发出，但业务就是不通，还该查什么？

查**对端**：对端 ETR 是否 `enabled`（`show ip lisp`）、是否已注册（MS 上 `show lisp site`）、**内层目的 EID 在对端站点内是否有路由**（`show ip route <EID>`）。

**为什么：** 对端没开 ETR 或内层无路由时，发送端完全正常（包发出、underlay 送到），但报文在对端解封装后无处可去。**排错必须两端都看。**

#### 问："小包通、大包不通"是什么问题？怎么定位与处理？

**MTU 问题**：LISP 封装多 36 字节（叠加 DMVPN 后约 64～80 字节），内层可用 MTU 变小。定位：逐步调 `ping ... size` 找临界值，加 `df-bit` 让设备用 ICMP 告诉你真实路径 MTU。

**为什么：** 处理手段：调小隧道 `ip mtu`、调 `ip tcp adjust-mss`（对 TCP 最有效）、启用 PMTUD。内层是 IPv6 时 ITR 不能分片，只能丢包并回 ICMPv6 PTB，所以更敏感。

#### 问：为什么"刚配好却要等一会儿才通"？等的是多久？

因为对端可能缓存了 **Negative Map-Reply**：如果该前缀"本该有 LISP 站点但此刻无人注册"，负缓存 TTL 是 **1 分钟**；如果是"根本不是 LISP EID"，TTL 是 15 分钟。

**为什么：** 所以新站点上线后，对端最多等 1 分钟就能解析到。想立刻验证就在 ITR 上 `clear ip lisp map-cache`（注意会中断流量）。

#### 问：为什么生产环境不建议用 `debug`？排错时应该优先用什么？

高速转发下 debug 会消耗大量 CPU，可能拖垮设备。排错应优先用 `show`（状态与计数器）、`lig`（解析路径）与抓包（最不容易误判的证据）。

**为什么：** 如果确实需要 debug，用完立刻 `undebug all`；`clear ip lisp map-cache` 同样要避开业务高峰期。

#### 问：课堂笔记 P17 问"子接口与父接口的 MAC 地址一样吗"，答案是什么？为什么要问这个问题？

**一样。**802.1Q 子接口共享父物理接口的 MAC，区别只是报文里多了一个 4 字节的 802.1Q 标签（VID）。

**为什么：** 讲师问这个问题是为了引出**包分类**问题：Alt-Native 架构要把映射系统放进独立 VRF，就必须在同一台设备上区分"走 NATIVE"还是"走 LISP VRF"的报文——解决办法是**独立接口或独立 VID（802.1Q 子接口）**，而不是靠 MAC。

#### 问：课堂笔记 P16 问"PITR 怎么筛选出 LISP 站点的数据包"，完整机制是什么？

四步：① 在 PITR 上建指向 Null0 的 EID 汇总静态路由并打 tag；② 用 route-map 匹配该 tag；③ 把该静态路由重分发进非 LISP 网络的路由协议，把流量吸引到 PITR；④ `ipv4 route-import map-cache static route-map` 把这些前缀导入 Map-Cache，action 为 send-map-request。

**为什么：** 匹配这些前缀的包会触发解析并被封装；不匹配的走普通路由。Null0 还有防环作用——解析失败时报文被丢弃而不是在 PITR 与非 LISP 网络之间往返。

## A 完整配置脚本汇总

> **本章目标**
>
> 把课堂笔记里出现过的**全部 LISP 配置**按场景汇总成可直接粘贴的脚本：IPv4 最小可用、双栈 IPv6、PxTR 互通、Alt-Native 映射系统、LISP + DMVPN 综合实验。每段脚本都标注了它在课堂笔记的哪一页、对应哪个章节的讲解，并统一标出课堂原始写法与本笔记规范化写法的差异。

### A.1 怎么用这份汇总

**表 A-1　场景索引：想配什么，看哪一节**

| 场景 | 笔记页 | 本附录 | 讲解章节 |
| --- | --- | --- | --- |
| IPv4 LISP 最小可用（两站点 + MS/MR） | P6 | A.2 | 第 6 章 |
| IPv6 双栈（IPv6 EID + IPv4 RLOC） | P8、P9 | A.3 | 第 8 章 |
| PxTR 与非 LISP 站点互通 | P16 | A.4 | 第 9 章 |
| Alt-Native：映射系统放进独立 VRF + iBGP | P17、P18 | A.5 | 第 10 章 |
| LISP + DMVPN 综合实验（Instance-ID 多租户） | P21、P22 | A.6 | 第 11、12 章 |

> **关于地址与写法的统一约定**
>
> ① 本附录**保留课堂笔记的原始地址与原始写法**（例如 `key Wolf1234`、`priority 1 weight 50`），方便你对照笔记；② 正文各章为了讲解清晰，把密钥写成 `key 0 <密钥>`、把权重写成 `weight 100`，**两者等价**（密钥类型 0／6／7 与 weight 0～100 以设备 `?` 为准）；③ **underlay 路由与站点内部路由不在本附录**——它们属于第 5 章（见 5.3、5.4 节），请先按第 5 章把基础连通性配好，再粘贴本附录的 LISP 脚本。

> **第 12 章的示例与本附录的差异（重要）**
>
> 第 12 章为了把 DMVPN 与 LISP 的配合讲清楚，**对综合实验的地址做了归一化**：RLOC 用 DMVPN 的 Tunnel0 地址（`172.16.1.x`），MS／MR 独立成一台设备（`3.3.3.3`）。**课堂笔记 P21 的原始写法**是：R1 同时做 xTR 与 MS＋MR，locator-set RLOC 用 `10.1.123.1`（即 underlay 互联地址），`ipv4 itr map-resolver` 与 `ipv4 etr map-server` 都指向 `10.1.123.1`。**本附录 A.6 保留课堂原始写法**；两种写法结构完全相同，只是 RLOC 取值与 MS 部署位置不同。

### A.2 场景一：IPv4 LISP 最小可用 （课堂笔记 P6）

拓扑：Site-A（R1、R2）、Internet（R3 = MS＋MR、R4）、Site-B（R5、R6）。EID 与 RLOC 规划见 0.6 节与第 5 章。

**R2：Site-A 的 xTR**

```
router lisp
 database-mapping 192.168.1.1/32  23.1.1.2 priority 1 weight 50
 database-mapping 192.168.2.2/32  23.1.1.2 priority 1 weight 50
 database-mapping 192.168.12.0/24 23.1.1.2 priority 1 weight 50
 ipv4 itr map-resolver 3.3.3.3
 ipv4 itr
 ipv4 etr map-server 3.3.3.3 key Wolf1234
 ipv4 etr
```

**R5：Site-B 的 xTR**

```
router lisp
 database-mapping 192.168.5.5/32  45.1.1.5 priority 1 weight 50
 database-mapping 192.168.6.6/32  45.1.1.5 priority 1 weight 50
 database-mapping 192.168.56.0/24 45.1.1.5 priority 1 weight 50
 ipv4 itr map-resolver 3.3.3.3
 ipv4 itr
 ipv4 etr map-server 3.3.3.3 key Wolf1234
 ipv4 etr
```

**R3：MS + MR（site 块是安全边界）**

```
router lisp
 site A
  authentication-key Wolf1234
  eid-prefix 192.168.1.1/32
  eid-prefix 192.168.2.2/32
  eid-prefix 192.168.12.0/24
  exit
 !
 site B
  authentication-key Wolf1234
  eid-prefix 192.168.5.5/32
  eid-prefix 192.168.6.6/32
  eid-prefix 192.168.56.0/24
  exit
 !
 ipv4 map-server
 ipv4 map-resolver
```

> **核对要点**
>
> ① **R2 与 R5 的配置完全对称**，只改 EID 前缀与 RLOC；② 两台 xTR 都同时配了 `ipv4 itr` 与 `ipv4 etr`（**缺 ITR 的典型现象是单向通**，见 6.5 节）；③ MS 上 **每个 site 一个密钥、一组自己的 eid-prefix**，这是防劫持的基线（见 4.9、6.3 节）。

### A.3 场景二：IPv6 双栈 （课堂笔记 P8、P9）

课堂笔记用 `ipv6 general-prefix` 批量派生地址，**underlay 仍是 IPv4**（IPv6 EID + IPv4 RLOC，即 IPv6-in-IPv4）。

**地址配置：general-prefix 派生（课堂笔记 P8 原文）**

```
ipv6 general-prefix CCIE 2001:CC1E::/32

interface Loopback0
 ipv6 address CCIE 0:0:5::5/128

interface GigabitEthernet0/0
 ipv6 address CCIE 0:0:5::5/128
 no shutdown

! 课堂笔记给出的"展开结果"：
! 2001:ccie::5:0:0:0:0:5/128   -> 写法不规范，正确展开是 2001:ccie:5::5/128
! 2001:ccie:5::5/128
! 2001:ccie::56:0:0:0:0:5/64  -> 正确展开是 2001:ccie:56::5/64
! 2001:ccie:56::5/64
```

> **课堂示例勘误（P8）**
>
> ① **Loopback0 与 GigabitEthernet0/0 用了同一个 `/128` 地址**：同一台设备两个接口配同一地址会冲突。**Loopback 用 `/128`，链路接口应使用该链路的 `/64`**（例如 `ipv6 address CCIE 0:0:56::5/64`）。
> ② 手写的展开结果 `2001:ccie::5:0:0:0:0:5` **不是合法的 IPv6 缩写**（`::` 前后已凑满 8 组），正确写法是 `2001:ccie:5::5`。**实验时用 `show ipv6 interface` 看设备实际拼出来的地址，不要靠手算。**

**R2：双栈 xTR（IPv4 + IPv6 EID，IPv4 RLOC）**

```
router lisp
 database-mapping 192.168.1.1/32   23.1.1.2 priority 1 weight 50
 database-mapping 192.168.2.2/32   23.1.1.2 priority 1 weight 50
 database-mapping 192.168.12.0/24  23.1.1.2 priority 1 weight 50
 database-mapping 2001:CC1E:1::1/128  23.1.1.2 priority 1 weight 50
 database-mapping 2001:CC1E:2::2/128  23.1.1.2 priority 1 weight 50
 database-mapping 2001:CC1E:12::/64   23.1.1.2 priority 1 weight 50
 ipv4 itr map-resolver 3.3.3.3
 ipv4 itr
 ipv4 etr map-server 3.3.3.3 key Wolf1234
 ipv4 etr
 ipv6 itr
 ipv6 itr map-resolver 3.3.3.3
 ipv6 etr
 ipv6 etr map-server 3.3.3.3 key Wolf1234
 exit
```

**R5：用 locator-set 的双栈 xTR（课堂笔记 P9 原文）**

```
router lisp
 locator-set B
  45.1.1.5 priority 1 weight 50
  exit
 !
 database-mapping 192.168.5.5/32  locator-set B
 database-mapping 192.168.6.6/32  locator-set B
 database-mapping 192.168.56.0/24 locator-set B
 database-mapping 2001:CC1E:5::5/128  locator-set B
 database-mapping 2001:CC1E:6::6/128  locator-set B
 database-mapping 2001:CC1E:56::/64   locator-set B
 ipv4 itr map-resolver 3.3.3.3
 ipv4 itr
 ipv4 etr map-server 3.3.3.3 key Wolf1234
 ipv4 etr
 ipv6 itr map-resolver 3.3.3.3
 ipv6 itr
 ipv6 etr map-server 3.3.3.3 key Wolf1234
 ipv6 etr
```

**R3：MS + MR 双栈（课堂笔记 P9 的"写法二"，与 xTR 配套）**

```
router lisp
 site AB
  authentication-key Wolf1234
  eid-prefix 192.168.0.0/16 accept-more-specifics   ! 相当于 192.168.0.0/16 le 32
  eid-prefix 2001:CC1E::/32 accept-more-specifics   ! 相当于 2001:CC1E::/32 le 128
  exit
 !
 ipv4 map-server
 ipv4 map-resolver
 ipv6 map-server
 ipv6 map-resolver
 exit
```

> **为什么必须用"写法二"**
>
> 课堂笔记 P9 上下两块给了 R3 的两种写法。**"写法一"（site A／site B 各列三条 IPv6 `eid-prefix`，只开 `ipv6 map-server` 与 `ipv6 map-resolver`）只覆盖 IPv6**，而 R2／R5 仍在注册 IPv4 前缀——结果就是 **IPv4 注册被 MS 拒绝**。双栈实验请用上面的"写法二"，或在写法一里补上 IPv4 的 `eid-prefix` 与两个 IPv4 开关（见 8.5 节）。

> **IPv6 前缀写法口诀**
>
> `/128` 写主机地址本身（`2001:CC1E:1::1/128`）；**`/64` 必须把主机位归零**（`2001:CC1E:12::/64`）。ETR 的 `database-mapping` 与 MS 的 `eid-prefix` **必须逐字符一致**，差一个比特就是"注册了但查不到"（见 8.4 节）。

### A.4 场景三：PxTR 与非 LISP 站点互通 （课堂笔记 P16）

拓扑变化：Site-B 变成**非 LISP 站点**（R5 Lo0 改 `5.5.5.5/32`、R6 Lo0 改 `6.6.6.6/32`、内网链路改 `56.1.1.0/24`），R5 兼任 **PxTR**。

**R3：MS + MR（授权整个 EID 大段）**

```
router lisp
 site A
  authentication-key Wolf1234
  eid-prefix 192.168.0.0/16 accept-more-specifics
  exit
 !
 ipv4 map-server
 ipv4 map-resolver
 exit
```

**R2：xTR，用 locator-set 并配 use-petr**

```
router lisp
 locator-set A
  23.1.1.2 priority 1 weight 50
  exit
 !
 database-mapping 192.168.1.1/32  locator-set A
 database-mapping 192.168.2.2/32  locator-set A
 database-mapping 192.168.12.0/24 locator-set A
 ipv4 use-petr 5.5.5.5
 ipv4 itr map-resolver 3.3.3.3
 ipv4 itr
 ipv4 etr map-server 3.3.3.3 key Wolf1234
 ipv4 etr
 exit
```

**R5：PxTR（PITR + PETR）+ Null0 汇总吸引流量**

```
ip route 192.168.0.0 255.255.0.0 Null0 tag 1

route-map LISP permit 10
 match tag 1

router ospf 1
 redistribute static subnets route-map LISP

router lisp
 ipv4 route-import map-cache static route-map LISP
 ipv4 proxy-etr
 ipv4 proxy-itr 5.5.5.5
 ipv4 itr map-resolver 3.3.3.3
 exit
```

> **这套配置的三条主线**
>
> ① **Null0 + tag 1 + OSPF 重分发**：让非 LISP 网络知道"去往 `192.168.0.0/16` 先找 PxTR"，同时在解析失败时把报文丢弃防环；② **`ipv4 route-import map-cache static route-map LISP`**：把这条路由导入 Map-Cache（action send-map-request），**这正是 PITR 判断"哪些包该封装"的依据**（课堂留下的问号，见 9.5 节）；③ **`ipv4 proxy-itr 5.5.5.5`**：指定 PITR 封装时的外层源 RLOC；**`ipv4 proxy-etr`** 开启代理解封装。

### A.5 场景四：Alt-Native 映射系统 （课堂笔记 P17、P18）

把映射系统放进独立 VRF（`LISP`），用 802.1Q 子接口实现包分类，MS 与 MR 分离并通过 iBGP 在该 VRF 内交换 EID 前缀。R3 = MS，R4 = MR。

**R2：xTR，用 route-import database 从 RIB 动态导入 EID**

```
route-map C2L deny 10
 match interface GigabitEthernet0/1
route-map C2L permit 20

router lisp
 locator-set A
  23.1.1.2 priority 1 weight 50
  exit
 !
 ipv4 route-import database connected route-map C2L locator-set A
 ipv4 route-import database ospf 100 locator-set A
 ipv4 itr map-resolver 4.4.4.4
 ipv4 itr
 ipv4 etr map-server 3.3.3.3 key Wolf1234
 ipv4 etr
 exit
```

**R5：xTR（与 R2 对称，locator-set B）**

```
route-map C2L deny 10
 match interface GigabitEthernet0/1
route-map C2L permit 20

router lisp
 locator-set B
  45.1.1.5 priority 1 weight 50
  exit
 !
 ipv4 route-import database connected route-map C2L locator-set B
 ipv4 route-import database ospf 100 locator-set B
 ipv4 itr map-resolver 4.4.4.4
 ipv4 itr
 ipv4 etr map-server 3.3.3.3 key Wolf1234
 ipv4 etr
 exit
```

**R3：MS（VRF LISP 子接口 + alt-vrf + BGP redistribute lisp）**

```
interface GigabitEthernet0/0
 ip address 34.1.1.3 255.255.255.0

vrf definition LISP
 rd 3:3
 address-family ipv4
 exit-address-family

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 vrf forwarding LISP
 ip address 10.10.34.3 255.255.255.0

router lisp
 site AB
  authentication-key Wolf1234
  eid-prefix 192.168.0.0/16 accept-more-specifics
  exit
 ipv4 map-server
 ipv4 alt-vrf LISP
 exit

router bgp 34
 bgp router-id 10.10.34.3
 no bgp default ipv4-unicast
 address-family ipv4 vrf LISP
  redistribute lisp
  neighbor 10.10.34.4 remote-as 34
  neighbor 10.10.34.4 activate
 exit-address-family
```

**R4：MR（VRF LISP 子接口 + alt-vrf + iBGP）**

```
interface GigabitEthernet0/0
 ip address 34.1.1.4 255.255.255.0

vrf definition LISP
 rd 4:4
 address-family ipv4
 exit-address-family

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 vrf forwarding LISP
 ip address 10.10.34.4 255.255.255.0

router lisp
 ipv4 map-resolver
 ipv4 alt-vrf LISP
 exit

router bgp 34
 bgp router-id 10.10.34.4
 no bgp default ipv4-unicast
 address-family ipv4 vrf LISP
  neighbor 10.10.34.3 remote-as 34
  neighbor 10.10.34.3 activate
 exit-address-family
```

> **课堂示例勘误（P18）**
>
> 课堂笔记把 R4 的 `ipv4 alt-vrf LISP` 写在了 `router lisp` 进程**之外**（单独成行）。**正确位置应在 `router lisp` 内**（本附录已改正）。另外注意 `route-map C2L` 的作用是**把外网口 Gi0/1 的 connected 路由排除掉**——否则 RLOC 侧地址也会被导入成 EID，污染映射库并造成"用 LISP 解析 RLOC"的循环依赖（见 10.4 节）。
> **还有一处不对称**：课堂原始写法里 `connected` 那行带 `route-map C2L`，**`ospf 100` 那行没有带任何 route-map**（本附录按原文保留）。**生产环境建议给 OSPF 导入也加上过滤**，否则设备学到的全部 OSPF 路由都会被当成 EID 注册出去。

> **这套架构的三个关键点**
>
> ① **包分类靠独立接口或独立 VID**（802.1Q 子接口），不是靠 MAC——子接口与父接口**共用同一个 MAC**（课堂问号的答案，见 10.2 节）；② **MS 必须配 `ipv4 alt-vrf`**，MR 也必须配，ITR 可以用 `ipv4 itr map-resolver` 或 `ipv4 alt-vrf` 二选一；③ **MS 侧的 `redistribute lisp`** 把"此刻真的有 ETR 注册的 EID 前缀"（动态状态）通过 iBGP 交给 MR，而不是把"授权了哪些前缀"（静态配置）交出去（见 10.5 节）。

### A.6 场景五：LISP + DMVPN 综合实验 （课堂笔记 P21、P22）

拓扑：总部 **R1**（xTR，同时是 MS＋MR，两个 VRF：大区 VPN A 与种植 VPN B），分支 **R2／R3**（xTR）。**RLOC 用 underlay 互联地址 `10.1.123.x`**（课堂原始写法），**EID 用 `10.1.1.0/24`，两个 VRF 完全重叠，靠 instance-id 1 与 2 隔离**。笔记拓扑上还给分支侧标了 `10.1.2.0/24`／`10.1.12.0/24`（Branch 1）与 `10.1.3.0/24`／`10.1.13.0/24`（Branch 2）等网段，以及 VLAN 61／172／202——**以你自己的地址规划为准**。

**R1（Hub）：xTR，两个 eid-table 绑定两个实例**

```
router lisp
 locator-set RLOC
  10.1.123.1 priority 1 weight 50
  exit
 !
 eid-table vrf A instance-id 1
  database-mapping 10.1.1.0/24 locator-set RLOC
  exit
 !
 eid-table vrf B instance-id 2
  database-mapping 10.1.1.0/24 locator-set RLOC
  exit
 !
 ipv4 itr map-resolver 10.1.123.1
 ipv4 etr map-server 10.1.123.1 key Wolf1234
 ipv4 etr
 exit
```

**R2（Branch 1）：xTR，用 route-import database connected 动态导入**

```
router lisp
 locator-set RLOC
  10.1.123.2 priority 1 weight 50
  exit
 !
 eid-table vrf A instance-id 1
  ipv4 route-import database connected locator-set RLOC
  exit
 !
 eid-table vrf B instance-id 2
  ipv4 route-import database connected locator-set RLOC
  exit
 !
 ipv4 itr map-resolver 10.1.123.1
 ipv4 etr map-server 10.1.123.1 key Wolf1234
 ipv4 etr
 exit
```

**R3（Branch 2）：与 R2 对称，只改 locator-set 的 RLOC**

```
router lisp
 locator-set RLOC
  10.1.123.3 priority 1 weight 50
  exit
 !
 eid-table vrf A instance-id 1
  ipv4 route-import database connected locator-set RLOC
  exit
 !
 eid-table vrf B instance-id 2
  ipv4 route-import database connected locator-set RLOC
  exit
 !
 ipv4 itr map-resolver 10.1.123.1
 ipv4 etr map-server 10.1.123.1 key Wolf1234
 ipv4 etr
 exit
```

**R1：MS + MR，按 instance-id 分别授权同一个前缀**

```
router lisp
 site A
  authentication-key Wolf1234
  eid-prefix instance-id 1 10.1.0.0/16 accept-more-specifics
  exit
 !
 site B
  authentication-key Wolf1234
  eid-prefix instance-id 2 10.1.0.0/16 accept-more-specifics
  exit
 !
 ipv4 map-server
 ipv4 map-resolver
 exit
```

**R1/R2/R3 共用：IKEv2 + IPsec profile（DMVPN 加密基础）**

```
crypto ikev2 proposal PROP
 encryption aes-cbc-128
 integrity sha256
 group 14
crypto ikev2 policy POU
 proposal PROP
crypto ikev2 keyring KR
 peer DMVPN
  address 0.0.0.0 0.0.0.0
  pre-shared-key Wolf1234
crypto ikev2 profile IKEv2-P
 match identity remote address 0.0.0.0
 authentication remote pre-share
 authentication local pre-share
 keyring local KR
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile IPSEC-P
 set transform-set TS
 set pfs group14
 set ikev2-profile IKEv2-P
```

**Tunnel0 的保护（课堂笔记 P22 右上角）**

```
crypto ipsec profile IPSEC-P
 set transform-set TS
 set ikev2-profile IKEv2-P

interface Tunnel0
 tunnel protection ipsec profile IPSEC-P
```

> **这份配置里最核心的考点**
>
> **两个 VRF 用了完全相同的 EID 前缀 `10.1.1.0/24`，靠 instance-id 1 与 2 区分。**MS 侧也必须按实例分别授权（`eid-prefix instance-id 1 …` 与 `eid-prefix instance-id 2 …` 各写一行），**少写一行就只有一个实例能注册**。这是第 11 章与第 12 章的主线。

> **RLOC 到底该用哪个地址**
>
> 课堂原始写法用 `10.1.123.x`（underlay 互联地址）；**生产环境更推荐用 DMVPN 的 Tunnel0 地址**——这样 LISP 封装后的报文会走 IPsec 隧道得到加密保护，但**双重封装的 MTU 压力必须提前算清**（LISP 36 + mGRE 4 + IPsec 传输模式 24～40 ≈ 64～80 字节，见 12.7 节）。第 12 章的示例就是按这个思路归一化的。

### A.7 课堂原始配置的写法差异与勘误汇总

**表 A-2　课堂笔记里的写法差异与勘误**

| 页 | 课堂写法 | 正确说法 |
| --- | --- | --- |
| P6 | `Router#ig 192.168.6.6`、`Router#ig self all` | 应为 `lig`（LISP Internet Groper）；P10 写的是正确形式 |
| P6／P9 | `key Wolf1234`（不带密钥类型） | 等价于 `key 0 Wolf1234`；是否必须写 0／6／7 以设备 `?` 为准，**关键是两端密钥字符串一致** |
| P6／P9 | `priority 1 weight 50` | 合法取值：priority 0～255、weight 0～100；本笔记正文统一写 `weight 100`，两者等价 |
| P8 | Loopback0 与 Gi0/0 都写 `ipv6 address CCIE 0:0:5::5/128` | 同一设备两个接口不能配同一地址；链路口应使用该链路的 `/64` |
| P8 | `2001:ccie::5:0:0:0:0:5/128` | 不是合法缩写，正确展开为 `2001:ccie:5::5/128` |
| P9 | MS"写法一"只授权 IPv6、只开 `ipv6 map-server`／`ipv6 map-resolver` | 与仍在注册 IPv4 的 xTR 不配套，**IPv4 注册会被拒**；双栈请用"写法二" |
| P18 | R4 的 `ipv4 alt-vrf LISP` 写在 `router lisp` 之外 | 应移入 `router lisp` 进程内 |
| P19 | 私有地址规划三列标题都写成 `Site-1` | 应为 Site-1／Site-2／Site-3 |
| P22 | 末尾重复的 `clear ip lisp map-cache eid-table vrf A`／`instance-id 1` | 第二次应属 vrf B／instance 2；重复执行没有额外效果 |
| P9／P10 | `show ip lisp site` 与 `show lisp site` 两种写法并存 | 不同 IOS／IOS-XE／NX-OS 版本命令形态不同，**以设备 `?` 补全为准** |

本章小结

1.  五个场景的配置脚本都能直接粘贴：**IPv4 最小可用（A.2）、IPv6 双栈（A.3）、PxTR 互通（A.4）、Alt-Native（A.5）、LISP + DMVPN（A.6）**。
2.  xTR 侧永远只有五类命令：`database-mapping`（或 `route-import database`）、`ipv4 itr`、`ipv4 etr`、`ipv4 itr map-resolver`、`ipv4 etr map-server … key …`；**多 RLOC 时用 locator-set**。
3.  MS 侧永远只有两类东西：**site 块（authentication-key + eid-prefix 授权）** 与 **map-server／map-resolver 开关**。
4.  综合实验的核心：**两个 VRF 共用同一个 EID 前缀，靠 instance-id 隔离**；MS 侧必须按实例各写一行授权。
5.  课堂原始写法与本笔记规范写法的差异集中在三处：**密钥类型、weight 取值、命令形态**——语义等价，以设备为准。
6.  七处勘误必须记住：`ig` 应为 `lig`、P8 重复地址、P8 非法缩写、P9 MS 写法一不配套、P18 alt-vrf 位置、P19 站点标题、P22 重复 clear。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：xTR 侧固定要配哪五类命令？多 RLOC 时怎么简化？

① `database-mapping`（或 `route-import database`）定义本地 EID 与 RLOC；② `ipv4 itr` 开启封装；③ `ipv4 etr` 开启解封装与注册；④ `ipv4 itr map-resolver <MR>` 指定解析目标；⑤ `ipv4 etr map-server <MS> key <密钥>` 指定注册目标与密钥。多 RLOC 时用 **locator-set** 定义一次、引用多处。

**为什么：** ② 与 ④ 是两条独立命令，只配 ④ 不会成为 ITR（现象是单向通）。locator-set 的价值是改动只改一处。

#### 问：MS 侧配置的两个核心要素是什么？为什么说 site 块是安全边界？

① **site 块**：`authentication-key`（认证密钥）+ `eid-prefix`（授权前缀列表）；② **`ipv4 map-server`／`ipv4 map-resolver`** 开关。

**为什么：** RFC 9301 §8.2 要求 MS 只接受为该 ETR 配置过的 EID 前缀，否则映射系统暴露在最简单的 EID 前缀劫持攻击之下。所以每个站点一个 site、只列自己的前缀、每个 site 不同密钥。

#### 问：PxTR 场景里 R5 的四类配置各起什么作用？

① `ip route 192.168.0.0 255.255.0.0 Null0 tag 1`：占住 EID 空间并防环；② `route-map LISP permit 10` + `match tag 1`：精确控制范围；③ `redistribute static subnets route-map LISP`：把流量吸引到 PxTR；④ `ipv4 route-import map-cache static route-map LISP` + `ipv4 proxy-itr 5.5.5.5` + `ipv4 proxy-etr`：让匹配前缀的包触发解析并封装，并代理解封装。

**为什么：** 第 ④ 步里的 route-import map-cache 就是"PITR 怎么判断哪些包该封装"的答案（课堂留下的问号）。

#### 问：Alt-Native 架构里 R3 与 R4 各必须配什么？`redistribute lisp` 解决什么问题？

R3（MS）：VRF LISP + 802.1Q 子接口、`ipv4 map-server`、**`ipv4 alt-vrf LISP`**、BGP 的 `redistribute lisp`；R4（MR）：同样的 VRF 与子接口、`ipv4 map-resolver`、**`ipv4 alt-vrf LISP`**（必须在 `router lisp` 内），并与 R3 建 iBGP。

**为什么：** `redistribute lisp` 把"MS 注册表里此刻真的有 ETR 注册的 EID 前缀"（动态状态）重分发进 BGP，让 MR 知道该把 Map-Request 转给哪个 MS——而不是把静态的授权列表交出去。

#### 问：综合实验里为什么两个 VRF 可以用同一个 `10.1.1.0/24`？MS 侧要怎么配？

因为两个接口分别绑定到不同 VRF（路由表独立），LISP 侧又分别绑定 instance-id 1 与 2，**同一个前缀在两套实例里各有一条独立映射**，ETR 解封装时用 Instance ID 决定查哪张表。MS 侧必须**按实例各写一行授权**：`eid-prefix instance-id 1 10.1.0.0/16 accept-more-specifics` 与 `eid-prefix instance-id 2 10.1.0.0/16 accept-more-specifics`。

**为什么：** 少写一行就只有一个实例能注册；两个 eid-table 绑到同一个 Instance-ID 则会造成两个 VRF 的流量互串。

#### 问：课堂笔记 P8 的地址配置有什么问题？正确的写法是什么？

① Loopback0 与 Gi0/0 用了同一个 `/128` 地址（冲突）；**Loopback 用 `/128`、链路口应使用该链路的 `/64`**。② 手写展开结果 `2001:ccie::5:0:0:0:0:5` 不是合法缩写，正确为 `2001:ccie:5::5`。

**为什么：** 实验时用 `show ipv6 interface` 看设备实际拼出来的地址，不要靠手算。

#### 问：为什么本附录保留课堂原始地址，而第 12 章把 RLOC 换成了 Tunnel0 地址？

课堂笔记 P21 的原始写法是 **RLOC 用 underlay 互联地址 `10.1.123.x`、R1 同时做 xTR 与 MS＋MR**；第 12 章为了讲清 DMVPN 与 LISP 的配合，把 RLOC 换成 **Tunnel0 地址 `172.16.1.x`**、MS 独立成 `3.3.3.3`。

**为什么：** 两种写法结构完全相同。**生产环境更推荐用 Tunnel0 地址**——LISP 封装后的报文会走 IPsec 隧道得到加密，但必须提前算清双重封装的 MTU（约 64～80 字节开销）。

## B 报文与字段速查表

> **本章目标**
>
> 把 LISP 的**数据面封装头**与**控制面四种报文**压缩成可以背的速查表：每个字段在哪一层、谁填、什么含义、什么时候有意义。抓包排错时对照本附录，就能直接读懂包结构。

### B.1 数据面封装总览

课堂笔记 P1／P2 的一句话总结：**LISP 封装之前是 `| IP | DATA |`，封装之后是 `| IP | UDP | LISP | IP | DATA |`。**外层 IP 头由 ITR 填（源目 RLOC），内层 IP 头由主机填（源目 EID），**内层头从源主机到目的主机一个比特都不变**（唯一例外是 TTL 修正，见 B.5）。

**IPv4 EID / IPv4 RLOC 的数据报文头（课堂笔记 P1-P2 原图结构）**

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version|  IHL  |    Type of Service     |       Total Length    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|        Identification         |Flags|    Fragment Offset      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Time to Live |   Protocol 17 |       Header Checksum         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 Source Routing Locator  RLOC                  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|              Destination Routing Locator  RLOC                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|    Source Port  xxxx         |    Dest Port  4341             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           UDP Length          |        UDP Checksum           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|N|L|E|V|I|R|K|K|          Nonce / Map-Version                  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Instance ID / Locator-Status-Bits                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version|  IHL  |    Type of Service     |       Total Length    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|        Identification         |Flags|    Fragment Offset      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Time to Live |   Protocol   |       Header Checksum         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Source EID                                 |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                  Destination EID                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**表 B-1　四层头各自由谁填、承载什么地址**

| 层 | 谁填 | 承载的地址 | 备注 |
| --- | --- | --- | --- |
| 外层 IPv4 头 | **ITR**（课堂笔记标注 "ITR supplies RLOCs"） | 源 RLOC → 目的 RLOC | 协议号恒为 `17`；underlay 只认这一层 |
| UDP 头 | ITR | — | 目的端口 `4341`；源端口由 ITR 选（通常对内层五元组做哈希） |
| LISP 头（8 字节） | ITR | — | 标志位 + Nonce／Map-Version + Instance ID／LSB |
| 内层 IPv4 头 | **源主机**（课堂笔记标注 "Host supplies EIDs"） | 源 EID → 目的 EID | ITR 不改（除 TTL 修正规则） |

### B.2 外层 IP 头字段

**表 B-2　外层 IPv4 头中与 LISP 相关的字段**

| 字段 | 取值／谁填 | 排错含义 |
| --- | --- | --- |
| Version / IHL | ITR 填，IPv4 | IPv6-in-IPv4 时外层仍是 IPv4 头 |
| Total Length | 内层长度 + 36 | 封装后包长增加 36 字节，**MTU 排错的依据** |
| **TTL** | ITR 从内层 TTL 复制 | 外层 TTL 只管 underlay 能走几跳；traceroute 会看到两套跳数 |
| **Protocol** | **17（UDP）** | 这就是 LISP 能在中间网络"伪装成普通 UDP"的原因 |
| **Source Routing Locator** | ITR 自己的 RLOC | 抓包看这个地址，确认 ITR 用对了 RLOC（多 RLOC 时尤其重要） |
| **Destination Routing Locator** | 对端 ETR 的 RLOC（来自 Map-Cache） | 抓包看到错误的 RLOC = 映射选路问题（priority／weight） |
| DF 位 | 实现相关；RFC 9300 建议置 1 | DF=1 时超 MTU 的包被丢并回 ICMP（PMTUD 依赖它） |

### B.3 UDP 头字段

**表 B-3　UDP 头字段**

| 字段 | 取值 | 说明 |
| --- | --- | --- |
| **Source Port** | 由 ITR 选择（课堂笔记写 "Random"） | 主流实现**对内层五元组做哈希**，让同一条流固定走同一条 ECMP 路径；接收端忽略该值 |
| **Dest Port** | `4341`（数据面） | 控制面报文用 `4342`——**抓包看端口就能区分业务流量与映射查询** |
| UDP Length | 8 + LISP 头 8 + 内层包长 | — |
| UDP Checksum | 按 UDP 规则计算 | — |

### B.4 LISP 头（8 字节）逐位速查

**表 B-4　LISP 头标志位**

| 位 | 名称 | 置 1 的含义 | 约束 |
| --- | --- | --- | --- |
| **N** | Nonce-present | 第一个 32 位字的低 24 位是 nonce | **N 与 V 不能同时为 1**；同时为 1 时 ETR 必须当 nonce 处理 |
| **L** | Locator-Status-Bits enabled | 第二个 32 位字里的 LSB 正在使用 | 每一位对应 Map-Reply 里的第 n 个 RLOC，置 1 表示"该 RLOC 在源站点是 up 的" |
| **E** | Echo-Nonce-Request | 请求对端在回程包里回显 nonce | **N=0 时该位无意义、必须被忽略** |
| **V** | Map-Version present | 24 位被拆成源 Map-Version（高 12 位）+ 目的 Map-Version（低 12 位） | 置 1 时 N 必须为 0 |
| **I** | Instance-ID | 第二个 32 位字**高 24 位是 Instance ID**，低 8 位才是 LSB | 即 LSB 字段从 32 位缩减为 8 位；L=0 时低 8 位发 0、收端忽略 |
| **R** | 保留 | — | 发送必须置 0，接收必须忽略 |
| **KK** | 2 位加密标识 | 报文被加密时使用 | 未加密时为 `00` |

**表 B-5　LISP 头的两个多比特字段**

| 字段 | 宽度 | 何时有意义 | 含义 |
| --- | --- | --- | --- |
| Nonce | 24 位 | N=1 | ITR 随机生成，用于让对端回显以探测路径可达性；**发往不同 RLOC 的 nonce 必须不同** |
| Source Map-Version | 12 位 | V=1 | 源 EID 前缀的映射版本号 |
| Dest Map-Version | 12 位 | V=1 | 目的 EID 前缀的映射版本号；对端 ETR 比对本地数据库版本，**不一致即知映射变了** |
| **Instance ID** | 24 位 | I=1 | 标识 EID 空间，范围 `0`～`16777215`；**默认 VRF 对应 0** |
| Locator-Status-Bits | 32 位（I=0）或 8 位（I=1） | L=1 | 每一位对应 Map-Reply 里第 n 个 RLOC 的可达状态 |

> **最常见的形态：8 字节全 0**
>
> 当 **N=0 且 V=0** 时，Nonce 与 Map-Version 字段都填 0、接收方忽略；**I=0 时 Instance ID 字段也全 0**。所以"普通 LISP 包"的 LISP 头**很可能 8 字节全是 0**——这不是异常，而是默认 instance-id 0 场景下最常见的形态。抓包看到全 0 的 LISP 头不要慌。

### B.5 内层 IP 头与 TTL 规则

**表 B-6　内层头的三条 TTL 规则（RFC 9300）**

| 场景 | 规则 | 为什么 |
| --- | --- | --- |
| ITR 封装时 | 外层 TTL **应**从内层 TTL 复制 | 让外层跳数与主机视角保持一致 |
| ETR 解封装时 | **若外层 TTL 小于内层 TTL，必须把内层 TTL 改成外层 TTL 的值** | 防止内层 TTL 在"封装→解封装→再封装"循环里不降反升，**这是防隧道环路的关键** |
| 既是 ETR 又是 ITR（解封装后再封装） | 新外层头的 TTL = 旧外层头 TTL − 1 | 保证 TTL 单调递减，环路终会被打破 |

> **TTL 带来的两个可见现象**
>
> ① **traceroute 会看到两套地址**：前几跳是 Site-A 内部的 EID 路由器，中间跳变成 RLOC 地址（underlay 路由器回 ICMP），最后几跳又变回 EID——**这是 LISP 的典型特征，不是故障**；② 内层 IPv6 包超 MTU 时，**ITR 不能分片，只能丢包并回 ICMPv6 Packet Too Big**（见 8.6 节）。

### B.6 控制面四种报文

**表 B-7　四种控制面报文**

| 报文 | 谁发给谁 | 目的端口 | 作用 | 关键点 |
| --- | --- | --- | --- | --- |
| **Map-Register** | ETR → MS | `4342` | 注册本站点 EID 前缀与 RLOC | 带认证数据（`authentication-key`，SHA-1 HMAC）；**建议每 1 分钟一次**；MS 3 分钟收不到即删除注册；快速注册最快 20 秒一次、最长 5 分钟 |
| **Map-Request** | ITR → MR（MR 再转给 MS／ETR） | `4342` | 查询某个 EID 的映射 | 带 ITR-RLOC 地址（供回包）；**重传 10 次未收到应答后必须等待 30 秒**；带 `P` 位的探测请求绝不能发给映射系统 |
| **Map-Reply** | ETR → ITR（可经 MS 转发） | `4342` | 返回 EID → RLOC 映射 | 含每个 RLOC 的 priority／weight 与 **Record TTL**（0 = 立即删除缓存；`0xffffffff` = 接收方自定；Cisco 默认 1440 分钟）；**Record 数量可以多于请求的数量** |
| **Map-Notify** | MS → ETR | `4342` | 确认注册、通知映射变更 | 与 Map-Register 配套使用 |

> **一句话记住方向**
>
> **ETR 发注册给 MS；ITR 发解析给 MR。**（课堂笔记 P3 的结论）Map-Reply 由**目的站点的 ETR** 发出，所以 **priority／weight 控制的是入向流量**——想让别人怎么来访问你，就在你自己这边配（见 4.6 节）。

### B.7 action 码与负缓存

**表 B-8　action 码全表（RFC 9301 §12.3）**

| 值 | 名称 | ITR 行为 | 设备上常见显示 |
| --- | --- | --- | --- |
| `0` | No-Action | 条目保活，**不封装也不丢** | 少见 |
| `1` | **Natively-Forward** | 原生转发；**若配了 `use-petr` 则封装给 PETR** | `forward-native` |
| `2` | **Send-Map-Request** | 匹配该条目的报文**触发 Map-Request**（并丢弃该包） | `send-map-request` |
| `3` | Drop/No-Reason | 丢包，应回 ICMP Destination Unreachable | `drop` |
| `4` | Drop/Policy-Denied | 丢包，策略拒绝 | 少见（RFC 9301 新增） |
| `5` | Drop/Auth-Failure | 丢包，认证失败 | 少见（RFC 9301 新增） |
| — | （有映射的正常条目） | **封装转发** | `complete` |

**表 B-9　Negative Map-Reply 的来源与 TTL**

| 谁回的 | 条件 | action | TTL |
| --- | --- | --- | --- |
| MR | 能确定被请求的 EID 不存在 | Natively-Forward | **15 分钟** |
| MS | 匹配授权聚合前缀但落在"空洞"（无更明细的已注册前缀） | Natively-Forward | **1 分钟**（匹配已委派但当前无 ETR 注册的明细前缀）／**15 分钟**（未委派部分，说明它不是 LISP EID） |
| MS／MR | 为减少负缓存条目主动返回 | Natively-Forward | 15 分钟 |

> **为什么负缓存要分 1 分钟与 15 分钟**
>
> **"这个前缀本来就该有 LISP 站点，只是现在没人注册" → 1 分钟**（很快会有人注册，别缓存太久）；**"这个地址根本不是 LISP EID" → 15 分钟**（短期不会变，减少查询）。实操含义：**新站点上线后，对端最多要等 1 分钟才能解析到**——这就是"配置都对但还是不通，等一会儿就好了"的原因（见 4.7 节）。

### B.8 封装开销与端口速查

**表 B-10　各种封装组合的开销**

| 封装类型 | 外层 IP | UDP | LISP | 合计 | 1500 MTU 下可用内层 |
| --- | --- | --- | --- | --- | --- |
| IPv4-in-IPv4 | 20 | 8 | 8 | **36 字节** | 1464 |
| IPv6-in-IPv4 | 20 | 8 | 8 | **36 字节** | 1464（内层 IPv6 头本身 40 字节） |
| IPv6-in-IPv6 | 40 | 8 | 8 | **56 字节** | 1444 |
| LISP + DMVPN（mGRE + IPsec 传输模式） | LISP 36 + mGRE 4 + IPsec 24～40 | **约 64～80 字节** | 约 1420～1436 |

**表 B-11　端口、协议号与关键数值速查**

| 项 | 值 | 说明 |
| --- | --- | --- |
| 数据面 UDP 目的端口 | `4341` | 封装后的业务流量 |
| 控制面 UDP 目的端口 | `4342` | Map-Request／Reply／Register／Notify |
| 外层 IP 协议号 | `17` | 恒为 UDP |
| Map-Register 周期 | 建议 **1 分钟** | MS 超时 **3 分钟**；快速注册最快 20 秒一次、最长 5 分钟 |
| Map-Cache 默认 TTL | **1440 分钟**（24 小时） | `ipv4 etr map-cache-ttl` 可调，范围 60～10080 |
| Map-Cache 默认容量 | **1000 条** | `ipv4 map-cache-limit` 可调，范围 0～10000 |
| priority / weight | priority 0～255、weight 0～100 | 写在 locator-set 成员或 database-mapping 后 |
| Instance ID | 24 位，0～16777215 | 默认 VRF 对应 `0` |
| Map-Request 重传 | 重传 10 次后**等待 30 秒** | 映射系统不可达时访问新地址会明显卡顿 |

本章小结

1.  封装结构：**外层 IP（RLOC→RLOC，协议号 17）＋ UDP（目的 4341）＋ LISP 头 8 字节 ＋ 内层 IP（EID→EID）**。
2.  LISP 头 8 字节：**N L E V I R KK + 24 位 Nonce/Map-Version + 32 位 Instance ID/LSB**；最常见的形态是**全 0**。
3.  TTL 三条规则：ITR 外层从内层复制；ETR 外层小于内层时把内层改成外层值；解封装后再封装时新外层 = 旧外层 − 1。**这是防隧道环路的关键。**
4.  控制面四种报文全部走 **UDP 4342**：**ETR→MS 注册（Map-Register／Map-Notify）、ITR→MR 解析（Map-Request／Map-Reply）**。
5.  action 码：**0 不动作、1 原生转发、2 触发解析、3／4／5 丢包**；设备上对应 `complete`／`forward-native`／`send-map-request`／`drop`。
6.  负缓存 TTL：**1 分钟**（本该有 LISP 站点但无人注册）与 **15 分钟**（根本不是 EID）——解释"刚配好要等一会儿才通"。
7.  开销：IPv4-in-IPv4 与 IPv6-in-IPv4 **36 字节**、IPv6-in-IPv6 **56 字节**、叠加 DMVPN **约 64～80 字节**。
8.  数值必背：注册 1 分钟／超时 3 分钟、Map-Cache TTL 1440 分钟、容量 1000 条、Map-Request 重传 10 次后等 30 秒。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：写出 LISP 数据面封装的四层结构，并说明每层由谁填、承载什么地址。

外层 IPv4 头（**ITR 填，源 RLOC → 目的 RLOC，协议号 17**）→ UDP 头（**目的端口 4341**）→ LISP 头（8 字节，ITR 填）→ 内层 IP 头（**源主机填，源 EID → 目的 EID**）。

**为什么：** underlay 只认外层头；内层头从源主机到目的主机一个比特都不变（唯一例外是 TTL 修正），这正是"主机零改动"的实现方式。

#### 问：LISP 头的五个标志位 N／L／E／V／I 各表示什么？哪两位不能同时为 1？

**N** = Nonce-present（低 24 位是 nonce）；**L** = Locator-Status-Bits enabled；**E** = Echo-Nonce-Request（请求对端回显 nonce）；**V** = Map-Version present（24 位拆成源 12 位 + 目的 12 位）；**I** = Instance-ID（第二个字高 24 位是 Instance ID，LSB 缩减为 8 位）。**N 与 V 不能同时为 1**。

**为什么：** N=0 时 E 位无意义必须被忽略；I=1 且 L=0 时低 8 位发 0、收端忽略。普通场景（默认 instance-id 0）下这 8 字节很可能全是 0。

#### 问：内层 TTL 有哪三条规则？为什么必须这么规定？

① ITR 封装时外层 TTL 从内层复制；② ETR 解封装时若外层 TTL 小于内层 TTL，**必须把内层 TTL 改成外层值**；③ 同一台设备解封装后再封装时，新外层 TTL = 旧外层 TTL − 1。

**为什么：** 如果不修正，内层 TTL 在"封装→解封装→再封装"的循环里会不降反升，**隧道环路永远不会被打破**。这也解释了 traceroute 为什么会看到 EID → RLOC → EID 的地址跳变。

#### 问：四种控制面报文各是谁发给谁、走哪个端口？Map-Reply 由谁发出，这意味着什么？

全部走 **UDP 4342**：Map-Register（ETR→MS）、Map-Notify（MS→ETR）、Map-Request（ITR→MR，再转给 MS／ETR）、Map-Reply（**目的站点的 ETR → ITR**）。

**为什么：** 因为 Map-Reply 是**目的站点的 ETR** 发的，它写的 priority／weight 决定了**源站点 ITR 怎么选路**——所以 **priority／weight 控制的是入向流量**，想让别人怎么来访问你，就在你自己这边配。

#### 问：action 码 0～5 分别是什么？设备上对应的显示是什么？

0 No-Action（保活，不封装也不丢）；1 Natively-Forward（原生转发，配了 use-petr 则封装给 PETR）；2 Send-Map-Request（匹配该条目的报文触发解析）；3 Drop/No-Reason（丢包回 ICMP）；4 Drop/Policy-Denied；5 Drop/Auth-Failure。设备上常见显示为 `complete`（有映射可封装）／`forward-native`／`send-map-request`／`drop`。

**为什么：** RFC 6830 只有 0～3，**RFC 9301 新增了 4 与 5**。看到 `forward-native` 就说明这个目的不是 LISP EID。

#### 问：Negative Map-Reply 的 TTL 为什么有 1 分钟和 15 分钟两种？实操上意味着什么？

**1 分钟**：该前缀"本来就该有 LISP 站点，只是此刻没人注册"（很快会有人注册，别缓存太久）；**15 分钟**：该地址"根本不是 LISP EID"（短期不会变，缓存久一点减少查询）。

**为什么：** 实操含义：**新站点上线后，对端最多要等 1 分钟才能解析到**（如果它之前查过并缓存了负条目）。想立刻验证就在 ITR 上 `clear ip lisp map-cache`。

#### 问：IPv4-in-IPv4、IPv6-in-IPv4、IPv6-in-IPv6 的封装开销各是多少？叠加 DMVPN 后呢？

IPv4-in-IPv4 **36 字节**（20+8+8）；IPv6-in-IPv4 也是 **36 字节**（外层仍是 IPv4 头）；IPv6-in-IPv6 **56 字节**（外层 IPv6 头 40 字节）。叠加 DMVPN 后约 **64～80 字节**（LISP 36 + mGRE 4 + IPsec 传输模式 24～40）。

**为什么：** 1500 MTU 下可用内层分别约 1464、1464、1444、1420～1436 字节。**"小包通、大包不通"就是 MTU 问题的典型特征。**

#### 问：Map-Cache 的默认 TTL 与默认容量是多少？各自怎么调？

默认 TTL **1440 分钟（24 小时）**，用 `ipv4 etr map-cache-ttl <分钟>` 调整（范围 60～10080）；默认容量上限 **1000 条**，用 `ipv4 map-cache-limit <条目数>` 调整（范围 0～10000）。

**为什么：** Map-Reply 里的 **Record TTL** 还有两个特殊值：`0` = 接收方必须立即从缓存删除；`0xffffffff` = 接收方自行决定缓存多久。

## C 命令速查与期望输出样例

> **本章目标**
>
> 把全书的 `show`／`lig`／`clear` 命令汇成一张可检索的表：**每条命令在哪台设备上执行、看什么、正常标志是什么**；并给出关键命令的**期望输出样例与判读方法**，让你在实验里能"照着输出判断对错"，而不是只记住命令拼写。

### C.1 按角色分组的命令速查

**表 C-1　xTR（ITR／ETR）上的命令**

| 命令 | 看什么 | 正常标志 |
| --- | --- | --- |
| `show ip lisp` | 本机 LISP 角色与映射系统地址 | **ITR 与 ETR 都 enabled**；Map-Resolver／Map-Server 地址正确；PxTR 场景还要看 Proxy ITR／ETR |
| `show ip lisp database` | 本地要注册的映射（我的地盘） | 前缀齐全、State `up`、Last-Reg 在 1 分钟内刷新 |
| `show ip lisp map-cache` | 学到的对端映射（别人的地盘） | 有对端 EID 条目，Producer 为 `map-reply`，State `up`，expires 接近 24 小时 |
| `show ip lisp forwarding eid remote <EID>` | 去往某个远端 EID 的转发表项 | 能看到封装用的外层目的 RLOC（**不同版本命令可能不同，以 `?` 为准**） |
| `show ip cef <EID>` | CEF 条目 | 能看到 LISP 封装相关的转发表项 |
| `show ip lisp route-import map-cache` | PxTR 场景导入的 Map-Cache 条目 | 能看到来自 tag 1 静态路由的前缀及其 action |
| `lig <EID>`／`lig self all`／`lig self ipv4`／`lig self ipv6` | 直接向映射系统发一次 Map-Request | 返回 `complete` 与 RLOC；`Natively-Forward` = 目的不是 LISP EID；Negative = 没注册或没授权；超时 = 解析路径不通 |
| `clear ip lisp map-cache` | 清空缓存，让映射立即重新解析 | 清完再 ping 应立刻触发一次 Map-Request 并恢复连通（**会中断流量**） |

**表 C-2　MS／MR 上的命令**

| 命令 | 看什么 | 正常标志 |
| --- | --- | --- |
| `show lisp site`（或 `show ip lisp site`） | 收到的注册 | 每个站点的 EID 前缀都在；`Who Registered` 是各自 xTR 的 RLOC；`Last Register` 在 1 分钟内持续刷新 |
| `show lisp site <名字>` | 某个站点的详细注册信息 | 前缀列表、注册来源、认证状态均正常 |
| `show lisp site <名字> instance-id <ID>` | 按实例看注册（多租户场景） | 同一个前缀在 instance-id 1 与 2 里各有一条注册 |
| `show ip lisp` | MS／MR 开关 | `map-server`／`map-resolver` enabled；双栈要 IPv4 与 IPv6 四个开关都开 |
| `show bgp vpnv4 vrf LISP` | Alt-Native 架构下 MR 学到的 EID 前缀 | 能看到各 EID 前缀的 BGP 路由，下一跳指向 MS |

**表 C-3　IPv6 与多实例场景的命令**

| 命令 | 对应 IPv4 命令 | 说明 |
| --- | --- | --- |
| `show ipv6 lisp` | `show ip lisp` | 看 IPv6 的角色开关 |
| `show ipv6 lisp database` | `show ip lisp database` | 本地 IPv6 EID 映射 |
| `show ipv6 lisp map-cache` | `show ip lisp map-cache` | 对端 IPv6 EID 映射 |
| `show ipv6 lisp forwarding eid remote 2001:ccie:6::6` | `show ip lisp forwarding eid remote 192.168.6.6` | 去往远端 IPv6 EID 的转发表项 |
| `lig 2001:ccie:6::6` | `lig 192.168.6.6` | 解析 IPv6 EID |
| `show ip lisp eid-table database` | — | 按 eid-table 看本地映射（综合实验） |
| `show ip lisp eid-table vrf A database` | — | 指定 VRF 看映射 |
| `show ip lisp instance-id 1 database` | — | 指定实例看映射 |
| `show ip lisp map-cache eid-table vrf A`／`show ip lisp map-cache instance-id 1` | — | 按 VRF／实例看缓存 |
| `show ip lisp eid-table vrf A forwarding eid remote 10.1.1.1` | — | 按 VRF 看远端 EID 的转发表项 |
| `lig eid-table vrf A 10.1.1.1`／`lig instance-id 1 10.1.1.1` | — | 按 VRF／实例解析 |
| `clear ip lisp map-cache eid-table vrf A`／`clear ip lisp map-cache instance-id 1`／`clear ip lisp map-cache *` | `clear ip lisp map-cache` | 按 VRF／实例／全部清缓存 |
| `show ipv6 interface <接口>` | `show ip interface` | **核对 general-prefix 拼接出来的地址** |

### C.2 课堂笔记里出现过的全部验证命令（逐页还原）

**P6 的验证命令（含一处笔误）**

```
Router#show ip lisp                    //查看本地LISP协议状态与角色
Router#show ip lisp site               //MS上查看EID的注册情况
Router#show ip lisp database           //ITR上查看本地的EID映射
Router#show ip lisp map-cache          //ITR上查看对方站点的EID映射
Router#show ip lisp forwarding eid remote 192.168.6.6   //ITR上查看如何去往EID 192.168.6.6
Router#ig 192.168.6.6                  //ITR上尝试解析EID 192.168.6.6对应的RLOC
Router#ig self all                     //ITR上尝试解析本站点的所有EID
```

> **课堂示例勘误（P6）**
>
> 最后两行的 `ig` 是笔误，**正确命令是 `lig`**（LISP Internet Groper，RFC 6835）。P10 的清单里写的就是正确的 `lig`。**本笔记正文与附录一律使用 `lig`。**

**P9 与 P10 的验证命令（IPv6 与 lig 补充）**

```
! —— P9：双栈 ——
Router#show ip lisp                    //查看本地IPv4 LISP协议状态与角色
Router#show ipv6 lisp                  //查看本地IPv6 LISP协议状态与角色
Router#show lisp site                  //MS上查看EID的注册情况
Router#show ip lisp database           //ITR上查看本地的IPv4 EID映射
Router#show ipv6 lisp database         //ITR上查看本地的IPv6 EID映射

! —— P10：全集（lig 写法正确）——
Router#show lisp site                                        //MS上查看EID的注册情况
Router#show ip lisp database                                 //ITR上查看本地的IPv4 EID映射
Router#show ipv6 lisp database                               //ITR上查看本地的IPv6 EID映射
Router#show ip lisp map-cache                                //ITR上查看对方站点的IPv4 EID映射
Router#show ipv6 lisp map-cache                              //ITR上查看对方站点的IPv6 EID映射
Router#show ip lisp forwarding eid remote 192.168.6.6        //ITR上查看如何去往EID 192.168.6.6
Router#show ipv6 lisp forwarding eid remote 2001:ccie:6::6   //ITR上查看如何去往EID 2001:ccie:6::6
Router#lig 192.168.6.6                                       //ITR上尝试解析EID 192.168.6.6对应的RLOC
Router#lig 2001:ccie:6::6                                    //ITR上尝试解析EID 2001:ccie:6::6对应的RLOC
Router#lig self all                                          //ITR上尝试解析本站点的所有EID
Router#lig self ipv4                                         //ITR上尝试解析本站点的所有IPv4 EID
Router#lig self ipv6                                         //ITR上尝试解析本站点的所有IPv6 EID
```

**P21／P22：综合实验的实例与 eid-table 命令**

```
Router#show ip lisp eid-table database
Router#show ip lisp map-cache
Router#show ip lisp forwarding eid remote 10.1.1.1
Router#lig 10.1.1.1
Router#clear ip lisp map-cache
Router#show ip lisp eid-table vrf A database
Router#show ip lisp instance-id 1 database
Router#show ip lisp map-cache eid-table vrf A
Router#show ip lisp map-cache instance-id 1
Router#show ip lisp eid-table vrf A forwarding eid remote 10.1.1.1
Router#lig eid-table vrf A 10.1.1.1
Router#lig instance-id 1 10.1.1.1
Router#clear ip lisp map-cache eid-table vrf A
Router#clear ip lisp map-cache instance-id 1
Router#show ip lisp eid-table vrf B database
Router#show ip lisp instance-id 2 database
Router#show ip lisp map-cache eid-table vrf B
Router#show ip lisp map-cache instance-id 2
Router#show ip lisp eid-table vrf B forwarding eid remote 10.1.3.3
Router#lig eid-table vrf B 10.1.3.3
Router#lig instance-id 2 10.1.3.3
Router#clear ip lisp map-cache *
! 课堂笔记在这里重复写了一次 clear ... vrf A / instance-id 1，
! 按上下文应属 vrf B / instance 2（见 12.6 节勘误）
```

### C.3 期望输出样例与判读

下面的输出样例用于"对照判读"，**字段名与排版在不同 IOS／IOS-XE／NX-OS 版本上会有差异**，以设备实际输出为准。

**show ip lisp：角色与映射系统地址**

```
R2# show ip lisp
  ITR enabled
  ETR enabled
  Map-Resolver configured: 3.3.3.3
  Map-Server configured: 3.3.3.3
! 判读：四个要素齐全才算正常。缺 ITR enabled = 单向通；
! 缺 ETR enabled = 对端发来的包无法解封装、MS 上没有注册
```

**show ip lisp database：本地要注册的映射**

```
R2# show ip lisp database
LISP EID-to-RLOC Mapping Database for EID-table default IID 0, 3 entries

192.168.1.1/32, local
  Locator   Priority/Weight  State  Create/Last-Reg
  23.1.1.2  1/50             up     00:10:12/00:00:21
192.168.2.2/32, local
  Locator   Priority/Weight  State  Create/Last-Reg
  23.1.1.2  1/50             up     00:10:12/00:00:21
192.168.12.0/24, local
  Locator   Priority/Weight  State  Create/Last-Reg
  23.1.1.2  1/50             up     00:10:12/00:00:21
! 判读：① 三个前缀是否齐全（含 xTR 自己的 Loopback）；
! ② State 必须是 up；③ Last-Reg 在 1 分钟内持续刷新 = 注册保活正常；
! ④ Priority/Weight 与你配的一致（课堂示例是 1/50）
```

**show lisp site：MS 上的注册情况**

```
R3# show lisp site
LISP Site Registration Information
Site Name      Last Register   Who Registered      EID Prefix
A              00:00:21 ago    23.1.1.2            192.168.1.1/32
A              00:00:21 ago    23.1.1.2            192.168.2.2/32
A              00:00:21 ago    23.1.1.2            192.168.12.0/24
B              00:00:33 ago    45.1.1.5            192.168.5.5/32
B              00:00:33 ago    45.1.1.5            192.168.6.6/32
B              00:00:33 ago    45.1.1.5            192.168.56.0/24
! 判读：① 两个站点六个前缀都在；② Who Registered 是各自 xTR 的 RLOC；
! ③ Last Register 在 1 分钟内刷新（涨到 3 分钟 = 保活断了，MS 会删除注册）；
! ④ 出现陌生 RLOC = 疑似 EID 前缀劫持，立即排查
```

**show ip lisp map-cache：ITR 学到的对端映射**

```
R2# show ip lisp map-cache
LISP IPv4 Mapping Cache for EID-table default IID 0, 1 entries

192.168.6.6/32, uptime: 00:03:21, expires: 23:56:38, via map-reply, complete
  Producer: map-reply
  Locator   Uptime    State  Priority/Weight  Encap-IID
  45.1.1.5  00:03:21  up     1/50             -
! 判读：① 有对端 EID 条目；② Producer map-reply = 动态学到（static / route-import 另有含义）；
! ③ action 显示 complete = 可以封装；forward-native = 目的不是 LISP EID；
! ④ expires 接近 24 小时 = 默认 TTL 1440 分钟
```

**lig：直接在命令行里做一次解析**

```
R2# lig 192.168.6.6
Mapping information for EID 192.168.6.6 from 3.3.3.3 with RTT 12 msecs
192.168.6.6/32, uptime: 00:00:00, expires: 23:59:59, via map-reply, complete
  Locator   Uptime    State  Priority/Weight  Encap-IID
  45.1.1.5  00:00:00  up     1/50             -
! 判读：返回 complete + RLOC = 解析正常；
! Natively-Forward = 映射系统认为它不是 LISP EID；
! Negative = 对端没注册或 MS 没授权；超时 = 4342 不通或 MR 不可达

R2# lig self all
! 判读：解析本站点所有 EID，用来确认"我注册的东西在映射系统里长什么样"
```

> **lig 是排错最趁手的工具**
>
> 它**绕过数据面**直接向映射系统发一次 Map-Request 并把 Map-Reply 打印出来。**控制面排查到第 4 步就用它**：`lig` 正常而 ping 不通 → 问题在数据面；`lig` 异常 → 问题在控制面（见 13.3 节）。

### C.4 版本差异与命令形态

**表 C-4　同一功能在不同平台上的命令形态**

| 功能 | IOS／IOS-XE 经典 | 新版 IOS-XE | NX-OS |
| --- | --- | --- | --- |
| 本地映射 | `show ip lisp database` | `show lisp instance-id 0 ipv4 database` | `show ip lisp database vrf <名字>` |
| 映射缓存 | `show ip lisp map-cache` | `show lisp instance-id 0 ipv4 map-cache` | `show ip lisp map-cache vrf <名字>` |
| MS 注册 | `show lisp site`／`show ip lisp site` | `show lisp site` | `show lisp site` |
| IPv6 | `show ipv6 lisp …` | `show lisp instance-id 0 ipv6 …` | `show ipv6 lisp …` |
| 按实例 | `show ip lisp instance-id 1 database` | `show lisp instance-id 1 ipv4 database` | — |

> **不要照抄命令，先看设备的 ?**
>
> 课堂笔记里同时出现了 `show ip lisp site` 与 `show lisp site` 两种写法——**这不是矛盾，是版本差异**。实验时先敲 `show lisp ?` 或 `show ip lisp ?`，**用设备实际支持的形态**；本笔记所有命令都以此为准。

### C.5 clear 与 debug：能用但要小心

**表 C-5　状态清理与调试命令**

| 命令 | 效果 | 注意 |
| --- | --- | --- |
| `clear ip lisp map-cache` | 清空本机 Map-Cache，下次通信重新解析 | **会中断正在进行的流量**；生产环境避开业务高峰 |
| `clear ip lisp map-cache eid-table vrf A`／`instance-id 1`／`*` | 按 VRF／实例／全部清缓存 | 综合实验里用得最多；课堂笔记把 vrf A／instance 1 重复写了两遍（勘误） |
| `clear ip lisp database`（版本相关） | 触发 ETR 重新注册 | 改完 `database-mapping` 后不想等 1 分钟时使用；**命令形态以 `?` 为准** |
| `debug ip lisp …` | 打印 LISP 内部处理过程 | **生产环境谨慎**：高速转发下会消耗大量 CPU；用完立刻 `undebug all` |
| `monitor capture … match udp host <RLOC> port 4341` | 抓封装后的业务流量 | **抓包是最不容易误判的证据**；4341 = 数据面、4342 = 控制面 |

本章小结

1.  命令按角色分三类：**xTR（database／map-cache／forwarding／lig）**、**MS／MR（show lisp site）**、**多实例与 IPv6（eid-table／instance-id／ipv6）**。
2.  四件套必看：`show ip lisp`（角色）、`show ip lisp database`（我注册什么）、`show lisp site`（MS 收到什么）、`show ip lisp map-cache`（我学到什么）。
3.  **`lig` 是控制面排错的瑞士军刀**：`lig` 正常而 ping 不通 → 数据面；`lig` 异常 → 控制面。
4.  判读四个关键字段：**State up**、**Last-Reg／Last Register 在 1 分钟内**、**Producer map-reply**、**action complete**。
5.  课堂笔记 P6 的 `ig` 是笔误，正确命令是 **`lig`**；P22 末尾重复的 `clear` 应属 vrf B／instance 2。
6.  命令形态随平台变化（IOS／IOS-XE／NX-OS），**先敲 `?` 再用，不要照抄**。
7.  `clear` 会中断流量、`debug` 会拖垮设备——**生产环境优先用 show、lig 与抓包**。

### 本章自测

*先自己作答，再展开看解析。*

#### 问：验证 LISP 时最核心的四条 `show` 命令是什么？各自看什么？

① `show ip lisp`：本机角色开关与 MR／MS 地址；② `show ip lisp database`：本地要注册的映射；③ `show lisp site`（在 MS 上）：收到的注册；④ `show ip lisp map-cache`：ITR 学到的对端映射。

**为什么：** 这四条覆盖"我是什么角色、我注册什么、MS 收到什么、我学到什么"，是控制面验证的最小闭环。

#### 问：`show lisp site` 输出里哪三个字段最值得看？分别说明什么？

① **Site Name**：注册属于哪个 site（对应 MS 上的授权）；② **Who Registered**：注册来源的 RLOC（**出现陌生 RLOC 要立即排查劫持**）；③ **Last Register**：距上次注册多久（正常在 1 分钟内刷新，涨到 3 分钟说明保活断了、MS 会删除注册）。

**为什么：** 这三个字段分别回答"是谁注册的、从哪注册的、还活着吗"。

#### 问：`show ip lisp map-cache` 里的 `Producer` 与 `action`（如 complete／forward-native）说明什么？

`Producer` 说明映射来源：`map-reply` = 从 Map-Reply 动态学到，`static` = 静态配置，`route-import` = 从 RIB 导入。`action` 决定封装行为：`complete` = 可封装，`forward-native` = 目的不是 LISP EID（原生转发或交给 PETR），`send-map-request` = 触发解析，`drop` = 丢包。

**为什么：** 看到 `forward-native` 就别再怀疑映射系统——映射系统已经明确告诉你"这个地址不在 LISP 里"。

#### 问：为什么说 `lig` 是排错最趁手的工具？它能区分什么问题？

因为它**绕过数据面**直接向映射系统发一次 Map-Request 并打印 Map-Reply，等于"在命令行里做一次解析"。`lig` 正常但 ping 不通 → 问题在数据面（封装、underlay、MTU、对端）；`lig` 异常（Negative／超时／Natively-Forward）→ 问题在控制面。

**为什么：** 配合 `lig self all` 还能确认"我注册的东西在映射系统里长什么样"，是验证注册内容最直接的方式。

#### 问：课堂笔记 P6 的验证命令里有一处笔误，是什么？正确写法是什么？

`Router#ig 192.168.6.6` 与 `Router#ig self all` 里的 `ig` 是笔误，**正确命令是 `lig`**（LISP Internet Groper，RFC 6835）。课堂笔记 P10 的清单写的就是正确的 `lig`。

**为什么：** P10 还补充了 P9 没有的三条：`lig self all`／`lig self ipv4`／`lig self ipv6`，分别解析本站点的全部／IPv4／IPv6 EID。

#### 问：为什么不能照抄本笔记的命令？应该先做什么？

因为 Cisco IOS、IOS-XE、NX-OS、IOS-XR 的 LISP 命令形态不完全一致（例如 `show ip lisp database` 与 `show lisp instance-id 0 ipv4 database`）。**实验时先敲 `show lisp ?` 或 `show ip lisp ?`**，用设备实际支持的形态。

**为什么：** 课堂笔记里 `show ip lisp site` 与 `show lisp site` 并存就是版本差异的体现，不是笔记写错。

#### 问：`clear ip lisp map-cache` 与 `debug ip lisp` 各有什么风险？

`clear ip lisp map-cache` 会立刻中断正在进行的流量（清缓存后要重新解析），**不要在生产业务高峰期执行**；`debug` 在高速转发下会消耗大量 CPU，可能拖垮设备，**用完立刻 `undebug all`**。

**为什么：** 生产环境应优先用 `show`（状态与计数器）、`lig`（解析路径）与抓包（最不容易误判的证据）。

## 来源

1.  WOLF-LAB 网络技术实验室，《LISP》课堂笔记（25 页，2026-08-13 19:34，讲师金乞然）。本笔记的骨架、拓扑、类比与全部配置示例来源；第 23～25 页为空白页。
    用户上传文档 · LISP.pdf
2.  RFC 9300 — Locator/ID Separation Protocol (LISP)（数据面封装、LISP 头逐位定义、TTL 规则、Instance ID 与封装开销）。
    [https://datatracker.ietf.org/doc/html/rfc9300](https://datatracker.ietf.org/doc/html/rfc9300)
3.  RFC 9301 — Locator/ID Separation Protocol (LISP) Control Plane（Map-Register／Map-Request／Map-Reply／Map-Notify、action 码、注册周期与超时、MS 前缀校验要求）。
    [https://datatracker.ietf.org/doc/html/rfc9301](https://datatracker.ietf.org/doc/html/rfc9301)
4.  RFC 9302 — LISP Map-Versioning（映射版本化，取代 RFC 6834；对应 LISP 头的 V 位与 12 位源／目的 Map-Version）。
    [https://datatracker.ietf.org/doc/html/rfc9302](https://datatracker.ietf.org/doc/html/rfc9302)
5.  RFC 6830 — The Locator/ID Separation Protocol (LISP)（早期版本，保留位与 action 码 0～3 的原始定义）。
    [https://datatracker.ietf.org/doc/html/rfc6830](https://datatracker.ietf.org/doc/html/rfc6830)
6.  RFC 6832 — Interworking between Locator/ID Separation Protocol (LISP) and Non-LISP Sites（PITR／PETR 与 LISP+NAT 三种互通机制）。
    [https://datatracker.ietf.org/doc/html/rfc6832](https://datatracker.ietf.org/doc/html/rfc6832)
7.  RFC 6835 — The Locator/ID Separation Protocol Internet Groper (LIG)（`lig` 命令的协议依据）。
    [https://datatracker.ietf.org/doc/html/rfc6835](https://datatracker.ietf.org/doc/html/rfc6835)
8.  RFC 6836 — Locator/ID Separation Protocol Alternative Logical Topology (LISP+ALT)（alt-vrf 与 Alt-Native 架构的背景）。
    [https://datatracker.ietf.org/doc/html/rfc6836](https://datatracker.ietf.org/doc/html/rfc6836)
9.  RFC 8061 — Locator/ID Separation Protocol (LISP) Data-Plane Confidentiality（LISP 头 KK 加密标识位）。
    [https://datatracker.ietf.org/doc/html/rfc8061](https://datatracker.ietf.org/doc/html/rfc8061)
10.  Cisco IOS / IOS-XE IP Routing: LISP Configuration Guide 与 LISP Command Reference（`database-mapping`、`ipv4 itr`／`ipv4 etr`、`accept-more-specifics`、`route-import`、`alt-vrf`、`proxy-itr`／`proxy-etr`、`use-petr`、`eid-table` 等命令的语法与默认值）。
     Cisco 官方文档（按设备版本查阅）

笔记中的拓扑、类比与配置示例均取自课堂笔记；标注为"补全"的段落由整理者依据上述 RFC 与 Cisco 官方文档补充，仅供学习参考。命令语法、默认值、端口与输出格式在不同的 IOS / IOS-XE / NX-OS 版本之间可能存在差异，实验与生产环境请以实际设备版本与官方文档为准。课堂笔记中不严谨或写错之处已在正文中用"课堂示例勘误"逐条标出。
