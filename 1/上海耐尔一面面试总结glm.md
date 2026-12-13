# 上海耐尔信息科技 · 一面技术总结

> **岗位背景**：网络运维外包工程师（物流行业客户，驻上海及周边）
> **技术范围**：思科 / 华为 / 飞塔设备；交换、路由、AP/AC、防火墙、BGP 专线
> **面试形式**：电话技术面（一面），后续还有客户方面试
> **个人背景**：CCIE 笔试已过、NP 水平、IE 备考中

---

## 技术问题逐题分析

### 问题 1：OSPF 两台设备之间怎么配置？怎么查看配置结果？

**① 你是如何回答的：**
先设置 OSPF 进程号 → 配置 Router ID → 在接口下把接口宣告进区域（骨干区域 Area 0 和非骨干区域）→ 两接口互联必须在同一区域 → 宣告路由进入 OSPF。并主动补充了状态机（见问题 2）。

**② 你答得怎么样：**
思路方向正确（进程 → Router ID → 区域 → 宣告），说明理论框架是有的，且主动补充状态机是加分项。但存在明显短板：
- 全程没有说出一条具体命令，"接口下宣告"和"network 宣告"两种方式混在一起说，边界不清；
- 面试官明确问了"怎么查看配置结果"，这部分完全没有回答（漏题）。

**③ 参考答案：**

```text
R1(config)# router ospf 1                    ! 启动进程
R1(config-router)# router-id 1.1.1.1         ! 手工指定 Router ID（可选但推荐）
R1(config-router)# network 10.1.1.0 0.0.0.255 area 0   ! 精确宣告互联网段
R1(config-router)# network 192.168.1.0 0.0.0.255 area 0

! 华为写法：
[R1] ospf 1 router-id 1.1.1.1
[R1-ospf-1] area 0
[R1-ospf-1-area-0.0.0.0] network 10.1.1.0 0.0.0.255
```

验证命令（面试官问的"查看结果"）：
- `show ip ospf neighbor` —— 邻居是否到 Full（最核心）
- `show ip route ospf` —— 是否学到对端路由
- `show ip ospf interface brief` —— 接口是否启用 OSPF、在哪个区域
- `show ip protocols` —— 进程整体信息

---

### 问题 2：OSPF 的几个状态机讲一下

**① 你是如何回答的：**
Down → Init（开启进程宣告接口后）→ 2-Way（选举 DR/BDR）→ ExStart（发送第一个 DBD，选举主从）→ Exchange（互相发送 LSR 和 LSU）→ Loading（继续交换路由）→ Full。表述为"to 位状态""exstar"等含糊发音。

**② 你答得怎么样：**
**这是本场答得较好的题之一。** 状态顺序完全正确，DR/BDR 在 2-Way 选举、ExStart 选主从都点到了。只有一处细节错误：**LSR/LSU 是在 Loading 状态交换的，Exchange 状态交换的是 DBD**（你说反了）。Loading 的含义是"本端已发出 LSR、正在等待对方回 LSU"。术语要说准：2-Way、ExStart、Exchange、Loading、Full。

**③ 参考答案：**

| 状态 | 关键动作 / 报文 |
|---|---|
| Down | 初始状态 |
| Init | 收到对方的 Hello，但 Hello 中还没有自己（只单方可见） |
| 2-Way | 双方 Hello 中都看到彼此，**选举 DR/BDR**；广播网中止步于此即可 |
| ExStart | 协商主从（Router ID 大者为主）、确定 DBD 序列号 |
| Exchange | 互发 **DBD（链路状态描述）** |
| Loading | 根据 DBD 差异发送 **LSR（请求）**，对方回 **LSU（更新）**，再回 LSAck |
| Full | LSDB 同步完成，邻接关系建立 |

---

### 问题 3：两台设备 OSPF 邻居起不来，怎么排查？

**① 你是如何回答的：**
Down 状态查接口通不通、能否 ping 通、接口有没有启用；Exchange 状态查 MTU；另外要查是否同一网段、是否同一个 Area。然后坦言"这个排障不太熟"。

**② 你答得怎么样：**
方向对但不成体系：物理连通、MTU、同网段、同区域都提到了，这几个确实是高频原因。但缺少最常考的几个检查项（Hello/Dead 定时器、认证、网络类型），并且最后承认不熟，会明显削弱前面的印象。运维岗对排障能力很敏感，这一题失分较多。

**③ 参考答案（排查清单）：**

1. **物理/接口层**：接口 up/up、能互相 ping 通；
2. **Hello 报文参数一致**：Hello/Dead 定时器、Area ID、认证方式与密钥、网段掩码、可选字段（Option，如 Stub 标志）必须一致；
3. **网络类型一致**：一端广播一端 P2P 起不了邻接；
4. **MTU 一致**：MTU 不匹配时邻居会卡在 **ExStart/Exchange**（这点你答对了，可以强调"卡在哪个状态就查什么"）；
5. **Router ID 不冲突**；
6. **接口未被配置为 passive-interface**，中间没有 ACL 阻断 224.0.0.5/224.0.0.6 组播；
7. 卡在特定状态的对应关系：**Init** → 单向 Hello（对端没收到/ACL）；**2-Way 不前进**（广播网正常）；**ExStart/Exchange** → MTU 或主从协商；**Loading** → LSDB 交换异常。

排查口诀：`show ip ospf neighbor` 看卡在哪个状态 → 按状态定位原因。

---

### 问题 4：BGP 简单配置讲一下

**① 你是如何回答的：**
BGP 分 iBGP（相同 AS）和 eBGP（不同 AS）→ 配置 BGP 的 AS 号 → 配置 Router ID → 配置邻居并激活 → 宣告路由进入 BGP。补充：iBGP 水平分割防环，所以需要路由反射器（RR）让 iBGP 路由能在 AS 内传递，防路由黑洞；eBGP 用 AS_PATH 防环；还有 BGP 的 13 条选路原则（看权重等）。

**② 你答得怎么样：**
概念层面答得不错——水平分割 → RR、eBGP 用 AS_PATH 防环、主动提到 13 条选路原则，都是超出基本配置的加分点。但和问题 1 一样的问题：**没有一条具体命令**，"配置他那个 b"（router-id）表述含糊。面试岗涉及 BGP 专线，客户方二面大概率会追问命令细节。

**③ 参考答案：**

```text
R1(config)# router bgp 65001
R1(config-router)# bgp router-id 1.1.1.1
R1(config-router)# neighbor 10.1.1.2 remote-as 65002        ! eBGP 邻居
R1(config-router)# neighbor 192.168.2.2 remote-as 65001     ! iBGP 邻居
R1(config-router)# network 192.168.1.0 mask 255.255.255.0   ! 宣告（路由表须存在该前缀）

! 验证：
show ip bgp summary      ! 邻居状态，数字/前缀数，排查第一步
show ip bgp              ! BGP 表
show ip bgp neighbors    ! 邻居详情
```

选路原则前几条：Weight（思科私有，大优）→ Local Preference（大优）→ 本地发起 → AS_PATH 短 → Origin（IGP < EGP < Incomplete）→ MED 小优 → eBGP 优于 iBGP ……

---

### 问题 5：OSPF 和 BGP 宣告网络时，掩码写法有什么区别？

**① 你是如何回答的：**
OSPF 宣告要么在接口下，要么用 network，后面一般直接写 4 个 0（0.0.0.0），把接口 IP 精确匹配上去；BGP 后面要求直接填子网掩码 mask，比如 255.255.255.0 这种。

**② 你答得怎么样：**
**这是本场答得最好的一题，核心区别完全答对**（面试官也回了"嗯 OK 对"）：
- OSPF 的 `network` 用**反掩码（wildcard）**，0.0.0.0 表示精确匹配该接口地址；
- BGP 的 `network` 用**正掩码（mask）**。
还可以再补一个加分点没说出来：BGP 的 network 要求**路由表中精确存在该前缀**才会宣告进 BGP，而 OSPF 只要接口地址落在 network 反掩码范围内即启用 OSPF。

**③ 参考答案：**

```text
OSPF（反掩码，0 = 严格匹配，1 = 任意）：
  network 10.1.1.0 0.0.0.255 area 0
  network 10.1.1.1 0.0.0.0 area 0      ! 精确匹配一个接口 IP

BGP（正掩码 + 前缀须在路由表中存在）：
  network 192.168.1.0 mask 255.255.255.0
```

---

### 问题 6：链路聚合怎么配？

**① 你是如何回答的：**
先 interface range 把几个接口放一起，配 port-channel mode active，然后 switch……（说不下去）"好像就这样"。

**② 你答得怎么样：**
**明显薄弱**，只记得 LACP active 模式和"interface range 聚合"这个模糊印象，关键命令 `channel-group` 没说出来，port-channel 逻辑接口、两种协议（LACP/PAgP）区别都没提。面试官直接评价"这块你可能的不多"。链路聚合在仓库/办公网运维中使用频率很高，属于必须补的点。

**③ 参考答案：**

```text
思科（LACP）：
Switch(config)# interface range g0/1 - 2
Switch(config-if-range)# channel-group 1 mode active      ! LACP；passive/desirable(PAgP)/auto
Switch(config)# interface port-channel 1
Switch(config-if)# switchport mode trunk

验证：show etherchannel summary   ! P 标记表示聚合口正常

华为：
[SW] interface Eth-Trunk 1
[SW-Eth-Trunk-1] mode lacp          (或手工 mode manual)
[SW] interface g0/0/1
[SW-GigabitEthernet0/0/1] eth-trunk 1
```

要点：两端的模式要能协商（active/passive、或两端都 active）；成员口速率/双工/VLAN 属性要一致；PAgP 是思科私有，LACP 是公有标准（802.3ad）。

---

### 问题 7：登录交换机/路由器要做认证，怎么配置？

**① 你是如何回答的：**
（长时间卡壳）"只会一点理论上的，通过 RADIUS 远程认证……SSH 的话……这个不太会。"

**② 你答得怎么样：**
**本题基本没有作答，是全场失分最重的一题。** 你提到了 RADIUS，说明知道 AAA 的方向，但一条命令都没给出。面试官特意强调"这是经常要用的"——设备登录认证（本地 + RADIUS/TACACS+、SSH 开启）是运维岗每天接触的配置，客户方面试几乎必问。

**③ 参考答案：**

```text
思科（AAA + SSH，本地 + RADIUS 双备份）：
Router(config)# aaa new-model
Router(config)# username admin privilege 15 secret Passw0rd!
Router(config)# radius server RAD
Router(config-radius-server)# address ipv4 10.1.1.100 auth-port 1812 key Secret
Router(config)# aaa authentication login default group radius local   ! RADIUS 挂了回落本地
Router(config)# ip domain-name company.com
Router(config)# crypto key generate rsa modulus 2048     ! 生成 RSA 密钥，SSH 前提
Router(config)# line vty 0 4
Router(config-line)# transport input ssh                 ! 只允许 SSH
Router(config-line)# login authentication default

华为（SSH + AAA 本地用户）：
[HW] ssh server enable
[HW] aaa
[HW-aaa] local-user admin password cipher Passw0rd!
[HW-aaa] local-user admin privilege level 15
[HW-aaa] local-user admin service-type ssh
[HW] ssh user admin authentication-type password
[HW] user-interface vty 0 4
[HW-ui-vty0-4] authentication-mode aaa
[HW-ui-vty0-4] protocol inbound ssh
```

记忆框架：**AAA（认证 authentication / 授权 authorization / 记账 accounting）→ 先有本地账号兜底 → 接 RADIUS/TACACS+ → 开 SSH 关 Telnet**。

---

### 问题 8：VRRP / HSRP（第一跳冗余协议）了解吗？怎么配？

**① 你是如何回答的：**
（前几个来回没听清/想偏到 DMVPN，经面试官反复纠正）最终想起 GLBP、HSRP、VRRP 三个是第一跳冗余协议；只记得原理：GLBP 允许两个网关同时转发流量，HSRP/VRRP 是一个活动一个备用；具体配置忘了，"配的比较少"。

**② 你答得怎么样：**
**过程扣分、结果及格。** 前半段把 VRRP 听成 DMVPN/下一跳路由协议，来回拉扯了四五轮才对上频，暴露对术语不敏感；好在最终三个协议名字和 GLBP 的负载均衡特性、主备思想是对的。但配置完全空白，HSRP/VRRP 的关键参数（优先级、抢占、虚拟 IP/MAC、公有标准 vs 思科私有）一个都没展开。

**③ 参考答案：**

| 协议 | 厂商 | 负载方式 | 备注 |
|---|---|---|---|
| HSRP | 思科私有 | 主/备（Standby），默认不抢占 | Active / Standby |
| VRRP | 公有标准 RFC 5798 | 主/备（Backup），**默认抢占** | Master / Backup |
| GLBP | 思科私有 | **多网关同时负载**（AVG 分配 + 多个 AVF） | 四个角色 |

```text
思科 HSRP：
R1(config-if)# standby 1 ip 192.168.1.254
R1(config-if)# standby 1 priority 110
R1(config-if)# standby 1 preempt

思科 VRRP：
R1(config-if)# vrrp 1 ip 192.168.1.254
R1(config-if)# vrrp 1 priority 110

华为 VRRP：
[GW1-GigabitEthernet0/0/0] vrrp vrid 1 virtual-ip 192.168.1.254
[GW1-GigabitEthernet0/0/0] vrrp vrid 1 priority 120
[GW1-GigabitEthernet0/0/0] vrrp vrid 1 preempt-mode timer delay 20

验证：show standby / show vrrp brief / display vrrp
```

要点：优先级大者为主（默认 100）；虚拟 IP + 虚拟 MAC（VRRP 00-00-5E-00-01-VRID；HSRP 0000.0c07.acXX）；上行口跟踪（track）联动切换。

---

## 总体评价

### 做得好的地方
1. **理论框架扎实（NP 水平属实）**：OSPF 状态机顺序全对、iBGP 水平分割→RR、eBGP AS_PATH 防环、BGP 13 条选路原则、OSPF/BGP 掩码区别，这些都答到位了，尤其问题 5 是标准的加分回答。
2. **主动性**：主动补充状态机、主动坦白哪里不熟，态度诚实，面试官也表达了理解（"没关系"）。
3. 职业诉求表达清楚（想摸设备、想积累经验），和岗位"整天跟设备打交道"匹配。

### 主要短板（按严重程度排序）
1. **配置命令层严重薄弱**——三道配置题（链路聚合、登录认证、VRRP）两道几乎零输出。**理论会、命令不会，是"笔试型选手"的典型特征**，而运维外包岗恰恰最看重即战力 CLI。
2. **排障无体系**——OSPF 邻居排障只零散点到 4 个因素，没有"先看状态、再定位原因"的方法论。
3. **术语敏感度不足**——VRRP 听成 DMVPN、状态机术语含糊（"to 位""exstar"），电话面试中术语说不准会让面试官怀疑熟练度。
4. **答题漏问**——问题 1 明确问了"怎么查看配置结果"，完全没答（验证命令是运维日常）。

### 下一步建议（优先级从高到低）
1. **立刻动手补三大配置盲区**（客户二面前必须过）：AAA/SSH 登录认证、EtherChannel（思科+华为两套）、VRRP/HSRP（思科+华为两套）。建议用 eNSP（华为）+ GNS3/EVE-NG（思科）各搭一次环境敲熟。
2. **把"理论题"升级为"命令题"**：OSPF/BGP 配置 + **验证命令**（show ip ospf neighbor / show ip bgp summary 等）成对记忆——面试官那句"怎么查看配置结果"值得反复琢磨。
3. **背熟 OSPF 邻居排障表**（卡在哪个状态 → 查什么），这是运维面试的高频题，也最能体现工程思维。
4. **口语训练**：术语标准发音（ExStart、Exchange、VRRP），电话面试听不清时先完整复述题目再作答，避免 VRRP 那种多轮拉扯。
5. 岗位涉及**飞塔（Fortinet）防火墙和 AP/AC**，这块这次没被问到，但客户面可能涉及，可提前了解 FortiGate 基本策略配置和无线 AC 概念。

### 结果研判
面试官全程态度宽容（"没关系，就是问一些"），且在回答薄弱项后仍继续往下问并主动介绍岗位细节（加班调休、出差、双休都如实交代），说明**通过一面概率较高**。真正的考验在客户方面试——那时大概率会追问配置命令与排障实操，上面的建议 1、2、3 就是备战重点。

---

*生成时间：2026-09-02 · 依据录音转写稿《上海耐尔一面》整理*
